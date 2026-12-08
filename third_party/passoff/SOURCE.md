---
name: passoff
description: Write a brief one-paragraph prompt a fresh agent can paste to pick up exactly where this session left off. Use when the user types /passoff, or asks for a handoff, pass-off or "prompt for the next agent".
---

# Passoff

Write ONE paragraph, in a single blockquote, that a new agent with zero context can paste and act on. Output only the blockquote, plus at most one short line before it if something needs flagging. Do not write files, commit, or start a session unless asked.

## What the paragraph contains, in this order

1. **Read first:** the specific docs or files that define the task (briefs, roadmap entry, CLAUDE.md, standards docs). Name real paths.
2. **State of play:** what is built and where (key files, functions, migrations), and its status: tested, committed, deployed. Be exact about what is NOT done or NOT verified.
3. **The next task:** one concrete job, naming the spec or mockup to match, the shape of the work (for example pure view plus container), and what "done" means (states covered, checks run, measurements to hit, tests, docs updated).
4. **Guardrails:** repo rules that matter for this task (for example no Playwright, Dev view entries required) and standing limits: do not commit, push or deploy without the user's go.
5. **Not yours:** uncommitted changes in the checkout that belong to someone else or another session, so the next agent leaves them alone.

## Rules

- Derive everything from the actual session and `git status`; never invent files, results or test counts. Verify a path exists before naming it.
- Synthesize, don't narrate: no history of how you got here, no "as discussed".
- Imperative voice, plain words, no headings or bullets inside the paragraph. Aim for 120 to 200 words.
- If the user passes arguments (for example `/passoff slice 4 only`), scope the next task to that.
- If nothing is left to do, say so in one line instead of inventing a task.
