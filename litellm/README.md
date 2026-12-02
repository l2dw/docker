# LiteLLM proxy

LLM gateway (OpenAI-compatible API, virtual keys, admin UI) — image `docker.litellm.ai/berriai/litellm-database:main-stable`, HTTP port 4000, backed by PostgreSQL (`litellm-db`).

| File | Content |
|---|---|
| `docker-compose.yml` | Full stack (Swarm / Make): Traefik + Homepage |
| `compose.yml` | Full stack without Traefik (Homepage kept) |
| `litellm-compose.yml` | `litellm` service only (Traefik + Homepage) |
| `db-compose.yml` | `litellm-db` service only |

```sh
make litellm-setup
make litellm-compose-up   # Docker Compose
make litellm-stack-up     # Docker Swarm
make litellm-debug
make litellm-debug-logs
```

`make litellm-setup` creates `litellm/.env` and generates the missing secrets (`LITELLM_DB_PASSWORD`, `LITELLM_MASTER_KEY` = `sk-…`, `LITELLM_SALT_KEY`). Never change `LITELLM_SALT_KEY` once provider keys are stored in the DB. It also syncs `DEFAULT_NETWORK_EXTERNAL` and warns if `LITELLM_DOMAIN` is still the placeholder. The admin UI is at `<base path>/ui` (log in with the master key); add models there (`STORE_MODEL_IN_DB=True`) or pass provider keys as environment variables.

## Env files

`LITELLM_ENV_FILE` / `LITELLM_DB_ENV_FILE` (default `.env.example`, relative to `litellm/`) are loaded via Compose `env_file`; use `.env` in production. The explicit `environment:` list overrides the file. `docker stack deploy` does not load `env_file` reliably: Swarm relies on Make exporting the env and on `environment:` interpolation — always deploy through `make litellm-stack-up`. `APP_NAME` (default `litellm`) scopes the Traefik router/service names; Dokploy may override it.

## Base path

LiteLLM supports a subpath through `SERVER_ROOT_PATH`, wired from `LITELLM_BASE_PATH` (default `/litellm`, also used in the Traefik `PathPrefix`). The prefix is kept (no `stripPrefix`): clients use `https://<domain>/litellm/v1`. For a dedicated subdomain set `LITELLM_BASE_PATH=` (empty, not `/`; empty falls back to `/` in the Traefik rule). Also update `LITELLM_HOMEPAGE_SITEMONITOR` accordingly.

## Networks

Default is the stack-local `litellm-network` (`DEFAULT_NETWORK_EXTERNAL=false`), created by Compose or Swarm. For the shared Dokploy network set `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true` (the setup target synchronizes the flag). Manual creation: `docker network create litellm-network --driver overlay` (Swarm) or without `--driver` (Compose bridge).

## Volumes

Compose volume key `db` (PostgreSQL data) mounts at `/var/lib/postgresql/data`; default named volume `litellm_db`. The proxy itself is stateless.

| Mode | Configuration |
|---|---|
| Local named | `LITELLM_DB_VOLUME_NAME=litellm_db`, `EXTERNAL=false`, TYPE/OPTS/PATH empty |
| Bind | `LITELLM_DB_VOLUME_TYPE=none`, `OPTS=bind`, `PATH=/appdata/litellm/db` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/litellm/db` |
| External | `LITELLM_DB_VOLUME_EXTERNAL=true`; create with `docker volume create litellm_db` |

NFS volume beforehand: `docker volume create --driver local --opt type=nfs --opt o=addr=nfs-host,rw,nfsvers=4 --opt device=:/exports/litellm/db litellm_db`.
