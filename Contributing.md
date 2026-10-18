# Contributing

From `CONTRIBUTING.md` and `CLAUDE.md`.

- Open an issue before a large PR.
- The Rust workspace needs Linux libvirt headers; build on Linux or use `./scripts/deploy-remote.sh HOST --remote-build`. The web UI builds on macOS.
- Gates CI runs:
```bash
make fmt-check && make lint && make test
cd web && npm install && npm run build && npm test
./scripts/add-spdx.py --check
```
- eBPF: `make bpf-deps`, `sudo make bpf-test`.
- Single crate: `cargo test -p machina-controller`.
- New source files carry the SPDX header written by `./scripts/add-spdx.py`.
- Contributions are under the Zyvor Production License v1.0. Report vulnerabilities privately per `SECURITY.md`.
- Day-one guide: `docs/ENGINEERING_ONBOARDING.md`.
