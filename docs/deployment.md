# Deploying FlickSync

FlickSync is a single, small, stateless-at-the-infrastructure-level service: one process, everything in
memory, no database, no Redis. Rooms are ephemeral; a restart ends all rooms (clients see the socket drop,
reconnect, and get `ROOM_NOT_FOUND`).

## Quick guide: published images (no build)

**1. Get the files.** In an empty folder, download [`docker-compose.yml`](../docker-compose.yml) and create `.env`
next to it:

```bash
PANEL_PASSWORD=                                  # 10+ characters: openssl rand -base64 18
FLICKSYNC_PUBLIC_URL=https://sync.example.com    # the address Flick clients use
TRUST_PROXY=true                                 # only if a reverse proxy sits in front of the panel
```

Local test or home network without HTTPS: use `FLICKSYNC_PUBLIC_URL=http://IP-OF-THE-MACHINE:8787`, leave
`TRUST_PROXY` out, and add `PANEL_BIND=0.0.0.0` to open the panel from another machine.

**2. Start.**

```bash
docker compose up -d
docker compose ps                        # both services should be "healthy"
curl http://localhost:8787/health
```

**3. Set up.** Open the panel (`http://localhost:3000`, or your panel domain), switch **Watch Together** on and copy
the invitation into Flick.

**Ports.** `8787` is for Flick clients, `3000` is the panel (this machine only by default). `8788` is the admin API,
used by the panel inside Docker: never publish it.

**With HTTPS**, pick your case:

* **Nginx or Caddy on the same machine:** point one domain at `127.0.0.1:8787` and one at `127.0.0.1:3000`
  ([examples](#reverse-proxy-and-websockets)). Change `"8787:8787"` to `"127.0.0.1:8787:8787"` in the compose file.
* **Dokploy:** create a Compose service with this file, **delete both `ports:` blocks** (Dokploy itself uses port
  3000), put the variables in the environment tab, then add a domain for `flick-modules` (port `8787`) and one for
  `panel` (port `3000`).
* **Traefik on one domain:** see [below](#one-domain-for-several-components-traefik).

**Update.** Download the new `docker-compose.yml` (it names the image version), then `docker compose pull && docker compose up -d`.
Your settings and signing key stay in the `flicksync-data` volume.

**Coming from an earlier setup?** `docker-compose.yml` used to build from source; that file is now
`docker-compose.dev.yml`. If you deploy from the Git repository, point your platform at it. Both files set
`FLICKSYNC_ADMIN_PORT` and the panel's `FLICKSYNC_URL` for you. If you run the two containers separately, set
`FLICKSYNC_ADMIN_PORT=8788` on the server and `FLICKSYNC_URL=http://<server>:8788` on the panel.

## From source: Docker Compose on a VPS

```bash
git clone <repo> flicksync && cd flicksync
cp .env.example .env
# edit .env: set PANEL_PASSWORD (10+ characters; the panel exits without it)
#            and FLICKSYNC_PUBLIC_URL=https://sync.example.com (your public address)
# FlickSync is off by default: switch it on in the panel, or set FLICKSYNC_ENABLED=true in .env
docker compose -f docker-compose.dev.yml up -d --build
curl http://localhost:8787/health        # {"status":"ok",...}
docker compose exec flick-modules flicksync invite   # prints the invitation link for Flick
```

The invitation link is also printed in a banner in the startup logs (`docker compose logs flick-modules`).

The repository has a single `Dockerfile` with two targets, `flicksync` (the default) and `panel`; compose builds each
into its own container. The FlickSync image is multi-stage (Rust build → `distroless/cc` runtime), runs as a non-root user, has no shell or package
manager, and carries a `HEALTHCHECK` (`flicksync healthcheck`, a built-in probe, since the image has no curl).
`docker-compose.dev.yml` also runs it read-only with all capabilities dropped. Put a TLS-terminating reverse proxy in
front (below): Flick clients should use `https://` / `wss://`.

Update: `git pull && docker compose -f docker-compose.dev.yml up -d --build`.

Settings are made in the panel, with the environment as the fallback; every variable is documented in
[configuration.md](configuration.md) (`.env.example` has the first-start ones). Only `PANEL_PASSWORD` is required. Without `FLICKSYNC_AUTH_KEYS` / `FLICKSYNC_AUTH_KEYS_FILE`, a signing key is generated on
first start into `FLICKSYNC_DATA_DIR` (default `./data`, `/data` in the image; file `auth_keys`, mode 0600) and
reused afterwards. **Keep that directory on a persistent volume** (the compose file does): if it is lost, a new key
is generated and the old invitation stops working. The service refuses to start if the file exists but is empty or
corrupt; it never regenerates a key silently. Set `FLICKSYNC_PUBLIC_URL` so invitations carry your real address.

### Web panel

The `panel` service starts by default on port 3000 (see [../panel/README.md](../panel/README.md)). It needs
`PANEL_PASSWORD` in `.env` (the panel and FlickSync derive the admin token from it) and exits with a clear message
without it; `ENABLE_WEB_PANEL=false` turns it off. Put the panel behind your TLS reverse proxy like FlickSync, and forward `X-Forwarded-Proto` and
`X-Forwarded-For`. Use `docker compose -f docker-compose.dev.yml up -d flick-modules` to run FlickSync alone and skip building the panel.

### Invitation and key management

| Need | How |
|---|---|
| Show the invitation | startup banner in the logs, or `flicksync invite` (`docker compose exec flick-modules flicksync invite`) |
| QR code in the terminal | `flicksync invite --qr` |
| Rotate | `flicksync invite --rotate` adds a key (new kid, same server id), keeps the old one valid and prints the new invitation; **restart** the service so it loads the new key |

The secret is printed only by the banner and by `flicksync invite`; logs and errors show `<redacted>`.
There is deliberately no HTTP endpoint returning the key. With `FLICKSYNC_AUTH_KEYS[_FILE]` set, nothing is
generated, the banner is not printed (existing installs behave exactly as before), `flicksync invite` builds the
link from the newest configured key, and `--rotate` is refused (rotate in your own configuration).

`/ready` stays 503 until a key is loaded.

## Dokploy / Coolify

1. Create an application from the Git repository using the **Dockerfile** build type (or the Compose file). The `Dockerfile` has two targets: leave the target empty for FlickSync, or set it to `panel` for a separate panel application.
2. Set `FLICKSYNC_PUBLIC_URL` (your domain) and mount a persistent volume on `/data` (holds the generated signing key and `settings.json`). Read the invitation from the logs or run `flicksync invite` in the container terminal. Alternatively set `FLICKSYNC_AUTH_KEYS` yourself as a *secret* variable.
3. Container port: `8787` (or your `FLICKSYNC_PORT`). Attach your domain; the platform's Traefik/Caddy handles TLS.
4. Health check path: `/health` (platforms that use the Docker `HEALTHCHECK` need nothing).
5. Run **one** replica (rooms live in the memory of one instance, see [scaling.md](scaling.md)).

WebSockets work through Traefik (Dokploy, Coolify) without extra configuration.

## Bare-metal Linux

```bash
cargo build --release          # Rust ≥ 1.88
sudo install -m 0755 target/release/flicksync /usr/local/bin/
```

`/etc/systemd/system/flicksync.service`:

```ini
[Unit]
Description=FlickSync
After=network-online.target
Wants=network-online.target

[Service]
User=flicksync
DynamicUser=yes
EnvironmentFile=/etc/flicksync.env      # chmod 600; set FLICKSYNC_DATA_DIR=/var/lib/flicksync and FLICKSYNC_PUBLIC_URL
StateDirectory=flicksync               # persistent /var/lib/flicksync for the generated key
ExecStart=/usr/local/bin/flicksync
Restart=on-failure
RestartSec=2
TimeoutStopSec=15
# Hardening
NoNewPrivileges=yes
ProtectSystem=strict
ProtectHome=yes
PrivateTmp=yes
LimitNOFILE=65536
```

`systemctl enable --now flicksync`. SIGTERM/SIGINT trigger a graceful shutdown (rooms closed, sockets drained).
Raise `LimitNOFILE` if you expect thousands of simultaneous connections.

## One domain for several components (Traefik)

FlickSync is not the only component of a Flick Server, so a single domain can serve them side by side, each under its
own path prefix, without a second subdomain. The panel keeps the root; FlickSync lives under `/services` and the proxy strips
the prefix, so FlickSync itself needs no change and no extra hop:

```yaml
# docker-compose.override.yml (Traefik v3, entrypoint websecure, certresolver le)
# With the dev file, name both: -f docker-compose.dev.yml -f docker-compose.override.yml
services:
  flick-modules:
    ports: !reset []        # Traefik reaches it over the Docker network (Compose 2.24+)
    labels:
      - traefik.enable=true
      - traefik.http.routers.flicksync.rule=Host(`flick.example.com`) && PathPrefix(`/services`)
      - traefik.http.routers.flicksync.entrypoints=websecure
      - traefik.http.routers.flicksync.tls.certresolver=le
      - traefik.http.routers.flicksync.priority=100
      - traefik.http.routers.flicksync.middlewares=flicksync-strip
      - traefik.http.middlewares.flicksync-strip.stripprefix.prefixes=/services
      - traefik.http.services.flicksync.loadbalancer.server.port=8787
  panel:
    ports: !reset []
    labels:
      - traefik.enable=true
      - traefik.http.routers.panel.rule=Host(`flick.example.com`)
      - traefik.http.routers.panel.entrypoints=websecure
      - traefik.http.routers.panel.tls.certresolver=le
      - traefik.http.services.panel.loadbalancer.server.port=3000
```

Then set `FLICKSYNC_PUBLIC_URL=https://flick.example.com/services` so the invitation link carries the prefix
(`flickserver://flick.example.com/services/?v=1&tls=1#k=...`). Clients append every API path, `ws_path` included, to that
base. WebSockets pass through Traefik without extra configuration. The `ports: !reset []` lines unpublish the host ports: only Traefik
reaches the containers. The compose services must also be on a network Traefik shares (add `networks:` as in your
Traefik setup).

## Reverse proxy and WebSockets

The WebSocket endpoint is `GET /api/v1/rooms/{id}/ws` (an HTTP/1.1 `Upgrade`). The proxy must forward the
upgrade and must not time out idle connections faster than FlickSync pings (every 20 s by default).

### Nginx

```nginx
map $http_upgrade $connection_upgrade { default upgrade; '' close; }

server {
    listen 443 ssl http2;
    server_name sync.example.com;
    # ssl_certificate ... ;

    location / {
        proxy_pass http://127.0.0.1:8787;
        proxy_http_version 1.1;                       # required for WebSockets
        proxy_set_header Upgrade $http_upgrade;       # required
        proxy_set_header Connection $connection_upgrade;
        proxy_set_header Host $host;
        proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
        proxy_set_header X-Forwarded-Proto $scheme;
        proxy_read_timeout 3600s;                     # default 60s would cut idle sockets
        proxy_send_timeout 3600s;
        proxy_buffering off;
    }
}
```

### Traefik (Docker labels)

```yaml
labels:
  - traefik.enable=true
  - traefik.http.routers.flicksync.rule=Host(`sync.example.com`)
  - traefik.http.routers.flicksync.entrypoints=websecure
  - traefik.http.routers.flicksync.tls.certresolver=letsencrypt
  - traefik.http.services.flicksync.loadbalancer.server.port=8787
```
Traefik proxies WebSockets natively. Do not add a response-compression or buffering middleware to this router.

### Cloudflare proxy

WebSockets are supported on all plans (enable "WebSockets" in Network if it is off). Cloudflare drops connections that
are idle for ~100 s; FlickSync's 20 s ping keeps them open. Keep `FLICKSYNC_WS_PING_INTERVAL` well below 100.

### Caddy

```
sync.example.com {
    reverse_proxy 127.0.0.1:8787
}
```

## Upgrading to panel-managed settings

* Settings are stored in `/data/settings.json` (the volume already mounted). Stored values beat the environment.
* Modules are **off by default**. To keep an existing install running, set `FLICKSYNC_ENABLED=true` (and keep
  `FLICKDD_ENABLED=true` if used) once, or enable the modules from the panel.
* FlickSync and the panel derive the admin token from `PANEL_PASSWORD` (see [admin-api.md](admin-api.md)).
  `FLICKSYNC_ADMIN_TOKEN` is no longer read: remove it from `.env`. The admin API token is derived from
  `PANEL_PASSWORD`, so an install that only had the old token must now set `PANEL_PASSWORD` (10+ characters), or the
  admin API and the panel stay off.
* CORS is always active now, even with `FLICKSYNC_CORS_ORIGINS` empty. A preflight (`OPTIONS`) from an origin that is
  not listed answers `200` without `Access-Control-Allow-Origin` (the browser then blocks the request) instead of
  `405`; responses carry `Vary: origin, access-control-request-method, access-control-request-headers`; origins are
  matched case-insensitively. Native clients send no `Origin` and are unaffected.
* FlickDD statistics and download history live in the running module: every stop or reload of FlickDD (panel,
  admin API or restart) starts them from zero.
* `/ready` reports whether the signing keys are loaded; it no longer turns `503` during graceful shutdown. An invalid
  `FLICKSYNC_AUTH_KEYS` now exits with code 2 instead of 1.
* Do not expose `/admin` through the reverse proxy.

## Operations

- **Health**: `GET /health` (liveness), `GET /ready` (503 until the signing keys are loaded).
- **Logs**: structured via `tracing`; `FLICKSYNC_LOG_FORMAT=json` for log shippers, `FLICKSYNC_LOG_LEVEL=info`
  (or `info,flicksync::room=debug`). Events include `room_id`, `participant_id` and `server_id`. Tokens, passwords and chat
  contents are never logged (and query strings are not logged).
- **Logs in the panel**: the server also keeps its last `FLICKSYNC_LOG_BUFFER` lines (default `2000`, at most `10000`,
  `0` turns this off; read at start) **in memory only**, for the panel's Logs page and `GET /admin/v1/logs`. They are
  lost on every restart: keep `docker compose logs` or a log shipper for history. The same level filter applies, and
  values that look like secrets (after `Bearer `, `token=...`, fields named like a token, password or key) are stored
  as `<redacted>`.
- **Metrics** (optional): `FLICKSYNC_METRICS_ENABLED=true` exposes Prometheus text at `GET /metrics`
  (`rooms_active`, `participants_active`, `websocket_connections`, `rooms_created_total`, `messages_received_total`,
  `sync_corrections_total`, `rtt_average_milliseconds`, `auth_failures_total`, …). Protect it with
  `FLICKSYNC_METRICS_TOKEN` or expose it only on the internal network.
- **Client IPs**: FlickSync rate-limits per authenticated user, not per IP. Throttle anonymous traffic (failed logins,
  connection floods) in the reverse proxy / firewall, e.g. `limit_req` in Nginx.
- **CORS / Origin**: `FLICKSYNC_CORS_ORIGINS=https://app.example.com` for browser-hosted clients. Native clients need nothing.
  The same list gates the WebSocket `Origin` header; `*` is rejected at startup.
- **Capacity**: each connection costs a few KiB; a small VPS handles thousands of connections. Tune
  `FLICKSYNC_MAX_CONNECTIONS`, `FLICKSYNC_MAX_ROOMS`, `FLICKSYNC_MAX_ROOM_SIZE`.
