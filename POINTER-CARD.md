# Pointer card

Copy the 12 lines inside the box below into your assistant's custom
instructions (see `README.md` for where that setting lives). Change the repo
address, project names and owner name first. Keep it at 12 lines.

```
MEMORY: My project memory is a Git repo: github.com/your-username/acme-brain
1. Projects: AcmeApp (customer app) and ClientPortal (client login area). Owner: Sam Sample.
2. Never guess project facts. If a name or term is unknown, ask me for GLOSSARY.md.
3. Rules are in AGENTS.md. Read it if you can open the repo. If not, ask me to paste it.
4. Current status is in HANDOFF.md. Ask for it before continuing earlier work.
5. History is in CHANGELOG.md. Ask for it only when I ask when or why something changed.
6. Do not load every file. Open only the one file the task needs.
7. When I say "wrap up", give me a HANDOFF.md update block (15 lines at most).
8. For each decision or shipped change, give me one CHANGELOG.md line: date | area | change.
9. For each new name, short form or term, give me one GLOSSARY.md line.
10. I paste those blocks into the repo. The repo, not this chat, is the source of truth.
11. If this card and the repo disagree, the repo wins. Tell me about the conflict.
```

## Notes

- The card is a signpost, not the memory. Do not add project detail to it.
- If you add a line, remove a line.
- Use the same card in every assistant so they all behave the same way.
