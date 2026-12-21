# Voice Anything · Library

Public bookshelf of bilingual, narrated digest issues: the hourly **Top 5 X posts** and the **8-hour Top 10 bilingual digest**.

Issues are published in **standard formats** that open anywhere, with no special reader or proprietary file type:
Markdown (issue.md), HTML (index.html), a JSON manifest (issue.json), SVG illustrations (assets/) and MP3 narration (audio/).

- Reader: <https://voice-pdf.apps.grok.bot> (Voice Anything)
- Catalog (JSON): [catalog.json](./catalog.json), schema_version 2

## Layout

- issues/<issue_slug>/ — a **standard** issue: issue.json, issue.md, index.html, assets/item_XX.svg, audio/item_XX_en.mp3, audio/item_XX_zh.mp3.
  Read issue.md directly on GitHub, or open index.html in any browser for the cards with built-in audio players.
- Older issues that have not been converted yet remain as a legacy .vpdf file in issues/<issue_slug>/.

## catalog.json

Every issue is listed newest first with id, slug, title, category, published_at, date, window,
item_count, summary, size_bytes and a format field:

- "format": "standard" — base_url / raw_base_url (issue folder), manifest_url / raw_manifest_url (issue.json),
  markdown_url / raw_markdown_url (issue.md), html_url / raw_html_url (index.html), plus files (relative paths).
  Audio and illustrations are resolved relative to the base URL using the paths in issue.json.
- "format": "vpdf" — legacy container: filename, path, vpdf_url (GitHub Pages), raw_url (raw.githubusercontent.com), size_bytes, sha256.

Links named *_url go through GitHub Pages; links named raw_*_url go through raw.githubusercontent.com.

Updated automatically from the local digest archive.
