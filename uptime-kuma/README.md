# uptime-kuma

**Uptime Kuma** (`docker.io/louislam/uptime-kuma:2.5.13`, port 3001) : supervision de disponibilité auto-hébergée (HTTP, TCP, ping, DNS, Docker, push…), page de statut et notifications.

## Démarrage

```sh
make uptime-kuma-setup          # crée uptime-kuma/.env, synchronise le réseau (aucun secret à générer)
make uptime-kuma-stack-up       # Swarm
make uptime-kuma-compose-up     # Compose
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make (export du `.env` racine). Debug : `make uptime-kuma-debug`, `make uptime-kuma-debug-logs`.

Au premier accès à l'interface web, Uptime Kuma demande de créer le compte administrateur : le faire immédiatement après le déploiement (aucun mot de passe n'est défini par variable d'environnement).

## Fichiers

| Fichier | Contenu |
|---------|---------|
| `docker-compose.yml` | Service `uptime-kuma`, Traefik HTTP (host seulement) + Homepage (Make / Swarm) |
| `compose.yml` | Même service sans Traefik, Homepage conservé (domaines Dokploy) |

Un seul service : pas de fichiers `<role>-compose.yml`.

## Base path

Le sous-chemin n'est **pas supporté** upstream (aucune variable de base path documentée) : `UPTIME_KUMA_BASE_PATH=/`, routage par sous-domaine (`Host(...)`), pas de `stripPrefix`. WebSocket (Socket.IO) requis : géré par Traefik sans configuration supplémentaire.

## Variables d'environnement

- `APP_NAME=uptime-kuma` nomme le routeur et le service Traefik (Dokploy peut le surcharger).
- `UPTIME_KUMA_ENV_FILE` (défaut `.env.example`, production `.env`) ; `environment:` l'emporte sur le fichier. En Swarm, `env_file` n'est pas fiable : Make exporte le `.env` racine.
- Le fichier est chargé dans le conteneur via `env_file` : `UPTIME_KUMA_PORT=3001` est aussi la variable de port de l'image (même valeur). Ne pas définir `UPTIME_KUMA_HOST` / `UPTIME_KUMA_DB_*` sans intention.
- `UPTIME_KUMA_RESTART_POLICY_WINDOW` (défaut `120s`) : délai d'attente Swarm avant de juger un redémarrage réussi (redémarrages illimités : `condition: any`, pas de `max_attempts`). Aucun healthcheck défini pour ce service.
- `UPTIME_KUMA_HOMEPAGE_URL` est vide par défaut : renseigner l'URL publique ensuite.
- Le socket Docker n'est **pas** monté (nécessaire seulement pour les moniteurs « Docker Container » ; à ajouter volontairement, de préférence via un docker-socket-proxy).

## Networks

- Par défaut : réseau local à la stack `uptime-kuma-network` (`DEFAULT_NETWORK_EXTERNAL=false`). `make uptime-kuma-setup` le crée s'il n'existe pas (`docker network create uptime-kuma-network --driver overlay`).
- Rejoindre l'overlay partagé Dokploy / Traefik : `DEFAULT_NETWORK_NAME=dokploy-network` et `DEFAULT_NETWORK_EXTERNAL=true` (setup aligne `EXTERNAL` : `true` uniquement pour `dokploy-network`).

```sh
docker network create uptime-kuma-network --driver overlay   # Swarm (bridge en Compose)
```

## Volumes

Clé Compose `data` (volume Docker `uptime_kuma_data`) montée sur `/app/data` (`UPTIME_KUMA_DATA_VOLUME_DIR`) : base SQLite et fichiers de l'application. Éviter NFS pour ce volume (verrous SQLite).

| Mode | Variables |
|------|-----------|
| Local nommé (défaut) | `EXTERNAL=false`, `TYPE=`, `OPTS=`, `PATH=` |
| Bind | `UPTIME_KUMA_DATA_VOLUME_TYPE=none`, `_OPTS=bind`, `_PATH=/appdata/uptime-kuma` |
| NFS | `_TYPE=nfs`, `_OPTS=addr=nfs-host,rw,nfsvers=4`, `_PATH=:/exports/uptime-kuma` |
| Externe | `UPTIME_KUMA_DATA_VOLUME_EXTERNAL=true` (le volume doit exister) |

```sh
docker volume create uptime_kuma_data
docker volume create --driver local --opt type=nfs \
  --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/uptime-kuma uptime_kuma_data
```
