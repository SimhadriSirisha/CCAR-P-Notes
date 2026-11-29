#### The Canonical Six-Stage Pipeline for Production Claude Systems

Every production Claude system moves data through the same six stages (whether anyone draws them or not). Each stage performs one distinct job:

| Stage | Core Job | Key Elements and Exam Rules |
| --- | --- | --- |
| 1. Input | Ingest, validate, and normalise incoming data (convert to one standard format). | Decide PII handling here, before anything reaches Claude. Never retrofit PII rules afterwards; once data reaches the model, it is too late. |
| 2. Context Assembly | Decide everything the model sees. | Covers retrieval, memory, and prompt construction (e.g., pulling order records, earlier emails, and reply instructions). |
| 3. Processing | Run the model call(s). | Choose the execution pattern: a single augmented call (one call with retrieval, tools, and memory), a workflow of calls, or an agent loop. |
| 4. Output | Validate and handle what the model returns. | Model output is untrusted input until validated. Includes structured-output parsing, schema checks, business-rule checks, guardrail screening (blocking forbidden content), and a designed failure path when validation fails. |
| 5. Delivery | Send results to users or downstream systems. | Options: synchronous response, async job, event, or draft for human review. Delivery is a risk decision as much as a UX decision. Use draft-for-review when errors have real consequences. |
| 6. Feedback Loops | Measure real performance and drive continuous improvement. | Captures user feedback (like staff edits to drafts), runs automated evaluation on sampled traffic, and collects monitoring signals, routing them back to update prompts, retrieval, and design. Separates production systems from demos. |

EXAMPLeE

Scenario: An Airline Automating Flight Delay Compensation Claims

1. Input: A passenger emails a messy complaint containing their booking code, flight number, and passport number. The system validates the email, normalises the text and dates into a standard format, and redacts the passport number (PII handling) *before* anything is sent to Claude.
2. Context Assembly: The system builds the prompt by combining retrieval (pulling the official flight delay log and the airline's compensation table from the database) with memory (pulling the passenger's two earlier messages in the same support thread) plus reply instructions.
3. Processing: Claude runs a single augmented call (with access to a `check_delay_cause` tool). Claude calls the tool, reads the tool's output confirming a mechanical delay (all inside Processing), and generates a structured JSON draft for the claim.
4. Output: The response enters validation as untrusted input:
* *Schema check:* Verifies the JSON has `eligible` (boolean), `voucher_usd` (number), and `reply_text` (string). It passes.
* *Business-rule check:* Checks the numbers against deterministic policy code. If Claude outputs `voucher_usd: 350` when the airline only offers fixed tiers of `$100`, `$200`, or `$300` (and caps auto-drafts at `$200`), the business-rule check catches it and triggers the designed failure path (flagging the claim for manual calculation instead of passing bad data downstream).
* *Guardrail screening:* Blocks the reply if it makes unauthorized legal admissions or uses off-brand language.
5. Delivery: Issuing travel vouchers carries real financial risk. Treating delivery as a risk decision, the airline does not email the passenger automatically. Instead, it delivers the validated message as a draft for human review inside the support agent's portal so a human catches any mistake before the passenger sees it.
6. Feedback Loops: Every time an agent edits Claude's draft before clicking send, the system logs the correction. It also runs an automated evaluation on a 10% sample of sent replies each week and tracks monitoring alerts. The engineering team uses those signals to refine the prompt and retrieval rules, making this a true production system rather than a one-off demo.
---

#### Designing Production Claude Systems for Failure
A production architecture never assumes model calls or their external dependencies will always succeed. It assumes they *will* fail and designs around three core principles:

1. Reliability Controls on Every Model Call

* Timeouts: Bound how long the system waits so a hung call does not freeze the application.
* Retries with backoff: Automatically retry failed calls, waiting a longer time before each new retry so you do not overwhelm a struggling service.
* Idempotency: Design calls so running them twice produces the exact same effect as running them once. This prevents retries from triggering duplicate side effects (which cause self-inflicted incidents like double refunds).

2. Designed Degraded Paths (Never Fail Silently)
Every failure mode needs an explicit fallback behavior. The three standard degraded paths are:

* Queue the work for a human (e.g., send a timed-out customer email straight to the staff queue).
* Serve a cached answer (when a safe, recent response is available).
* Return an explicit error (clearly signaling failure to the caller or user).

Golden Rule: Failure is never silent. An empty response that looks like a success is the worst possible outcome because nothing alerts anyone to investigate.

3. Blast Radius Analysis
Ask: *"What happens downstream when the model is wrong?"* That downstream impact is the blast radius, and it dictates how much output validation and human review the architecture requires.

| Blast Radius Level | Example Impact | Required Architecture |
| --- | --- | --- |
| Low Blast Radius | A wrong internal draft or note (only costs a quick edit). | Lighter checks; human edits as needed. |
| High Blast Radius | A wrong customer-facing refund, financial action, or policy quote (costs real money and trust). | Strict output validation (schema + business rules + guardrails) plus human review. |

* Key Exam Rule: Both workflows can use the exact same Claude model. What changes is the surrounding architecture, driven by the blast radius.

**Example**

Scenario: A Corporate Expense Management Platform Automating Employee Reimbursements

* Timeouts, Retries with Backoff, and Idempotency:
An employee uploads a hotel receipt. The system calls Claude to parse the receipt and trigger a reimbursement workflow. On attempt 1, the downstream payment API hangs and hits a timeout. The system retries using backoff (waiting 2 seconds, then 4 seconds, then 8 seconds). Because the payout call uses an idempotency key tied to `expense_id_4821`, even if attempt 1 secretly succeeded right after timing out, attempt 2 will not pay the employee twice. Without idempotency, the retry would cause a self-inflicted duplicate payout incident.
* Designed Degraded Path (No Silent Failure):
If Claude's API is completely down and all retries fail, the system does not return a silent empty response that marks the receipt as "Processed: $0.00" (the worst outcome, because the employee never gets paid and finance never gets alerted). Instead, it follows a designed degraded path: it routes the unprocessed receipt directly to the finance team's manual queue and displays an explicit status message to the employee saying their receipt is queued for manual review.
* Blast Radius Analysis (Same Model, Different Architecture):
The platform uses the exact same Claude model for two features:
1. *Low blast radius:* Summarizing an employee's monthly travel categories for an internal manager digest. If Claude mislabels a train ticket as a taxi, it only costs a 5-second edit. Minimal validation is needed.
2. *High blast radius:* Approving and wiring cash reimbursements to an employee's bank account. If Claude misreads `$150.00` as `$1,500.00`, the company loses real money and creates an accounting compliance issue. Even though it is the exact same model, the architecture adds strict deterministic output validation (matching the receipt total against policy limits) and forces human finance approval before any money moves.

---
#### Key Exam Traps

* Retrofitting PII handling later: Any option that sends raw customer data to Claude first and then "strips PII in the output stage" or "adds PII rules after launch" is wrong. PII handling must be decided in Stage 1 (Input), *before* data ever reaches the model.
* Treating model output as trusted input: Never pipe Claude's output directly into a downstream API, database, or customer message without checks. Exam rule: Model output is untrusted input to downstream systems until validated.
* Assuming Structured Output = Safe Output: A common distractor claims that enforcing a JSON schema eliminates output errors. Structured outputs only guarantee valid, parseable *format*. You still need business-rule checks, guardrail screening, and a designed failure path in the Output stage.
* Treating Delivery as purely a UX choice: Choosing between synchronous reply, async job, event, or draft-for-human-review is a risk decision as much as a UX decision. When errors have real consequences (like refunds or legal notices), the standard risk-reduction pattern is draft for human review.
* Skipping Feedback Loops: Just as "no success criterion = demo," an architecture with no Feedback loops (user corrections, sampled traffic evaluation, and monitoring routed back to improve prompts/retrieval/design) is a demo, not a production system.
* "No Silent Failure" rule (Major Exam Trap): Failure is never silent. Returning an empty response that looks like a success is the worst outcome available, because no alert fires and nobody knows to check it. Watch for distractor options that "return an empty string," "skip the record," or "return HTTP 200 with a blank body" to keep the pipeline moving.
