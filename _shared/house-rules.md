# House rules - every repo, every agent

The owner's standing rules. A repo's own entry file may add to these; it may not relax them without saying why.

## Git and publishing
- Commit and push only when the owner asks. Never set the git identity: it is published on GitHub.
- Deploys (Cloudflare, GitHub Pages) only on the owner's say-so. The owner holds every Cloudflare credential and runs
  `wrangler login`; tokens, account IDs and `.dev.vars` are never committed.
- Git-ignored internal folders (`inputs/`, `shots/`, `_internal/`, `Reference/`, `refine/`) never go into git or a deploy.

## Names and claims
- No real client, project, developer or locality names anywhere except that project's `project/banned.json`.
  The one exception is `vikas/prod/`, the client deliverable, whose own entry file says so.
- No pricing, no invented numbers, clients, testimonials or awards. Placeholder data is labelled as placeholder.
- No personal phone numbers or personal email addresses in anything that ships.
- Reference images and brochures are for measurement only: never texture from them, trace them or publish them.
- Fonts and assets ship only with a licence that allows commercial use. "Personal use only" demo files stay local.

## Engine safety (the tests enforce most of these)
- No CSS filter or backdrop-filter anywhere, not even in comments: a test greps for the literal property text.
- No `Math.random` in source; use `ctx.rng` so screenshots compare between rounds.
- No new lights, materials or shader programs after the scene is ready; light counts are fixed at boot.
- Loaders animate only transform and opacity. Respect `prefers-reduced-motion`.
- Every `t('...')` literal is in `STRINGS` and in both the hi and mr dictionaries. hi / mr are machine drafts until a
  native speaker reviews them.

## Honesty about checks
- Show before / after screenshots for every visual change.
- If a test cannot run (see [machine.md](machine.md)), say so. Never claim tests pass that did not run.
