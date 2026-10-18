# Install

Source: `docs/INSTALL.md` and the README. Three routes, all from the same release assets (each release ships `SHA256SUMS` and a CycloneDX SBOM):

| You have | Use |
|---|---|
| `.deb` / `.rpm` files | Packages |
| Air-gapped host | Offline bundle tarball |
| Source tree | `./machinactl deploy` |

Verify first: `sha256sum -c SHA256SUMS --ignore-missing`

## Packages

| Package | Contains |
|---|---|
| `machina` | daemon, web UI, `machinactl`, backup timer |
| `machina-controller` | fleet control plane |
| `machina-agent` | agent + `machina-bpfd` (eBPF datapath) |

A single host needs all three; a fleet is one controller plus an agent per compute node.

```bash
sudo apt install ./machina_*_amd64.deb ./machina-controller_*_amd64.deb ./machina-agent_*_amd64.deb   # Debian/Ubuntu
sudo dnf install ./machina-*.rpm                                                                       # RHEL family/Fedora
sudo cat /etc/machina/INITIAL_ADMIN_PASSWORD     # sign in as admin
```
Open `https://<host>:5092` (self-signed certificate until you install your own). `MACHINA_NO_START=1` skips starting services.

## Offline bundle
```bash
tar xzf machina-*-linux-amd64.tar.gz && cd machina-*-linux-amd64
sudo ./install.sh --all            # or --daemon / --controller / --agent
```
It never installs OS packages; it reports what is missing. `--uninstall [--purge]` removes it.

## Preflight
`machina-preflight` (also `machinactl preflight`) checks virtualisation, `/dev/kvm`, libvirt/QEMU, BTF, cgroup v2, ports, disk, memory. Options in the docs: `--role agent|controller|daemon`, `--json`, `--fix`.

## Adding a node
`sudo machina-agent join --controller https://<controller-host>:5093 --token <enrollment-token>` (see `docs/INSTALL.md` and `docs/QUICKSTART.md`).

## Requirements (README)
x86_64 or aarch64 Linux, VT-x/AMD-V, libvirt. eBPF: kernel with BTF and cgroup v2; 6.6+ for TCX, 6.12+ for sched_ext. Release packages cover amd64 and arm64.
