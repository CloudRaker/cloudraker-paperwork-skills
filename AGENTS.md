# CloudRaker Paperwork skills

This repository ships agent skills for CloudRaker Paperwork on API v2, through the `rakerun` CLI (`npx rakerun paperwork` and `npx rakerun jobs`). The skills are in `skills/<name>/SKILL.md` (agentskills.io format). Start with `skills/paperwork/SKILL.md`.

If you work in this repository:

- Write each skill by hand. Keep the front matter to `name`, `description` and `allowed-tools`.
- Check each command and flag against `npx rakerun paperwork help` and the API v2 reference before you document it. Never invent a flag.
- Keep the rules the same in all skills: `--wait` for one document, `--async` and `jobs get --wait` for long work, and documents never enter the context of the agent.
- This repository is public: no internal host, ticket id or note for developers.
