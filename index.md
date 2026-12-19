
# Markdown & ZIP Importer for Confluence

**Markdown & ZIP Importer** lets you bulk import individual `.md` files or full `.zip` documentation trees directly into Confluence Cloud — preserving folder hierarchy, local images, file attachments, internal links, Obsidian syntax, and YAML Frontmatter.

Built **100% on Atlassian Forge**, all file parsing happens inside your browser and communicates exclusively with your Confluence Cloud instance. Zero external servers, zero data egress.

---

## Quick Start

1. Open any Confluence space.
2. In the left sidebar, go to **Apps** (or **Space Apps**) and click **Markdown Importer**.
3. *(Optional)* Choose a **Parent page** where the imported tree should be placed, or leave **Space root (no parent)**.
4. Drag and drop one or more `.md` / `.markdown` files or a `.zip` archive into the upload area.
5. Keep **Update existing pages if the title matches (Upsert)** checked if you want to safely update previously imported pages instead of creating duplicates.
6. Click **Import to Confluence** and wait for the progress bar and summary to complete.
7. Reload the Confluence sidebar to view your new or updated page tree.

---

## Features & Supported Syntax

### Folder Hierarchy & Automatic Title Disambiguation
* Folders inside a `.zip` archive are automatically mirrored as parent-child pages in Confluence.
* Because Confluence does not allow duplicate page titles within the same space, files that share the same title across different folders (for example, `backend/README.md` and `frontend/README.md`) are automatically disambiguated as `README (backend)` and `README (frontend)`. All internal links are updated to point to the disambiguated titles.

### Upsert Mode (Safe Re-Imports)
* When **Upsert** is enabled, the importer checks whether a page with the same title already exists in the target space.
* If found, it publishes a new version of that page rather than failing or creating a duplicate, and updates its attachments in place.

### YAML Frontmatter (Title & Confluence Labels)
Frontmatter blocks at the very top of a Markdown file (starting on line 1) are stripped cleanly from the page body. Supported fields:
* `title`: Overrides the H1 heading and filename as the Confluence page title.
* `tags` or `labels`: Automatically applied as native Confluence page labels (supporting both inline arrays and YAML bullet lists).

```markdown
---
title: Architecture Overview
tags: [architecture, backend, onboarding]
---
```

### GitHub & Obsidian Callouts
Callout blockquotes are converted into native Confluence panel macros:

| Markdown Syntax | Confluence Macro |
| :--- | :--- |
| `> [!NOTE]` | Info Panel |
| `> [!TIP]` | Tip Panel |
| `> [!IMPORTANT]` | Note Panel |
| `> [!WARNING]` | Warning Panel |
| `> [!CAUTION]` | Warning Panel |

### Obsidian Wikilinks & Embeds
* `[[Page Name]]` and `[[folder/page|Custom Label]]` are resolved to native Confluence page links.
* `![[diagram.png]]` embeds local images from the `.zip` archive even without specifying the subfolder path.

### Images, Attachments & Internal Links
* **Images** (`.png`, `.jpg`, `.jpeg`, `.gif`, `.webp`, `.svg`) referenced via relative paths or Obsidian embeds are uploaded as page attachments and rendered inline. External `http(s)://` images are also supported.
* **Documents & files** (`.pdf`, `.doc`, `.docx`, `.xls`, `.xlsx`, `.ppt`, `.pptx`, `.csv`, `.txt`, `.json`, `.xml`, `.zip`) linked via relative paths are uploaded as Confluence attachments and converted into native download links.
* **Relative `.md` links** (e.g., `[Setup Guide](./guides/setup.md)`) are automatically rewritten to native Confluence page links.
* **Code blocks** with language tags (e.g., ` ```javascript `) are converted into native Confluence Code macros with syntax highlighting.

### Built-In Rate-Limit Resilience & Languages
* Automatically retries temporary API rate limits (`HTTP 429`) and transient `5xx` responses using exponential backoff.
* Automatically displays in **English** by default, or **Spanish** when the user's Confluence language is set to Spanish.

---

## Limitations & Best Practices

* **Keep the browser tab open during import:** Files are parsed client-side in your browser; closing the tab mid-import will stop the process.
* **Frontmatter placement:** YAML Frontmatter must begin on line 1 with `---` on its own line.
* **Confluence space uniqueness:** Page titles must be unique per space. If two files have the same name in different folders, use explicit folder paths in links (e.g., `./frontend/README.md` or `[[frontend/README]]`) to guarantee exact link targeting.

---

## Permissions Explained

The app requests only the minimum Confluence scopes required to perform user-triggered imports:

* `read:space:confluence` — Detects the active Confluence space ID.
* `read:page:confluence` — Lists existing pages for the parent selector and checks existing titles in Upsert mode.
* `write:page:confluence` — Creates folder hierarchy pages and creates/updates imported Markdown pages.
* `write:confluence-file` — Uploads local images and file attachments referenced in Markdown documents.
* `read:label:confluence` & `write:label:confluence` — Applies YAML Frontmatter tags as Confluence page labels.

---

## Support & Privacy

* **Need help or found a bug?** Open an issue on our [Support Tracker](https://github.com/[YOUR-GITHUB-USERNAME]/markdown-importer-confluence-docs/issues) or email us at **[jelloren@protonmail.com]**.
* **Privacy & Security:** Read our [Privacy Policy](./privacy.md).
