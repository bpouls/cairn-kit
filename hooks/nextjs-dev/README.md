# Next.js Dev Workflow: Hook + Agent

Two artifacts that work together to keep a Next.js project clean during development and before deployment.

---

## How they fit together

**During development — the hook (`settings.json`)**
After every file Claude edits, ESLint runs automatically and its output feeds back into Claude's context. If there are errors, Claude sees them immediately and fixes them in the same flow — no separate prompt needed.

**Before shipping — the pre-deploy agent**
When you're ready to deploy, run the [`pre-deploy`](../../.claude/agents/pre-deploy.md) subagent. It runs the full checklist: debug statements, hardcoded localhost, merge conflict markers, env var coverage, lint, and build. The hook caught issues as they were introduced; the agent confirms nothing slipped through.

---

## Install

Merge the hook config into your project's `.claude/settings.json`. If the file doesn't exist yet, copy this one directly:

```
your-project/
  .claude/
    settings.json   ← paste contents here
```

If you already have a `settings.json`, add the `PostToolUse` block into your existing `hooks` object.

---

## What the hook does

Fires after every `Edit`, `Write`, or `MultiEdit` tool call. Runs `npm run lint` and pipes the first 50 lines of output back to Claude. On a clean file, the output is empty and nothing happens. On a lint error, Claude sees the message and can fix it before moving on.

The `head -50` cap keeps noisy output from flooding the context on a project with many pre-existing lint errors. Adjust or remove it once the codebase is clean.

---

## Customizing

To also run a type-check on every edit, replace the command with:

```
npm run lint 2>&1 | head -50; npx tsc --noEmit 2>&1 | head -30
```

To limit the hook to a specific directory (e.g., only `src/`), add a path filter to the matcher or scope the lint command:

```
npx eslint src/ --max-warnings=0 2>&1 | head -50
```
