# Releases

Latest tag: **v0.3.0** (tagged 2026-10-18). Release v0.3.0 is still being published, so release assets may not be available yet. Earlier tags: v0.1.0, v0.2.0, v0.2.1.

Highlights from `CHANGELOG.md` (dated entries; the changelog has no v0.3.0 heading, so these are the entries in this period):

- **2026-10-13 Cloud fabric**: VPC peering, internet-gateway routes, blackholes and EC2 network ACLs enforced on hosts; `forwardingActive` reflects the real apply. Fixed same-host peering and made route/ACL changes converge on return.
- **Security lifecycle / production profile**: `MACHINA_SECURITY_PROFILE=production`, key-file master key, JWT rollover, audit retention, mandatory eBPF option.
- **Transiva gateway**: `/api/v1/transiva/*`.
- **ARM64**: native arm64 CI and dual-architecture release workflow with per-architecture SBOM and checksums.
- **2026-10-12 Bare-metal provisioning**: BMC discovery, commissioning (PXE or virtual media), verified OS image deploy, join on first boot. Run on VMs and BMC emulators, not on physical servers.
- **2026-10-08 EC2 compatibility**: one endpoint for EC2, Auto Scaling, ELBv2, monitoring. Unit-tested.
- **FluxVM** management and fleet HA (2026-10-07/08).
- Docs: leaving Nutanix via Transiva and h2kvm (`docs/guides/leave-nutanix.md`); the Machina step itself was not tested.
- Release fixes just before the tag: guestkit locked at 1.2.6; `MACHINA_BPF_REQUIRED` is a bool.

Per the changelog, cross-host peering passed with real packets on two hosts; gateway egress, IPv6, ACLs against guest VMs, arm64 and the qualification scripts have not been run.
