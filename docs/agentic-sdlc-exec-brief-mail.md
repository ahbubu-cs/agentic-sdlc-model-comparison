# Agentic SDLC — executive brief (mail transport)

**Audience:** leadership / procurement / sponsors.  
**Purpose:** where automation differs today, what peers can easily copy vs what stays hard to close, and how to choose.  
**Evidence:** same L0–L5 scale as the technical comparison (through 2026-11-26). Refresh on a schedule.

This file is shaped for **email content inspection** (plain markdown, no embedded HTML/CSS/JS). It is not the styled presentable page. To recreate that page on another machine, follow **Part B** at the end (or ask a coding agent: “Regenerate agentic-sdlc-exec-brief.html from this file using Part B”).

---

# Part A — Brief (readable)

## Why this matters

Vendors are no longer competing only on “better chat for developers.” They are competing on how much of the software lifecycle an agent can run—plan, change code, check work—from idea intake through build, test, release, and keep-alive.

Buying the wrong story (autocomplete only) leaves pull-request delays, design handoff, and production change-risk untouched. The investment decision is where you are stuck + what you are already locked into + true cost—not a feature beauty contest.

## Autonomy levels (L0–L5)

No stage is scored L5 (fully hands-off) in this research. People still own merge authority, applying infrastructure changes, and production accountability.

| Level | Meaning |
| --- | --- |
| L0 | No built-in tool; people do all the work |
| L1 | Drafts text only; no reliable do-and-check loop |
| L2 | Some automation; heavy setup; fragile |
| L3 | Useful agent help on common paths; people still drive |
| L4 | Strong plan → act → verify; people mainly approve |
| L5 | Documented hands-off completion — not awarded |

## Lifecycle snapshot

Each cell lists child-stage levels (not an average). Child order matches the labels under each parent.

### Plan (Intent, Architecture)

| Product | Intent | Architecture |
| --- | --- | --- |
| Claude Code | L2 | L3 |
| Antigravity | L2 | L3 |
| GitHub Copilot | L3 | L3 |
| Codex | L2 | L3 |
| Grok Build | L2 | L3 |
| Best-in-class | L4 | L3 |

### Design (Spec, Interface, API)

| Product | Spec | Interface | API |
| --- | --- | --- | --- |
| Claude Code | L3 | L2 | L3 |
| Antigravity | L3 | L3 | L3 |
| GitHub Copilot | L3 | L1 | L3 |
| Codex | L3 | L1 | L3 |
| Grok Build | L3 | L1 | L3 |
| Best-in-class | L4 | L4 | L3 |

### Build (Impl. plan, Implement, Refactor, Review)

| Product | Impl. plan | Implement | Refactor | Review |
| --- | --- | --- | --- | --- |
| Claude Code | L3 | L4 | L4 | L4 |
| Antigravity | L3 | L4 | L4 | L3 |
| GitHub Copilot | L3 | L4 | L4 | L4 |
| Codex | L3 | L4 | L4 | L4 |
| Grok Build | L4 | L4 | L4 | L3 |
| Best-in-class | L4 | L4 | L4 | L4 |

### Test (Unit, Integration, End-to-end)

| Product | Unit | Integration | End-to-end |
| --- | --- | --- | --- |
| Claude Code | L4 | L3 | L3 |
| Antigravity | L4 | L3 | L3 |
| GitHub Copilot | L4 | L3 | L2 |
| Codex | L4 | L3 | L2 |
| Grok Build | L4 | L3 | L2 |
| Best-in-class | L4 | L3 | L4 |

### Deploy (Pipelines, Release, Infrastructure)

| Product | Pipelines | Release | Infrastructure |
| --- | --- | --- | --- |
| Claude Code | L4 | L3 | L2 |
| Antigravity | L3 | L2 | L2 |
| GitHub Copilot | L4 | L3 | L2 |
| Codex | L3 | L2 | L2 |
| Grok Build | L3 | L2 | L2 |
| Best-in-class | L4 | L4 | L3 |

### Maintain (Monitor, Incidents, Debt)

| Product | Monitor | Incidents | Debt |
| --- | --- | --- | --- |
| Claude Code | L2 | L2 | L3 |
| Antigravity | L2 | L2 | L3 |
| GitHub Copilot | L1 | L2 | L3 |
| Codex | L1 | L2 | L3 |
| Grok Build | L1 | L2 | L2 |
| Best-in-class | L4 | L4 | L3 |

Best-in-class is a target stack (Linear, Figma, specialist agents, Datadog / Harness-class tools)—not one product.

How to read: Implement and unit test sit at L4 across the five. Review is mostly L4; Grok Build review is L3. Gaps that still decide buys show up as lower L on intake, interface design, pipelines vs infrastructure, and production keep-alive.

## Easy to copy vs hard to close

Do not buy the feature checklist. A one-point L gap on “can the agent edit code and open a pull request?” is a weak forever strategy—peers copy that loop quickly.

These lists map to rows in the snapshot above (same child labels).

### Easy for peers to copy (table stakes)

Same product class: another coding agent can ship a similar loop within quarters. Snapshot cells that already cluster at L4 across the five—do not pick a winner mainly on these:

- Build → Implement — all five at L4
- Build → Review — mostly L4 (Grok Build is L3: a local review pass, not a pull-request bot)
- Test → Unit — all five at L4

### Hard for a coding agent to close (industry bottlenecks)

Different product categories: a coding agent will not become Figma or Datadog by adding better chat. Gaps you can see in the snapshot versus Best:

- Design → Interface — agents L1–L3; Best L4 (Figma-class)
- Maintain → Monitor and Maintain → Incidents — agents L1–L2; Best L4 (Datadog / PagerDuty-class). None of the five ships change-health.
- Deploy → Infrastructure — agents L2 (draft configs only); Best L3 (apply with policy)
- Deploy → Release — agents L2–L3 (merge-ready at best); Best L4 = gradual release (canary / telemetry-gated rollout), not just “merge the pull request”
- Deploy → Pipelines — Copilot / Claude Ship at L4 keep-PR-green; others L3—hard to close inside a tool not tied to where your code already lives

Still worth optimizing for the next 6–12 months: the L on your stuck stage in the snapshot. Useful features move deals this year even if peers copy them later.

Do not pretend one coding tool owns the Best column: the hard rows above are the real bottlenecks—not “slow peer lag.”

## How to decide

Not an average of every L. Not seat price alone. Use this order:

1. Where you are stuck (next 6–12 months) — where people burn time now; read L only on that row.
2. What you are already locked into — where code and pull requests live (often GitHub), existing AI / cloud contracts, team tooling norms. Changing the coding agent is easy; changing your code host, identity, and pipeline policy is not. If Microsoft/GitHub or OpenAI is mandated, that constraint beats a prettier scorecard.
3. True cost — seats + cloud-agent usage + admin + noise from overlapping bots. The cheapest seat on an L2 critical path often costs more in people-time.
4. Who runs it — who owns rules, merge policy, and review of agent-written changes. A tool with no owner underperforms.
5. Ability to change later — do not trap work products in one vendor; refresh this comparison quarterly because it goes stale.

### Match your bottleneck → shortlist

This table is only “where people burn time → who to shortlist.” Then apply the filters above (lock-in, true cost, ownership). Lock-in is not a row here—it can override or choose among these options (e.g. OpenAI mandate → lean Codex; GitHub-centric → lean Copilot / Claude Ship for red pull requests).

| Stuck on | Prefer | Why (L) |
| --- | --- | --- |
| Plan before coding | Grok Build | L4 implementation plan |
| Ticket / request intake | Linear (best) or Copilot (among the five) | Best L4; Copilot L3 on GitHub issues |
| Pull requests stay red / pipelines fail | Copilot or Claude Ship | Both L4 on pipelines |
| Broad coding tool + browser checks + Ship | Claude Code | L4 build / review / pipelines + Chrome |
| Browser checks + parallel local agents | Antigravity | L3 browser; L4 refactor |
| Interface design | Figma AI / Make | Best L4 on design. None of the five has a Figma bridge |
| Production monitor / incidents | Datadog / PagerDuty-class | None of the five has L3 monitor; Best L4 |

Primary coding agent = bottleneck match first, then lock-in + true cost. Grok Build is a reasonable default only when unconstrained and plan→build is the pain. It is not the widest span (review L3, end-to-end L2, monitor L1). Do not fund “one tool replaces the whole lifecycle.”

### Investment sequence

Add only what your snapshot gaps need—not the whole Best column at once:

1. Pick the primary coding agent.
2. Add Figma only if Design → Interface is the gap.
3. Add monitoring / release platforms only when Deploy or Maintain L1/L2 cells hurt.

## What is stopping us from best-in-class?

If the Best column looks higher, why do we not just buy that?

1. Not one product — Best mixes intake + design + coding agent + release platform + monitoring; no single license fills every Best cell. Significance: procurement cannot close the gap with one contract—you are funding a multi-vendor program.
2. Integration and ownership tax — security review, credential stores, pipeline wiring, and a named owner per tool. Five “best” tools with no operating model usually lose to one well-run L3/L4 platform. Significance: operating model beats logo count.
3. Seat sprawl — seats, cloud-agent usage, and platform licenses stack fast. Significance: optimize lifecycle coverage per dollar, not maximum L on every row.
4. Process still gates autonomy — even Best is rarely L5; merge, apply, and accountability stay with people. Significance: tools raise the ceiling; they do not remove governance—do not sell “full hands-off.”
5. Plan and preview gates — some high-L paths need Team/Enterprise or beta (e.g. Ship Approvals, Bits Release) plus setup time. Significance: the scorecard assumes the product exists in docs; your rollout still needs the right tier and enablement.

## Next step (content)

For cell-level tools, mechanics, sources, and watch-outs, use the technical comparison document in the same project: agentic-sdlc-model-comparison.md (authoritative scores).

---

# Part B — How to recreate the presentable HTML

Do not email the HTML. Gateways strip style blocks and stylesheet links, or block the file. On the receiving machine, regenerate a local HTML page from Part A using this recipe.

## Prompt for a coding agent

Copy-paste:

> Using Part A of this file as the source of truth for content and scores, regenerate a single self-contained file `docs/agentic-sdlc-exec-brief.html` for executive presentation. Follow Part B of this same file for layout, visual tokens, and structure. Inline all CSS. Optional Google Fonts only. No build step. Match the substance of Part A exactly (do not invent scores).

## Output

- Path: `docs/agentic-sdlc-exec-brief.html` (or `agentic-sdlc-exec-brief.html` next to this file)
- One HTML file; open in Chrome/Edge locally
- Layout CSS must be inline in a single style tag so the file works offline for structure/colors (fonts may fall back offline)

## Page structure (in order)

1. Hero: brand title “Agentic SDLC”; headline about choosing coding agents for the lifecycle not the feature checklist; short lede; CTA to snapshot; note evidence date 2026-11-26
2. Why this matters
3. Autonomy levels L0–L5 with horizontal amber meter bars (fill width roughly L0=0%, L1=17%, L2=33%, L3=50%, L4=66%, L5=83%)
4. Lifecycle snapshot: HTML table; sticky first column; each parent stage lists child labels stacked on the left; each product cell has matching stacked L pills + mini amber meters aligned row-for-row with those children
5. Easy to copy vs hard to close: two stacked blocks (not side-by-side comparison columns); bullets use Parent → Child paths from Part A
6. How to decide: five criteria; bottleneck shortlist table; primary-agent callout; Investment sequence (three steps)
7. What is stopping us from best-in-class: five blockers with Significance sentences
8. Footer: note that markdown transport + this recipe recreate the page; technical comparison for diligence

## Visual tokens

```
--ink: #0e1518
--ink-2: #162024
--fog: #c5d0d4
--mist: #8a9a9f
--paper: #e8eef0
--amber: #e8a54b
--amber-dim: #b8792a
--teal: #3d9a8b
--line: rgba(232, 238, 240, 0.12)
--glow: rgba(232, 165, 75, 0.18)
font-display: Fraunces (fallback Georgia)
font-body: Sora (fallback system sans)
```

- Dark ink background; soft radial amber/teal washes optional
- Prefer solid amber for all meters (intro and table)—same color
- Avoid purple-on-white themes; avoid card grids in the hero
- Light motion OK: hero fade-in; section reveal on scroll; meter width animate on view
- Mobile: snapshot table scrolls horizontally; sticky stage column

## Snapshot alignment rules

- First column: parent name, then one child label per row (Intent, Architecture, …)
- Product columns: spacer matching parent title height, then one L+meter row per child
- Child order must match Part A tables exactly

## What not to put in the emailed transport file

- Do not rely on shipping HTML, ZIP-of-HTML, or rich MD with HTML tables / block-character meters through this mail path
- After rebuild, keep the HTML local or on SharePoint; use this mail file only as transport + recipe
