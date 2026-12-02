# Agentic SDLC tool comparison

Comparison of **built-in** tooling for a fully automated agentic software development lifecycle.

**Exec brief (pitch / leadership):** [`agentic-sdlc-exec-brief.html`](agentic-sdlc-exec-brief.html) · [`markdown`](agentic-sdlc-exec-brief.md)

**Two tracks:** **A** — this file (stage **coverage / autonomy**, L0–L5). **B** — [`agentic-sdlc-outcome-quality.md`](agentic-sdlc-outcome-quality.md) (**how well** implement-class work finishes + $/time). Track B does **not** change Ln scores.

**Column order:** Claude Code → Antigravity → GitHub Copilot → Codex → Grok Build → Best-in-class.

| Product | Scope scored |
| --- | --- |
| **Claude Code** | Anthropic Claude Code (CLI, IDE, Desktop, Web) + first-party GitHub Actions, Chrome, **Claude Ship** (Code Review GA; PR Steward + Claude Approvals public beta; `/ship`/`/steward`), hooks, cloud scheduled tasks (research preview), **Claude Tag** (Team/Enterprise; replaces legacy Claude Code in Slack). |
| **Antigravity** | **Google Antigravity** (`antigravity.google`) — App, CLI `agy` (incl. headless `-p`), IDE extensions, SDK; Gemini 4 Carbon/Hydrogen/Neon + **Orchestrator**; `/plan`, `/grill-me`, `/goal`, artifacts, `/browser`, `/automation`, `/schedule`, `/swarm` (preview) / `/teamwork`, **voice mode** (Gemini Live). Assumed public match for “Antigravity.” |
| **GitHub Copilot** | Current agents: app, CLI, IDE agent mode, Copilot in the cloud, code review (**approvals GA**; Max/Adaptive effort preview), **Agent Merge** (app/VS Code + github.com PR “Watch and fix”), automations / **Agentic Workflows GA**. **Copilot Workspace TP ended 2025-05-30 — not scored.** |
| **Codex** | OpenAI Codex CLI, App, reusable Cloud environments, GitHub PR review (GitLab MR preview), `openai/codex-action`, **Codex Security Cloud** (research preview). |
| **Grok Build** | SpaceXAI terminal agent (`grok`): TUI, headless `grok -p`, ACP, Plan mode (edit gate until approve), subagents, worktrees, skills/hooks/MCP, `AGENTS.md`. No first-party PR-review bot, browser agent, Figma bridge, or change-health product found in public docs checked 2026-12-01. |
| **Best-in-class** | Thought experiment (unlimited resources, no regulations): best current industry tools for that stage, any vendor. |

Standards: [`docs/standards/agentic-sdlc-comparison-rubric.md`](standards/agentic-sdlc-comparison-rubric.md) · Skill: [`skills/agentic-sdlc-comparison/SKILL.md`](../skills/agentic-sdlc-comparison/SKILL.md).

---

## Methodology

- **Research date:** 2026-11-24 (initial). **Full 96→108-cell re-verify (official public docs):** 2026-11-25. **Deep-dive understanding enrich (Why / Vs peers / Watch-outs + child intros):** 2026-11-26. **Release refresh (official docs/changelogs; no L5):** 2026-11-27. **Column 5 swap Cursor → Grok Build (public docs + CAI v2.1 re-fetch):** 2026-12-01. Other products’ Ln were not re-scored. Cursor’s own docs were still online that day; they are out of this column because this comparison now scores Grok Build.
- **Sources:** Official docs, product pages, first-party announcements (linked in [Deep dive](#deep-dive)). Claims require a living product surface or documented first-party methodology — methodology articles are cited as methodology, not as built-in product buttons.
- **Scope:** Built-in / first-party surfaces. Official CI actions and first-party MCP plugins count. Custom MCP wiring alone does **not** earn a high score.
- **Conservatism:** Unclear or preview-only → score down. Do not invent features. No stage scored **L5** unless docs describe unattended completion.
- **Stage cut (playbook-aligned):** Intent / intake (Plan) ≠ Requirements / spec (Design) ≠ Implementation plan (Build). Review remains under **Build**. See [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook).
- **Decision metric:** Stage capabilities only — **no authoritative overall average.** Use the [decision guide](#decision-guide). For Implement **outcome quality / cost / time**, see Track B ([`agentic-sdlc-outcome-quality.md`](agentic-sdlc-outcome-quality.md)); do not conflate board ranks with Ln.

### Autonomy levels (L0–L5)

Scores use a plain **level label** only (`L0` … `L5`). Same meanings as the former 0–5 rubric. No SVG, stars, or square meters.

| Level | Meaning |
| --- | --- |
| **L0** | No built-in tool; human operates fully |
| **L1** | Assistive text only; no reliable act/verify loop |
| **L2** | Partial automation; heavy setup; thin/fragile |
| **L3** | Meaningful HITL for common paths; human still drives |
| **L4** | Strong plan/act/verify loop; human typically approves |
| **L5** | Documented unattended completion for that stage |

**Matrix cells** show: linked **Ln** (deep dive) · tools · loop.  
**Deep dive** headings use <code>id="d-…"</code>; matrix cells use <code>id="m-…"</code>. Back link = **↑ matrix cell** to the exact cell. Deep-dive **Gap to full autonomy** rows are prose only.

## Score matrix

One HTML table. Parent stages use <code>rowspan</code> (Plan 2 · Design 3 · Build 4 · Test/Deploy/Maintain 3). Click the **Ln** level in a cell for the matching deep dive.

<a id="score-matrix" name="score-matrix"></a>
<div>
<table>
<thead><tr><th>SDLC stage</th><th>Child stage</th><th>Claude Code</th><th>Antigravity</th><th>GitHub Copilot</th><th>Codex</th><th>Grok Build</th><th>Best-in-class</th></tr></thead>
<tbody><tr><td rowspan="2"><strong><a href="#deep-dive-plan">Plan</a></strong></td><td><a href="#d-plan-intent"><strong>Intent / intake</strong></a></td><td id="m-plan-intent-claude"><a href="#d-plan-intent-claude"><strong>L2</strong></a><br><strong>Tools:</strong> Claude.ai / Cowork brainstorm; Claude Tag; MCP to trackers; playbook <code>intent.md</code> (methodology)<br><strong>Loop:</strong> idea/ticket/alert → draft intent → human/PO accept → handoff to Design</td><td id="m-plan-intent-antigravity"><a href="#d-plan-intent-antigravity"><strong>L2</strong></a><br><strong>Tools:</strong> <code>/grill-me</code>, voice mode (Gemini Live)/App intake, rules; no dedicated intent product<br><strong>Loop:</strong> describe problem → interview → notes/artifact → human owns backlog</td><td id="m-plan-intent-copilot"><a href="#d-plan-intent-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> GitHub issues → cloud agent / app session; Research plan iterate<br><strong>Loop:</strong> issue/prompt → intake context → plan/approve → implement</td><td id="m-plan-intent-codex"><a href="#d-plan-intent-codex"><strong>L2</strong></a><br><strong>Tools:</strong> CLI/App/Cloud goal prompt; MCP if wired<br><strong>Loop:</strong> goal in → explore → human steers (no intake product)</td><td id="m-plan-intent-grok"><a href="#d-plan-intent-grok"><strong>L2</strong></a><br><strong>Tools:</strong> prompt, <code>/voice</code>, MCP if wired; no ticket/PRD product<br><strong>Loop:</strong> human brings intent → optional questions → work</td><td id="m-plan-intent-best"><a href="#d-plan-intent-best"><strong>L4</strong></a><br><strong>Tools:</strong> Linear Agent, Notion AI (+ playbook-style <code>intent.md</code>)<br><strong>Loop:</strong> capture/synthesize request → PO refine → handoff</td></tr><tr><td><a href="#d-plan-architecture"><strong>Architecture / tech selection</strong></a></td><td id="m-plan-architecture-claude"><a href="#d-plan-architecture-claude"><strong>L3</strong></a><br><strong>Tools:</strong> <code>/plan</code>, strong reasoning models, <code>CLAUDE.md</code><br><strong>Loop:</strong> propose structure/tradeoffs → human picks</td><td id="m-plan-architecture-antigravity"><a href="#d-plan-architecture-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> <code>/plan</code> artifacts, thinking levels, Orchestrator, rules<br><strong>Loop:</strong> approach in artifact → human accepts</td><td id="m-plan-architecture-copilot"><a href="#d-plan-architecture-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> Plan mode, cloud repo research<br><strong>Loop:</strong> plan/approve before multi-file change</td><td id="m-plan-architecture-codex"><a href="#d-plan-architecture-codex"><strong>L3</strong></a><br><strong>Tools:</strong> session planning, <code>AGENTS.md</code> constraints<br><strong>Loop:</strong> propose design under markdown guidance</td><td id="m-plan-architecture-grok"><a href="#d-plan-architecture-grok"><strong>L3</strong></a><br><strong>Tools:</strong> Plan mode (<code>/plan</code>, Shift+Tab)<br><strong>Loop:</strong> explore → approach in the plan file → human approves</td><td id="m-plan-architecture-best"><a href="#d-plan-architecture-best"><strong>L3</strong></a><br><strong>Tools:</strong> plan agents + Devin code maps<br><strong>Loop:</strong> map systems → options → human decides</td></tr><tr><td rowspan="3"><strong><a href="#deep-dive-design">Design</a></strong></td><td><a href="#d-design-requirements"><strong>Requirements / spec</strong></a></td><td id="m-design-requirements-claude"><a href="#d-design-requirements-claude"><strong>L3</strong></a><br><strong>Tools:</strong> skills (brand/security/UX); session → <code>spec.md</code> (playbook methodology); Claude Design beta (mocks)<br><strong>Loop:</strong> accepted intent → draft requirements+design spec → PO review → engineering</td><td id="m-design-requirements-antigravity"><a href="#d-design-requirements-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> rules/skills, Implementation Plan / artifacts, <code>/grill-me</code><br><strong>Loop:</strong> intent/task → constrained spec/plan artifact → human Proceed</td><td id="m-design-requirements-copilot"><a href="#d-design-requirements-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> IDE/App Plan mode; Research plan iterate; custom instructions<br><strong>Loop:</strong> issue/intent → draft plan/spec → approve → build</td><td id="m-design-requirements-codex"><a href="#d-design-requirements-codex"><strong>L3</strong></a><br><strong>Tools:</strong> <code>AGENTS.md</code>, skills, session drafting<br><strong>Loop:</strong> goal → draft acceptance/design notes → human steers</td><td id="m-design-requirements-grok"><a href="#d-design-requirements-grok"><strong>L3</strong></a><br><strong>Tools:</strong> Plan mode, questions, <code>AGENTS.md</code>, skills<br><strong>Loop:</strong> clarify → research → plan-as-spec → human edits before build</td><td id="m-design-requirements-best"><a href="#d-design-requirements-best"><strong>L4</strong></a><br><strong>Tools:</strong> Linear/Notion PRD + agent-written <code>spec.md</code> + Figma/Claude Design<br><strong>Loop:</strong> intent → requirements+design artifact → PO sign-off</td></tr><tr><td><a href="#d-design-ux"><strong>UX</strong></a></td><td id="m-design-ux-claude"><a href="#d-design-ux-claude"><strong>L2</strong></a><br><strong>Tools:</strong> Claude in Chrome; optional Figma MCP<br><strong>Loop:</strong> code UI → browser verify vs mock → fix</td><td id="m-design-ux-antigravity"><a href="#d-design-ux-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> browser subagent, <code>/browser</code>, recordings, generative UI artifacts<br><strong>Loop:</strong> playtest flows → evidence artifacts → fix code</td><td id="m-design-ux-copilot"><a href="#d-design-ux-copilot"><strong>L1</strong></a><br><strong>Tools:</strong> none first-party; chat/MCP only<br><strong>Loop:</strong> describe or emit components if prompted</td><td id="m-design-ux-codex"><a href="#d-design-ux-codex"><strong>L1</strong></a><br><strong>Tools:</strong> none first-party; image/<code>--image</code> input<br><strong>Loop:</strong> screenshot as context → code (no Figma product)</td><td id="m-design-ux-grok"><a href="#d-design-ux-grok"><strong>L1</strong></a><br><strong>Tools:</strong> none first-party; chat can emit UI; MCP only if wired<br><strong>Loop:</strong> describe UI → code if prompted (no design or browser product)</td><td id="m-design-ux-best"><a href="#d-design-ux-best"><strong>L4</strong></a><br><strong>Tools:</strong> Figma AI / Make; Specs + code layers (beta) + MCP<br><strong>Loop:</strong> generate directions → polish → Spec/prototype/code handoff</td></tr><tr><td><a href="#d-design-api"><strong>API / schema</strong></a></td><td id="m-design-api-claude"><a href="#d-design-api-claude"><strong>L3</strong></a><br><strong>Tools:</strong> file edits, OpenAPI/DB migrations, <code>CLAUDE.md</code><br><strong>Loop:</strong> draft schema → typecheck/tests → PR</td><td id="m-design-api-antigravity"><a href="#d-design-api-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> agent file tools, project rules<br><strong>Loop:</strong> draft schema → verify → PR</td><td id="m-design-api-copilot"><a href="#d-design-api-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> agent in IDE/cloud<br><strong>Loop:</strong> draft schema → tests → PR</td><td id="m-design-api-codex"><a href="#d-design-api-codex"><strong>L3</strong></a><br><strong>Tools:</strong> CLI/Cloud + <code>AGENTS.md</code><br><strong>Loop:</strong> draft schema → tests → PR</td><td id="m-design-api-grok"><a href="#d-design-api-grok"><strong>L3</strong></a><br><strong>Tools:</strong> file edits, shell tests, <code>AGENTS.md</code><br><strong>Loop:</strong> draft schema → tests → human PR</td><td id="m-design-api-best"><a href="#d-design-api-best"><strong>L3</strong></a><br><strong>Tools:</strong> coding agents + contract tests<br><strong>Loop:</strong> draft → contract validate → human merge</td></tr><tr><td rowspan="4"><strong><a href="#deep-dive-build">Build</a></strong></td><td><a href="#d-build-plan"><strong>Implementation plan</strong></a></td><td id="m-build-plan-claude"><a href="#d-build-plan-claude"><strong>L3</strong></a><br><strong>Tools:</strong> <code>/plan</code> / plan permission mode; commit <code>plan.md</code> (playbook); <code>CLAUDE.md</code><br><strong>Loop:</strong> spec in → explore (no edits) → editable plan → accept → implement</td><td id="m-build-plan-antigravity"><a href="#d-build-plan-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> <code>/plan</code>, Implementation Plan artifacts, <code>/goal</code><br><strong>Loop:</strong> explore → plan artifact → human edit/Proceed → execute</td><td id="m-build-plan-copilot"><a href="#d-build-plan-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> App/IDE/CLI Plan mode; Autopilot after approve<br><strong>Loop:</strong> session → plan → approve → implement → PR</td><td id="m-build-plan-codex"><a href="#d-build-plan-codex"><strong>L3</strong></a><br><strong>Tools:</strong> in-session planning; <code>AGENTS.md</code><br><strong>Loop:</strong> goal → explore/plan → edit under permissions</td><td id="m-build-plan-grok"><a href="#d-build-plan-grok"><strong>L4</strong></a><br><strong>Tools:</strong> Plan mode; session plan file; approve / comment / request changes<br><strong>Loop:</strong> questions → research (edits blocked) → editable plan → approve to build</td><td id="m-build-plan-best"><a href="#d-build-plan-best"><strong>L4</strong></a><br><strong>Tools:</strong> Grok Build plan mode (+ playbook <code>plan.md</code> gate)<br><strong>Loop:</strong> spec → codebase-aware plan → accept → implement</td></tr><tr><td><a href="#d-build-implement"><strong>Implement</strong></a></td><td id="m-build-implement-claude"><a href="#d-build-implement-claude"><strong>L4</strong></a><br><strong>Tools:</strong> CLI/IDE/Desktop/Web, subagents, <code>/goal</code>, cloud, <code>/ship</code><br><strong>Loop:</strong> context → edit/run/verify → commit/PR</td><td id="m-build-implement-antigravity"><a href="#d-build-implement-antigravity"><strong>L4</strong></a><br><strong>Tools:</strong> App/CLI/IDE/SDK, Gemini 4 + Orchestrator, subagents, worktrees<br><strong>Loop:</strong> tools (+ browser) → artifacts/diffs → iterate</td><td id="m-build-implement-copilot"><a href="#d-build-implement-copilot"><strong>L4</strong></a><br><strong>Tools:</strong> app/CLI/IDE/cloud; Interactive · Plan · Autopilot modes<br><strong>Loop:</strong> delegate → edit/test in env → PR</td><td id="m-build-implement-codex"><a href="#d-build-implement-codex"><strong>L4</strong></a><br><strong>Tools:</strong> CLI/App, Cloud envs, worktrees, subagents<br><strong>Loop:</strong> inspect/edit/run → checkpoints → PR</td><td id="m-build-implement-grok"><a href="#d-build-implement-grok"><strong>L4</strong></a><br><strong>Tools:</strong> TUI, <code>grok -p</code>, ACP, subagents, worktrees, MCP<br><strong>Loop:</strong> read/edit/run tests → diffs in the transcript → human review</td><td id="m-build-implement-best"><a href="#d-build-implement-best"><strong>L4</strong></a><br><strong>Tools:</strong> Devin + Claude/Copilot cloud<br><strong>Loop:</strong> ticket → sandbox impl → PR</td></tr><tr><td><a href="#d-build-refactor"><strong>Refactor</strong></a></td><td id="m-build-refactor-claude"><a href="#d-build-refactor-claude"><strong>L4</strong></a><br><strong>Tools:</strong> same agent loop + subagents + tests<br><strong>Loop:</strong> multi-file edits → test → fix → PR</td><td id="m-build-refactor-antigravity"><a href="#d-build-refactor-antigravity"><strong>L4</strong></a><br><strong>Tools:</strong> <code>/swarm</code> (preview), <code>/teamwork</code>, subagents, worktrees<br><strong>Loop:</strong> split work → verify → merge results</td><td id="m-build-refactor-copilot"><a href="#d-build-refactor-copilot"><strong>L4</strong></a><br><strong>Tools:</strong> agent modes, cloud sandbox<br><strong>Loop:</strong> branch refactor → tests → PR</td><td id="m-build-refactor-codex"><a href="#d-build-refactor-codex"><strong>L4</strong></a><br><strong>Tools:</strong> worktrees, multi-agent tools<br><strong>Loop:</strong> isolated refactor → verify → integrate</td><td id="m-build-refactor-grok"><a href="#d-build-refactor-grok"><strong>L4</strong></a><br><strong>Tools:</strong> worktrees, subagents, shell tests; <code>/rewind</code> is transcript-only<br><strong>Loop:</strong> isolated edits → tests → human keeps or discards</td><td id="m-build-refactor-best"><a href="#d-build-refactor-best"><strong>L4</strong></a><br><strong>Tools:</strong> coding agents + worktree isolation<br><strong>Loop:</strong> parallel safe refactors → PR</td></tr><tr><td><a href="#d-build-review"><strong>Review</strong></a></td><td id="m-build-review-claude"><a href="#d-build-review-claude"><strong>L4</strong></a><br><strong>Tools:</strong> Claude Ship Code Review (GA), <code>/code-review</code>, <code>/ship</code><br><strong>Loop:</strong> PR/branch → multi-agent findings → optional fix/comment</td><td id="m-build-review-antigravity"><a href="#d-build-review-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> unified diffs, plan/verification artifacts<br><strong>Loop:</strong> inspect artifacts before accept</td><td id="m-build-review-copilot"><a href="#d-build-review-copilot"><strong>L4</strong></a><br><strong>Tools:</strong> Copilot code review (auto/on-demand); Max/Adaptive preview<br><strong>Loop:</strong> PR → contextual review → suggestions</td><td id="m-build-review-codex"><a href="#d-build-review-codex"><strong>L4</strong></a><br><strong>Tools:</strong> <code>@codex review</code>, automatic review<br><strong>Loop:</strong> PR trigger → P0/P1-focused comments</td><td id="m-build-review-grok"><a href="#d-build-review-grok"><strong>L3</strong></a><br><strong>Tools:</strong> in-session reviewer subagent; transcript diffs. No PR bot found<br><strong>Loop:</strong> human asks for review → findings → human applies</td><td id="m-build-review-best"><a href="#d-build-review-best"><strong>L4</strong></a><br><strong>Tools:</strong> Claude Ship + Copilot review + CodeRabbit<br><strong>Loop:</strong> multi-bot review → policy gate</td></tr><tr><td rowspan="3"><strong><a href="#deep-dive-test">Test</a></strong></td><td><a href="#d-test-unit"><strong>Unit</strong></a></td><td id="m-test-unit-claude"><a href="#d-test-unit-claude"><strong>L4</strong></a><br><strong>Tools:</strong> shell + project test runner<br><strong>Loop:</strong> change → test → fix → re-run</td><td id="m-test-unit-antigravity"><a href="#d-test-unit-antigravity"><strong>L4</strong></a><br><strong>Tools:</strong> shell + test runner<br><strong>Loop:</strong> change → test → fix → re-run</td><td id="m-test-unit-copilot"><a href="#d-test-unit-copilot"><strong>L4</strong></a><br><strong>Tools:</strong> shell + test runner in sandbox<br><strong>Loop:</strong> change → test → fix → re-run</td><td id="m-test-unit-codex"><a href="#d-test-unit-codex"><strong>L4</strong></a><br><strong>Tools:</strong> shell + test runner<br><strong>Loop:</strong> change → test → fix → re-run</td><td id="m-test-unit-grok"><a href="#d-test-unit-grok"><strong>L4</strong></a><br><strong>Tools:</strong> shell + project test runner<br><strong>Loop:</strong> change → test → fix → re-run</td><td id="m-test-unit-best"><a href="#d-test-unit-best"><strong>L4</strong></a><br><strong>Tools:</strong> any coding agent + strong harness<br><strong>Loop:</strong> maintain tests with code changes</td></tr><tr><td><a href="#d-test-integration"><strong>Integration</strong></a></td><td id="m-test-integration-claude"><a href="#d-test-integration-claude"><strong>L3</strong></a><br><strong>Tools:</strong> local/cloud env, GH Action runners<br><strong>Loop:</strong> needs services up → run suite → fix</td><td id="m-test-integration-antigravity"><a href="#d-test-integration-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> local env, <code>agy -p</code> in CI<br><strong>Loop:</strong> env-dependent suite → fix</td><td id="m-test-integration-copilot"><a href="#d-test-integration-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> cloud/local sandboxes<br><strong>Loop:</strong> run if deps present → fix</td><td id="m-test-integration-codex"><a href="#d-test-integration-codex"><strong>L3</strong></a><br><strong>Tools:</strong> published Cloud environments<br><strong>Loop:</strong> env with deps → run suite → fix</td><td id="m-test-integration-grok"><a href="#d-test-integration-grok"><strong>L3</strong></a><br><strong>Tools:</strong> local env; <code>grok -p</code> in a job the team writes<br><strong>Loop:</strong> services up → suite → fix</td><td id="m-test-integration-best"><a href="#d-test-integration-best"><strong>L3</strong></a><br><strong>Tools:</strong> cloud agents with full envs<br><strong>Loop:</strong> same; env quality is the gate</td></tr><tr><td><a href="#d-test-e2e"><strong>End-to-end</strong></a></td><td id="m-test-e2e-claude"><a href="#d-test-e2e-claude"><strong>L3</strong></a><br><strong>Tools:</strong> Claude in Chrome, GIF recording<br><strong>Loop:</strong> drive UI → console/DOM → fix → re-verify</td><td id="m-test-e2e-antigravity"><a href="#d-test-e2e-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> browser subagent, recordings, traces<br><strong>Loop:</strong> <code>/browser</code> playtest → evidence → fix</td><td id="m-test-e2e-copilot"><a href="#d-test-e2e-copilot"><strong>L2</strong></a><br><strong>Tools:</strong> shell + Playwright/Cypress etc.<br><strong>Loop:</strong> generate/run E2E scripts (no first-party browser agent)</td><td id="m-test-e2e-codex"><a href="#d-test-e2e-codex"><strong>L2</strong></a><br><strong>Tools:</strong> shell + frameworks; image prompts<br><strong>Loop:</strong> generate/run E2E scripts</td><td id="m-test-e2e-grok"><a href="#d-test-e2e-grok"><strong>L2</strong></a><br><strong>Tools:</strong> shell + the repo’s E2E framework<br><strong>Loop:</strong> generate/run scripts (no browser agent found)</td><td id="m-test-e2e-best"><a href="#d-test-e2e-best"><strong>L4</strong></a><br><strong>Tools:</strong> browser agents + Momentic/Mabl + Playwright<br><strong>Loop:</strong> generate + heal E2E → CI</td></tr><tr><td rowspan="3"><strong><a href="#deep-dive-deploy">Deploy</a></strong></td><td><a href="#d-deploy-cicd"><strong>CI/CD</strong></a></td><td id="m-deploy-cicd-claude"><a href="#d-deploy-cicd-claude"><strong>L4</strong></a><br><strong>Tools:</strong> Claude Ship PR Steward (beta), <code>/ship</code>/<code>/steward</code>, <code>claude-code-action</code>, hooks<br><strong>Loop:</strong> PR fail/conflict/feedback → steward fixes → push until green</td><td id="m-deploy-cicd-antigravity"><a href="#d-deploy-cicd-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> headless <code>agy -p</code>/<code>--print</code>, permission allowlists<br><strong>Loop:</strong> CI invokes agent → stdout/JSON → job fail/pass</td><td id="m-deploy-cicd-copilot"><a href="#d-deploy-cicd-copilot"><strong>L4</strong></a><br><strong>Tools:</strong> <code>/pr fix ci</code>, <code>/pr auto</code>, Agent Merge (app + github.com PR)<br><strong>Loop:</strong> fail/conflict → diagnose logs → push → loop green</td><td id="m-deploy-cicd-codex"><a href="#d-deploy-cicd-codex"><strong>L3</strong></a><br><strong>Tools:</strong> <code>openai/codex-action@v1</code>, <code>codex exec</code><br><strong>Loop:</strong> workflow step → prompt → patch/review out</td><td id="m-deploy-cicd-grok"><a href="#d-deploy-cicd-grok"><strong>L3</strong></a><br><strong>Tools:</strong> headless <code>grok -p</code> in scripts/CI<br><strong>Loop:</strong> job invokes agent → output → human owns the workflow</td><td id="m-deploy-cicd-best"><a href="#d-deploy-cicd-best"><strong>L4</strong></a><br><strong>Tools:</strong> Copilot <code>/pr</code>/Agent Merge or Claude Ship PR Steward + Actions<br><strong>Loop:</strong> fail → fix → green (policy still gates)</td></tr><tr><td><a href="#d-deploy-release"><strong>Release</strong></a></td><td id="m-deploy-release-claude"><a href="#d-deploy-release-claude"><strong>L3</strong></a><br><strong>Tools:</strong> Claude Approvals (beta) + policy file; agent-drafted notes<br><strong>Loop:</strong> policy → Claude may approve routine PRs → human/branch rules still gate merge/CD</td><td id="m-deploy-release-antigravity"><a href="#d-deploy-release-antigravity"><strong>L2</strong></a><br><strong>Tools:</strong> agent drafting only<br><strong>Loop:</strong> assistive release text/scripts</td><td id="m-deploy-release-copilot"><a href="#d-deploy-release-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> <code>/pr agentmerge</code> + GitHub auto-merge; Copilot approvals (GA)<br><strong>Loop:</strong> keep green → optional Copilot approve → auto-merge when requirements met</td><td id="m-deploy-release-codex"><a href="#d-deploy-release-codex"><strong>L2</strong></a><br><strong>Tools:</strong> drafting / Action prompts<br><strong>Loop:</strong> assistive only</td><td id="m-deploy-release-grok"><a href="#d-deploy-release-grok"><strong>L2</strong></a><br><strong>Tools:</strong> drafting only<br><strong>Loop:</strong> assistive notes or scripts → human releases</td><td id="m-deploy-release-best"><a href="#d-deploy-release-best"><strong>L4</strong></a><br><strong>Tools:</strong> Agent Merge / Claude Approvals + Datadog Bits Release / Harness<br><strong>Loop:</strong> merge-ready → progressive delivery + telemetry gates</td></tr><tr><td><a href="#d-deploy-infra"><strong>Infra</strong></a></td><td id="m-deploy-infra-claude"><a href="#d-deploy-infra-claude"><strong>L2</strong></a><br><strong>Tools:</strong> IaC authoring via agent edits<br><strong>Loop:</strong> write Terraform/K8s → human apply</td><td id="m-deploy-infra-antigravity"><a href="#d-deploy-infra-antigravity"><strong>L2</strong></a><br><strong>Tools:</strong> IaC authoring<br><strong>Loop:</strong> write → human apply</td><td id="m-deploy-infra-copilot"><a href="#d-deploy-infra-copilot"><strong>L2</strong></a><br><strong>Tools:</strong> IaC authoring<br><strong>Loop:</strong> write → human apply</td><td id="m-deploy-infra-codex"><a href="#d-deploy-infra-codex"><strong>L2</strong></a><br><strong>Tools:</strong> IaC authoring<br><strong>Loop:</strong> write → human apply</td><td id="m-deploy-infra-grok"><a href="#d-deploy-infra-grok"><strong>L2</strong></a><br><strong>Tools:</strong> IaC authoring via edits<br><strong>Loop:</strong> write → human apply</td><td id="m-deploy-infra-best"><a href="#d-deploy-infra-best"><strong>L3</strong></a><br><strong>Tools:</strong> Spacelift/Harness + agent-written IaC<br><strong>Loop:</strong> agent writes → platform applies w/ policy</td></tr><tr><td rowspan="3"><strong><a href="#deep-dive-maintain">Maintain</a></strong></td><td><a href="#d-maintain-monitor"><strong>Monitor</strong></a></td><td id="m-maintain-monitor-claude"><a href="#d-maintain-monitor-claude"><strong>L2</strong></a><br><strong>Tools:</strong> Claude Tag + monitoring connectors; scheduled tasks; channels (preview)<br><strong>Loop:</strong> alert/schedule → triage summary → human owns dashboards</td><td id="m-maintain-monitor-antigravity"><a href="#d-maintain-monitor-antigravity"><strong>L2</strong></a><br><strong>Tools:</strong> <code>/schedule</code>, <code>/automation</code> digests (not APM)<br><strong>Loop:</strong> cron prompt → agent summary → human interprets</td><td id="m-maintain-monitor-copilot"><a href="#d-maintain-monitor-copilot"><strong>L1</strong></a><br><strong>Tools:</strong> repo automations ≠ APM<br><strong>Loop:</strong> event→task, not live service health</td><td id="m-maintain-monitor-codex"><a href="#d-maintain-monitor-codex"><strong>L1</strong></a><br><strong>Tools:</strong> no first-party watcher<br><strong>Loop:</strong> external tools required</td><td id="m-maintain-monitor-grok"><a href="#d-maintain-monitor-grok"><strong>L1</strong></a><br><strong>Tools:</strong> no first-party watcher (session scheduler ≠ APM)<br><strong>Loop:</strong> external tools required</td><td id="m-maintain-monitor-best"><a href="#d-maintain-monitor-best"><strong>L4</strong></a><br><strong>Tools:</strong> Datadog Bits (+ Bits Release preview)<br><strong>Loop:</strong> detect → investigate; change↔health / progressive rollout</td></tr><tr><td><a href="#d-maintain-incident"><strong>Incident response</strong></a></td><td id="m-maintain-incident-claude"><a href="#d-maintain-incident-claude"><strong>L2</strong></a><br><strong>Tools:</strong> Claude Tag, scheduled tasks, channels (preview), <code>claude-code-action</code><br><strong>Loop:</strong> Slack/alert → diagnose → draft PR → human deploy</td><td id="m-maintain-incident-antigravity"><a href="#d-maintain-incident-antigravity"><strong>L2</strong></a><br><strong>Tools:</strong> <code>/goal</code>, <code>/boost</code>, <code>/automation</code> (no on-call product)<br><strong>Loop:</strong> ad-hoc agent triage → human owns escalation</td><td id="m-maintain-incident-copilot"><a href="#d-maintain-incident-copilot"><strong>L2</strong></a><br><strong>Tools:</strong> automations, assign cloud agent, security campaigns<br><strong>Loop:</strong> event/issue → cloud agent PR</td><td id="m-maintain-incident-codex"><a href="#d-maintain-incident-codex"><strong>L2</strong></a><br><strong>Tools:</strong> Cloud tasks, Action, MCP<br><strong>Loop:</strong> context in → investigate → PR</td><td id="m-maintain-incident-grok"><a href="#d-maintain-incident-grok"><strong>L2</strong></a><br><strong>Tools:</strong> human-started session; <code>/goal</code> when enabled<br><strong>Loop:</strong> ad-hoc triage → draft fix → human deploys</td><td id="m-maintain-incident-best"><a href="#d-maintain-incident-best"><strong>L4</strong></a><br><strong>Tools:</strong> Datadog Bits Remediation, PagerDuty Paige<br><strong>Loop:</strong> alert → investigate → approve remediate → verify</td></tr><tr><td><a href="#d-maintain-debt"><strong>Debt / refactor</strong></a></td><td id="m-maintain-debt-claude"><a href="#d-maintain-debt-claude"><strong>L3</strong></a><br><strong>Tools:</strong> cloud scheduled tasks (<code>/schedule</code>/routines, research preview), <code>claude-code-action</code> cron<br><strong>Loop:</strong> schedule/event → audit → PR → human review</td><td id="m-maintain-debt-antigravity"><a href="#d-maintain-debt-antigravity"><strong>L3</strong></a><br><strong>Tools:</strong> <code>/automation</code> sidecars, <code>/schedule</code>, <code>agy -p</code> headless<br><strong>Loop:</strong> cron/automation → agent → PR</td><td id="m-maintain-debt-copilot"><a href="#d-maintain-debt-copilot"><strong>L3</strong></a><br><strong>Tools:</strong> automations, Agentic Workflows (GA)<br><strong>Loop:</strong> schedule/event → agent → PR</td><td id="m-maintain-debt-codex"><a href="#d-maintain-debt-codex"><strong>L3</strong></a><br><strong>Tools:</strong> ChatGPT/Codex scheduled tasks, <code>openai/codex-action</code> cron; Security Cloud (preview)<br><strong>Loop:</strong> schedule → agent → PR</td><td id="m-maintain-debt-grok"><a href="#d-maintain-debt-grok"><strong>L2</strong></a><br><strong>Tools:</strong> in-session scheduler; user-wired <code>grok -p</code> cron<br><strong>Loop:</strong> human sets a schedule → agent → human merges</td><td id="m-maintain-debt-best"><a href="#d-maintain-debt-best"><strong>L3</strong></a><br><strong>Tools:</strong> Devin automations + Copilot or Codex sweeps<br><strong>Loop:</strong> proactive debt/vuln PRs → human merge</td></tr></tbody>
</table>
</div>

---

## Deep dive
<a id="deep-dive" name="deep-dive"></a>

Expanded evidence for every matrix cell. Use **↑ matrix cell** to return to the exact matrix cell (`#m-…`).

Each product cell uses: **Tools** · **Mechanic** · **Human role** · **Why this level** · **Vs peers (one line)** · **Watch-outs** · **Gap to full autonomy** · **Sources**. Child-stage intros cover the L5 bar, playbook mapping where relevant, and **How to read this row**.

<a id="deep-dive-plan"></a>

### Plan

<a id="d-plan-intent"></a>

#### Intent / intake

What “good” looks like at L5: unattended capture from ideas/tickets/alerts → committed intent artifact → automatic handoff to Design **without** a human starting each cycle (still rare).

Playbook mapping: Stage 1 — `intent.md` (methodology unless a product ships the same loop).

**How to read this row:** Use it to judge whether a product **captures and commits upstream intent** before Design—not how well it plans or implements code.

<h5 id="d-plan-intent-claude">Claude Code — <strong>L2</strong> · <a href="#m-plan-intent-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Claude.ai / Cowork brainstorm for non-engineers; **Claude Tag**; MCP to issue trackers; optional committed `intent.md` per [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) (**methodology**, not a Claude Code command) |
| **Mechanic** | 1) Originator describes problem in chat, Tag, or tracker-linked session. 2) Claude drafts proto-intent. 3) Human/PO corrects scope and success criteria. 4) Commit or share artifact for Design. 5) Design consumes accepted intent (no first-party “intake queue”). |
| **Human role** | Owns intake quality, stakeholder alignment, and accept/reject into Design; wires MCP to trackers if used |
| **Why this level** | Drafting via chat/Tag/MCP is real but intake stays human-started and unwired—**L2** partial automation, not **L3** issue-to-agent productization. |
| **Vs peers (one line)** | Weaker than **Copilot** (issue→agent) and **Best** (Linear/Notion intake products); stronger than **Grok Build/Codex** on non-engineer brainstorm + Tag. |
| **Watch-outs** | `intent.md` is **methodology**, not a built-in command; MCP wiring is custom; cloud scheduled tasks are preview where cited elsewhere |
| **Gap to full autonomy** | No productized unattended pipeline from raw customer signal → approved intent home |
| **Sources** | [Claude Tag](https://claude.com/docs/en/claude-tag), [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook), [MCP](https://code.claude.com/docs/en/mcp) |

<h5 id="d-plan-intent-antigravity">Antigravity — <strong>L2</strong> · <a href="#m-plan-intent-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/grill-me` interviews; App **voice mode** (Gemini Live) / intake; rules; MCP |
| **Mechanic** | 1) Human describes problem in App/CLI (typed or voice). 2) `/grill-me` or agent asks clarifying questions. 3) Notes or artifact captures narrowed problem. 4) Human routes output to backlog or Design. 5) No org-wide intent repository ships with the product. |
| **Human role** | Starts every intake cycle, accepts synthesis, and owns backlog routing; configures rules/MCP |
| **Why this level** | Interview-style intake (incl. voice) is useful but conversational and HITL—no first-party ticket→intent product—**L2** partial automation. |
| **Vs peers (one line)** | Stronger than **Codex/Grok Build** on structured `/grill-me` interviews; weaker than **Copilot** GitHub issue flow and **Best** work-management agents. |
| **Watch-outs** | No dedicated intent PRD product; voice/App intake depends on human to open the session; Gemini Live does not create a ticket system |
| **Gap to full autonomy** | No documented autonomous CRM/ticket → intent synthesis |
| **Sources** | [CLI reference](https://antigravity.google/docs/cli/reference/), [Rules](https://antigravity.google/docs/rules/) |

<h5 id="d-plan-intent-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-plan-intent-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | GitHub issues / Agents tab; Research plan iterate; app/CLI sessions |
| **Mechanic** | 1) Human opens or assigns a GitHub issue or agent task. 2) Agent gathers repo/issue context. 3) Research plan iterate produces a plan for approval. 4) Human approves before implement. 5) Intent lives in the issue/plan, not a separate PRD suite. |
| **Human role** | Opens/assigns work, approves research/plan output, and owns issue quality; **Copilot Workspace TP sunset — not scored** |
| **Why this level** | GitHub-native issue→agent→plan is a common HITL path with meaningful automation—**L3**; still not unattended intake. |
| **Vs peers (one line)** | Stronger on **repo-linked intake** than Claude/Grok Build/Codex; weaker than **Best** for non-GitHub stakeholders and rich PRD capture. |
| **Watch-outs** | Workspace not scored; plan approval gate blurs Plan intent vs Build implement; not a general PRD system |
| **Gap to full autonomy** | Strong GitHub-native intake; not a general PRD/intent system |
| **Sources** | [Kick off a task](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/kick-off-a-task), [Research/plan/iterate](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/research-plan-iterate) |

<h5 id="d-plan-intent-codex">Codex — <strong>L2</strong> · <a href="#m-plan-intent-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | CLI/App/Cloud task prompt; MCP if configured |
| **Mechanic** | 1) Human states goal in a session or Cloud task. 2) Codex explores context (repo, tools). 3) Human steers scope in chat. 4) No first-party intake UI captures stakeholders. 5) Intent remains conversational until the human acts elsewhere. |
| **Human role** | Brings the intent, defines success, and any ticket/PRD discipline outside Codex |
| **Why this level** | Assistive exploration only—no intake product—**L2** thin automation via prompt. |
| **Vs peers (one line)** | Comparable to **Grok Build** (human-brought intent); weaker than **Copilot** issues and **Best** capture tools. |
| **Watch-outs** | MCP does not count as built-in intake; Cloud tasks still need a human-authored goal |
| **Gap to full autonomy** | Conversational only |
| **Sources** | [CLI](https://learn.chatgpt.com/docs/codex/cli) |

<h5 id="d-plan-intent-grok">Grok Build — <strong>L2</strong> · <a href="#m-plan-intent-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Prompt; `/voice`; MCP if the team wires a tracker. No ticket or PRD product. |
| **Mechanic** | 1) A person states the problem in the TUI. 2) Grok may ask clarifying questions. 3) The person refines. 4) Work continues into Plan mode or a build. 5) No first-party intake queue ships. |
| **Human role** | Owns discovery and brings intent into the session. |
| **Why this level** | Questions and voice help, and intake stays human-started — **L2**. |
| **Vs peers (one line)** | Same band as **Codex**. Weaker than **Copilot** issue→agent and **Best** Linear/Notion. |
| **Watch-outs** | Voice is dictation/conversation, not a PRD. Plan mode is the Build planning row, not intake. |
| **Gap to full autonomy** | No unattended path from a customer signal to an approved intent home. |
| **Sources** | [Overview](https://docs.x.ai/build/overview), [Modes](https://docs.x.ai/build/modes-and-commands) |

<h5 id="d-plan-intent-best">Best-in-class — <strong>L4</strong> · <a href="#m-plan-intent-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Linear Agent** / **Notion AI**; playbook-style `intent.md` home (**methodology** when not in the PM tool) |
| **Mechanic** | 1) Request captured in Linear/Notion (or similar). 2) Agent synthesizes summary and fields. 3) PO refines priority and scope. 4) Committed record hands off to Design/spec. 5) Human still judges product tradeoffs. |
| **Human role** | PO refinement, prioritization, and acceptance; agent does not own product judgment |
| **Why this level** | Strong capture/synthesize loop in purpose-built PM surfaces with agent assist—**L4** with human approval, not documented **L5** unattended intake. |
| **Vs peers (one line)** | Stronger than all five coding-agent columns on **stakeholder-facing intake**; playbook `intent.md` remains methodology unless the team adopts it. |
| **Watch-outs** | Best column is a thought experiment; `intent.md` from playbook is **methodology**, not Linear/Notion product buttons |
| **Gap to full autonomy** | Product judgment remains human |
| **Sources** | [Linear Agent](https://linear.app/docs/linear-agent), [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) |

<a id="d-plan-architecture"></a>

#### Architecture / tech selection

What “good” looks like at L5: policy- and cost-aware tech choices from repo/org constraints → committed architecture record → automatic propagation into spec and implementation plans without a human ratifying each irreversible bet (still rare).

Playbook mapping: structural tradeoffs often appear in `intent.md` / `spec.md` (**methodology**); no separate first-party architecture gate in the playbook.

**How to read this row:** Scores **plan-mode and research surfaces** that propose modules, libraries, and tradeoffs—not org tech-radar or architecture-governance products.

<h5 id="d-plan-architecture-claude">Claude Code — <strong>L3</strong> · <a href="#m-plan-architecture-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Plan mode; high-reasoning models; architecture notes in `CLAUDE.md` / skills |
| **Mechanic** | 1) Enter plan mode with architectural question or spec context. 2) Claude explores repo and constraints in `CLAUDE.md`/skills. 3) Proposes modules, libraries, and tradeoffs grounded in the tree. 4) Human selects or revises options. 5) Chosen approach feeds implement or Design spec updates. |
| **Human role** | Selects irreversible bets, escalates security/cost decisions, and maintains `CLAUDE.md` guidance |
| **Why this level** | Documented plan mode + repo-grounded proposals are a solid HITL loop—**L3**—not autonomous tech-radar enforcement. |
| **Vs peers (one line)** | On par with **Antigravity/Copilot/Grok Build** plan surfaces; weaker than **Best** on automated codebase mapping (e.g. Devin) at scale. |
| **Watch-outs** | Plan mode is a permission/plan gate, not org-wide architecture policy; playbook structure docs are **methodology** |
| **Gap to full autonomy** | No enforceable org tech-radar, cost model, or risk simulation as a built-in product loop |
| **Sources** | [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works), [SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) |

<h5 id="d-plan-architecture-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-plan-architecture-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/plan` Implementation Plan artifacts; model **thinking levels** (Low/Medium/High/Extra on supported Gemini models); optional **Orchestrator** (planner + executor models); rules |
| **Mechanic** | 1) User requests approach for a structural change. 2) Agent embeds modules and tradeoffs in a plan artifact. 3) Human reviews thinking level / Orchestrator output if used. 4) Human accepts or revises the artifact. 5) **Proceed** moves to execution. |
| **Human role** | Accepts plan artifact before execution; configures rules and model settings |
| **Why this level** | First-party `/plan` artifacts with explicit human Proceed—**L3** advisory architecture, not policy-bound auto-selection. |
| **Vs peers (one line)** | Stronger artifact UX than **Codex**; comparable to **Claude/Copilot/Grok Build** plan modes; **Best** may add deeper repo maps. |
| **Watch-outs** | Orchestrator and thinking levels are model-dependent; advisory only—no automated architecture governor |
| **Gap to full autonomy** | Advisory only — not policy-bound autonomous selection |
| **Sources** | [Plan](https://antigravity.google/docs/plan/), [Models / thinking levels](https://antigravity.google/docs/models/), [Rules](https://antigravity.google/docs/rules/) |

<h5 id="d-plan-architecture-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-plan-architecture-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Plan mode; cloud research over the repository |
| **Mechanic** | 1) User scopes a multi-file or architectural change. 2) Copilot researches the repository (cloud/local per surface). 3) Draft plan lists approach and affected areas. 4) Human approves plan before large edits. 5) Implementation follows approved plan. |
| **Human role** | Approves plan; owns architectural decisions and repo policies |
| **Why this level** | Plan/approve before multi-file change matches **L3** HITL architecture assist across GitHub surfaces. |
| **Vs peers (one line)** | Strong **GitHub-native** research; similar depth to **Grok Build plan mode**; no advantage over **Antigravity** on artifact-specific commands. |
| **Watch-outs** | Workspace not scored; cloud vs IDE behavior varies by subscription; not an architecture repository product |
| **Gap to full autonomy** | No org-wide architecture governor product |
| **Sources** | [About agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents) |

<h5 id="d-plan-architecture-codex">Codex — <strong>L3</strong> · <a href="#m-plan-architecture-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Session planning; `AGENTS.md` as soft constraints |
| **Mechanic** | 1) Human states architectural goal. 2) Codex reads `AGENTS.md` and repo context. 3) Proposes design under markdown guidance. 4) Human steers tradeoffs in session. 5) Execution proceeds under permissions. |
| **Human role** | Defines constraints in `AGENTS.md`, steers proposals, approves edits |
| **Why this level** | Soft constraints + in-session planning—**L3**—without a dedicated plan-artifact product like Grok Build/Antigravity. |
| **Vs peers (one line)** | Weaker dedicated plan UX than **Grok Build L4** Build plan row; comparable reasoning assist to **Claude** plan mode. |
| **Watch-outs** | `AGENTS.md` is documentation, not enforced policy; distinguish Plan stage here from Cloud task goals |
| **Gap to full autonomy** | Constraints are documents, not an automated decision system |
| **Sources** | [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md) |

<h5 id="d-plan-architecture-grok">Grok Build — <strong>L3</strong> · <a href="#m-plan-architecture-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Plan mode (`/plan`, Shift+Tab). Edits other than the plan file stay blocked until approval. |
| **Mechanic** | 1) Describe the architectural task. 2) Grok researches the repo. 3) The plan lists approach and files. 4) The person edits or comments. 5) Build starts only after approval (scored on the Build plan row). |
| **Human role** | Answers questions, edits the plan, and accepts the approach. |
| **Why this level** | Codebase-aware planning with a human accept is **L3** for architecture choice. The richer approve-then-build gate is the Build row’s **L4**. |
| **Vs peers (one line)** | Close to **Claude / Antigravity / Copilot** on advisory tradeoffs. Stronger plan file than **Codex** in-session notes. |
| **Watch-outs** | Do not double-count the Build plan **L4** on this row. |
| **Gap to full autonomy** | No product that selects a stack and locks it without a person. |
| **Sources** | [Plan mode](https://x.ai/docs/build/features/plan-mode) |

<h5 id="d-plan-architecture-best">Best-in-class — <strong>L3</strong> · <a href="#m-plan-architecture-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Grok Build/Claude plan agents; **Devin** codebase mapping |
| **Mechanic** | 1) Map systems across the codebase (e.g. Devin-style indexing). 2) Present structural options and dependencies. 3) Human decides irreversible bets. 4) Decision recorded for spec/plan. 5) Coding agents implement under that decision. |
| **Human role** | Decides architecture that locks cost, risk, and operability |
| **Why this level** | Industry best still keeps humans on irreversible bets—**L3** even with strong maps; no documented **L5** auto-selection. |
| **Vs peers (one line)** | Stronger **mapping breadth** than single-vendor agents alone; same **L3** level as scored products because HITL remains universal. |
| **Watch-outs** | Best column combines vendors; Devin and plan agents are separate products with their own gates |
| **Gap to full autonomy** | Industry still HITL for architecture that locks cost and risk |
| **Sources** | [Devin](https://devin.ai/) |

<a id="deep-dive-design"></a>

### Design

<a id="d-design-requirements"></a>

#### Requirements / spec

What “good” looks like at L5: accepted intent → policy-constrained requirements+design `spec.md` → automatic engineering handoff without a human writing the spec (PO still reviews).

Playbook mapping: Stage 2 — requirements and design collapse into `spec.md` (**methodology** unless a product ships the same artifact).

**How to read this row:** Judges **requirements and design spec artifacts** (acceptance, constraints, mocks)—not implementation plans (`plan.md`, Build stage).

<h5 id="d-design-requirements-claude">Claude Code — <strong>L3</strong> · <a href="#m-design-requirements-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Organization **skills** (brand/security/compliance/UX); session drafting; Claude Design (beta) for mocks; playbook `spec.md` (**methodology**) |
| **Mechanic** | 1) Attach accepted intent to a session. 2) Draft requirements + design spec with policy flags from skills. 3) PO reviews flagged concerns. 4) Commit or share `spec.md` (**methodology**). 5) Triggers Build plan mode when the team gates on spec. |
| **Human role** | PO reviews/resolves policy flags; accepts spec into Build |
| **Why this level** | Strong constrained drafting and skills—**L3** HITL; no shipped unattended org-wide Spec CI button. |
| **Vs peers (one line)** | Stronger **policy skills** than generic agents; weaker than **Best** PRD suites; **Claude Design** is beta for mocks only. |
| **Watch-outs** | `spec.md` is **methodology**; Claude Design beta; skills require org setup |
| **Gap to full autonomy** | Spec writing assist is strong; unattended org-wide Spec CI is not a shipped product button |
| **Sources** | [Skills](https://code.claude.com/docs/en/skills), [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) |

<h5 id="d-design-requirements-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-design-requirements-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Rules/skills; `/grill-me`; Implementation Plan / artifacts |
| **Mechanic** | 1) Start from task or intent. 2) Rules constrain exploration (security, style). 3) Agent emits reviewable plan/spec artifact. 4) Human edits artifact. 5) **Proceed** to execution when satisfied. |
| **Human role** | Edits and accepts artifact before execution; maintains rules |
| **Why this level** | Artifacts + rules give a repeatable spec-like loop—**L3**; no requirements-management product. |
| **Vs peers (one line)** | Comparable to **Copilot/Grok Build** plan-as-spec; less PO tooling than **Best** Linear/Notion. |
| **Watch-outs** | Implementation Plan overlaps Build plan stage—read acceptance criteria here, file-level plan under Build |
| **Gap to full autonomy** | No separate requirements-management product |
| **Sources** | [Implementation plan](https://antigravity.google/docs/implementation-plan/), [Artifacts](https://antigravity.google/docs/artifacts/), [Rules](https://antigravity.google/docs/rules/) |

<h5 id="d-design-requirements-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-design-requirements-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Plan mode; Research plan iterate; custom instructions |
| **Mechanic** | 1) Issue or intent enters agent session. 2) Research plan iterate expands context. 3) Draft plan/spec for human review. 4) Human approves. 5) Build/implement follows approval. |
| **Human role** | Approves plan/spec; maintains custom instructions; **Workspace sunset not scored** |
| **Why this level** | Common GitHub path issue→draft→approve—**L3**; not a dedicated PRD platform. |
| **Vs peers (one line)** | Strong **issue-linked** spec drafts; weaker for non-engineering stakeholders vs **Best**. |
| **Watch-outs** | Plan approval gate shared with Build; not a PRD suite; Workspace not scored |
| **Gap to full autonomy** | HITL gate; not a PRD suite |
| **Sources** | [Plan mode](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-plan-mode), [Research/plan/iterate](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/research-plan-iterate) |

<h5 id="d-design-requirements-codex">Codex — <strong>L3</strong> · <a href="#m-design-requirements-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `AGENTS.md`; skills; session drafting |
| **Mechanic** | 1) Human states goal and acceptance hints. 2) Codex drafts design/acceptance notes in-session. 3) Human corrects truth of requirements. 4) Notes may inform edits or external doc. 5) No first-party spec artifact → one-click build. |
| **Human role** | Defines truth of the spec; maintains `AGENTS.md` and skills |
| **Why this level** | Session drafting under markdown constraints—**L3** assist without a spec product surface. |
| **Vs peers (one line)** | Similar to **Grok Build** conversational spec; behind **Best** integrated PRD + design tools. |
| **Watch-outs** | Skills and `AGENTS.md` are customization, not a spec repository |
| **Gap to full autonomy** | No first-party spec artifact → click-build product |
| **Sources** | [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Skills](https://learn.chatgpt.com/docs/customization/overview) |

<h5 id="d-design-requirements-grok">Grok Build — <strong>L3</strong> · <a href="#m-design-requirements-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Plan mode; questions; `AGENTS.md`; skills. |
| **Mechanic** | 1) Clarify scope. 2) Research the repo. 3) The plan doubles as an engineering-facing spec. 4) The person edits it. 5) Approve-to-build is the Build plan row. |
| **Human role** | Edits the plan and owns stakeholder sign-off outside the terminal. |
| **Why this level** | A researched, editable plan is real HITL spec work — **L3**. It is not a PRD product. |
| **Vs peers (one line)** | Same band as **Copilot / Claude** plan-as-spec. Behind **Best** Linear/Notion. |
| **Watch-outs** | A plan file is not a committed `spec.md` unless the team makes it one. |
| **Gap to full autonomy** | Stakeholder sign-off stays human. |
| **Sources** | [Plan mode](https://x.ai/docs/build/features/plan-mode), [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-design-requirements-best">Best-in-class — <strong>L4</strong> · <a href="#m-design-requirements-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Linear/Notion PRD + agent `spec.md` + **Figma Specs** (open beta) / Claude Design |
| **Mechanic** | 1) Intent arrives from Plan tools. 2) Agent drafts PRD/Spec with linked design/code-layer references. 3) PO signs off in PM tool or Spec. 4) Committed artifact hands to engineering agents (MCP). 5) Compliance/judgment escalations stay human. |
| **Human role** | PO sign-off, compliance, and design judgment |
| **Why this level** | Integrated PRD + agent + design refs—**L4** loop with human gate; not documented unattended **L5** spec. |
| **Vs peers (one line)** | Stronger **stakeholder spec home** than IDE agents; playbook `spec.md` is **methodology** when used alongside. |
| **Watch-outs** | Best combines vendors; Figma Specs is open beta; Claude Design/Figma AI have their own terms |
| **Gap to full autonomy** | Judgment/compliance remain human |
| **Sources** | [Linear Agent](https://linear.app/docs/linear-agent), [Figma Specs](https://www.figma.com/specs/), [Figma AI](https://www.figma.com/ai/), [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) |

<a id="d-design-ux"></a>

#### UX

What “good” looks like at L5: design intent → accessible, on-brand UI in code with unattended verify/fix loops against mocks and design tokens (still rare; taste and a11y often human).

Playbook mapping: UX detail and visual acceptance often live in `spec.md` (**methodology**); Figma remains external for most teams.

**How to read this row:** Separates **design authoring** (Figma, etc.) from **agent verify/implement loops** (browser, MCP)—not E2E test scoring (Test stage).

<h5 id="d-design-ux-claude">Claude Code — <strong>L2</strong> · <a href="#m-design-ux-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Claude in Chrome** (browser extension integration); optional Figma/design MCP |
| **Mechanic** | 1) Implement UI in code. 2) Launch with Chrome connected (`claude --chrome` or enabled default). 3) Agent opens the app, reads console/DOM, compares to a mock if provided. 4) Fixes code and re-checks. 5) Login/CAPTCHA can pause for a human. |
| **Human role** | Provides mocks via MCP if used; handles auth walls; owns brand/design systems in Figma |
| **Why this level** | Solid **verification** loop but thin authoring—**L2** partial automation; not a design studio. |
| **Vs peers (one line)** | Stronger verify than **Copilot/Codex**; weaker than **Antigravity**’s browser subagent. **Grok Build** has no first-party design or browser loop. |
| **Watch-outs** | Chrome integration is operability-dependent; Figma MCP is optional wiring, not first-party design |
| **Gap to full autonomy** | Not a design authoring studio; brand systems live elsewhere (Figma) |
| **Sources** | [Chrome](https://code.claude.com/docs/en/chrome) |

<h5 id="d-design-ux-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-design-ux-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Built-in **browser** subagent; `/browser` (Chrome DevTools MCP path); screenshots; session recordings; generative UI artifacts |
| **Mechanic** | 1) Ask in plain language or invoke `/browser`. 2) Subagent playtests flows (click/type). 3) Captures evidence artifacts (screenshots, recordings). 4) Agent fixes code from findings. 5) Human approves browser tools and auth handoffs. |
| **Human role** | Auth handoff; approve browser tools; brand/design systems still external |
| **Why this level** | First-party browser playtest + fix—**L3** meaningful HITL verify loop, not design authoring at **L4**. |
| **Vs peers (one line)** | Stronger **in-product browser** than **Claude Chrome** path for playtest; weaker than **Best** Figma AI for creation. |
| **Watch-outs** | Generative UI artifacts ≠ production design system; recordings aid review, not unattended ship |
| **Gap to full autonomy** | Strong verification loop, not a design authoring studio (Figma remains best-in-class for creation) |
| **Sources** | [Browser use](https://antigravity.google/docs/browser/), [/browser](https://antigravity.google/docs/commands/browser/), [Artifacts](https://antigravity.google/docs/artifacts/) |

<h5 id="d-design-ux-copilot">GitHub Copilot — <strong>L1</strong> · <a href="#m-design-ux-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | No first-party design surface; generic chat / optional MCP |
| **Mechanic** | 1) Human describes UI in chat or issue. 2) Copilot may emit components when prompted. 3) No native browser or Figma loop ships. 4) Verification is manual or via tests elsewhere. 5) Design quality depends on human review. |
| **Human role** | Owns all design direction and visual QA |
| **Why this level** | Assistive text/component emit only—**L1**—per vendor emphasis on coding/PR agents. |
| **Vs peers (one line)** | Weaker than **Antigravity** (browser) and **Claude** (Chrome). **Grok Build** is in the same L1 band. |
| **Watch-outs** | MCP Figma/browser is custom, not scored as built-in; Workspace not scored |
| **Gap to full autonomy** | Missing design product entirely |
| **Sources** | Copilot docs emphasize coding/PR/cloud agents, not UX authoring ([AI tools by phase](https://docs.github.com/en/copilot/concepts/agent-capabilities/choosing-and-delegating-agent-work/ai-tools)). |

<h5 id="d-design-ux-codex">Codex — <strong>L1</strong> · <a href="#m-design-ux-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Optional image input (`codex --image`); MCP possible; no Figma-native product |
| **Mechanic** | 1) Human supplies screenshot or diagram (`--image`). 2) Codex uses image as prompt context. 3) Emits or edits UI code. 4) No first-party visual verify loop. 5) Human checks fit and accessibility. |
| **Human role** | Provides reference images; owns design fidelity and a11y |
| **Why this level** | Image-as-context is assistive only—**L1**—no act/verify design product. |
| **Vs peers (one line)** | Slightly more than **Copilot** via `--image`; far behind **Best** Figma AI. **Grok Build** has no design bridge either. |
| **Watch-outs** | MCP does not count as native UX; image input ≠ interactive design tool |
| **Gap to full autonomy** | No design authoring surface |
| **Sources** | [CLI](https://learn.chatgpt.com/docs/codex/cli) |

<h5 id="d-design-ux-grok">Grok Build — <strong>L1</strong> · <a href="#m-design-ux-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | None first-party for design or browser verification. The agent can write UI code when asked. A Figma MCP would be custom wiring. |
| **Mechanic** | 1) A person describes the UI. 2) Grok emits components if prompted. 3) There is no design-tool read or browser playtest in the docs checked. |
| **Human role** | Designs in another tool and checks the result. |
| **Why this level** | Assistive text and code only — **L1**. No act/verify loop against a design source or a browser. |
| **Vs peers (one line)** | With **Copilot** and **Codex** on this child. Behind **Antigravity**’s browser subagent and **Best** Figma. |
| **Watch-outs** | Custom MCP does not raise this score. Image tools are not a design system. |
| **Gap to full autonomy** | No first-party design bridge or browser verify loop. |
| **Sources** | [Overview](https://docs.x.ai/build/overview), [Grok Build](https://x.ai/cli) |

<h5 id="d-design-ux-best">Best-in-class — <strong>L4</strong> · <a href="#m-design-ux-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Figma AI / Figma Make** (local-code beta); **Specs** + **code layers** (open beta); MCP / `figma-spec` skill into coding agents |
| **Mechanic** | 1) Generate or explore UI directions in Figma. 2) Human polishes layout and tokens; optional code layer for interactive check. 3) Spec / prototype / code-backed handoff. 4) IDE agent ingests via MCP where configured. 5) Brand, a11y, and taste remain human. |
| **Human role** | Brand, accessibility, and product taste; approves ship-ready UI |
| **Why this level** | Strong create→handoff with agents—**L4** with human polish; not unattended **L5**. |
| **Vs peers (one line)** | Stronger **authoring** than coding-agent columns; **Antigravity/Claude** win on in-agent verify without Figma. |
| **Watch-outs** | Specs / code layers / Make local-code are beta surfaces—confirm plan entitlement; MCP handoff is integration, not single vendor |
| **Gap to full autonomy** | Brand, accessibility, and product taste remain human |
| **Sources** | [Figma AI](https://www.figma.com/ai/), [Figma Make](https://www.figma.com/blog/figma-make-now-on-your-local-code/), [Specs](https://www.figma.com/specs/), [Guide to Specs](https://help.figma.com/hc/en-us/articles/44049066011671-Guide-to-Specs-in-Figma) |

<a id="d-design-api"></a>

#### API / schema

What “good” looks like at L5: contract-first schema change → consumer contract tests pass in CI → merge and publish breaking-change policy without human review for routine evolution (still rare for cross-service fleets).

Playbook mapping: API and data shapes are often documented in `spec.md` (**methodology**); enforcement is usually repo CI, not agent SKU.

**How to read this row:** Scores in-repo **draft + verify** of OpenAPI/GraphQL/SQL/migrations—not API gateway or enterprise catalog products.

<h5 id="d-design-api-claude">Claude Code — <strong>L3</strong> · <a href="#m-design-api-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agent file edits; OpenAPI/GraphQL/SQL migrations; `CLAUDE.md` / skills |
| **Mechanic** | 1) Prompt for API or DB shape. 2) Draft schemas, handlers, migrations in repo. 3) Run typecheck/tests via agent shell. 4) Human reviews PR for breaking changes. 5) Merge when satisfied. |
| **Human role** | Reviews breaking changes, versioning, and cross-team contracts |
| **Why this level** | Standard coding-agent draft+test loop—**L3**—same pattern as peers; no governance product. |
| **Vs peers (one line)** | On par with **Antigravity/Copilot/Codex/Grok Build**; **Best** adds explicit contract-test CI emphasis. |
| **Watch-outs** | Skills/`CLAUDE.md` guide style but do not enforce org API catalog; multi-service policy is human |
| **Gap to full autonomy** | No built-in multi-service contract governance or unattended API platform ownership |
| **Sources** | [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works) |

<h5 id="d-design-api-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-design-api-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agent file tools; project rules (`AGENTS.md` / `GEMINI.md`) |
| **Mechanic** | 1) Prompt for API/DB shape. 2) Draft schemas, handlers, migrations. 3) Verify via project tests/typecheck. 4) Human reviews PR. 5) Iterate on failures. |
| **Human role** | Approves contract changes and migration risk |
| **Why this level** | File tools + rules—**L3**—mirrors other coding agents; no first-party API platform. |
| **Vs peers (one line)** | Equivalent to **Claude/Copilot/Grok Build** on this child; rules add consistency, not autonomy. |
| **Watch-outs** | `GEMINI.md`/`AGENTS.md` are soft constraints; distinguish from Antigravity `/plan` gates |
| **Gap to full autonomy** | No built-in multi-service contract governance or unattended API platform ownership |
| **Sources** | [Rules](https://antigravity.google/docs/rules/), [Features](https://antigravity.google/docs/features/) |

<h5 id="d-design-api-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-design-api-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | IDE/cloud coding agents; repo conventions |
| **Mechanic** | 1) Prompt for API/DB shape in agent session. 2) Draft schemas and handlers. 3) Run tests in sandbox/local. 4) Open PR. 5) Human merges with review. |
| **Human role** | PR review for breaking API and migration safety |
| **Why this level** | Documented agent edit/test/PR path—**L3**—consistent across GitHub surfaces. |
| **Vs peers (one line)** | Same **L3** band as other agents; cloud sandbox helps run tests, not contract governance. |
| **Watch-outs** | Custom instructions help conventions, not automated consumer notification |
| **Gap to full autonomy** | No built-in multi-service contract governance or unattended API platform ownership |
| **Sources** | [About agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents) |

<h5 id="d-design-api-codex">Codex — <strong>L3</strong> · <a href="#m-design-api-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | CLI/Cloud agents; [`AGENTS.md`](https://learn.chatgpt.com/docs/agent-configuration/agents-md.md) |
| **Mechanic** | 1) State API/DB goal. 2) Draft schemas and migrations in worktree/cloud env. 3) Run tests. 4) Propose PR. 5) Human reviews breaking impact. |
| **Human role** | Merge authority and cross-service alignment |
| **Why this level** | Cloud/local agent with `AGENTS.md`—**L3**—no differentiated API SKU vs peers. |
| **Vs peers (one line)** | Comparable to **Copilot/Claude**; **Best** row highlights dedicated contract suites in CI. |
| **Watch-outs** | Permissions gate destructive migrations; not an API registry |
| **Gap to full autonomy** | No built-in multi-service contract governance or unattended API platform ownership |
| **Sources** | [CLI](https://learn.chatgpt.com/docs/codex/cli) |

<h5 id="d-design-api-grok">Grok Build — <strong>L3</strong> · <a href="#m-design-api-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | File edits; shell; `AGENTS.md`. |
| **Mechanic** | 1) Prompt for the API or schema change. 2) Grok edits handlers and migrations. 3) Runs tests. 4) The person reviews the diff. 5) Fix on failure. |
| **Human role** | Reviews breaking changes and tells consumers. |
| **Why this level** | The same edit → test → review pattern as the other agents — **L3**. |
| **Vs peers (one line)** | Same tier as **Claude / Antigravity / Copilot / Codex**. No API-governance product. |
| **Watch-outs** | `AGENTS.md` is local convention, not a contract registry. |
| **Gap to full autonomy** | No multi-service contract governance. |
| **Sources** | [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-design-api-best">Best-in-class — <strong>L3</strong> · <a href="#m-design-api-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Coding agents + OpenAPI-aware contract tests (schemathesis / pact-style suites) |
| **Mechanic** | 1) Agent drafts schema/handlers. 2) Contract tests run in CI against OpenAPI/Pact baselines. 3) Failures block merge. 4) Human approves intentional breaking changes. 5) Publish when green. |
| **Human role** | Approves breaking multi-service changes and consumer rollouts |
| **Why this level** | Best practice still **L3** HITL for breaking fleet changes—even with contract CI—not documented **L5**. |
| **Vs peers (one line)** | Stronger **CI contract discipline** than agent alone; agent vendors tie on draft mechanics. |
| **Watch-outs** | schemathesis/Pact are ecosystem tools, not a single “Best” SKU; thought-experiment column |
| **Gap to full autonomy** | Industry still HITL for breaking multi-service API changes |
| **Sources** | Ecosystem contract testing (e.g. [schemathesis](https://schemathesis.readthedocs.io/), [Pact](https://docs.pact.io/)) plus any **L3** coding agent from this matrix—thought-experiment column, not one SKU |

<a id="deep-dive-build"></a>

### Build


<a id="d-build-plan"></a>

#### Implementation plan

What “good” looks like at **L5**: approved `spec.md` → unattended codebase-aware `plan.md` (files, order, tests, risks) → policy hooks auto-start implement with engineer accountability only on exceptions.

Playbook mapping: Stage 3 — [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) commits `plan.md` **before** edits; Review stays scored under Build in this comparison (not Deploy).

**How to read this row:** Levels reward **first-party plan-before-code** surfaces and a repeatable accept→implement handoff—not raw coding strength once edits begin.

<h5 id="d-build-plan-claude">Claude Code — <strong>L3</strong> · <a href="#m-build-plan-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/plan` / plan permission mode; `CLAUDE.md` + skills; playbook `plan.md` commit (**methodology**, not a built-in command); MCP optional |
| **Mechanic** | 1) Enter plan permission mode with spec/intent. 2) Explore repo **without** applying edits. 3) Draft plan (files, order, tests, risks). 4) Engineer iterates and accepts. 5) Switch to implement; refresh `plan.md` if execution drifts. |
| **Human role** | Accepts or revises the plan before code; escalates high-risk or ambiguous plans. |
| **Why this level** | **L3:** Plan mode is a documented product gate (read-only explore → editable plan → implement), but docs do not describe org-wide unattended plan→merge without human accept. |
| **Vs peers (one line)** | Stronger dedicated plan mode than Codex session planning; weaker saved-plan UX than Grok Build **L4** plan mode. |
| **Watch-outs** | Playbook `plan.md` is methodology—teams commit it manually; plan mode ≠ Autopilot for the whole Build loop. |
| **Gap to full autonomy** | Unattended spec→plan→implement with policy-only exceptions and no human accept gate. |
| **Sources** | [Permission modes / plan](https://code.claude.com/docs/en/permission-modes), [How Claude Code works](https://code.claude.com/docs/en/how-claude-code-works), [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) |

<h5 id="d-build-plan-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-build-plan-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/plan`; Implementation Plan artifacts; `/goal`; project rules (`AGENTS.md` / `GEMINI.md`) |
| **Mechanic** | 1) Explore codebase and constraints. 2) Emit an Implementation Plan artifact (approach, files, steps). 3) Human comments or edits the artifact. 4) **Proceed** to execution. 5) Agent updates plan/artifacts if scope shifts. |
| **Human role** | Edits and explicitly proceeds past the plan artifact before large edits. |
| **Why this level** | **L3:** First-party `/plan` + plan artifacts document a repeatable HITL gate; execution still starts only after human Proceed. |
| **Vs peers (one line)** | Comparable artifact gate to Claude plan mode; behind Grok Build on a hard edit-block until approve. Grok Build docs checked here do not show cloud plan handoff. |
| **Watch-outs** | Plan artifacts are session artifacts—not the playbook’s committed `plan.md` unless the team adds that discipline. |
| **Gap to full autonomy** | Automatic plan synthesis and implement kickoff without Proceed/comment review. |
| **Sources** | [Implementation plan](https://antigravity.google/docs/implementation-plan/), [Plan](https://antigravity.google/docs/plan/), [Artifacts](https://antigravity.google/docs/artifacts/), [Goal](https://antigravity.google/docs/commands/goal/) |

<h5 id="d-build-plan-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-build-plan-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Copilot app / IDE / CLI **Plan mode**; Autopilot after plan approval |
| **Mechanic** | 1) Start session from issue or prompt in Plan mode. 2) Agent drafts implementation plan. 3) Human approves the plan. 4) Agent implements (Autopilot reduces mid-flight prompts). 5) Open PR for review. |
| **Human role** | Approves the plan; owns issue assignment and merge. **Copilot Workspace TP ended 2025-05-30 — not scored.** |
| **Why this level** | **L3:** Plan mode is documented across surfaces with an explicit approve-before-implement loop; not unattended plan→PR without approval. |
| **Vs peers (one line)** | Tighter GitHub issue→plan→PR story than Codex or Grok Build for GitHub-centric teams; a softer edit-gate than Grok Build **L4** plan mode. |
| **Watch-outs** | Autopilot changes prompt frequency, not merge authority; plan quality depends on repo context and instructions. |
| **Gap to full autonomy** | Approved plan auto-runs to merge-ready PR with no human plan gate or PR review policy. |
| **Sources** | [Plan mode](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-plan-mode), [About agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents) |

<h5 id="d-build-plan-codex">Codex — <strong>L3</strong> · <a href="#m-build-plan-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | In-session planning; `AGENTS.md`; CLI/App/Cloud permissions |
| **Mechanic** | 1) State goal in a Codex session (local or Cloud). 2) Explore repo under read/plan permissions. 3) Align on approach in conversation (no dedicated plan artifact UI). 4) Human steers constraints via `AGENTS.md`. 5) Edit/run under configured permissions. |
| **Human role** | Steers planning in chat; sets permission boundaries; no separate plan-approve button like Copilot Plan mode. |
| **Why this level** | **L3:** Meaningful explore→plan→act in one session, but weaker first-class plan artifact and accept UX than Claude/Antigravity/Grok Build. |
| **Vs peers (one line)** | Behind Grok Build and Antigravity on editable plan artifacts; comparable to Claude when teams enforce playbook `plan.md` manually. |
| **Watch-outs** | Planning is conversational—easy to skip explicit plan review if discipline slips. |
| **Gap to full autonomy** | First-class committed plan file + unattended implement kickoff from Cloud/CLI. |
| **Sources** | [CLI](https://learn.chatgpt.com/docs/codex/cli), [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |

<h5 id="d-build-plan-grok">Grok Build — <strong>L4</strong> · <a href="#m-build-plan-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Plan mode; session plan file; approve (`a`), request changes (`s`), line comments (`c`). |
| **Mechanic** | 1) Enter `/plan` or Shift+Tab, or Grok enters plan mode on an ambiguous task. 2) It researches without editing product files. 3) It writes an editable plan. 4) The person comments or revises. 5) Approve starts the build. Auto and always-approve do not skip this review. |
| **Human role** | Answers questions, edits the plan, and explicitly approves the build. |
| **Why this level** | **L4:** The edit gate until approval is a documented plan → accept → build loop. It is not unattended (**L5**). There is no cloud handoff of the plan in the docs checked. |
| **Vs peers (one line)** | Stronger accept-then-build gate than **Codex** in-session planning and the **L3** plan modes. **Antigravity** also has a plan artifact and a human Proceed. |
| **Watch-outs** | The plan lives in the session directory. Bash can still write files; plan mode blocks edit tools, not the shell. No Projects library or cloud plan handoff was documented. |
| **Gap to full autonomy** | Spec in → unattended plan → auto-start implement and PR with policy-only touchpoints. |
| **Sources** | [Plan mode](https://x.ai/docs/build/features/plan-mode), [Modes](https://docs.x.ai/build/modes-and-commands) |

<h5 id="d-build-plan-best">Best-in-class — <strong>L4</strong> · <a href="#m-build-plan-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Grok Build plan mode + playbook-style `plan.md` gate before implement |
| **Mechanic** | 1) Approved `spec.md` from Design. 2) Codebase-aware plan (Grok Build plan mode or equivalent). 3) Commit/share `plan.md` per playbook discipline. 4) Human accept. 5) Implement with coding agent. |
| **Human role** | Accepts plan and owns accountability; playbook gate is organizational, not a single vendor SKU. |
| **Why this level** | **L4:** Combines Grok Build’s approve-then-build plan gate with explicit pre-edit artifact discipline—still not documented as fully unattended L5. |
| **Vs peers (one line)** | Same ceiling as Grok Build plan mode; encodes playbook Stage 3 that individual products do not ship as one button. |
| **Watch-outs** | `plan.md` commit is methodology; teams must enforce it—no “Best” product bundle. |
| **Gap to full autonomy** | Policy-driven auto-accept of plans and auto-start implement across repos without human sign-off. |
| **Sources** | [Plan mode](https://x.ai/docs/build/features/plan-mode), [AI-native SDLC playbook](https://claude.com/resources/articles/the-ai-native-sdlc-playbook) |

<a id="d-build-implement"></a>

#### Implement

What “good” looks like at **L5**: delegated ticket/spec → agent edits, runs tests, and opens a merge-ready PR in a real environment **without** human mid-loop intervention (still rare in public docs).

**How to read this row:** Levels measure the **edit → run → verify → PR** loop breadth (surfaces, cloud, subagents)—not whether bots can merge without humans (that is Review/Release).

<h5 id="d-build-implement-claude">Claude Code — <strong>L4</strong> · <a href="#m-build-implement-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Terminal; VS Code/JetBrains; Desktop; Web; subagents; cloud sessions; `/goal`; `/ship` (PR handoff); `CLAUDE.md`; MCP |
| **Mechanic** | 1) Set goal (`/goal` or prompt) with repo context. 2) Gather context (read, search, subagents). 3) Edit files and run commands/tests. 4) Verify via hooks/tests/`/goal` completion criteria. 5) Commit and optional PR via `/ship`. |
| **Human role** | Interrupts, approves risky commands, and owns merge; configures permissions and hooks. |
| **Why this level** | **L4:** Multi-surface agent with tool loop, verification hooks, and PR path is among the strongest documented implement loops; docs still expect human/policy review, not L5 unattended shipping. |
| **Vs peers (one line)** | Comparable to Copilot cloud; Grok Build matches the local loop without a documented cloud VM. `/ship` tightens PR handoff vs pure IDE-only agents. |
| **Watch-outs** | Cloud and Ship features have plan/tier constraints; `/ship` is Build handoff—PR Steward (Deploy) is separate beta. |
| **Gap to full autonomy** | Documented unattended ticket→green PR→merge without human interruption or approval. |
| **Sources** | [Overview](https://code.claude.com/docs/en/overview), [How it works](https://code.claude.com/docs/en/how-claude-code-works), [Goal](https://code.claude.com/docs/en/goal), [`/ship`](https://code.claude.com/docs/en/ship-command) |

<h5 id="d-build-implement-antigravity">Antigravity — <strong>L4</strong> · <a href="#m-build-implement-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | App; CLI `agy`; IDE extensions; Python SDK; Gemini 4 Carbon/Hydrogen/Neon + **Orchestrator**; async subagents; Git worktrees; artifacts; optional browser; import MCP/skills from Claude/Codex/Grok Build |
| **Mechanic** | 1) Accept task from plan or prompt (model/Orchestrator pairing as configured). 2) Tool use (files, shell, optional browser). 3) Produce diffs and verification artifacts. 4) Iterate from human or agent feedback. 5) Parallel subagents for background work when scoped. |
| **Human role** | Reviews artifacts/diffs; merges; approves browser and elevated tools; picks model SKUs. |
| **Why this level** | **L4:** Documented multi-surface agent with subagents, worktrees, and artifact-backed verify loop; merge remains HITL. Model SKUs alone are not a new autonomy product. |
| **Vs peers (one line)** | Browser + artifact UX can exceed Copilot on verification visibility; no GitHub-native cloud agent story like Copilot in the cloud. |
| **Watch-outs** | Headless `agy -p` is CI-oriented—local implement still needs human acceptance of work; Carbon/Neon are model choices, not L5 buttons. |
| **Gap to full autonomy** | Unattended implement from ticket to merge-ready PR without artifact review. |
| **Sources** | [Product](https://antigravity.google/), [Features](https://antigravity.google/docs/features/), [CLI reference](https://antigravity.google/docs/cli/reference/) |

<h5 id="d-build-implement-copilot">GitHub Copilot — <strong>L4</strong> · <a href="#m-build-implement-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Copilot app; CLI; IDE agent mode; **Copilot in the cloud**; Interactive · Plan · Autopilot modes; `/delegate` |
| **Mechanic** | 1) Delegate issue or task (local or cloud). 2) Agent edits and runs tests in configured environment. 3) Iterate until tests/context satisfied (Autopilot reduces prompts). 4) Open PR. 5) Human reviews and merges. |
| **Human role** | Delegates work; reviews PR; repo policies and branch protection remain human/accountable. |
| **Why this level** | **L4:** First-party cloud + IDE agent with documented edit/test→PR loop; not L5 because accountability and merge gates stay on the human/GitHub side. |
| **Vs peers (one line)** | Strongest GitHub-native delegate path; similar loop depth to Claude’s cloud path. Grok Build matches the local loop and does not document a GitHub cloud delegate. |
| **Watch-outs** | Cloud rollout and org policies gate who can delegate; **Workspace not scored.** |
| **Gap to full autonomy** | Unattended issue→implement→green CI→merge with no human delegate step. |
| **Sources** | [About agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents), [Copilot on GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github) |

<h5 id="d-build-implement-codex">Codex — <strong>L4</strong> · <a href="#m-build-implement-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Codex CLI/App; reusable **Cloud environments**; permissions; subagents; worktrees; CLI voice / `/agents` where documented |
| **Mechanic** | 1) Start local `codex` or Cloud task with repo (reusable env). 2) Inspect and edit under permissions. 3) Run tests/commands in environment. 4) Git checkpoints along the way. 5) Open PR / hand off for review. |
| **Human role** | Sets permissions and acceptance rules; reviews PR; does not merge by default via agent alone. |
| **Why this level** | **L4:** Reusable Cloud environments + worktrees + subagents document a full implement loop comparable to peers; human permissions cap autonomy. |
| **Vs peers (one line)** | Worktree/multi-agent story strong for refactors; less GitHub-issue-native than Copilot for kickoff. |
| **Watch-outs** | Cloud environments must be provisioned and kept truthful—bad env limits verify quality. |
| **Gap to full autonomy** | Unattended cloud task from spec to merge-ready PR without permission prompts or human acceptance. |
| **Sources** | [CLI](https://learn.chatgpt.com/docs/codex/cli), [Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments) |

<h5 id="d-build-implement-grok">Grok Build — <strong>L4</strong> · <a href="#m-build-implement-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Interactive TUI; headless `grok -p`; ACP (`grok agent`); subagents; git worktrees; MCP; shell. |
| **Mechanic** | 1) Prompt or approved plan. 2) Read, edit, and run commands. 3) Run the project’s tests. 4) Diffs show in the transcript. 5) The person reviews. A PR is something the person or the agent does with git, not a first-party ship button found in these docs. |
| **Human role** | Sets permissions, reviews diffs, and merges. |
| **Why this level** | **L4:** Documented multi-surface tool loop with subagents and worktrees. Merge stays human. Public overview does not describe a cloud VM product for this CLI. |
| **Vs peers (one line)** | Local loop matches peer **L4**. Weaker than **Copilot** and **Codex** on a documented cloud environment and GitHub PR handoff. |
| **Watch-outs** | A status page that names cloud agents is not a feature citation. Grok Bot is a separate surface and is not scored here. |
| **Gap to full autonomy** | Ticket → green PR in a prepared cloud environment with no human in the loop. |
| **Sources** | [Overview](https://docs.x.ai/build/overview), [Grok Build](https://x.ai/cli) |

<h5 id="d-build-implement-best">Best-in-class — <strong>L4</strong> · <a href="#m-build-implement-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Devin**; Claude Code; Copilot in the cloud |
| **Mechanic** | 1) Assign ticket with repo access in sandboxed agent. 2) Agent implements against spec/plan. 3) Run tests in sandbox. 4) Open PR. 5) Human/team review and merge (industry norm). |
| **Human role** | Assigns ticket; reviews and merges; owns sandbox credentials and scope. |
| **Why this level** | **L4:** Thought experiment uses strongest sandbox assign→PR products; public docs still stop before unattended merge (L5). |
| **Vs peers (one line)** | Devin emphasizes ticket→sandbox PR; individual column products are components of this bundle, not one SKU. |
| **Watch-outs** | “Best” is illustrative—licensing, data residency, and review bots are separate choices. |
| **Gap to full autonomy** | Full ticket factory: intake→implement→review→merge with policy-only humans. |
| **Sources** | [Devin](https://devin.ai/), [Copilot on GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github) |

<a id="d-build-refactor"></a>

#### Refactor

What “good” looks like at **L5**: scoped behavioral refactor across many files with tests proving equivalence, opened as PR **without** human steering mid-loop (not claimed by current product docs).

**How to read this row:** Same implement agent stack as Implement; scores emphasize **multi-file scope, isolation (worktrees/subagents), and test-backed safety** for risky edits.

<h5 id="d-build-refactor-claude">Claude Code — <strong>L4</strong> · <a href="#m-build-refactor-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Same implement agent loop; multi-file edits; subagents; cloud sessions; tests as verify |
| **Mechanic** | 1) Scope refactor goal and blast radius. 2) Multi-file edits (optional subagents). 3) Run unit/integration tests. 4) Fix failures and re-run. 5) PR for human architecture/sign-off when behavior changes. |
| **Human role** | Approves large behavioral changes; owns architecture sign-off and merge. |
| **Why this level** | **L4:** Same L4 agent loop applied to multi-file refactors with test verify; large refactors still need human judgment (not L5 org-wide rewrite). |
| **Vs peers (one line)** | Strong single-agent multi-file loop; less documented parallel worktree split than Antigravity `/swarm` or Codex worktrees. |
| **Watch-outs** | Subagents increase scope risk—hooks and tests are the safety net, not automatic rollback. |
| **Gap to full autonomy** | Unattended large refactor with proven equivalence and merge without architect review. |
| **Sources** | [How it works](https://code.claude.com/docs/en/how-claude-code-works), [Overview](https://code.claude.com/docs/en/overview) |

<h5 id="d-build-refactor-antigravity">Antigravity — <strong>L4</strong> · <a href="#m-build-refactor-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/swarm` (**preview**) + Swarm UI; `/teamwork`; subagents; Git worktrees; same implement loop; tests as verify |
| **Mechanic** | 1) Decompose refactor across worktrees or subagents (`/swarm` when enabled). 2) Parallel edits with isolation. 3) Run tests per branch/worktree. 4) Merge or integrate results. 5) Human reviews combined diff/artifacts. |
| **Human role** | Chooses split strategy; integrates parallel work; architecture sign-off on behavioral refactors. |
| **Why this level** | **L4:** First-party swarm/teamwork + worktrees target large refactors beyond single-threaded agents; human still merges and signs off. Preview `/swarm` does not justify L5. |
| **Vs peers (one line)** | Stronger parallel refactor story than default Copilot; comparable to Codex and Grok Build worktrees. comparable depth to Codex worktrees. |
| **Watch-outs** | `/swarm` is preview—treat Swarm UI as evolving; parallel agents can diverge—integration is human/agent-assisted. |
| **Gap to full autonomy** | Self-coordinating multi-agent refactors with guaranteed safe integration unattended. |
| **Sources** | [Features](https://antigravity.google/docs/features/), [CLI reference](https://antigravity.google/docs/cli/reference/) |

<h5 id="d-build-refactor-copilot">GitHub Copilot — <strong>L4</strong> · <a href="#m-build-refactor-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agent modes; cloud sandbox; multi-file agent edits; tests as verify |
| **Mechanic** | 1) Branch or cloud session for refactor scope. 2) Multi-file agent edits. 3) Run test suite in sandbox. 4) Fix and re-run until green or escalate. 5) PR for review. |
| **Human role** | Defines refactor scope; reviews PR; owns merge and conflict resolution policy. |
| **Why this level** | **L4:** Cloud/local agent documented for branch-scale refactors with test loop—same L4 bar as Implement, not unattended architecture migration. |
| **Vs peers (one line)** | GitHub branch + cloud sandbox is natural for repo refactors; fewer parallel isolation primitives than Antigravity/Codex worktrees in docs. |
| **Watch-outs** | Large refactors may hit context/time limits—plan mode should precede very wide changes. |
| **Gap to full autonomy** | Unattended cross-cutting refactor with auto-integration and merge. |
| **Sources** | [About agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents) |

<h5 id="d-build-refactor-codex">Codex — <strong>L4</strong> · <a href="#m-build-refactor-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Worktrees; multi-agent/subagent tools; same implement loop; tests as verify |
| **Mechanic** | 1) Open isolated worktree or agent partition for refactor slice. 2) Apply multi-file changes. 3) Run tests in that environment. 4) Integrate or open PR from checkpoint. 5) Human reviews behavioral impact. |
| **Human role** | Sets permissions; integrates worktrees; architecture approval on semantic changes. |
| **Why this level** | **L4:** Explicit worktrees/multi-agent paths suit isolated refactors; docs do not promise unattended org-wide rewrites. |
| **Vs peers (one line)** | Worktree isolation is a differentiator vs Claude default path; less swarm UX than Antigravity. |
| **Watch-outs** | Integration across worktrees is still engineer-owned when slices overlap. |
| **Gap to full autonomy** | Fully automated partition→refactor→integrate→merge with safety proofs. |
| **Sources** | [CLI](https://learn.chatgpt.com/docs/codex/cli), [Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments) |

<h5 id="d-build-refactor-grok">Grok Build — <strong>L4</strong> · <a href="#m-build-refactor-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Same implement loop; worktrees; subagents; tests. `/rewind` drops later turns from the transcript and does not restore files. |
| **Mechanic** | 1) Isolate work in a worktree or a subagent. 2) Multi-file edits. 3) Run tests. 4) The person keeps the diff or discards it in git. 5) Open a PR by hand or by asking the agent to use git. |
| **Human role** | Judges behavior beyond tests and integrates overlapping slices. |
| **Why this level** | **L4:** Worktrees and subagents support a wide edit with a test loop. There is no file checkpoint restore. |
| **Vs peers (one line)** | Comparable to **Codex** worktrees. Weaker than **Antigravity** `/swarm` as a named parallel product. There is no file-checkpoint restore. | |
| **Watch-outs** | `/rewind` is conversation history only. |
| **Gap to full autonomy** | Detect a bad refactor and restore a green tree unattended. |
| **Sources** | [Overview](https://docs.x.ai/build/overview), [Plan and implement](https://x.ai/grok/use-cases/code-planning) |

<h5 id="d-build-refactor-best">Best-in-class — <strong>L4</strong> · <a href="#m-build-refactor-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Coding agents + worktree/swarm isolation (Antigravity/Codex patterns) + test harness |
| **Mechanic** | 1) Partition refactor safely (worktrees/swarm). 2) Parallel agents edit slices. 3) Test each slice and integration. 4) Single PR or stacked PRs. 5) Human merge under policy. |
| **Human role** | Owns integration strategy and merge; policy gates for behavioral change. |
| **Why this level** | **L4:** Best combines strongest isolation + agent loops documented across vendors; no L5 unattended rewrite product. |
| **Vs peers (one line)** | Packages Antigravity/Codex isolation with any L4 implement agent—organizational pattern, not one product. |
| **Watch-outs** | Stacked PRs and integration cost are real—agents do not remove coordination overhead entirely. |
| **Gap to full autonomy** | Autonomous partition, refactor, integration, and merge with org-wide safety policies only. |
| **Sources** | [Features](https://antigravity.google/docs/features/), [CLI](https://learn.chatgpt.com/docs/codex/cli) |

<a id="d-build-review"></a>

#### Review

What “good” looks like at **L5**: PR review bots satisfy branch protection and merge decisions under policy without required human reviewer (not the default in serious orgs).

**How to read this row:** Scores are **code/PR review automation** (findings, optional fixes)—not release approval or merge authority (see Deploy → Release for Approvals/Agent Merge).

<h5 id="d-build-review-claude">Claude Code — <strong>L4</strong> · <a href="#m-build-review-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Claude Ship** Code Review (GA; Quick/Standard/Deep; `REVIEW.md`); `/code-review` (local; `--fix`, `--comment`); `/ship` (opens PR then reviews) |
| **Mechanic** | 1) Trigger on branch/PR (GitHub integration) or run `/code-review` / `/ship` locally. 2) Multi-agent review against repo context. 3) Post findings ranked Important/Nit/Pre-existing on PR or in-session. 4) Optional apply fixes (`--fix`) or comment-only. 5) Human remains merge/approval authority under branch rules. |
| **Human role** | Required approvals and branch protection; treats review as advisory unless org policy says otherwise (Claude Approvals is scored under Release, not here). |
| **Why this level** | **L4:** GA multi-tier Ship Code Review plus local `/code-review` is a strong plan→act→verify review loop on GitHub, but docs position findings as advisory—human merge gates remain, so not L5. |
| **Vs peers (one line)** | Stronger dedicated PR review product than Antigravity **L3** artifact review; comparable to Copilot code review and Codex `@codex review` at L4. Grok Build review stays a local pass (**L3**) with depth tiers via `REVIEW.md`. |
| **Watch-outs** | Claude Ship is **Team/Enterprise + GitHub**; PR Steward/Claude Approvals are different Ship surfaces (CI/CD and Release); preview/beta pieces elsewhere in Ship do not change Code Review GA status. |
| **Gap to full autonomy** | Review that automatically satisfies all required checks and merges without human reviewers under documented product policy. |
| **Sources** | [Introducing Claude Ship](https://claude.com/resources/articles/introducing-claude-ship), [Claude Ship](https://claude.com/product/claude-ship), [Local review](https://code.claude.com/docs/en/code-review-local), [Code Review](https://code.claude.com/docs/en/code-review), [`/ship`](https://code.claude.com/docs/en/ship-command) |

<h5 id="d-build-review-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-build-review-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Unified multi-file diffs; Implementation Plan artifacts; verification reports/recordings |
| **Mechanic** | 1) Agent completes work and emits diffs/plan/verification artifacts. 2) Human (or same session) inspects unified diff and evidence. 3) Accept or send back for iteration. 4) Optional browser recording as proof. 5) Merge via normal Git flow (no first-party PR review bot). |
| **Human role** | Primary reviewer of artifacts; no documented Ship-class PR bot. |
| **Why this level** | **L3:** Strong in-session verification UX and artifacts, but weaker than L4 peers on automated GitHub PR review services. |
| **Vs peers (one line)** | Weaker than Claude Ship, Copilot, and Codex on PR automation; stronger pre-merge *evidence* than Copilot **L1** UX-only paths. |
| **Watch-outs** | Artifact review is not a substitute for branch-protection reviewer bots; browser verification overlaps Test/UX, not PR policy. |
| **Gap to full autonomy** | First-party `@`-style or automatic PR review on GitHub/GitLab parity with Copilot or Claude Ship review. |
| **Sources** | [Features](https://antigravity.google/docs/features/), [Browser use](https://antigravity.google/docs/browser/) |

<h5 id="d-build-review-copilot">GitHub Copilot — <strong>L4</strong> · <a href="#m-build-review-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Copilot code review** (on-demand or automatic); Lite/Balanced + **Max** / **Adaptive** effort (public preview); Fix with Copilot; **approvals** scored under Release |
| **Mechanic** | 1) PR opened or updated (or reviewer requests review). 2) Agent gathers PR/repo context (effort Lite/Balanced/Max or Adaptive). 3) Posts review comments and suggestions on the PR. 4) Optional cloud fix flow. 5) Human applies changes and merges (or enables approvals separately). |
| **Human role** | Merge authority; decides which suggestions to accept; branch protection unchanged. |
| **Why this level** | **L4:** Native GitHub PR review with agentic context is a full review loop, but explicitly not merge authority (not L5). Max/Adaptive deepen review quality without changing the L4 bar. |
| **Vs peers (one line)** | Deepest GitHub-native integration; comparable depth to Claude Ship; Codex similar on GitHub with different comment style. |
| **Watch-outs** | Max and Adaptive are public preview; automatic review must be enabled org/repo-side; review findings ≠ Agent Merge / approvals (Release). |
| **Gap to full autonomy** | Bot-only review that clears required checks and merges under policy without humans. |
| **Sources** | [Code review concepts](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review), [Configure code review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review), [Changelog: Max + approvals](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/) |

<h5 id="d-build-review-codex">Codex — <strong>L4</strong> · <a href="#m-build-review-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `@codex review` on PRs; automatic review; `AGENTS.md` review rules; **Security Review** (research preview); **GitLab MR** review (preview) |
| **Mechanic** | 1) Trigger via PR/MR comment or automation. 2) Codex reads diff and `AGENTS.md` review guidance. 3) Posts focused findings (e.g. P0/P1 framing in docs). 4) Human addresses comments. 5) Merge when branch rules satisfied. |
| **Human role** | Owns merge and security judgment; Security Review / GitLab MR preview are not merge gates by themselves. |
| **Why this level** | **L4:** Documented GitHub review automation with configurable rules matches peer L4 advisory bots; preview Security Review / GitLab MR do not raise to L5. |
| **Vs peers (one line)** | Similar GitHub trigger model to Copilot; less multi-tier depth marketing than Claude Ship Quick/Standard/Deep; Security Review preview differentiates security emphasis. |
| **Watch-outs** | Security Review and GitLab MR review are research/preview; rules live in `AGENTS.md`—discipline required for consistent reviews. |
| **Gap to full autonomy** | Unattended review that passes all checks and merges with only policy exceptions. |
| **Sources** | [GitHub review](https://learn.chatgpt.com/docs/third-party/github), [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md) |

<h5 id="d-build-review-grok">Grok Build — <strong>L3</strong> · <a href="#m-build-review-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Transcript diffs; a person can ask a reviewer subagent (bundled `/review` in this Grok Build install) against the branch or a GitHub PR. No first-party PR-review bot in the public docs checked. | |
| **Mechanic** | 1) The person asks for a review or reads the diff. 2) The agent reports findings. 3) The person applies or ignores them. 4) Merge stays on the forge. |
| **Human role** | Starts the review and owns merge. |
| **Why this level** | **L3:** A real review pass inside the session. Not **L4**, because nothing documented comments on every PR by itself. |
| **Vs peers (one line)** | Behind **Claude Ship**, **Copilot** code review, and **Codex** `@codex review`. Closer to **Antigravity** artifact review. |
| **Watch-outs** | `/review` here is the bundled skill in this install. Confirm it on docs.x.ai before treating it as a forge check. |
| **Gap to full autonomy** | A bot that satisfies required approvals and merges. |
| **Sources** | [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-build-review-best">Best-in-class — <strong>L4</strong> · <a href="#m-build-review-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Claude Ship + Copilot code review + CodeRabbit (multi-bot stack) |
| **Mechanic** | 1) PR updated. 2) Multiple review bots run (style, security, logic). 3) Consolidated or parallel comments on PR. 4) Humans triage overlapping findings. 5) Policy gate (required checks + human merge) remains. |
| **Human role** | Triage across bots; final merge and accountability; configures which bots are required checks. |
| **Why this level** | **L4:** Best-in-class stacks multiple L4 bots for coverage; industry still keeps human/policy merge gates—no credible L5 “bots alone merge everything” default. |
| **Vs peers (one line)** | Strict superset of any single-column L4 reviewer; adds cost/noise tradeoffs vs one bot. |
| **Watch-outs** | Duplicate or conflicting bot comments are operational debt; none of these replace compliance sign-off by themselves. |
| **Gap to full autonomy** | Policy engine merges when bot consensus passes—all serious orgs still document human override today. |
| **Sources** | [Claude Code Review](https://code.claude.com/docs/en/code-review), [Use code review](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/use-code-review) |

<a id="deep-dive-test"></a>

### Test

<a id="d-test-unit"></a>

#### Unit

What “good” looks like at L5: agent maintains and green-runs unit suites for every change unattended with proven coverage guarantees (rare).

**How to read this row:** Levels reward a reliable edit→test→fix loop in the product’s shell/sandbox—not owning a test framework product.

<h5 id="d-test-unit-claude">Claude Code — <strong>L4</strong> · <a href="#m-test-unit-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Product shell/tool runner + the repo’s unit test framework |
| **Mechanic** | 1) Change code. 2) Run project unit tests via shell. 3) Parse failures. 4) Fix and re-run. 5) Escalate if blocked. |
| **Human role** | Chooses runners/commands; reviews flaky or design-level test debt. |
| **Why this level** | **L4:** Documented shell/test loop (edit→run→fix) with hooks/`/goal` optional enforcement; not L5 because coverage guarantees stay human. |
| **Vs peers (one line)** | Parity with other coding agents on unit loops; Best is the same pattern with a stronger harness assumption. |
| **Watch-outs** | Stop hooks/`/goal` raise reliability but are team-configured; no product coverage gate. |
| **Gap to full autonomy** | Does not invent complete correct suites for arbitrary legacy systems with proven coverage guarantees unattended. |

<h5 id="d-test-unit-antigravity">Antigravity — <strong>L4</strong> · <a href="#m-test-unit-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Product shell/tool runner + the repo’s unit test framework |
| **Mechanic** | 1) Change code. 2) Run unit tests via tools. 3) Parse failures. 4) Fix and re-run. 5) Human reviews remaining reds. |
| **Human role** | Approves test commands in gated modes; interprets persistent failures. |
| **Why this level** | **L4:** Same agent shell→test→fix loop; `/goal` can require green tests as evidence. |
| **Vs peers (one line)** | On par with Claude/Copilot/Codex/Grok Build for unit loops. |
| **Watch-outs** | No built-in test runner—depends on repo commands and permissions. |
| **Gap to full autonomy** | Does not invent complete correct suites for arbitrary legacy systems with proven coverage guarantees unattended. |

<h5 id="d-test-unit-copilot">GitHub Copilot — <strong>L4</strong> · <a href="#m-test-unit-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Product shell/tool runner + the repo’s unit test framework |
| **Mechanic** | 1) Agent edits. 2) Runs unit tests in sandbox/local. 3) Fixes failures. 4) Re-runs. 5) Opens/updates PR. |
| **Human role** | Approves tools/commands as policy requires; owns coverage goals. |
| **Why this level** | **L4:** Cloud/local agent sandboxes run the project’s unit suite in the implement loop. |
| **Vs peers (one line)** | Parity with peers; no unique unit-test product. |
| **Watch-outs** | Command approval defaults may interrupt unattended loops. |
| **Gap to full autonomy** | Does not invent complete correct suites for arbitrary legacy systems with proven coverage guarantees unattended. |

<h5 id="d-test-unit-codex">Codex — <strong>L4</strong> · <a href="#m-test-unit-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Product shell/tool runner + the repo’s unit test framework |
| **Mechanic** | 1) Edit. 2) Run unit tests. 3) Fix. 4) Re-run under permissions. 5) Hand off PR. |
| **Human role** | Defines how to run tests; steers when suites are ambiguous. |
| **Why this level** | **L4:** CLI/Cloud shell loop with AGENTS.md guidance for test commands. |
| **Vs peers (one line)** | Parity with other agents; harness quality is AGENTS.md/user-owned. |
| **Watch-outs** | Without AGENTS.md test conventions, the loop is prompt-dependent. |
| **Gap to full autonomy** | Does not invent complete correct suites for arbitrary legacy systems with proven coverage guarantees unattended. |

<h5 id="d-test-unit-grok">Grok Build — <strong>L4</strong> · <a href="#m-test-unit-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Shell plus the repo’s test runner, local or in `grok -p`. |
| **Mechanic** | 1) Edit. 2) Run unit tests. 3) Fix. 4) Re-run. 5) The person accepts the diff. |
| **Human role** | Says how to run tests and reviews failures the agent cannot fix. |
| **Why this level** | **L4:** The tool loop runs the project’s unit suite and iterates. |
| **Vs peers (one line)** | Same band as the other four agents. |
| **Watch-outs** | The suite and the command are the repo’s, not a Grok test product. |
| **Gap to full autonomy** | Does not guarantee coverage on a legacy suite unattended. |
| **Sources** | [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-test-unit-best">Best-in-class — <strong>L4</strong> · <a href="#m-test-unit-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Product shell/tool runner + the repo’s unit test framework |
| **Mechanic** | 1) Change. 2) Run strong unit harness. 3) Fix. 4) Re-run. 5) Human merge. |
| **Human role** | Owns coverage policy and merge gates. |
| **Why this level** | **L4:** Same agent loop with a strong harness; industry still lacks unattended coverage guarantees. |
| **Vs peers (one line)** | Slight edge only via better harness discipline, not a different product class among the five. |
| **Watch-outs** | “Best” still assumes human-owned test strategy. |
| **Gap to full autonomy** | Does not invent complete correct suites for arbitrary legacy systems with proven coverage guarantees unattended. |

#### Integration

What “good” looks like at L5: multi-service integration suites run and heal unattended in prepared environments for arbitrary stacks (env quality is the usual gate).

**How to read this row:** Scores hinge on **environment readiness** (local, CI, or published cloud envs)—not raw coding ability.

<h5 id="d-test-integration-claude">Claude Code — <strong>L3</strong> · <a href="#m-test-integration-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Local services; CI runners; cloud/agent environments |
| **Mechanic** | 1) Ensure services/deps available. 2) Run integration suite. 3) Diagnose failures. 4) Fix code/config. 5) Re-run. |
| **Human role** | Provides env, secrets, and service topology. |
| **Why this level** | **L3:** Can run integration suites when services exist (local/CI/cloud); env bring-up is not productized. |
| **Vs peers (one line)** | Similar to peers; Codex published envs help when prepared—still L3. Grok Build is local or headless only. |
| **Watch-outs** | GH Action / cloud runners need secrets and services prewired. |
| **Gap to full autonomy** | Env quality stays on the team; none is a turnkey multi-service integration platform. |

<h5 id="d-test-integration-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-test-integration-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Local services; CI runners; cloud/agent environments |
| **Mechanic** | 1) Bring up env. 2) Run suite (local or headless CI). 3) Fix. 4) Re-run. 5) Human gate. |
| **Human role** | Wires CI + services; reviews agent patches. |
| **Why this level** | **L3:** Local or `agy -p` in CI can run suites; you own the env. |
| **Vs peers (one line)** | Comparable to Claude/Copilot; no unique multi-service platform. |
| **Watch-outs** | Headless soft-denies unapproved tools—CI allowlists matter. |
| **Gap to full autonomy** | Env quality stays on the team; none is a turnkey multi-service integration platform. |

<h5 id="d-test-integration-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-test-integration-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Local services; CI runners; cloud/agent environments |
| **Mechanic** | 1) Use cloud/local sandbox with deps. 2) Run suite. 3) Fix. 4) Re-run. 5) PR. |
| **Human role** | Owns sandbox recipe and secrets. |
| **Why this level** | **L3:** Cloud/Actions sandboxes run integration tests if deps present. |
| **Vs peers (one line)** | Similar env gate as Codex cloud; Grok Build has no published env snapshot. stronger than script-only if sandbox is rich. |
| **Watch-outs** | copilot-setup / Actions env customization is on the team. |
| **Gap to full autonomy** | Env quality stays on the team; none is a turnkey multi-service integration platform. |

<h5 id="d-test-integration-codex">Codex — <strong>L3</strong> · <a href="#m-test-integration-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Local services; CI runners; cloud/agent environments |
| **Mechanic** | 1) Select published env. 2) Run integration suite. 3) Fix. 4) Re-run. 5) PR. |
| **Human role** | Publishes and maintains cloud environments. |
| **Why this level** | **L3:** Published Cloud environments make repeatable integration runs possible when authored. |
| **Vs peers (one line)** | Slight env-authoring edge vs ad-hoc local; still not L4 turnkey multi-service. |
| **Watch-outs** | Env authoring burden is on the user/org. |
| **Gap to full autonomy** | Env quality stays on the team; none is a turnkey multi-service integration platform. |

<h5 id="d-test-integration-grok">Grok Build — <strong>L3</strong> · <a href="#m-test-integration-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Local environment; headless `grok -p` inside a job the team writes. No published cloud environment snapshot product found. |
| **Mechanic** | 1) Services have to be up. 2) Run the suite. 3) Fix. 4) The person owns env drift. |
| **Human role** | Prepares dependencies and credentials. |
| **Why this level** | **L3:** The agent can run an integration suite when the env exists. Env quality is the gate. |
| **Vs peers (one line)** | Same gate as **Claude**. Behind **Codex** published cloud environments. |
| **Watch-outs** | Headless mode refuses tool calls that need approval unless the job passes always-approve. |
| **Gap to full autonomy** | A maintained environment that runs the suite without local setup. |
| **Sources** | [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-test-integration-best">Best-in-class — <strong>L3</strong> · <a href="#m-test-integration-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Local services; CI runners; cloud/agent environments |
| **Mechanic** | 1) Full env. 2) Run suite. 3) Fix. 4) Re-run. 5) Human merge. |
| **Human role** | Owns env platform and secrets. |
| **Why this level** | **L3:** Best current pattern is cloud agents + full envs—still blocked by env quality for L5. |
| **Vs peers (one line)** | Combines the best env practices of Codex/Copilot; not a new product class. |
| **Watch-outs** | Team still owns data/services topology. |
| **Gap to full autonomy** | Env quality stays on the team; none is a turnkey multi-service integration platform. |

#### End-to-end

What “good” looks like at L5: first-party browser/computer drives UI flows, heals flakes, and gates CI unattended (auth/data still hard).

**How to read this row:** Prefer products with a **built-in browser/computer loop**; script-only generators score lower.

<h5 id="d-test-e2e-claude">Claude Code — <strong>L3</strong> · <a href="#m-test-e2e-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Claude in Chrome; GIF session recording |
| **Mechanic** | 1) Start app. 2) Browser tools navigate/click. 3) Read console/DOM. 4) Fix. 5) Re-verify (record optional). |
| **Human role** | Handles auth challenges; judges visual acceptance. |
| **Why this level** | **L3:** Claude in Chrome drives real UI verify/fix loops; not a CI E2E SaaS. |
| **Vs peers (one line)** | Ahead of Copilot/Codex (script-only); comparable to Antigravity’s browser. Grok Build is script-only on this row. |
| **Watch-outs** | Login/CAPTCHA pauses; Chrome auth requirements. |
| **Gap to full autonomy** | Not a full unattended CI E2E product for every app class. |
| **Sources** | [Chrome](https://code.claude.com/docs/en/chrome) |

<h5 id="d-test-e2e-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-test-e2e-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Browser subagent; recordings; screenshots; DevTools-oriented traces |
| **Mechanic** | 1) `/browser` or built-in browser. 2) Playtest flows. 3) Capture evidence. 4) Fix. 5) Re-run. |
| **Human role** | Auth handoff; approves browser tools. |
| **Why this level** | **L3:** First-party browser subagent + recordings is a real playtest loop. |
| **Vs peers (one line)** | On par with Claude Chrome; ahead of Copilot, Codex, and Grok Build. ahead of Copilot/Codex. |
| **Watch-outs** | Business/enterprise browser limits; headless CI constraints. |
| **Gap to full autonomy** | Fleet-wide unattended E2E ownership not documented. |
| **Sources** | [Browser](https://antigravity.google/docs/browser/), [Codelab limits](https://codelabs.developers.google.com/agentic-ui-automation-with-antigravity) |

<h5 id="d-test-e2e-copilot">GitHub Copilot — <strong>L2</strong> · <a href="#m-test-e2e-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Shell + E2E frameworks (Playwright, etc.) |
| **Mechanic** | 1) Prompt for E2E scripts. 2) Run via shell. 3) Fix scripts/app. 4) Re-run. 5) Human CI gate. |
| **Human role** | Owns framework, selectors, CI E2E jobs. |
| **Why this level** | **L2:** Can generate/run Playwright-class scripts only—no first-party browser agent. |
| **Vs peers (one line)** | Behind Claude/Antigravity browser loops; tied with Codex and Grok Build. |
| **Watch-outs** | Quality equals whatever E2E framework the repo already has. |
| **Gap to full autonomy** | Missing native browser agent loop. |

<h5 id="d-test-e2e-codex">Codex — <strong>L2</strong> · <a href="#m-test-e2e-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Shell + frameworks; optional images in prompt |
| **Mechanic** | 1) Generate/run E2E scripts. 2) Use screenshots as context if needed. 3) Fix. 4) Re-run. |
| **Human role** | Owns E2E framework and CI. |
| **Why this level** | **L2:** Script-centric E2E via shell; images help context but no browser product. |
| **Vs peers (one line)** | Tied with Copilot; behind browser-capable peers. |
| **Watch-outs** | No Codex computer-use/browser agent in official docs. |
| **Gap to full autonomy** | Same missing first-party browser agent. |
| **Sources** | [CLI](https://learn.chatgpt.com/docs/codex/cli) |

<h5 id="d-test-e2e-grok">Grok Build — <strong>L2</strong> · <a href="#m-test-e2e-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Shell plus Playwright/Cypress or whatever the repo already has. No first-party browser agent in the docs checked. |
| **Mechanic** | 1) Generate or run E2E scripts. 2) Read command output. 3) Fix. 4) Re-run. |
| **Human role** | Owns the framework, auth, and CI. |
| **Why this level** | **L2:** Script-only. No computer-use or browser product was documented. |
| **Vs peers (one line)** | Tied with **Copilot** and **Codex**. Behind **Claude** Chrome and **Antigravity** `/browser`. |
| **Watch-outs** | Opening a link in the person’s browser is not driving the app under test. |
| **Gap to full autonomy** | A first-party browser loop that heals flakes. |
| **Sources** | [Overview](https://docs.x.ai/build/overview), [Grok Build](https://x.ai/cli) |

<h5 id="d-test-e2e-best">Best-in-class — <strong>L4</strong> · <a href="#m-test-e2e-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Browser-capable coding agents + Momentic/Mabl + Playwright |
| **Mechanic** | 1) Generate/heal flows. 2) Run in CI. 3) Auto-heal flakes where supported. 4) Human reviews blockers. |
| **Human role** | Owns E2E product config and release gates. |
| **Why this level** | **L4:** Browser agents plus Momentic/Mabl-class heal + Playwright in CI is the industry high bar short of L5. |
| **Vs peers (one line)** | Above all five coding agents alone for dedicated E2E products. |
| **Watch-outs** | Auth, data fixtures, and flake budgets still block L5. |
| **Gap to full autonomy** | Auth, data setup, and flake management still block true 5. |

#### CI/CD

What “good” looks like at L5: failing checks/conflicts are fixed and re-verified unattended through merge without human merge authority caveats (policy still usually blocks L5).

**How to read this row:** Reward **keep-PR-green** products (Agent Merge, PR Steward) over one-shot CI agent steps.

<h5 id="d-deploy-cicd-claude">Claude Code — <strong>L4</strong> · <a href="#m-deploy-cicd-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Claude Ship PR Steward** (beta): failing CI, merge conflicts, review feedback; `/ship` / `/steward` watch from Claude Code; `anthropics/claude-code-action`; `@claude` / hooks |
| **Mechanic** | 1) PR opens or `/ship`. 2) Optional review. 3) Steward/watch fixes CI/conflicts/feedback. 4) Push with undo notes. 5) Human merges. |
| **Human role** | Enables Steward or runs `/ship`; merges under branch rules. |
| **Why this level** | **L4:** PR Steward + `/ship`/`/steward` watch implement keep-green loops comparable to Agent Merge; not L5 (no merge). |
| **Vs peers (one line)** | On par with Copilot Agent Merge for green-PR; ahead of Codex Action, Grok Build headless, and Antigravity headless invoke. |
| **Watch-outs** | PR Steward beta; Team/Enterprise; GitHub-only; Steward does not approve/merge. |
| **Gap to full autonomy** | Beta / Team+Enterprise / GitHub-only; does not approve or merge — policy gates remain (see Release). |
| **Sources** | [Introducing Claude Ship](https://claude.com/resources/articles/introducing-claude-ship), [Claude Ship](https://claude.com/product/claude-ship), [`/ship` and `/steward`](https://code.claude.com/docs/en/ship-command), [GitHub Actions](https://code.claude.com/docs/en/github-actions), [Hooks](https://code.claude.com/docs/en/hooks-guide) |

<h5 id="d-deploy-cicd-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-deploy-cicd-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `agy -p` headless; `permissions.allow`; JSON output; timeouts |
| **Mechanic** | 1) CI invokes headless agent. 2) Capture stdout/JSON. 3) Apply patches if allowed. 4) Job fails/passes on result. |
| **Human role** | Writes CI YAML, allowlists, and failure handling. |
| **Why this level** | **L3:** Headless `agy -p` is a CI building block, not a watch-until-green product. |
| **Vs peers (one line)** | Behind Claude Ship / Copilot `/pr` loops; similar “invoke agent in CI” class as Codex Action. |
| **Watch-outs** | You author the workflow; permission soft-denies can hide failures. |
| **Gap to full autonomy** | No native GitHub “watch and fix until green” product. |
| **Sources** | [Headless mode](https://antigravity.google/docs/cli/headless/) |

<h5 id="d-deploy-cicd-copilot">GitHub Copilot — <strong>L4</strong> · <a href="#m-deploy-cicd-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/pr fix ci`, `/pr auto`, `/pr fix conflicts|feedback`, **Agent Merge** (“Watch and fix” in app/VS Code **and** github.com PR merge box) |
| **Mechanic** | 1) CI fail/conflict. 2) Diagnose logs. 3) Push fixes. 4) Agent Merge restarts on new blockers. 5) Human merge. |
| **Human role** | Enables Agent Merge/`/pr`; merges under protection rules. |
| **Why this level** | **L4:** `/pr` + Agent Merge document watch-and-fix until green; docs keep human review/merge gates. github.com PR surface deepens access, not a new autonomy tier. |
| **Vs peers (one line)** | Tied with Claude Steward for keep-green; ahead of Grok Build/Codex/Antigravity. |
| **Watch-outs** | Agent Merge limitations (e.g. forks/stacked PRs per docs); not a review replacement or progressive delivery. |
| **Gap to full autonomy** | Required reviews / branch protections still apply → cannot be 5 under documented behavior. |
| **Sources** | [`/pr` command](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests), [Agent Merge](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/watch-and-fix-pull-requests), [Changelog: Agent Merge on github.com](https://github.blog/changelog/2026-10-28-agent-merge-watches-and-fixes-pull-requests-in-the-cloud/) |

<h5 id="d-deploy-cicd-codex">Codex — <strong>L3</strong> · <a href="#m-deploy-cicd-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `openai/codex-action@v1`; `codex exec` |
| **Mechanic** | 1) Workflow step runs Codex. 2) Prompted patch/review. 3) Later steps use output. 4) Human owns merge. |
| **Human role** | Authors Action prompts and consumes outputs in later steps. |
| **Why this level** | **L3:** `codex-action` is a workflow step, not a continuous green-PR autopilot. |
| **Vs peers (one line)** | Behind Copilot/Claude keep-green products; similar to Antigravity headless. |
| **Watch-outs** | Custom prompts/workflows required per job. |
| **Gap to full autonomy** | Building block, not a full green-PR autopilot. |
| **Sources** | [GitHub Action](https://learn.chatgpt.com/docs/github-action) |

<h5 id="d-deploy-cicd-grok">Grok Build — <strong>L3</strong> · <a href="#m-deploy-cicd-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Headless `grok -p` for scripts and CI. No first-party GitHub Action or CI-event automation product found. |
| **Mechanic** | 1) A workflow the team writes invokes `grok`. 2) The agent patches or reviews under that prompt. 3) Later steps use the output. 4) The person owns merge. |
| **Human role** | Authors the job, the permissions, and the API key. |
| **Why this level** | **L3:** Documented headless invoke, same class as **Antigravity** `agy -p`. Not a keep-PR-green product. |
| **Vs peers (one line)** | Behind **Copilot** Agent Merge and **Claude** PR Steward. Similar to **Codex** as a workflow step, without an official Action in the docs checked. |
| **Watch-outs** | Without `--always-approve`, a headless run refuses calls that need a person. |
| **Gap to full autonomy** | Failing checks fixed and re-verified through merge without a custom job. |
| **Sources** | [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-deploy-cicd-best">Best-in-class — <strong>L4</strong> · <a href="#m-deploy-cicd-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Copilot <code>/pr</code>/Agent Merge or Claude Ship PR Steward + Actions |
| **Mechanic** | 1) Fail. 2) Watch/fix agent. 3) Green checks. 4) Human/policy merge. |
| **Human role** | Sets branch protection and merge policy. |
| **Why this level** | **L4:** Copilot `/pr`/Agent Merge or Claude PR Steward + Actions is today’s keep-green ceiling short of L5. |
| **Vs peers (one line)** | Combines the two L4 keep-green options; policy still gates merge. |
| **Watch-outs** | Pick one vendor’s loop per repo to avoid dueling bots. |
| **Gap to full autonomy** | Not documented as unattended L5. |

#### Release

What “good” looks like at L5: policy-gated merge plus progressive delivery/CD train without human release orchestration (none of the five own full CD).

**How to read this row:** Separate **merge readiness / approvals** from owning Harness-like progressive delivery.

<h5 id="d-deploy-release-claude">Claude Code — <strong>L3</strong> · <a href="#m-deploy-release-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Claude Approvals** (beta) — repo policy file (smarter CODEOWNERS); observe-only mode; agent-drafted release notes/workflows |
| **Mechanic** | 1) Policy on default branch. 2) Approvals decide routine vs human. 3) Branch protection. 4) Human/CD for prod. |
| **Human role** | Authors policy; starts observe-only; runs releases beyond merge. |
| **Why this level** | **L3:** Claude Approvals (beta) can policy-approve routine PRs; not a CD train. |
| **Vs peers (one line)** | Above Antigravity/Codex/Grok Build drafting-only; tied with Copilot **approvals GA** + agentmerge for merge-readiness (Claude Approvals remain beta). |
| **Watch-outs** | Approvals **public beta**; observe mode recommended before auto-merge policies; merge/CD still branch-gated. |
| **Gap to full autonomy** | Approvals are beta and do not own progressive delivery / prod CD; merge still gated by repo rules. |
| **Sources** | [Approvals](https://code.claude.com/docs/en/approvals), [Introducing Claude Ship](https://claude.com/resources/articles/introducing-claude-ship), [Claude Ship](https://claude.com/product/claude-ship) |

<h5 id="d-deploy-release-antigravity">Antigravity — <strong>L2</strong> · <a href="#m-deploy-release-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agent drafting only |
| **Mechanic** | 1) Agent drafts notes/scripts. 2) Human executes release. 3) No productized auto-merge policy engine. |
| **Human role** | Runs the entire release train. |
| **Why this level** | **L2:** Assistive release notes/scripts only—no approvals/merge product. |
| **Vs peers (one line)** | Behind Claude Approvals / Copilot agentmerge; tied with Codex/Grok Build drafting. |
| **Watch-outs** | App Review pane helps git push UX, not progressive delivery. |
| **Gap to full autonomy** | No progressive delivery control plane |

<h5 id="d-deploy-release-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-deploy-release-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/pr agentmerge` + GitHub auto-merge; Agent Merge; **Copilot code review approvals (GA)** — optional count toward required approvals |
| **Mechanic** | 1) Keep PR green (Agent Merge). 2) Optional Copilot approving review when approvals enabled. 3) Enable agentmerge/auto-merge when rules met. 4) GitHub merges. 5) Human/CD beyond. |
| **Human role** | Enables approvals/auto-merge requirements; owns prod deploy; admins gate path globs for Copilot approvals. |
| **Why this level** | **L3:** agentmerge + GA approvals cover merge-ready paths; still not progressive delivery / prod CD (Best remains L4). |
| **Vs peers (one line)** | Ahead of Claude Approvals **beta** on GA status for bot approvals; on par for merge-readiness class; behind Best (Bits Release/Harness). |
| **Watch-outs** | Approvals off by default; new commits dismiss Copilot approval; auto-merge still waits on required checks/reviews—not CD. |
| **Gap to full autonomy** | Still waits on policy/merge queue; not full prod orchestration |
| **Sources** | [`/pr` docs](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests), [Configure code review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review), [Changelog: Max + approvals](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/) |

<h5 id="d-deploy-release-codex">Codex — <strong>L2</strong> · <a href="#m-deploy-release-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Drafting / Action prompts |
| **Mechanic** | 1) Draft changelog/notes via agent. 2) Human runs release. |
| **Human role** | Owns merge and release. |
| **Why this level** | **L2:** Drafting/Action prompts only for release artifacts. |
| **Vs peers (one line)** | Tied with Antigravity/Grok Build; behind Claude/Copilot merge-readiness. |
| **Watch-outs** | No first-party approvals product. |
| **Gap to full autonomy** | No progressive delivery control plane |

<h5 id="d-deploy-release-grok">Grok Build — <strong>L2</strong> · <a href="#m-deploy-release-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Drafting of notes or scripts. No approvals or progressive-delivery product. |
| **Mechanic** | 1) Ask for release text or a script. 2) A person runs the release. |
| **Human role** | Owns merge and the release train. |
| **Why this level** | **L2:** Assistive drafting only. |
| **Vs peers (one line)** | Tied with **Antigravity** and **Codex**. Behind **Claude** Approvals and **Copilot** agent merge. |
| **Watch-outs** | Headless CI is not a release train. |
| **Gap to full autonomy** | No progressive delivery control plane. |
| **Sources** | [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-deploy-release-best">Best-in-class — <strong>L4</strong> · <a href="#m-deploy-release-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Copilot Agent Merge + **Harness** (or similar CD) |
| **Mechanic** | 1) Merge-ready. 2) Progressive delivery + telemetry gates. 3) Pause/rollback on signal. 4) Human accountability. |
| **Human role** | Configures rollout policy and rollback authority. |
| **Why this level** | **L4:** Merge-ready agents plus Bits Release/Harness-class progressive delivery is the high bar. |
| **Vs peers (one line)** | Above all five alone for CD/telemetry-gated rollout. |
| **Watch-outs** | Bits Release called preview in public materials—re-check status. |
| **Gap to full autonomy** | Regulated prod still gated |

#### Infra

What “good” looks like at L5: agent writes and platform-applies IaC under policy with verified drift reconcile (coding agents alone stop at authoring).

**How to read this row:** All five are mostly **IaC authoring**; Best needs Spacelift/Harness-class apply planes.

<h5 id="d-deploy-infra-claude">Claude Code — <strong>L2</strong> · <a href="#m-deploy-infra-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agents author Terraform/Kubernetes/Actions IaC |
| **Mechanic** | 1) Draft IaC. 2) Typecheck/plan in CI if present. 3) Human apply. |
| **Human role** | Reviews and applies infra changes. |
| **Why this level** | **L2:** Agent authors Terraform/K8s; human applies—no control plane. |
| **Vs peers (one line)** | Parity with other four coding agents; Best adds apply platforms. |
| **Watch-outs** | Docs warn about dangerous IaC comment triggers in automation contexts. |
| **Gap to full autonomy** | None of the five is a cloud control plane (apply/drift/heal). |

<h5 id="d-deploy-infra-antigravity">Antigravity — <strong>L2</strong> · <a href="#m-deploy-infra-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agents author Terraform/Kubernetes/Actions IaC |
| **Mechanic** | 1) Write IaC. 2) Human apply via existing platform. |
| **Human role** | Applies with platform/policy tools. |
| **Why this level** | **L2:** IaC authoring only; Remote Agents are environments, not Terraform apply. |
| **Vs peers (one line)** | Parity with peers for authoring. |
| **Watch-outs** | Do not confuse remote/cloud workspaces with infra CD. |
| **Gap to full autonomy** | None of the five is a cloud control plane (apply/drift/heal). |

<h5 id="d-deploy-infra-copilot">GitHub Copilot — <strong>L2</strong> · <a href="#m-deploy-infra-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agents author Terraform/Kubernetes/Actions IaC |
| **Mechanic** | 1) Agent writes IaC. 2) Human apply. |
| **Human role** | Owns apply and blast radius. |
| **Why this level** | **L2:** Same IaC authoring pattern. |
| **Vs peers (one line)** | Parity with Claude/Codex/Grok Build/Antigravity. |
| **Watch-outs** | No first-party apply/drift product. |
| **Gap to full autonomy** | None of the five is a cloud control plane (apply/drift/heal). |

<h5 id="d-deploy-infra-codex">Codex — <strong>L2</strong> · <a href="#m-deploy-infra-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agents author Terraform/Kubernetes/Actions IaC |
| **Mechanic** | 1) Draft IaC. 2) Human apply. |
| **Human role** | Applies infra. |
| **Why this level** | **L2:** IaC authoring via agent edits. |
| **Vs peers (one line)** | Parity with peers. |
| **Watch-outs** | No apply integration. |
| **Gap to full autonomy** | None of the five is a cloud control plane (apply/drift/heal). |

<h5 id="d-deploy-infra-grok">Grok Build — <strong>L2</strong> · <a href="#m-deploy-infra-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Agent edits for Terraform, Kubernetes, or Actions. |
| **Mechanic** | 1) Write IaC. 2) A person applies it on their platform. |
| **Human role** | Owns apply and blast radius. |
| **Why this level** | **L2:** Authoring only. |
| **Vs peers (one line)** | Same band as the other four agents. |
| **Watch-outs** | A worktree is not an infra control plane. |
| **Gap to full autonomy** | None of the five applies, drifts, or heals infrastructure. |
| **Sources** | [Overview](https://docs.x.ai/build/overview) |

<h5 id="d-deploy-infra-best">Best-in-class — <strong>L3</strong> · <a href="#m-deploy-infra-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Spacelift / Harness IaC + agent-written modules |
| **Mechanic** | 1) Agent writes modules. 2) Platform plans/applies with policy. 3) Human for exceptions. |
| **Human role** | Owns platform policies and prod apply authority. |
| **Why this level** | **L3:** Spacelift/Harness + agent-written IaC reaches apply-with-policy—still not unattended prod by default. |
| **Vs peers (one line)** | Above all five coding agents on apply plane. |
| **Watch-outs** | Policy and approval design still human. |
| **Gap to full autonomy** | Still not unattended prod by default; none of the five coding agents is a cloud control plane. |

#### Monitor

What “good” looks like at L5: continuous change↔health loop with autonomous detect→diagnose→ticket without human dashboard ownership.

**How to read this row:** None of the five ships change-health. Claude Tag and Antigravity schedules are assistive. Datadog Bits stays in Best.

<h5 id="d-maintain-monitor-claude">Claude Code — <strong>L2</strong> · <a href="#m-maintain-monitor-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Claude Tag** (monitoring connectors e.g. Datadog/Sentry/PagerDuty cited); cloud **scheduled tasks** (research preview); **channels** (research preview); MCP |
| **Mechanic** | 1) Alert/schedule/Slack signal. 2) Claude summarizes/correlates. 3) Optional draft ticket/PR. 4) Human owns health. |
| **Human role** | Owns dashboards, paging, spend limits. |
| **Why this level** | **L2:** Tag/scheduled/channels assist triage—not APM or change-health product. |
| **Vs peers (one line)** | Above Copilot/Codex (L1); below Best (Bits). Grok Build has no watcher. |
| **Watch-outs** | Scheduled tasks/channels often preview; connectors need setup. |
| **Gap to full autonomy** | Assisted triage, not continuous autonomous SRE or a first-party metrics product |
| **Sources** | [Claude Tag](https://claude.com/docs/en/claude-tag), [Scheduled tasks](https://code.claude.com/docs/en/routines), [Channels](https://code.claude.com/docs/en/channels), [MCP](https://code.claude.com/docs/en/mcp) |

<h5 id="d-maintain-monitor-antigravity">Antigravity — <strong>L2</strong> · <a href="#m-maintain-monitor-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/schedule` (poll/digest), `/automation` sidecars, enterprise request/response logging (GCP) |
| **Mechanic** | 1) Cron/automation runs. 2) Agent checks/summarizes. 3) Human acts. |
| **Human role** | Defines schedules; interprets summaries. |
| **Why this level** | **L2:** `/schedule`/`/automation` digests are agent checks, not APM. |
| **Vs peers (one line)** | Similar assistive tier to Claude; far below Best (Bits). Grok Build is L1 here. |
| **Watch-outs** | Enterprise logs ≠ product health monitoring. |
| **Gap to full autonomy** | No built-in SLO/alerting product; monitoring = agent-driven checks + optional enterprise logs |
| **Sources** | [/schedule](https://antigravity.google/docs/commands/schedule/), [/automation](https://antigravity.google/docs/commands/automation/), [Enterprise](https://antigravity.google/docs/enterprise/) |

<h5 id="d-maintain-monitor-copilot">GitHub Copilot — <strong>L1</strong> · <a href="#m-maintain-monitor-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Repo automations (not APM) |
| **Mechanic** | 1) Repo event/schedule. 2) Agent task/comment. 3) No continuous health product. |
| **Human role** | Owns observability stack entirely. |
| **Why this level** | **L1:** Repo automations are event→task, not live service health. |
| **Vs peers (one line)** | Behind Claude/Antigravity assistive triage. Tied with Codex and Grok Build. |
| **Watch-outs** | Do not confuse Agents automations with APM. |
| **Gap to full autonomy** | No first-party APM / change-health product |

<h5 id="d-maintain-monitor-codex">Codex — <strong>L1</strong> · <a href="#m-maintain-monitor-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | No first-party watcher |
| **Mechanic** | 1) External tools only. 2) Optional MCP query if configured. 3) Human owns response. |
| **Human role** | Owns all monitoring. |
| **Why this level** | **L1:** No first-party watcher; MCP-only if wired. |
| **Vs peers (one line)** | Tied with Copilot and Grok Build for absence; behind Claude Tag assist. |
| **Watch-outs** | Custom MCP does not raise built-in score. |
| **Gap to full autonomy** | No native prod telemetry product |

<h5 id="d-maintain-monitor-grok">Grok Build — <strong>L1</strong> · <a href="#m-maintain-monitor-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | No first-party watcher. The in-session scheduler is not APM. MCP to Grafana or Sentry is custom wiring. |
| **Mechanic** | 1) External tools only. 2) A person can paste an alert into a session. 3) The person owns the dashboard. |
| **Human role** | Owns monitoring. |
| **Why this level** | **L1:** No built-in change-health or service watcher in the docs checked. |
| **Vs peers (one line)** | Tied with **Copilot** and **Codex**. Behind **Claude** Tag and **Antigravity** `/schedule`. |
| **Watch-outs** | Do not treat a session scheduler or a status page as production monitoring. |
| **Gap to full autonomy** | No native prod telemetry product. |
| **Sources** | [Overview](https://docs.x.ai/build/overview), [Grok Build](https://x.ai/cli) |

<h5 id="d-maintain-monitor-best">Best-in-class — <strong>L4</strong> · <a href="#m-maintain-monitor-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Datadog Bits** (+ **Bits Release** preview for PR→prod validation) |
| **Mechanic** | 1) Detect. 2) Investigate with telemetry. 3) Tie to change. 4) Progressive signals. 5) Human gate actions. |
| **Human role** | Owns paging, rollback authority, policy. |
| **Why this level** | **L4:** Datadog Bits (+ Bits Release preview) is the high bar. None of the five ships change-health. |
| **Vs peers (one line)** | Above all five coding agents by adding a telemetry and remediation product. |
| **Watch-outs** | Prod actions usually approval-gated; confirm Bits Release GA status. |
| **Gap to full autonomy** | Prod actions usually approval-gated |
| **Sources** | [Bits Remediation](https://docs.datadoghq.com/bits_ai/bits_remediation.md), [Bits Release](https://www.datadoghq.com/blog/bits-release/) |

#### Incident response

What “good” looks like at L5: alert→investigate→remediate→verify with on-call product semantics (Bits/Paige class).

**How to read this row:** Coding agents can draft fix PRs from signals; none replace SRE/on-call products at L4+.

<h5 id="d-maintain-incident-claude">Claude Code — <strong>L2</strong> · <a href="#m-maintain-incident-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Claude Tag** (Team/Enterprise); cloud scheduled tasks (research preview); channels (preview); `anthropics/claude-code-action@v1` |
| **Mechanic** | 1) Signal in. 2) Diagnose. 3) Draft/push PR. 4) Human deploy/rollback. |
| **Human role** | Incident commander; approves deploy/rollback. |
| **Why this level** | **L2:** Tag/Action/schedule can draft fix PRs from signals—not an IR product. |
| **Vs peers (one line)** | Comparable to Copilot/Codex/Grok Build incident assist; behind Bits/Paige Best. |
| **Watch-outs** | Claude Tag Team/Enterprise; not 24/7 unless you schedule/cloud. |
| **Gap to full autonomy** | Not an on-call investigate→remediate→verify product like Bits/Paige. |
| **Sources** | [Claude Tag](https://claude.com/docs/en/claude-tag), [Slack migration](https://code.claude.com/docs/en/slack), [GitHub Actions](https://code.claude.com/docs/en/github-actions), [Scheduled tasks](https://code.claude.com/docs/en/routines) |

<h5 id="d-maintain-incident-antigravity">Antigravity — <strong>L2</strong> · <a href="#m-maintain-incident-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/goal` fix loops, `/boost`, `/automation`, `/schedule`, browser for repro where allowed |
| **Mechanic** | 1) Ad-hoc prompt/automation. 2) Investigate/fix. 3) Human escalates. |
| **Human role** | Owns escalation and prod access. |
| **Why this level** | **L2:** `/goal`/`/boost`/automation ad-hoc triage—no on-call product. |
| **Vs peers (one line)** | Similar L2 assist tier; weaker than Best SRE agents. |
| **Watch-outs** | No paging/runbook product in docs. |
| **Gap to full autonomy** | No first-party investigate→remediate→verify IR product |
| **Sources** | [Goal](https://antigravity.google/docs/commands/goal/), [/automation](https://antigravity.google/docs/commands/automation/), [Subagents](https://antigravity.google/docs/subagents/) |

<h5 id="d-maintain-incident-copilot">GitHub Copilot — <strong>L2</strong> · <a href="#m-maintain-incident-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Automations; assign cloud agent; security campaigns |
| **Mechanic** | 1) Event/issue. 2) Cloud agent investigates. 3) PR. 4) Human remediates prod. |
| **Human role** | Owns incident process. |
| **Why this level** | **L2:** Automations/cloud agent assignment can open fix PRs from events. |
| **Vs peers (one line)** | Parity with Claude/Codex/Grok Build assist; behind Best. |
| **Watch-outs** | Not a runbook/on-call system. |
| **Gap to full autonomy** | Not documented as unattended L5. |

<h5 id="d-maintain-incident-codex">Codex — <strong>L2</strong> · <a href="#m-maintain-incident-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Cloud tasks; <code>openai/codex-action</code>; MCP if wired |
| **Mechanic** | 1) Context in. 2) Investigate. 3) PR. 4) Human ships fix. |
| **Human role** | Owns on-call and prod actions. |
| **Why this level** | **L2:** Cloud tasks/Action/MCP can investigate toward a PR. |
| **Vs peers (one line)** | Parity with other L2 coding-agent IR assists. |
| **Watch-outs** | Triggers and context packaging are custom. |
| **Gap to full autonomy** | Not documented as unattended L5. |

<h5 id="d-maintain-incident-grok">Grok Build — <strong>L2</strong> · <a href="#m-maintain-incident-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | A person starts a session; `/goal` when that command is enabled. No on-call product. |
| **Mechanic** | 1) Someone brings logs or a ticket. 2) Grok investigates and may draft a fix. 3) The person deploys or rolls back. |
| **Human role** | Owns paging, comms, and prod actions. |
| **Why this level** | **L2:** Ad-hoc triage when a person starts it. No auto-rollback. |
| **Vs peers (one line)** | Same assist band as **Claude / Copilot / Codex**. Behind **Best** Bits / Paige. |
| **Watch-outs** | Workflows the team authors are not an incident product. |
| **Gap to full autonomy** | Alert → approved remediation → verify, unattended. |
| **Sources** | [Modes](https://docs.x.ai/build/modes-and-commands) |

<h5 id="d-maintain-incident-best">Best-in-class — <strong>L4</strong> · <a href="#m-maintain-incident-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | **Datadog Bits Remediation**; **PagerDuty Paige** |
| **Mechanic** | 1) Alert. 2) Investigate. 3) Propose remediate. 4) Approve. 5) Verify. |
| **Human role** | Approves remediations; owns severity. |
| **Why this level** | **L4:** Datadog Bits Remediation + PagerDuty Paige-class loops are the IR high bar. |
| **Vs peers (one line)** | Above all five coding agents for true IR products. |
| **Watch-outs** | Remediation usually approval-gated. |
| **Gap to full autonomy** | Production actions are usually still approval-gated by design. |
| **Sources** | [Bits Remediation](https://docs.datadoghq.com/bits_ai/bits_remediation.md), [Paige](https://docs.pagerduty.com/ai-automation/advance/sre-agent) |

#### Debt / refactor

What “good” looks like at L5: continuous unattended debt/vuln elimination with auto-merge (not documented as finished capability).

**How to read this row:** Reward **scheduled/event sweeps → PR** (automations, routines, Agentic Workflows)—human merge still expected.

<h5 id="d-maintain-debt-claude">Claude Code — <strong>L3</strong> · <a href="#m-maintain-debt-claude"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Cloud scheduled tasks via `/schedule` (alias `/routines`; **research preview**); GitHub Action cron/`prompt` automation with `anthropics/claude-code-action@v1` |
| **Mechanic** | 1) Schedule/event. 2) Audit. 3) Open PR. 4) Human review/merge. |
| **Human role** | Prioritizes and merges debt PRs. |
| **Why this level** | **L3:** Scheduled tasks (preview) + Action cron can open debt/vuln PRs for human review. |
| **Vs peers (one line)** | Parity with Copilot/Codex/Antigravity automation sweeps. Grok Build is thinner (**L2**). |
| **Watch-outs** | Scheduled tasks research preview—score conservatively. |
| **Gap to full autonomy** | Continuous unattended debt elimination is not documented as a finished product capability. Scheduled tasks are research preview. |
| **Sources** | [Scheduled tasks](https://code.claude.com/docs/en/routines), [GitHub Actions](https://code.claude.com/docs/en/github-actions) |

<h5 id="d-maintain-debt-antigravity">Antigravity — <strong>L3</strong> · <a href="#m-maintain-debt-antigravity"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | `/automation` persistent sidecars (App Automations tab); conversation `/schedule` timers; headless `agy -p` / `--print` in CI |
| **Mechanic** | 1) Cron/automation. 2) Agent sweep. 3) PR. 4) Human merge. |
| **Human role** | Accepts `/learn`/sweep PRs. |
| **Why this level** | **L3:** `/automation` + `/schedule` + headless CI support recurring sweeps. |
| **Vs peers (one line)** | Parity with other automation-capable peers. |
| **Watch-outs** | `/schedule` is conversation-scoped; prefer `/automation` for durable jobs. |
| **Gap to full autonomy** | Continuous unattended debt elimination is not documented as a finished product capability. |
| **Sources** | [/automation](https://antigravity.google/docs/commands/automation/), [/schedule](https://antigravity.google/docs/commands/schedule/), [Headless](https://antigravity.google/docs/cli/headless) |

<h5 id="d-maintain-debt-copilot">GitHub Copilot — <strong>L3</strong> · <a href="#m-maintain-debt-copilot"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Copilot **automations** (cloud/local); repository **GitHub Agentic Workflows (GA)** (markdown → Actions); shared Automations; security campaigns / agentic autofix for CodeQL alerts |
| **Mechanic** | 1) Schedule/event. 2) Agent/workflow. 3) PR/issue. 4) Human merge. |
| **Human role** | Reviews safe-outputs/PRs. |
| **Why this level** | **L3:** Automations + Agentic Workflows GA support scheduled/event debt/security sweeps—still human merge, not continuous unattended elimination. |
| **Vs peers (one line)** | Parity with peers; strong GitHub-native packaging. |
| **Watch-outs** | Private/internal + policy requirements for some automations; GA packaging ≠ L4 continuous debt product. |
| **Gap to full autonomy** | Continuous unattended debt elimination is not documented as a finished product capability. |
| **Sources** | [Automations](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-automations), [Agentic Workflows](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows), [Security campaigns](https://docs.github.com/en/code-security/concepts/security-at-scale/about-security-campaigns) |

<h5 id="d-maintain-debt-codex">Codex — <strong>L3</strong> · <a href="#m-maintain-debt-codex"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | ChatGPT/Codex **scheduled tasks** (web/desktop; CLI has no Scheduled UI); `openai/codex-action@v1` in cron GitHub Actions workflows; **Codex Security Cloud** (research preview) |
| **Mechanic** | 1) Schedule/CI cron (or Security Cloud research session). 2) Agent audit / vuln pass. 3) PR. 4) Human merge. |
| **Human role** | Reviews and merges; treats Security Cloud as preview research assist. |
| **Why this level** | **L3:** Scheduled tasks + codex-action cron can drive recurring PRs; Security Cloud preview does not raise to L4/L5. |
| **Vs peers (one line)** | Parity with peers; scheduler UI is web/desktop-centric; Security Cloud is preview-differentiator only. |
| **Watch-outs** | CLI lacks Scheduled UI; Security Cloud is research preview—do not score as production debt product. |
| **Gap to full autonomy** | Continuous unattended debt elimination is not documented as a finished product capability. |
| **Sources** | [Scheduled tasks](https://learn.chatgpt.com/docs/automations.md), [codex-action](https://github.com/openai/codex-action) |

<h5 id="d-maintain-debt-grok">Grok Build — <strong>L2</strong> · <a href="#m-maintain-debt-grok"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | In-session scheduler; a cron the team writes around `grok -p`. No security-sweep or vulnerability-remediation agent found. |
| **Mechanic** | 1) A person leaves a session scheduled, or wires cron. 2) The agent audits what the prompt says. 3) A person reviews the diff. |
| **Human role** | Builds the schedule and merges. |
| **Why this level** | **L2:** Possible, with heavy setup. Not a first-party automation product like **Copilot** workflows or **Codex** scheduled tasks. |
| **Vs peers (one line)** | Thinner than **Copilot / Codex / Antigravity** **L3** sweep products. |
| **Watch-outs** | The session scheduler runs while the session is open; a durable task runs once when the session is reopened. That is not org-wide cron. |
| **Gap to full autonomy** | Continuous unattended debt removal. |
| **Sources** | [Overview](https://docs.x.ai/build/overview), [Modes](https://docs.x.ai/build/modes-and-commands) |

<h5 id="d-maintain-debt-best">Best-in-class — <strong>L3</strong> · <a href="#m-maintain-debt-best"><strong>↑ matrix cell</strong></a></h5>

| | |
| --- | --- |
| **Tools** | Devin automations + Copilot or Codex scheduled sweeps |
| **Mechanic** | 1) Schedule/event. 2) Proactive PR. 3) Human merge. |
| **Human role** | Owns priority and merge. |
| **Why this level** | **L3:** Devin automations plus a scheduled coding-agent sweep—still human merge; no credible L5 continuous debt elimination. |
| **Vs peers (one line)** | Combines proactive agents; same L3 ceiling as peers on autonomy. |
| **Watch-outs** | Volume of debt PRs needs triage discipline. |
| **Gap to full autonomy** | Continuous unattended debt elimination is not documented as a finished product capability. |


---

## Decision guide
<a id="decision-guide"></a>

**Do not pick from an equal-weight average.** Weight the stages you care about (**Track A**). When the bottleneck is Implement and you care about patch success + $/latency, also consult [Track B — outcome quality](agentic-sdlc-outcome-quality.md).

| If your bottleneck is… | Prefer | Why |
| --- | --- | --- |
| Editable implementation plan → build | **Grok Build** (**L4** Implementation plan) | Hard edit-block until the plan is approved |
| Intent / ticket intake | **Linear** / **Copilot** (issues) | Best-in-class Linear; Copilot strongest among the five on GitHub issues |
| Keep GitHub PRs green / CI fix | **GitHub Copilot** or **Claude Ship** (both **L4** CI/CD) | Copilot `/pr` + Agent Merge; Claude PR Steward + `/ship` (Team/Enterprise, beta). Grok Build is headless invoke only (**L3**) |
| Coding harness + Chrome verify + Ship | **Claude Code** | `/plan`, Chrome, Claude Ship, Actions, scheduled tasks, Claude Tag |
| Terminal/Cloud + GH Action + PR review | **Codex** | Cloud env, `@codex review`, and `codex-action`. Grok Build has the local loop and no PR bot in the docs checked |
| Parallel local agents + browser verify + Gemini SDK | **Antigravity** | Strong agent/browser/SDK; thinner merge/approvals |
| Implement **quality / $/task** (not coverage) | See **[Track B](agentic-sdlc-outcome-quality.md)** | CAI v2.1 re-checked 2026-12-01; harness+model, not Ln |
| UX authoring | **Figma AI / Make** | None of the five. Grok Build has no Figma or browser product in the docs checked |
| Prod monitor / incident | **Datadog Bits / Paige** | None of the five ships change-health after the column swap. Bits Release for progressive delivery |

**One primary coding-agent platform today (Track A coverage):** **GitHub Copilot** or **Claude Ship** when PR, CI, or merge is the bottleneck. **Grok Build** when the pain is a local terminal plan→implement loop. It is not the widest span: review is **L3**, end-to-end and monitor are **L2** and **L1**. Pair with Figma and an observability/SRE product. Re-check Track B before standardizing on a harness for cost or quality.

**Shared blockers to L5:** design authoring, infra/CD control planes, AI SRE stacks, and documented human/policy gates.

---

## Primary sources

Official docs cited per cell in Deep dive. Key entry points:

- **Claude Code** — [Overview](https://code.claude.com/docs/en/overview), [Permission modes](https://code.claude.com/docs/en/permission-modes), [Claude Ship](https://code.claude.com/docs/en/claude-ship) / [product](https://claude.com/product/claude-ship), [`/ship`](https://code.claude.com/docs/en/ship-command), [Code Review](https://code.claude.com/docs/en/code-review), [PR Steward](https://code.claude.com/docs/en/pr-steward), [Approvals](https://code.claude.com/docs/en/approvals), [Scheduled tasks](https://code.claude.com/docs/en/routines), [GitHub Actions](https://code.claude.com/docs/en/github-actions), [Chrome](https://code.claude.com/docs/en/chrome), [Claude Tag](https://claude.com/docs/en/claude-tag).
- **Google Antigravity** — [Overview](https://antigravity.google/docs/overview/), [Implementation plan](https://antigravity.google/docs/implementation-plan/), [Browser](https://antigravity.google/docs/browser/), [Headless CLI](https://antigravity.google/docs/cli/headless/), [Automation](https://antigravity.google/docs/commands/automation/), [Schedule](https://antigravity.google/docs/commands/schedule/), [Subagents](https://antigravity.google/docs/subagents/), [Goal](https://antigravity.google/docs/commands/goal/), [Features](https://antigravity.google/docs/features/).
- **GitHub Copilot** — [About agents](https://docs.github.com/en/copilot/concepts/agent-capabilities/about-agents/about-github-copilot-agents), [Copilot on GitHub](https://docs.github.com/en/copilot/concepts/copilot-surfaces/copilot-on-github), [Code review](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/code-review), [Configure code review](https://docs.github.com/en/copilot/how-tos/copilot-on-github/set-up-copilot/configure-code-review), [IDE Plan mode](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/use-copilot-agents/use-plan-mode), [`/pr`](https://docs.github.com/en/copilot/how-tos/copilot-cli/use-copilot-cli/manage-pull-requests), [Agent Merge](https://docs.github.com/en/copilot/how-tos/copilot-on-github/use-copilot-agents/watch-and-fix-pull-requests), [Automations](https://docs.github.com/en/copilot/how-tos/use-copilot-agents/cloud-agent/create-automations), [Agentic Workflows](https://docs.github.com/en/copilot/concepts/agent-capabilities/agent-powered-workflows-and-operations/about-github-agentic-workflows), [Changelog: Max + approvals](https://github.blog/changelog/2026-10-28-copilot-code-review-merge-with-confidence-with-max-and-approvals/), [Changelog: Agent Merge on github.com](https://github.blog/changelog/2026-10-28-agent-merge-watches-and-fixes-pull-requests-in-the-cloud/).
- **Codex** — [CLI](https://learn.chatgpt.com/docs/codex/cli), [AGENTS.md](https://learn.chatgpt.com/docs/agent-configuration/agents-md), [Subagents](https://learn.chatgpt.com/docs/agent-configuration/subagents), [GitHub review](https://learn.chatgpt.com/docs/third-party/github), [Cloud environments](https://learn.chatgpt.com/docs/environments/cloud-environments), [Scheduled tasks](https://learn.chatgpt.com/docs/automations), [codex-action](https://github.com/openai/codex-action).
- **Grok Build** — [Overview](https://docs.x.ai/build/overview), [Modes and commands](https://docs.x.ai/build/modes-and-commands), [Plan mode](https://x.ai/docs/build/features/plan-mode), [Product page](https://x.ai/cli), [Plan and implement](https://x.ai/grok/use-cases/code-planning).
- **Best-in-class references** — [Linear Agent](https://linear.app/docs/linear-agent), [Figma AI](https://www.figma.com/ai/), [Figma Make](https://www.figma.com/blog/figma-make-now-on-your-local-code/), [Figma Specs](https://www.figma.com/specs/), [Devin](https://devin.ai/), [Momentic](https://momentic.ai/docs/get-started/how-momentic-works), [mabl](https://help.mabl.com/hc/en-us/articles/37947539774612-Agentic-test-authoring-capabilities), [Datadog Bits Remediation](https://docs.datadoghq.com/bits_ai/bits_remediation.md), [Bits Release](https://www.datadoghq.com/blog/bits-release/), [PagerDuty Paige](https://docs.pagerduty.com/ai-automation/advance/sre-agent), [Harness CD](https://www.harness.io/products/use-cases/ai-dlc), [Spacelift](https://spacelift.io/).
