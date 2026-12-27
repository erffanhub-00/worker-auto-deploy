![Worker Auto-Deploy](assets/banner-jellykit.svg)

# worker-auto-deploy

> [فارسی](README_fa.md)

One shared deploy flow for all your Cloudflare Workers. Push a code change to
`main` → the worker deploys itself. A docs-only push deploys nothing.
Onboarding a new repo takes one workflow run — no local setup, no
`wrangler deploy` by hand.

## How it works

- **`deploy-worker.yml`** (reusable workflow) — the one deploy flow: a gate job
  (checkout → Node 24 → `npm ci` → tests/typecheck, with no Cloudflare secrets
  in its environment) → a deploy job (`wrangler d1 migrations apply` →
  `wrangler deploy` → a soft smoke check that prints the live URL and its HTTP
  status). One deploy at a time per repo. Callers pin this workflow to a full
  commit SHA and pass only the two named Cloudflare secrets — never `@main`,
  never `secrets: inherit` — so a change here reaches a repo only when its
  pinned SHA is deliberately bumped.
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
| `SETUP_GITHUB_TOKEN` | **Fine-grained PAT**, selected repos only, least privilege, with an expiration date | See "GitHub token" below. It writes the caller file and the secrets into the repos you select. |

### GitHub token (`SETUP_GITHUB_TOKEN`)

Use a **fine-grained personal access token**, not a classic token:

1. GitHub → Settings → Developer settings → Personal access tokens →
   **Fine-grained tokens** → Generate new token.
2. **Resource owner**: the account or organization that owns the Worker repos.
3. **Repository access**: **Only select repositories** — list only the Worker
   repos you will onboard. Add a repo to the token before running setup for it;
   a repo that is not selected cannot be touched.
4. **Repository permissions** (least privilege, nothing more):
   **Contents: Read and write** (push the caller file),
   **Workflows: Read and write** (the caller lives in `.github/workflows`),
   **Secrets: Read and write** (set the two Cloudflare secrets),
   **Actions: Read** (wait for the first Deploy run).
   Metadata: Read is added by GitHub automatically.
5. **Expiration**: set the shortest practical expiry (30–90 days) — never
   "No expiration". Before it expires, rotate: create a new token, update the
   `SETUP_GITHUB_TOKEN` secret, then revoke the old token. Put a reminder on
   your calendar when you create it.

Classic PAT fallback, **only** if a fine-grained token cannot write secrets
or workflows for your account/organization (for example an org policy blocks
it): scopes **`repo` + `workflow`**, still **with an expiration date** and the
same rotation. A classic token reaches every repo you can access, so it is
strictly worse — revoke it as soon as you no longer need it.

## Add a repo (about 1 minute)

1. **Actions** tab of this repo → **Setup auto-deploy for a repo** → **Run workflow**.
2. Fill in:
   - `repo` — e.g. `erffanhub-00/my-worker`
   - `gate` — e.g. `npm test`, or `npm run typecheck && npm test`
     (only `npm test` / `npm run <script>` parts joined by `&&`; blank = no gate)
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
- **Setup run failed at the clone/push step** — the target repo is not selected
  on the fine-grained PAT, the PAT is missing Contents/Workflows/Secrets
  read-write or Actions read permission, it has expired, or the `repo` input was not
  `owner/name`.

## Security notes

- The Cloudflare token has only Workers Scripts Edit + D1 Edit, scoped to one
  account. It cannot touch anything else.
- The GitHub PAT is scoped to the selected Worker repos with only Contents,
  Workflows and Secrets read/write plus Actions read, and it expires. It lives only as a secret
  in this repo — never paste it into a workflow file or a chat. Rotate it
  before expiry, and revoke it immediately if it ever leaks.
- Callers pin the reusable workflow to a full commit SHA and pass only the two
  named Cloudflare secrets. The gate job that runs your tests has no
  Cloudflare secrets; only the deploy job after it does. All workflows run
  with read-only `GITHUB_TOKEN` permissions (`contents: read`).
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
