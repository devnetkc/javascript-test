# Agent and contributor rules

Read `.claude/skills/vns-coding-and-release-rules/SKILL.md` before writing code, opening a pull request or releasing. It holds the company rules.
This project was written before them: new work follows them, and old code is not rewritten in passing.

## This project

- Checks: `npm test` (stylelint and the CSS build).
- Node: the workflow still uses Node 16 because `node-sass` (no longer maintained) does not build on newer releases.
- Docs: run `npm run docs` on your branch and commit the result. The workflow no longer commits for you.
