# Troubleshooting

[Home](Home) · [简体中文](zh-CN-Troubleshooting) · [Configuration](en-US-Configuration)

Start with:

```bash
docker compose ps
docker compose logs --tail=200 web
curl -i http://127.0.0.1:3000/api/health
```

When reporting an issue, include the application version, host architecture, deployment method, browser, and reproduction steps. Remove email addresses, paths, tokens, and other private information from logs.

## Container fails to start or keeps restarting

Check that:

- `STORAGE_PATH` exists and is writable;
- `PUID`/`PGID` match directory permissions;
- `WEB_PORT` is not already in use;
- the disk has free space;
- the host is `amd64` or `arm64`.

```bash
docker compose config
docker inspect shuku-prod-web --format '{{.State.Status}} {{.State.Health.Status}}'
```

## The site is unreachable

- Local access: check the port mapping in `docker compose ps`.
- LAN access: allow `WEB_PORT` through the firewall.
- Domain access: check the reverse proxy, certificate, and the `Host`, `X-Forwarded-For`, and `X-Forwarded-Proto` headers.
- One-browser failure: clear site data and check whether an installed PWA still points to an old URL.

## 502 or unavailable API

The unified container runs Next.js, FastAPI, and the worker together. Check logs for API startup failures, database permissions, or worker exceptions. External clients use web port `3000`; internal port `8000` is not the primary entry point.

## Watched directory cannot be added or read

- The path must be an existing absolute directory visible to the application runtime.
- Under Docker, first map the host directory to any container path, such as `/srv/books:/libraries/books`, then select `/libraries/books` in the application.
- Watching and scanning require read access; browser uploads to that directory also require write access.
- NAS permissions, ACLs, and network-share mounts can each impose restrictions.

```bash
docker compose exec web sh -lc 'id && ls -ld /libraries/books /app/storage'
```

Replace `/libraries/books` with the configured container path. Do not test a host-only path from inside the container.

## Files are not imported automatically

1. Confirm that the folder is enabled under **Settings → Library Sources and Import**.
2. Confirm that the file is inside the enabled folder.
3. Review queued and failed import tasks.
4. Review worker logs.
5. Use the rescan action instead of repeatedly copying the same file.

If a library directory is unmounted, renamed, or removed, restore the original mount and permissions before rescanning through the existing import interface. Do not use v1.0.0 with an old database as a repair attempt; this acceptance scope uses fresh application data.

## MOBI, AZW, AZW3, PRC, FB2, or TXT will not import/open

- The current import flow does not convert these files to EPUB; do not troubleshoot a conversion queue or conversion switch.
- Confirm that the extension is enabled under **Settings → Library Sources and Import → Preferences**.
- Confirm that the extension matches the content and that the file is not corrupt, encrypted, or DRM-protected.
- Check **Import History** for recognition errors. If the file imported but will not open, check the browser console and system logs.
- Try another known-good file in the same format to distinguish a file problem from a reader problem.

## EPUB, PDF, or comic does not open

- Confirm the source file still exists at the mounted path.
- Check for an empty, corrupted, or DRM-protected file.
- Review browser developer tools and server logs.
- Compare with a known-good file to distinguish file and reader problems.
- Make sure the reverse proxy supports streaming and range requests.
- Available PDF modes depend on the current client controls. Check that the file is complete and inspect the actual error message.
- RAR/CBR does not support encrypted archives or multi-volume RAR sets. Confirm that the archive is complete and contains at least one supported image.

## OPDS cannot connect

- Confirm that an administrator enabled the service under **Settings → OPDS**.
- Confirm that the public URL is an HTTPS address reachable by the third-party reader, not a container-internal address.
- Sign in using an Ermao Books account through HTTP Basic authentication.
- Check that the reverse proxy forwards `/opds/*` requests to the Web service.
- For repeated 401 responses, re-enter the account password and inspect OPDS authentication entries in system events.

## Reading/listening progress does not synchronize

- Use the same account and server on every device.
- Check whether the client is offline.
- Allow progress to save before closing the page.
- Check system clocks and proxy cache rules.

## SMTP or Kindle delivery fails

- Verify host, port, username, and password.
- Verify STARTTLS/SSL mode.
- Confirm sender verification with the mail provider.
- Confirm the sender is approved by Kindle.
- Check format and attachment-size limits.
- Review delivery history and system logs.

## Forgotten password

After requesting a reset, find `STORAGE_ROOT/password-reset/reset-password.html`. It always stays in application storage and is not written to a watched folder.

The token expires after 30 minutes and can be used only once.

## Still unresolved

Open a [GitHub Issue](https://github.com/GMD170629/ermao-library/issues) with minimal reproduction details and sanitized logs. Never post secrets, passwords, or a complete production environment file.
