# Related Projects

Machina is the platform layer of a family of Zyvor projects.

```mermaid
flowchart LR
  CH[Chimera simulator] --> TR
  NX[Nutanix / vSphere] --> TR[Transiva: exports, dashboard]
  TR --> H[h2kvm: fix and convert]
  H --> G[guestkit: inspection engine]
  H --> LV[libvirt / KubeVirt]
```

- [Chimera](https://github.com/zyvorai/chimera): simulator used to test the Nutanix path.
- [Transiva](https://github.com/zyvorai/zyvor-transiva): exports VMs from Nutanix and vSphere; has a dashboard. Machina's controller forwards to it via `/api/v1/transiva/*` ([[Configuration]]).
- [h2kvm](https://github.com/zyvorai/h2kvm): fixes and converts exported VMs; can emit libvirt domain XML for a Machina host.
- [guestkit](https://github.com/zyvorai/guestkit): inspection engine; Machina uses it for Boot Doctor and in-guest policy.
- libvirt / KubeVirt: where converted VMs land. Machina is the libvirt host side ([[Architecture]]).
- [Kryton](https://github.com/zyvorai/zyvor-kryton) and Machina ([this repo](https://github.com/zyvorai/zyvor-machina)): machines/platform.
- [Zorvia](https://github.com/zyvorai/zyvor-zorvia) and [Kairon](https://github.com/zyvorai/zyvor-kairon): the Kubernetes side.

Honest status: the Nutanix to Machina path was tested through export, convert and a plain libvirt/KVM and KubeVirt boot against Chimera's simulator; Machina itself was not used in that test (`docs/guides/leave-nutanix.md`). The README's own product table also lists Atlas (storage) and hyper2kvm, which this wiki does not cover.
