# oauth2-proxy

Stack [oauth2-proxy](https://oauth2-proxy.github.io/oauth2-proxy/) (image `quay.io/oauth2-proxy/oauth2-proxy`), un seul service sans etat, expose par Traefik (HTTP) et reference dans Homepage. Usage type : middleware Traefik `forwardAuth` vers `http://oauth2-proxy:4180/oauth2/auth` (mode auth-only, `UPSTREAMS=static://202`).

## Demarrage

```sh
make oauth2-proxy-setup        # cree oauth2-proxy/.env, genere le cookie secret, aligne DEFAULT_NETWORK_EXTERNAL
# renseigner dans oauth2-proxy/.env : OAUTH2PROXY_OIDC_ISSUER_URL, _CLIENT_ID, _CLIENT_SECRET, _DOMAIN
make oauth2-proxy-stack-up     # Swarm
make oauth2-proxy-compose-up   # Compose
make oauth2-proxy-debug        # etat Swarm
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make (il exporte le `.env` racine). Les secrets ne vont jamais dans un fichier suivi (`.env` ignore, ou OpenBao).

## Fichiers

| Fichier | Role |
|---------|------|
| `docker-compose.yml` | Stack canonique : Traefik HTTP + Homepage |
| `compose.yml` | Meme stack sans Traefik, Homepage conservee |

## Variables

Prefixe `OAUTH2PROXY_` (volontairement different du `OAUTH2_PROXY_*` vendor, mappe dans `environment:`). Voir `.env.example`.

- `env_file` : `OAUTH2PROXY_ENV_FILE` (defaut `.env.example`, prod : `.env`). `environment:` l'emporte sur le fichier. Swarm n'applique pas `env_file` de facon fiable : il s'appuie sur l'export Make et l'interpolation `${VAR}`.
- `APP_NAME=oauth2-proxy` nomme le routeur et le service Traefik (Dokploy peut le surcharger).

## Base path

Non supporte : oauth2-proxy n'a pas de base path applicatif (seulement `--proxy-prefix`, `/oauth2` par defaut). `OAUTH2PROXY_BASE_PATH=/`, routage Host-only sur un sous-domaine.

## Healthcheck

Aucun : l'image par defaut ne fournit ni shell ni `wget`/`curl`. `homepage.siteMonitor` sonde `/ping`.

## Networks

Par defaut reseau local `oauth2-proxy-network` (`DEFAULT_NETWORK_EXTERNAL=false`), cree par Swarm/Compose.

```sh
docker network create oauth2-proxy-network --driver overlay   # optionnel
```

Pour rejoindre Traefik sur Dokploy : `DEFAULT_NETWORK_NAME=dokploy-network` et `DEFAULT_NETWORK_EXTERNAL=true` (`make oauth2-proxy-setup` aligne la seconde cle).

## Volumes

Aucun : la session est stockee dans un cookie chiffre (`COOKIE_SECRET`). Si un stockage de session Redis est ajoute plus tard, suivre les recettes volume du depot (local nomme, bind, NFS, externe) avec les cles `OAUTH2PROXY_*_VOLUME_*`.
