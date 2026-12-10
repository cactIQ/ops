# 01_new-showcase - from client material to a published showcase

One run = one project repo. The stages are contracts here; the work happens in the project's own folders, which the
kit's import map depends on, so nothing is renamed. Plan of record: `showcase-kit/docs/ARCHITECTURE.md`.

| Stage | Job | Check |
|---|---|---|
| [01_intake](01_intake/CONTEXT.md) | client material to a SPEC draft | owner (gate 1) |
| [02_build](02_build/CONTEXT.md) | SPEC to a showcase that renders every view | script: 0 console errors |
| [03_refine](03_refine/CONTEXT.md) | render, critique, fix rounds | critic + hard gates |
| [04_verify](04_verify/CONTEXT.md) | tests and compliance | `npm test` (Node 20+) |
| [05_publish](05_publish/CONTEXT.md) | deploy | owner (gate 2) |

## State of a run
- `<project>/docs/STATUS.md`, copied from [the template](../_templates/project-STATUS.md). First line:
  `stage NN_name: <in progress | waiting on owner | blocked: why>`.
- `<project>/docs/checks/NN-name.md`, copied from [the template](../_templates/check.md). First line `pass` or
  `fail: <why>`. A stage starts only when the previous stage's check file says `pass`.
- History stays in `<project>/docs/HANDOVER.md`. STATUS holds only now.

## Starting a run
Ask the owner for the project folder name. Then, from `showcase-kit/`:
`powershell -ExecutionPolicy Bypass -File tools\new-project.ps1 -Path ..\<project>`, copy the STATUS template to
`<project>/docs/STATUS.md`, and go to 01_intake.
