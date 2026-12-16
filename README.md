# Lumion UV Guard — Official Website

Static website for Lumion UV Guard, a smart wearable and app providing UV
and air-quality awareness and educational skin insights, by Yaser J.

Lumion provides awareness information only: it does not block ultraviolet
radiation or air pollution, is not protective equipment or a medical device,
and its skin analysis is educational/cosmetic guidance, not a diagnosis.

## Pages

- `index.html` — landing page (links to the pages below)
- `privacy.html` — Privacy Policy
- `terms.html` — Terms of Use
- Support: support@lumionuv.com

## Publishing with GitHub Pages (owner step)

Option A — deploy from branch (simplest, no workflow needed):
repository **Settings → Pages → Build and deployment → Source: Deploy from a
branch**, branch `main`, folder `/ (root)`, then **Save**. The site is then
served at the Pages URL shown on that settings page, with `privacy.html` and
`terms.html` at the same base URL.

Option B — GitHub Actions: move `docs/ci/pages.yml` to
`.github/workflows/pages.yml`, then **Settings → Pages → Source: GitHub
Actions**.

## CI

`docs/ci/ci.yml` is a ready-to-enable validation workflow (page existence,
HTML sanity, internal links, support email, medical disclaimer, and a check
against misleading protection claims). See `docs/ci/README.md` for the
one-time owner step to enable it.
