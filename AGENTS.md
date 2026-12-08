# Rules for AI tools working on this project

These are the Hum(a)in rules (https://nicolaspalazzo.com), level 2: the project is public and other people install it.
Any AI tool (Claude, Codex, Cursor or another) reads this file before working here.

```
Hum(a)in rules for this project (risk level: 2, shared)
Approved tools: the Claude Code mod host (`claude-code` and `claude-code/testing` imports); claude plugin validate and claude plugin test (scripts/check.sh); Python 3 (scripts/check_repo.py); pre-commit with gitleaks; GitHub Actions actions/checkout and actions/setup-python (anything else, ask me first)
Skills I want to learn: to be filled in by Nicolas

1. Only use tools from the approved list. If you need something else, explain why in plain words and wait for my answer.
2. Keep the code simple and readable, even if a clever version would be shorter.
3. Explain important choices without jargon and tell me what the alternatives were.
4. Keep the README and the decision log (DECISIONS.md) up to date with every change.
5. Keep everything in plain, standard files that another AI tool or a developer could open. Nothing that only works inside this tool.
6. If a feature uses AI while running, build a fallback that still works when AI is off.
7. List every outside service, account and key the project needs (SERVICES.md).
8. At the end of each session, write three lines on what a new person would need to know to take over.
9. If I ask for something that breaks these rules, tell me before you do it.
10. When I start a new task that matches or is tied to a skill on my learning list, ask if I want to learn it or delegate it.
11. Never use my own accounts or keys. Ask me before any action that can't be undone.
```

## Every change

- Work on a `feat/…` or `fix/…` branch. Never edit `main`.
- A bug fix comes with a test that failed before the fix.
- Bump the mod's version and add a CHANGELOG line in the same pull request.
- Run `python3 scripts/check_repo.py` and `scripts/check.sh` before saying done.
- Say "seen in the host" only with a screenshot; otherwise write "not seen".

Approved tools listed by Claude from the repository on 8 December 2026; not yet approved by the owner.
