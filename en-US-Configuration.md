# Configuration

[Home](Home) · [简体中文](zh-CN-Configuration) · [Installation and Updates](en-US-Installation)

Production configuration is split between Compose mounts and the in-application **Settings** pages. Do not treat variables left in an older `.env` example as proof of a current feature. Only settings used by the current deployment flow are documented below.

## Compose variables

| Variable | Default | Purpose |
| --- | --- | --- |
| `WEB_PORT` | `3000` | Host port for the Web application |
| `PUID` | `1000` | User ID used by the container process |
| `PGID` | `1000` | Group ID used by the container process |
| `STORAGE_PATH` | `./data/storage` | Persistent application-data directory on the host |

An `.env` file next to `compose.yaml` can contain:

```dotenv
WEB_PORT=3000
PUID=1000
PGID=1000
STORAGE_PATH=./data/storage
```

The unified image creates and reuses a session secret in persistent application storage. Copy the complete `STORAGE_PATH`, not only the database file, when moving the application.

## Application storage and library mounts

`STORAGE_ROOT` defaults to `/app/storage` in the container and stores the database, session secret, caches, logs, and other application data. It is not a library directory.

Expose every host library at a container-visible path, for example:

```yaml
volumes:
  - ${STORAGE_PATH:-./data/storage}:/app/storage
  - /srv/books:/libraries/books
  - /srv/comics:/libraries/comics
```

Then select the matching container path in the path tree. A watched folder may be any existing, readable absolute directory visible to the application. A browser-upload destination must also be writable and inside an enabled watched folder. In Docker, do not enter a host-only path that has not been mounted into the container.

## In-application settings

The current configuration surfaces are:

- **Settings → Library Sources and Import**: watched folders, file manager, import history, file stability, allowed extensions, and ignore rules
- **Settings → Smart Organization**: local metadata priority, external metadata providers, and sidecar OPF/cover writing
- **Settings → Email and Kindle**: the current user's Kindle address and delivery history; system administrators can configure shared SMTP
- **Settings → OPDS**: service toggle and the public URL reachable by third-party readers
- **Settings → Data and System**: database backup and restore
- **Settings → System Health / System Logs**: runtime status and diagnostics

Save SMTP, the Kindle recipient, and the OPDS public URL on those pages. They do not need to be repeated in the Compose example.

## Reverse proxy

Proxy to `http://server-address:WEB_PORT` and forward `Host`, `X-Forwarded-For`, and `X-Forwarded-Proto`. Only the Web port needs to be public; do not expose the internal FastAPI port `8000` directly to the internet.

For OPDS, enter the HTTPS URL that a third-party reader can actually reach under **Settings → OPDS**. OPDS uses an Ermao Books account with HTTP Basic authentication. Do not expose its URL or credentials in logs, screenshots, or public configuration.

## Apply changes

In-application settings take effect immediately or through their documented background task. After changing Compose or `.env`, run:

```bash
docker compose up -d
docker compose logs --tail=100 web
```
