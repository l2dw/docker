# Wazuh (single node)

[Wazuh](https://documentation.wazuh.com/current/deployment-options/docker/index.html) SIEM / XDR / HIDS as a single-node stack, based on the official [`wazuh-docker`](https://github.com/wazuh/wazuh-docker) `single-node` deployment, tag **v4.14.11** (images `wazuh/wazuh-manager`, `wazuh/wazuh-indexer`, `wazuh/wazuh-dashboard` `4.14.11`; certs via `wazuh/wazuh-certs-generator:0.0.5`).

| Service | Role | Exposure |
|---------|------|----------|
| `wazuh-manager` | Wazuh server + Filebeat | agents `1514/tcp` (events), `1515/tcp` (enrolment), API `55000/tcp` (long-form `ports:`) |
| `wazuh-indexer` | OpenSearch-based indexer (9200, HTTPS) | overlay only, **not published** |
| `wazuh-dashboard` | Web UI (HTTPS **5601** in the container) | Traefik HTTP router, scheme `https` |

Overlap: this stack is an alternative SIEM to the existing `siem` stack (Elasticsearch + Kibana). They are independent (different names, networks, volumes) but both are memory hungry: do not run both on a small host.

## Quick start

`.env` is **not** read by `docker stack deploy` alone — use Make:

```sh
make wazuh-setup          # creates wazuh/.env, passwords, certs, appdata/internal_users.yml (nothing secret is printed)
make wazuh-stack-up       # Swarm
# or
make wazuh-compose-up     # Compose
```

`make wazuh-setup` (prerequisite of both `wazuh-stack-up` and `wazuh-compose-up`):

1. copies `.env.example` to `wazuh/.env` (`0600`);
2. generates `WAZUH_INDEXER_PASSWORD`, `WAZUH_DASHBOARD_PASSWORD`, `WAZUH_API_PASSWORD` (CSPRNG `openssl rand`, shape `Wz1-<48 hex>` so it satisfies the Wazuh API password policy) into `wazuh/.env` and the root `.env`; values are never displayed;
3. syncs `DEFAULT_NETWORK_EXTERNAL` with `DEFAULT_NETWORK_NAME` (`true` only for `dokploy-network`);
4. warns (never changes) when `vm.max_map_count < 262144` or `WAZUH_DOMAIN` is a placeholder;
5. runs `make wazuh-certs` when certificates are missing;
6. renders `appdata/internal_users.yml` (bcrypt hashes) from `config/wazuh_indexer/internal_users.yml.template` when absent (needs `htpasswd`).

Root `compose.yml` / `docker-compose.yml` / `README.md` are symlinks into `wazuh/`.

## Host requirement

The indexer needs `vm.max_map_count >= 262144` on the Docker host (set on the host, **never** changed automatically):

```sh
sudo sysctl -w vm.max_map_count=262144
# persist: echo 'vm.max_map_count=262144' | sudo tee /etc/sysctl.d/99-wazuh.conf
```

`make wazuh-setup` prints a WARNING when the local value is too low (or a note when it cannot be read, e.g. remote Docker host / macOS).

## Files

| File | Content |
|------|---------|
| [`compose.yml`](compose.yml) | Full stack, Homepage labels, no Traefik |
| [`docker-compose.yml`](docker-compose.yml) | Full stack, Traefik + Homepage on the dashboard (Make / Swarm) |
| [`indexer-compose.yml`](indexer-compose.yml) | `wazuh-indexer` only |
| [`manager-compose.yml`](manager-compose.yml) | `wazuh-manager` only |
| [`dashboard-compose.yml`](dashboard-compose.yml) | `wazuh-dashboard` only (Traefik + Homepage) |
| [`generate-certs.yml`](generate-certs.yml) | One-shot certificate generator (not a stack service) |
| `config/certs.yml` | Node names for the certificate generator |
| `config/wazuh_indexer/opensearch.yml` | Indexer config (mounted as `opensearch.yml`) |
| `config/wazuh_indexer/internal_users.yml.template` | Template for the indexer users (hash tokens, no secret) |
| `config/wazuh_dashboard/opensearch_dashboards.yml` | Dashboard config |
| `config/wazuh_cluster/wazuh_manager.conf` | Manager `ossec.conf` (mounted at `/wazuh-config-mount/etc/ossec.conf`) |

```sh
make wazuh-certs && make wazuh-setup
docker compose -f wazuh/indexer-compose.yml --env-file wazuh/.env up -d
docker compose -f wazuh/manager-compose.yml --env-file wazuh/.env up -d
docker compose -f wazuh/dashboard-compose.yml --env-file wazuh/.env up -d
```

The per-role files share the same default network. Start the indexer first. All bind mounts (certs, config, users file) are relative to `wazuh/` and must exist on the node that runs the service; under Swarm keep the stack on one node (single-node deployment).

Config files are secret-free templates; the node names are the official `wazuh.indexer`, `wazuh.manager`, `wazuh.dashboard`. The certificate tool only accepts an IP or a dotted DNS name, so the services carry **network aliases** with these dotted names (the compose service keys stay `wazuh-indexer` etc.).

## Certificates

`make wazuh-certs` runs the official generator once: `docker compose -f wazuh/generate-certs.yml run --rm generator`. Output goes to `wazuh/certs/` (gitignored; override with `WAZUH_CERTS_DIR`). It is skipped when `root-ca.pem` is already there (or when the directory is not readable by your user, the generator chowns files to the container uids). `WAZUH_CERTS_FORCE=1 make wazuh-certs` regenerates (new CA: recreate the whole stack afterwards). The generator downloads the Wazuh certs tool at run time, so it needs Internet access. Certificates are valid for the period set by the upstream tool; renew by regenerating.

## Users and passwords

| Variable | Account | Where it is applied |
|----------|---------|---------------------|
| `WAZUH_INDEXER_PASSWORD` | indexer `admin` | bcrypt hash in `appdata/internal_users.yml`; plain value to Filebeat / manager (`INDEXER_PASSWORD`) |
| `WAZUH_DASHBOARD_PASSWORD` | indexer `kibanaserver` | bcrypt hash in `appdata/internal_users.yml`; plain value to the dashboard keystore (`DASHBOARD_PASSWORD`) |
| `WAZUH_API_PASSWORD` | Wazuh API `wazuh-wui` | `API_PASSWORD` (manager creates/updates the user at start; dashboard connects with it) |

All three are empty in `.env.example` and generated by `make wazuh-setup`. The web UI login is `admin` / `WAZUH_INDEXER_PASSWORD` (read it from `wazuh/.env`).

**Hash wiring.** The indexer only accepts bcrypt hashes in `internal_users.yml`. `make wazuh-setup` automates this with `htpasswd -niBC 12` (password read from stdin, never in argv) and writes `appdata/internal_users.yml` (gitignored, mode `0644` because the indexer user must read the bind mount; it contains hashes only). If `htpasswd` is missing the setup stops and you must follow the official procedure by hand:

```sh
docker run --rm -ti docker.io/wazuh/wazuh-indexer:4.14.11 \
  bash /usr/share/wazuh-indexer/plugins/opensearch-security/tools/hash.sh   # prompts for the password
# copy config/wazuh_indexer/internal_users.yml.template to appdata/internal_users.yml
# and replace __ADMIN_HASH__ / __KIBANASERVER_HASH__ with the two hashes
```

Limits (please read):

- The indexer reads `internal_users.yml` only when it initialises the security index (first start on an empty `indexer_data` volume, `allow_default_init_securityindex: true`). Changing a password afterwards requires re-applying the security config (official `securityadmin.sh`, see the Wazuh docs "Changing the password" for Docker) — this stack does **not** automate it. Deleting `appdata/internal_users.yml` re-renders it from the current `.env`, but does not update an already-initialised indexer.
- The dashboard writes the API credentials into `wazuh.yml` (volume `dashboard_config`) on its first start; later changes of `WAZUH_API_PASSWORD` must also be applied there (or recreate that volume).
- The upstream demo users (`kibanaro`, `logstash`, `readall`, `snapshotrestore`, publicly known passwords) are intentionally omitted from the template.

## Traefik, TLS and base path

HTTP router on `wazuh-dashboard` only (`traefik.http.*`, router and service named `${APP_NAME:-wazuh}`, `APP_NAME=wazuh` in `.env.example`; Dokploy may override). The dashboard listens in **HTTPS** on `5601`, so the Traefik service has `loadbalancer.server.scheme=https`. Its certificate is signed by the stack's private CA (self-signed from Traefik's point of view): **Traefik must be configured with a `serversTransport` that has `insecureSkipVerify: true` (or trusts `certs/root-ca.pem`) and referenced by the service** — that is Traefik-side configuration, out of scope here and not set by this stack. Do not expose the manager API / agent ports through Traefik HTTP; they are published as TCP ports.

Agent ports: `WAZUH_PORT_MODE=ingress` (default, Swarm routing mesh) hides the agents' source IP behind NAT; set `host` to keep real source IPs. Optional syslog `514/udp` is a commented block in the compose files (also needs a syslog `<remote>` in `wazuh_manager.conf`).

### Base path

Subpath deployment is **not supported** by this stack (not verified against the Wazuh dashboard docs): `WAZUH_BASE_PATH=/` (Host-only routing on `WAZUH_DOMAIN`). `homepage.href` uses `WAZUH_HOMEPAGE_URL` (empty by default); `WAZUH_HOMEPAGE_SITEMONITOR` defaults to `https://wazuh-dashboard:5601`.

## Memory and restart window

| Service | Limit | Why |
|---------|-------|-----|
| `wazuh-indexer` | `2G`, `OPENSEARCH_JAVA_OPTS=-Xms1g -Xmx1g` | heap = half of the limit, rest for off-heap / page cache; minimum for a lab |
| `wazuh-manager` | `1G` | manager daemons + Filebeat |
| `wazuh-dashboard` | `1G` | Node.js UI |

These are small-lab minimums; Wazuh recommends several GB more for real workloads (raise `WAZUH_INDEXER_MEMORY_LIMIT` and `WAZUH_INDEXER_JAVA_OPTS` together). `*_RESTART_POLICY_WINDOW=300s` on all three (JVM warm-up, manager init, first index creation). Healthchecks use `curl` on loopback (present in the three images) and treat HTTP `200`/`30x`/`401` as up, with `start_period` env-driven (`WAZUH_<ROLE>_HEALTHCHECK_*`).

## Environment (`env_file`)

| Variable | Notes |
|----------|-------|
| `WAZUH_INDEXER_ENV_FILE` / `WAZUH_MANAGER_ENV_FILE` / `WAZUH_DASHBOARD_ENV_FILE` | Compose `env_file` (default `.env.example`, relative to `wazuh/`). `environment:` wins on conflicts. Use `.env` in prod |
| `WAZUH_DOMAIN`, `WAZUH_BASE_PATH` | Traefik `Host()` / `PathPrefix` |
| `WAZUH_*_PASSWORD` | generated, see above |

`env_file` applies to **Compose** (`compose-up` / `docker compose -f …`). For Swarm `stack deploy`, rely on the Make-exported root `.env` + `environment:` interpolation. Note: with `env_file` pointing at `.env`, all `WAZUH_*` keys (including the passwords) are also present in each container's environment.

## Networks

- Default: stack-local `wazuh-network` with `DEFAULT_NETWORK_EXTERNAL=false`, created by Swarm/Compose on deploy (or manually: `docker network create wazuh-network --driver overlay`).
- `make wazuh-setup` upserts `DEFAULT_NETWORK_EXTERNAL` to match `DEFAULT_NETWORK_NAME` (`true` only for `dokploy-network`).
- To join the shared Traefik/Dokploy overlay: `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true` (the network must already exist).
- Service DNS aliases `wazuh.indexer`, `wazuh.manager`, `wazuh.dashboard` are required by the TLS certificates.

## Volumes

One named volume per data directory; defaults are local named volumes `wazuh_<key>`.

| Compose key | Container path | Env prefix |
|-------------|----------------|------------|
| `api_config` | `/var/ossec/api/configuration` | `WAZUH_API_CONFIG_VOLUME_*` |
| `etc` | `/var/ossec/etc` | `WAZUH_ETC_VOLUME_*` |
| `logs` | `/var/ossec/logs` | `WAZUH_LOGS_VOLUME_*` |
| `queue` | `/var/ossec/queue` | `WAZUH_QUEUE_VOLUME_*` |
| `multigroups` | `/var/ossec/var/multigroups` | `WAZUH_MULTIGROUPS_VOLUME_*` |
| `integrations` | `/var/ossec/integrations` | `WAZUH_INTEGRATIONS_VOLUME_*` |
| `active_response` | `/var/ossec/active-response/bin` | `WAZUH_ACTIVE_RESPONSE_VOLUME_*` |
| `agentless` | `/var/ossec/agentless` | `WAZUH_AGENTLESS_VOLUME_*` |
| `wodles` | `/var/ossec/wodles` | `WAZUH_WODLES_VOLUME_*` |
| `filebeat_etc` | `/etc/filebeat` | `WAZUH_FILEBEAT_ETC_VOLUME_*` |
| `filebeat_var` | `/var/lib/filebeat` | `WAZUH_FILEBEAT_VAR_VOLUME_*` |
| `indexer_data` | `/var/lib/wazuh-indexer` | `WAZUH_INDEXER_DATA_VOLUME_*` |
| `dashboard_config` | `/usr/share/wazuh-dashboard/data/wazuh/config` | `WAZUH_DASHBOARD_CONFIG_VOLUME_*` |
| `dashboard_custom` | `/usr/share/wazuh-dashboard/plugins/wazuh/public/assets/custom` | `WAZUH_DASHBOARD_CUSTOM_VOLUME_*` |

| Mode | `EXTERNAL` | `TYPE` | `OPTS` | `PATH` |
|------|-----------|--------|--------|--------|
| Local named (default) | `false` | empty | empty | empty |
| Bind | `false` | `none` | `bind` | `/appdata/wazuh/indexer_data` |
| NFS | `false` | `nfs` | `addr=nfs-host,rw,nfsvers=4` | `:/exports/wazuh/indexer_data` |
| External | `true` | — | — | — (`NAME` = existing volume) |

```sh
# Bind example (indexer data; host dir must exist and be owned by uid 1000)
WAZUH_INDEXER_DATA_VOLUME_TYPE=none
WAZUH_INDEXER_DATA_VOLUME_OPTS=bind
WAZUH_INDEXER_DATA_VOLUME_PATH=/appdata/wazuh/indexer_data

# External / NFS
docker volume create wazuh_indexer_data
docker volume create --driver local --opt type=nfs \
  --opt o=addr=nfs.example.com,rw,nfsvers=4 --opt device=:/exports/wazuh/indexer_data wazuh_indexer_data
```

Certificates (`wazuh/certs/`) and `appdata/internal_users.yml` are host bind mounts (gitignored), not named volumes.

## Makefile

```sh
make wazuh-setup
make wazuh-certs                  # one-shot cert generation (also run by setup when missing)
make wazuh-pull-images
make wazuh-stack-up | wazuh-stack-down | wazuh-stack-upgrade
make wazuh-debug | wazuh-debug-logs
make wazuh-compose-up | wazuh-compose-down | wazuh-compose-logs
```

## Troubleshooting

- Indexer exits at boot: check `vm.max_map_count` and the cert file permissions (`wazuh/certs`).
- Dashboard "Wazuh API not reachable": check `WAZUH_API_PASSWORD` against the manager and the persisted `wazuh.yml` (volume `dashboard_config`).
- Rollback: `make wazuh-stack-down` / `wazuh-compose-down` keeps volumes; volumes, `certs/` and `appdata/` are removed only manually.
