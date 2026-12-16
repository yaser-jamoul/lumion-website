# Enabling CI and GitHub Pages (owner steps)

The GitHub integration used by the assistant may not have the `workflows`
permission, so it cannot always create files under `.github/workflows/`
directly. The ready-to-enable workflows live here:

- `ci.yml` — validates `index.html`, `privacy.html`, and `terms.html`
  (existence, HTML sanity, internal links, support email
  `support@lumionuv.com`, medical disclaimer, and no misleading protection
  claims or draft language).
- `pages.yml` — deploys the site to GitHub Pages via GitHub Actions.

## Enable CI

Move `docs/ci/ci.yml` to `.github/workflows/ci.yml` (GitHub web UI:
**Add file → Create new file**, name it `.github/workflows/ci.yml`, paste the
contents), or grant the GitHub App the Workflows permission and ask the
assistant to push it.

## Publish the site

Simplest (no workflow needed): repository **Settings → Pages → Build and
deployment → Source: Deploy from a branch**, branch `main`, folder
`/ (root)`, then **Save**.

Alternatively, move `docs/ci/pages.yml` to `.github/workflows/pages.yml` and
set **Settings → Pages → Source: GitHub Actions**.

After publishing, verify the live URLs for `/`, `/privacy.html`, and
`/terms.html` and use the privacy URL in the app-store listings.
