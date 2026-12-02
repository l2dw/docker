# n8n

n8n workflow automation with PostgreSQL. Services: `n8n` (`docker.n8n.io/n8nio/n8n`, port 5678, Traefik + Homepage) and `n8n-db` (`docker.io/library/postgres:16`, internal only).

## Usage

```sh
make n8n-setup          # creates n8n/.env, generates N8N_ENCRYPTION_KEY and N8N_DB_PASSWORD (never printed)
make n8n-stack-up       # Swarm
make n8n-compose-up     # Compose
make n8n-debug / n8n-debug-logs / n8n-pull-images
```

`docker stack deploy` does not read `.env` alone: use Make (it exports the root `.env`, interpolated through `environment:`).
Back up `N8N_ENCRYPTION_KEY`: losing it makes stored credentials unreadable.

## Files

| File | Role |
|------|------|
| `docker-compose.yml` | Full stack, Traefik (n8n) + Homepage |
| `compose.yml` | Full stack, Homepage only (no Traefik) |
| `n8n-compose.yml` | `n8n` service only |
| `db-compose.yml` | `n8n-db` service only |

Per-role files are not symlinked at the repo root. Root symlinks: `compose.yml`, `docker-compose.yml`.

## N8N_ prefix collision

`N8N_` is both this stack's env prefix and n8n's vendor prefix. `env_file` loads every key of the env file into the containers, so only harmless keys are defined (`N8N_IMAGE`, `N8N_DOMAIN`, `N8N_MEMORY_LIMIT`, ...). Vendor settings are wired explicitly in `environment:` (`N8N_HOST`, `N8N_PORT`, `N8N_PROTOCOL`, `N8N_PATH`, `WEBHOOK_URL`, `N8N_ENCRYPTION_KEY`, `DB_TYPE=postgresdb`, `DB_POSTGRESDB_*`). `N8N_PORT`, `N8N_PROTOCOL` and `N8N_ENCRYPTION_KEY` intentionally share the vendor meaning. `environment:` overrides `env_file`. Swarm uses Make export + `environment:` (not `env_file`).

Swarm `deploy.restart_policy.window` is set on every service and driven by `N8N_RESTART_POLICY_WINDOW` (default `120s`; `N8N_DB_RESTART_POLICY_WINDOW` for the database), so the restart counter only resets once a task stays up for that window. No service defines a `healthcheck:`, so there are no healthcheck keys.

## Env files

`N8N_ENV_FILE` and `N8N_DB_ENV_FILE` (default `.env.example`, relative to `n8n/`); set to `.env` in production. Secrets live only in the gitignored `n8n/.env`.

## Base path

n8n has `N8N_PATH`, but its docs warn it causes issues behind reverse proxies. Default `N8N_BASE_PATH=/n8n` (kept on purpose; n8n can be flaky behind reverse proxies, set it empty or `/` for host-only routing on a dedicated subdomain). `N8N_BASE_PATH` feeds both the Traefik `PathPrefix` and `N8N_PATH`; empty or `/` is always allowed. Set `N8N_DOMAIN`, `N8N_PROTOCOL` and `N8N_WEBHOOK_URL` to the public URL. `APP_NAME=n8n` scopes Traefik router/service names (Dokploy may override). `N8N_HOMEPAGE_URL` is empty by default.

## Networks

Default: stack-local `n8n-network` (`DEFAULT_NETWORK_EXTERNAL=false`); `make n8n-setup` upserts `DEFAULT_NETWORK_EXTERNAL` (`true` only for `dokploy-network`). To join the shared Traefik overlay set `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true`. Manual create: `docker network create n8n-network --driver overlay`.

## Volumes

| Key | Container path | Env |
|-----|----------------|-----|
| `data` | `/home/node/.n8n` | `N8N_DATA_VOLUME_*` |
| `db` | `/var/lib/postgresql/data` | `N8N_DB_VOLUME_*` |

| Mode | EXTERNAL | TYPE | OPTS | PATH |
|------|----------|------|------|------|
| Local named (default) | false | empty | empty | empty |
| Bind | false | none | bind | `/appdata/n8n` |
| NFS | false | nfs | `addr=nfs-host,rw,nfsvers=4` | `:/exports/n8n` |
| External | true | - | - | - (`NAME` must match) |

```sh
docker volume create n8n_data
docker volume create --driver local --opt type=nfs --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/n8n n8n_data
```
Same for `N8N_DB_VOLUME_*` / `n8n_db`.
