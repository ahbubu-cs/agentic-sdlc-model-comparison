# Agentic SDLC comparison — scoring rubric & standards

Stable standards for re-running or extending the five-product agentic SDLC comparison. Any session or model must follow this file (and `skills/agentic-sdlc-comparison/SKILL.md`) so scores stay comparable.

## Products in scope (column order — do not change without updating all tables)

1. **Claude Code** (Anthropic)
2. **Antigravity** → public match: **Google Antigravity** (`antigravity.google`; Gemini / DeepMind-associated models). State this assumption if the name is ambiguous.
3. **GitHub Copilot** (current agents — app, CLI, IDE, cloud, review, Agent Merge, automations). **Do not** score sunset Copilot Workspace (TP ended 2025-05-30) as current.
4. **Codex** (OpenAI Codex CLI / App / Cloud / GitHub Action / PR review)
5. **Grok Build** (SpaceXAI terminal agent: TUI, headless `grok -p`, ACP, Plan mode, subagents, worktrees, skills/hooks/MCP, `AGENTS.md`. Do not score a custom MCP, Grok Bot, or a status-page title as a built-in stage product.)
6. **Best-in-class** (thought experiment: unlimited resources, no regulations — any vendor)

## SDLC row hierarchy (required)

Aligned with Anthropic’s [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) artifact chain (`intent.md` → `spec.md` → `plan.md` → code → PR), with **Review kept under Build** (not Deploy).

Parent stages, then children:

- **Plan** → Intent / intake; Architecture / tech selection
- **Design** → Requirements / spec; UX; API / schema
- **Build** → Implementation plan; Implement; Refactor; Review
- **Test** → Unit; Integration; End-to-end
- **Deploy** → CI/CD; Release; Infra
- **Maintain** → Monitor; Incident response; Debt / refactor

Notes:
- **Intent / intake** = capture what/why (`intent.md`-class); not codebase implementation planning.
- **Requirements / spec** = Design-stage `spec.md`-class (requirements + design decisions ready for engineering).
- **Implementation plan** = Build-stage plan mode / `plan.md` (files, order, tests) before edits.
- Playbook methodology artifacts are **not** product Tools unless the vendor ships a first-party command/UI.

Parent scores are **judgmental rollups**, not arithmetic averages of children.

## Score scale (L0–L5)

Visible meter is the **level label only** (`L0` … `L5`). Meanings map 1:1 to the former 0–5 rubric.

| Level | Meaning |
| --- | --- |
| **L0** | No built-in tool; human operates the stage fully |
| **L1** | Assistive text only; no reliable act/verify loop |
| **L2** | Partial automation; heavy human setup; thin/fragile coverage |
| **L3** | Meaningful HITL automation for common workflows; human still drives most decisions/gates |
| **L4** | Strong built-in agent loop (plan/act/verify); human typically reviews/approves rather than executes |
| **L5** | Fully autonomous built-in tooling with unattended completion as a **documented** product capability |

## Hard rules

1. **Evidence:** Base claims on latest **public** official docs / product pages / first-party announcements. Cite URLs. On refresh, re-fetch and HTTP-check primary links.
2. **Conservative:** If docs are unclear, preview-only, or marketing-only → score lower and say so. Do **not** invent features.
3. **Built-in preferred:** Count first-party product surfaces and official CI actions / first-party MCP plugins. Do **not** inflate scores for “could do it with generic chat + custom MCP.”
4. **Product vs methodology:** Methodology articles (e.g. Anthropic AI-native SDLC playbook `intent.md`/`spec.md`/`plan.md`) may be cited under Mechanic/Sources as optional patterns. Do **not** list them as product **Tools** unless the product docs expose them as a first-party command/UI.
5. **Gap to full autonomy:** Every scored cell must state what is missing for **L5** — prose only, no level meter on that row.
6. **Tools + mechanic:** Every cell must name the **tool(s)** and the **mechanic** (how the loop works: trigger → act → verify → handoff). Tool names must match current vendor docs.
7. **No authoritative overall average:** Do not treat an equal-weight mean as the decision metric. Provide a priority-based decision guide. Optional illustrative averages must be labeled non-authoritative.
8. **Best-in-class column:** Name concrete industry tools and score them with the same rubric; still conservative.
9. **Output paths:** User-facing deliverable → `docs/agentic-sdlc-model-comparison.md`. Working notes → `internal/`. Do not invent features to fill gaps.
10. **Verification notes:** After a full Tools/Mechanic re-verify, append dated findings (what was stale, what changed, confidence) under `internal/`.
11. **Two tracks:** **Track A** = stage coverage / autonomy (**L0–L5** in `docs/agentic-sdlc-model-comparison.md`). **Track B** = implement outcome quality + $/time in `docs/agentic-sdlc-outcome-quality.md`. Track B cites **primary boards only** (Artificial Analysis CAI, Terminal-Bench, optional Scale SWE-Bench Pro / Epoch Verified / Vals). Do **not** use vendor “best agents ranked” blogs as Track B evidence. **Never** change Ln because a quality board moved. Always cite **harness + model + date**.

## Required cell content

### Score matrix layout

- **One** HTML `<table>` (not six separate markdown tables).
- Column 1: parent SDLC stage (`Plan` … `Maintain`) with **`rowspan`** across that stage’s child rows.
- Column 2: child stage.
- Then product columns in fixed order: Claude Code | Antigravity | GitHub Copilot | Codex | Grok Build | Best-in-class.

### Score matrix cell content

For each product × child-stage cell, include **all** of:

- **Autonomy level** — show plain-text **`Ln`** only (`L0`…`L5`), linked to the deep dive, e.g. `<a href="#d-…"><strong>L3</strong></a>`.
  - **Do not use SVG** for meters (Project Library / many MD sanitizers strip SVG).
  - Do not use `★`/`☆`, `■`/`□`, `●`/`○`, or `N/5` as the visible meter.
- **Tools** — short named features
- **Loop** — one-line mechanic
- **Deep-dive link** — embed on the **Ln** label (no separate “Deep dive →” line)

### Deep dive (per product × sub-stage)

Required rows (understanding-first; no invented features):

| Row | Purpose |
| --- | --- |
| **Tools** | Named first-party surfaces |
| **Mechanic** | Numbered trigger → act → verify → handoff (3–5 steps when possible) |
| **Human role** | What the human still must do |
| **Why this level** | 1–2 sentences tying evidence to L0–L5 |
| **Vs peers (one line)** | Stronger/weaker on *this* child stage and why |
| **Watch-outs** | Beta/plan gates, methodology vs product, env limits |
| **Gap to full autonomy** | What L5 would require (prose only — no level meter) |
| **Sources** | Prose/word links |

Child-stage intros (before product `<h5>` blocks) should include: what “good” looks like at L5, playbook mapping when relevant, and **How to read this row** (one sentence on the decision the scores support).

Do **not** put Why/Vs/Watch-outs in the score matrix (matrix stays Ln + Tools + Loop).

Bidirectional links with stable unique IDs (no spaces):

- Matrix cell: `id="m-{stage}-{child}-{product}"` on the `<td>` (e.g. `m-build-plan-grok`, `m-plan-intent-claude`)
- Deep dive: `<h5 id="d-{stage}-{child}-{product}">` (heading targets scroll more reliably than empty anchors)
- Forward: matrix **Ln** → `#d-…` · Back: deep dive → `#m-…` (**exact cell**, not `#score-matrix`)
- Do **not** add a separate markdown link index or “viewer compatibility / if links don’t work” fallback section
- Prefer prose/word links in Sources (e.g. `[Plan Mode](https://…)`) over raw URL dumps or dense clickable link lists

## Research date

Stamp `Research date: YYYY-MM-DD` at the top of the deliverable on every refresh.
