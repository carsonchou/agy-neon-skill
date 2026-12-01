---
name: neon-switch
description: Switch the session's "main brain" between Claude and Gemini (Neon/Carbon/Hydrogen) via the agy CLI on a Google AI Pro/Ultra subscription. Use when the user says "switch to neon", "neon high", "切到 neon", "/neon-switch carbon", or "switch back to claude/opus", "切回 opus".
---

# Neon switch: relay mode

While switched ON, Claude acts as a transparent relay: every user message goes verbatim to Gemini, and Gemini's reply comes back verbatim. Gemini keeps one continuous conversation, and can read and edit files and run commands in the current project.

## Turn ON ("switch to neon [level]")
Model map: neon→gemini-4-neon-<level, default high>, carbon→gemini-4-carbon-<level>, hydrogen→gemini-4-hydrogen-<level>, orchestrator→gemini-pro-orchestrator-neon. Run `agy models` if unsure.
First turn (no conversation yet):
```bash
cd <project dir> && timeout 1800 "${AGY:-agy}" -p "<user message>" --model <model> --dangerously-skip-permissions --output-format json </dev/null
```
Read `conversation_id` and `response` from the JSON.

## While ON (every following user message)
```bash
cd <project dir> && timeout 1800 "${AGY:-agy}" -p "<user message, verbatim>" -r <conversation_id> --model <model> --dangerously-skip-permissions --output-format json </dev/null
```
Reply format, exactly:
```
【<Model label>】
<response, verbatim, no edits, no Claude commentary>

<sub>neon-switch: ON · model=<model> · conv=<conversation_id></sub>
```
The footer line is the state. Always print it, so the state survives context compaction. To recover state, read the latest footer.
- Do not answer for Gemini, summarize it, or add opinions. Only relay.
- If `status` is not SUCCESS, or the call times out or hits quota: show the error and stay ON. Do not silently answer as Claude.
- The user can change model mid-way ("neon xhigh"): keep the same conversation_id and use the new --model.

## Turn OFF ("switch back to claude/opus")
Reply `【Claude】switched back`, stop relaying, and stop printing the footer. Claude may read the Gemini conversation's results (e.g. via `git diff`) if the user asks.

## Safety
- Outward-facing or irreversible actions (publishing, payments, production writes, deleting data) are never relayed. Tell the user to switch back to Claude for those.
- Subscription only: never set GEMINI_API_KEY or use the paid API.
