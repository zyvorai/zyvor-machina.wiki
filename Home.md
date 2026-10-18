# Machina

Machina is a private cloud for Linux hosts with KVM/libvirt. It is a handful of Rust services (daemon, controller, agent, eBPF daemon) plus a web UI, with an EC2-compatible API, a bare-metal provisioning pipeline, a VPC "cloud fabric" and a native eBPF datapath. Source-available under the Zyvor Production License v1.0 (free for non-production use; production use needs a subscription, see the repo `LICENSE`).

**For:** operators who want to run their own cloud on hardware they own (lab, branch, sovereign region, VMware or Nutanix exit).

## Quickstart (from the README)

```bash
git clone https://github.com/zyvorai/zyvor-machina.git machina && cd machina
./machinactl deploy        # deps, build, install, start, verify
# open https://<host>:5092 and sign in with a local (PAM) account
```
Requires 64-bit Linux with `/dev/kvm` and libvirt. Package installs create an admin user instead: `sudo machinactl show-login`.

## Pages
[[Install]] | [[Usage]] | [[Configuration]] | [[Architecture]] | [[Releases]] | [[Troubleshooting]] | [[Contributing]] | [[Related-Projects]]

Repo: https://github.com/zyvorai/zyvor-machina . This wiki is a summary; the repo `docs/` folder is the source of truth, including `docs/claims.md`, which records what has and has not been run on a real host.
