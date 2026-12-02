# Renovate

Self-hosted [Renovate](https://docs.renovatebot.com/) bot run as a **periodic batch job** against GitLab/GitHub.
Image `ghcr.io/renovatebot/renovate` (major tag `45`, pin a full `x.y.z` for reproducibility).
No HTTP, no Traefik, no published ports. Homepage labels are present (no `siteMonitor`: nothing to probe).

## Usage

```sh
make renovate-setup          # creates renovate/.env, syncs DEFAULT_NETWORK_EXTERNAL, warns on empty token
# edit renovate/.env: RENOVATE_TOKEN, RENOVATE_ENDPOINT, RENOVATE_PLATFORM, RENOVATE_AUTODISCOVER_FILTER
make renovate-compose-up     # run the job once (Compose)
make renovate-stack-up       # run the job once (Swarm)
make renovate-debug | renovate-debug-logs | renovate-pull-images
```

`RENOVATE_TOKEN` is **never generated** and never printed: set it yourself in `renovate/.env` (gitignored). For Swarm, Make exports the root `.env`, so also put it there (`docker stack deploy` does not read `renovate/.env`).

Swarm `restart_policy.window` is set with `RENOVATE_RESTART_POLICY_WINDOW` (default `120s`).

## Scheduling

The service is one-shot: Swarm `restart_policy.condition=none` (Compose `restart: no`). Swarm has no native cron, so re-run the job with a host cron / Jenkins / CI schedule:

```sh
# crontab example: every day at 03:00
0 3 * * * cd /infra && make renovate-stack-recreate   # or: make renovate-compose-up
```

## Environment

| Key | Role |
|-----|------|
| `RENOVATE_PLATFORM`, `RENOVATE_ENDPOINT`, `RENOVATE_TOKEN` | forge, API URL, bot token |
| `RENOVATE_GIT_AUTHOR` | commit author |
| `RENOVATE_AUTODISCOVER`, `RENOVATE_AUTODISCOVER_FILTER` | repositories to process |
| `RENOVATE_LOG_LEVEL` | passed to the container as `LOG_LEVEL` |

Project-only keys also use the `RENOVATE_` prefix (`RENOVATE_IMAGE`, `RENOVATE_MEMORY_LIMIT`, ...). Renovate ignores unknown `RENOVATE_*` variables.

`env_file` / `environment`: `RENOVATE_ENV_FILE` (default `.env.example`, use `.env` in production; path relative to `renovate/`). `environment:` overrides the file. Swarm does not apply `env_file`: it uses the Make-exported root `.env` plus `environment:` interpolation.

## Base path

Not applicable (no HTTP, no Traefik); no `RENOVATE_BASE_PATH` key.

## Networks

Default: stack-local `renovate-network` with `DEFAULT_NETWORK_EXTERNAL=false` (created by Compose/Swarm). `make renovate-setup` upserts `DEFAULT_NETWORK_EXTERNAL` (`true` only for `dokploy-network`).

```sh
docker network create renovate-network --driver overlay   # optional pre-create
# join shared overlay: DEFAULT_NETWORK_NAME=dokploy-network DEFAULT_NETWORK_EXTERNAL=true
```

## Volumes

Compose key `cache` mounted at `/tmp/renovate` (`RENOVATE_CACHE_VOLUME_DIR`).

| Mode | `RENOVATE_CACHE_VOLUME_*` |
|------|---------------------------|
| Local named (default) | `EXTERNAL=false`, `TYPE=`, `OPTS=`, `PATH=` |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/renovate/cache` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/renovate` |
| External | `EXTERNAL=true`, `NAME` = existing volume |

```sh
docker volume create renovate_cache
docker volume create --driver local --opt type=nfs --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/renovate renovate_cache
```
