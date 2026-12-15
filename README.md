# cairn-kit

Claude Code skills and tools built by [Brian Pouliot](https://github.com/bpouls) across real production projects.

## What's here

### Skills

Skills are slash commands for [Claude Code](https://claude.ai/code) — markdown files that encode specialized knowledge so Claude can apply it consistently across sessions.

| Skill | Invoked as | Description |
|---|---|---|
| [`site-conventions`](.claude/skills/site-conventions/SKILL.md) | `/site-conventions` | Tailwind v4 design system for a Next.js marketing site: color tokens, typography patterns, spacing conventions, and copy-pasteable component templates. |

## Usage

Drop a skill directory into your project's `.claude/skills/` folder (or `~/.claude/skills/` for global access), then invoke it with `/skill-name` in a Claude Code session.

```
your-project/
  .claude/
    skills/
      site-conventions/
        SKILL.md
```
