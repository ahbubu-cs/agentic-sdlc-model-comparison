---
name: agentic-sdlc-comparison
description: >-
  Research and update the five-product agentic SDLC comparison (Claude Code,
  Antigravity/Google Antigravity, GitHub Copilot, Codex, Grok Build + best-in-class).
  Use when refreshing scores, adding stages, or re-running the comparison in a
  new session or with a different model.
---

# Agentic SDLC comparison skill

## When to use

- User asks to compare AI coding platforms for **agentic SDLC** automation
- User asks to **refresh**, **extend**, or **re-score** the comparison
- A new session must reproduce the same standards as prior work

## Before writing

1. Read and obey:
   - `docs/standards/agentic-sdlc-comparison-rubric.md` (scoring, column order, hard rules)
   - Existing deliverable `docs/agentic-sdlc-model-comparison.md` (update in place unless asked otherwise)
2. List tracked tasks if in a Project; report status to the coordinator when applicable.
3. Research with **current public docs** (official docs, product pages, first-party announcements). Prefer fetch of primary URLs over secondary blogs.

## Products & column order (fixed)

Write tables in this order:

1. Claude Code  
2. Antigravity (Google Antigravity — state assumption)  
3. GitHub Copilot (current agents only; Workspace is sunset)  
4. Codex  
5. Grok Build  
6. Best-in-class  

## Stages (fixed hierarchy)

Playbook-aligned (Review stays under Build):

Plan (Intent / intake; Architecture) → Design (Requirements / spec; UX; API/schema) → Build (Implementation plan; Implement; Refactor; Review) → Test (Unit; Integration; E2E) → Deploy (CI/CD; Release; Infra) → Maintain (Monitor; Incident; Debt/refactor).

## Output contract

1. **User-facing:** update `docs/agentic-sdlc-model-comparison.md` to include:
   - Methodology + research date + autonomy-meter legend
   - **One HTML score matrix** with parent-stage `rowspan`, child-stage column, then products
   - Each cell: linked **Ln** (`L0`…`L5`) + tools + one-line loop — **no** separate “Deep dive →” line
   - **Meter rule:** plain text level only (e.g. `L3`). **No SVG**, no `★`/`☆`, no `■`/`□`, no `N/5` as the visible meter.
   - **Deep dive** rows: Tools, Mechanic, Human role, **Why this level**, **Vs peers (one line)**, **Watch-outs**, Gap to full autonomy, Sources; targets are `<h5 id="d-…">`. Child intros include L5 bar + how to read the row.
   - Bidirectional anchors: matrix **Ln** → `d-…`; deep dive → `m-…` on matrix `<td>` (keep these; no separate link-index or viewer-compatibility fallback section)
   - Sources as prose/word links (e.g. `[Plan Mode](https://…)`), not raw URL dumps
   - Decision guide by priority (no authoritative overall average)
   - Short primary-sources prose list (entry points; detail lives in Deep dive)
2. **Internal:** append dated notes to `internal/agentic-sdlc-research-notes.md` with the source index and assumptions. Do not rewrite older dated sections.
3. **Do not open a PR** unless the user explicitly asks to put this in a git repo.

## Scoring discipline

- Rubric L0–L5 from `docs/standards/agentic-sdlc-comparison-rubric.md`
- Conservative; cite URLs; name tools + mechanic; always state Gap to full autonomy
- MCP / custom wiring does not equal a high built-in score
- Score **L5** only when docs describe unattended end-to-end completion for that stage
- **Two tracks:** Track A = coverage/autonomy (`docs/agentic-sdlc-model-comparison.md`). Track B = implement quality + $/time (`docs/agentic-sdlc-outcome-quality.md`). Never change Ln from CAI / Terminal-Bench / blog ranks. Cite harness + model + date on Track B.

## Refresh checklist

- [ ] Re-fetch official docs for each product (prefer vendor docs over blogs)  
- [ ] If refreshing Track B: re-fetch CAI + Terminal-Bench (note board version); update `docs/agentic-sdlc-outcome-quality.md`; do not touch Ln  

- [ ] Confirm Antigravity identity still = Google Antigravity  
- [ ] Confirm Copilot Workspace still sunset / not scored  
- [ ] Confirm Claude Ship surfaces (Code Review / PR Steward / Claude Approvals / `/ship`) still match docs  
- [ ] Update research / re-verification date  
- [ ] For **every** cell: confirm named tools still exist under current product names  
- [ ] Confirm mechanics match documented product behavior (do not invent loops)  
- [ ] Separate **product surfaces** from **methodology articles** (e.g. Anthropic SDLC playbook `intent.md` is methodology, not a Claude Code command)  
- [ ] Probe primary source URLs (HTTP 200) and replace dead links  
- [ ] Re-validate every score against Tools + Mechanic + Gap to full autonomy  
- [ ] Append what changed to `internal/` verification notes  
- [ ] Update decision guide if relative strengths change  
- [ ] Keep column order and stage hierarchy unchanged  
- [ ] Re-check all matrix↔deep-dive `m-`/`d-` pairs if structure changed (18 children × 6 = 108)  
- [ ] Keep Intent vs Requirements/spec vs Implementation plan distinct (playbook `intent` / `spec` / `plan`)  

## Prompt starter (paste into a new session)

```text
Follow skills/agentic-sdlc-comparison/SKILL.md and
docs/standards/agentic-sdlc-comparison-rubric.md.
Refresh docs/agentic-sdlc-model-comparison.md from latest public docs.
Keep column order: Claude Code | Antigravity | GitHub Copilot | Codex | Grok Build | Best-in-class.
One HTML score matrix with parent-stage rowspan. Meter = plain Ln only (L0–L5), no SVG/stars/squares.
Link deep dive on the Ln label (no “Deep dive →” line). Gap to full autonomy = prose only.
Every cell needs Level, Tools, Mechanic, Gap to full autonomy, and source URLs.
Anchors: m-… ↔ d-… exact cell both ways; no link-index / viewer-compatibility fallback.
Sources as prose links. No overall average as the decision metric; keep a priority-based decision guide.
Track B (outcome quality) lives in docs/agentic-sdlc-outcome-quality.md — never bump Ln from boards.
Write research notes under internal/. Do not open a PR unless I ask.
```
