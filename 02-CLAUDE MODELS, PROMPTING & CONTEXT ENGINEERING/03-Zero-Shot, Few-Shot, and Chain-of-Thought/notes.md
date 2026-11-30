### The Prompting Escalation Ladder and Few-Shot Design

#### Core Definitions

* Prompt engineering technique: A change to a prompt that makes the model perform a task better.
* Zero-shot prompting: Instructions only (no examples, no explicit reasoning step).
* Few-shot prompting: Instructions plus worked examples.
* Chain-of-thought (CoT): Telling the model to reason step by step before giving its final answer.
---

#### The Escalation Ladder (Single-Call Techniques)

The three techniques sit in order of rising cost (the escalation ladder). Move up only after diagnosing the specific failure.

| Step | Technique | Cost / Latency Impact | When to Use |
| --- | --- | --- | --- |
| 1 (Baseline) | Zero-shot with clear instructions | Lowest (improving instruction quality costs nothing). | Default for capable models; handles most production tasks when task, audience, format, and constraints are defined. First fix when the model ignores stated rules (use clearer wording, tags, ordering, and emphasis). |
| 2 | Few-shot examples | Higher input size on every request (unless placed in the cached static prefix). | Standard fix for format-compliance failures and classification boundary failures that prose alone cannot define. |
| 3 (Last) | Chain-of-thought (CoT) | Highest single-call cost: adds reasoning tokens and latency. | Reserved strictly for failures genuinely caused by multi-step reasoning. |

* Diagnosis-First Rule: Never stack few-shot or CoT onto vague instructions. Any technique added to ambiguous instructions preserves the ambiguity.

---
#### Few-Shot: Teaching What Prose Cannot

Anthropic describes examples as one of the most reliable ways to steer Claude's output format, tone, and structure, recommending 3 to 5 examples for best results.

Three Required Properties of Effective Examples:

1. Relevant: Match the actual production use case, not a generic or simplified version.
2. Diverse: Cover edge cases instead of repeating the happy path (the ordinary case with no edge cases), which teaches an unintended pattern. Include:
    * Near-miss examples: Inputs that look like one class but actually belong to another.
    * Boundary examples: Cases sitting right on the dividing line between two classes.
3. Structured: Wrap examples inside example tags so Claude separates them cleanly from instructions.

* Cost Control: Examples increase input tokens on every call unless you place them in the cached static prefix (objective 2.5).

---

#### Prompted Chain-of-Thought (CoT)

* How it works: Uses step-by-step instructions or a thinking-then-answer format, wrapped in tags to separate reasoning from the final answer so downstream parsing still works.
* Best for: Multi-step reasoning (calculations, multi-criteria decisions, contract analysis).
* Key benefit: Visible reasoning exposes faulty logic so humans can audit it.
* Key trade-off: Adds latency and output tokens, making it wrong for trivial, latency-critical, or high-volume endpoints (over-engineering).

---

#### Built-In Thinking (as of Nov 13-14, 2026)

* Billing and limits: Thinking tokens are billed as output and count toward `max_tokens` and the context window.

| Model(s) | Thinking Mode | Prompted CoT Guidance (Nov 14, 2026) |
| --- | --- | --- |
| Fable 5.2, Opus 5.5 | Adaptive thinking (always on) | Rely on built-in thinking; may decline prompts asking for written-out `<thinking>` tags. |
| Sonnet 5.5 | Adaptive thinking (on by default) | Rely on built-in thinking; may decline prompts asking for written-out `<thinking>` tags. |
| Fable 5.1, Fable 5, Opus 5 | Adaptive thinking (4.6+ generation) | Rely on built-in thinking; may decline prompts asking for written-out `<thinking>` tags. |
| Haiku 5.5 | Adaptive thinking (on by default) | Standard adaptive thinking available. |
| Haiku 4.5 | Configured extended thinking | Uses configured extended thinking instead of adaptive thinking. |

* When prompted CoT still wins:
    1. Reasoning must be visible and auditable in the response body.
    2. Built-in thinking is unavailable or disabled for cost.

    *Built-in thinking active (Fable 5.x, Opus 5.x, Sonnet 5.5): Rely on built-in thinking; asking for written-out <thinking> tags may get declined.
    *Built-in thinking off or unavailable (or when an auditable step-by-step record is needed in the response body): Use prompted CoT.

* Architectural rule: CoT and built-in thinking do not exclude each other. The architect decides where reasoning runs and whether it must be auditable.

---

#### Matching the Technique to the Failure

| Failure Symptom | Cheapest Effective Fix | Why Not the Others |
| --- | --- | --- |
| Output format wrong or drifting | Few-shot with an exact-format example | CoT adds unneeded reasoning; emphasis alone underdetermines the format. |
| Inconsistent classification at category boundaries | Few-shot with boundary examples | Prose cannot pin down the line; reasoning shows the path, not the boundary. |
| Wrong answers on multi-step reasoning | CoT or built-in thinking | Examples show outcomes without teaching the reasoning path. |
| Stated rules ignored | Instruction clarity and structure first | Techniques added on top of ambiguity inherit the ambiguity. |
| Any of the above | Never a model upgrade first | Fixes none of these failures, at maximum recurring cost. |

* Maintenance Rule: Every example or CoT instruction creates a recurring token cost, ongoing maintenance work, and new test coverage required in Domain 4 evals.

---
#### Highest-risk exam traps

* Trap 1: Underestimating zero-shot prompting. 
    
    Exam distractors sometimes treat zero-shot as a weak starting point only for toy tasks. In reality, zero-shot with clear instructions is the baseline for capable models and handles most production tasks when task, audience, format, and constraints are clearly defined.

* Trap 2: Packing few-shot prompts with "happy path" examples. 

    Giving 5 ordinary examples with no edge cases teaches the model an unintended pattern. Anthropic recommends 3 to 5 examples that are relevant, diverse, and structured, specifically including near-miss examples and boundary examples.

* Trap 3: Leaving examples untagged in prose. 

    Examples must be structured inside example tags so Claude can clearly distinguish them from instructions.

* Trap 4: Thinking that "thinking tokens" are free or excluded from limits. 

    Thinking tokens are billed as output tokens and count toward both `max_tokens` and the context window. Forgetting this causes unexpected truncation or cost spikes.

* Trap 5: Mixing up which models have adaptive thinking always on vs. on by default vs. extended thinking.

    * Always on: Fable 5.2 and Opus 5.5.
    * On by default: Sonnet 5.5 and Haiku 5.5.
    * Configured extended thinking (older): Haiku 4.5.

* Trap 6: Assuming prompted CoT always works on newer Claude models. 

    As of November 14, 2026, Anthropic's prompting docs tell you to rely on built-in thinking on Fable 5.2, Fable 5.1, Fable 5, Opus 5.5, Opus 5, and Sonnet 5.5. Those models may decline a prompt asking for written-out reasoning (for example, inside `<thinking>` tags).

* Trap 7: Thinking CoT and built-in thinking are mutually exclusive. 

    CoT and thinking do not exclude each other. Prompted CoT stays the right choice when reasoning must be visible and auditable in the response body, or when built-in thinking is unavailable or disabled for cost.

* Trap 8: Upgrading the model tier first for any of these failures. 
    
    Upgrading the model first fixes none of the above 4 failure types while locking in maximum recurring cost.

* Trap 9: Adding CoT everywhere as a "safety net." 

    Putting CoT on a high-volume trivial endpoint (such as a "message received" reply) is over-engineering: it adds reasoning tokens and latency for zero quality gain. Every added example or reasoning instruction is also a recurring cost, an extra item to maintain, and something you must cover in evals (Domain 4).

* Trap 10: Forgetting tags when using prompted CoT. 

    Without tags separating reasoning from the final answer, downstream parsing breaks.