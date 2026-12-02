# hyperdx

HyperDX / ClickStack observability (logs, traces, metrics, session replay). Services:

| Service | Image | Role | Exposure |
|---------|-------|------|----------|
| `hyperdx` | `docker.io/hyperdx/hyperdx:2.47.0` | App + API + UI (port 8080, API 8000, OpAMP 4320) | Traefik HTTP + Homepage |
| `hyperdx-mongo` | `docker.io/library/mongo:8.0.38` | App metadata (users, teams, dashboards) | overlay only |
| `hyperdx-clickhouse` | `docker.io/clickhouse/clickhouse-server:26.3.77.6-alpine` | Telemetry storage | overlay only |
| `hyperdx-otel-collector` | `docker.io/clickhouse/clickstack-otel-collector:2.47.0` | OTLP ingest, configured by the app over OpAMP | published `4317` (gRPC) / `4318` (HTTP) |

## Usage

```sh
make hyperdx-setup        # creates hyperdx/.env, generates the 3 secrets with openssl rand -hex 32 (never printed)
make hyperdx-stack-up     # Swarm
make hyperdx-compose-up   # Compose
make hyperdx-debug / hyperdx-debug-logs / hyperdx-pull-images
```

`hyperdx-setup` is a prerequisite of both `hyperdx-stack-up` and `hyperdx-compose-up`. Then set `HYPERDX_DOMAIN` and `HYPERDX_APP_URL` (public URL, no port) in `hyperdx/.env`. `docker stack deploy` does not read `.env` alone: use Make (it exports the env, interpolated through `environment:`).

Secrets (`HYPERDX_SESSION_SECRET`, `HYPERDX_TOKEN_ENCRYPTION_KEY`, `HYPERDX_CLICKHOUSE_PASSWORD`) live only in the gitignored `hyperdx/.env`. Back them up: the ClickHouse password is stored in the ClickHouse volume at first init (changing it later requires a matching change inside ClickHouse); losing the token key makes stored Slack/OAuth tokens unreadable.

## Files

| File | Role |
|------|------|
| `docker-compose.yml` | Full stack, Traefik (hyperdx) + Homepage |
| `compose.yml` | Full stack, Homepage only (no Traefik) |
| `hyperdx-compose.yml` | `hyperdx` service only |
| `mongo-compose.yml` | `hyperdx-mongo` service only |
| `clickhouse-compose.yml` | `hyperdx-clickhouse` service only |
| `otel-collector-compose.yml` | `hyperdx-otel-collector` service only |
| `clickhouse-config.xml` | ClickHouse `config.d` drop-in (custom settings prefix `hyperdx`, memory caps) |

Per-role files are not symlinked at the repo root. Root symlinks: `README.md`, `compose.yml`, `docker-compose.yml`.

## OTLP ingestion (must be protected)

The collector publishes `4317` (gRPC) and `4318` (HTTP) as TCP (long-form `ports:`, env: `HYPERDX_OTLP_GRPC_PUBLISHED_PORT`, `HYPERDX_OTLP_HTTP_PUBLISHED_PORT`, `HYPERDX_OTLP_PORT_MODE`). These ports are NOT behind Traefik. Do not expose them to the Internet unprotected: restrict them with a firewall / private network and send the ingestion API key (HyperDX UI, Team Settings) in the `authorization` header; the app pushes the keys to the collector over OpAMP and enforces them when collector authentication is enabled for the team. Verify enforcement on your version before opening the ports.

Quick test: `curl -i -X POST http://<host>:4318/v1/logs -H 'content-type: application/json' -H 'authorization: <ingestion api key>' -d '{"resourceLogs":[]}'`.

## HYPERDX_ prefix collision

`HYPERDX_` is both this stack's env prefix and the vendor's. `env_file` loads every key of the env file into the containers, so the shared keys intentionally keep the vendor meaning (`HYPERDX_APP_URL`, `HYPERDX_API_PORT`, `HYPERDX_OPAMP_PORT`, `HYPERDX_LOG_LEVEL`, `HYPERDX_OTEL_EXPORTER_CLICKHOUSE_DATABASE`, `HYPERDX_OTEL_EXPORTER_CREATE_LEGACY_SCHEMA`); `HYPERDX_IMAGE` is overwritten by the image entrypoint. Vendor settings are wired explicitly in `environment:` (`FRONTEND_URL`, `MONGO_URI`, `EXPRESS_SESSION_SECRET`, `TOKEN_ENCRYPTION_KEY`, `SERVER_URL`, `DEFAULT_CONNECTIONS`, `DEFAULT_SOURCES`, `CLICKHOUSE_*`, `OPAMP_SERVER_URL`, ...). `environment:` overrides `env_file`. Swarm uses Make export + `environment:` (not Compose `env_file`).

`DEFAULT_CONNECTIONS` / `DEFAULT_SOURCES` pre-provision the ClickHouse connection and the log/trace/metric/session sources (legacy schema, `HYPERDX_OTEL_EXPORTER_CREATE_LEGACY_SCHEMA=true`, as in the official compose).

## Env files

`HYPERDX_ENV_FILE`, `HYPERDX_MONGO_ENV_FILE`, `HYPERDX_CLICKHOUSE_ENV_FILE`, `HYPERDX_OTEL_COLLECTOR_ENV_FILE` (default `.env.example`, relative to `hyperdx/`); set them to `.env` in production.

## Base path

Not supported: HyperDX reads its base path at Next.js build time (`NEXT_PUBLIC_HYPERDX_BASE_PATH`), so the prebuilt image cannot be served under a subpath. Default `HYPERDX_BASE_PATH=/` (Host-only routing on a dedicated subdomain); no `stripPrefix`. `APP_NAME=hyperdx` scopes Traefik router/service names (Dokploy may override). `HYPERDX_HOMEPAGE_URL` is empty by default.

## Resources and startup

Memory limits: ClickHouse 2G (query + merge memory; `clickhouse-config.xml` caps the server at 1.5 GiB), hyperdx 1G (Node API + Next.js + alert task), mongo 1G (WiredTiger cache 0.25 GB), collector 512M (batching exporter). Raise them with `HYPERDX_*_MEMORY_LIMIT` for heavy ingestion.

Swarm ignores `depends_on`, so the app and the collector retry until MongoDB/ClickHouse are healthy: restarts are unlimited (`condition: any`, no `max_attempts`). `restart_policy.window` is 300s for hyperdx/mongo/clickhouse and 120s for the collector. Healthchecks (all four timings env-driven, `HYPERDX_*_HEALTHCHECK_*`): hyperdx = node probe of API `/health` (as in the image), mongo = `mongosh` ping, clickhouse = `wget` `/ping`, collector = `wget` `:13133` (health_check extension). MongoDB has no authentication (same as the official compose): it is reachable only on the stack overlay, never publish it.

The ClickHouse config drop-in is a Compose/Swarm `config`. Swarm configs are immutable: after editing `clickhouse-config.xml`, bump `HYPERDX_CLICKHOUSE_CONFIG_NAME` (`..._v2`) and redeploy.

## Networks

Default: stack-local `hyperdx-network` (`DEFAULT_NETWORK_EXTERNAL=false`); `make hyperdx-setup` upserts `DEFAULT_NETWORK_EXTERNAL` (`true` only for `dokploy-network`). To join the shared Traefik overlay set `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true`. Manual create: `docker network create hyperdx-network --driver overlay`.

## Volumes

| Key | Container path | Env |
|-----|----------------|-----|
| `mongo` | `/data/db` | `HYPERDX_MONGO_VOLUME_*` |
| `clickhouse` | `/var/lib/clickhouse` | `HYPERDX_CLICKHOUSE_VOLUME_*` |

| Mode | EXTERNAL | TYPE | OPTS | PATH |
|------|----------|------|------|------|
| Local named (default) | false | empty | empty | empty |
| Bind | false | none | bind | `/appdata/hyperdx/clickhouse` |
| NFS | false | nfs | `addr=nfs-host,rw,nfsvers=4` | `:/exports/hyperdx/clickhouse` |
| External | true | - | - | - (`NAME` must match) |

```sh
docker volume create hyperdx_clickhouse
docker volume create --driver local --opt type=nfs --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/hyperdx/clickhouse hyperdx_clickhouse
```
Same for `HYPERDX_MONGO_VOLUME_*` / `hyperdx_mongo`. Bind/NFS paths for ClickHouse must be writable by uid 101.
