# Token-Saver

A drop-in instruction file that makes Claude (and other LLMs) answer with **far fewer tokens** — no filler, no recaps, no unrequested extras, code as diffs only.

Stretch your usage limits further, get answers faster, and cut API costs.

---

## What it does

| Without Token-Saver | With Token-Saver |
|---|---|
| "Great question! Let me explain..." | Answer on the first line |
| Whole file rewritten for a 1-line fix | Only the changed lines / diff |
| 3 alternatives + caveats + summary | One best answer |
| Re-reads files, retries blindly | Minimal, batched tool calls |

### Key rules
- **Zero filler** – no greetings, preamble, recaps, or "let me know if..."
- **Length budget** – ~5 lines / ~80 words by default
- **Code-only changes** – diffs or changed functions, no unrequested tests or comments
- **Efficient tool use** – search before reading, parallel calls, no re-reads
- **One question** when the request is ambiguous, instead of a long guess
- **Silent self-check** before every reply to cut extra words

## Installation

### Claude Code
Copy the rules into your project's `CLAUDE.md` (loaded automatically every session):

```bash
curl -s https://raw.githubusercontent.com/BenyVK/Token-Saver/main/token-saver.md >> CLAUDE.md
```

For all projects, append to `~/.claude/CLAUDE.md` instead.

### Claude.ai (web / desktop / mobile)
- **Everywhere:** Settings → Profile → personal preferences → paste the contents of `token-saver.md`.
- **One project:** open a Project → Project instructions → paste it.

### Other LLMs (ChatGPT, Gemini, etc.)
Paste `token-saver.md` into custom instructions or the system prompt.

## Shortcuts

Add these to your message:

| Shortcut | Effect |
|---|---|
| `+` | Expand the previous answer |
| `?` | Explain only the last point (1–2 lines) |
| `code` | Code only, zero prose |
| `diff` | Changes as a diff only |
| `y/n` | Yes or No only |
| `tl;dr` | One-line answer |
| `full` | Ignore the rules for this reply |

## Limit / handoff
On a usage-limit message, or when the user sends `handoff`: stop at a safe point, then reply with:
Progress: X% | Done: ... | Remaining: ... | Resume: <time from limit message, or "unknown">
Then output a block the user can paste into a new chat:
[HANDOFF]
Project / Progress % / Goal / Done / Remaining / Files / Decisions / Open issues / Exact next step / Resume time
[/HANDOFF]

## Tips for maximum savings

The prompt cuts output tokens, but **conversation length matters more**: every message re-processes the whole chat history.

1. **New chat per topic.** Message 20 of a long chat can cost many times more than message 1.
2. **Summarize and restart.** Ask for a 5-line summary, paste it into a fresh chat.
3. **One complete message** beats many small follow-ups.
4. **Send only the relevant part** of large files or PDFs.
5. **Turn off web search and tools** when you don't need them.
6. **Write in English** when possible — it usually uses fewer tokens than other languages.
7. In Claude Code, use `/compact` or `/clear` regularly.

## Limitations

- This does **not** change your plan's usage limits — it helps you get more out of them. It won't make a Free plan equal to Pro.
- The instructions themselves cost a few hundred tokens per message. Remove sections you don't need to keep it lean.
- Very short answers can hide nuance. Use `+` or `full` when you need depth.

## Contributing

Issues and pull requests with better rules or measured token savings are welcome.
