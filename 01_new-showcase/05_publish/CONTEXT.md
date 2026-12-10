# 05_publish - deploy

One job: put the approved showcase online without shipping anything internal.

## Inputs
- Working (this run): `{project}/`, `{project}/docs/checks/04-verify.md`
- Reference (every run): `Portfolio/docs/security/RUNBOOK.md` (staging first, headers, CSP hashes)
- Reference (every run): `Portfolio/docs/security/PROTECTION.md`
- Reference (every run): `Portfolio/.assetsignore` (the pattern for what must never upload)
- Reference (every run): `_shared/house-rules.md`

## Process
1. Stop unless `{project}/docs/checks/04-verify.md` starts with `pass`.
2. Write the project's `.assetsignore` and `wrangler.jsonc` from the Portfolio pattern.
3. The owner deploys to a staging name (`wrangler` runs on the owner's login only). Check headers and the console
   as RUNBOOK.md says.
4. The owner signs off; then the owner deploys the real name.

## Outputs
- the staging URL and the live URL in `{project}/docs/STATUS.md`

## Check
The owner opens the staging link on a desktop and a phone and says ship it (gate 2). Record it in
`{project}/docs/checks/05-publish.md`, first line `pass` or `fail: <why>`.
