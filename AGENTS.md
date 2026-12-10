# CactIQ - agent map

CactIQ's BuildIQ makes real-time 3D showcases that let builders sell projects before they are built. This folder holds
every repo behind it; this file routes you to the right one and holds nothing else.

Read [_shared/house-rules.md](_shared/house-rules.md) before any change. It applies in every repo.

## Where things live

| Path | What it holds |
|---|---|
| [CONTEXT.md](CONTEXT.md) | the repos, which are live, kit version per project |
| `_shared/` | rules every agent follows: [house rules](_shared/house-rules.md), [brand](_shared/brand.md), [this machine](_shared/machine.md) |
| `01_new-showcase/` | the pipeline from client material to a published showcase |
| `02_kit-change/` | how a change to the shared engine reaches the projects |
| `03_website/` | the BuildIQ brand website |
| `_templates/` | blank STATUS and check files to copy |
| `_tools/` | `links.py`: checks every link and input path here |

## Route by task

| If you are asked to | Go to | Stop at |
|---|---|---|
| start a showcase for a new building | [01_new-showcase](01_new-showcase/CONTEXT.md) | stage 01's check (owner, gate 1) |
| continue a showcase | that project's `docs/STATUS.md`, then the stage it names | that stage's check |
| change the engine, styles, tests or shared tools | [02_kit-change](02_kit-change/CONTEXT.md) | before / after shots |
| work on the brand website | [03_website](03_website/CONTEXT.md) | its check |
| report status | [CONTEXT.md](CONTEXT.md), then each project's `docs/STATUS.md` | report what exists |
| anything else | ask the owner which repo it belongs to | |

## The one rule

Nothing moves to the next stage until the last one's check passes. A check that is not the owner writes a
`check.md` with `pass` or `fail: <why>` as its first line.

Method: Interpretable Context Methodology (icm-architect, MIT). Inside a repo, that repo's own entry file
(`CLAUDE.md` today) wins on anything specific to it.
