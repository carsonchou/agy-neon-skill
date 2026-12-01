# agy-neon-skill

**Use Gemini 4 Neon inside Claude Code — on your Google AI Pro/Ultra subscription, no API key, no per-token bill.**

Two [Claude Code](https://claude.com/claude-code) skills that bridge to Google's [Antigravity CLI](https://antigravity.google/cli) (`agy`):

| Skill | What it does | Say |
|---|---|---|
| `neon` | **Delegate.** Claude hands one task to Gemini, then reviews and reports the result. Claude stays in charge. | `use neon high to review src/parser.py` |
| `neon-switch` | **Switch.** Relay mode: every message goes verbatim to Gemini in one continuous conversation, until you switch back. Feels like changing the model. | `switch to neon high` … `switch back to claude` |

> Unofficial. Not affiliated with Google or Anthropic.

---

## Why

- You pay for both Claude and Google AI Pro, but you live in Claude Code.
- Claude Code's `/model` menu can't list Gemini, and routing Claude Code to Gemini through a proxy needs a **paid Gemini API key**.
- `agy` already runs Gemini on your **subscription**. These skills just let Claude drive it.

## How it works

```
you ──► Claude Code ──► skill ──► agy -p "<task>" --model gemini-4-neon-high ──► Gemini (your Google subscription)
                 ◄────────────── result (JSON: conversation_id, response) ◄──────┘
```

- **`neon`** runs one `agy -p` call in your project directory. Gemini can read, edit, and run commands, or you can make it read-only (`--mode plan`). Claude checks `git diff` before calling the task done.
- **`neon-switch`** keeps a Gemini `conversation_id` and resumes it with `agy -r <id>` on each turn, so Gemini remembers the whole thread. Every reply starts with a label such as **【Neon High】**. A footer line stores the state (model + conversation ID), so the switch survives context compaction.

## Requirements

- Claude Code
- A Google account on **AI Pro or Ultra** (Neon is not available on Free/Plus at time of writing)
- `agy` installed and signed in

## Install

**1. Install `agy`**

```powershell
# Windows (PowerShell)
irm https://antigravity.google/cli/install.ps1 | iex
```
```bash
# macOS / Linux
curl -fsSL https://antigravity.google/cli/install.sh | bash
```

**2. Sign in and check your models**

```bash
agy            # opens browser sign-in the first time; exit afterwards
agy models     # should list gemini-4-neon-*
```

**3. Add the skills**

```bash
git clone https://github.com/carsonchou/agy-neon-skill
cp -r agy-neon-skill/skills/* ~/.claude/skills/      # or $CLAUDE_CONFIG_DIR/skills/
```

If `agy` isn't on your `PATH`, set `AGY=/full/path/to/agy`.

**4. Start a new Claude Code session.** Skills load at session start.

## Usage

### `neon`: delegate one task

```
use neon to explain how auth works in this repo
neon xhigh: refactor utils/date.py, keep the public API, tests must pass
ask hydrogen for a quick fix to the failing test
/neon carbon review this diff, read-only
```

### `neon-switch`: change the main brain

```
switch to neon high          → 【Neon High】 …every message now goes to Gemini…
neon xhigh                   → same conversation, stronger model
switch back to claude        → 【Claude】 switched back
```

## Models

| Name | Model IDs | Levels |
|---|---|---|
| Neon (default) | `gemini-4-neon-<level>` | low, medium, high, xhigh |
| Carbon | `gemini-4-carbon-<level>` | low, medium, high |
| Hydrogen (fast) | `gemini-4-hydrogen-<level>` | low, medium, high, xhigh |
| Orchestrator | `gemini-pro-orchestrator-neon` | Neon plans, Hydrogen edits |

Model names change. `agy models` is the source of truth.

## Safety defaults

- **Subscription only.** The skills never set `GEMINI_API_KEY` and never fall back to the paid API. If you hit your quota, they tell you and stop.
- **No outward-facing actions.** Publishing, payments, production writes, and deleting data are never delegated or relayed.
- **Verify, don't trust.** In `neon`, Claude reviews `git diff` before it reports a task as done. In `neon-switch`, Gemini's answer is relayed verbatim with no edits, so you always know who said what.
- Write mode uses `--dangerously-skip-permissions`, so Gemini can edit files without asking. Use it in a git repo, or ask for read-only mode.

## Limits

- `/model` still won't show Gemini. `neon-switch` emulates the switch through Claude, which adds a few seconds per turn and a little Claude usage.
- Gemini's context inside `agy` may be smaller than through the API.
- `timeout` may be missing on macOS (use `gtimeout`, or drop it and rely on `agy --print-timeout`).

## License

MIT
