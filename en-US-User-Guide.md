# Mobile sign-in, reading and listening

[Home](Home) · [简体中文](zh-CN-User-Guide)

Already signed in on a computer? Scan a code to connect your phone without retyping the server address and password.

## Connect an Android phone

1. **On the computer**, open **Account & Settings → Personal Information → Connect a phone**. Leave the code on screen.
2. **On the phone**, open the [updated Android app](https://github.com/GMD170629/ermao-library/releases), choose QR sign-in and allow camera access. You can also select a QR image from your photos.
3. **Back on the computer**, check the device name. If you recognize the phone and started this request, choose **Allow sign-in**. The library opens on the phone.

The upload code transfers books. For sign-in, always use **Connect a phone**.

**Away from your computer?** Enter the server address, login account and password. Try the address in a mobile browser first, for example `http://192.168.1.10:3000`. Replace the IP with your server’s address. On a phone, `localhost` means the phone itself.

**On iPhone or iPad**, open the same address in Safari and choose **Share → Add to Home Screen**. Full web app installation and caching require HTTPS. Away from home, use a connection back to your home network or a reachable HTTPS address.

## Pick up where you left off

Select a **cover** among the recent additions on the home page. Choose a volume if needed, then **Start reading**. Next time, look under **Continue** on the home page.

- **Ebooks** — Open the reading menu to jump between chapters, change text size or theme and bookmark a passage.
- **Comics and PDFs** — Check how a full page fits before changing zoom or page turning options.
- **Audiobooks** — Choose a volume, start playback and jump by chapter or track. Try a slower speed and a sleep timer at night.

Let the first device save progress online. Open the same volume under the same account on the second device and accept the newer position when prompted. Clearing the read flag preserves your place.

## Listen to an ebook on the web

In v1.8.1, open a supported ebook, go to the page you want to hear and select **Read aloud** in the reader menu. Adjust the voice and speed during playback. Listening continues as you visit other pages on the site.

## Try reading offline before a trip

Download the volumes on the device you plan to take. Wait for completion in the download list, then disconnect briefly and open a volume. Later volumes still need their own downloads. The web app and Android app keep separate downloads. Browsers can clear cached data. Reconnect to sync progress.

## Send a book to Kindle

1. An administrator sets up SMTP in **Email & Kindle → System SMTP**. In v1.8.1, look under **External services**.
2. Save your Kindle delivery address in **Email & Kindle → Kindle Settings**. v1.8.1 uses **Send to Kindle**.
3. Add the sender to Amazon’s approved personal document email list.
4. From the book details, send one EPUB or PDF at a time. Check the sending queue for the result.

The attachment limit is 50 MB. Your server or email provider may set a lower limit. Kindle processing can take time after the email is sent.

## Browse with another reader

Ask the administrator to enable **OPDS** and save a public address the reader can reach. In v1.8.1, look under **External services**. Copy the generated OPDS URL into your reader’s catalog settings and sign in with your Ermao Books account and password. You can browse, search and download. Progress in third-party readers stays in those readers.
