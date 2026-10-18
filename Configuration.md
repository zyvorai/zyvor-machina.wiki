# Configuration

Full reference: `docs/handbook/admin-configuration.md`. Daemon config is TOML at `/etc/machina/config.toml` (template `contrib/machina.toml`); the platform env file is `/etc/default/machina-platform` (mode 0600, generated on first install).

## Verified variables
| Variable | Component | Effect |
|---|---|---|
| `MACHINA_JWT_SECRET` | daemon | validates controller JWTs; random per start if unset |
| `MACHINA_DAEMON_SKIP_AUTH=1` | daemon | dev only, every request is admin |
| `MACHINA_PLATFORM_CONTROLLER_URL` | daemon | upstream controller for the proxy |
| `MACHINA_BPFD_SOCK` | daemon | bpfd socket, default `/run/machina-bpf/bpfd.sock` |
| `MACHINA_BACKUP_DIR` | daemon | backup directory override |
| `DATABASE_URL` | controller | default `sqlite:///var/lib/machina/controller.db`; `postgres://...` on the PostgreSQL build |
| `MACHINA_UPDATE_CHECK_URL` | controller | enables the update banner; unset means no outbound check |
| `MACHINA_AGENT_TOKEN` | agent/controller | shared agent token (joined hosts get their own) |
| `MACHINA_AGENT_LISTEN`, `MACHINA_AGENT_CONSOLE_LISTEN` | agent | listen addresses |
| `MACHINA_AGENT_TLS_CERT` / `_KEY` | agent | TLS for the agent |
| `MACHINA_FLUXVM_URL` | agent | lets the controller manage FluxVM VMs |
| `MACHINA_CONTROLLER_TLS_ADDR` | controller | join listener |
| `MACHINA_SECURITY_PROFILE=production` | controller | strict startup preflight |
| `MACHINA_API_KEY_MASTER_KEY_FILE` | controller | master key from a file |
| `MACHINA_JWT_PREVIOUS_SECRETS` | controller | JWT key rollover |
| `MACHINA_AUDIT_RETENTION_DAYS` | controller | bounded audit retention |
| `MACHINA_BPF_REQUIRED` | bpfd | bool (`true`); also `machina-bpfd --require-programs` |
| `MACHINA_TRANSIVA_URL` | controller | Transiva/h2kweb base URL, default `http://127.0.0.1:5070`, must be http(s) |
| `MACHINA_TRANSIVA_API_KEY`, `MACHINA_TRANSIVA_TIMEOUT_SECS` | controller | gateway credentials / timeout |
| `ATLAS_ENABLED=1` | | Atlas storage integration |

## Ports
`5092` daemon/web UI, `5093` controller, `50051`/`50052` agent gRPC and console proxy.

The handbook lists many more variables (BMC, mirrors for air-gapped installs, eBPF); check it rather than this table.
