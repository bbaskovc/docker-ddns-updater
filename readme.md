# Docker DDNS Updater Template

Small Docker template for running [qmcgaw/ddns-updater](https://hub.docker.com/r/qmcgaw/ddns-updater) with a bind-mounted data directory and JSON configuration file.

This template is set up to:

- persist configuration and update history in a local `data` folder
- check your public IP every 5 minutes
- avoid exposing the web UI directly because this stack is expected to sit behind a reverse proxy such as Caddy

## Files

- `docker-compose.yml` starts the container
- `config.json` is an example DDNS provider configuration
- `data/` should contain the live `config.json` and the updater state files

## Prerequisites

- Docker
- Docker Compose
- A supported DDNS provider account and API token

## Folder Setup

The container stores its data in `/updater/data`, which is mapped to `./data` on the host.

Create the folder before starting the stack.

### Linux

```sh
mkdir -p data
touch data/config.json
chown 1000:1000 data data/config.json
chmod 700 data
chmod 600 data/config.json
```

Why this matters:

- the container runs as user ID `1000` by default
- it needs write access to the `data` directory
- it only needs read access to `config.json`, but stricter permissions are preferable because the file contains secrets

## Configure `config.json`

Copy the example from the repository root into `data/config.json`, then replace the placeholder values with your real provider settings.

Example:

```json
{
  "settings": [
    {
      "provider": "desec",
      "domain": "yourname.dedyn.io",
      "token": "your_token",
      "ip_version": "ipv4"
    }
  ]
}
```

Notes:

- `provider` must match one of the providers supported by `ddns-updater`
- `domain` is the record you want updated
- `token` is provider-specific and should be treated as a secret
- `ip_version` can usually be `ipv4`, `ipv6`, or both depending on provider support

This repository keeps an example `config.json` at the root for reference, but the running container should use `data/config.json`.

## Compose Configuration

Current compose file:

```yaml
services:
  ddns-updater:
    image: qmcgaw/ddns-updater:latest
    container_name: ddns-updater
    restart: unless-stopped
    volumes:
      - ./data:/updater/data
    environment:
      - TZ=Europe/Ljubljana
      - PERIOD=5m
```

What it does:

- mounts `./data` into the container so configuration and update history persist
- sets the container timezone with `TZ`
- checks for IP changes every 5 minutes with `PERIOD=5m`

## Start the Container

```sh
docker compose up -d
```

Check logs:

```sh
docker compose logs -f ddns-updater
```

Stop it:

```sh
docker compose down
```

## Web UI

The upstream image serves a web UI on port `8000` inside the container.

This template does not publish that port because the compose file is intended to be used behind a reverse proxy.

If you want direct local access instead, add this to the service in `docker-compose.yml`:

```yaml
ports:
  - "8000:8000"
```

Then open `http://localhost:8000`.

## Persistence

The `data` directory will contain:

- `config.json` with your provider settings
- `updates.json` created by the application to track previous IP updates
- optional backup files if you enable backup-related environment variables

Do not commit `data/config.json` with real secrets.

## Useful Changes

- Change `TZ=Europe/Ljubljana` to your own timezone
- Change `PERIOD=5m` if you need a different check interval
- Pin the image to a specific version instead of `latest` if you want predictable upgrades

## Upstream Documentation

For provider-specific configuration options, see the upstream project documentation:

- GitHub: https://github.com/qdm12/ddns-updater
- Docker Hub: https://hub.docker.com/r/qmcgaw/ddns-updater
# deSEC DDNS Updater (Docker + Portainer)

Lightweight setup for automatic DNS updates using deSEC.io with a web UI.

This project uses `qmcgaw/ddns-updater` to:
- monitor public IP
- update DNS A record when IP changes
- provide a simple web UI for status and logs

---

## Features

- automatic IP detection (IPv4 / IPv6)
- updates only when IP changes
- web UI for monitoring
- multi-domain support
- ARM compatible (Raspberry Pi)

---

## Project structure

```
ddns-updater/
├── docker-compose.yml
└── data/
    └── config.json
```

---

## docker-compose.yml

```
version: "3.8"

services:
  ddns-updater:
    image: qmcgaw/ddns-updater:latest
    container_name: ddns-updater
    restart: unless-stopped
    ports:
      - "8000:8000"
    volumes:
      - ./data:/updater/data
    environment:
      - TZ=Europe/Ljubljana
      - PERIOD=5m
      - LOG_LEVEL=info
```

---

## config.json

```
{
  "settings": [
    {
      "provider": "desec",
      "domain": "yourname.dedyn.io",
      "token": "your_token",
      "ip_version": "ipv4"
    }
  ]
}
```

---

## Run

```
docker compose up -d
```

---

## Web UI

Open in browser:

```
http://<server-ip>:8000
```

---

## Multiple domains example

```
{
  "settings": [
    {
      "provider": "desec",
      "domain": "home.dedyn.io",
      "token": "TOKEN"
    },
    {
      "provider": "desec",
      "domain": "nas.dedyn.io",
      "token": "TOKEN"
    }
  ]
}
```

---

## Notes

- `@` = root domain
- "home" = subdomain (home.yourdomain)
- token is created in deSEC dashboard
- updates are throttled automatically

---

## Optional improvements

- reverse proxy (Caddy / Nginx)
- HTTPS via Let's Encrypt
- restrict UI access (auth / firewall)

---

## License

MIT (same as upstream project)
