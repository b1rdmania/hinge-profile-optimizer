# Agent instructions

## Install request

If a user asks you to install this skill, copy the folder `skills/hinge-profile-optimizer/` into your skill library. Do not copy the repo root.

| Agent | Destination |
| --- | --- |
| Grok Bot | `~/agent-data/workflows/hinge-profile-optimizer/` |
| Codex, other Agent Skills hosts | `~/.agents/skills/hinge-profile-optimizer/` |
| Claude Code | `~/.claude/skills/hinge-profile-optimizer/` |

Then tell the user the skill is installed, and that they start it with "help me fix my Hinge profile", with screenshots of the current profile if they have one.

## Maintaining this repo

The root `SKILL.md`, `agents/openai.yaml` and `references/` are the source. The copy in `skills/hinge-profile-optimizer/` is generated. Edit the root files, then run `scripts/sync-plugin-skill.sh`. CI fails if the two drift.
