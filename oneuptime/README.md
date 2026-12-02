# OneUptime

OneUptime: observability, status page and incident management (self-hosted, official images `oneuptime/*` **18.1.0**).

> **Heavy stack.** This is the heaviest alternative to Kibana/ELK-style tooling in this repo: six containers, three datastores (PostgreSQL, Valkey, ClickHouse). Plan for **several GB of RAM**: the default memory limits add up to 7.5 GB (app 2G, ClickHouse 2G, PostgreSQL 1G, Valkey 1G, probe 1G, ingress 512M; actual use depends on load) plus SSD-backed disk for ClickHouse. Do not run it on a small VPS.

## Usage

```sh
make oneuptime-setup          # creates oneuptime/.env, generates secrets with openssl rand -hex 32 (never printed)
make oneuptime-stack-up       # Swarm
make oneuptime-compose-up     # Compose
make oneuptime-debug / oneuptime-debug-logs / oneuptime-pull-images
```

`docker stack deploy` does not read `.env` alone: use Make (it exports the root `.env`, interpolated through `environment:`). `oneuptime-setup` is a prerequisite of both `oneuptime-stack-up` and `oneuptime-compose-up`.

Set `ONEUPTIME_DOMAIN` (and `ONEUPTIME_HTTP_PROTOCOL=https` with `ONEUPTIME_TLS_ENABLED=true` behind TLS) in `oneuptime/.env` before the first start. `oneuptime.example.com` is a placeholder. After startup, open the public URL and register the first user (the first account becomes the instance admin).

Back up `ONEUPTIME_ENCRYPTION_SECRET` and `ONEUPTIME_SECRET`: losing them makes stored data unreadable. `ONEUPTIME_DB_PASSWORD` is only applied by PostgreSQL when the data volume is first initialised.

## Services (reduced to what is required)

Derived from the official `docker-compose.base.yml` / `config.example.env` (OneUptime/oneuptime, release 18.1.0) and cross-checked against the Dokploy `oneuptime` blueprint.

| Service | Image | Role | Memory limit |
|---------|-------|------|--------------|
| `oneuptime` | `oneuptime/app:18.1.0` | UI, API, workers, telemetry ingestion (port 3002) | 2G |
| `oneuptime-ingress` | `oneuptime/nginx:18.1.0` | nginx gateway (port 7849) + cert/status sidecar. **Only service exposed through Traefik** | 512M (nginx + Node.js sidecar) |
| `oneuptime-probe` | `oneuptime/probe:18.1.0` | Runs monitors (HTTP, ping, ...). Without a probe no monitor is checked | 1G (upstream allows synthetic monitors up to 1.5 GB RSS; lower it if you do not use them) |
| `oneuptime-db` | `postgres:15` | Metadata (internal only) | 1G |
| `oneuptime-valkey` | `valkey/valkey:9.1-alpine` | Cache and BullMQ queues, no persistence, `noeviction` (internal only) | 1G (`maxmemory` 768mb must stay below the limit) |
| `oneuptime-clickhouse` | `clickhouse/clickhouse-server:26.7.38.18` | Logs, metrics, traces (internal only) | 2G (practical minimum, raise for real telemetry volume) |

Not deployed (optional upstream services): `global-runner` (runbook / AI code-fix runner; the app is told `GLOBAL_RUNNER_REPLICAS=0` so no orphan runner row is listed), `probe-2`, `clamav` (malware scan profile), `home` (marketing site, billing only), `fluentd`/`fluent-bit`, `e2e`, `test-server`. The Dokploy blueprint (11.5.6) predates Valkey (it uses Redis 7); current upstream replaced Redis by Valkey (`VALKEY_*` keys, `REDIS_*` kept as deprecated fallbacks), so this stack follows upstream.

The ingress gets the network alias `ingress`: the nginx `server_name` is `localhost ingress ${HOST}`, so the probe reaches it as `http://ingress:7849`. If you join a shared overlay (`dokploy-network`), make sure no other service uses the alias `ingress`.

## Files

| File | Role |
|------|------|
| `docker-compose.yml` | Full stack, Traefik (ingress) + Homepage |
| `compose.yml` | Full stack, Homepage only (no Traefik) |
| `oneuptime-compose.yml` | `oneuptime` (app) service only |
| `ingress-compose.yml` | `oneuptime-ingress` only (Traefik + Homepage) |
| `probe-compose.yml` | `oneuptime-probe` only |
| `db-compose.yml` | `oneuptime-db` only |
| `valkey-compose.yml` | `oneuptime-valkey` only |
| `clickhouse-compose.yml` | `oneuptime-clickhouse` only |
| `clickhouse/*.xml` | ClickHouse drop-ins (single-node cluster + embedded Keeper, insert batching, memory bounds, system-log TTL, logger level), copied from upstream `Clickhouse/` |

Per-role files are not symlinked at the repo root and do not carry `depends_on` (the full files list them in short form, which orders startup in Compose without waiting for health; Swarm ignores it, restarts plus `restart_policy.window` cover start order). Root symlinks: `README.md`, `compose.yml`, `docker-compose.yml`.

ClickHouse XML files are mounted as Docker `configs:` (`file: ./clickhouse/...`). Swarm configs are immutable: after editing an XML file, bump `ONEUPTIME_CLICKHOUSE_CONFIG_VERSION` (`v1` to `v2`) and redeploy.

## ONEUPTIME_ prefix collision

`ONEUPTIME_` is both this stack's env prefix and OneUptime's own prefix for a few vendor keys. `env_file` loads every key of the env file into the containers, so only `ONEUPTIME_SECRET` (identical meaning) is shared; `ONEUPTIME_URL`, `ONEUPTIME_HTTP_PORT`, `ONEUPTIME_EDITION`, `ONEUPTIME_RUNNER_*` are deliberately never defined. Vendor settings are wired explicitly in `environment:` (`HOST`, `HTTP_PROTOCOL`, `DATABASE_*`, `VALKEY_*`, `CLICKHOUSE_*`, `ENCRYPTION_SECRET`, `REGISTER_PROBE_KEY`, `PROBE_KEY`, ...). Any other documented vendor key (see upstream `config.example.env`) can be added to the env file referenced by `ONEUPTIME_ENV_FILE` (Compose only) or to `environment:`.

## Env files

`ONEUPTIME_ENV_FILE`, `ONEUPTIME_INGRESS_ENV_FILE`, `ONEUPTIME_PROBE_ENV_FILE`, `ONEUPTIME_DB_ENV_FILE`, `ONEUPTIME_VALKEY_ENV_FILE`, `ONEUPTIME_CLICKHOUSE_ENV_FILE` (default `.env.example`, relative to `oneuptime/`); set to `.env` in production. Secrets live only in the gitignored `oneuptime/.env` (and the root `.env` if present); with `.env` as `env_file` they are loaded into every container using it. `environment:` overrides the file. Swarm uses Make export + `environment:` (not `env_file`).

## Restart window and healthchecks

`deploy.restart_policy.window` is set on every service: `300s` for app, PostgreSQL and ClickHouse (migrations, cold start), `120s` for ingress, probe and Valkey (`ONEUPTIME_<ROLE>_RESTART_POLICY_WINDOW`). Every service has a healthcheck with `interval`, `timeout`, `retries` and `start_period` all env-driven (`ONEUPTIME_<ROLE>_HEALTHCHECK_*`; app: `ONEUPTIME_HEALTHCHECK_*`). Probes: `curl` against `/status/ready` (app, ingress, probe), `pg_isready` (PostgreSQL), `valkey-cli ping`, `clickhouse-client` (as in the upstream compose files).

## Base path

OneUptime documents no base path / subpath setting, so subpath deployment is unsupported. `ONEUPTIME_BASE_PATH=/` (host-only routing on a dedicated subdomain); it only feeds the Traefik `PathPrefix`. `APP_NAME=oneuptime` scopes Traefik router/service names (Dokploy may override). `ONEUPTIME_HOMEPAGE_URL` is empty by default. Traefik targets the ingress container port `7849` over plain HTTP (OTLP over gRPC to the public host needs HTTP/2 and is not covered by this HTTP router). `ONEUPTIME_TRUSTED_PROXY_HOPS=2` counts nginx ingress + Traefik; adjust if you add a CDN.

## Networks

Default: stack-local `oneuptime-network` (`DEFAULT_NETWORK_EXTERNAL=false`); `make oneuptime-setup` upserts `DEFAULT_NETWORK_EXTERNAL` (`true` only for `dokploy-network`). To join the shared Traefik overlay set `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true`. Manual create: `docker network create oneuptime-network --driver overlay`. PostgreSQL, Valkey and ClickHouse publish no ports; no service of this stack publishes a host port.

## Volumes

| Key | Container path | Env |
|-----|----------------|-----|
| `db` | `/var/lib/postgresql/data` | `ONEUPTIME_DB_VOLUME_*` |
| `clickhouse` | `/var/lib/clickhouse` | `ONEUPTIME_CLICKHOUSE_VOLUME_*` |

Valkey has no volume (no persistence by design).

| Mode | EXTERNAL | TYPE | OPTS | PATH |
|------|----------|------|------|------|
| Local named (default) | false | empty | empty | empty |
| Bind | false | none | bind | `/appdata/oneuptime/db` |
| NFS | false | nfs | `addr=nfs-host,rw,nfsvers=4` | `:/exports/oneuptime/db` |
| External | true | - | - | - (`NAME` must match) |

```sh
docker volume create oneuptime_db
docker volume create --driver local --opt type=nfs --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/oneuptime/db oneuptime_db
```
Same for `ONEUPTIME_CLICKHOUSE_VOLUME_*` / `oneuptime_clickhouse`. Databases on NFS are discouraged (ClickHouse and PostgreSQL need fast local storage).
