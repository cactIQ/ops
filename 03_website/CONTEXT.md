# 03_website - the VizoraB brand website

One job: route website work to `BuildIQ-site/`, a static site (no build step) in `BuildIQ-site/public/`, hosted on
Cloudflare (`BuildIQ-site/wrangler.jsonc`).

## Inputs
- Working (this run): `BuildIQ-site/docs/STATUS.md` (latest state at the bottom), `BuildIQ-site/public/`
- Reference (every run): `BuildIQ-site/docs/BRIEF.md` (the ask and hard rules)
- Reference (every run): `BuildIQ-site/docs/NOTES.md` (owner decisions that override the old prompts)
- Reference (every run): `_shared/brand.md`, `_shared/house-rules.md`

Do NOT load: `BuildIQ-site/docs/PROMPT-*.md` (superseded build prompts), `BuildIQ-site/astryx/`.

## Process
1. Read the last section of STATUS.md for where things stand.
2. Make the change. All URLs and contact details live only in `public/js/config.js`.
3. Serve: `powershell -File tools\serve.ps1 -NoOpen` (from 8770 up). Shoot desktop and phone.
4. Add a dated section to STATUS.md.

## Outputs
- changed files in `BuildIQ-site/public/`, a new section in STATUS.md

## Check
Script: `powershell -File tools\check.ps1` passes (banned names, links, tech words, budgets). Then the owner looks at
the shots.
