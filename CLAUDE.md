# VimmLoader

## Overview
Command-line tool that batch-downloads archives from Vimm's Lair vault pages, extracts them, and tracks progress through `links.txt` as a resumable queue.

## Commands
- Install deps: `pip install -r requirements.txt`
- Generate a range of vault URLs: `python3 generator.py` (edit `start`/`finish` in the file first)
- Run the downloader: `python3 run.py`
- Lint: none configured
- Tests: none configured — `python -m py_compile *.py` is the only automated check (syntax only)

## Architecture
- `run.py`: scrapes each vault page for its download form, downloads the archive with a progress bar, extracts `.zip`/`.7z` into `finished/`, deletes the archive, and drops successfully processed lines from `links.txt`.
- `generator.py`: writes a sequential range of vault URLs to `links.txt`.
- `downloading/`, `finished/`: working directories; contents are gitignored, directories kept via `.gitkeep`.
- See [docs/architecture.md](docs/architecture.md) for the full data flow.

## Conventions
- Single-file scripts, no package structure; keep it that way unless the tool grows.
- Runtime config via environment variables (e.g. `VIMM_COOKIE`), never hardcoded.

## Workflow quirks
- `links.txt` is the resumable work queue: failed/unresolved URLs stay in the file, successful ones are removed.
- TLS verification is disabled (`verify=False`) in requests to vimm.net; this is existing intentional behavior, not a bug to silently fix.

## Deployment
- Not a deployed service; run locally/ad hoc as a CLI script.

## Gotchas
- No linter or test suite exists yet; CI and the Stop hook only run a syntax check (`py_compile`).
- `VIMM_COOKIE` may be required for some downloads (403/redirect) — see README.

## Git workflow

```
feat/* ─┐
fix/*  ─┴─► development ──(release PR)──► main
                            hotfix/* ───► main
```

- `main` holds released code; `development` is the integration branch and the default branch.
  Both are protected: no deletion, no force push, no direct commits. Changes land only through
  PRs with green CI.
- New work: branch from `development` as `feat/<topic>` or `fix/<topic>` and open the PR against
  `development`. This also applies to Claude Code worktrees and cloud sessions: never use
  `claude/*` or other prefixes, and never target `main` from a feature branch.
- Urgent production fix: branch from `main` as `hotfix/<topic>` and open the PR against `main`.
  CI merges `main` back into `development` afterwards.
- Release: PR from `development` to `main`, merged with a merge commit (no squash or rebase).
- Head branches are deleted automatically after the merge.
- CI (`.github/workflows/ci.yml`, job `ci`) runs lint, tests and build on every push to every
  branch and on every PR. It must pass before merging.
- Versioning is automatic (`.github/workflows/version.yml`), `X.Y.Z` starting at `1.0.0`:
  a merge into `development` bumps Z; `development` → `main` bumps Y and resets Z; `hotfix/*` →
  `main` bumps Z. Every bump on `main` is tagged `vX.Y.Z`. X is only bumped by hand, in a PR that
  edits the files listed in `.github/version-files`. Never change the version otherwise, and leave
  `version-bot` commits alone.
