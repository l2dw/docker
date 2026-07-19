# Traefik

## Makefile

```sh
# Run from devops/docker-templates (parent of the traefik/ folder)

## 1. copy and adjust .env from .env.example
make traefik-pull-images
make traefik-deploy
make traefik-remove
make traefik-redeploy
make traefik-stack-logs
make traefik-stack-watch
make traefik-stack-debug
# compose
make traefik-compose-upgrade
make traefik-compose-up
make traefik-compose-down
make traefik-compose-recreate
make traefik-compose-logs
make traefik-compose-watch
```

## Provider endpoints (Traefik v3)

Providers and Docker API TLS live in a static file (not Compose CLI).

| File | Use |
|------|-----|
| [traefik.yml](traefik.yml) | Default — local `unix:///var/run/docker.sock` |
| [config/traefik.atelier.yml](config/traefik.atelier.yml) | Atelier — Swarm `tcp://…:2376` + TLS, **no docker provider** |

```env
TRAEFIK_CONFIG_FILE=./traefik.yml
# atelier:
# TRAEFIK_CONFIG_FILE=./config/traefik.atelier.yml
# TRAEFIK_PROVIDERS_DOCKER_ENABLED=false
```

**Priority:** CLI > env > file.

If you see `https://%2Fvar%2Frun%2Fdocker.sock` … `HTTP response to HTTPS client` on `providerName=docker`: swarm TLS is active and the docker provider must be off (`TRAEFIK_PROVIDERS_DOCKER_ENABLED=false`). Do not pass empty `--providers.*.tls.*` on the CLI.

Example: [docs/otspace/.env.atelier](../docs/otspace/.env.atelier).
