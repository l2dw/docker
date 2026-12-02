# openobserve

**OpenObserve** (`public.ecr.aws/zinclabs/openobserve:v0.70.0`, port HTTP 5080) : plateforme d'observabilité (logs, métriques, traces, tableaux de bord), alternative à Kibana. Un seul service. Le mot de passe root (`ZO_ROOT_USER_PASSWORD`) est généré par `make openobserve-setup` (CSPRNG, jamais affiché) dans `openobserve/.env` (ignoré par git, droits 600) et dans le `.env` racine ; il n'est jamais dans `.env.example`. Réglages Swarm : `OPENOBSERVE_RESTART_POLICY_WINDOW` (défaut `120s`, délai avant de juger un redémarrage réussi ; redémarrages illimités, pas de `max_attempts`) et `OPENOBSERVE_MEMORY_LIMIT` (défaut `1G`, minimal : la production demande en général davantage).

## Démarrage

```sh
make openobserve-setup          # crée openobserve/.env, génère le mot de passe root, réseau, DEFAULT_NETWORK_EXTERNAL
make openobserve-stack-up       # Swarm
make openobserve-compose-up     # Compose
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make (export du `.env` racine). Debug : `make openobserve-debug`, `make openobserve-debug-logs`.

Connexion : `OPENOBSERVE_ROOT_USER_EMAIL` (défaut `admin@example.com`, à remplacer) et le mot de passe généré (à lire dans `openobserve/.env`, clé `OPENOBSERVE_ROOT_USER_PASSWORD`).

## Fichiers

| Fichier | Contenu |
|---------|---------|
| `docker-compose.yml` | Service `openobserve`, Traefik HTTP + Homepage (Make / Swarm) |
| `compose.yml` | Même service sans Traefik, Homepage conservé |

Un seul service : pas de fichiers `<role>-compose.yml`.

## Variables d'environnement

- `APP_NAME=openobserve` nomme le routeur et le service Traefik (Dokploy peut le surcharger).
- `OPENOBSERVE_ENV_FILE` (défaut `.env.example`, production `.env`) ; `environment:` l'emporte sur le fichier. En Swarm, `env_file` n'est pas fiable : Make exporte le `.env` racine et l'interpolation `${VAR}` de `environment:` s'applique.
- Variables OpenObserve câblées : `ZO_ROOT_USER_EMAIL`, `ZO_ROOT_USER_PASSWORD`, `ZO_DATA_DIR` (= `OPENOBSERVE_DATA_VOLUME_DIR`), `ZO_HTTP_PORT` (= `OPENOBSERVE_PORT`), `ZO_BASE_URI`, `ZO_WEB_URL`.
- `OPENOBSERVE_HOMEPAGE_URL` reste vide ; renseigner l'URL publique plus tard.
- Pas de `ports:` publiés pour HTTP (Traefik atteint le service sur l'overlay).

## Healthcheck

Aucun : l'image (binaire seul) ne contient ni shell, ni `wget`, ni `curl` (vérifié sur `v0.70.0`), donc aucune sonde interne n'est possible. `GET <base path>/healthz` sert aux sondes externes et à Homepage `siteMonitor` (`OPENOBSERVE_HOMEPAGE_SITEMONITOR`).

## Ingestion gRPC (OTLP, port 5081)

Le port gRPC (`ZO_GRPC_PORT`, 5081 par défaut) n'est **pas** publié : Traefik HTTP ne route pas le gRPC brut et l'ingestion OTLP/HTTP passe par le port 5080 (via Traefik). Les clients de la même stack/réseau joignent `openobserve:5081` directement. Pour publier OTLP/gRPC à l'extérieur, ajouter dans un `docker-compose.override.yml` local (non versionné) :

```yaml
services:
  openobserve:
    ports:
      - published: 5081
        target: 5081
        mode: ingress
        protocol: tcp
```

## Base path

Sous-chemin **supporté** via `ZO_BASE_URI` (documentation officielle) ; comportement vérifié sur `v0.70.0` : le serveur sert sous le préfixe (`/openobserve/healthz` répond 200, `/healthz` répond 404), donc **pas de `stripPrefix`**. Défaut : `OPENOBSERVE_BASE_PATH=/openobserve` (Traefik `PathPrefix`) et `OPENOBSERVE_BASE_URI=/openobserve` (`ZO_BASE_URI`), à garder identiques ; `OPENOBSERVE_WEB_URL` (`ZO_WEB_URL`) et `OPENOBSERVE_HOMEPAGE_SITEMONITOR` doivent contenir le même préfixe. Pour un sous-domaine dédié : `OPENOBSERVE_BASE_PATH=/` (ou vide), `OPENOBSERVE_BASE_URI=` vide, URL sans chemin, `siteMonitor=http://openobserve:5080/healthz`.

## Networks

- Défaut : réseau local à la stack `openobserve-network`, `DEFAULT_NETWORK_EXTERNAL=false`. `make openobserve-setup` le crée (overlay, ou `NETWORK_DRIVER=bridge` pour Compose) s'il est absent.
- Rejoindre le réseau Dokploy / Traefik : `DEFAULT_NETWORK_NAME=dokploy-network` et `DEFAULT_NETWORK_EXTERNAL=true` (`openobserve-setup` force `true` uniquement pour ce nom).
- Création manuelle : `docker network create openobserve-network --driver overlay`.

## Volumes

| Clé Compose | Chemin conteneur | Contenu |
|-------------|------------------|---------|
| `data` | `/data` (`OPENOBSERVE_DATA_VOLUME_DIR`, aussi `ZO_DATA_DIR`) | toutes les données OpenObserve |

Modes :

| Mode | Variables |
|------|-----------|
| Local nommé (défaut) | `OPENOBSERVE_DATA_VOLUME_EXTERNAL=false`, `TYPE=`, `OPTS=`, `PATH=` |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/openobserve/data` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/openobserve/data` |
| Externe | `OPENOBSERVE_DATA_VOLUME_EXTERNAL=true`, `OPENOBSERVE_DATA_VOLUME_NAME=<volume existant>` |

```sh
docker volume create openobserve_data
docker volume create --driver local --opt type=nfs \
  --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/openobserve/data openobserve_data
```
