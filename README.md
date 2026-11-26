# Keqing Legal

Public legal pages for the Keqing Discord application.

## Pages

- `index.html` — legal landing page
- `terms.html` — Terms of Service
- `privacy.html` — Privacy Policy

## GitHub Pages

1. Open **Settings → Pages**.
2. Under **Build and deployment → Source**, select **GitHub Actions**.
3. The workflow at `.github/workflows/pages.yml` deploys the site on pushes to `main`.

Expected URL: https://tiltful.github.io/keqing-legal/

## Before publishing the legal URLs

The documents are drafts and contain `[TODO: ...]` placeholders. Resolve every placeholder and verify the statements against the production bot and infrastructure. In particular, confirm the operator/contact details, actual data fields, OCR image/text retention, backup contents and retention, hosting regions, subprocessors, and deletion procedures.

This repository contains public-facing documents only. It does not contain the bot source code or secrets.
