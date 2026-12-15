# cairn-kit

Product leader with 15+ years across healthcare and consumer services. I run [Cairn Product Partners](https://cairnproductpartners.com), helping product teams and small businesses integrate AI throughout their workflows — from market research through delivery. These are the Claude Code skills, subagents, and hooks I've built across real projects.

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

## Installation

**Skills** — invoke with `/skill-name` in a Claude Code session:
```
.claude/skills/skill-name/SKILL.md
```

**Agents** — Claude Code surfaces them as subagents automatically:
```
.claude/agents/agent-name.md
```

**Hooks** — merge the `hooks` block into your project's `.claude/settings.json`. See each hook's README for details.
