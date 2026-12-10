# 02_kit-change - change the shared engine and roll it out

One job: make a change once in `showcase-kit/`, then carry it to the projects that need it.

## Inputs
- Working (this run): the owner's ask; `showcase-kit/src/`, `showcase-kit/styles.css`, `showcase-kit/tools/`
- Reference (every run): `showcase-kit/CLAUDE.md` (kit vs project; rules)
- Reference (every run): `showcase-kit/docs/CONTRACTS.md`
- Reference (every run): `_shared/house-rules.md`, `_shared/machine.md`

Do NOT load: any project's `kit/` folder (it is a copy and is overwritten on sync).

## Process
1. Shoot the sample project (`showcase-kit/dev/index.html`) and each affected project before the change.
2. Change the kit only. No project names, captions or numbers in kit code.
3. Bump `showcase-kit/VERSION` and add one line to `showcase-kit/CHANGELOG.md`.
4. Ask the owner which projects to sync. For each: from `showcase-kit/` run
   `powershell -ExecutionPolicy Bypass -File tools\sync-kit.ps1 -Project ..\<project>`.
5. Shoot the same views after the change.

## Outputs
- the kit commit (when the owner asks), and synced `kit/` folders in the chosen projects

## Check
The owner compares the before / after shots. Anything not meant to change looks the same. The tests pass where Node is
available, or the report says they did not run.
