# Docker quick start

[Home](Home) · [简体中文](zh-CN-Quick-Start)

Already have a server address and account? [Start reading](en-US-User-Guide). For the fnOS App Center, follow the [fnOS installation guide](en-US-Installation).

## 1. Make room for books and reading history

On a server with Docker and Compose, choose a permanent deployment folder. Run `mkdir -p data/storage library` there.

- **`library`** holds your originals. Add a DRM-free EPUB or TXT file for a first read.
- **`data/storage`** keeps accounts, progress, covers and settings. Keep this folder across container updates.

To use an existing collection, replace `./library` below with its absolute path, such as `/srv/books`. Leave `/libraries/books` on the right as it is.

## 2. Start the server

Save this as `compose.yaml` in the deployment folder. The default user `1000:1000` needs read/write access to the data folder and read access to the books. [Adjust permissions](en-US-Configuration) first if your NAS uses different IDs.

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
```

Run `docker compose up -d` in the same folder. Allow time for the first image download and setup. The web page may take a while to respond after the container starts.

## 3. Open a book

Visit `http://192.168.1.10:3000` in a browser, replacing the example IP with your server’s LAN address.

1. Enter a display name, login account and password. Choose **Create Account**. Keep the login account handy for signing in.
2. Add a library named Study. Enter `/libraries/books` and select **Single books**.
3. Choose **Add**, then **Confirm** on the list. Allow a little time for the first import.
4. Open the home page, select the cover among recent additions and choose **Start reading**.

Before adding a whole series, [compare the two folder layouts](en-US-Import-Guide).
