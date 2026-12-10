# 04_verify - tests and compliance

One job: run the kit's test suite against the project.

## Inputs
- Working (this run): the whole `{project}/` folder (the tests walk it), `{project}/docs/checks/03-refine.md`
- Reference (every run): `showcase-kit/tests/` (what each test enforces)
- Reference (every run): `_shared/machine.md`

## Process
1. Stop unless `{project}/docs/checks/03-refine.md` starts with `pass`.
2. Run `npm test` in `{project}/` with Node 20+. The owner's PC has no Node: run it in a cloud session or on a machine
   that has it, and say where it ran.
3. Fix project data for any failure. A failure inside `kit/` goes to [02_kit-change](../../02_kit-change/CONTEXT.md).

## Outputs
- the test output, pasted into the check file

## Check
Script: `npm test` exits 0. Write `{project}/docs/checks/04-verify.md`, first line `pass` or `fail: <test name>`.
If Node was not available, the first line is `fail: tests not run`.
