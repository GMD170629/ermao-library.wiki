# Troubleshooting

[Home](Home) · [简体中文](zh-CN-Troubleshooting)

## The server will not open or my phone cannot connect

Check that Ermao Books is running and that the address and port are correct. Use your NAS or computer's address on your phone, such as `http://192.168.1.10:3000`, not `localhost`. At home, first connect to the same local network. Away from home, you need an externally reachable address or a connection to your home network.

If only the domain fails, try the local address, then check domain forwarding and certificates on the NAS.

## Startup fails

Check for an occupied port, a full disk, or missing read/write access to the app-data folder. Docker users can run these commands in the deployment folder:

```bash
docker compose ps
docker compose logs --tail=100 web
```

See [Common Settings](en-US-Configuration) for ports and permissions. Do not empty the data folder to try to fix startup.

## I cannot find my library folder

On Docker, mount the folder first, then select the corresponding path inside the app. With the Quick Start, enter `/libraries/books`, not the server's `library` path. On fnOS, put books in the `shuku.library` shared folder and likewise choose `/libraries/books` in the app.

## Files are missing or only partly imported

1. Check that the library is enabled and its original folder is accessible.
2. Check its allowed extensions, minimum file size, and ignored-file rules.
3. Open **Settings → Library Sources & Imports → Import Record** to check task status.
4. Fix the problem, then rescan or use **Continue import** for incomplete content.

Do not repeatedly copy the same files. If volumes are split into separate books or unrelated books are grouped together, check your organization mode against the [folder examples](en-US-Import-Guide#choose-how-files-are-organized).

## A listed book will not open

Check that the original file is still in place, complete, undamaged, and free of DRM. Try another book in the same format first; if only one fails, check that file. Ebooks may need time to download on first opening. Comic archives must be complete and unencrypted. If imported audio will not play, try another device or audio format.

## Progress has not synced

Check that both devices use the same server and account and are opening the same file or volume. Restore connectivity and allow progress to save before continuing on another device. Third-party OPDS readers do not sync progress back to Ermao Books.

## My Kindle has not received a book

Check the sending history for errors. Verify the sending account, Kindle recipient address, and Amazon's approved-sender list. Send only EPUB or PDF files, within the configured limit, the email provider's limit, and 50 MB. Kindle processing and delivery may take time after a successful send.

## A third-party reader cannot connect

Check that **Settings → OPDS** is enabled, and copy the OPDS address provided on that page. The reader must be able to reach it; use your Ermao Books account and password. First confirm server access on the same device, then check the reader's settings.

## Forgotten password

1. Select the password-reset link beside the password field on the sign-in page and submit the requested information.
2. Ask the server administrator to find `password-reset/reset-password.html` inside the app-data folder. With the Quick Start, this is `data/storage/password-reset/reset-password.html` on the server. On fnOS, look in the application's `storage` data folder, not the shared library.
3. Open the link in that file and set a new password. It expires after 30 minutes and can only be used once.

Contact your administrator if you cannot access server files. Do not share the reset file or link publicly.

## An update failed or the version did not change

Refresh the status in **Settings → About** and follow the error message to check connectivity, disk space, or permissions. After downloading, select **Update now** and confirm; downloading alone does not install. See [Update the server](en-US-Installation#update-the-server).

If installation fails and the service does not return, keep the data, check container logs, and contact the administrator or report the problem. Do not delete app data, manually remove update markers, or repeatedly reinstall. The fnOS package version may differ from the running app; check Ermao Books **About**.

## Get help

In [GitHub Issues](https://github.com/GMD170629/ermao-library/issues), include the version, device, installation method, steps, and the error text or a screenshot. Attach only relevant log excerpts and hide passwords, reset links, and other private information. QQ group: `154560969`.
