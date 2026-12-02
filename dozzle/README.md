# dozzle

**Dozzle** (`docker.io/amir20/dozzle:v11.6.0`, port HTTP 8080) : visionneuse de logs Docker en temps réel. **Aucun stockage de logs**, pas de base de données, pas de volume de données. Healthcheck natif `/dozzle healthcheck`. Réglages Swarm : `DOZZLE_RESTART_POLICY_WINDOW` (défaut `120s`) et healthcheck `DOZZLE_HEALTHCHECK_INTERVAL`, `DOZZLE_HEALTHCHECK_TIMEOUT`, `DOZZLE_HEALTHCHECK_RETRIES`, `DOZZLE_HEALTHCHECK_START_PERIOD` (défaut `30s`).

> **AVERTISSEMENT SÉCURITÉ** : par défaut (`DOZZLE_AUTH_PROVIDER=none`) il n'y a **aucune authentification** : quiconque atteint l'URL lit les logs de **tous** les conteneurs (secrets, tokens, données personnelles). Ne jamais exposer Dozzle sans protection : middleware Traefik (`DOZZLE_MIDDLEWARES`, auth basique / SSO / ForwardAuth), authentification Dozzle (ci-dessous) ou réseau privé/VPN. `make dozzle-setup` affiche un avertissement tant que le fournisseur est `none`.

## Démarrage

```sh
make dozzle-setup          # crée dozzle/.env, réseau, synchronise DEFAULT_NETWORK_EXTERNAL
make dozzle-stack-up       # Swarm
make dozzle-compose-up     # Compose
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make (export du `.env` racine). Debug : `make dozzle-debug`, `make dozzle-debug-logs`.

## Fichiers

| Fichier | Contenu |
|---------|---------|
| `docker-compose.yml` | Service `dozzle`, Traefik HTTP + Homepage (Make / Swarm) |
| `compose.yml` | Même service sans Traefik, Homepage conservé |

Un seul service : pas de fichiers `<role>-compose.yml`.

## Variables d'environnement

- `APP_NAME=dozzle` nomme le routeur et le service Traefik (Dokploy peut le surcharger).
- `DOZZLE_ENV_FILE` (défaut `.env.example`, production `.env`) ; `environment:` l'emporte sur le fichier. En Swarm, `env_file` n'est pas fiable : Make exporte le `.env` racine.
- `DOZZLE_PORT` (`DOZZLE_ADDR=:8080`), `DOZZLE_LEVEL` (`trace|debug|info|warn|error`, défaut `info`), `DOZZLE_NO_ANALYTICS=true`, `DOZZLE_MODE` (`server` défaut), `DOZZLE_AUTH_PROVIDER` (`none` défaut).
- `DOZZLE_HOMEPAGE_URL` reste vide ; renseigner l'URL publique plus tard.
- Pas de `ports:` publiés (HTTP, Traefik atteint le service sur l'overlay).
- Mémoire : `DOZZLE_MEMORY_LIMIT=1G` (défaut de la convention).

## Base path

Sous-chemin **supporté** (`DOZZLE_BASE`, documentation « Changing base »). Défaut `DOZZLE_BASE_PATH=/dozzle` dans `.env.example` ; le compose mappe `DOZZLE_BASE=${DOZZLE_BASE_PATH:-/}`, donc vide ou `/` = sous-domaine seul. Le proxy ne doit **pas** retirer le préfixe (aucun `stripPrefix`). `DOZZLE_HOMEPAGE_SITEMONITOR` pointe sur `http://dozzle:8080/dozzle/` ; l'ajuster si `DOZZLE_BASE_PATH` change.

## Accès au Docker socket

Par défaut le socket est monté en **lecture seule** : `${DOZZLE_DOCKER_SOCKET:-/var/run/docker.sock}:/var/run/docker.sock:ro`. Même en `:ro`, le socket donne une visibilité complète sur le démon (le `:ro` ne restreint pas l'API).

**Option plus sûre : docker-socket-proxy.** Déployer la stack `docker-socket-proxy` avec uniquement `CONTAINERS=1` et `INFO=1` (`EVENTS` est actif par défaut dans le proxy), puis pointer Dozzle dessus :

```env
DOZZLE_REMOTE_HOST=tcp://docker-socket-proxy:2375
```

et mettre `DOZZLE_REMOTE_HOST` dans le `environment:` du service (non câblé par défaut), retirer le montage du socket (override local), et joindre un réseau commun aux deux stacks (`DEFAULT_NETWORK_NAME=dokploy-network` + `DEFAULT_NETWORK_EXTERNAL=true` pour les deux). Ne jamais publier le port 2375. Syntaxe multi-hôtes : liste séparée par des virgules, libellé optionnel `tcp://hôte:2375|libellé`. La documentation recommande aussi les agents Dozzle plutôt que les hôtes distants.

## Authentification

| `DOZZLE_AUTH_PROVIDER` | Usage |
|------------------------|-------|
| `none` (défaut) | Aucune authentification : à protéger par Traefik / réseau |
| `simple` | Fichier `users.yml` monté dans `/data` |
| `forward-proxy` | Le proxy authentifie et pose les en-têtes `Remote-User`, `Remote-Email`, `Remote-Name`, `Remote-Roles` (noms configurables : `DOZZLE_AUTH_HEADER_*`). Ne pas publier le port de Dozzle |
| `oidc` | `DOZZLE_AUTH_OIDC_ISSUER`, `_CLIENT_ID`, `_CLIENT_SECRET` (secret via OpenBao / `_FILE`, jamais dans ce dépôt) |

Mode `simple` : générer le fichier avec la commande officielle (mot de passe demandé sur stdin, jamais committé) :

```sh
docker run -it --rm docker.io/amir20/dozzle:v11.6.0 generate <utilisateur> --email <user@example.com> --name "<Nom>" > users.yml
```

puis le monter en `/data/users.yml` (bind via un override local non versionné, ou volume dédié) et définir `DOZZLE_AUTH_PROVIDER=simple`. Le format de `users.yml` est celui produit par `generate` (non documenté ici, ne rien inventer). Dozzle écrit ses préférences dans `/data` ; aucun volume n'est déclaré par défaut (stack sans état).

## Swarm (optionnel)

Par défaut : `replicated`, 1 réplica, mode `server` (le démon Docker local du nœud). Pour voir les conteneurs de tous les nœuds, Dozzle doit être en `DOZZLE_MODE=swarm` avec des agents (`mode: global`) sur chaque nœud : non fourni par défaut, à ajouter via la documentation officielle (https://dozzle.dev).

## Networks

- Défaut : réseau local à la stack `dozzle-network`, `DEFAULT_NETWORK_EXTERNAL=false`. `make dozzle-setup` le crée (overlay, ou `NETWORK_DRIVER=bridge` pour Compose) s'il est absent.
- Rejoindre le réseau Dokploy / Traefik : `DEFAULT_NETWORK_NAME=dokploy-network` et `DEFAULT_NETWORK_EXTERNAL=true` (`dozzle-setup` force `true` uniquement pour ce nom).
- Création manuelle : `docker network create dozzle-network --driver overlay`.

## Volumes

Aucun volume nommé : Dozzle n'a pas d'état et ne stocke pas de logs. Seul le Docker socket est monté (bind `:ro`, `DOZZLE_DOCKER_SOCKET`). Si l'authentification `simple` est utilisée, ajouter un volume ou un bind sur `/data` ; recettes (à adapter, clé `data`, `DOZZLE_DATA_VOLUME_*`) :

| Mode | Variables |
|------|-----------|
| Local nommé | `EXTERNAL=false`, `TYPE=`, `OPTS=`, `PATH=` |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/dozzle` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/dozzle` |
| Externe | `EXTERNAL=true`, `NAME=<volume existant>` (`docker volume create dozzle_data`) |
