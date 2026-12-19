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
