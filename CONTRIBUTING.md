# Contributing to worker-auto-deploy

Thanks for improving the shared deploy flow. Small, well-tested changes
are best: this repo deploys other repos, so a broken workflow here can
block every onboarded Worker.

## Before you start

- Open an issue first for behaviour changes (triggers, path filters,
  gate handling, setup validation).
- Keep the caller file tiny. Logic belongs in the reusable workflow
  (`.github/workflows/deploy-worker.yml`) or the setup workflow, not in
  every onboarded repo.
- Docs-only pushes must keep deploying nothing: do not widen the
  caller path filter without a clear reason.
- Never commit a token or secret value. Workflows only reference
  secret names.

## Checks

The CI workflow validates every workflow and template YAML file and
syntax-checks the embedded shell scripts. Run the same checks locally
before opening a pull request if you can:

```sh
python3 -c "import yaml,glob; [yaml.safe_load(open(f)) for f in glob.glob('.github/workflows/*.yml')+glob.glob('template/*.yml')]"
```

If you touch `setup.yml`, re-read the generated caller file it writes
and make sure it still matches `template/deploy.yml`.

## Style

- Clear names, comments that explain why, no emojis in code or commit
  messages.
- Update both `README.md` and `README_fa.md` when behaviour changes.
