# git-brain

One Git repo that works as a shared memory for every AI assistant you use:
Claude, ChatGPT, Gemini, Grok, and command-line coding agents.

You stop re-explaining your project in every new chat. The assistants stop
guessing. And you do not pay (in speed, limits or money) for loading a huge
memory file into every conversation.

> All names in this template (`AcmeApp`, `ClientPortal`, `Sam Sample`) are
> made up. Replace them with your own.

---

## The problem this solves

- Each assistant has its own memory, and none of them share it.
- Built-in memories are hard to inspect, edit or move.
- Pasting one giant "about my project" document into every chat is slow and
  wasteful, and the assistant still misses the important line.

## The idea: three layers, smallest first

| Layer | File | Size | When the assistant sees it |
|-------|------|------|----------------------------|
| 1. Pointer card | `POINTER-CARD.md` | 12 lines | Every chat (pasted once into the assistant's settings) |
| 2. Rules | `AGENTS.md` (+ `CLAUDE.md`) | under 80 lines | At the start of real work |
| 3. Reference | `GLOSSARY.md`, `HANDOFF.md`, `CHANGELOG.md` | grows over time | Only when the task needs that one file |

**Layer 1** tells the assistant that a memory repo exists and what is in it.
**Layer 2** tells it how to behave. **Layer 3** holds the facts, and is opened
one file at a time, on demand.

Because only 12 lines travel with every chat, the cost stays low no matter how
big your project history becomes.

## What each file is for

| File | Plain meaning |
|------|---------------|
| `POINTER-CARD.md` | The short note you paste into each assistant's settings |
| `AGENTS.md` | House rules every assistant follows |
| `CLAUDE.md` | One line that points Claude Code at `AGENTS.md` |
| `GLOSSARY.md` | Your project's names and terms, one line each |
| `HANDOFF.md` | Where things stand right now, and what is next |
| `CHANGELOG.md` | Dated list of decisions and changes |
| `archive/` | Where old lines go when a file gets too long |

---

## Setup (about 15 minutes)

1. **Make your own copy.** On GitHub, use "Use this template" (or download the
   files and create a new repo). Name it anything, for example `acme-brain`.
   Private is fine and is the safer default.
2. **Edit the three reference files.** Replace the sample lines in
   `GLOSSARY.md`, `HANDOFF.md` and `CHANGELOG.md` with your own. Five true
   lines beat fifty vague ones.
3. **Edit `AGENTS.md`.** Keep the rules you agree with, delete the rest.
4. **Edit `POINTER-CARD.md`.** Put in your repo address and project names.
   Keep it to 12 lines.
5. **Paste the card into each assistant** (steps below).

Never put passwords, keys, customer data or anything private in this repo.
It is a memory of *how the project works*, not a vault.

---

## Paste the pointer card into your assistant

Menu names change often. If a label below has moved, look for the setting
described in brackets.

### ChatGPT (web or app)

1. Go to **Settings → Personalization → Custom Instructions**, and turn on
   **Enable customization**. On mobile: **Settings → Customize ChatGPT**.
2. Paste the 12 lines from `POINTER-CARD.md` and save.
3. Better still: create a **Project**, paste the card into the project's
   instructions, and upload `AGENTS.md` and `GLOSSARY.md` as project files.

### Claude (web or app)

1. Click your **initials** (bottom-left) → **Settings** → **Your Claude**
   (or **General**) → **Instructions for Claude**. On mobile: **Initials →
   Settings → Instructions**. Paste the card there.
2. Better still: create a **Project**, paste the card into the project
   instructions, and add `AGENTS.md` and `GLOSSARY.md` to project knowledge.
3. If you have connected GitHub, you can add files straight from the repo
   instead of uploading them.

### Gemini (web or app)

1. Go to **Settings & help → Personal Intelligence → Instructions for
   Gemini** (or open `gemini.google.com/saved-info`). On mobile: **Menu →
   Profile picture → Personal Intelligence → Instructions for Gemini**.
   Paste the card there.
2. Or create a **Gem** (a custom Gemini), paste the card as its instructions,
   and attach `AGENTS.md` and `GLOSSARY.md` as its files.

### Grok (web or app)

1. Go to **Settings → Customize Grok**, turn on customization, then choose
   **Custom → Custom Instructions**. Paste the card there.
2. Or create a **Project** (workspace), paste the card as its instructions,
   and attach `AGENTS.md` and `GLOSSARY.md`.

### Command-line coding agents

Agents that run inside a folder on your computer can read the repo directly.

1. Clone your brain repo, or copy `AGENTS.md` and `CLAUDE.md` into the root of
   the code project you work in.
2. Most coding agents read `AGENTS.md` automatically. Claude Code reads
   `CLAUDE.md`, which simply points to `AGENTS.md`, so you maintain one file.
3. No pointer card is needed here. The agent opens `HANDOFF.md`, `GLOSSARY.md`
   and `CHANGELOG.md` itself when a task calls for them.

---

## Daily use

**Starting a chat.** Just start. The card is already there. If the task
continues earlier work, the assistant will ask for `HANDOFF.md`. Paste it, or
let it read the repo if it can.

**During a chat.** If the assistant does not know a term, it asks for
`GLOSSARY.md` instead of guessing.

**Ending a chat.** Say "wrap up". The assistant gives you up to three short
blocks:

- a new `HANDOFF.md` section (what is done, what is next)
- one or more `CHANGELOG.md` lines
- any new `GLOSSARY.md` lines

Paste them into the files and commit. Coding agents can make the edits for
you. That commit is the memory. Every other assistant now sees the same truth.

**One rule to remember:** the repo is the source of truth, not any single
chat. If an assistant and the repo disagree, the repo wins.

---

## Keeping it small (archive triggers)

Long files cost more and get read less carefully. Each file has a line limit.
When a file passes its limit, move the oldest lines to `archive/`.

| File | Limit | What to do when it is passed |
|------|-------|------------------------------|
| `AGENTS.md` / `CLAUDE.md` | 150 lines | Move detail into a separate doc and link to it |
| `HANDOFF.md` | 120 lines | Move finished items to `archive/HANDOFF-YYYY-MM.md` |
| `CHANGELOG.md` | 500 lines | Move the oldest entries to `archive/CHANGELOG-YYYY.md` |

Check the counts any time:

```
wc -l AGENTS.md CLAUDE.md HANDOFF.md CHANGELOG.md
```

The rules in `AGENTS.md` tell coding agents to check these limits and to
offer the archive step themselves.

---

## Common questions

**Can a web chat read my repo by itself?** Only if that assistant has a
GitHub connection and you have switched it on. Otherwise you paste or upload
the one file it asks for. That is by design: one file, not everything.

**Should the repo be public?** Keep it private unless you are sure nothing in
it is sensitive.

**Why not one big file?** Because it is loaded every time, whether needed or
not. Three layers mean the common case costs 12 lines.

**Can a team use this?** Yes. Everyone pastes the same card, and changes go
through normal Git review.

## Licence

MIT. See `LICENSE`.
