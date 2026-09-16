# Installation and Updates

[Home](Home) · [简体中文](zh-CN-Installation) · [Quick Start](en-US-Quick-Start)

> v1.1.0 updates Docker/fnOS only. It does not build or provide new APKs/IPAs; mobile users keep their existing installers.

## Android v1.0.2 installation

The stable package is `com.ermao.library`, version 1.0.2 (versionCode 3), requiring Android 8.0 / API 26 or later. Download the APK and matching .sha256 file from [GitHub Releases](https://github.com/GMD170629/ermao-library/releases), verify the checksum, allow installation from your download app, then connect to the matching server and sign in.

Beta uses `com.ermao.library.beta`, can coexist with stable, and requires a separate sign-in. A development build with the stable package name may have an incompatible signature. Preserve its data and establish a backup plan before uninstalling. The synchronized iOS version does not imply an IPA delivery.

The 1.0 acceptance scope uses fresh application data and does not promise direct 0.x upgrades. Retain old storage and initialize a separate data directory. Deploy the matching backend before new clients, including the updated volume source-file deletion endpoint.

Stable Android v1.0.0 can upgrade to v1.0.2 while retaining app data. Download `ermao-books-1.1.0-all.fpk` and its SHA-256 from the v1.1.0 Release for fnOS. The Docker image `gamersgu/shuku-starship-web:1.1.0` supports amd64/arm64.

## Requirements

- Docker Engine and Docker Compose v2
- A `linux/amd64` or `linux/arm64` host
- Persistent directories for application data and original reading files
- A web port reachable from the devices that will use the application

For production, use [`docker-compose.prod.yml`](https://github.com/GMD170629/ermao-library/blob/main/docker-compose.prod.yml) and the `gamersgu/shuku-starship-web:prod` image.

## Directories and permissions

| Host directory | Container directory | Purpose |
| --- | --- | --- |
| Your library directory | `/libraries/books` (example) | Original reading files and watched folders |
| `${STORAGE_PATH:-./data/storage}` | `/app/storage` | SQLite, cache, logs, session keys, and other application data |

Add any number of library mounts, such as `/srv/books:/libraries/books` and `/srv/comics:/libraries/comics`, then select those container paths from the application path tree.

The container runs as `1000:1000` by default. `PUID` and `PGID` can change this identity. The selected user needs read/write access to application storage and upload destinations; read-only access is sufficient for an existing library that is only scanned and read.

Linux example:

```bash
id
sudo chown -R 1000:1000 ./library ./data/storage
sudo chmod -R u+rwX ./library ./data/storage
```

Avoid making the data directories world-writable. On a NAS, grant access to the selected UID/GID through the NAS permission manager.

## `.env`

Create `.env` next to `compose.yaml`:

```dotenv
WEB_PORT=3000
PUID=1000
PGID=1000
STORAGE_PATH=./data/storage
```

## Start and stop

```bash
docker compose up -d
docker compose ps
docker compose logs -f web
```

Stop the stack while retaining data:

```bash
docker compose down
```

## In-app updates

On supported deployments, administrators can open Settings → About and select Download update in the orange status bar. Once downloading, verification and extraction finish, select Update now, check the versions and confirm. Downloads keep services running. Installation pauses queue processing, waits for running tasks to finish and restarts application services. Do not stop the container or device during installation. Refreshing the page restores its status.

Older deployments must first upgrade manually to v1.1.0 through Docker or the fnOS package. Later in-app updates download versioned resources anonymously from GHCR; no GitHub account is needed. Allow access to ghcr.io and pkg-containers.githubusercontent.com. Follow the displayed guidance for incompatible environments.

## Update

Create an application backup and back up the full `STORAGE_PATH` before updating.

```bash
docker compose pull
docker compose up -d
docker compose ps
```

After updating, verify that:

- the container becomes `healthy`;
- `/api/health` succeeds;
- sign-in, library browsing, and readers still work;
- the import worker processes a new file.

## Move to another host

1. Stop the container on the old host.
2. Copy the complete `STORAGE_PATH` and every configured host library directory.
3. Keep `/app/storage` and every library's original container mount target on the new host. The database stores these absolute container paths.
4. Correct UID/GID ownership and permissions.
5. Start the container and verify the database, covers, and reading files.

## Reverse proxy

For a domain with HTTPS:

- proxy to `http://server-address:WEB_PORT`;
- forward `Host`, `X-Forwarded-For`, and `X-Forwarded-Proto`;
- do not expose the internal FastAPI port `8000` directly to the internet.

## Uninstall

`docker compose down` removes containers and networks but does not remove mounted host directories. Back up and explicitly confirm the data is no longer needed before deleting `STORAGE_PATH` or any library mount.
