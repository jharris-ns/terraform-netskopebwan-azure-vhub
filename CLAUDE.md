# CLAUDE.md — Netskope BWAN Azure vWAN Lab

This file gives Claude context about this project. Read it before making changes.

## What This Project Does

Tests that Netskope SD-WAN (BWAN) gateways, deployed as NVA VMs in an Azure Virtual WAN spoke, advertise `0.0.0.0/0` to the vWAN hub router via eBGP, and that the SSE monitor controls that advertisement based on IPsec tunnel health.

Two-phase Terraform deployment:
- **`vwan-lab/`** — Virtual WAN, one hub, two spoke VNets with test VMs (Phase 1)
- **`vwan-lab-nva/`** — Netskope NVA spoke, gateway VMs, vhub BGP connection, FRR config, SSE monitor (Phase 2)

The repository root holds no Terraform code. The earlier root-level Azure Route Server deployment (`*.tf`, `example.tfvars`, `scripts/`) was removed on 2026-12-02 — do not run `terraform` from the root. Paths such as `scripts/...` in the docs are relative to `vwan-lab-nva/`.

## Default-Route Control Mode — read before touching `run_command.tf` or `sse_monitor.sh`

Two designs exist for advertising `0.0.0.0/0` to the vhub. The code on `master` was switched from the first to the second on 2026-12-02 to match the AWS repo (`terraform-netskopebwan-aws`). The change has not been applied or tested on a gateway yet.

| | Previous: deny-5 withhold | Current: default-originate |
|---|---|---|
| Source of the default | Gateway's own kernel default, redistributed into BGP | `neighbor <peer> default-originate` on both hub peers |
| `route-map set-med-peer` in `frrcmds-user.json` | `permit 10` (match default, set metric) **and** `deny 5` (match default) | `permit 10` (match default, set metric) only |
| Monitor, tunnels up | Removes `deny 5` (`no route-map set-med-peer deny 5`) | Adds `default-originate` (`router bgp` > `address-family ipv4 unicast`) |
| Monitor, tunnels down | Re-adds `deny 5` | `no neighbor <peer> default-originate` |
| `deny 5` | Persistent (in `frrcmds-user.json`) | Added by the monitor after each container start (`frrcmds-block-default-redistribute.json`) |
| Monitor absent | No default advertised (fail-closed) | Redistributed default is advertised until `deny 5` is added, and stays advertised if the monitor never runs |
| Live state check | `deny_state()` reads `deny 5` | `originate_state()` reads `default-originate` on `BGP_PEER1`/`BGP_PEER2` |
| Trigger values | `frr_policy = "fail-closed-v3"` | `frr_policy` and `frr_cmds = "default-originate-v1"` |

**Reference document for the previous design:** [docs/Default-route-control-vs-default-originate.pdf](docs/Default-route-control-vs-default-originate.pdf) (Justin Harris, 2 December 2026). It describes the previous configuration, why it was chosen over `default-originate`, and the test evidence (findings 4.1–4.5, covering the outbound filter, console upgrades, fail-closed behaviour and the minimum FRR file). Read it before reverting. The PDF is not tracked in git; commit it so the reference persists.

**Both designs keep:** the `match ip address prefix-list default` on `permit 10` (finding 4.1, known issue 6), `route-map advertise permit 10` (finding 4.4), and the `/infroot/sse_monitor` launcher-container deployment (finding 4.2).

**Not yet tested with the current design (PDF section 5):** `default-originate` on FRR 6.0.3; whether it bypasses the outbound route-map so that `deny 5` does not block it; the MED on the originated default (it may no longer be 10); a real tunnel-down event. After applying, check `show ip bgp neighbors <hub-peer> advertised-routes` (expect only `0.0.0.0/0`) and `show route-map set-med-peer` (expect `deny 5`).

**To revert to the previous design:**

1. Restore the two files from the last commit before the change: `git checkout HEAD -- vwan-lab-nva/run_command.tf vwan-lab-nva/scripts/sse_monitor.sh`. If the change has since been committed, check out the parent of that commit instead. The previous versions also exist in commit `e8302c0` (last commit that touched `run_command.tf`).
2. Run `terraform apply -var-file=terraform.tfvars` in `vwan-lab-nva/`. The restored trigger values (`frr_policy = "fail-closed-v3"`, no `frr_cmds`) differ from state, so both `null_resource.bgp_config` and `null_resource.sse_monitor` re-run on every gateway. Expect a BGP flap of 2–3 minutes per gateway.
3. Confirm `show route-map set-med-peer` shows `deny 5` and that the monitor log shows "SUCCESS: Route Advertised".

Status of the other docs: `README.md`, `docs/ARCHITECTURE.md`, `docs/DEVOPS_NOTES.md` and `docs/TROUBLESHOOTING.md` still describe the previous design (including "`default-originate` is not used") until they are updated.

## Documentation

Always check the relevant doc before making changes in that area.

| Doc | When to read it |
|---|---|
| [docs/Default-route-control-vs-default-originate.pdf](docs/Default-route-control-vs-default-originate.pdf) | Describes the previous deny-5 default-route design, its test evidence and the reasons against plain `default-originate`; use it to revert |
| [README.md](README.md) | Overview, quick start, architecture diagram, known issues |
| [docs/QUICKSTART.md](docs/QUICKSTART.md) | Shortest path to a working deployment with expected outputs; 45 min end-to-end |
| [docs/DEPLOYMENT_GUIDE.md](docs/DEPLOYMENT_GUIDE.md) | Step-by-step with explanations — full variable reference, authentication, scaling, destruction |
| [docs/ARCHITECTURE.md](docs/ARCHITECTURE.md) | Topology, subnet layout, resource inventory, BGP design, default route propagation |
| [docs/OPERATIONS.md](docs/OPERATIONS.md) | Day-2: re-running BGP config / SSE monitor, gateway replacement, hub redeploy, BGP verification |
| [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md) | Symptom-based: deployment errors, BGP not establishing, SSE monitor issues, known limitations |
| [docs/RBAC_PERMISSIONS.md](docs/RBAC_PERMISSIONS.md) | Azure roles, Marketplace terms, CI/CD runner requirements |
| [docs/STATE_MANAGEMENT.md](docs/STATE_MANAGEMENT.md) | What Terraform state is, Azure Blob Storage backend setup, one state key per workspace |
| [docs/DEVOPS_NOTES.md](docs/DEVOPS_NOTES.md) | Terraform code internals — patterns, provider design, Run Command and SSE monitor implementation |
| [CHANGELOG.md](CHANGELOG.md) | Dated fixes and findings |

## File Map — `vwan-lab-nva/` (Phase 2, the active workspace)

| File | Purpose |
|---|---|
| `variables.tf` | All input variable declarations |
| `locals.tf` | NVA map auto-computed from `gateway_count`; subnet CIDR carving (`local.nvas`, `local.nva_interfaces`) |
| `nva_spoke.tf` | NVA spoke VNet, subnets, hub connection (`conn-nva-spoke`) |
| `vhub_bgp.tf` | Hub BGP connection per gateway (GE2 IP) |
| `nsg.tf` | Public and private NSGs and subnet associations |
| `interfaces.tf` | NICs and Public IPs (GE1 WAN + GE2 LAN per gateway) |
| `vm.tf` | Azure VMs (Netskope Marketplace image, cloud-init) |
| `portal.tf` | Netskope portal resources: gateways, interfaces, IMDS static route, BGP peers, activation |
| `run_command.tf` | Azure Run Command: FRR/BGP config + SSE monitor deployment |
| `outputs.tf` | Outputs: VM names, public IPs, GE2 IPs, vhub BGP connection IDs, verify commands |
| `provider.tf` | `azurerm` and `netskopebwan` provider configuration |
| `versions.tf` | Provider version constraints |
| `example.tfvars` | Clean config template — safe to commit |
| `terraform.tfvars` | Live deployment values — **gitignored, never commit** |
| `scripts/user-data.sh` | Cloud-init: gateway password, tenant URL, activation token |
| `scripts/azure_run_command.sh` | Run Command helper: polls VM agent, invokes script synchronously |
| `scripts/sse_monitor.sh` | IPsec tunnel health monitor — adds/removes `default-originate` on the hub peers (see "Default-Route Control Mode"); deployed to `/infroot/sse_monitor/` and started by the `sse_monitor` launcher container |

## Current Deployed State

| Resource | Value |
|---|---|
| Resource group | `rg-ntsk-gw` (westeurope) |
| Virtual hub | `vhub-ntsk-gw-westeurope-01` (10.0.0.0/24) |
| vhub router IPs | `10.0.0.69`, `10.0.0.70` (ASN 65515) |
| Spoke 1 | `10.1.0.0/24`, test VM `10.1.0.4` |
| Spoke 2 | `10.2.0.0/24`, test VM `10.2.0.4` |
| NVA spoke | `10.3.0.0/24` |
| Gateways | `gateway_count` sets the number, from 1 to 4: `vm-ntsk-gw-1` to `vm-ntsk-gw-4`, `Standard_DS11_v2`. GE2 IPs are `10.3.0.20` for the first gateway and `10.3.0.52` for the second; list all with `terraform output nva_ge2_private_ips` |
| Gateway BGP ASN | `400` |
| Netskope policy | `absa-test` |

## Known Issues and Constraints

### 1. VM image is Gen1 only

The Netskope BWAN Marketplace image is Generation 1. Gen2-only VM sizes (e.g. `Standard_D2s_v6`) fail with `VMMarketplaceInvalidInput`. Use `Standard_DS11_v2` or another Gen1-compatible size.

### 2. Zone capacity — always check before deploying or changing VM size

```sh
az vm list-skus --location westeurope --size Standard_DS11 --zone true -o table
```

Zone capacity is subscription-specific. The gateway VMs are currently created without an availability zone (`zones` is null on the running VMs, checked 2026-11-25); the GE1 public IPs are zone-redundant. Always verify capacity before changing the VM size or adding a zone.

### 3. The `plan {}` block is always required in `vm.tf`

Azure requires the `plan` block for Marketplace VMs regardless of `accept_plan` value. Never make it conditional.

### 4. `az login` must be done before `terraform apply`

The `local-exec` provisioners in `run_command.tf` call `az vm run-command invoke` directly. The Azure CLI must be authenticated before applying. Also requires `jq`.

### 5. macOS `sed -i` requires an empty-string argument

`run_command.tf` uses `sed -i '' "s|...|...|g"`. Do not remove the `''` — it fails on macOS BSD `sed`.

### 6. BGP outbound filter must only permit `0.0.0.0/0`

The `route-map set-med-peer permit 10` clause in the FRR config JSON must include `match ip address prefix-list default`. Without it, spoke VNet prefixes learned from the vhub are re-advertised back. This is already correct — do not remove the `match` condition. It applies to both default-route control designs (see "Default-Route Control Mode").

### 7. Phase 1 outputs are manually copied into Phase 2 `terraform.tfvars`

No remote state link between workspaces. If the hub is redeployed, re-run `terraform output` in `vwan-lab/` and update `vwan-lab-nva/terraform.tfvars`.

### 8. Secrets use single quotes in zsh

`TF_VAR_admin_password` values containing `!` must use single quotes in zsh to avoid history expansion:
```sh
export TF_VAR_admin_password='Netsk0pe!2024'
```

### 9. Terraform providers need Unix socket access

The `azurerm`, `null`, `time`, and `netskopebwan` providers communicate via Unix sockets. Run `terraform` outside any sandbox that restricts socket creation.

## Key Variables (`vwan-lab-nva/terraform.tfvars`)

```hcl
# Phase 1 outputs
virtual_hub_id      = "/subscriptions/.../virtualHubs/vhub-ntsk-gw-westeurope-01"
virtual_router_ips  = ["10.0.0.70", "10.0.0.69"]
vhub_address_prefix = "10.0.0.0/24"

location            = "westeurope"
resource_group_name = "rg-ntsk-gw"
nva_spoke_address_space = "10.3.0.0/24"

gateway_count   = 1   # 1 to 4
gateway_prefix  = "ntsk-gw"
gateway_bgp_asn = 400
gateway_policy  = "absa-test"

vm_size     = "Standard_DS11_v2"
accept_plan = false
```

## Re-running Configuration

```sh
# Force BGP config re-run (after run_command.tf changes)
terraform apply -replace='null_resource.bgp_config["ntsk-gw-1"]' -var-file=terraform.tfvars

# Force SSE monitor re-deploy
terraform apply -replace='null_resource.sse_monitor["ntsk-gw-1"]' -var-file=terraform.tfvars
```

With more than one gateway, repeat `-replace` for each gateway key (`ntsk-gw-1` to `ntsk-gw-4`).
