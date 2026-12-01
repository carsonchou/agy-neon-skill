---
name: neon
description: Delegate a task to Gemini 4 Neon (or Carbon / Hydrogen) through the Google Antigravity CLI (agy), billed to your Google AI Pro/Ultra subscription instead of a pay-per-token API. Use when the user says "use neon/gemini/carbon/hydrogen to ...", "ask gemini", "neon high ...", or wants a second opinion. Args may carry model and effort, e.g. `/neon high refactor x.py`.
---

# Neon: call Gemini from inside Claude Code

Requires `agy` (Google Antigravity CLI) installed and logged in with a Google account on AI Pro or Ultra. Set `AGY` below to your binary path if `agy` is not on PATH.

## Pick a model (like Claude Code's /model)
| User says | --model |
|---|---|
| neon / gemini (default) | gemini-4-neon-medium |
| neon low/high/xhigh | gemini-4-neon-<level> |
| carbon [level] | gemini-4-carbon-<low/medium/high> |
| hydrogen / fast | gemini-4-hydrogen-<level> (default medium) |
| orchestrator / plan+edit | gemini-pro-orchestrator-neon |

Model names change: run `agy models` when unsure.

## Run
```bash
cd <project dir> && timeout 1800 "${AGY:-agy}" -p "<task>" --model <model> --dangerously-skip-permissions </dev/null 2>&1
```
- Q&A / review only, no file edits: drop `--dangerously-skip-permissions`, add `--mode plan`.
- Long tasks: run in background.
- The prompt must be self-contained: Gemini cannot see this conversation. Give file paths, the goal, and acceptance criteria.

## Rules
- Start the report with "Produced by Gemini <model>" and quote its answer verbatim; put Claude's own judgment in a separate paragraph.
- Files it changed only count after reviewing `git diff`; never trust its own "done".
- Do not delegate irreversible or outward-facing actions (publishing, payments, production writes).
- Subscription only: do not set GEMINI_API_KEY or switch to the paid API. If quota runs out, report to the user instead.
