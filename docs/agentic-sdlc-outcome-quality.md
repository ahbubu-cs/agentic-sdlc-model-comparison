# Agentic SDLC — outcome quality (Track B)

Companion to the **autonomy / stage-coverage** matrix in [`agentic-sdlc-model-comparison.md`](agentic-sdlc-model-comparison.md) (**Track A**).

| Track | Question | Authoritative artifact |
| --- | --- | --- |
| **A — Coverage / autonomy** | Does a first-party surface exist for this SDLC stage, and how hands-off is the documented loop? | [`agentic-sdlc-model-comparison.md`](agentic-sdlc-model-comparison.md) (**L0–L5**) |
| **B — Outcome quality** | How well does a **harness + model** finish implement-class work, at what **$/task** and **wall-clock**? | **This file** |

**Hard rule:** Track B numbers **never** change Track A **Ln** scores. A product can be **L4 Implement** and still lose a bake-off on quality or cost.

---

## Scope

- **In scope:** Implement / agent-loop effectiveness (repo tasks, terminal tasks), plus cost and time where boards publish them.
- **Out of scope for public boards today:** Review precision, Release / CD quality, Monitor false-alarm rates, Intent/PRD quality — those need **org bake-offs**.
- **Unit of analysis:** Always cite **harness + model + as-of date**. Do not treat “Grok Build” or “Copilot” as a single score when the backend model changes.
- **No vendor ranking blogs** as Track B sources (product marketing or affiliate-style “best of” posts). Prefer boards that publish methodology + reproducible harness labels.

---

## Official / primary ranking sources

Use these in order. Prefer the **board’s own page** over third-party mirrors.

### Tier 1 — agent / harness + model (best fit for product comparison)

| Source | What it ranks | Why use it | Caveats |
| --- | --- | --- | --- |
| **[Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents)** (CAI) | Harness + model composites; often includes **$/task** and time | Independent composite across SE + terminal + Q&A components; designed for coding *agents* | Version the index (e.g. v2.1); scores not comparable across major index versions; read per-eval breakdowns |
| **[Terminal-Bench](https://www.tbench.ai/)** (Stanford / Harbor / Laude) | Terminal agent resolution rate (+ cost/tokens on mirror boards) | Official agent-task board used across labs; harness column is explicit | **Do not compare across major versions** (4.0 ≠ 4.1); mirrors (e.g. [Snorkel](https://snorkel.ai/leaderboard/terminal-bench/)) must match the same version |
| **[Vals AI coding benches](https://www.vals.ai/benchmarks)** | Independent re-runs (SWE-bench Verified historically; Terminal-Bench older versions; Vibe Code; Code Migration) | Same lab, published harness + cost/time | Check whether a bench is **archived/superseded** (e.g. Verified / TB 2.1 no longer updated for new models) |

CAI v2.1 components (per Artificial Analysis methodology): FrontierCode-AA 2.0 (Cognition tasks, AA-run), Terminal-Bench 4.1, SWE-Atlas-QnA-AA (Scale tasks, AA grading). Equal-weight average of those three.

### Tier 2 — model-centric repo fix (still useful; harness must match)

| Source | What it ranks | Why use it | Caveats |
| --- | --- | --- | --- |
| **[SWE-bench](https://www.swebench.com/)** (incl. Verified) | Issue → patch that passes tests | Canonical academic lineage | Verified is widely treated as **saturated / contamination-sensitive**; Epoch rates Verified **Flawed** |
| **[Epoch AI — SWE-bench Verified](https://epoch.ai/benchmarks/swe-bench-verified)** | Independent Verified runs + review | Transparent scaffold notes | Same Verified limitations; Epoch verdict: Flawed |
| **[Scale — SWE-Bench Pro](https://labs.scale.com/leaderboard/swe_bench_pro)** (+ [Pro V2 notes](https://labs.scale.com/blog/swe-bench-pro-v2)) | Harder / contamination-resistant repo tasks; public vs private splits | Better discrimination when Verified ceilings | Epoch also rates original Pro **Flawed** (task defects); prefer Pro V2 / private set when available; note network-locked protocol |

### Tier 3 — supporting / optional

| Source | Use for |
| --- | --- |
| **[LiveCodeBench](https://livecodebench.github.io/)** | Fresh contest-style coding; **not** multi-file engineering |
| **[WebDev Arena](https://arena.ai/)** (LMSYS-style votes) | Preference on generated web apps; not correctness |
| **Vendor system cards / launch posts** | Self-reported numbers only — label as vendor; never sole Track B evidence |
| **Peer-reviewed / observational PR studies** | Post-merge quality (reverts, smells) — complementary to boards |

### Not Track B sources

- Affiliate or agency “best coding agents ranked” articles  
- Unreproducible first-hand blog ordinals without board IDs  
- Mixing harnesses without labeling them (Claude Code vs mini-swe-agent vs OpenHands are different rows)

---

## Snapshot discipline

On each Track B refresh:

1. Re-fetch **CAI** and **Terminal-Bench** (note **board version** and date). Optionally pull Scale Pro / Epoch Verified if Implement discrimination needs a second axis.
2. Fill the Implement quality table — one row per **harness + model**, not per product brand alone.
3. Stamp **Research date** here and append findings in [`internal/agentic-sdlc-research-notes.md`](../internal/agentic-sdlc-research-notes.md).
4. Do **not** edit Track A Ln cells because a board moved.

### Implement quality — CAI v2.1 snapshot (our five products)

**Source:** [Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents) **v2.1** (equal weight of FrontierCode-AA 2.0, Terminal-Bench 4.1, SWE-Atlas-QnA-AA).  
**Fetched via:** AA agent pages + comparison tables (2026-11-30). **Re-checked 2026-12-01** for the five harness headlines and the new Grok Build page. AA median index ≈ **40**.  
**Cost** = pay-per-token API cost per task (not subscription). **Time** = agent wall time.  
**Does not change Track A Ln.**

#### Best AA-reported config per harness

| Harness | Model (effort) | CAI v2.1 | FC-AA 2.0 | TB 4.1 | QnA-AA | Cost / task | Time / task | Tokens / task | AA page |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |
| **Antigravity CLI** | Gemini 4 Neon (xhigh) | **59** | 43 | 65 | 68 | $6.86 | 30.5m | 13.8M | [antigravity-cli](https://artificialanalysis.ai/agents/coding-agents/antigravity-cli) |
| **Claude Code** | Claude Fable 5.2 (xhigh, default fallback) | **58** | 49 | 64 | 62 | $15.47 | 53.3m | 9.75M | [claude-code](https://artificialanalysis.ai/agents/coding-agents/claude-code) |
| **Codex** | GPT-6.2 Astra (max) | **53** | 42 | 64 | 55 | $5.12 | 25.1m | 4.67M | [codex](https://artificialanalysis.ai/agents/coding-agents/codex) |
| **GitHub Copilot** | GLM-5.3-Flash (max) | **35** | 15 | 36 | 55 | $0.47 | 1.3h | 13.2M | [copilot-cli](https://artificialanalysis.ai/agents/coding-agents/copilot-cli) |
| **Grok Build** | Grok 4.7 (xhigh) | **42** | 30 | 32 | 63 | $15.35 | 36.6m | 17.1M | [grok-build](https://artificialanalysis.ai/agents/coding-agents/grok-build) |

Component columns: **FC** = FrontierCode-AA 2.0 · **TB** = Terminal-Bench 4.1 · **QnA** = SWE-Atlas-QnA-AA. Side-by-side tables: [Antigravity vs Claude Code](https://artificialanalysis.ai/agents/coding-agents/comparisons/antigravity-cli-vs-claude-code), [Codex vs Copilot](https://artificialanalysis.ai/agents/coding-agents/comparisons/codex-vs-copilot-cli), [Grok Build vs mini-swe-agent](https://artificialanalysis.ai/agents/coding-agents/comparisons/grok-build-vs-mini-swe-agent).

#### Notable alternate configs (same board)

| Harness | Model (effort) | CAI | Cost / task | Time / task | Why it matters |
| --- | --- | --- | --- | --- | --- |
| Claude Code | Fable 5.2 (**high**) | 58 | $7.51 | 31.3m | Same index as xhigh at ~half the API cost |
| Claude Code | Opus 5.5 (**max**) | 58 | $12.61 | 1.1h | Tied index; stronger QnA (66), weaker FC (44) vs Fable xhigh |
| Antigravity CLI | Gemini 4 Carbon (**high**) | 55 | $9.75 | 33.6m | Next Google tier on this board |
| Antigravity CLI | Gemini 4 Hydrogen (**xhigh**) | 52 | $4.45 | 32.1m | Cheaper Google execution tier |
| Codex | GPT-6.2 Astra (**xhigh**) | 53 | $3.20 | 16.5m | Same index as max Astra; faster/cheaper |
| Codex | GPT-6.1 Sol (**max**) | 52 | $1.51 | 21.9m | Strong $/score among frontier Codex rows |
| Codex | GPT-6.2 Sol (**xhigh**) | 50 | $0.90 | 12.6m | Low cost / fast |
| GitHub Copilot | GPT-6 Luna (**max**) | 21 | $0.16 | 26.6m | Only other Copilot model on the 2026-11-30 table; not restated on the 2026-12-01 headline fetch |
| Grok Build | GLM-5.3-Flash (**max**) | 35 | $0.59 | 2.0h | Same index band as Copilot’s GLM Flash row; much cheaper than Grok 4.7 xhigh |
| Grok Build | GPT-6 Luna (**max**) | 25 | $0.28 | 26.5m | Cheapest listed Grok Build config; weaker index |

#### How to read (Track B only)

- **Quality leaders among the five on this board:** Antigravity CLI (Neon) ≈ Claude Code (Fable/Opus) ≫ Codex (Astra) ≫ Grok Build (Grok 4.7 xhigh, **42**) ≫ Copilot (GLM Flash on AA’s listed configs).
- **$/time leaders at high quality:** Neon (~$6.86 / 30.5m) and Claude Fable **high** (~$7.51 / 31.3m) beat Claude Fable **xhigh** on cost/time at the same or near-same index; Codex Astra is cheaper/faster than Claude xhigh at a lower index (53 vs 58–59). Grok 4.7 xhigh is near Claude xhigh on price ($15.35) at a much lower index.
- **Copilot caveat:** AA’s best listed Copilot config here is **GLM-5.3-Flash**, not Copilot Fusion / frontier day-one models. Do not treat **35** as “all of Copilot.” Fusion had a separate older-index / TB story — re-check AA when Fusion appears on **v2.1**.
- **Grok Build caveat:** **42** is Grok 4.7 (xhigh) only. AA places it above the median (~40), calls it expensive, and calls it notably fast (36.6m). QnA (**63**) is much stronger than FrontierCode (**30**) or Terminal-Bench (**32**). GLM-5.3-Flash on the same harness is **35** at $0.59. Do not treat **42** as “all of Grok Build.” This index does **not** change Track A Ln.
- **2026-12-01 re-check:** Claude Code and Copilot **headlines** still matched (Fable 5.2 xhigh **58** / $15.47 / 53.3m; GLM-5.3-Flash max **35** / $0.47 / 1.3h). Their alternate component numbers were not re-read from charts. Antigravity and Codex best-config headlines still matched the 2026-11-30 rows.
- Leave blank / “not listed” rather than inventing. On refresh, re-open the AA pages above and replace cells.

---

## Decision use (with Track A)

Use Track A to see **whether** a platform covers your bottleneck stage. Use Track B when the bottleneck is **Implement** (or terminal agent work) and you care about **patch success + $ + latency**.

Suggested order: bottleneck stage (A) → org gravity / lock-in → **quality + $/task (B from Tier 1)** → ownership → reversible multi-model path.

### Org pattern (methodology — not a product Ln)

Strong teams often **orchestrate** with one frontier model and **execute / cross-review** with others (different lab when possible). Native routers help inside one vendor; cross-vendor review usually needs your glue. This pattern belongs in decision guidance, not as a Track A Tools credit unless the product ships it first-party.

---

## Stages without public quality boards

| Stage class | Track B status |
| --- | --- |
| Build → Implement / Refactor (agent loop) | Tier 1–2 boards above |
| Build → Review | Sparse public precision/recall; prefer bake-off + in-the-wild PR studies |
| Deploy → CI/CD / Release | No shared “time-to-green / false fix” board; bake-off |
| Maintain → Monitor / Incident | No shared agent-SRE quality board; bake-off + vendor telemetry products |
| Plan / Design | Prefer human/PO judgment; not CAI/TB |

---

## Research date

- **Track B introduced:** 2026-11-30  
- **Sources policy updated:** 2026-11-30 — primary boards only; secondary ranking blogs removed  
- **CAI v2.1 populate:** 2026-11-30 — numbers from [artificialanalysis.ai/agents/coding-agents](https://artificialanalysis.ai/agents/coding-agents) and linked agent/comparison pages
- **CAI v2.1 re-check:** 2026-12-01 — Grok Build harness added ([grok-build](https://artificialanalysis.ai/agents/coding-agents/grok-build)); Claude Code and Copilot headlines reconfirmed; Antigravity and Codex best-config headlines still matched. No Track A Ln changes.  
- **Next refresh:** Re-fetch AA agent pages (and optional Terminal-Bench official board); update tables; still do not touch Track A Ln

Standards pointer: [`docs/standards/agentic-sdlc-comparison-rubric.md`](standards/agentic-sdlc-comparison-rubric.md) (Track A vs B). Skill: [`skills/agentic-sdlc-comparison/SKILL.md`](../skills/agentic-sdlc-comparison/SKILL.md).
