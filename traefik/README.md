# Traefik

Shared ingress (HTTP/HTTPS reverse proxy) for the Swarm / Compose nodes, with a `traefik-certs-dumper` sidecar that exports ACME certificates as files.

| File | Content |
|---|---|
| `docker-compose.yml` | Canonical stack (Make / Swarm): dashboard router + shared middlewares (Traefik labels) + Homepage |
| `compose.yml` | Twin without Traefik labels (Homepage kept) |

```sh
make traefik-setup
make traefik-compose-up   # Docker Compose
make traefik-stack-up     # Docker Swarm
make traefik-debug
make traefik-debug-logs
```

`make traefik-setup` creates `traefik/.env`, syncs `DEFAULT_NETWORK_EXTERNAL` and warns about placeholder `TRAEFIK_EMAIL` / `TRAEFIK_DOMAIN` and an empty `TRAEFIK_BASIC_AUTH_CREDENTIALS` (htpasswd hash, secret: set it only in `traefik/.env`, doubling every `$`). `TRAEFIK_EMAIL` is mandatory (ACME).

Shared middlewares defined by the labels: `redirect-to-websecure`, `redirect-to-https`, `forward-https-headers`, `basic-auth` (more in `etc/traefik/rules/`, mounted in the `rules` volume).

## Env files

`TRAEFIK_ENV_FILE` (default `.env.example`, relative to `traefik/`) is loaded via Compose `env_file`; use `.env` in production. `environment:` overrides the file. `docker stack deploy` does not load `env_file` reliably: Swarm relies on Make exporting the env and on `environment:` interpolation, so deploy with `make traefik-stack-up`. `APP_NAME` (default `traefik`) scopes the router/service names. The certs dumper has no env of its own.

## Base path

The dashboard supports a base path (`--api.basePath`, wired from `TRAEFIK_BASE_PATH`, default `/traefik`, also used in the router `PathPrefix`). Empty or `/` = Host only.

## Networks

**Exception to the stack-local default:** Traefik owns the shared ingress overlay, so `DEFAULT_NETWORK_NAME=dokploy-network` with `DEFAULT_NETWORK_EXTERNAL=true` (the setup target keeps the flag in sync). The overlay must exist before deploy (Dokploy creates it, or `docker network create dokploy-network --driver overlay --attachable`). For an isolated test stack set `DEFAULT_NETWORK_NAME=traefik-network` and `DEFAULT_NETWORK_EXTERNAL=false` (also adjust `TRAEFIK_PROVIDERS_*_NETWORK`).

## Volumes

| Key | Container path | Default volume name |
|---|---|---|
| `config` | `/etc/traefik` | `traefik_config` |
| `logs` | `/var/log/traefik` | `traefik_logs` |
| `certificates` | `/etc/traefik/certificates` (dumper: `/etc/certificates`) | `traefik_certificates` |
| `rules` | `/etc/traefik/rules` | `traefik_rules` |

Each volume `<K>` is configured by `TRAEFIK_<K>_VOLUME_NAME|EXTERNAL|DRIVER|TYPE|OPTS|PATH|DIR`:

| Mode | Configuration |
|---|---|
| Local named | defaults, TYPE/OPTS/PATH empty |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/traefik/<k>` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/traefik/<k>` |
| External | `EXTERNAL=true`; create with `docker volume create traefik_<k>` |

NFS example: `docker volume create --driver local --opt type=nfs --opt o=addr=nfs-host,rw,nfsvers=4 --opt device=:/exports/traefik/certificates traefik_certificates`.

## Migration from the previous layout

- Volume mounts moved from `TRAEFIK_*_DIR` (named-or-bind shorthand) to `driver_opts`: a former `TRAEFIK_CONFIG_DIR=/host/path` becomes `TRAEFIK_CONFIG_VOLUME_TYPE=none`, `..._OPTS=bind`, `..._PATH=/host/path`. Default volume names are unchanged.
- Renamed keys: `TRAEFIK_REPLICAS` → `TRAEFIK_DEPLOY_REPLICAS`, `TRAEFIK_DEPLOY_CONSTRAINTS` → `TRAEFIK_PLACEMENT_CONSTRAINTS`, `HOMEPAGE_*` → `TRAEFIK_HOMEPAGE_*`, `HTTP_PROXY|HTTPS_PROXY|NO_PROXY` → `TRAEFIK_HTTP_PROXY|TRAEFIK_HTTPS_PROXY|TRAEFIK_NO_PROXY`. `homepage.href` now comes from `TRAEFIK_HOMEPAGE_URL` (empty by default).
- `restart_policy` is now `any` with a `120s` window (was `on-failure`); memory limit `1G` is enforced.
- `x-pull-policy` removed: use `make traefik-pull-images` / `make traefik-stack-upgrade`.
- Targets `*-watch-logs` / `*-compose-upgrade` / `*-compose-recreate` were dropped from the stack Makefile (use `*-stack-upgrade`, `*-stack-recreate`).

## Provider endpoints (Traefik v3)

- Local socket must be `unix:///var/run/docker.sock` (bare `/var/run/docker.sock` fails with `unable to parse docker host`).
- Remote Docker API: `tcp://host:2376` plus TLS:
  - `TRAEFIK_PROVIDERS_SWARM_TLS_CA`
  - `TRAEFIK_PROVIDERS_SWARM_TLS_CERT`
  - `TRAEFIK_PROVIDERS_SWARM_TLS_KEY`
- Flags are `--providers.swarm.tls.*` (not `endpoint.tls.*`).
- Do not pack multiple flags into one `TRAEFIK_COMMAND=` value — Compose passes it as a single argv.

Example: [docs/otspace/.env.atelier](../docs/otspace/.env.atelier).

Verify PEM pair before redeploy:

```sh
openssl x509 -in /shares/certs/docker-tls/ca.pem -noout -subject
openssl x509 -in /shares/certs/docker-tls/atelier-1-cert.pem -noout -subject
openssl rsa -in /shares/certs/docker-tls/client-key.pem -noout -check
# cert and key must match:
openssl x509 -noout -modulus -in /shares/certs/docker-tls/atelier-1-cert.pem | openssl md5
openssl rsa -noout -modulus -in /shares/certs/docker-tls/client-key.pem | openssl md5
```
