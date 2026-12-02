# docker-templates

Socle Make + scripts pour déployer des stacks Docker (Compose / Swarm) et bootstrapper un nœud.

## Démarrage

```sh
make help
```

Documentation Make / **`make setup`** : [`docs/MAKE.md`](docs/MAKE.md).

Variables d’exemple : [`.env.example`](.env.example). Aliases git installés par setup : [`etc/gitconfig`](etc/gitconfig).

## Stacks disponibles

Une stack = une branche git du même nom, qui contient le dossier `<stack>/` (`docker-compose.yml`, `compose.yml`, `.env.example`, `Makefile`, `README.md`). La branche `master` ne porte que le socle.

```sh
git fetch origin && git checkout <stack>
make <stack>-setup && make <stack>-compose-up   # ou <stack>-stack-up (Swarm)
```

88 stacks, classées par catégorie (uniquement celles publiées sur le remote `l2dw`). Les tags sont indicatifs.

### Plateforme & Docker

| Stack | Description | Tags |
|---|---|---|
| `dokploy` | Plateforme de déploiement d'applications | paas, deploy, swarm |
| `traefik` | Reverse proxy HTTP/HTTPS et load balancer (ingress partagé, certs dumper) | proxy, ingress, tls |
| `portainer` | Interface de gestion Docker (CE) | docker, ui |
| `arcane` | Interface moderne de gestion Docker | docker, ui |
| `docker-socket-proxy` | Proxy filtré en lecture seule de l'API Docker | docker, proxy, sécurité |
| `registry` | Registre d'images Docker privé | registry, oci |
| `homepage` | Tableau de bord des applications | dashboard |
| `s3-mirror` | Miroir périodique rclone vers S3 | backup, s3, rclone |

### Réseau & accès

| Stack | Description | Tags |
|---|---|---|
| `adguard` | DNS avec blocage de publicités sur tout le réseau | dns, adblock |
| `teleport` | Accès sécurisé à l'infrastructure (SSH, apps, bases) | accès, zero-trust |
| `guacamole` | Passerelle d'accès distant sans client (RDP/SSH/VNC) | accès, bureau distant |
| `nginx` | Serveur HTTP de fichiers statiques | web, statique |

### Identité & sécurité

| Stack | Description | Tags |
|---|---|---|
| `authentik` | Fournisseur d'identité (SSO) | sso, oidc, saml |
| `keycloak` | Gestion d'identités et d'accès open source | sso, oidc, iam |
| `logto` | Identité OIDC avec console d'administration | oidc, iam |
| `vaultwarden` | Gestionnaire de mots de passe compatible Bitwarden | secrets, mots de passe |
| `openbao` | Gestion de secrets (fork libre de Vault) | secrets, kv |
| `infisical` | Plateforme de gestion de secrets | secrets |
| `crowdsec` | Prévention d'intrusion collaborative (LAPI) | ids, ips, sécurité |
| `trivy` | Serveur de scan de vulnérabilités | scan, cve, sécurité |
| `wazuh` | SIEM / XDR / HIDS | siem, xdr, sécurité |
| `siem` | Stack SIEM Elastic (Elasticsearch, Kibana, génération de certificats) | siem, elastic, tls |

### Observabilité & monitoring

| Stack | Description | Tags |
|---|---|---|
| `prometheus` | Collecte de métriques et monitoring | métriques, tsdb |
| `prometheus-agent` | Agent Prometheus (remote_write des métriques de nœuds) | métriques, agent |
| `alertmanager` | Routage et mise en sourdine des alertes | alertes |
| `grafana` | Tableaux de bord et visualisation | dashboard, métriques |
| `loki` | Backend de logs (OTLP natif) | logs, otlp |
| `tempo` | Backend de traces (OTLP) | traces, otlp |
| `jaeger` | Interface de traçage et collecteur OTLP | traces, otlp |
| `otel` | Collecteur OpenTelemetry (OTLP) | otlp, collecteur |
| `hyperdx` | Observabilité : logs, traces, sessions | logs, traces, apm |
| `openobserve` | Plateforme d'observabilité logs, métriques, traces | logs, métriques, traces |
| `oneuptime` | Observabilité, page de statut et gestion d'incidents | status, incidents |
| `uptime-kuma` | Supervision de disponibilité | uptime, status |
| `dozzle` | Visualiseur de logs Docker en temps réel | logs, docker |
| `ntfy` | Serveur de notifications push | notifications |
| `bugsink` | Suivi d'erreurs auto-hébergé (compatible Sentry) | erreurs, sentry |
| `hermes` | Tableau de bord de monitoring Hermes | monitoring, ia |

### Recherche & Elastic

| Stack | Description | Tags |
|---|---|---|
| `elasticsearch` | Moteur de recherche et d'analyse (HTTP) | search, elastic |
| `kibana` | Interface de visualisation Elastic | search, elastic, ui |
| `fleet-server` | Serveur Elastic Fleet | elastic, agents |
| `elastic-agent` | Agent Elastic (métriques de nœuds via Fleet) | elastic, agent |
| `meilisearch` | Moteur de recherche rapide | search |

### Bases de données & cache

| Stack | Description | Tags |
|---|---|---|
| `postgresql` | Serveur PostgreSQL | sql, postgres |
| `pgvecto` | PostgreSQL avec extension vectorielle pgvecto.rs | sql, postgres, vecteurs |
| `mysql` | Serveur MySQL | sql, mysql |
| `mariadb` | Serveur MariaDB | sql, mysql |
| `clickhouse` | Base analytique OLAP ClickHouse | olap, colonnes |
| `cockroach` | Base SQL distribuée CockroachDB | sql, distribué |
| `redis` | Magasin de données en mémoire | cache, kv |
| `memcached` | Cache mémoire clé/valeur | cache |

### Messagerie, streaming & mail

| Stack | Description | Tags |
|---|---|---|
| `rabbitmq` | Broker de messages | queue, amqp |
| `redpanda` | Streaming compatible Kafka | streaming, kafka |
| `posteio` | Serveur mail avec administration et webmail | mail, imap, smtp |
| `postfix-relay` | Relais Postfix sortant | mail, smtp, relay |
| `smtp-relay` | Relais SMTP sortant | mail, smtp, relay |
| `smtp` | Relais SMTP sortant (namshi/smtp, smarthost) | mail, smtp, relay |

### Stockage

| Stack | Description | Tags |
|---|---|---|
| `rustfs` | Stockage objet compatible S3 | s3, objet |
| `minio-client` | Sidecar CLI MinIO (mc) | s3, cli, sidecar |
| `s3-client` | Sidecar CLI S3 (mc) | s3, cli, sidecar |

### CI/CD & développement

| Stack | Description | Tags |
|---|---|---|
| `jenkins` | Serveur d'intégration continue Jenkins | ci, pipeline |
| `jenkins-agent` | Agent de build Jenkins | ci, agent |
| `woodpecker` | CI Woodpecker | ci, pipeline |
| `gitlab-ce` | Forge Git, CI/CD et DevSecOps auto-hébergée | git, ci, forge |
| `sonarqube` | Analyse de qualité et sécurité du code | qualité, sast |
| `sonatype` | Dépôt d'artefacts Sonatype Nexus | artefacts, registry |
| `renovate` | Bot de mise à jour des dépendances (job batch) | dépendances, batch |

### IA & automatisation

| Stack | Description | Tags |
|---|---|---|
| `litellm` | Passerelle / proxy LLM compatible OpenAI (clés virtuelles, UI) | llm, proxy, api |
| `open-webui` | Interface de chat LLM auto-hébergée | llm, chat, ui |
| `dsh` | Interface web DeepSeek Harness | llm, ui |
| `n8n` | Automatisation de workflows | workflow, no-code |

### Productivité & collaboration

| Stack | Description | Tags |
|---|---|---|
| `huly` | Gestion de projet tout-en-un | projet, collaboration |
| `plane` | Gestion de projet | projet, kanban |
| `hedgedoc` | Édition collaborative en markdown | notes, markdown |
| `siyuan` | Base de connaissances local-first | notes, second-brain |
| `nextcloud` | Cloud personnel : fichiers, agenda, contacts | fichiers, cloud |
| `paperless` | Gestion documentaire Paperless-ngx | documents, ocr |
| `nocodb` | Base de données no-code (alternative Airtable) | no-code, bdd |
| `netbox` | Documentation d'infrastructure et IPAM | ipam, dcim |
| `karakeep` | Marque-pages et notes (ex-Hoarder) | bookmarks, notes |
| `bytestash` | Gestionnaire de snippets de code | snippets, dev |
| `kitchenowl` | Listes de courses et recettes | maison, listes |
| `xibo` | CMS d'affichage dynamique | affichage, cms |
| `immich` | Bibliothèque photos et vidéos | photos, médias |

### Finance

| Stack | Description | Tags |
|---|---|---|
| `coinio` | Suivi des abonnements | abonnements, budget |
| `renewlet` | Suivi des abonnements et renouvellements | abonnements, budget |
| `wallos` | Gestionnaire d'abonnements personnels | abonnements, budget |

### Gabarits

| Stack | Description | Tags |
|---|---|---|
| `app` | Gabarit générique d'application (services web et TCP) | gabarit, template |
