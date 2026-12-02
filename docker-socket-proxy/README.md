# Docker Socket Proxy

[Tecnativa docker-socket-proxy](https://github.com/Tecnativa/docker-socket-proxy) (`docker.io/tecnativa/docker-socket-proxy`, pinned `v0.5.0`): HAProxy in front of `/var/run/docker.sock` that only allows the Docker API sections enabled by env flags. The socket is mounted **read-only** (`:ro`). Listens on TCP **2375** (Docker API, not a web UI).

## Security (read first)

- **No Traefik, no published port by default.** Even a filtered Docker API is risky to expose. Clients reach it only on the stack overlay: `http://docker-socket-proxy:2375` (e.g. `DOCKER_HOST=tcp://docker-socket-proxy:2375`).
- Default profile is least privilege (read-only): `CONTAINERS=1 INFO=1 EVENTS=1 PING=1 VERSION=1`, everything else `0` (`POST=0` means GET/HEAD only).
- **Dokploy, Portainer and other managers need write operations** (`POST=1`, `IMAGES`, `NETWORKS`, `VOLUMES`, `SERVICES`, ...). Do NOT use this default profile for them.
- To publish anyway (not recommended; firewall it), uncomment the `ports:` block in the compose files and set `DOCKER_SOCKET_PROXY_PUBLISHED_PORT` / `_PORT_MODE` / `_PORT_PROTOCOL` (see `.env.example`).
- Placement: Swarm API endpoints (`SERVICES`, `TASKS`, `NODES`, `SWARM`) only work on a manager. Default constraint is `node.platform.os==linux`; set `DOCKER_SOCKET_PROXY_PLACEMENT_CONSTRAINTS=node.role==manager` when you enable them.

## Usage

```sh
make docker-socket-proxy-setup        # creates docker-socket-proxy/.env, syncs DEFAULT_NETWORK_EXTERNAL (no secrets)
make docker-socket-proxy-stack-up     # Swarm
make docker-socket-proxy-compose-up   # Compose
```

`docker stack deploy` does not read `.env` alone: use Make (it exports the root `.env`). Compose uses `env_file` (`DOCKER_SOCKET_PROXY_ENV_FILE`, default `.env.example`; use `.env` in production); `environment:` overrides the file. Swarm relies on Make export + `environment:` interpolation, not `env_file`.

Swarm `deploy.restart_policy.window` is set with `DOCKER_SOCKET_PROXY_RESTART_POLICY_WINDOW` (default `60s`).

Other targets: `docker-socket-proxy-pull-images`, `-stack-down|recreate|upgrade|logs|watch-logs`, `-debug`, `-debug-logs`, `-compose-down|restart|recreate|upgrade|logs|watch-logs`.

| File | Content |
|------|---------|
| `compose.yml` | Compose twin, Homepage labels, no Traefik |
| `docker-compose.yml` | Canonical (Make/Swarm), Homepage labels; no Traefik by design (identical to `compose.yml`) |

Root `compose.yml` / `docker-compose.yml` are symlinks into `docker-socket-proxy/`. Single service: no per-role compose files.

## Base path

Not applicable (no HTTP ingress, no Traefik). `APP_NAME` is listed for Dokploy but unused by labels.

## Homepage

Labels are present in both files; `DOCKER_SOCKET_PROXY_HOMEPAGE_URL` is empty and no `siteMonitor` is set (TCP API, nothing safe to probe over HTTP).

## Networks

Default: stack-local `docker-socket-proxy-network`, `DEFAULT_NETWORK_EXTERNAL=false` (created by Swarm/Compose). `make docker-socket-proxy-setup` upserts `DEFAULT_NETWORK_EXTERNAL` (`true` only when the name is `dokploy-network`). Consumers must join the same network:

```sh
docker network create docker-socket-proxy-network --driver overlay --attachable   # optional, pre-create (Swarm)
# Join a shared overlay instead:
# DEFAULT_NETWORK_NAME=dokploy-network
# DEFAULT_NETWORK_EXTERNAL=true
```

## Volumes

No data volume: the only mount is the host Docker socket (`DOCKER_SOCKET_PROXY_DOCKER_SOCKET`, default `/var/run/docker.sock`) bind-mounted read-only to `/var/run/docker.sock`. The proxy is stateless, so the local / bind / NFS / external volume recipes do not apply. For rootless Docker or Podman, point `DOCKER_SOCKET_PROXY_DOCKER_SOCKET` at the right socket path.
