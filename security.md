# Security Policy — Markdown & ZIP Importer for Confluence

**Last updated:** December 22, 2026

## Architecture & Data Handling
Markdown & ZIP Importer for Confluence is built exclusively on **Atlassian Forge** (Custom UI).
- **No external servers or data storage:** Uploaded `.md` and `.zip` files are parsed locally in the user's browser and sent directly to Confluence Cloud via official Atlassian Forge APIs (`@forge/bridge`).
- **No credentials or shared secrets:** The app does not ask for, store, or transmit Atlassian Personal Access Tokens (PATs), passwords, API keys, or external tokens.
- **Least-privilege scopes:** Access is limited to the Confluence scopes required to read spaces/pages and create or update pages, attachments, and labels when triggered by a user.

## Reporting a Security Vulnerability
If you discover a potential security issue or vulnerability, please report it privately by emailing **jellynolsupport@gmail.com** with a clear description and steps to reproduce. Please do not disclose security vulnerabilities in public GitHub Issues.

We aim to acknowledge security reports within 3 business days and investigate promptly.

---

[Back to Documentation](./)
