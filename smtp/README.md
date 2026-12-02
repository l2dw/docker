# SMTP relay

Outbound SMTP relay (TCP 25) based on [namshi/smtp](https://github.com/namshi/docker-smtp), forwarding to an upstream smarthost (Google Workspace, university relay, …). TCP service: no Traefik, port published directly.

| File | Content |
|---|---|
| `docker-compose.yml` | Canonical stack (Make / Swarm), Homepage labels |
| `compose.yml` | Twin file (identical, no Traefik is used by this stack) |

```sh
make smtp-setup
make smtp-compose-up    # Docker Compose
make smtp-stack-up      # Docker Swarm
make smtp-debug
make smtp-debug-logs
make smtp-test-send
```

`make smtp-setup` creates `smtp/.env`, syncs `DEFAULT_NETWORK_EXTERNAL` and warns when the smarthost or `SMTP_MAILNAME` is not set. Never commit `smtp/.env` (it holds `SMTP_SMARTHOST_PASSWORD`).

## Env files

`SMTP_ENV_FILE` (default `.env.example`, relative to `smtp/`) is loaded via Compose `env_file`; use `.env` in production. The `environment:` list overrides the file. `docker stack deploy` does not load `env_file` reliably: Swarm relies on Make exporting the env and on `environment:` interpolation, so deploy with `make smtp-stack-up`. `APP_NAME` is unused for routing (no Traefik) but kept for Dokploy.

## Base path

Not applicable: SMTP is a TCP service (no HTTP, no Traefik). `SMTP_HOMEPAGE_URL` stays empty.

## Networks

Default is the stack-local `smtp-network` (`DEFAULT_NETWORK_EXTERNAL=false`), created by Compose or Swarm. To join the shared Dokploy overlay set `DEFAULT_NETWORK_NAME=dokploy-network` and `DEFAULT_NETWORK_EXTERNAL=true` (the setup target synchronizes the flag). Manual: `docker network create smtp-network --driver overlay` (Swarm).

## Volumes

None: the relay keeps no persistent state in this stack (the mail queue is transient).

## Ports

TCP `SMTP_PUBLISHED_PORT` (default 25) maps to container port `SMTP_PORT` (25), long-form `ports:` in `ingress` mode (`SMTP_PORT_MODE=host` to keep the client source IP).

## Configuration

Copy `smtp/.env.example` into the parent `devops/docker-templates/.env` (Makefile exports those keys for `make smtp-compose-up` / `make smtp-stack-up`). Adjust `SMTP_RELAY_NETWORKS` so it starts with `:` and lists the subnets allowed to submit mail on port 25.

The image is [namshi/smtp](https://github.com/namshi/docker-smtp). Compose maps `SMTP_SMARTHOST_*` to the image `SMARTHOST_*` variables, and `SMTP_RELAY_*` to the alternative `RELAY_*` / `SMTP_USER` / `SMTP_PASS` mode. Use one mode only.

### Google

1. Turn on 2-Step Verification for the account.
2. Create an [App Password](https://myaccount.google.com/apppasswords) (Mail / Other).
3. In `.env`:

#### Google Workspace (authenticated smarthost)

Use `smtp.gmail.com` with the same App Password as above, or a service account / delegated mailbox if your admin allows it.

```env
SMTP_RELAY_HOST=smtp.gmail.com
SMTP_RELAY_PORT=587
SMTP_RELAY_USER=you@yourdomain.com
SMTP_RELAY_PASS=your-app-password
SMTP_SMARTHOST_ALIASES=*.gmail.com
```


#### Google Workspace SMTP relay (`smtp.gmail.com`)

For server IP–based relay without per-message credentials, configure [SMTP relay service](https://support.google.com/a/answer/2956491) in the Admin console (allowed senders / IP). Then point the container at the relay host:

```env
SMTP_RELAY_HOST=smtp.gmail.com
SMTP_RELAY_PORT=587
SMTP_SMARTHOST_ALIASES=*.google.com
```

`SMTP_RELAY_USER` / `SMTP_RELAY_PASS` are only required if your Workspace policy uses SMTP authentication on that route.

## Testing

Run these from the repository root after `make smtp-compose-up` (or `make smtp-stack-up` on Swarm).

### 1. Container and port

```sh
docker ps --filter name=smtp
make smtp-compose-logs
# or: docker logs -f smtp-smtp-1
```

Expect the container **Up** and port **25** published (e.g. `0.0.0.0:25->25/tcp`). Change the host port with `SMTP_PUBLISHED_PORT` in `.env` if 25 is already in use.

### 2. SMTP handshake (no mail sent)

```sh
{ sleep 0.2
  printf 'HELO test.local\r\n'
  sleep 0.2
  printf 'QUIT\r\n'
} | nc -w 5 127.0.0.1 25
```

Expected:

- `220 smtp.example.com ESMTP ...`
- `250 ... Hello test.local [...]`
- `221 ... closing connection`

If you see **554 synchronization error**, wait for the `220` line before sending commands (or use `swaks` below).

Clients must be allowed by `SMTP_RELAY_NETWORKS` (must start with `:`). On Docker Desktop for Mac, connections often appear as `192.168.65.1`; a value like `:192.168.31.0/16` covers all of `192.168.0.0/16`.

### 3. Send a test message

**Script** (`bin/send-test-email.sh` — does not read `.env`; use exported vars or flags):

```sh
export SMTP_HOST=127.0.0.1 SMTP_PORT=25 SMTP_TO=you@example.com SMTP_FROM=you@gmail.com
make smtp-test-send

./bin/send-test-email.sh --from you@gmail.com --to someone@example.com --host 127.0.0.1 --port 25
make smtp-test-send ARGS='--to someone@example.com'
```

CLI flags `--from`, `--to`, `--host`, `--port` override `SMTP_FROM`, `SMTP_TO`, `SMTP_HOST`, `SMTP_PORT`. Optional: `SMTP_SUBJECT`, `SMTP_BODY`. Default sender is `$HOSTNAME@$DOMAIN` (system hostname + `SMTP_MAILNAME` or `local`). Uses `swaks` if installed, otherwise `python3`.

**swaks** (manual):

```sh
brew install swaks   # if needed

swaks \
  --server 127.0.0.1:25 \
  --from 'you@yourdomain.com' \
  --to 'your-inbox@gmail.com' \
  --header 'Subject: smtp test' \
  --body 'If you receive this, the relay works.'
```

Use `127.0.0.1:2525` if you mapped `SMTP_PUBLISHED_PORT=2525`.

**telnet** (manual):

```sh
telnet 127.0.0.1 25
```

```text
HELO test.local
MAIL FROM:<you@yourdomain.com>
RCPT TO:<your-inbox@gmail.com>
DATA
Subject: smtp test

Test body.
.
QUIT
```

Success at the relay: `250` after the message body (`.` on its own line). Failures show as `550` / `554` or the connection closes — note the exact response.

### 4. Logs and upstream delivery

While sending, watch logs:

```sh
make smtp-compose-logs
```

Look for:

- **Accepted locally** — `250` for `RCPT` / `DATA`
- **Handoff to upstream** — no immediate `rejected` after the message is queued
- **Smarthost / auth errors** — `authentication failed`, `all hosts for 'smtp.gmail.com' have been abandoned`, etc.

For Gmail / Google Workspace via `SMTP_RELAY_HOST=smtp.gmail.com`, set `SMTP_SMARTHOST_ALIASES=*.gmail.com` in `.env` and recreate the stack.

Confirm delivery in the recipient inbox (check spam). Delivery can take a minute.

### 5. Test from an application

Point the app at `host:25` (or the server hostname when remote). TLS is between the relay and the upstream provider, not required on the local hop to this container. Send one message and compare application logs with `make smtp-compose-logs`.

### Checklist

| Step | Good sign |
|------|-----------|
| `docker ps` | Container **Up**, port 25 (or `SMTP_PUBLISHED_PORT`) mapped |
| `nc` / `HELO` | `220` then `250` |
| `swaks` / telnet | `250` after message body |
| Logs | No auth / reject errors after send |
| Inbox | Test mail arrives |

### Common failures

- **Relay rejects the client** — widen `SMTP_RELAY_NETWORKS` to include your Docker bridge or LAN subnet.
- **Gmail `530 Authentication Required`** — relay accepted mail locally but Gmail rejected AUTH. For `smtp.gmail.com`, set `SMTP_SMARTHOST_ALIASES=*.gmail.com` (namshi matches `passwd.client` by host name), plus user/pass; recreate the stack. Check `docker exec smtp-smtp-1 cat /etc/exim4/passwd.client` shows `*.gmail.com:...`. If the file exists and AUTH still fails, regenerate the [App Password](https://myaccount.google.com/apppasswords) (16 characters, no spaces in `.env`).
- **Port 25 in use on the host** — set `SMTP_PUBLISHED_PORT=2525` and test against that port.
- **linux/amd64 on Apple Silicon** — image may run under emulation; check logs for crashes or timeouts.
