# Agent Working Instructions

## Mandatory Context Rule

Before making code changes:
1. Read `docs/CODE_EVOLUTION.tex`.
2. Understand the current architecture, previous changes, and open issues.

After making code changes:
1. Update `docs/CODE_EVOLUTION.tex`.
2. Add a concise entry under `\section{Evolution Log}`.
3. Mention:
   - Date
   - Agent/tool used
   - Files changed
   - What changed
   - Why it changed
   - Any new assumptions
   - Tests run
   - Remaining TODOs

Do not finish a task without updating `docs/CODE_EVOLUTION.tex`.

## Code Change Discipline

- Keep changes minimal and traceable.
- Do not silently rewrite large files.
- Prefer small commits.
- Explain architectural changes clearly.
- If behavior changes, update the evolution log.
