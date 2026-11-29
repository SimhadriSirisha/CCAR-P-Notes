#### Anthropic's Three Tiers of AI Systems and the Five Workflow Patterns

Anthropic's *Building Effective AI Agents* organizes Claude architectures into three tiers (from simplest to most autonomous) and five predefined workflow patterns.

1. The Three Tiers

| Tier | How It Works | Strengths | Trade-Offs and Required Controls |
| --- | --- | --- | --- |
| Augmented LLM | One model call with retrieval, tools, and memory added. | Basic building block; fast, simple, and enough for most business problems. | Not suited for multi-stage jobs that need separate specialised logic. |
| Workflow | Orchestrates LLMs and tools through predefined code paths set by the developer. | Predictable, testable, consistent, and auditable. | Less flexible when subtasks cannot be known in advance. |
| Agent | Model dynamically directs its own processes and tool usage in a loop using environment feedback until the goal is met. | Handles open-ended, unpredictable problems. | Higher token cost, higher latency, more failure modes, harder to audit. Must have guardrails, sandboxing, and observability. |

* Sandboxing: Running an agent in an isolated environment that limits what it can change.
* Observability: Logs and traces that record and show exactly what the agent did.

2. The Five Workflow Patterns

| Pattern | Selection Cue (Precondition) | Structural Shape | Key Exam Watch-Out |
| --- | --- | --- | --- |
| Prompt chaining | Task decomposes cleanly into fixed sequential subtasks. | Step feeds step, with optional programmatic gates (checks in code) between steps. | Best choice when steps are known in advance. |
| Routing | Distinct input categories are better handled separately. | Classifier dispatches each input to specialised handlers. | Prevents one bloated prompt from trying to handle unrelated categories. |
| Parallelisation | Subtasks are independent, or multiple perspectives help. | Sectioning (split independent work) or Voting (repeat same task for confidence). | Cannot section tasks that depend on each other's output. |
| Orchestrator-workers | Subtasks cannot be predicted in advance. | Central model decomposes dynamically and delegates to worker models. | Invalid/wasteful when steps are known upfront (that is just expensive prompt chaining). |
| Evaluator-optimizer | Clear evaluation criteria exist and iteration measurably helps. | Generator loops against an evaluator until the output is acceptable. | Invalid if there is no written standard for the evaluator to check. |

---

#### Individual Task Shapes are the building blocks inside a Pattern Shape.

* In Routing (pattern shape: classifier dispatches to specialised handlers), the first call is a Classification task shape, and each downstream handler might be an Extraction, Summarisation, or Generation task shape.
* In Prompt chaining (pattern shape: step feeds step with optional programmatic gates), Step 1 might be Extraction, followed by a code gate, followed by Step 2 as Generation.
* In Evaluator-optimizer (pattern shape: generator loops against evaluator), the generator is usually a Generation or Summarisation task shape, while the evaluator scores it against a rubric.
* When the requirement itself is Agentic action (task shape), you move out of predefined workflow patterns and into the Agent tier.

---

**Example**

Scenario: A B2B SaaS Company Automating Its Customer Support and Engineering Operations

The architect matches each distinct job to the right tier and pattern instead of building one giant agent:

* Tier 1: Augmented LLM (Enough for Most Problems)
For routine "How do I configure SSO?" tickets, the system runs a single augmented LLM call that retrieves the product docs, checks the customer's plan tier via a tool, and drafts a reply. It is production-ready without needing multiple steps.

* Tier 2: Predefined Workflows (Predictable, Testable, Auditable)
* Routing: Incoming support tickets fall into distinct categories (Billing, Bug Report, Security Incident). A classifier (Classification task shape) routes each ticket to a separate specialised handler with its own prompt and tools.
* Prompt Chaining: For bug reports, the steps are fixed and known upfront. Step 1 extracts the error code and customer ID (Extraction task shape). A programmatic gate in code verifies the customer ID exists in the CRM. Step 2 drafts a structured Jira ticket (Generation task shape).
* Parallelisation: For enterprise contract reviews, the system uses Sectioning to check data-privacy clauses and SLA clauses simultaneously in parallel (independent subtasks). For flagging high-severity security threats, it uses Voting, running the same severity check three times to increase confidence before paging an engineer.
* Orchestrator-Workers: When a customer requests a custom migration analysis across an unknown number of legacy APIs, the subtasks cannot be predicted in advance. A central orchestrator inspects the customer's workspace, dynamically creates a list of affected services, and delegates each service check to a worker call. (Using this pattern for the fixed bug-report flow above would violate its precondition and waste money.)
* Evaluator-Optimizer: When drafting public outage status updates, the company has a strict, written 5-point communications standard (no speculation, exact timestamps, clear workaround, plain language, approved sign-off). A generator drafts the update and loops against an evaluator until all 5 criteria pass. (Without that written standard, this pattern would be invalid.)

* Tier 3: Agent (Open-Ended Loop with Controls)
For reproducing mysterious, one-off customer bugs, the path cannot be predefined in code. An Agent runs in a loop: it reads logs, writes a reproduction test, executes it, reads the failure feedback, and adjusts until the bug reproduces. Because its path is unpredictable and costs more tokens and latency, the architect wraps it in guardrails, runs it inside sandboxing (an isolated staging container where it cannot touch production databases), and enables full observability (logging every command and tool trace for engineers to audit).

---

#### The Architecture Decision Rule and the Four-Part Selection Argument

Anthropic's core architectural rule is simple: find the simplest solution that meets requirements, and add complexity only when it demonstrably improves outcomes.

1. The Escalation Ladder
Always start at the bottom and move up only when a simpler tier fails a specific, named requirement:

| Tier | When to Choose It | When to Reject It |
| --- | --- | --- |
| 1. Augmented LLM | A single call (with retrieval, tools, and memory) meets all requirements. | Fails a named requirement (e.g., distinct request categories hurt accuracy when crammed into one prompt). |
| 2. Workflow | The steps are known in advance and can be coded as a predictable path. | The path cannot be scripted ahead of time. |
| 3. Agent | The path cannot be scripted: open-ended problem-solving, unknown step counts, and decisions that depend on intermediate findings. | Steps are already known (adds cost and unpredictability with no benefit), or strict audit rules forbid unpredictable paths. |
| Multi-Agent | Work genuinely exceeds what one context window or single agent can manage. | Each request is work for one context window (multi-agent overhead is unjustified). |

2. The Four-Part Selection Argument (Use This on Every Scenario Question)
When defending or picking an architecture on the exam, test your choice against four exact checkpoints:

    1. Matches the cue: The chosen pattern's selection cue directly fits the problem (e.g., distinct request types -> Routing).
    2. Meets the requirements: It satisfies all functional needs and constraints (such as latency, accuracy, and auditability).
    3. Nothing simpler suffices: A lower tier (like a single augmented LLM) cannot meet a named requirement.
    4. Nothing more complex is worth its cost: A higher tier (like an agent or multi-agent setup) adds cost, latency, or unpredictability without solving an actual problem.

---

**Example**

Scenario: A Retail Bank Automating Incoming Customer Service Requests

A bank receives thousands of daily customer messages spanning three distinct categories: Card Freeze Requests, Mortgage Policy Questions, and Fee Waiver Requests. Every decision must pass strict banking compliance audits, and each customer message plus account snapshot fits easily inside a single context window.

Applying the Four-Part Selection Argument:

1. The pattern matches the cue: The bank has distinct input categories that require completely different rules, tools, and escalation paths (freezing a card uses a card-control API; mortgage questions pull from policy docs; fee waivers check eligibility rules or route to a human). This directly matches the selection cue for a Routing workflow.
2. The pattern meets the requirements: Because the routing and handler steps are predefined in code, every run follows a predictable, traceable path that satisfies banking audit requirements.
3. Nothing simpler suffices: A single augmented LLM fails a named requirement: stuffing mortgage rules, card-freeze security checks, and fee-waiver logic into one prompt degrades classification and policy accuracy across categories.
4. Nothing more complex is worth its cost:
* An Agent is rejected because the steps for each category are already known in advance. Giving an agent a fixed pipeline adds token cost and unpredictability with zero benefit, and its dynamic paths conflict with the bank's audit requirement.
* A Multi-Agent system is rejected because each customer request fits comfortably inside one context window, making multi-agent coordination pure overhead.



Contrast (When an Agent *Would* Be Justified at the Same Bank):
If the bank's financial crimes team needs to investigate a suspected cross-border money laundering ring, the path cannot be scripted. Investigators do not know in advance how many shell accounts they will need to trace (unknown step count), and each database query depends on what the previous query uncovered (decisions depending on intermediate findings). Here, escalating to an Agent is justified because no fixed workflow can script the path.


---
#### Key Exam Traps and Wrong-Option Distractors

* The "Production Means Complex" trap: Exam distractors often push you toward multi-step workflows or agents because a problem sounds "enterprise." The text states directly that an augmented LLM (one call with retrieval, tools, and memory) is enough for *most* business problems. A production-ready system does not need many steps.
* Using Orchestrator-Workers when steps are known upfront: If the scenario lists a fixed sequence of steps (for example, extract, then validate, then draft), choosing Orchestrator-workers is a classic wrong answer. It does the same work as Prompt chaining at extra cost and complexity.
* Using Evaluator-Optimizer without written criteria: If a scenario says "the team wants better quality replies, though they have not defined what a good reply looks like yet," eliminate Evaluator-optimizer immediately. Without clear evaluation criteria, the evaluator has nothing to check.
* Ignoring the hidden costs and controls of Agents: Any option that picks an Agent for a task with strict audit, cost, or latency limits is a trap. Whenever an agent *is* the right answer, the architecture must also include guardrails, sandboxing, and observability.
* Confusing Sectioning vs. Voting inside Parallelisation: Both run calls in parallel, but for opposite reasons. Sectioning splits *different* independent pieces of work to run at the same time. Voting runs the *same* task multiple times (or from multiple perspectives) to boost confidence.