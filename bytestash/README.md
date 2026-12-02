# ByteStash

**ByteStash** (`ghcr.io/jordan-dalby/bytestash:1.6.2`) : gestionnaire de snippets de code auto-hébergé (SQLite dans le volume, PostgreSQL optionnel côté vendeur). Un seul service `bytestash`, port HTTP 5000 (fixe, non configurable dans l'app) derrière Traefik, avec une entrée Homepage. L'image est épinglée sur une release vérifiée sur ghcr.io (les tags n'ont pas de préfixe `v` depuis 1.5.3) ; ne pas utiliser `:latest`.

## Démarrage

```sh
make bytestash-setup        # crée bytestash/.env, génère BYTESTASH_JWT_SECRET (CSPRNG, jamais affiché), réseau
make bytestash-stack-up     # Swarm
make bytestash-compose-up   # Compose
make bytestash-debug        # Swarm : services + tâches ; aussi bytestash-debug-logs, bytestash-pull-images
```

`docker stack deploy` ne lit pas `.env` seul : passer par Make. `bytestash-setup` n'écrit que dans `bytestash/.env` (droits 600, jamais versionné) ; il ne lit ni n'écrit le `ENV_FILE` racine. Il ne régénère jamais un secret déjà présent.

## Fichiers

| Fichier | Contenu |
|---------|---------|
| `docker-compose.yml` | Service `bytestash`, Traefik HTTP + Homepage (Make / Swarm) |
| `compose.yml` | Même service sans Traefik, Homepage conservé |

Un seul service : pas de fichiers `<role>-compose.yml`. Liens racine : `README.md`, `compose.yml`, `docker-compose.yml`.

## Variables d'environnement

- `APP_NAME=bytestash` nomme le routeur et le service Traefik (Dokploy peut le surcharger).
- `BYTESTASH_ENV_FILE` (défaut `.env.example`, production `.env`) ; `environment:` l'emporte sur le fichier. En Swarm, `env_file` n'est pas fiable : Make passe par `bytestash/.env` et l'interpolation `${VAR}` de `environment:`.
- Requis : `BYTESTASH_DOMAIN` (domaine public), `BYTESTASH_ALLOWED_HOSTS` (inclure ce domaine), `BYTESTASH_BASE_PATH`.
- `BYTESTASH_JWT_SECRET` : généré par `make bytestash-setup` dans `bytestash/.env` (64 caractères hexadécimaux ; l'app exige au moins 32). Il n'est jamais dans `.env.example`. Laissé vide, l'app en génère un elle-même et le persiste dans `/data/snippets/.jwt_secret` (vérifié sur 1.6.2). Changer le secret invalide les sessions existantes.
- `BYTESTASH_PUBLIC_URL` : URL publique (avec le base path), utilisée seulement pour construire les URL de redirection OIDC.
- `BYTESTASH_HOMEPAGE_URL` reste vide ; renseigner l'URL publique plus tard.
- Pas de `ports:` publiés (HTTP, Traefik atteint le service sur l'overlay). `BYTESTASH_PORT` ne sert qu'aux labels Traefik et doit rester `5000`.
- Healthcheck : `wget` BusyBox (présent dans l'image) sur `GET <BASE_PATH>/api/auth/config` (endpoint public, sans authentification, 200 quand le serveur et la base répondent). Réglages `BYTESTASH_HEALTHCHECK_INTERVAL`, `_TIMEOUT`, `_RETRIES`, `_START_PERIOD` (défaut `60s`). Swarm : `BYTESTASH_RESTART_POLICY_WINDOW` (défaut `120s`, redémarrages illimités, pas de `max_attempts`).
- Mémoire : `BYTESTASH_MEMORY_LIMIT=512M` au lieu du `1G` par défaut du modèle (écart assumé : application Node.js, environ 31 MiB au repos mesurés sur 1.6.2). Relever si import massif ou usage intensif.

## Création du premier compte (bootstrap) et sécurité

- Tant qu'**aucun compte n'existe**, l'inscription est toujours ouverte, quelle que soit la valeur de `BYTESTASH_ALLOW_NEW_ACCOUNTS` (vérifié dans `authRoutes.js` upstream et par `GET /api/auth/config` : `allowNewAccounts` est vrai si `hasUsers` est faux). Le défaut est donc `false` sans risque de se verrouiller dehors.
- **Créer le premier compte immédiatement après le déploiement** : tant qu'il n'existe pas, n'importe qui pouvant joindre l'URL peut s'inscrire. Ne pas exposer l'instance avant.
- Ensuite `BYTESTASH_ALLOW_NEW_ACCOUNTS=false` bloque les inscriptions. Pour ajouter des utilisateurs : passer temporairement à `true`, redéployer, puis remettre `false`.
- Le premier compte n'est pas admin. Pour le promouvoir (aucun redémarrage requis) :

```sh
docker exec -it <conteneur-bytestash> node src/scripts/admin.js grant <utilisateur>
```

(`ADMIN_USERNAMES` n'existe plus upstream.)
- `BYTESTASH_DISABLE_ACCOUNTS=true` désactive toute authentification (un seul utilisateur anonyme) : à éviter derrière un accès public.
- `BYTESTASH_ALLOW_PASSWORD_CHANGES` (défaut `false`, défaut upstream) autorise le changement de mot de passe.
- Aucun secret dans Git : le JWT et `BYTESTASH_OIDC_CLIENT_SECRET` vivent dans `bytestash/.env` (ou OpenBao / Dokploy).

## OIDC (SSO, optionnel)

```env
BYTESTASH_OIDC_ENABLED=true
BYTESTASH_OIDC_DISPLAY_NAME=Single Sign-on
BYTESTASH_OIDC_ISSUER_URL=https://idp.example.com/application/o/bytestash/
BYTESTASH_OIDC_CLIENT_ID=<client-id>
BYTESTASH_OIDC_CLIENT_SECRET=<dans bytestash/.env uniquement>
BYTESTASH_OIDC_SCOPES=
BYTESTASH_PUBLIC_URL=https://bytestash.example.com/bytestash
```

Enregistrer chez le fournisseur : callback `<PUBLIC_URL>/api/auth/oidc/callback` et logout `<PUBLIC_URL>/auth/logout_callback`. Scopes par défaut upstream : `openid profile email`. Les nouveaux comptes SSO sont aussi soumis à `ALLOW_NEW_ACCOUNTS` quand des comptes existent (code `oidcRoutes.js`).

## Base path

`BASE_PATH` est **supporté upstream** (variable `BASE_PATH`, le serveur préfixe ses routes et réécrit le HTML). Défaut `BYTESTASH_BASE_PATH=/bytestash` : le routeur Traefik utilise `PathPrefix` et l'app sert sous `/bytestash` (vérifié : `GET /bytestash/api/auth/config` répond 200, `GET /api/auth/config` répond 404). Pour un sous-domaine dédié, **laisser la valeur vide** : Traefik retombe sur `PathPrefix(/)` (Host seul). Ne pas mettre `/` : l'app construirait des chemins `//api`.

## Networks

- Défaut : réseau local à la stack `bytestash-network`, `DEFAULT_NETWORK_EXTERNAL=false`. `make bytestash-setup` le crée (overlay, ou `NETWORK_DRIVER=bridge` pour Compose) s'il est absent.
- Rejoindre le réseau Dokploy / Traefik : `DEFAULT_NETWORK_NAME=dokploy-network` et `DEFAULT_NETWORK_EXTERNAL=true` (`bytestash-setup` force `true` uniquement pour ce nom).
- Création manuelle : `docker network create bytestash-network --driver overlay`.

## Volumes

| Clé Compose | Chemin conteneur | Contenu |
|-------------|------------------|---------|
| `data` | `/data/snippets` (`BYTESTASH_DATA_VOLUME_DIR`) | base SQLite, secret JWT généré si absent |

Le conteneur tourne en **root** (pas de `USER` dans l'image 1.6.2, vérifié) : aucun `chown` à prévoir, un chemin bind doit seulement exister. `:z` est appliqué pour SELinux.

| Mode | Variables |
|------|-----------|
| Local nommé (défaut) | `BYTESTASH_DATA_VOLUME_EXTERNAL=false`, `TYPE=`, `OPTS=`, `PATH=` |
| Bind | `TYPE=none`, `OPTS=bind`, `PATH=/appdata/bytestash/data` |
| NFS | `TYPE=nfs`, `OPTS=addr=nfs-host,rw,nfsvers=4`, `PATH=:/exports/bytestash` |
| Externe | `BYTESTASH_DATA_VOLUME_EXTERNAL=true`, `BYTESTASH_DATA_VOLUME_NAME=<volume existant>` |

```sh
docker volume create bytestash_data
docker volume create --driver local --opt type=nfs \
  --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/bytestash bytestash_data
```

Sauvegarde : copier le volume `data` (SQLite) à l'arrêt ou via une sauvegarde de volume.
