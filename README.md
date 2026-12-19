# skills

Personal Claude skills. Each skill is a folder with a `SKILL.md` that tells Claude when to use it and how.

## work

Skills for day-to-day engineering work.

| Skill | What it does |
| --- | --- |
| [stack-map-guide](work/stack-map-guide/SKILL.md) | Places any tool, term, ticket or error on a six-layer backend stack map (write code, store data, package, run it, watch it, your tools), then coaches through it: three "why" questions, explain first, then let me write the code. |

## Using a skill

- **Claude Code:** copy the skill folder into `~/.claude/skills/` (or `.claude/skills/` inside a project).
- **Claude app:** upload the skill folder as a custom skill in settings, if your workspace allows it.

Then ask something like "Where does ArgoCD fit, and guide me through this ticket."
