#### Model Selection as Constraint Satisfaction and Claude Model Tiers

Model selection means assigning the right Claude model to each individual task in a system. You do this through constraint satisfaction: capture your hard requirements first, let those constraints rule out ineligible models, and only then choose among the remaining candidates.

The 5 Factors That Decide Model Selection

| Factor | Meaning | Key Exam Rule |
| --- | --- | --- |
| Capability | Whether the model meets the task's quality bar. | Always measure the quality bar; never assume it (covered in Domain 4). |
| Latency | Time-to-first-token (TTFT): wait before the first output arrives., Throughput: speed of output after that. | Both accumulate across sequential chained calls and agent loops, multiplying along the hot path(the chain of calls). |
| Cost | `price x tokens x volume` | Calculate unit economics (cost per task), not raw list price per token. Matters most on high-volume stages. |
| Context Window & Output Limits | Maximum input size and maximum generated output size. | These are hard constraints on long-document and generation-heavy tasks. |
| Lifecycle & Platform Availability | Where models are hosted: Claude API, Amazon Bedrock, Claude Models on Google Cloud (Google managed), and Microsoft Foundry. | Partner-operated platforms (Bedrock and Google Cloud) set their own retirement schedules. Treat availability and retirement as compliance and procurement constraints. |

The 4 Model Tiers (as of November 2026)

| Tier | Model (Nov 2026) | Best Fit / Workloads |
| --- | --- | --- |
| Frontier | Claude Fable 5.2 | Hardest reasoning and long-running agents |
| Heavyweight | Claude Opus 5.5 | Complex agentic coding and enterprise work |
| Balanced | Claude Sonnet 5.5 | Everyday workloads balancing speed and capability |
| Fast, Low-Cost | Claude Haiku 5.5 | High-volume, latency-sensitive tasks: classification, extraction, and routing |

What Changes vs. What Stays the Same

* Changes: Specific model names, prices, context windows, and output limits. Always re-verify dated reference snapshots against live model and pricing pages.
* Stays the Same: The four-tier structure and the constraint-satisfaction selection logic.

---

### 3. One Clear Example

Scenario: A Health Insurance Claims System

An enterprise health insurer builds a three-stage Claude pipeline to process medical claims. Before comparing any benchmarks, the architect captures the constraints for each stage:

1. Stage 1 (Intake Routing & Extraction): Classifies 80,000 incoming claim forms per day and extracts policy numbers.
* Constraints: Extreme volume and tight latency budget.
* Selection: Claude Haiku 5.5 (fast, low-cost tier). Even a small per-token price difference explodes when multiplied by 80,000 tasks a day, so unit economics (`price x tokens x volume`) make larger tiers unviable. The team runs an evaluation to *measure* that Haiku meets the extraction quality bar rather than assuming it.


2. Stage 2 (Policy Verification Agent): An agent runs a 6-step sequential loop checking procedure codes against coverage rules before returning a status to a live claims adjuster.
* Constraints: Moderate complexity plus a strict user-facing wait time.
* Selection: Claude Sonnet 5.5 (balanced tier). Because the 6 calls run in sequence, both TTFT and throughput accumulate along the hot path. A slower heavyweight model that looks acceptable on a single call would make the 6-step loop too slow for the adjuster.


3. Stage 3 (Complex Appeals Review): Analyzes 150-page disputed surgical files and runs a long-running investigative agent to draft formal appeal determinations.
* Constraints: Low volume, very long input documents, long structured outputs, and deep reasoning.
* Selection: Claude Opus 5.5 (heavyweight) or Claude Fable 5.2 (frontier). Here, context window and output limits act as hard constraints that immediately disqualify smaller-limit models, and low volume keeps unit economics manageable.



Enterprise Lifecycle & Snapshot Trap in Action
Because the insurer's compliance team mandates hosting all patient data on Amazon Bedrock, the architect checks Bedrock's model catalog first. Even if a newer model exists on the direct Claude API, it is eliminated as a compliance and procurement constraint if it is not yet on Bedrock. The team also tracks Bedrock's own retirement schedule (since Bedrock is a partner-operated platform) and verifies current Bedrock pricing and token limits live rather than trusting a printed quick-reference sheet from six months earlier.
---

#### Right-Sizing Per Stage

Right-sizing means picking the smallest model that reaches a stage's measured quality bar, applied per pipeline stage rather than once for the whole application. Using one big model everywhere wastes money on easy stages. Right-sizing per stage cuts cost with zero architectural cost (only the model ID per stage changes).

| Starting Approach | Starting Model | How You Optimize |
| --- | --- | --- |
| Efficiency-first | Haiku 5.5 | Test thoroughly; upgrade only where a capability gap is measured. |
| Capability-first | Opus 5.5 | Optimize the workflow first; then lower the effort setting or move to smaller models. |

* Measurement Rule: In both approaches, benchmark tests on representative data decide whether a model passes.
* Typical Stage Mapping: Haiku-class for classification/routing, Sonnet-class for drafting, and Opus-class only for synthesis steps that measurably require it.
* Effort Parameter First: Before switching model tiers (for example, to fix slow responses), adjust the effort parameter (for example, thinking, max_tokens, output_config.effort, etc) on the current model. It lets you trade intelligence for lower latency and cost within the same model.

#### Escalation Cascades (Routing Pattern)

An escalation cascade is a two-tier setup based on Anthropic's routing pattern (easy/common requests go to smaller models; hard/unusual requests go to a more capable tier).

* How it works: Send every request to the small model by default. Escalate to the larger tier only on:
    1. Low confidence
    2. Failed validation
    3. An explicit trigger

* Result: Because most requests never escalate, you get quality close to the big model at an average cost close to the small model.
* When to use it: Only after tuning a single model at different effort levels first. Add a second model only if the pair delivers a better score per dollar than one model at any effort level.

#### 3. Lifecycle Discipline

* Pinned Snapshots: Every Claude model ID is a pinned snapshot. A pinned snapshot is a model ID tied to one fixed, frozen version of a model. Starting from the Claude 4.6 generation, even dateless IDs are pinned snapshots, not moving pointers.
    | Era | Example ID | What It Actually Is | Behavior |
    | --- | --- | --- | --- |
    | Before Claude 4.6 | `claude-haiku-4-5-20251001` | Pinned snapshot (has date suffix) | Frozen. Never changes. |
    | Before Claude 4.6 | `claude-haiku-4-5` | Moving alias (no date suffix) | Points to the latest dated snapshot for that minor version. |
    | Claude 4.6 and later | `claude-sonnet-4-6`, `claude-opus-5-5` | Pinned snapshot (no date suffix) | Frozen. Never auto-upgrades to a newer release. |
* Lifecycle Stages: `active` -> `legacy` -> `deprecated` -> `retired`
* Retirement Policy: Anthropic provides at least 60 days' notice before retiring publicly released models. Calls sent to a retired model fail.
* Production Rules:
* Pin model versions explicitly.
* Never rely on a moving alias or a provider default that could silently swap your production model.
* Monitor deprecation notices.
* Treat every model change as an architecture change, and re-run evals before migrating to a new version.


#### Highest-risk exam traps

* Trap 1: Picking models from a leaderboard or by preference first. 

    Exam distractors often suggest choosing the highest-scoring model and then optimizing later. The text explicitly states that model selection is constraint satisfaction, not reading a leaderboard. Constraints eliminate candidate models *before* preference has any effect.
* Trap 2: Assuming a model meets the quality bar. 

    Wrong options will say a certain tier is "obviously capable enough" for a task. You must measure whether a model meets the quality bar; you never assume it.
* Trap 3: Comparing list price per token instead of unit economics. 

    A distractor might reject a model solely because its per-token list price looks higher, or ignore volume. Cost is `price x tokens x volume`, and you must calculate unit economics (what one task costs), especially for high-volume stages.
* Trap 4: Evaluating latency on a single call in isolation. 

    In chained calls and agent loops, each call waits for the one before it. Both time-to-first-token (TTFT) and throughput accumulate along the hot path. A latency figure that looks fine for one call can fail when multiplied across a chain.
* Trap 5: Assuming retirement schedules are identical across all platforms. 

    Model availability differs across four platforms: Claude API, Amazon Bedrock, Claude Models on Google Cloud (Google managed), and Microsoft Foundry. Crucially, the partner-operated platforms (Amazon Bedrock and Google Cloud Google managed) set their own retirement schedules. In enterprise designs, availability and retirement schedules are compliance and procurement constraints, not just technical details.
* Trap 6: Treating one system as needing one model. 

    Model selection happens per task (or stage), not once for the entire application. Different stages have different volume, latency budgets, and quality bars.
* Trap 7: Relying on static reference tables. 

    Model names, prices, context windows, and output limits change over time. The Domain 2 quick reference is only a dated snapshot; you must re-verify against the live models and pricing pages before relying on those numbers.
* Trap 8: Switching model tiers before tuning the effort parameter. 

    If an exam question says a stage is too slow or slightly too expensive, a tempting distractor is "immediately downgrade to a smaller model tier." Try the effort parameter first on the current model. Tuning effort trades off intelligence against latency and cost within one model and is often better than switching tiers.
* Trap 9: Jumping straight to an escalation cascade without testing one model first. 

    Do not assume a two-model cascade is always more cost-effective. Anthropic's cost guidance says to tune a single model across different effort levels first. Add a second model *only* if the pair achieves a better score for its spend than the single model at any effort level.
* Trap 10: Thinking per-stage right-sizing requires heavy re-architecture. 

    Right-sizing each stage to the smallest model that meets its measured bar lowers cost with zero architectural cost because only the model assigned to each stage changes.
* Trap 11: Mixing up the two starting points or skipping benchmarks. 

    Efficiency-first starts with Haiku 5.5 and upgrades only on a measured capability gap. Capability-first starts with Opus 5.5, optimizes the workflow, and then lowers effort or steps down to smaller models. Regardless of which starting point you pick, benchmark tests on representative data decide whether a model meets the bar.
* Trap 12: Assuming dateless Claude model IDs auto-update. 
    
    A classic exam trick asks what happens if you use a dateless Claude ID from the 4.6 generation onward. The rule: every Claude model ID is a pinned snapshot, and from Claude 4.6 onward, even dateless IDs are pinned snapshots, not pointers that move to newer versions.
* Trap 13: Confusing lifecycle stages, notice periods, or retirement behavior. 
    
    Know the exact four-stage order: active, legacy, deprecated, retired. Anthropic gives at least 60 days' notice before retiring publicly released models. Once retired, requests fail (they do not silently fall back to a newer model).
* Trap 14: Treating a model swap as a minor config update. 

    The exam framing is strict: a model change is an architecture change. Never allow an alias (a name that can shift to a newer version) or a provider default to silently change your production model. Always re-run evals before migrating.