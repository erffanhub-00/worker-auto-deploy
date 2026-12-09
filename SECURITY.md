# Security Policy

## Supported versions

Only the latest commit on `main` is supported. Callers pin the reusable
deploy workflow to a full commit SHA; if a security fix lands here, bump
the pinned SHA in each onboarded repo's `.github/workflows/deploy.yml`
to pick it up.

## Reporting a vulnerability

Please report vulnerabilities privately through GitHub Security
Advisories (**Security → Report a vulnerability**) on this repository.
Do not open a public issue for a vulnerability, and never include a
token or secret value in a report — describe where it was exposed
instead, and rotate/revoke it first.

## Token handling rules for this project

- `SETUP_GITHUB_TOKEN` should be a fine-grained PAT limited to the
  selected Worker repos, with only Contents, Workflows and Secrets
  read/write plus Actions read permissions and a short expiration
  (see README). A classic
  PAT is a fallback only, still with an expiration date.
- Rotate tokens before they expire: create the replacement, update the
  repository secret, then revoke the old token. Revoke immediately if a
  token may have leaked.
- The Cloudflare API token is scoped to one account with only Workers
  Scripts Edit and D1 Edit.
- Workflow files only ever reference secret *names*. Secret values live
  in GitHub Actions secrets and are never committed.
