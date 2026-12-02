# Coinio

Self-hosted subscription ledger. Image `ghcr.io/yakupemreyerli/coinio:latest`, HTTP port 8080, persistent data at `/data`.

```sh
make coinio-setup
make coinio-compose-up   # Docker Compose
make coinio-stack-up     # Docker Swarm
make coinio-debug
make coinio-debug-logs
```

The setup creates `coinio/.env`. Set `COINIO_ENV_FILE=.env`, the domain and `COINIO_PUBLIC_URL` to the HTTPS origin when using a public reverse proxy. `environment:` values override the env file. Make loads `coinio/.env` for Compose and Swarm; direct `docker stack deploy` does not load it automatically. `APP_NAME` scopes Traefik router/service names.

## Base path

Subpath deployment is not documented as supported; use a host name at `/`.

## Networks

Default is the stack-local `coinio-network` (`DEFAULT_NETWORK_EXTERNAL=false`), created by Compose or Swarm. For the shared Dokploy network set `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true`; the setup target synchronizes the flag. A custom local Compose bridge can be created with `docker network create coinio-network`.

## Volumes

Compose volume key `data` mounts at `/data`; defaults to named volume `coinio_data`.

| Mode | Configuration |
|---|---|
| Local named | `COINIO_DATA_VOLUME_NAME=coinio_data`, `EXTERNAL=false` |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/coinio` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/coinio` |
| External | matching volume name and `EXTERNAL=true`; create with `docker volume create coinio_data` |

Create an NFS volume beforehand with `docker volume create --driver local --opt type=nfs --opt o=addr=nfs-host,rw,nfsvers=4 --opt device=:/exports/coinio coinio_data`.
