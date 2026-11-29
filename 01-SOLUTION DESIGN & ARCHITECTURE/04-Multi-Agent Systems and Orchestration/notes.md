#### Multi-Agent Systems: Orchestrator-Worker Shape, Justification Criteria, and Token Economics

A multi-agent system splits one large task across multiple agents. Two exam skills matter: (1) knowing when multi-agent is justified, and (2) orchestrating agents to prevent classic failure modes.

1. The Production-Proven Shape: Orchestrator-Worker

* Lead agent (coordinator): Analyses the goal, develops a strategy, decomposes the goal into subtasks, spawns subagents in parallel, and synthesises the results they return.
* Subagents: Explore in parallel, work alone, and each operates inside its own context window.

2. When Multi-Agent IS Justified (Breadth-First Work)
Multi-agent excels when work covers many independent directions that split cleanly into parallel parts:

1. Research across independent directions (open-ended exploration along separate angles).
2. Analysis of many independent units (deep inspection of many separate documents, accounts, or items).
3. Tasks exceeding a single context window (too much data for one agent to hold at once).
4. Work needing distinct specialisms with different tools and permissions (isolating specialized tools or restricted access per subagent).

3. When Multi-Agent Is NOT Justified

* Agents must share context tightly.
* Agents depend on each other's intermediate results (one direction needs another's answer before continuing).
* Most coding tasks (Anthropic's assessment: coding usually has fewer truly parallelisable parts than research).
* Any task one agent handles well on its own (no parallel breadth, no separate tools/permissions needed).

4. Token Costs and the Value Case (Anthropic Production Data)

| Architecture | Approximate Token Usage (vs. Chat) | Architectural Implication |
| --- | --- | --- |
| Standard Chat | 1x (baseline) | Lowest token cost. |
| Single Agent | ~4x chat | Moderate overhead; justified when the path cannot be scripted. |
| Multi-Agent System | ~15x chat | High overhead because each subagent spends its own tokens. Requires an explicit value case proving the business value justifies the cost. |

---
**Example**

Scenario: A Private Equity Firm Running Pre-Acquisition Due Diligence on a Target Company

Before spending $80 million to acquire a logistics company, the firm needs a comprehensive risk report covering market competitors, 60 existing fleet leases, and financial compliance.

* Why Multi-Agent (Orchestrator-Worker) Is Justified Here:
* Coordinator (lead agent): Reads the acquisition brief, builds a due-diligence strategy, splits the work into independent parallel tracks, and synthesises the final executive risk memo.
* Research across independent directions: Three market-research subagents independently investigate three competing logistics firms across public filings, news, and customer reviews. None of them needs another's findings to work.
* Analysis of many independent units + Exceeding one context window: Sixty lengthy fleet lease PDFs are far too large for one context window. Subagents inspect batches of leases in parallel, each using its own context window to flag early-termination penalties.
* Distinct specialisms with different tools and permissions: The financial subagent gets read-only API access to the target's accounting ledger, while the market subagents only get web-search tools and cannot touch confidential financial data.
* The Value Case (~15x Token Cost): Running this multi-agent sweep consumes roughly 15x the tokens of a normal chat (say, $40 in API costs). Avoiding even one hidden $2 million lease liability easily justifies the token spend, giving the proposal a rock-solid value case.


* When Multi-Agent Would Be the WRONG Answer at the Same Firm:
* *Tightly coupled coding task:* After the acquisition, the firm wants to refactor a core routing algorithm inside a single monolithic codebase where changing one function breaks five others. Because the subtasks depend heavily on each other's intermediate changes and require tightly shared context, a multi-agent setup would struggle and waste tokens.
* *Single-agent task:* Summarizing a single 10-page HR policy handbook fits in one context window, has no parallel breadth, and needs no separate tool permissions. Proposing a multi-agent system here is an automatic wrong answer on the exam, no matter how cleanly the coordinator is designed.
---

#### Multi-Agent Delegation, Failure Modes, and Orchestration Strategy

In a multi-agent system, delegation quality determines system quality because the brief is all a subagent knows.

1. The Four Required Parts of an Effective Subagent Brief
Without detailed task descriptions, subagents duplicate work, leave gaps, or miss required information. Every subagent brief must include:

1. An explicit objective: Exactly what question or data point to retrieve.
2. An expected output format: The exact structure required for the return payload.
3. Tool and source guidance: Which tools and authoritative sources to use (and how).
4. Clear task boundaries: Explicitly stating what is in scope and what is *excluded* (so subagents do not step on each other).

*Rule:* A vague prompt like "Research this topic" is a system defect.

2. The Four Classic Failure Modes (Signatures and Root Causes)

| Failure Mode | Signature (Symptom in Output) | Root Cause | Exam Fix |
| --- | --- | --- | --- |
| Narrow decomposition | Systematic gaps (whole required aspects are missing). | Coordinator split a broad goal into subtopics that only covered part of it (NOT subagent weakness or low agent count). | Fix the coordinator's decomposition so all required dimensions are assigned. |
| Duplicated work | Near-identical sections appearing in the final synthesis. | Coordinator failed to partition boundaries, causing overlapping subagent scopes. | Assign mutually exclusive boundaries in each subagent brief. |
| Effort mismatch | Spawning many subagents (e.g., 10+) for a simple fact-check. | Coordinator did not scale agent count and tool budget to task complexity. | Match agent count and tool budget to complexity (1 agent + a few tool calls for simple fact-finding; many subagents only for genuinely complex research). |
| Lost attribution | Confident, uncitable claims in the final report (nobody can trace the source). | Subagents passed findings as free prose across agent boundaries. | Pass structured claim and source data across every agent boundary. |

* Combined Signature Rule: Duplication + Gaps in the same output = unpartitioned decomposition. Both start in the coordinator's briefs, so the fix belongs in the coordinator's briefing strategy.

3. The Four Pillars of Orchestration Strategy

1. Parallel where independent, sequential where dependent: Run independent subtasks in parallel to reduce wall-clock time (real elapsed time). Run dependent steps sequentially (e.g., wait for all parallel research subagents to finish before running the final comparison).
2. Durable state and checkpointing: For long-running systems, save progress at checkpoints so a mid-run failure resumes from the last saved point instead of restarting from zero. At 15x token cost, full restarts are too expensive.
3. Observability of agent decisions: Design upfront so you can inspect which agent did what, which tools it used, and what it cost.
4. Through-the-coordinator as the default topology: Route communication through the coordinator rather than peer-to-peer by default. This keeps control and observability concentrated in one place.

---

**Example**

Scenario: A Hospitality Chain Evaluating Four Candidate Cities for a New Flagship Hotel

A hotel group uses an orchestrator-worker multi-agent system to evaluate four cities (Austin, Nashville, Denver, and Raleigh) on zoning laws, average room rates, and local labor costs, then produce a final recommendation report.

* Effective Subagent Briefs (All 4 Elements):
Instead of telling subagents "Research hotel expansion in these cities" (a defect), the coordinator gives Subagent 1 a strict brief:
* *Explicit objective:* Gather commercial hotel zoning limits, 2026 average daily rates (ADR), and hospitality wage floors for Austin only.
* *Expected output format:* JSON array of `{ "metric", "value", "source_url", "retrieval_date" }`.
* *Tool and source guidance:* Use the municipal zoning database tool and the Bureau of Labor Statistics API, not travel blogs.
* *Clear task boundaries:* Cover Austin exclusively; exclude Nashville, Denver, and Raleigh.


* How the Four Failure Modes Show Up (and Get Fixed):
* *Narrow decomposition:* If the final report has zoning and room rates for all four cities, but zero labor cost data anywhere, the problem is not weak subagents. The coordinator forgot to include labor costs when decomposing the goal.
* *Duplicated work + Gaps (Unpartitioned decomposition):* If the coordinator fails to assign cities strictly, two subagents both research Austin (producing near-identical Austin sections) while nobody checks Raleigh (leaving a gap). Spawning two more agents with the same vague brief only creates more Austin duplicates. The fix is partitioning the coordinator's briefs cleanly: one city per subagent.
* *Effort mismatch:* Later, an executive asks a simple follow-up: "What is Austin's current hotel occupancy tax rate?" Spawning 10 subagents for that single lookup is an effort mismatch. Scaling rules direct the coordinator to use 1 agent with a couple of tool calls.
* *Lost attribution:* If subagents return free-prose paragraphs, the coordinator synthesizes "Denver has the lowest labor cost at $18/hr," but legal reviewers cannot trace where `$18/hr` came from. Requiring structured claim-and-source JSON across every boundary keeps every number citable.


* Orchestration Strategy in Action:
* *Parallel vs. Sequential:* All four city subagents run in parallel to cut wall-clock time (none depends on another). The final city-by-city ranking runs sequentially after all four return.
* *Durable state and checkpointing:* If the municipal API times out while Subagent 4 is checking Raleigh, the system saves checkpoints for Austin, Nashville, and Denver. On retry, it resumes at Raleigh instead of paying the 15x token cost to re-run all four cities.
* *Observability and Default Topology:* Every subagent reports back through the coordinator (not peer-to-peer), giving the engineering team one central place to trace which agent checked which city, which APIs it called, and the exact token cost of each city's analysis.





---
#### Key Exam Traps and Wrong-Option Distractors

* The "Well-Designed Multi-Agent" trap: Even if an answer choice describes a clean, competent orchestrator-worker setup, it is still the wrong answer if one agent could handle the task (no parallel breadth, fits in one context window, no need for separate tools/permissions). Always justify the architecture *first*.
* Ignoring the ~15x token cost and missing the "Value Case": Multi-agent systems cost roughly 15x the tokens of chat (compared to ~4x for a single agent) because every subagent spends its own tokens inside its own context window. Any proposal that recommends multi-agent without a clear value case (showing why the business value justifies the 15x cost) is incomplete and usually a distractor.
* Using Multi-Agent for tightly coupled work or most coding tasks: Watch out for scenarios where Step B depends on Step A's intermediate discoveries, or where agents must constantly share context. Multi-agent struggles here. Specifically remember Anthropic's engineering assessment: most coding tasks have fewer truly parallelisable parts than research does, so multi-agent is often a trap on coding questions.
* Forgetting why subagents solve context limits: Each subagent runs in its own separate context window. That is both a strength (it lets you tackle tasks that exceed a single context window) and a cost driver (separate context windows multiply token usage).
* Blaming the subagents instead of the coordinator: When a multi-agent output has systematic gaps (narrow decomposition) or near-identical sections (duplicated work), exam distractors will suggest upgrading the subagent model, giving subagents better search tools, or spawning more subagents. All of those are wrong. The root cause is the coordinator's decomposition and briefing strategy, not subagent capability or agent count. Adding more agents with overlapping briefs only produces *more* overlap.
* Spotting the combined signature ("Duplication + Gaps"): If an exam scenario describes a final report that repeats the same information in two places *and* completely misses another required dimension, immediately diagnose unpartitioned decomposition in the coordinator's briefs.
* Letting agents pass findings as free prose: A sneaky distractor lets subagents return "concise natural-language summaries" to the coordinator to save tokens. That causes lost attribution, where the synthesis makes confident, uncitable claims. Always look for the option that passes structured claim and source data across every agent boundary.
* Treating vague delegation as "giving the agent autonomy": Instructions like "Research this topic" are explicitly classified as a defect, because the brief is literally all a subagent knows. Every valid brief must specify all four elements: objective, output format, tool/source guidance, and clear task boundaries.
* Ignoring restart economics in long-running runs: Because multi-agent systems run at roughly 15x token cost, restarting a failed job from scratch is an expensive anti-pattern. Any option for a long-running multi-agent workflow that lacks durable state and checkpointing is a distractor.
* Jumping straight to peer-to-peer agent messaging: Distractors often propose letting subagents talk directly to each other "to coordinate in real time." On this exam, through-the-coordinator is the default communication topology because it concentrates control and observability in one place.

---
