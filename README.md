# worker-auto-deploy

> [فارسی](README_fa.md)

One shared deploy flow for all your Cloudflare Workers. Push a code change to
`main` → the worker deploys itself. A docs-only push deploys nothing.
Onboarding a new repo takes one workflow run — no local setup, no
`wrangler deploy` by hand.

## How it works

- **`deploy-worker.yml`** (reusable workflow) — the one deploy flow: checkout →
  Node 24 → `npm ci` → gate (tests/typecheck) → `wrangler d1 migrations apply`
  → `wrangler deploy` → a soft smoke check that prints the live URL and its HTTP
  status. One deploy at a time per repo.
- **`setup.yml`** (onboarding workflow) — you run it once per repo. It first
  verifies the target really is a wrangler Worker (`wrangler.toml` exists) and
  that the gate command's npm script exists in its `package.json`, refusing
  with a clear error otherwise. Then it writes the tiny caller file
  (`.github/workflows/deploy.yml`, ~10 lines) into the target repo, sets its
  two Cloudflare secrets, and waits for the first Deploy run to go green.
- **`template/deploy.yml`** — the same caller file, for adding a repo by hand.

After setup, every code push to `main` in that repo deploys it automatically.
A push that only changes docs (README etc.) triggers no deploy at all.

## What it never touches

- **Only repos you onboard.** Setup only ever touches the one repo named in its
  input. A repo without the caller file is never deployed, never modified, and
  never gets secrets.
- **Only code changes deploy.** The caller triggers only on `src/**`,
  `wrangler.toml`, the package files, and `migrations/` / `public/` / `tests/`
  when the repo has them. A README-only push triggers nothing at all — no tests,
  no migrations, no deploy.

## One-time setup (3 secrets in this repo)

Fork this repo (or use it as-is), then add these under
**Settings → Secrets and variables → Actions → New repository secret**:

| Secret | What it is | How to get it |
| --- | --- | --- |
| `CLOUDFLARE_API_TOKEN` | API token for deploys | Cloudflare dashboard → My Profile → API Tokens → Create Custom Token. Permissions: **Account · Workers Scripts · Edit** and **Account · D1 · Edit**. Account Resources: your account. Copy the value right away — it is shown only once. |
| `CLOUDFLARE_ACCOUNT_ID` | Your account ID | Cloudflare dashboard sidebar, or `npx wrangler whoami`. |
| `SETUP_GITHUB_TOKEN` | Classic PAT, scopes **`repo` + `workflow`** | GitHub → Settings → Developer settings → Personal access tokens → Tokens (classic) → Generate new token (classic). No expiration. It writes the caller file and the secrets into your repos. |

## Add a repo (about 1 minute)

1. **Actions** tab of this repo → **Setup auto-deploy for a repo** → **Run workflow**.
2. Fill in:
   - `repo` — e.g. `erffanhub-00/my-worker`
   - `gate` — e.g. `npm test` (blank = no gate)
   - `d1-database` — e.g. `my-database` (blank = no D1)
3. Run it and wait. It pushes the caller file, sets the secrets, and waits for the
   first Deploy run. Green means the repo is live on auto-deploy.

From then on: push a code change to `main` → Deploy runs → worker updates at
`https://<worker-name>.<your-subdomain>.workers.dev`. Docs-only pushes are
ignored by the caller's path filter.

## Requirements for a repo

- It is a wrangler Worker (`wrangler.toml` at the root).
- `package.json` **and `package-lock.json`** at the root (the deploy runs `npm ci`).
- `package.json` with the gate script (if you set one).
- Default branch `main`.
- D1 migrations in `migrations/` (if you set `d1-database`).

## Manual path (no setup workflow)

1. Copy `template/deploy.yml` to `.github/workflows/deploy.yml` in the repo and
   set `gate` / `d1-database` (delete the lines you don't need).
2. Add `CLOUDFLARE_API_TOKEN` + `CLOUDFLARE_ACCOUNT_ID` to that repo's Actions secrets.
3. Push a code change to `main` (a docs-only push will not deploy).

## If a Deploy run goes red

Open the failed run in the repo's Actions tab — the failing step says why:

- **Gate** — tests/typecheck failed. Fix the code, push again.
- **Apply D1 migrations** — wrong `d1-database` name, or migrations missing.
- **Deploy worker** — usually a token/secret problem; re-check the two Cloudflare
  secrets and the token's permissions.
- **Setup run failed at the clone/push step** — the PAT is missing the `workflow`
  scope, is expired, or the `repo` input was not `owner/name`.

## Security notes

- The Cloudflare token has only Workers Scripts Edit + D1 Edit, scoped to one
  account. It cannot touch anything else.
- The PAT is powerful by design (it writes files and secrets into your repos).
  It lives only as a secret in this repo — never paste it into a workflow file
  or a chat. Rotate it if it ever leaks.
- Each repo keeps its own copy of the two Cloudflare secrets, so removing a repo
  from the system is just deleting its caller file and its secrets.

## License

MIT — see [LICENSE](LICENSE).

---

## Me
[![Telegram](https://img.shields.io/badge/Telegram-erffan__hub-blue?style=for-the-badge&logo=telegram)](https://t.me/erffan_hub)
[![Twitter](https://img.shields.io/badge/Twitter-@Erffanhub__00-000000?style=for-the-badge&logo=x&logoColor=white)](https://x.com/Erffanhub_00)
[![Gist](https://img.shields.io/badge/Gist-Profile-000000?style=for-the-badge&logo=github)](https://gist.github.com/erffanhub-00)
[![Github](https://img.shields.io/badge/Github-Profile-000000?style=for-the-badge&logo=github)](https://github.com/erffanhub-00)
