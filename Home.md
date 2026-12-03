# OctoAdmin Documentation

OctoAdmin is a self-hosted CMS and admin backend built on Express, React, and SQLite. It ships with a security layer, media handling, multi-language string storage, and drop-in frontend adapters so you can attach it to an existing website without rewriting your stack.

## Pages

- **[[Quick Start|Quick-Start]]** — Local setup, 1-command integration script, Nginx proxy config, and Docker.
- **[[AI Integration|AI-Integration]]** — Protocol for unpacking a `site.zip` archive and wiring every editable field to the panel.
- **[[Security]]** — Helmet headers, brute-force lockout, XSS sanitization, SQLi guard, and production checklist.
- **[[API Reference|API-Reference]]** — REST endpoints for authentication, user management, site content, and uploads.

## Architecture

OctoAdmin runs as a single Node.js process on port `4320`. Static admin assets are served under `/octo-admin`, uploaded media under `/uploads`, and JSON endpoints under `/api`. SQLite handles persistence with WAL mode and automated local backups; Redis is optional for read caching.
