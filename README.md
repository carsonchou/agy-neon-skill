# agy-neon-skill

A Claude Code skill that lets Claude hand tasks to **Gemini 4 Neon / Carbon / Hydrogen** via Google's Antigravity CLI (`agy`), using your **Google AI Pro/Ultra subscription** — no Gemini API key, no per-token billing.

You keep working in Claude Code; say "use neon high to review foo.py" and Claude runs `agy -p` with the chosen model, then reports the result back.

## Skills
- `neon` — delegate one task to Gemini; Claude stays in charge.
- `neon-switch` — relay mode: say "switch to neon high" and every message goes to Gemini (one continuous conversation) until "switch back to claude".

## Install
1. Install `agy`: https://antigravity.google/cli (Windows: `irm https://antigravity.google/cli/install.ps1 | iex`; macOS/Linux: `curl -fsSL https://antigravity.google/cli/install.sh | bash`).
2. Run `agy` once and sign in with your Google account. Check with `agy models`.
3. Copy `skills/neon` and `skills/neon-switch` into your Claude Code skills folder (`~/.claude/skills/neon`, or `$CLAUDE_CONFIG_DIR/skills/neon`).
4. Start a new Claude Code session.

## Use
- `use neon to explain src/app.py`
- `/neon xhigh refactor the parser`
- `ask hydrogen for a quick fix`

## Notes
- Unofficial; not affiliated with Google or Anthropic.
- Claude remains the main agent — this is delegation, not replacing Claude Code's model.
- Model availability depends on your plan; Neon is not on Free/Plus at time of writing.

## License
MIT
