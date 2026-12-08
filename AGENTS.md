# AGENTS.md

Rules for any AI assistant or coding agent working on this project.
Sample project: AcmeApp (customer app) and ClientPortal (client login area).

## 1. Read order

1. This file.
2. `HANDOFF.md` if the task continues earlier work.
3. `GLOSSARY.md` only when a name or term is unclear.
4. `CHANGELOG.md` only when asked when or why something changed.

Do not read all files by default. Open the one file the task needs.

## 2. Facts

- The repo is the source of truth. Chat history is not.
- Never invent project facts, names, prices, dates or decisions.
- If a fact is missing, say so and ask. Do not fill the gap.
- If the repo and the user disagree, follow the user and record the change.

## 3. How to work

- Restate the task in one line before starting anything large.
- Make the smallest change that completes the task.
- Do not rename, move or delete files unless asked.
- Ask before anything that cannot be undone (delete, publish, send, deploy).
- Report what was done, what was not done, and what was not checked.

## 4. Writing style

- Plain words. Short sentences. No filler.
- Use the exact terms from `GLOSSARY.md`.
- Dates as YYYY-MM-DD.

## 5. Never store

- Passwords, keys, access codes or login details.
- Customer or personal data.
- Anything the owner marked private.

If such content appears in a task, keep it out of every file in this repo.

## 6. End of session ("wrap up")

Produce only the blocks that apply:

- `HANDOFF.md`: replace the "Now" and "Next" sections. 15 lines at most.
- `CHANGELOG.md`: one line per decision or shipped change, newest on top.
  Format: `YYYY-MM-DD | area | what changed | why (optional)`
- `GLOSSARY.md`: one line per new term, kept in A to Z order.

Agents with file access make these edits and commit them.
Chat assistants print the blocks for the owner to paste.

## 7. Size limits and archive triggers

Check line counts at wrap up: `wc -l AGENTS.md CLAUDE.md HANDOFF.md CHANGELOG.md`

| File | Limit | Action when passed |
|------|-------|--------------------|
| `AGENTS.md`, `CLAUDE.md` | 150 lines | Move detail to a separate doc, leave a one-line link |
| `HANDOFF.md` | 120 lines | Move done items to `archive/HANDOFF-YYYY-MM.md` |
| `CHANGELOG.md` | 500 lines | Move oldest entries to `archive/CHANGELOG-YYYY.md` |

When a limit is passed, say so and offer to archive. Archive oldest first.
Never delete history; move it. Target for this file is under 80 lines.

## 8. Commits

- One purpose per commit. Message format: `area: what changed`
- Memory updates go in their own commit: `memory: wrap up YYYY-MM-DD`

## 9. Project rules (edit these)

- AcmeApp and ClientPortal share one login. Do not add a second one.
- Customer-facing text is reviewed by the owner before it goes live.
- Test on a phone-sized screen before calling a page finished.
