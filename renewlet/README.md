# Renewlet

Self-hosted subscription ledger. Image `zhiyingzzhou/renewlet:latest`, HTTP port 3000, persistent data at `/pb_data`.

```sh
make renewlet-setup
make renewlet-compose-up   # Docker Compose
make renewlet-stack-up     # Docker Swarm
make renewlet-debug
make renewlet-debug-logs
```

The setup creates `renewlet/.env`. Set `RENEWLET_ENV_FILE=.env`, a public `RENEWLET_APP_URL`, domain and a persistent 32-character `PB_ENCRYPTION_KEY`; never rotate it casually. Supply secrets from OpenBao or a protected ignored env file. `environment:` values override the env file. Make loads `renewlet/.env` for Compose and Swarm; direct `docker stack deploy` does not load it automatically. `APP_NAME` scopes Traefik router/service names.

## Base path

Subpath deployment is not documented as supported; use a host name at `/`.

## Networks

Default is the stack-local `renewlet-network` (`DEFAULT_NETWORK_EXTERNAL=false`), created by Compose or Swarm. For the shared Dokploy network set `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true`; the setup target synchronizes the flag. A custom local Compose bridge can be created with `docker network create renewlet-network`.

## Volumes

Compose volume key `data` mounts at `/pb_data`; defaults to named volume `renewlet_data`.

| Mode | Configuration |
|---|---|
| Local named | `RENEWLET_DATA_VOLUME_NAME=renewlet_data`, `EXTERNAL=false` |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/renewlet` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/renewlet` |
| External | matching volume name and `EXTERNAL=true`; create with `docker volume create renewlet_data` |

Create an NFS volume beforehand with `docker volume create --driver local --opt type=nfs --opt o=addr=nfs-host,rw,nfsvers=4 --opt device=:/exports/renewlet renewlet_data`.
