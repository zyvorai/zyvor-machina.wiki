# Usage

All commands below appear in the README or `docs/`. Run `./machinactl` without arguments for the full list.

```bash
./machinactl deploy            # deps, build, install, start, verify
./machinactl doctor            # host readiness
./machinactl health            # service, API, libvirt, disk, backup timer (exit 0/1/2)
./machinactl status
journalctl -u machina-daemon -f --no-hostname
sudo machinactl show-login     # URL and generated admin login (package installs)
```

## Remote deploy from a laptop
```bash
./scripts/deploy-remote.sh user@host                  # daemon and web UI
./scripts/deploy-remote.sh user@host --platform       # plus controller and agent
./scripts/deploy-remote.sh user@host --remote-build   # compile only
```

## Database
```bash
sudo machinactl db setup pod --migrate     # managed PostgreSQL 16 in Podman, copies SQLite data
sudo machinactl db status
sudo machinactl db backup
```
SQLite is the default; the README states a PostgreSQL controller managing real hosts has not been run yet.

## EC2-compatible API
The controller answers EC2, Auto Scaling, ELBv2 and CloudWatch-style queries with SigV4 on `http://127.0.0.1:5093/ec2` (loopback; tunnel with ssh from elsewhere). Create an access key through the daemon, then:
```bash
export AWS_ACCESS_KEY_ID=... AWS_SECRET_ACCESS_KEY=... AWS_DEFAULT_REGION=machina
aws --endpoint-url http://127.0.0.1:5093/ec2 ec2 run-instances --image-id <ImageId> --count 3
aws --endpoint-url http://127.0.0.1:5093/ec2 ec2 describe-instances
```
Implemented and unit-tested; not every action has been run with a stock client (`docs/cloud-ec2-api.md`).

## Bare metal
`machinactl metal ...`, `machinactl bootstrap`, `machinactl host add --file ... --parallel`, and `metal bmc-set` exist; see `docs/baremetal-provisioning.md`. Verified on VMs and BMC emulators only, not physical servers.

## Transiva gateway
Controller routes `/api/v1/transiva/{status,providers,migrations/preview,submit,batch}` forward to Transiva/h2kvm. See [[Related-Projects]]. Not run against a live h2kweb (claim C54).
