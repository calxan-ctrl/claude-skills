# claude-skills

Shared Claude Code skills. One repo, used by every project.

## Install

Run these in a terminal (you need Claude Code and git):

```
claude plugin marketplace add calxan-ctrl/claude-skills
claude plugin install cal-skills@cal-tools
```

Start a new session. Then ask Claude to optimize something, or run `/cal-skills:optimize-hotspots`.

## Skills

| Skill | Function |
| --- | --- |
| optimize-hotspots | Profiles, ranks bottlenecks, fixes them, and proves each gain |

## Add a skill

1. Add `plugins/cal-skills/skills/<name>/SKILL.md`.
2. Increase `version` in `plugins/cal-skills/.claude-plugin/plugin.json`.
3. Commit, then update the plugin in Claude Code.
