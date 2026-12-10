# 02_build - SPEC to a showcase that renders

One job: make every view in the SPEC render, using kit features only. A feature the kit lacks is a
[kit change](../../02_kit-change/CONTEXT.md), not project code.

## Inputs
- Working (this run): `{project}/project/spec/`, `{project}/docs/FACTS.md`, `{project}/docs/checks/01-intake.md`
- Reference (every run): `showcase-kit/docs/CONTRACTS.md`
- Reference (every run): `showcase-kit/CHANGELOG.md` (which kit version added which style or key)
- Reference (every run): `_shared/house-rules.md`, `_shared/machine.md`

Do NOT load: other projects' code, the kit's tests.

## Process
1. Stop unless `{project}/docs/checks/01-intake.md` starts with `pass`.
2. Fill the SPEC until every camera in `cameras.js` renders. Captions go in `{project}/project/i18n.js` with hi and mr.
3. Serve the project and shoot each view, day and night, one view per call.

## Outputs
- `{project}/project/spec/*`, `{project}/project/i18n.js`
- shots in `{project}/shots/build/` (git-ignored)

## Check
Script: every view loads with 0 console errors and `window.__ready === true` (shoot-cdp waits for it). Write the
result to `{project}/docs/checks/02-build.md`, first line `pass` or `fail: <view>: <error>`.
