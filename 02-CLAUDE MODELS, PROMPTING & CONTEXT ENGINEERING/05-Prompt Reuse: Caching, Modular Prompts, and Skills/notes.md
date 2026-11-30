#### Three Prompt Reuse Mechanisms
A prefix is the opening part of a prompt. Three distinct mechanisms solve three different reuse problems:

| Mechanism | Problem It Solves |
| --- | --- |
| Prompt caching | Stops a repeated prompt prefix from costing full input price on every request. |
| Modular prompts | Stops multiple features from keeping separate copies of the same policy text that drift apart over time. |
| Skills | Gives occasional access to a long, detailed procedure without paying for its tokens on every request. |

Example (E-commerce Marketplace Seller Support):

* Prompt caching: The main seller chat assistant sends the same 15k-token marketplace fee handbook at the start of every ticket.
* Modular prompts: The payout bot, return-dispute bot, and listing-appeal bot all pull from one shared `seller_suspension_policy` module.
* Skills: A 10-page "EU Cross-Border VAT Audit" procedure loads only on rare tickets involving European tax holds.

---

#### Prefix Mechanics: Stability First

* Strict creation order: Cache prefixes build in the order `tools` -> `system` -> `messages`. A change at any level invalidates that level and everything after it.
* Front-load stability: Place static content first (tool definitions, static system prompt, policy documents, few-shot examples) and dynamic per-request content last (timestamps, live user messages).
* Breakpoints: Mark where the cacheable prefix ends. They can be set explicitly or managed automatically.
* Duration and warmth: Cache entries are short-lived by default, with a longer duration available as an option. Every cache use refreshes the entry at no additional cost, keeping steady traffic warm (not expired) indefinitely.
* Minimum length and silent misses: Each model enforces a minimum cacheable prefix length. Shorter prompts run uncached without an error.
* Diagnosing near-zero hit rates: Check for (1) dynamic content placed too early, or (2) a prefix shorter than the model's minimum.

Example (E-commerce Marketplace Seller Support):

* Correct layout: Order-lookup tool schemas first, then the static seller handbook and 4 few-shot examples with an explicit breakpoint at the end of the examples, and the current timestamp plus seller message at the very bottom.
* Near-zero hit rate causes: An engineer puts `Current Time: 14:02:11` inside the system prompt (breaks every call), or a tiny 300-token shipping-label bot falls under the model's minimum prefix length and runs uncached with no API error.

---

#### Cache Economics and What Caching Is Not

* Cost pattern:
* Cache writes cost a premium over base input.
* Longer duration carries a higher write premium.
* Cache reads receive a large discount on every reused token.

* Pick the short default TTL when traffic is frequent enough to keep refreshing the cache for free. Pay the higher write premium for the longer TTL only when your gaps between requests are wider than the default TTL, yet still frequent enough to get enough reads to break even.
Example

    * Steady traffic (1 request every minute): Use the short default TTL. You pay the lower write premium once, and every hit refreshes the timer at no extra cost, keeping it warm all day. Paying the higher write premium for a long TTL here would waste money.
    * Gapped traffic (1 request every 20 minutes): The short TTL expires between calls, forcing you to pay a new write fee every time. Here, paying the higher write premium for the longer TTL once saves money because the next several calls land as cheap cache reads instead of fresh writes.

* Break-even point: Recovers the write premium within the first read or two, depending on the chosen duration.
* High-volume benefit: The read discount dominates, cutting both per-request cost and time to first token (TTFT) because cached prefix tokens are not processed again.
* Sporadic traffic trap: When requests arrive outside the TTL (entry lifetime), each call pays a fresh write premium with no read savings. Never blindly "cache everything"; do the arithmetic.
* What caching is NOT:
1. Not persistence: Entries expire when the TTL runs out.
2. Not freeing window space: Cached tokens still count against the context window (objective 2.4).
3. Not a quality booster: Output accuracy is unchanged.


Example (E-commerce Marketplace Seller Support):

* High volume (worth caching): General seller support handles 500 tickets per hour; continuous hits keep the default TTL warm all day, cutting both token bills and TTFT.
* Sporadic traffic (not worth caching): A specialized "Annual Flash-Sale Appeal" endpoint runs once every 3 hours (past the TTL), paying the write premium every time with zero read hits.
* Wrong expectations: Enabling caching on the seller handbook will not prevent a 200K context window overflow, store a seller's session overnight, or make policy answers more accurate.

---

#### Modular Prompts

Think of a modular prompt like building with LEGO bricks instead of carving a statue out of one solid block of stone.

Normally, if a company has 10 AI features, developers copy-paste the company's rules into 10 separate prompt files. Over time, people edit different copies, and the 10 prompts drift out of sync. When a company policy changes, you have to hunt down all 10 files (and you will probably miss one).

With modular prompts, you store reusable, versioned sections in a single shared library (such as `role`, `policy`, `task_instructions`, `format_contract`, and `examples`). Each feature assembles its final prompt by snapping together the shared sections it needs plus its own unique instructions.

Why It Matters (3 Exam Points)

1. Single source of truth (Maintenance): You review and edit a shared policy section once, and every feature using it updates automatically.
2. Cross-feature cache design (Cost and Latency): Placing shared, stable sections before feature-specific sections creates an identical opening prefix across different features, maximizing cache hits.
3. Managed asset (Governance): Extends template discipline (objective 2.2) across the whole organization, giving prompts clear ownership, review, and eval coverage.

Example (Airline Support App with 3 Bots):

An airline runs a Baggage Bot, a Rebooking Bot, and a Loyalty Bot.

* The Shared Library: Contains `airline_tone_v2` and `passenger_rights_policy_v5` (owned by Legal, covered by evals).
* How each bot assembles its prompt (in cache-friendly order):
* Baggage Bot: `[airline_tone_v2]` + `[passenger_rights_policy_v5]` + `[baggage_claim_task]`
* Rebooking Bot: `[airline_tone_v2]` + `[passenger_rights_policy_v5]` + `[flight_change_task]`
* Loyalty Bot: `[airline_tone_v2]` + `[passenger_rights_policy_v5]` + `[points_redemption_task]`


* What happens when EU flight-delay compensation laws change: Legal updates `passenger_rights_policy_v5` to `v6` in one place; all three bots immediately follow the new rule with zero drift.
* What happens to caching: Because all three bots start with the exact same `[airline_tone_v2] + [passenger_rights_policy_v5]` block before their unique task instructions, they share the same cached prefix. If someone accidentally put `[baggage_claim_task]` *above* `[passenger_rights_policy_v5]`, that shared cache prefix would break.

---

#### Skills and Progressive Disclosure

* Anatomy of a Skill: A folder containing a SKILL.md file, plus optional reference files and executable scripts.
* YAML frontmatter: Settings block at the top of SKILL.md with name and description (both have maximum lengths), followed by the instruction body. The description is the trigger and must specify what the Skill does and when to use it.
* Monolithic prompt contrast: A monolithic system prompt packs every capability into one prompt, billing you for unused instructions on every request.

Progressive Disclosure (3 Token-Saving Levels):
|Level	| What Loads| Context / Token Impact |
|-|-|-|
|Metadata only| Skill name and description into the system prompt at startup.| Very small, fixed token count per Skill; many Skills can be installed at negligible cost.
|Instruction body|Full SKILL.md body| Loads only when a task triggers the Skill.
|Bundled resources | Reference files and executable scripts.| Reference files cost nothing until read. Scripts execute and only their output enters context.

Surface Behavior (No Cross-Surface Sync):

Anthropic offers Claude across three separate **surfaces** (places where you run Claude): the **API** (your backend code), **claude.ai** (the web/desktop chat app), and **Claude Code** (the local developer coding agent).

Each surface stores and runs Custom Skills differently, and they do not connect to each other.

1. No Cross-Surface Sync

* If you create a Custom Skill in one surface, it stays **only** in that surface. It will not automatically appear in the other two. If your company needs the same Skill in Claude Code, claude.ai, and a production API app, you must upload or deploy it to each surface separately.

2. API Skills (Workspace-Wide + Code Execution Tool Required)

* **Workspace-wide:** You upload the Skill to your Anthropic API workspace, making it available to any app or API key inside that workspace (not tied to a single developer's machine).
* **Requires the code execution tool:** Because a Skill is a folder with `SKILL.md`, reference files, and runnable scripts, the API needs a sandboxed container to read those files and run those scripts. If you do not enable the **code execution tool** on the API request, Claude cannot load or run the Skill.

3. Claude Code Skills (Filesystem-Based)

* They live as normal folders right on your computer's filesystem (for example, inside your project's Git repo or your local user directory). Claude Code reads them directly from disk without needing an API upload.

4. Exam Traps

* **Wrong distractor:** *"Build the Skill in Claude Code so your production API and claude.ai users automatically get updates."* (False: no cross-surface sync.)
* **Wrong distractor:** *"Attach the API Skill without enabling any tools to keep the request lightweight."* (False: API Skills require the **code execution tool**.)

EXAMPLE

* The team creates a hazmat-clearance/ folder with SKILL.md, a 40-page chemical table PDF, and a validate_un_code.py script.
* Its YAML description reads: "Validates hazardous material shipping codes and documentation. Use when a shipment contains lithium batteries, flammables, or UN-classified chemicals."
* On 95% of normal container-tracking tickets, only those metadata tokens load; on a chemical shipment, SKILL.md loads, validate_un_code.py executes, and only its "PASS: Class 3 Packaging Approved" output enters context.
* Because the engineering team built the Skill on their laptops in Claude Code (filesystem-based), they must separately upload it to the API workspace and enable the code execution tool for the production bot to use it.

---

#### Choosing the Right Mechanism
| Content Type | Where It Belongs | Why
|-|-|-
| Standing per-request policy | Cached system prompt | Every request reuses it.
| On-demand expertise & multi-file procedures | Skills | Most requests never need it.
| Per-request data	| Messages | Changes on every call and must sit after the cached prefix.

EXAMPLE

* Cached system prompt: Core carrier liability rules and standard response tone needed on every support ticket.
* Skill: The multi-file hazmat-clearance/ inspection procedure triggered only on hazardous shipments.
* Messages: The live tracking number, container weight, and customer question for the current ticket.

---
#### Highest-risk exam traps


* Trap 1: Forgetting the strict cache hierarchy (`tools` -> `system` -> `messages`). 

    Changing anything at an earlier level invalidates that level and everything after it. Putting a dynamic timestamp or user ID early in the prompt silently breaks the entire cache.

* Trap 2: Expecting an API error when a prefix is too short to cache. 

    Each model has a minimum cacheable prefix length. If your prompt is shorter, it runs uncached without an error. A near-zero cache hit rate points to one of two causes: dynamic content invalidating the prefix, or a prefix below the minimum length.
* Trap 3: Thinking cache refreshes cost extra. 

    Every cache hit refreshes the entry's lifetime at no additional cost, so steady traffic keeps a cache warm indefinitely.
* Trap 4: Treating "cache everything" as a universal rule. 

    Cache writes carry a premium over base input (and a higher write premium for longer durations). For sporadic traffic that arrives outside the TTL, the write premium can exceed the savings. You must do the arithmetic.
* Trap 5: Assuming caching solves persistence, window space, or quality. 
    
    Caching is none of these three:
    * Not persistence (entries expire after the TTL).
    * Not freeing window space (cached tokens still occupy the context window, objective 2.4).
    * Not a way to improve quality.
* Trap 6: Focusing on memorizing exact price multipliers instead of operational judgment. 

    The multipliers are quick-reference material; the exam tests your judgment on break-even behavior (recovering cost within the first read or two), TTFT reduction, TTL fit, and traffic patterns.

* Trap 7: Assuming model tier is always the biggest cost driver. 
    
    At high volume, careless context management (the replay bill, where history is resent on every turn) costs more than model choice and becomes the largest cost line. That makes context strategy a Domain 2 economics decision.
* Trap 8: Treating truncation as a safe optimization. 

    Truncation looks like optimization because it enforces a token cap, but it cuts by position regardless of what the task needs and loses quality silently (important later sections disappear unflagged). Curation selects by relevance; truncation cuts by position.
* Trap 9: Picking threshold compaction over on-demand compaction. 

    Both are server-side compaction modes (beta, Claude 4.6-generation and later), but Anthropic's docs explicitly say to use on-demand compaction wherever it is available. Also remember that both compaction and context editing are beta features (not yet final).
* Trap 10: Confusing compaction with context editing.

    * Compaction summarizes earlier conversation turns into a compaction block so long sessions can continue past the window limit (Anthropic's recommended primary strategy for long-running conversations and agentic sessions).
    * Context editing clears the oldest tool results (and optionally thinking blocks) server-side at a threshold and replaces them with placeholders.

* Trap 11: Placing long documents below the user query. 

    Anthropic's long-context guidance says to put longform documents at the top of the prompt, above the query, not at the bottom.
* Trap 12: Overlooking structural savings on overhead and outputs. 

    Smaller savings add up across high volume: tight output contracts shrink generated tokens, while minimal tool definitions and deferred definitions (loaded only when needed) shrink fixed input overhead.