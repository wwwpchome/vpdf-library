# VPDF Library

Public bookshelf of bilingual, narrated `.vpdf` issues: the hourly **Top 5 X posts** and the **8-hour Top 10 bilingual digest**.

- Reader: <https://voice-pdf.apps.grok.bot>
- Catalog (JSON): [`catalog.json`](./catalog.json)
- Files: `issues/<issue_slug>/<filename>.vpdf` (only `.vpdf` containers; the standalone `.vpdf.html` readers are not published here)

`catalog.json` lists every issue, newest first, with title, time window, item count, a short summary,
download URLs (`vpdf_url` via GitHub Pages, `raw_url` via raw.githubusercontent.com), size and SHA-256.

Updated automatically from the local digest archive.
