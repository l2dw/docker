# crowdsec

**CrowdSec Security Engine** (LAPI + agent dans un seul conteneur), image `docker.io/crowdsecurity/crowdsec:v1.7.4` (ou `ghcr.io/crowdsecurity/crowdsec`). La LAPI écoute sur `8080` (réseau overlay uniquement), les métriques Prometheus sur `6060` (interne). **Pas de Traefik, aucun port publié** : les bouncers joignent `http://crowdsec:8080` via le réseau de la stack.

## Démarrage

```sh
make crowdsec-setup         # crée crowdsec/.env, réseau, génère CROWDSEC_BOUNCER_KEY_TRAEFIK si vide (jamais affichée)
make crowdsec-stack-up      # Swarm
make crowdsec-compose-up    # Compose
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make (export du `.env` racine). Debug : `make crowdsec-debug`, `make crowdsec-debug-logs`. Vérifier le moteur : `docker exec <conteneur> cscli lapi status` et `cscli bouncers list`.

## Fichiers

| Fichier | Contenu |
|---------|---------|
| `docker-compose.yml` | Service `crowdsec`, Homepage (Make / Swarm) |
| `compose.yml` | Jumeau identique (aucun Traefik dans cette stack), Homepage conservé |
| `acquis.d/traefik.yaml` | Exemple d'acquisition du journal d'accès Traefik, entièrement commenté |

## Variables principales

| Variable | Rôle |
|----------|------|
| `CROWDSEC_COLLECTIONS` | Collections du hub (séparées par des espaces) : `crowdsecurity/traefik crowdsecurity/http-cve crowdsecurity/base-http-scenarios` |
| `CROWDSEC_BOUNCER_KEY_TRAEFIK` | Clé du bouncer `TRAEFIK` (`BOUNCER_KEY_TRAEFIK`). **Secret** : générée par `crowdsec-setup` dans le `.env` ignoré par Git |
| `CROWDSEC_GID` | `GID` de l'exemple compose officiel (lecture des journaux montés), défaut `1000` |
| `CROWDSEC_DISABLE_ONLINE_API` | `true` désactive la liste communautaire et le partage de signaux |
| `CROWDSEC_ENROLL_KEY` | Clé d'enrôlement console (optionnelle, secret) |
| `CROWDSEC_METRICS_PORT` | Port des métriques (`METRICS_PORT`) |

- `APP_NAME=crowdsec` (surchargeable par Dokploy ; sans effet Traefik ici).
- `CROWDSEC_ENV_FILE` (défaut `.env.example`, production `.env`) ; `environment:` l'emporte sur le fichier. En Swarm, `env_file` n'est pas fiable : Make exporte le `.env` racine.
- Mémoire : `CROWDSEC_MEMORY_LIMIT=1G`.
- Redémarrage Swarm : `CROWDSEC_RESTART_POLICY_WINDOW` (défaut `120s`) fixe le délai avant de juger un redémarrage réussi (redémarrages illimités, pas de `max_attempts`). Aucun healthcheck n'est défini.
- Ports : aucun `ports:`. Pour exposer la LAPI à un hôte externe, utiliser un override local non versionné.

## Base path

Sans objet : pas d'ingress HTTP, sous-chemin non pris en charge (`CROWDSEC_BASE_PATH=/`, informatif). `CROWDSEC_HOMEPAGE_URL` reste vide (à renseigner côté exploitation).

## Acquisition du journal Traefik

Le volume `traefik-logs` est monté **en lecture seule** dans `/var/log/traefik`. Par défaut c'est un volume local vide ; pour lire les vrais journaux Traefik, pointer ce volume vers celui de Traefik :

```env
CROWDSEC_TRAEFIK_LOGS_VOLUME_NAME=<volume des journaux Traefik>
CROWDSEC_TRAEFIK_LOGS_VOLUME_EXTERNAL=true
```

Puis décommenter `acquis.d/traefik.yaml` (`filenames: /var/log/traefik/*.log`, `labels.type: traefik`), incrémenter `CROWDSEC_ACQUIS_TRAEFIK_CONFIG_NAME` (`_v2`, les configs Swarm sont immuables) et redéployer. Traefik doit journaliser ses accès dans ce volume (côté stack Traefik, hors périmètre).

## Brancher le bouncer Traefik (documentation seulement)

La stack Traefik n'est **pas** modifiée ici. Pour y brancher le plugin bouncer (par ex. `maxlerebourg/crowdsec-bouncer-traefik-plugin`) :

1. Lire la clé : `grep '^CROWDSEC_BOUNCER_KEY_TRAEFIK=' crowdsec/.env` (ne pas la copier dans Git ; l'injecter dans la stack Traefik via son `.env` ou un secret).
2. Déclarer le plugin dans la configuration statique de Traefik (`experimental.plugins`, vérifier le nom/la version dans la doc du plugin).
3. Définir un middleware `crowdsec-bouncer` (config dynamique ou labels) dont l'URL LAPI est `http://crowdsec:8080` et la clé est la valeur ci-dessus ; mode de décision `stream` conseillé. Exemple (config dynamique, clés à confirmer dans la doc du plugin) :

```yaml
http:
  middlewares:
    crowdsec-bouncer:
      plugin:
        crowdsec-bouncer:
          enabled: true
          crowdsecMode: stream
          crowdsecLapiScheme: http
          crowdsecLapiHost: crowdsec:8080
          crowdsecLapiKey: <valeur de CROWDSEC_BOUNCER_KEY_TRAEFIK>
```

4. Appliquer le middleware aux routeurs (`traefik.http.routers.<nom>.middlewares=crowdsec-bouncer@file`, ou globalement sur l'entrypoint).
5. Traefik et `crowdsec` doivent partager un réseau : mettre la même valeur `DEFAULT_NETWORK_NAME` (typiquement `dokploy-network` avec `DEFAULT_NETWORK_EXTERNAL=true`) dans les deux stacks.

## Networks

- Défaut : réseau local à la stack `crowdsec-network` (`DEFAULT_NETWORK_EXTERNAL=false`) ; `make crowdsec-setup` le crée s'il n'existe pas (`NETWORK_DRIVER`, `overlay` par défaut).
- Rejoindre le réseau partagé (Traefik, bouncers) : `DEFAULT_NETWORK_NAME=dokploy-network` et `DEFAULT_NETWORK_EXTERNAL=true` (le setup aligne `EXTERNAL` sur le nom : `true` uniquement pour `dokploy-network`).

```sh
docker network create crowdsec-network --driver overlay   # si EXTERNAL=false et sans passer par le setup
```

## Volumes

Clés Compose et chemins conteneur :

| Clé | Chemin conteneur | Variables |
|-----|------------------|-----------|
| `data` | `/var/lib/crowdsec/data` | `CROWDSEC_DATA_VOLUME_*` (base SQLite, obligatoire depuis 1.7) |
| `config` | `/etc/crowdsec` | `CROWDSEC_CONFIG_VOLUME_*` (identifiants, hub, acquisition) |
| `traefik-logs` | `/var/log/traefik` (lecture seule) | `CROWDSEC_TRAEFIK_LOGS_VOLUME_*` |

Recettes (remplacer `DATA` par `CONFIG` ou `TRAEFIK_LOGS`) :

| Mode | `EXTERNAL` | `TYPE` | `OPTS` | `PATH` |
|------|------------|--------|--------|--------|
| Local nommé (défaut) | `false` | vide | vide | vide |
| Bind | `false` | `none` | `bind` | `/appdata/crowdsec/data` |
| NFS | `false` | `nfs` | `addr=nfs-host,rw,nfsvers=4` | `:/exports/crowdsec_data` |
| Externe | `true` | - | - | - (`NAME` = volume existant) |

```env
CROWDSEC_DATA_VOLUME_TYPE=none
CROWDSEC_DATA_VOLUME_OPTS=bind
CROWDSEC_DATA_VOLUME_PATH=/appdata/crowdsec/data
```

```sh
docker volume create crowdsec_data            # externe / local
docker volume create --driver local --opt type=nfs \
  --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/crowdsec_data crowdsec_data
```

## Secrets et Dokploy

Secrets : `CROWDSEC_BOUNCER_KEY_TRAEFIK`, `CROWDSEC_ENROLL_KEY` (jamais dans Git). Sur Dokploy avec Vault Provider : `CROWDSEC_BOUNCER_KEY_TRAEFIK=${{vault.<infra>.crowdsec:BOUNCER_KEY_TRAEFIK}}`. Un bouncer n'est enregistré par `BOUNCER_KEY_*` que s'il n'existe pas encore : pour changer la clé, `cscli bouncers delete TRAEFIK` puis redéployer.
