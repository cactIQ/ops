# CONTEXT - the repos

Each folder is its own git repo; this root repo ignores them. Kit versions are read from each project's `kit/SYNCED`
(as of 2026-12-10): re-read it, do not trust this table for the number.

| Folder | GitHub (cactIQ/...) | What it is | State |
|---|---|---|---|
| `showcase-kit/` | showcase-kit | shared engine, tests, tools, skills (VERSION 1.44.0) | live: change it via [02_kit-change](02_kit-change/CONTEXT.md) |
| `Portfolio/` | BuildIQ-portfolio | public portfolio of fictional projects, on Cloudflare | live, kit 1.50.0 |
| `vikas/prod/` | vikasCo-bIQ | client deliverable of the classical two-tower project (real names allowed in this repo only) | live, kit 1.36.1 |
| `vikas/vikas/` | BuildIQ | the same project frozen as the public demo | leftover, kit 1.26.0 |
| `FIA-Angan/` | BuildIQ_1_Test | client draft, compact modern mid-rise | waiting on client, kit 1.26.0 |
| `FIA-Vatika/` | BuildIQ_2_Test | client draft, G+7 mid-rise with podium terrace | waiting on client, kit 1.26.0 |
| `BuildIQ-site/` | website | brand website, static, Cloudflare | live: see [03_website](03_website/CONTEXT.md) |
| `BuildIQ-pamphlet/` | (not in git) | print pamphlet, PDF + HTML | done |

## Name collisions
- "kit" means `showcase-kit/`; a project's `kit/` folder is a synced copy. Never edit a project's `kit/`.
- Older notes that say `src/` mean `kit/src/`, and `src/spec/` means `project/spec/`.
- `BuildIQ-site/astryx/` is a third-party reference clone (gitignored). Do not edit or ship it.

## Where project status lives
Each project's `docs/STATUS.md` (first line: `stage NN_name: <state>`) and `docs/checks/` once the project is moved
onto the pipeline; until then, its `docs/HANDOVER.md`.
