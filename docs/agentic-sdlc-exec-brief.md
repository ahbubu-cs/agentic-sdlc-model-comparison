# Agentic SDLC — executive brief

**Audience:** leadership / procurement / sponsors.  
**Purpose:** where automation differs *today*, what peers can easily copy vs what stays hard to close, and how to choose.  
**Evidence:** same **L0–L5** scale as the [technical comparison](agentic-sdlc-model-comparison.md) (column 5 swapped to Grok Build 2026-12-01). This snapshot goes out of date—refresh on a schedule.

**Presentable page:** [`agentic-sdlc-exec-brief.html`](agentic-sdlc-exec-brief.html)  
**Mail transport (rebuild recipe included):** [`agentic-sdlc-exec-brief-mail.md`](agentic-sdlc-exec-brief-mail.md)  
**Office exports:** [`agentic-sdlc-exec-brief.docx`](agentic-sdlc-exec-brief.docx) · [`agentic-sdlc-exec-brief.pdf`](agentic-sdlc-exec-brief.pdf)

---

## Why this matters

Vendors are no longer competing only on “better chat for developers.” They are competing on **how much of the software lifecycle an agent can run**—plan → change code → check work—from idea intake through build, test, release, and keep-alive.

Buying the wrong story (autocomplete only) leaves pull-request delays, design handoff, and production change-risk untouched. The investment decision is **where you are stuck + what you are already locked into + true cost**—not a feature beauty contest.

---

## Autonomy levels (L0–L5)

Same scale as the technical comparison. **No stage is scored L5** (fully hands-off) in this research.

| Level | Meter | Meaning |
| --- | --- | --- |
| **L0** | `L0 ░░░░░░` | No built-in tool; people do all the work |
| **L1** | `L1 █░░░░░` | Drafts text only; no reliable do-and-check loop |
| **L2** | `L2 ██░░░░` | Some automation; heavy setup; fragile |
| **L3** | `L3 ███░░░` | Useful agent help on common paths; people still drive |
| **L4** | `L4 ████░░` | Strong plan → act → verify loop; people mainly approve |
| **L5** | `L5 █████░` | Documented hands-off completion — **not awarded** |

People and policy still own **merge authority, applying infrastructure changes, and production accountability**.

---

## Lifecycle snapshot

Parent stages only. Each cell lists the **child-stage L levels** from the technical matrix. **L2** then **L3** means two separate scores—not an average.

<a id="exec-snapshot"></a>
<div>
<table>
<thead>
<tr>
<th>Lifecycle stage</th>
<th>Claude Code</th>
<th>Antigravity</th>
<th>GitHub Copilot</th>
<th>Codex</th>
<th>Grok Build</th>
<th>Best-in-class*</th>
</tr>
</thead>
<tbody>
<tr>
<td><strong>Plan</strong><br><small>Intent · Architecture</small></td>
<td><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code></td>
</tr>
<tr>
<td><strong>Design</strong><br><small>Spec · Interface · API</small></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L1</strong> <code>█░░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L1</strong> <code>█░░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L1</strong> <code>█░░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code></td>
</tr>
<tr>
<td><strong>Build</strong><br><small>Impl. plan · Implement · Refactor · Review</small></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code></td>
</tr>
<tr>
<td><strong>Test</strong><br><small>Unit · Integration · End-to-end</small></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L4</strong> <code>████░░</code></td>
</tr>
<tr>
<td><strong>Deploy</strong><br><small>Pipelines · Release · Infrastructure</small></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L3</strong> <code>███░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code></td>
</tr>
<tr>
<td><strong>Maintain</strong><br><small>Monitor · Incidents · Debt</small></td>
<td><strong>L2</strong> <code>██░░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L2</strong> <code>██░░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L1</strong> <code>█░░░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L1</strong> <code>█░░░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L3</strong> <code>███░░░</code></td>
<td><strong>L1</strong> <code>█░░░░░</code><br><strong>L2</strong> <code>██░░░░</code><br><strong>L2</strong> <code>██░░░░</code></td>
<td><strong>L4</strong> <code>████░░</code><br><strong>L4</strong> <code>████░░</code><br><strong>L3</strong> <code>███░░░</code></td>
</tr>
</tbody>
</table>
</div>

\*Best-in-class is a **target stack** (Linear, Figma, specialist coding agents, Datadog / Harness-class tools, …)—not one product you can buy. See [What’s stopping us?](#whats-stopping-us-from-best-in-class).

**How to read:** Implement and unit test sit at **L4** across the five. Review is mostly **L4**; Grok Build review is **L3**. Gaps that still decide buys show up as lower **L** on **intake**, **interface design**, **pipelines vs infrastructure**, and **production keep-alive**.

---

## Easy to copy vs hard to close

**Don’t buy the feature checklist.** A one-point L gap on “can the agent edit code and open a pull request?” is a weak forever strategy—peers copy that loop quickly.

These lists map to rows in the [lifecycle snapshot](#exec-snapshot) above (same child labels).

### Easy for peers to copy (table stakes)

*Same product class: another coding agent can ship a similar loop within quarters.* Look at the snapshot cells that already cluster at **L4** across the five—do not pick a winner mainly on these:

- **Build → Implement** — all five at **L4**
- **Build → Review** — mostly **L4** (Grok Build is **L3**: a local review pass, not a pull-request bot)
- **Test → Unit** — all five at **L4**

### Hard for a coding agent to close (industry bottlenecks)

*Different product categories: a coding agent will not become Figma or Datadog by adding better chat.* These are the gaps you can see in the snapshot versus Best:

- **Design → Interface** — agents **L1–L3**; Best **L4** (Figma-class)
- **Maintain → Monitor** and **Maintain → Incidents** — agents **L1–L2**; Best **L4** (Datadog / PagerDuty-class). None of the five ships change-health.
- **Deploy → Infrastructure** — agents **L2** (draft configs only); Best **L3** (apply with policy)
- **Deploy → Release** — agents **L2–L3** (merge-ready at best); Best **L4** = gradual release (canary / telemetry-gated rollout), not just “merge the pull request”
- **Deploy → Pipelines** — Copilot / Claude Ship at **L4** keep-PR-green; others **L3**—hard to close inside a tool that is not tied to where your code already lives

**Still worth optimizing for the next 6–12 months:** the L on *your* stuck stage in the snapshot. Useful features move deals this year even if peers copy them later. A dated score is not a forever ranking.

**Don’t pretend one coding tool owns the Best column:** the hard rows above are the real bottlenecks—not “slow peer lag.”

---

## How to decide

Not an average of every L. Not seat price alone. Use this order:

1. **Where you are stuck (next 6–12 months)** — where people burn time now; read L only on that row.
2. **What you are already locked into** — where code and pull requests live (often GitHub), existing AI / cloud contracts, team tooling norms. Changing the coding agent is easy; changing your code host, identity, and pipeline policy is not. If Microsoft/GitHub or OpenAI is mandated, **that constraint beats a prettier scorecard**.
3. **True cost** — seats + cloud-agent usage + admin + noise from overlapping bots. The cheapest seat on an **L2** critical path often costs more in people-time.
4. **Who runs it** — who owns rules, merge policy, and review of agent-written changes. A tool with no owner underperforms.
5. **Ability to change later** — don’t trap work products in one vendor; refresh this comparison quarterly because it goes stale.

### Match your bottleneck → shortlist

This table is **only** “where people burn time → who to shortlist.” Find your stuck stage, then apply the filters above (lock-in, true cost, ownership). Lock-in is **not** a row here—it can override or choose among these options (e.g. OpenAI mandate → lean **Codex** even if Grok Build wins plan→build; GitHub-centric org → lean **Copilot** / **Claude Ship** for red pull requests).

| Stuck on… | Prefer | Why (L) |
| --- | --- | --- |
| Plan before coding | **Grok Build** | **L4** implementation plan |
| Ticket / request intake | **Linear** (best) or **Copilot** (among the five) | Best **L4**; Copilot **L3** on GitHub issues |
| Pull requests stay red / pipelines fail | **Copilot** or **Claude Ship** | Both **L4** on pipelines |
| Broad coding tool + browser checks + Ship | **Claude Code** | **L4** build / review / pipelines + Chrome |
| Browser checks + parallel local agents | **Antigravity** | **L3** browser; **L4** refactor |
| Interface design | **Figma AI / Make** | Best **L4** on design. None of the five has a Figma bridge |
| Production monitor / incidents | **Datadog / PagerDuty-class** | None of the five has **L3** monitor; Best **L4** |

**Primary coding agent** = bottleneck match first, then lock-in + true cost. **Grok Build** is a reasonable default only when unconstrained *and* plan→build is the pain. It is not the widest span (review **L3**, end-to-end **L2**, monitor **L1**). Do not fund “one tool replaces the whole lifecycle.”

**Investment sequence** (add only what your snapshot gaps need—not the whole Best column at once):

1. Pick the **primary coding agent**.
2. Add **Figma** only if **Design → Interface** is the gap.
3. Add **monitoring / release platforms** only when **Deploy** or **Maintain** **L1/L2** cells hurt.

---

## What’s stopping us from best-in-class?

*If the Best column looks higher, why don’t we just buy that?*

1. **Not one product** — Best mixes intake + design + coding agent + release platform + monitoring; no single license fills every Best cell. **Significance:** procurement cannot close the gap with one contract—you are funding a multi-vendor program.
2. **Integration and ownership tax** — security review, secrets, pipeline wiring, and a named owner per tool. Five “best” tools with no operating model usually lose to one well-run **L3/L4** platform. **Significance:** operating model beats logo count.
3. **Seat sprawl** — seats, cloud-agent usage, and platform licenses stack fast. **Significance:** optimize lifecycle coverage per dollar, not maximum L on every row.
4. **Process still gates autonomy** — even Best is rarely **L5**; merge, apply, and accountability stay with people. **Significance:** tools raise the ceiling; they do not remove governance—do not sell “full hands-off.”
5. **Plan and preview gates** — some high-L paths need Team/Enterprise or beta (e.g. Ship Approvals, Bits Release) plus setup time. **Significance:** the scorecard assumes the product exists in docs; your rollout still needs the right tier and enablement.

---

## Next step

Use the [HTML brief](agentic-sdlc-exec-brief.html) for leadership review. Use the technical comparison for cell-level evidence:

**[`agentic-sdlc-model-comparison.md`](agentic-sdlc-model-comparison.md)**
