# client-update-ar — Claude Code skill

A skill for drafting honest, jargon-free Arabic status updates to non-technical clients — the kind of message you send when a fix or feature lands on staging/production and the person reading it runs the business, not the codebase.

```bash
npx skills add Observerstudio/client-update-ar
```

## Why

Most AI-drafted client updates default to a polished, vague summary ("we fixed a bug in the reporting screen"). That reads as reassuring right up until the client notices it explains nothing. This skill pushes the opposite way: explain the real mechanism in the client's own plain-language vocabulary, ground it in a concrete example, and say plainly what the fix does and does not cover.

## What it enforces

- **Staging vs. production, always stated explicitly** — never let the client guess where something actually lives.
- **A concrete example before an abstraction** — a real record ID and what was wrong with it, not "some requests showed incorrect data."
- **The one sentence that matters most**: whether this was a *display* bug (the data was always correct, only what was shown was wrong) or a *data* bug (an actual number was wrong). Conflating these erodes trust fast.
- **An explicit "important note"** on scope and limitations — what the fix does *not* do, so the client isn't left assuming more was covered than actually was.
- **No leaking implementation vocabulary** — translate technical concepts into the domain nouns the client already uses.

## Usage

Invoke it with a summary of what was fixed/built, the root cause, and any relevant file/PR context. It drafts the message; you review before sending — the skill's own last instruction is to check every claim in the draft against what was actually verified, not what would sound complete.

## License

MIT
