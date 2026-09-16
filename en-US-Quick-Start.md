# Quick Start

[Home](Home) · [简体中文](zh-CN-Quick-Start)

Already have an Ermao Books server? Open its address and sign in, or follow [Using your phone](en-US-User-Guide#using-your-phone). For fnOS, see [Installation and Updates](en-US-Installation).

## 1. Prepare folders

Create a deployment folder on your server containing:

- `library`: your ebooks, comics, PDFs, and audiobooks.
- `data/storage`: accounts, progress, settings, and other app data. Keep this entire folder.

## 2. Start Docker

Docker Compose must be installed on the server. Both amd64 and arm64 are supported. Create `compose.yaml` in the deployment folder:

```yaml
services:
  web:
    image: gamersgu/shuku-starship-web:prod
    restart: unless-stopped
    user: "${PUID:-1000}:${PGID:-1000}"
    environment:
      STORAGE_ROOT: /app/storage
      PORT: 3000
      HOSTNAME: 0.0.0.0
    ports:
      - "3000:3000"
    volumes:
      - ./data/storage:/app/storage
      - ./library:/libraries/books
    stop_grace_period: 60s
```

Run this command in that folder:

```bash
docker compose up -d
```

Open `http://server-address:3000`, for example `http://192.168.1.10:3000`. The first startup may take a while.

To use an existing collection, replace `./library` with its folder. For ports, folder permissions, or startup problems, see [Configuration](en-US-Configuration).

## 3. Add a library and start reading

1. Create an administrator account in the setup wizard. There is no default account or password.
2. Add `/libraries/books` as a library and choose how files are organized; see the [folder examples](en-US-Import-Guide#choose-how-files-are-organized).
3. Put books in the server's `library` folder and wait for scanning. Use **Continue import** to load remaining content.
4. Open a book in your library and choose the file or volume to read.

Next: [Importing and Organizing](en-US-Import-Guide) · [Reading and Listening](en-US-User-Guide)
