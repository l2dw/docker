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
