<p align="center">
  <img src="logo.png" alt="crossfade" width="360" />
</p>

<h1 align="center">crossfade</h1>

<p align="center">Keep building when Claude hits the limit. Don't start from zero in Codex.<br>Like a DJ crossfading between tracks. One tool fades out, the other fades in. No dead air.</p>

Works across **Claude Code CLI**, **Claude Cowork (desktop/web)**, **Codex CLI**, and the **Codex desktop app**.

---

## The problem

You're mid-session in Claude Code. You hit the usage cap. You open Codex to keep going.

Codex has no idea what you were working on. No project conventions. No prior decisions. No memory. No context. You spend the next 20 minutes re-explaining things Claude already understood.

The quality gap between Claude and GPT is real. But a huge chunk of the *experienced* gap is context, not model intelligence. Codex without context is significantly worse than Codex with context.

## What this does

**`setup.sh`** — Run this in any project directory. It reads your Claude Code context and writes an `AGENTS.md` file that both Codex CLI and the Codex desktop app automatically pick up. One command, then Codex just works with your context.

**`/crossfade lean`** — Claude-side skill (works in both CLI and Cowork) that switches to quota-conservation mode so you hit the wall later.

**`/crossfade <task>`** — Claude-side skill that runs setup.sh and hands off a task to Codex directly.

---

## Install

```bash
git clone https://github.com/hsongra11/crossfade.git ~/.claude/skills/crossfade
```

### Prerequisites

- [Claude Code](https://claude.ai/code) — CLI, desktop app (Cowork), or web app
- [OpenAI Codex](https://github.com/openai/codex) — CLI (`npm install -g @openai/codex && codex login`) or [desktop app](https://github.com/openai/codex) (`codex app`)

---

## Usage by tool

### Claude Code CLI + Codex CLI

```bash
# In your project directory, sync context
~/.claude/skills/crossfade/setup.sh

# Now use Codex CLI — it has your context
codex
```

`setup.sh` writes `AGENTS.md` in your project root. Codex CLI reads it automatically as system instructions.

---

### Claude Cowork (desktop/web app) + Codex desktop app

**Step 1: Run setup.sh from Cowork**

In your Claude Cowork session, just ask:

```
Run ~/.claude/skills/crossfade/setup.sh
```

Claude Cowork has terminal access. It will run the script and sync your context into `AGENTS.md`.

Or open a terminal yourself:

```bash
cd /path/to/your/project
~/.claude/skills/crossfade/setup.sh
```

**Step 2: Open the Codex desktop app**

```bash
codex app
```

Or launch it from your dock. Open your project folder. The Codex app reads the `AGENTS.md` file from the project root automatically.

**Step 3 (optional): Use lean mode before you hit the wall**

In Claude Cowork, type:

```
/crossfade lean
```

Conservation mode. Haiku for simple ops, terse output, aggressive batching. Your session lasts longer.

---

### Claude Cowork + Codex CLI

```
# In Cowork, ask Claude to run the sync
Run ~/.claude/skills/crossfade/setup.sh
```

Then open a terminal:

```bash
cd /path/to/your/project
codex
```

---

### Claude Code CLI + Codex desktop app

```bash
~/.claude/skills/crossfade/setup.sh
codex app
```

Open your project folder in the Codex app. It picks up the `AGENTS.md`.

---

## What gets synced

| Claude source | What it contains | Where it goes |
|---|---|---|
| `CLAUDE.md` (project) | Build instructions, conventions, code style | `AGENTS.md` (project root) |
| `CLAUDE.md` (global) | Cross-project preferences | `AGENTS.md` (project root) |
| Claude memory files | Prior decisions, user context, project notes | `AGENTS.md` (project root) |
| `git status` + `git log` | Current branch, recent commits, working tree | `AGENTS.md` (project root) |
| `package.json` / `pyproject.toml` | Dependencies, project type | `AGENTS.md` (project root) |
| Directory structure | File layout (top 2 levels) | `AGENTS.md` (project root) |

The script also auto-trusts the project in Codex's `~/.codex/config.toml`.

---

## Examples

### Picking up where Claude left off

You were building a Next.js app in Claude Cowork. You hit the limit mid-feature.

In Cowork, type:
```
Run ~/.claude/skills/crossfade/setup.sh
```

Output:
```
crossfade v1.0.0: syncing Claude context → Codex
project: /Users/harsh/projects/dashboard-app

  found: CLAUDE.md (project)
  found: memory files (3 files)
  found: git context (branch: feat/billing)

  wrote: AGENTS.md (67 lines)
  exists: project already trusted in codex config

done. run 'codex' in this directory and it'll have your Claude context.
```

Open Codex (CLI or app) and continue:
```
Add the remaining API routes for the billing module.
Follow the same pattern as the existing routes in src/routes/users.ts.
```

### Continuing a coding task

```bash
~/.claude/skills/crossfade/setup.sh
```
```bash
codex "Finish the webhook handler in src/webhooks/stripe.ts — 
       event parsing is done, need subscription lifecycle handlers 
       (created, updated, deleted) and the idempotency check.
       Follow the same pattern as src/webhooks/github.ts"
```

### Non-interactive

```bash
~/.claude/skills/crossfade/setup.sh && codex exec "add input validation to all API routes in src/routes/" -s full-auto
```

---

## Lean mode

Works in both Claude Code CLI and Claude Cowork. Use *before* hitting the wall.

```
/crossfade lean
```

What changes:
- Haiku for simple operations (reads, basic edits, search, file creation)
- One-line confirmations, no explanations
- Aggressive batching of parallel tool calls
- No re-reading files already in context

```
You:    /crossfade lean
Claude: Lean mode active. Conserving quota.

You:    Add input validation to all the form components in src/components/forms/
Claude: Done. Added validation to 5 form components.
```

Exit with `/crossfade unlean`.

### Direct handoff

```
/crossfade finish the billing integration tests
```

Claude gathers your context, writes AGENTS.md, and runs `codex exec` with the task. You see the Codex output inline.

---

## Auto-suggestion

Add this to `~/.claude/CLAUDE.md` so Claude proactively suggests crossfade when you're running low:

```markdown
## Usage Limit Awareness

When you encounter rate limiting, usage cap warnings, or the user mentions
hitting limits, suggest:

> You're near your usage limit. Two options:
> - `/crossfade lean` — conservation mode
> - Run `~/.claude/skills/crossfade/setup.sh` then switch to Codex (CLI or app)
```

---

## Updates

Crossfade checks for updates every time it's invoked. If a new version is available, it tells you:

```
CROSSFADE_UPDATE: v1.1.0 available (current: v1.0.0)
Run: cd ~/.claude/skills/crossfade && git pull
```

To update manually:

```bash
cd ~/.claude/skills/crossfade && git pull
```

---

## How it works

```
┌──────────────────────────────────┐
│  Claude Code CLI / Cowork app    │
│                                  │
│  CLAUDE.md    Memory files       │
│  Git state    Project structure  │     setup.sh
│  Package config                  │  ─────────────▶  AGENTS.md
│                                  │                  (project root)
└──────────────────────────────────┘

┌──────────────────────────────────┐
│  Codex CLI / Codex desktop app   │
│                                  │
│  Reads AGENTS.md automatically   │  ◀── both CLI and app read this
│  as system instructions          │      no flags needed
│                                  │
└──────────────────────────────────┘
```

The bridge is `AGENTS.md`. Claude's world gets serialized into it. Both Codex CLI and the Codex desktop app read it natively from the project root.

---

## Limitations

- **The model gap is real.** Context injection helps, but Claude is better than GPT for most building tasks right now. You will review Codex output more carefully.
- **Memory is a snapshot, not live sync.** `setup.sh` captures context at the moment you run it. Re-run when you need fresh context.
- **AGENTS.md is in your project root.** Add it to `.gitignore` if you don't want it committed.
- **Can't bypass Claude's usage limit.** This is a workaround, not a hack.

---

## Uninstall

```bash
rm -rf ~/.claude/skills/crossfade
```

Remove `AGENTS.md` from any project directories where you ran setup.sh.

---

## Why this exists

I hit my Claude Code limit mid-session. Switched to Codex to keep going. The quality drop was instant and obvious. Not a benchmark thing. A "sitting in the terminal doing real work" thing.

Half of that drop was the model difference. The other half was Codex having zero context about what I was building, what conventions I was following, and what decisions I'd already made.

This tool fixes the second half.

## Where this was built

`crossfade` was built at **[Airmeet AI Labs](https://airmeet.com)**, the team that builds **[AirPulse](https://airpulse.ai)**.

AirPulse is an answer-engine optimisation (AEO) and generative-engine optimisation (GEO) platform. It measures whether a brand actually shows up when someone asks an AI assistant a buying question. Concretely, it:

- runs panels of real buyer prompts against ChatGPT, Google AI, Gemini and Perplexity on a schedule, and records whether the brand was mentioned, cited, or absent from each answer;
- tracks share of voice per engine against named competitors, so a brand can see it is winning on Perplexity and losing on Gemini rather than reading one blended number;
- monitors which AI crawlers reach the site and what they fetch, streamed from Cloudflare Logpush, because being crawlable is upstream of being citable;
- audits the site itself on the six things that determine whether an engine will cite it (AI citation, brand authority, content credibility, AI platform presence, structured data and technical health), weighted into a single 0–100 score;
- drafts the content that closes the gaps it finds.

The marketing side of that runs as an agent rather than a schedule someone keeps: it re-runs prompt panels, watches for movement, writes the pages that close the gaps, and files the work for a human to approve.

Building and operating that means long agent sessions: hours of reading a large Next.js codebase, running audits across many client sites, and generating reports. Those sessions hit usage caps, and they hit them mid-task rather than at a convenient stopping point.

The first few times, the fallback was to open Codex and start explaining: what the project was, which conventions applied, what had already been decided and rejected in the previous three hours. That re-explanation cost more than the model gap did. The problem was Codex with no context.

`crossfade` is the fix for the context half. `setup.sh` serialises the Claude side (project and global `CLAUDE.md`, memory files, git state, dependencies, directory layout) into the `AGENTS.md` that Codex already reads natively, so the handoff costs one command instead of twenty minutes. Lean mode came later, from the same work: on a long agent run it is usually cheaper to degrade deliberately than to hit the wall and switch tools at all.

---

## License

MIT
