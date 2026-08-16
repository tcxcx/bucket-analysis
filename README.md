# Bucket Analysis

> Score how close your codebase is to your product vision's full-featured MVP — bucket by bucket, with file:line evidence.

A vision-vs-codebase gap-analysis skill for AI coding agents. It reads your product vision, auto-derives 8–15 cohesive feature/theme "buckets" (never hard-coded), searches the codebase for evidence of each bucket's acceptance criteria, and reports a 0–100% scorecard plus a prioritized closure plan.

Available in **English** and **Spanish / español**.

| Skill | Language | Path |
| ----- | -------- | ---- |
| `bucket-analysis` | English | [`skills/bucket-analysis/SKILL.md`](skills/bucket-analysis/SKILL.md) |
| `bucket-analysis-es` | Español | [`skills/bucket-analysis-es/SKILL.md`](skills/bucket-analysis-es/SKILL.md) |

Both files are the same protocol. The Spanish version is a full translation, not a summary.

## Install

Install with the [`skills`](https://github.com/vercel-labs/skills) CLI — works with Claude Code, Codex, Cursor, Copilot, Gemini CLI, and ~40 other agents.

```bash
# Pick a language interactively
npx skills add tcxcx/bucket-analysis

# English only
npx skills add tcxcx/bucket-analysis --skill bucket-analysis

# Español solamente
npx skills add tcxcx/bucket-analysis --skill bucket-analysis-es

# Both, installed globally for Claude Code
npx skills add tcxcx/bucket-analysis --all -g -a claude-code
```

List what's inside before installing:

```bash
npx skills add tcxcx/bucket-analysis --list
```

### As a Claude Code plugin

```
/plugin marketplace add tcxcx/bucket-analysis
/plugin install bucket-analysis
```

### Manually

```bash
git clone https://github.com/tcxcx/bucket-analysis
cp -r bucket-analysis/skills/bucket-analysis ~/.claude/skills/
```

## Use

Once installed, ask your agent:

```
audit this product against its vision
do a bucket analysis of this codebase
score progress against the vision
find gaps to MVP
```

En español:

```
audita este producto contra su visión
haz un bucket analysis de esta base de código
puntúa el avance contra la visión
encuentra las brechas hacia el MVP
```

## What it does

1. Loads the vision — pasted text or a file, capped at 1–3 pages so the skill never does unbounded synthesis.
2. Auto-derives 8–15 buckets from the vision's own language — segments, architecture principles, integrations, monetization, domain state machine, UX/UI, visual identity, foundations, observability. Never invents a bucket the vision doesn't justify.
3. Writes 6–12 concrete, grep-able acceptance criteria per bucket, drawn from the vision's own nouns and verbs — plus a smaller share of judgment-anchored criteria (taste, UX quality, outcome metrics) where a binary checkbox would miss what actually matters.
4. Searches the codebase for evidence of each criterion — ✓ done / ◐ partial / ✗ missing, always with a file:line citation, never scored from memory.
5. Scores each bucket `(done + 0.5·partial) / total × 100`, rounded down to the nearest 5%.
6. Reports a scorecard, per-bucket detail, vision gaps, starter-kit leverage, a prioritized closure plan, and — when relevant — the external APIs/integrations needed to close remaining gaps.
7. Stops before writing any code. This is an analysis skill; implementation only starts if you ask for it in a follow-up round.

## When to run it

Any time you need an honest, evidence-backed answer to "how close are we to the vision" — pre-fundraise readiness checks, sprint planning against a spec, onboarding a new engineer to what's actually built vs. planned, or auditing your own AI-assisted output against the product brief that spawned it.

## What it is not

Not a task tracker. Not a replacement for a PRD or a roadmap. Not an implementation skill — it hands back a scorecard and a closure plan, and stops.

## License

MIT — see [`LICENSE`](LICENSE).
