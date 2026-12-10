# 03_refine - render, critique, fix

One job: close the gap between the showcase and the client material in budgeted rounds.

## Inputs
- Working (this run): `{project}/shots/`, `{project}/docs/FACTS.md`, `{project}/docs/checks/02-build.md`
- Reference (every run): `showcase-kit/docs/refine-protocol.md` (roles, issue format, budgets, stop rules)
- Reference (every run): `_shared/machine.md`

Do NOT load: the critic must not see code or change summaries (refine-protocol, Roles).

## Process
1. Stop unless `{project}/docs/checks/02-build.md` starts with `pass`.
2. Run rounds as refine-protocol.md says. The shooter is `kit\tools\shoot-cdp.ps1` (the protocol's older
   `tools/shoot.py` no longer exists). The critic is a fresh agent each round.
3. Respect the budgets: at most 3 attempts per issue, then `wontfix` with a note for the owner.

## Outputs
- `{project}/shots/rN/critique.json` per round, `{project}/refine/log.jsonl` (both git-ignored)
- before / after shots for the owner

## Check
Small model + script: the last critique's verdict is `stop` with no blocker or major issue open, and the hard gates
in refine-protocol.md hold. Write `{project}/docs/checks/03-refine.md`, first line `pass` or `fail: <why>`.
