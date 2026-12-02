# AI model comparison for Agentic SDLC

Project store for comparing coding-agent platforms on **built-in support for a fully automated agentic SDLC**.

## Start here

| Path | Purpose |
| --- | --- |
| [`docs/agentic-sdlc-exec-brief.html`](docs/agentic-sdlc-exec-brief.html) | **Exec brief (presentable)** — open in a browser for leadership review |
| [`docs/agentic-sdlc-exec-brief.md`](docs/agentic-sdlc-exec-brief.md) | **Exec brief (markdown)** — same content; edit here, keep HTML in sync |
| [`docs/agentic-sdlc-exec-brief-mail.md`](docs/agentic-sdlc-exec-brief-mail.md) | **Mail transport** — plain MD that usually survives content inspection + **Part B recipe** to regenerate the HTML on the other machine |
| [`docs/agentic-sdlc-exec-brief.docx`](docs/agentic-sdlc-exec-brief.docx) / [`.pdf`](docs/agentic-sdlc-exec-brief.pdf) | **Office exports** — alternate if even mail MD is blocked; or use SharePoint |
| [`docs/agentic-sdlc-model-comparison.md`](docs/agentic-sdlc-model-comparison.md) | **Track A** — stage coverage / autonomy (L0–L5), tools, deep dives, decision guide (authoritative for levels) |
| [`docs/agentic-sdlc-outcome-quality.md`](docs/agentic-sdlc-outcome-quality.md) | **Track B** — implement outcome quality + $/time (CAI, Terminal-Bench); does not change Ln |
| [`docs/standards/agentic-sdlc-comparison-rubric.md`](docs/standards/agentic-sdlc-comparison-rubric.md) | **Standards** — rubric, column order, hard rules (must follow on refresh) |
| [`skills/agentic-sdlc-comparison/SKILL.md`](skills/agentic-sdlc-comparison/SKILL.md) | **Skill** — instructions for any agent/session re-running the comparison |
| [`internal/agentic-sdlc-research-notes.md`](internal/agentic-sdlc-research-notes.md) | Working research notes / source index (not user-facing) |

## Products compared (fixed column order)

1. Claude Code (Anthropic)  
2. Antigravity → **Google Antigravity** (stated assumption)  
3. GitHub Copilot (current agents; Workspace sunset)  
4. Codex (OpenAI)  
5. Grok Build  
6. Best-in-class (thought experiment)

## Re-run in another session or model

1. Open this Project / store.  
2. Point the agent at `skills/agentic-sdlc-comparison/SKILL.md` (or paste the prompt starter inside that skill).  
3. Require obedience to `docs/standards/agentic-sdlc-comparison-rubric.md`.  
4. Update `docs/agentic-sdlc-model-comparison.md` in place; put notes in `internal/`.  
5. Do **not** invent features; cite official docs; keep Tools + Mechanic + Gap to full autonomy on every cell.

## Storage note

These files live in this project folder. Do not open a pull request unless asked.
