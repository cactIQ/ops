# 01_intake - client material to a SPEC draft

One job: read what the client gave and write down what it pins down, as data the kit can build from.

## Inputs
- Working (this run): `{project}/inputs/` (brochure, photos, floor plans; git-ignored, measurement only)
- Reference (every run): `showcase-kit/docs/ARCHITECTURE.md`
- Reference (every run): `showcase-kit/skills/threejs-property-showcase/SKILL.md` (sections 1, 2 and 5)
- Reference (every run): `showcase-kit/templates/project/project/spec/`
- Reference (every run): `_shared/house-rules.md`

Do NOT load: other projects' specs or handovers, the kit's `src/`, the CHANGELOG.

## Process
1. If `{project}/inputs/` is empty, stop and ask the owner for the material.
2. Put every real name you find (project, developer, locality, shops, a word inside a real name) into
   `{project}/project/banned.json` first. Write no real name anywhere else.
3. Write a facts table: topic, what the material shows, source page, confidence. Measurements in metres.
4. Draft `{project}/project/spec/` (brand placeholders, towers, site, cameras) from the facts. Mark every guess.
5. List open questions for the owner.

## Outputs
- `{project}/docs/FACTS.md` (facts table + open questions)
- `{project}/project/spec/*` and `{project}/project/banned.json` (draft)

## Check
The owner reads FACTS.md and answers the open questions (gate 1). Record the answer in
`{project}/docs/checks/01-intake.md`, first line `pass` or `fail: <why>`.
