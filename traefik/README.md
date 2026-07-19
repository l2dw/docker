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
