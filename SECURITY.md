# Security Policy

## Privacy Model
**NReader** is a zero-backend, local-first web application:
- Imported `.epub` and `.txt` novels, word rules, paragraph edits, covers, and reading progress are stored **exclusively in your browser** (`IndexedDB` / `localStorage`).
- No books, notes, or reading habits are uploaded to any server.

## Reporting a Vulnerability
If you discover a security issue (for example, an XSS vector when parsing untrusted `.epub`/`.txt` files, metadata, or `.json` backups), please report it responsibly through [GitHub Security Advisories](https://github.com/Demonic-arror/nreader/security/advisories/new) instead of posting exploit details in a public issue.

## Supported Versions
Only the latest `main` branch release is actively maintained.
