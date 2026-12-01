
Consistent Scenario Across All Examples: An online fashion retailer modernising its catalog operations and shopper experience.

---

#### The Five Business Value Pillars

A business value pillar is the specific kind of return a Claude solution is built to deliver. The request path is the work that happens while a user is actively waiting.

| Pillar | Meaning | How It Is Measured |
| --- | --- | --- |
| Efficiency | Same outcome with less input (automating repetitive work, shorter cycle times, fewer human touches). | Cycle time per case, manual touches reduced. |
| Transformation | Brand-new capabilities that were not previously possible (new products, services, or business-changing decision speed). | Adoption/revenue of the newly created capability. |
| Productivity | Assisted people delivering more and better work with AI help. | Output per person, quality per review, speed to competence for new staff. |
| Cost | Unit economics (cost per task vs. human or legacy baseline), controlled via model right-sizing, caching, and batching. | Cost per completed task vs. baseline. |
| Performance SLAs | Contractual latency, availability, and quality targets engineered into the architecture. | p95 response time, uptime/fallback rate, accuracy %. |


Which pillar justifies a multi-agent architecture?

* There is no single fixed pillar; it depends on the business case, though it is most commonly Transformation (enabling deep, multi-angle capabilities that were not previously possible) or Cost / Efficiency on high-value decisions (where a better decision saves far more money than the ~15x token spend, like avoiding high payment-processing fees on every sale). The exam rule is not "always pick Pillar X." The rule is: you must explicitly name the pillar and prove the business value justifies ~15x token usage, or the architecture is speculative.


Key Separation Rules:

* *Efficiency vs. Transformation:* Ask "Does this capability already exist?" Faster existing capability = Efficiency. Newly possible capability = Transformation.
* *Productivity:* Applies only to assisted humans, never to fully automated processes.


EXAMPLE

* *Efficiency:* Auto-drafting standard garment care descriptions that merchandisers already write manually.
* *Transformation:* Launching an interactive wardrobe stylist that recommends outfits from a shopper's uploaded closet photos (a service the retailer never offered before).
* *Productivity:* New support hires using Claude to draft sizing answers and reaching full accuracy in 1 week instead of 4.
* *Cost:* Comparing the $0.005 API cost per care description against the $1.80 staff-time baseline.
* *Performance SLAs:* Engineering the live wardrobe stylist to respond within 2.5 seconds at p95.



---

#### Tying Every Design Decision to Its Pillar

| Design Lever | Pillar(s) Served | Core Rules and Trade-Offs |
| --- | --- | --- |
| Model selection | Cost and Performance SLAs | Set capability, speed, and cost criteria; benchmark on your own evaluation set; pick the smallest model that meets quality (model right-sizing). Start efficiency-first or capability-first, never largest-by-default. |
| Prompt caching | Cost and Latency SLA (on the request path) | Cached input reads are at least 90% cheaper and faster. Put static content (system prompt, policies, tools) at the start and dynamic user input at the end. |
| Batch processing | Cost (outside the request path) | Halves cost (50% cheaper) for asynchronous work where nobody is waiting. Increases latency because results arrive later. |
| Multi-agent | Must be explicitly named | Multiplies token usage by ~15x. Must name the pillar and value case justifying the spend, or it is speculative. |

* Key Contrast (Caching vs. Batching): They have opposite effects on latency. Caching speeds up repeated static prefixes on the request path; batching lowers cost for large asynchronous jobs outside the request path.

EXAMPLE

* *Model selection:* The retailer benchmarks a small and large model on 250 past product listings; because the small model hits the 97% tagging accuracy bar, it is chosen over the larger model.
* *Prompt caching:* In the live shopper chat, the retailer places its 12-page return policy, sizing chart, and tool definitions at the start of the prompt and appends the shopper's question at the end.
* *Batch processing:* Rewriting 40,000 summer catalog descriptions overnight runs through the Batch API, while the live shopper chat never uses batching.
* *Multi-agent:* A multi-agent trend-research workflow is approved only after leadership ties its ~15x token spend to the Transformation pillar with a clear margin target.



---

#### SLA Engineering

You engineer the architecture to meet an SLA; you never assume it will meet it automatically.

* Latency (p95 budget): The time within which 95 out of every 100 requests must finish. Total latency is the sum of every pipeline stage. Tight budgets exclude long sequential model chains and multi-agent hand-offs from the request path.
* Availability: Uptime targets force fallback design (degraded modes, queuing, and human fallback) when model calls or dependencies fail.
* Quality: Minimum accuracy targets require evaluation tools connected to the feedback loop. An unmeasured quality SLA means nothing.

EXAMPLE

* *Latency:* A 3-second p95 budget for the live sizing assistant is split into 0.3s input/retrieval, 2.3s for one Claude call, and 0.4s output validation, ruling out a two-step sequential large-model chain.
* *Availability:* When Claude times out during a flash sale, the shopper's exchange request automatically queues for a human support agent instead of failing.
* *Quality:* An automated evaluator grades a 5% daily sample of live sizing replies to verify accuracy stays above the 95% SLA and routes failures back to engineers.

---

#### The Value Case

Never start building without proving what success looks like:

1. Set a baseline before building: Measure the current cost, time, and quality of the process today.
2. State the value hypothesis before building: Explicitly name the pillar, the metric, the target, and how it will be measured.
3. Verify after the build: Measure live results against the baseline to confirm the value was delivered.

EXAMPLE

* Before building the catalog-tagging pipeline, the retailer records its baseline (5 minutes and $2.00 per item with 94% accuracy), states its hypothesis (Efficiency + Cost pillars: under 20 seconds, under $0.05 per item, and at least 96% accuracy measured via production logs and weekly QA audits), and verifies all three numbers one month after launch.

---
An architecture that cannot name its pillar and its measurement is speculative. At Professional level, a speculative architecture is a failing answer.

EXAMPLE

Speculative (Wrong):
* *Proposal:* "Deploy a multi-agent Claude system across the legal team so lawyers can work smarter."
* *Why it fails:* Names no business value pillar, sets no baseline, defines no metric or target, and cannot prove why ~15x token cost is justified.


Non-Speculative (Right):
* *Pillar:* Productivity (assisted lawyers) and Efficiency (faster cycle time).
* *Baseline:* Contract review takes 90 minutes per agreement with a 10% missed-clause rate.
* *Target & Measurement:* Cut review time to 35 minutes while keeping missed clauses under 2%, measured via time-tracking logs and weekly audits of a 10% sample.

---

#### Key Exam Traps

* Calling automation "Transformation" (Vendor Hype Trap): Exam distractors often label automating an existing manual process as "transformation." Use the one-question exam test: *Does the capability already exist in the business?* Making an existing process faster is Efficiency. Creating a capability that was previously impossible is Transformation.
* Confusing Productivity with Efficiency: Efficiency is about automating processes (same output, less input). Productivity applies specifically to assisted people, not automated processes (output per person, quality per review, faster onboarding of new staff).
* Defaulting to the largest model: Anthropic's guidance supports starting efficiency-first or capability-first, but never supports using the largest model by default without criteria or benchmarking against your own evaluation set.
* Putting dynamic content before static content in Prompt Caching: Prompt caching requires the static prefix (system prompt, policy docs, tools) at the start of the prompt and dynamic user input at the end. Putting dynamic data first breaks caching.
* Using Batch Processing on the request path: Batching cuts cost by 50%, so distractors often recommend it for live customer-facing chatbots or search. Batching is strictly for asynchronous work outside the request path where nobody is waiting.
* Ignoring stage budgets inside a p95 latency SLA: A p95 budget is the sum of *all* pipeline stages. Putting two sequential large-model calls or multi-agent hand-offs inside a tight 3-second p95 budget fails the SLA.
