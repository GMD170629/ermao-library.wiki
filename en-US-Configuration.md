# Library and server settings

[Home](Home) · [简体中文](zh-CN-Configuration)

Open **Account & Settings** at the bottom left of the web app. For text size or page turns, use the menu while reading.

## Where to find a setting

| Task | v1.8.0 | v1.8.1 |
| --- | --- | --- |
| Connect a phone, change password or language | Personal Information | Personal Information |
| Share selected libraries | User Management | Users and permissions |
| Add folders or schedule scans | Library Sources & Imports | Library settings |
| Find failed imports | Library Sources & Imports → Import Record | Tasks and history |
| Adjust metadata sources | Smart Organization | Identification Settings |
| Set up email or OPDS | Email & Kindle, OPDS | External services |
| Check the running version | About | About |

## Organize your collection in v1.8.1

Open **Account & Settings → Books** and choose a page.

- **Books and files** — Filter the table, check the selected books and edit them together. You can also restore books from Trash here.
- **Metadata** — Organize authors, series and tags.
- **Library health** — Check for duplicates, file problems, missing information and gaps in a series. Compare editions and paths before acting on matching titles.
- **Analytics** — Review collection trends, storage use and your reading activity.

Ask an administrator about permissions if system settings are hidden. Separate accounts let family members keep their own reading positions.

## Add a comics folder to Docker

Suppose books live in `/srv/books` and comics in `/srv/comics`. Replace the `volumes` section under `web` in the [quick start](en-US-Quick-Start) file. Keep the original data mount.

```yaml
    volumes:
      - ./data/storage:/app/storage
      - /srv/books:/libraries/books
      - /srv/comics:/libraries/comics
```

Run `docker compose up -d`. Add **`/libraries/comics`** in the web app. The left side is the server path and the right side is the path Ermao Books sees. [On fnOS, grant folder access instead](en-US-Installation).

## Reading works but uploads fail

The container user needs read/write access to `data/storage`. Grant read access to existing books and write access where uploads should go.

The quick start defaults to `1000:1000`. For a NAS user with ID 1026 and group ID 100, put these lines in `.env` beside `compose.yaml`. Substitute your actual IDs.

```dotenv
PUID=1026
PGID=100
```

Run `docker compose up -d` to apply changes. Check that the new user can still read and write existing data.

## Change the port

Change `"3000:3000"` to `"3080:3000"` and run `docker compose up -d`. Visit `http://your-server:3080`. If you use a reverse proxy, update its destination and test sign-in and reading from your phone.
