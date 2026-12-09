# CLAUDE.md — silkhomes

_Last verified: 2026-12-06._

@AGENTS.md

SILK Homes public website: static HTML/CSS/JS (no build step), published from the `gh-pages` branch. Owned by team `silkcorp` (`orbital.yaml`); no Commander is seated, so the Admiral assigns the reviewer.

## Build, test, run, ship

- No build and no package manager. Preview by serving the repo root with any static server.
- Gate: `node scripts/check-local-refs.mjs .` fails on any missing local reference in `*.html` or `*.css`. Baseline on 2026-12-06: 2730 references, 0 missing.
- Regression gate for an MR: `bash scripts/check-new-missing-refs.sh <base-sha>` fails only on references that the base did not already have.
- Visual sitemap: `node scripts/build-visual-sitemap.mjs --base-url <url>` needs a running server at `<url>`. Not run in this session.
- CI (`.gitlab-ci.yml`) runs one job, `check:local-refs`, on MRs and on `gh-pages`. It builds nothing. Never build locally; CI builds.
- Branches (`orbital.yaml`): work on `agent/<seat>/<issue>-<slug>`, integrate on `integrate/<topic>`, default `gh-pages`. `live: none` in `orbital.yaml`.
- Hosting: the README says GitHub Pages from `gh-pages`. The CI and remote are on GitLab. Confirm the live deploy path before relying on either.

## Layout and traps

- Pages at the root (`index.html`, `about.html`, `locations/`, `pages/`), shared assets in `css/`, `js/`, `images/`, `image/`, `font/`.
- `homes.csv` is gitignored: private SharePoint inventory, kept in `SILKCorp/overview`.
- Never commit street addresses, SharePoint URLs, connection details, raw photo metadata, CR2/HEIC originals, or unapproved assets. Public work uses approved derivatives only.
- The site has long-standing broken references. Only new ones fail the gate; do not "fix" old ones inside an unrelated MR.

## Binding decisions

- No ADRs in this repo. The binding contract is `orbital.yaml` (schema v1.2, launch-sequence ADR 0016).
- `protection: []`. Any database or volume field is set only by the storage steward (FocusApiary/storage).

## Fleet pointers (do not copy)

- Fleet standards: `~/.claude/CLAUDE.md`.
- Ownership statement: hypervoid/hyperharness `src/hyperharness/prompts/ownership.md`.
- Repo rules, privacy boundary and photo workflow: `AGENTS.md`.
