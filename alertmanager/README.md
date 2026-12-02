# alertmanager

**Prometheus Alertmanager** (`docker.io/prom/alertmanager:v0.35.1`, port 9093) : regroupe, déduplique, route et met en sourdine les alertes envoyées par Prometheus.

## Démarrage

```sh
make alertmanager-setup          # crée alertmanager/.env, réseau, avertit si example.com reste en place
make alertmanager-stack-up       # Swarm
make alertmanager-compose-up     # Compose
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make (export du `.env` racine). Debug : `make alertmanager-debug`, `make alertmanager-debug-logs`. Alertmanager n'a aucun secret propre : `alertmanager-setup` n'en génère pas.

## Fichiers

| Fichier | Contenu |
|---------|---------|
| `docker-compose.yml` | Service `alertmanager`, Traefik + Homepage (Make / Swarm) |
| `compose.yml` | Même service sans Traefik, Homepage conservé (domaines Dokploy) |
| `alertmanager.yml` | Configuration d'exemple sans secret (récepteur `default` sans notification ; exemples commentés ntfy et e-mail via `smtp-relay`) |

## Configuration (`alertmanager.yml`)

Le fichier est monté en lecture seule sur `/etc/alertmanager/alertmanager.yml` via une **config** Compose/Swarm. Les configs Swarm sont immuables : après modification, incrémenter `ALERTMANAGER_CONFIG_NAME` (`_v2`) puis redéployer. Alertmanager ne remplace pas les variables d'environnement dans ce fichier.

Pour de vrais récepteurs, copier l'exemple vers un fichier privé ignoré par Git (ex. `alertmanager/alertmanager.override.yml`, motif `**/*.override.*` ignoré par `.gitignore`) et pointer dessus :

```env
ALERTMANAGER_CONFIG_FILE=./alertmanager.override.yml
ALERTMANAGER_CONFIG_NAME=alertmanager_config_v2
```

Valider : `docker run --rm -v "$PWD/alertmanager:/c:ro" --entrypoint amtool docker.io/prom/alertmanager:v0.35.1 check-config /c/alertmanager.yml`.

Récepteurs prévus (commentés dans l'exemple) :

- **ntfy** : webhook vers `http://ntfy:80/<topic>?template=alertmanager` (template intégré de ntfy, à vérifier selon la version, doc `docs.ntfy.sh/publish/`).
- **E-mail** : `smarthost: smtp-relay:25` (stack `smtp-relay`, sans authentification sur l'overlay).

Prometheus doit viser Alertmanager avec le sous-chemin : `alerting.alertmanagers[].static_configs.targets: [alertmanager:9093]` et `path_prefix: /alertmanager`.

## Base path

Alertmanager supporte un sous-chemin via `--web.external-url` et `--web.route-prefix` (câblés sur `ALERTMANAGER_EXTERNAL_URL` et `ALERTMANAGER_ROUTE_PREFIX`). Défaut : `ALERTMANAGER_BASE_PATH=/alertmanager`, Traefik `PathPrefix(/alertmanager)` sans stripPrefix. Sous-domaine : `ALERTMANAGER_BASE_PATH=/`, `ALERTMANAGER_ROUTE_PREFIX=/`, `ALERTMANAGER_EXTERNAL_URL=https://<domaine>/`. Un chemin vide ou `/` reste toujours permis.

## Variables d'environnement

- `APP_NAME=alertmanager` nomme le routeur et le service Traefik (Dokploy peut le surcharger).
- `ALERTMANAGER_ENV_FILE` (défaut `.env.example`, production `.env`) ; `environment:` l'emporte sur le fichier. En Swarm, `env_file` n'est pas fiable : Make exporte le `.env` racine.
- `ALERTMANAGER_HOMEPAGE_URL` reste vide par défaut (URL publique à renseigner).
- `ALERTMANAGER_RESTART_POLICY_WINDOW` (défaut `120s`) : fenêtre d'évaluation de `deploy.restart_policy` avant de compter les tentatives de redémarrage.
- Sans `ports:` : HTTP exposé uniquement par Traefik.

## Networks

| Objectif | `DEFAULT_NETWORK_NAME` | `DEFAULT_NETWORK_EXTERNAL` |
|----------|------------------------|----------------------------|
| Overlay local à la stack (défaut) | `alertmanager-network` | `false` |
| Overlay partagé Dokploy / Traefik | `dokploy-network` | `true` |

`make alertmanager-setup` aligne `DEFAULT_NETWORK_EXTERNAL` sur le nom et crée le réseau s'il n'existe pas. Pour être joint par Prometheus, ntfy ou `smtp-relay`, rejoindre un réseau commun (`dokploy-network`).

```sh
docker network create alertmanager-network --driver overlay
```

## Volumes

Une clé : `data` → `${ALERTMANAGER_DATA_VOLUME_DIR:-/alertmanager}` (silences, journal des notifications). L'image tourne en `nobody` (65534).

| Mode | `EXTERNAL` | `TYPE` | `OPTS` | `PATH` |
|------|------------|--------|--------|--------|
| Local nommé (défaut) | `false` | vide | vide | vide |
| Bind | `false` | `none` | `bind` | `/appdata/alertmanager` |
| NFS | `false` | `nfs` | `addr=nfs-host,rw,nfsvers=4` | `:/exports/alertmanager` |
| Externe | `true` | — | — | — |

```sh
sudo install -d -o 65534 -g 65534 /appdata/alertmanager   # bind
docker volume create alertmanager_data                    # externe
docker volume create --driver local --opt type=nfs \
  --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/alertmanager alertmanager_data
```
