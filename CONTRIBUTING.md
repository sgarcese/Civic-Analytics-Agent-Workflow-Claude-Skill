# Contributing a Skill

Skills sit in the repository root as `<Phase>_Skill.md`. Each file starts with two frontmatter keys: `name: city-<topic>` and a `description` that begins "Use this skill when".

A new skill must be registered in five places:
1. The `description` line of `SKILL.md`, which names the sub-skills.
2. The phase table in `SKILL.md`.
3. The Quick Decision Router in `SKILL.md`.
4. The Supporting Files table in `SKILL.md`.
5. The phase table, the repository tree and the Supporting Materials list in `README.md`.

Every SQL or SoQL block in a skill should run against a live portal. Tag the fence with the dialect and a portal (for example `sql ckan` or `soql nyc`) so a script can find it. Keep a skill under about 150 lines.
