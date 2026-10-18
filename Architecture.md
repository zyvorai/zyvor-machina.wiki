# Architecture

| Component | Port | Role |
|---|---|---|
| `machina-daemon` | 5092 | Single-host API, auth/RBAC, console proxies, web UI |
| `machina-controller` | 5093 | Fleet, HA, DRS, Fleet Cloud, EC2 API, Zyra AI; SQLite or PostgreSQL |
| `machina-agent` | 50051, 50052 | Per-host gRPC agent (TLS) for libvirt and eBPF ops |
| `machina-bpfd` | unix socket | Root eBPF datapath, telemetry, enforcement |
| `machina-cni` | - | Opt-in Kubernetes CNI |
| `machina-scx` | - | Optional sched_ext scheduler (kernel 6.12+) |

The daemon alone is a complete single-host manager. Add the controller and one agent per host for a fleet.

```mermaid
flowchart LR
  UI[Web UI / machinactl / aws CLI] --> D[machina-daemon :5092]
  D -->|proxy| C[machina-controller :5093]
  C -->|gRPC| A[machina-agent]
  A --> L[libvirt / KVM]
  A --> B[machina-bpfd]
  C --> DB[(SQLite or PostgreSQL)]
  C -->|/api/v1/transiva/*| T[Transiva / h2kvm]
```

## Cloud fabric (VPC forwarding)
The controller reconciles routes, peerings and network ACLs into per-host config (agent op `cloud.fabric.sync`); the agent programs an iptables chain and an nftables table `machina_cloud_acl`; peering reuses the `machina-wg` WireGuard overlay. Converges on change and every 30 s. Details: `docs/cloud-fabric.md`.

## eBPF
Everything that can drop traffic starts in observe mode and enforces only under a time-boxed lease. See `docs/ebpf/README.md`. Maturity: observability and enforcement are Preview per the README.
