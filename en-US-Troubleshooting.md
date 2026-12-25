# Troubleshooting

[Home](Home) · [简体中文](zh-CN-Troubleshooting)

## My phone won’t connect or sign-in stalls

Open the computer’s server URL in your phone browser. Replace `localhost` with the server’s LAN address and include the port.

- **The page won’t open** — Join the same LAN and check the port. If the local IP works but the domain fails, check the proxy and certificate.
- **The sign-in page opens** — Enter your login account. The username shown in the sidebar can be different.
- **The scanner keeps waiting** — Check the computer for the device name and **Allow sign-in**. Generate a new code if it expired. If QR sign-in is missing, [check both versions](en-US-Installation).

## Docker started but the page won’t open

First startup takes time to prepare files. Check the service and recent output in the deployment folder.

```bash
docker compose ps
docker compose logs --tail=100 web
```

Check for a port conflict, low disk space or missing write access to `data/storage`. [Review ports and permissions](en-US-Configuration) and keep the data folder intact.

## A folder or book is missing

| Symptom | First check |
| --- | --- |
| Empty folder picker | In Docker, check the right side of the mount. On fnOS, save Accessible Files permissions and restart. |
| Empty library after an upgrade | Pause scanning. Check the [old fnOS share migration](en-US-Installation). Paths stay unchanged. |
| A few files missing | Search [import history](en-US-Import-Guide) for the filename. Check extensions, minimum size and exclusions. |
| One work split into many books | Compare first-level folders with the selected layout. |
| Book listed but unreadable | Check access to the original, then try another [file of the same type](en-US-Supported-Formats). |
| Wrong author or cover | Check [metadata sources](en-US-Naming-and-Metadata) and whether you edited the work or a volume. |

In the development build, **Library health** also lists missing files, damaged files, missing information and gaps in a series. Compare originals before acting on duplicate titles. They may be different editions.

## My position is different on another device

Check the server, account and volume on both devices. Let the first save online, then open **Continue** on the second. Third-party readers keep their own progress for OPDS downloads.

## Kindle delivery or OPDS fails

Check the sending queue, then [verify the approved sender, delivery address and size limit](en-US-User-Guide). For OPDS, copy the full URL from settings and check the server is reachable from the reader’s network.

## I forgot my password

Request a reset on the sign-in page. Ask the administrator to find `password-reset/reset-password.html` in the application data folder. With the Docker example the path is `data/storage/password-reset/reset-password.html`.

Follow the link in the file to set a new password. It works **once within 30 minutes**. Keep the file, link and screenshots private.

## The version didn’t change

Check the running version in **About**. A downloaded update still needs installation. The fnOS package version may differ. If the service stays down, keep the data and startup logs and [review the update steps](en-US-Installation).

When [reporting an issue](https://github.com/GMD170629/ermao-library/issues), include the version, deployment method, device, steps and exact error. Hide credentials, QR codes and private paths in screenshots and log excerpts.
