# Troubleshooting

From `docs/handbook/troubleshooting.md`. Start with `./machinactl doctor` and `./machinactl health`.

| Symptom | Fix |
|---|---|
| Build fails on pam-sys / "libclang not found" | install clang/llvm, `export LIBCLANG_PATH="$(llvm-config --libdir)"` |
| `cargo build` fails on macOS (libvirt headers) | expected: Rust workspace builds on Linux only; use `./scripts/deploy-remote.sh USER@HOST --remote-build` |
| `install` says `target/release/machina-daemon` not found | run `./machinactl build` first, or `./machinactl deploy` |
| daemon fails at start | check `journalctl -u machina-daemon -n 100`; libvirtd must run; a malformed `/etc/machina/config.toml` aborts startup; TLS cert/key must exist (`./machinactl tls`) |
| port 5092 in use | `sudo ss -ltnp \| grep 5092`; stop the other process or change `[daemon] port` |
| TLS error from curl | default cert is self-signed; use `curl -sk` or install a CA-signed cert |
| connection refused remotely | host firewall; open 5092 |
| login fails with correct Linux credentials | check `[auth].pam_service` (default `sshd`) |
| jsdom web tests fail | they need Node 22 (changelog) |
| Transiva gateway errors | check `MACHINA_TRANSIVA_URL`, `MACHINA_TRANSIVA_API_KEY` and h2kweb health (message in `controller/src/api/transiva.rs`) |

See also `docs/handbook/runbook.md` and `docs/handbook/faq.md`.
