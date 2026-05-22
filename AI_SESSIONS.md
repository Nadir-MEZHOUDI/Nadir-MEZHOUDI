# AI Sessions Log

Each AI agent appends one entry at the end of its session. Never edit a previous entry.

## Entry format

```
### YYYY-MM-DD — {Tool} ({Model})

**What was done**
- up to 5 bullet points

**What wasn't completed**
- up to 3 bullet points (omit section if everything was completed)

**Modified files**
- list from `git diff --name-only HEAD`
```

Rules:
- Write in English regardless of the session language.
- Add a `## Month YYYY` header when the month changes.
- Keep bullets tight — one line each.

---

## May 2026

### 2026-05-22 — OpenCode (glm-5.1)

**What was done**
- Added SmartPharm Platform and HHAscenseurs projects to Featured Projects in README.md with live URLs
- Created AGENTS.md with project type, conventions, and session logging instructions
- Set up AI_SESSIONS.md with session logging format

**Modified files**
- README.md
- AGENTS.md
- AI_SESSIONS.md