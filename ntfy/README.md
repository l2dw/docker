# ntfy

**ntfy** (`docker.io/binwiederhier/ntfy:v2.38.3`, commande `serve`, port HTTP 80) : serveur de notifications push. Healthcheck `GET /v1/health`. Pas de secret requis ; l'accès anonyme est refusé par défaut (`NTFY_AUTH_DEFAULT_ACCESS=deny-all`, base d'auth `NTFY_AUTH_FILE`). Réglages Swarm : `NTFY_RESTART_POLICY_WINDOW` (défaut `120s`, délai avant de juger un redémarrage réussi ; redémarrages illimités, pas de `max_attempts`) et healthcheck `NTFY_HEALTHCHECK_INTERVAL`, `NTFY_HEALTHCHECK_TIMEOUT`, `NTFY_HEALTHCHECK_RETRIES`, `NTFY_HEALTHCHECK_START_PERIOD`.

## Démarrage

```sh
make ntfy-setup          # crée ntfy/.env, réseau, synchronise DEFAULT_NETWORK_EXTERNAL
make ntfy-stack-up       # Swarm
make ntfy-compose-up     # Compose
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make (export du `.env` racine). Debug : `make ntfy-debug`, `make ntfy-debug-logs`.

Créer un utilisateur admin après le déploiement (commande officielle `ntfy user`) :

```sh
docker exec -it <conteneur-ntfy> ntfy user add --role=admin <nom>
docker exec -it <conteneur-ntfy> ntfy access everyone <topic> write-only   # exemple
```

## Fichiers

| Fichier | Contenu |
|---------|---------|
| `docker-compose.yml` | Service `ntfy`, Traefik HTTP + Homepage (Make / Swarm) |
| `compose.yml` | Même service sans Traefik, Homepage conservé |

Un seul service : pas de fichiers `<role>-compose.yml`.

## Variables d'environnement

- `APP_NAME=ntfy` nomme le routeur et le service Traefik (Dokploy peut le surcharger).
- `NTFY_ENV_FILE` (défaut `.env.example`, production `.env`) ; `environment:` l'emporte sur le fichier. En Swarm, `env_file` n'est pas fiable : Make exporte le `.env` racine.
- `NTFY_BASE_URL` : URL publique (sans slash final).
- `NTFY_BEHIND_PROXY=true` : IP visiteur via `X-Forwarded-For` (Traefik).
- `NTFY_CACHE_FILE`, `NTFY_ATTACHMENT_CACHE_DIR`, `NTFY_AUTH_FILE` : dans le volume `cache`.
- `NTFY_HOMEPAGE_URL` reste vide ; renseigner l'URL publique plus tard.
- Pas de `ports:` publiés (HTTP, Traefik atteint le service sur l'overlay).

## Base path

Sous-chemin **non supporté / non documenté** : la documentation ntfy ne montre `base-url` qu'avec un domaine nu. Défaut `NTFY_BASE_PATH=/` et routage **Host seul** (sous-domaine). Aucun `stripPrefix`.

## Networks

- Défaut : réseau local à la stack `ntfy-network`, `DEFAULT_NETWORK_EXTERNAL=false`. `make ntfy-setup` le crée (overlay, ou `NETWORK_DRIVER=bridge` pour Compose) s'il est absent.
- Rejoindre le réseau Dokploy / Traefik : `DEFAULT_NETWORK_NAME=dokploy-network` et `DEFAULT_NETWORK_EXTERNAL=true` (`ntfy-setup` force `true` uniquement pour ce nom).
- Création manuelle : `docker network create ntfy-network --driver overlay`.

## Volumes

| Clé Compose | Chemin conteneur | Contenu |
|-------------|------------------|---------|
| `cache` | `/var/cache/ntfy` (`NTFY_CACHE_VOLUME_DIR`) | cache de messages, pièces jointes, base d'auth |
| `config` | `/etc/ntfy` (`NTFY_CONFIG_VOLUME_DIR`) | `server.yml` optionnel |

Modes (remplacer `CACHE` par `CONFIG` pour le second volume) :

| Mode | Variables |
|------|-----------|
| Local nommé (défaut) | `NTFY_CACHE_VOLUME_EXTERNAL=false`, `TYPE=`, `OPTS=`, `PATH=` |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/ntfy/cache` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/ntfy/cache` |
| Externe | `NTFY_CACHE_VOLUME_EXTERNAL=true`, `NTFY_CACHE_VOLUME_NAME=<volume existant>` |

```sh
docker volume create ntfy_cache
docker volume create --driver local --opt type=nfs \
  --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/ntfy/cache ntfy_cache
```
