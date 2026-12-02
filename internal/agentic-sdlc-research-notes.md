# Agentic SDLC research notes

## 2026-11-25 — Playbook-aligned stage hierarchy

Aligned child stages with [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook):

| Parent | Children (new) | Playbook artifact |
| --- | --- | --- |
| Plan | **Intent / intake**; Architecture | `intent.md` |
| Design | **Requirements / spec**; UX; API / schema | `spec.md` |
| Build | **Implementation plan**; Implement; Refactor; **Review** (kept here, not Deploy) | `plan.md` → code → review |

Cell count: **18 × 6 = 108**. Old combined “Requirements” plan-mode scores moved mostly to **Build → Implementation plan** (Cursor still **L4** there). Intent scores are lower for coding agents without ticket/PRD products (Claude/Anti/Codex/Cursor **L2**; Copilot issues **L3**; Best Linear **L4**).

## 2026-11-25 — L-levels + full 96-cell re-verify

### Presentation

- Autonomy meter: plain **`L0`…`L5`** only (replaces ★/☆ and N/5).
- Deep-dive link embeds on **Ln**.
- Gaps: **Gap to full autonomy** (prose).

### Method

- Re-fetched official docs via WebSearch/WebFetch for Claude Code (+ Ship), Antigravity, Copilot, Codex, Cursor; best-in-class spot-check (Figma Make, Devin, Datadog Bits Release).
- Conservative: no **L5** awarded; beta/preview called out; Workspace still excluded.

### Score deltas (vs prior matrix)

| Product | Stage | Before | After | Why |
| --- | --- | --- | --- | --- |
| Claude Code | Monitor | L1 | **L2** | Claude Tag + scheduled tasks + channels (assisted triage; not APM) |
| Claude Code | CI/CD | L3→L4 | L4 | Confirmed PR Steward / `/ship` (from prior Ship update) |
| Claude Code | Release | L2→L3 | L3 | Confirmed Claude Approvals (prior Ship update) |
| Antigravity | UX | L2 | **L3** | First-party browser subagent + recordings as verification loop |
| Antigravity | Monitor | L1 | **L2** | `/schedule` + `/automation` digests (still not APM) |
| Antigravity | Incident | L1 | **L2** | `/goal`/`/boost`/automation ad-hoc triage; no IR product |
| Copilot / Codex / Cursor | (all) | — | **unchanged levels** | Docs deepen existing L3/L4 stories; no L5 |

### Tool/source refreshes (no level change)

- Claude: Ship docs hub, PR Steward, Approvals, `/goal`, Claude Tag (Slack migration), Chrome/Desktop.
- Antigravity: `/grill-me`, `/goal`, `/swarm`/`/teamwork`, implementation-plan URLs.
- Copilot: Copilot in the cloud GA note; Adaptive review preview; automation create docs.
- Codex: subagents; Security Review preview; AGENTS.md review rules.
- Cursor: Figma Marketplace plugin URL; computer-use self-hosted path.
- Best: Datadog **Bits Release** (preview) alongside Bits Remediation / Harness.

### Confidence

- High: Ship, Copilot `/pr`/Agent Merge, Cursor Plan/Bugbot/Rollouts, Antigravity browser/headless.
- Medium: preview surfaces (Approvals, Steward, Bits Release, Adaptive review, Codex Security Review, Claude channels/scheduled tasks).

### Primary entry points touched

See Primary sources section in `docs/agentic-sdlc-model-comparison.md` (updated 2026-11-25).

## 2026-11-26 — Deep-dive enrich for understanding

### Goal

Make every deep dive answer *what / why this level / vs peers / when to care* without inventing features. Matrix cells stay thin (Ln + Tools + Loop).

### Template (synced)

Updated contract in `docs/standards/agentic-sdlc-comparison-rubric.md`, `skills/agentic-sdlc-comparison/SKILL.md`, and `preferences.md`.

Per product × child cell: **Tools**, **Mechanic** (3–5 steps), **Human role**, **Why this level**, **Vs peers (one line)**, **Watch-outs**, **Gap to full autonomy**, **Sources**.

Child intros: L5 bar · playbook mapping where relevant · **How to read this row**.

### Coverage

- **108** Why / Vs peers / Watch-outs rows (18 children × 6 products).
- **18** How-to-read intros (all child stages).
- `m-` / `d-` anchors left stable.

### Method notes

- Plan / Design / Build enriched first (playbook-critical); Test / Deploy / Maintain second.
- Reused existing Tools/Sources/Gaps; expanded thin Mechanics; did not invent product buttons.
- Watch-outs replace vague gap duplication (beta/plan gates, methodology vs product, env setup).
- Best-in-class cells use the same template with concrete tool names.
- No score-level changes in this pass—understanding prose only.

## 2026-11-27 — Release refresh (docs/changelogs)

### Goal

Refresh comparison after new/clearer first-party surfaces since **2026-11-25** re-verify (and 2026-11-26 deep-dive enrich). Official docs / changelogs only; preview/beta called out; no L5; model SKUs alone do not bump stage autonomy.

### Method

- WebSearch/WebFetch pass: Claude Ship, Antigravity (Gemini 4 / Orchestrator / `/swarm` / voice), GitHub Changelog + Copilot docs (Agent Merge on github.com, Agentic Workflows GA, Max/Adaptive preview, approvals GA), Codex (cloud envs, Security Cloud preview, GitLab MR preview), Cursor (voice chat, live apps, Agent SDK, Rollouts Slack/manual checks, Bugbot Bitbucket), Best (Bits Release still Preview; Figma Specs / code layers / Make).
- Updated `docs/agentic-sdlc-model-comparison.md`: product scope blurbs, methodology stamp **2026-11-27**, matrix Tools where wording drifted, deep-dive Tools/Watch-outs/Sources/Vs peers; Primary sources hubs.

### Score deltas

| Product | Stage | Before | After | Why |
| --- | --- | --- | --- | --- |
| *(all)* | — | — | **unchanged Ln** | GA packaging / docs deepen existing L3–L4 stories; previews stay Watch-outs. Copilot approvals **GA** strengthens Release wording vs Claude Approvals beta but still merge-readiness class (**L3**), not progressive delivery (**Best L4**). |

### Tool/source refreshes (no level change)

- **Claude:** Ship Approvals observe-mode / public beta called out; Approvals docs linked under Release.
- **Antigravity:** Gemini 4 Carbon/Hydrogen/Neon + Orchestrator; voice mode (Gemini Live); `/swarm` preview + Swarm UI; MCP/skills import.
- **Copilot:** Agent Merge on github.com PR merge box; code review Max + Adaptive (preview); approvals GA; Agentic Workflows GA.
- **Codex:** reusable Cloud environments; Security Cloud research preview (debt); GitLab MR review preview.
- **Cursor:** voice chat (Grok Voice); Agent SDK; Rollouts Slack + manual Run checks; Bugbot Bitbucket note; live apps secondary.
- **Best:** Figma Specs + code layers (open beta); Make local-code beta; Bits Release remains Preview.

### Confidence

- High: Copilot Max/approvals changelog + docs; Agent Merge github.com changelog; Cursor voice/Rollouts docs; Figma Specs help center.
- Medium: Antigravity `/swarm` preview naming/UI; Codex Security Cloud research preview (score carefully—assistive only); JetBrains Air / Xcode Copilot previews (scope blurb only, not scored stages).

### Exec brief

- **No Ln changes** → `docs/agentic-sdlc-exec-brief.md` / `.html` / `-mail.md` snapshot tables **not** resynced.

## 2026-11-30 — Two tracks (coverage vs outcome quality)

### Decision

Keep **Track A** (L0–L5 stage autonomy in `docs/agentic-sdlc-model-comparison.md`) separate from **Track B** (implement outcome quality + cost/time in `docs/agentic-sdlc-outcome-quality.md`).

### Why

Public boards (Artificial Analysis CAI, Terminal-Bench, SWE-bench*) answer “how well / how expensive,” mostly for implement/terminal loops. They do not measure Review/Release/Monitor product quality across vendors, and they must not drive Ln.

### Inputs (Track B sources)

- **Tier 1:** [Artificial Analysis Coding Agent Index](https://artificialanalysis.ai/agents/coding-agents), [Terminal-Bench](https://www.tbench.ai/) (Stanford/Harbor/Laude), [Vals AI coding benches](https://www.vals.ai/benchmarks)
- **Tier 2:** [SWE-bench](https://www.swebench.com/), [Epoch Verified](https://epoch.ai/benchmarks/swe-bench-verified), [Scale SWE-Bench Pro](https://labs.scale.com/leaderboard/swe_bench_pro)
- **Excluded:** secondary “best agents ranked” blogs (bias / non-reproducible ordinals) — including MightyBot-style rollups

### Deliverables touched

- New: `docs/agentic-sdlc-outcome-quality.md` (later: MightyBot removed; primary-board tier list only)
- Cross-links: comparison methodology + decision guide; README; rubric hard rule 11; skill; preferences

### Ln impact

- **None** — Track B introduced; no score matrix edits.

## 2026-11-30 — Track B sources: drop secondary ranking blogs

- Removed MightyBot (and similar) from Track B evidence classes.
- Documented official/primary boards: CAI, Terminal-Bench (+ Snorkel mirror for same version), Vals, SWE-bench / Epoch / Scale Pro.
- Illustrative blog snapshot table deleted; quality table left blank pending live board fetch.

## 2026-11-30 — Track B populated from Artificial Analysis CAI v2.1

### Method

- Hub: https://artificialanalysis.ai/agents/coding-agents  
- Per-harness: antigravity-cli, claude-code, codex, copilot-cli  
- Comparison tables: antigravity-cli-vs-claude-code, codex-vs-copilot-cli (component scores + model grids)  
- Charts on hub are JS-rendered; numeric cells taken from AA prose summaries + markdown comparison tables.

### Snapshot (best AA config per our five)

| Harness | Best listed model | CAI | $/task | Time |
| --- | --- | --- | --- | --- |
| Antigravity CLI | Gemini 4 Neon xhigh | 59 | $6.86 | 30.5m |
| Claude Code | Fable 5.2 xhigh | 58 | $15.47 | 53.3m |
| Codex | GPT-6.2 Astra max | 53 | $5.12 | 25.1m |
| GitHub Copilot | GLM-5.3-Flash max | 35 | $0.47 | 1.3h |
| Cursor | — | not listed on AA agent pages used | — | — |

### Caveats logged

- Cost = API pay-per-token, not plan pricing.  
- Copilot Fusion / frontier Copilot models not the AA “best” row on this fetch.  
- Cursor absent from current AA coding-agent harness results consulted.  
- **No Track A Ln changes.**

## 2026-12-01 — Column 5 swap: Cursor → Grok Build

### Why

This comparison now scores **Grok Build** in column 5. Cursor’s public docs were still online that day (CLI pages on cursor.com returned the Cursor product, not a shutdown notice). They are out of this column because the environment under comparison is Grok Build. This note does not claim Cursor was discontinued.

Older sections above still describe the Cursor column. They are history, not the current score.

### Track A method

Other products’ Ln were **not** re-scored. Grok Build was scored from public docs checked 2026-12-01:

- https://docs.x.ai/build/overview
- https://docs.x.ai/build/modes-and-commands
- https://x.ai/docs/build/features/plan-mode
- https://x.ai/cli
- https://x.ai/grok/use-cases/code-planning

Plus the local Grok Build user guide in this install. Anchors moved from `*-cursor` to `*-grok` (18 matrix cells and 18 deep dives).

### Score vs the old Cursor column

| Child | Old Cursor | Grok Build | Why it moved |
| --- | --- | --- | --- |
| Intent | L2 | L2 | Still human-started intake |
| Architecture | L3 | L3 | Plan mode proposes an approach; the hard gate is the Build row |
| Requirements | L3 | L3 | Plan file as spec, not a PRD product |
| UX | L3 | **L1** | No Figma or browser product. Custom MCP does not count |
| API | L3 | L3 | Edit → test → human review |
| Implementation plan | L4 | L4 | Edits stay blocked until approve, including under always-approve |
| Implement | L4 | L4 | TUI, `grok -p`, ACP, subagents, worktrees. No documented cloud VM |
| Refactor | L4 | L4 | Worktrees and subagents. `/rewind` does not restore files |
| Review | L4 | **L3** | Local reviewer pass. No PR bot in the docs checked |
| Unit | L4 | L4 | Shell plus the repo’s runner |
| Integration | L3 | L3 | Local env or a job the team writes. No published cloud env snapshots |
| E2E | L3 | **L2** | Script-only. No browser agent found |
| CI/CD | L3 | L3 | Headless invoke. No keep-green steward and no official GitHub Action found |
| Release | L2 | L2 | Drafting only |
| Infra | L2 | L2 | IaC authoring |
| Monitor | L3 | **L1** | No change-health product. Session scheduler is not APM |
| Incident | L2 | L2 | Human-started session |
| Debt | L3 | **L2** | Session scheduler or a cron the team wires |

No L5. `/review` is the bundled reviewer in this install. The public pages above did not name it. Treat that tool as local until docs.x.ai names it. Do not score Grok Bot, or a status-page title that mentions cloud agents, as a Grok Build cloud implement product. Bash can still write files while plan mode blocks edit tools.

Best-in-class examples that had pointed at Cursor Plan Mode, Cloud Agents, Bugbot, or Rollouts now point at Grok Build plan mode, Devin plus Claude/Copilot cloud, Claude Ship plus Copilot review plus CodeRabbit, Datadog Bits, and Copilot or Codex sweeps.

### Track B (CAI v2.1, re-fetched 2026-12-01)

Does **not** change any Ln.

| Harness | Model | CAI | FC | TB | QnA | $/task | Time |
| --- | --- | --- | --- | --- | --- | --- | --- |
| Grok Build | Grok 4.7 (xhigh) | 42 | 30 | 32 | 63 | $15.35 | 36.6m |
| Grok Build | GLM-5.3-Flash (max) | 35 | 17 | 33 | 56 | $0.59 | 2.0h |
| Grok Build | GPT-6 Luna (max) | 25 | 21 | 17 | 37 | $0.28 | 26.5m |

Page: https://artificialanalysis.ai/agents/coding-agents/grok-build

Headlines that still matched the 2026-11-30 file: Antigravity CLI + Gemini 4 Neon (xhigh) 59; Codex + GPT-6.2 Astra (max) 53; Claude Code + Fable 5.2 (xhigh) 58 / $15.47 / 53.3m; GitHub Copilot + GLM-5.3-Flash (max) 35 / $0.47 / 1.3h. Claude and Copilot alternate component numbers were not re-read from charts.

42 is one config. It sits above the AA median (~40), costs about as much as Claude Fable xhigh, and is stronger on QnA than on FrontierCode or Terminal-Bench. Quality order on this board: Antigravity ≈ Claude ≫ Codex ≫ Grok Build ≫ Copilot’s listed configs.

### Not regenerated

`docs/agentic-sdlc-exec-brief.docx` and `.pdf` were not rebuilt. The markdown and HTML briefs, and the mail transport, were updated.
