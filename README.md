# Marqius Kern for Unraid

The Gotenberg-compatible PDF server, as an Unraid Community Apps template, from Simple AI LLC.

**Keep your Gotenberg setup. Change one line.** Marqius Kern answers Gotenberg's API, 8.x and 9.x, on port 3000 with the same `gotenberg` command and flags. Paperless-ngx and every Gotenberg client keep working as they are. It turns HTML pages, web addresses, Markdown, Word, Excel and PowerPoint files and emails into PDFs, and merges, splits and stamps PDFs.

| | |
|---|---|
| **Smaller and quicker** | A 41 MB image where Gotenberg 9.11.0's is 613 MB (compressed, as Docker Hub shows them); ready in 0.14 seconds, about 9 MB of memory after its first PDF. |
| **Nothing to babysit** | No Chromium and no LibreOffice inside: one program. |
| **Emails into PDFs** | `.eml`, `.msg`, `.mbox` and `.pst` files become archival PDFs that keep their attachments. |
| **Proof in public** | Gotenberg's own test suites and the tests of 12 client libraries and apps: [the scoreboard](https://github.com/marqiushq/gotenberg-compatibility). |

## Install

1. In Unraid, open **Apps** and search for **Marqius Kern** (or **Gotenberg**).
2. Click **Install**. The defaults work: port 3000, and no licence is needed to start.
3. Open the container's **WebUI** link. It shows `/health`, the server's status.

### Paperless-ngx

In the Paperless-ngx container, set `PAPERLESS_TIKA_GOTENBERG_ENDPOINT` to `http://<your server's address>:3000`. Keep Tika as it is.

### Code written for Gotenberg 9

Under **Show more settings**, set **Gotenberg version reported** to `9.10.3`. Both APIs are answered either way.

### A server without internet access

Choose the `fonts` tag when you install, or set the repository to `marqius/kern:fonts`: the same server, with fonts for every writing system inside.

### Updates

The template follows `latest`, so Unraid offers each release as an update; the template's Changes says what each brings.

## Licence

Marqius Kern is proprietary software. Personal projects, teaching and learning, and open-source projects are free with a Community key. Anything done by or for a business needs a paid licence: https://marqius.com/licence/marqius-kern

The templates in this repository are under the MIT licence (see `LICENSE`).

## Support

Open an issue: https://github.com/marqiushq/unraid-templates/issues
