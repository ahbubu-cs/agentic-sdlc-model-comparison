# Project preferences

## Agentic SDLC comparison

When working on the AI coding platform comparison:

1. Follow `skills/agentic-sdlc-comparison/SKILL.md`.
2. Obey `docs/standards/agentic-sdlc-comparison-rubric.md` (column order, rubric, hard rules).
3. Update `docs/agentic-sdlc-model-comparison.md` in place; put working notes in `internal/`. The exec brief (`docs/agentic-sdlc-exec-brief.md` + `.html`) is a **derived narrative**—keep markdown and HTML aligned when scores/decision guide change; the technical comparison remains authoritative for levels. Keep **Track A** (coverage/autonomy Ln) separate from **Track B** (`docs/agentic-sdlc-outcome-quality.md` — quality/$/time); never bump Ln from board ranks.
4. Matrix cells: **Ln**, **Tools**, **Loop**. Deep dives: Tools, Mechanic, Human role, **Why this level**, **Vs peers**, **Watch-outs**, Gap to full autonomy, Sources.
5. Autonomy levels: plain **`L0`…`L5`** only (no stars/squares/`N/5`/SVG); score matrix stays one table with parent stages rowspan’d; deep-dive link embeds on **Ln**; Gaps rows are prose only (**Gap to full autonomy**). (Updated 2026-11-25)
6. Stage hierarchy (playbook-aligned): Plan (Intent / intake; Architecture) → Design (Requirements / spec; UX; API) → Build (Implementation plan; Implement; Refactor; Review) → Test → Deploy → Maintain. Review stays under Build. Keep Intent ≠ Spec ≠ Implementation plan distinct.
7. Do not use an equal-weight overall average as the decision metric; keep a priority-based decision guide.
8. Do not invent features. Prefer official public docs.
9. Do not open a PR unless the user explicitly asks to put store docs into a git repository.
10. Column 5 is **Grok Build** (swapped from Cursor on 2026-12-01). Cursor public docs may still exist; they are out of this column.
