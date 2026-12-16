# Enabling CI (one owner step)

The GitHub integration used by the assistant does not have the
`workflows` permission, so it cannot create files under
`.github/workflows/` directly.

To enable CI, the repo owner moves `docs/ci/ci.yml` to
`.github/workflows/ci.yml` (GitHub web UI: Add file -> create
`.github/workflows/ci.yml` and paste the contents), or grants the
GitHub App the Workflows permission and asks the assistant to push it.

Everything else (Dependabot, templates, CODEOWNERS, secret-guard logic
inside ci.yml) is already in place.
