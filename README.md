# cairn-kit

Claude Code skills and subagents built by [Brian Pouliot](https://github.com/bpouls) across real production projects.

## What's here

### Skills

Skills are slash commands for [Claude Code](https://claude.ai/code) — markdown files that encode specialized knowledge so Claude can apply it consistently across sessions.

| Skill | Invoked as | Description |
|---|---|---|
| [`site-conventions`](.claude/skills/site-conventions/SKILL.md) | `/site-conventions` | Tailwind v4 design system for a Next.js marketing site: color tokens, typography patterns, spacing conventions, and copy-pasteable component templates. |
| [`bid-awards`](.claude/skills/bid-awards/SKILL.md) | `/bid-awards` | Extracts, filters, and formats construction bid award notices into a ranked lead list. Covers field capture, geography/value filters, watchlist logic, and output format. |
| [`copy-voice`](.claude/skills/copy-voice/SKILL.md) | `/copy-voice` | Editorial rules for B2B contractor and trade-services copy: tone, headline structure, CTA patterns, and before/after rewrites. |
| [`token-doc-pages`](.claude/skills/token-doc-pages/SKILL.md) | `/token-doc-pages` | Pattern for public, auth-free document pages in Next.js App Router (quotes, proposals, invoices). Covers token lookup, respond endpoint with state guard, dynamic OG image, and print layout. |

### Subagents

Subagents run in their own context — they do the legwork and return a clean result without filling up your main session.

| Subagent | Description |
|---|---|
| [`bid-awards-scout`](.claude/agents/bid-awards-scout.md) | Searches a configured set of public sources for recent construction bid awards, applies the `bid-awards` skill to each one, and returns a ranked table of leads. |
| [`pre-deploy`](.claude/agents/pre-deploy.md) | Runs a deploy-readiness checklist on a Next.js/Vercel project: debug statements, hardcoded localhost, merge conflict markers, env var coverage, lint, and build. Returns a pass/fail report. |

### Hooks

Hook configurations wire up shell commands to Claude Code lifecycle events — no user prompt needed.

| Hook | Description |
|---|---|
| [`nextjs-dev`](hooks/nextjs-dev/README.md) | Runs ESLint after every file edit so Claude self-corrects in the moment. Pairs with the `pre-deploy` subagent for a full development-to-ship workflow. |

## Usage

### Skills
Drop a skill directory into your project's `.claude/skills/` folder (or `~/.claude/skills/` for global access), then invoke it with `/skill-name` in a Claude Code session.

### Subagents
Drop an agent file into `.claude/agents/`. Claude Code will offer it as a subagent. Fill in the `[PLACEHOLDER]` values in the file for your region, sources, and minimum deal size before running.

```
your-project/
  .claude/
    skills/
      bid-awards/
        SKILL.md
        references/
          example-output.md
    agents/
      bid-awards-scout.md
```

**Try it:**
> Find bid awards from the last 7 days and give me the top leads.
