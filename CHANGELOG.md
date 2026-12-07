# Changelog

## v1.0.0 — 2026-12-06

First release of the Netskope SD-WAN gateway deployment for Azure Virtual WAN. Earlier development history is in the git log.

### What is included

- **Two Terraform workspaces.** `azure-vwan-hub/` (Phase 1) creates the Virtual WAN, one hub and two spoke VNets with test VMs. `netskope-bwan-gw/` (Phase 2) creates the gateway spoke, 1 to 4 gateway VMs, the hub BGP connections, the Netskope portal objects, and the on-gateway configuration through Azure Run Command. The repository root holds no Terraform code.
- **eBGP to the hub router.** Each gateway peers from GE2 with both hub router IPs (ASN 65515) using `ebgp-multihop` and `disable-connected-check`. A host route sends the hub prefix out of the LAN interface (main table and table 101).
- **Default route by `default-originate`.** The hub receives `0.0.0.0/0` only from `neighbor <hub-peer> default-originate`, which the SSE monitor adds while a data-plane tunnel to Netskope is up and removes when none is.
- **Fail-closed.** `frrcmds-user.json` carries a persistent `route-map set-med-peer deny 5` for the default prefix and no `default-originate` line. The gateway's redistributed kernel default never reaches the hub, and no default route is advertised after a container start, or while the monitor is not running, until the monitor has found a tunnel.
- **Outbound filter.** `route-map set-med-peer permit 10` matches only the default prefix, so prefixes learned from the hub are not advertised back to it.
- **SSE monitor.** `scripts/sse_monitor.sh` polls every 10 seconds. It counts established IKE associations other than `@infiot.com` (the control associations, which are always present), re-asserts the hub route, re-applies `deny 5` after each container start, and reconciles its state with the FRR running configuration (`originate_state()`).
- **Upgrade-survivable monitor.** The monitor and its files live in `/infroot/sse_monitor/` and are started by the `sse_monitor` launcher container (`--restart unless-stopped`), so they survive a gateway upgrade from the Netskope console without a Terraform run.
- **Default route to the spokes.** The Phase 1 spoke connections use `internet_security_enabled = true`, so the hub passes the gateway's default route to the spokes. Routing Intent is not required. With more than one gateway the hub balances across them (ECMP).
- **Marketplace image.** `netskope-unified-sase-virtual-gateway-r6_3_x`, version `6.3.371`, Generation 1. Recommended VM size: `Standard_DS11_v2`.

### Trigger values in this release

| Resource | Trigger | Value |
|---|---|---|
| `null_resource.bgp_config` | `frr_policy` | `default-originate-v2` |
| `null_resource.sse_monitor` | `frr_cmds` | `default-originate-v1` |
| `null_resource.sse_monitor` | `launcher` | `nsenter-v2` |

Bump the matching value after changing the FRR configuration, the monitor's FRR JSON files or the launcher command, so that Terraform re-runs the script.

### Known limitations

- This configuration does not control the MED on the originated default route. `route-map set-med-peer permit 10` sets metric 10, but FRR 6.0.3 does not apply the outbound route-map to a `default-originate` route.
- What the spokes do for internet traffic while no gateway advertises a default depends on the Azure spoke configuration and is outside this project.
- After a gateway upgrade the launcher container stays bound to the pre-upgrade image, which remains on disk (about 1.5 GB) until the monitor is re-deployed.
- The cloud-init `runcmd` steps and the console password in `scripts/user-data.sh` are not applied on this image. Activation is done by `null_resource.bgp_config`.
- The Phase 2 scripts use the macOS form of `sed -i ''`. They must be adapted to run from Linux.
- Phase 1 outputs are copied into the Phase 2 `terraform.tfvars` by hand.
- `gateway_count` is limited to 4, and all gateways share one Netskope policy.

See [docs/TROUBLESHOOTING.md](docs/TROUBLESHOOTING.md#known-limitations) for the full list.
