#### What Decomposition and Pipelines Are

* Decomposition: Splitting one complex task into smaller subtasks, where each subtask gets its own model pass.
* A "model pass" is one separate API call to Claude. Giving each subtask its own model pass means Claude handles one focused job per call (with its own prompt and context) instead of trying to do everything inside a single giant call.


* Pipeline: Chaining those separate subtasks together as ordered stages.
* When to decompose: Only when a task is too large, too varied, or too important to trust to one pass.
* Example:
* Clearing a multi-page international freight shipment is too complex and high-stakes for one Claude call, so the company splits it into four separate Claude calls chained into a pipeline rather than asking one prompt to read, classify, verify, and file the shipment all at once.


---

#### Fixed vs. Dynamic Decomposition

| Dimension | Fixed Decomposition | Dynamic Decomposition |
| --- | --- | --- |
| When it happens | Design time (architect splits into known stages and builds a pipeline in code). | Run time (model discovers structure as it works and generates subtasks from findings). |
| Best suited for | Structured, repeatable work (document processing, review pipelines, report generation). | Open-ended work where structure emerges during work (investigation, research, exploratory analysis). |
| Workflow pattern | Prompt chaining | Orchestrator-workers |
| Core trade-off | High predictability; testable stage by stage. | High adaptability, but loses predictability. |

* The Exam Decision Test: Ask *"Can you write the steps in advance?"*
* Yes -> Fix the steps in code (Fixed decomposition).
* No -> Let the model decompose at run time (Dynamic decomposition).
* Example:
* *Fixed:* Standard customs clearance for incoming containers follows the exact same four steps every day, so the architect hardcodes those four stages in a prompt chain.
* *Dynamic:* Answering "Why did customs hold rates spike 30% at the Rotterdam port last month?" fails the test because each discovery (a carrier issue, a new tariff rule, or a mislabeled supplier) determines what to investigate next, requiring run-time orchestrator-worker decomposition.


---

#### The Four Decomposition Axes

The real architectural decision is how you split the task. Your chosen axis determines the workflow pattern.

A. By Stage

* How it splits: Sequential phases with clear hand-offs (e.g., extract -> analyse -> draft -> review).
* When to use: When later work depends on earlier output.
* Example:
* Clearing one shipment runs in sequence: Stage 1 extracts cargo descriptions from the bill of lading, Stage 2 maps those extracted items to tariff codes, and Stage 3 drafts the customs declaration using those codes.



B. By Section

* How it splits: Independent units processed in parallel (e.g., one unit per document, per file, or per region).
* When to use: When units do not interact with each other.
* Example:
* During a quarterly audit of 120 separate container manifests, each manifest is processed in parallel as its own independent unit because Container #1's paperwork does not affect Container #2.



C. By Perspective

* How it splits: The same input is analysed from different viewpoints, or analysed repeatedly with voting for confidence (a finding counts when most runs report it).
* When to use: When one viewpoint systematically misses what another catches, or when you need higher confidence via majority agreement.
* Example:
* For a high-risk chemical shipment, the same cargo manifest is reviewed twice in parallel: once from a hazardous-materials safety viewpoint and once from an international trade-sanctions viewpoint (and borderline dual-use items are scored across three runs using majority voting).



D. By Specialism

* How it splits: Subtasks separated because they require different tools, prompts, or models.
* When to use: When one configuration cannot serve all subtasks well.
* *Answering Q3 ("one configuration cannot serve all subtasks well"):* A "configuration" is the bundle of model + system prompt + tools attached to a call. Trying to cram conflicting needs into a single configuration (for example, visual OCR instructions plus database lookup tools plus strict legal formatting rules) confuses the model, bloats the prompt, and lowers accuracy. Splitting by specialism gives each subtask the exact model, prompt, and toolset it needs.
* Example:
* One subtask uses a vision-focused prompt to transcribe a blurry warehouse photo of a handwritten packing slip, while a separate subtask uses a structured prompt with a tariff-database API tool to verify duty rates.

---

#### Attention Dilution and the Two-Part Structural Fix

* What it is: When one model pass covers too much material, causing inconsistent depth (thorough on some items, obvious misses on others) and contradictory judgements on identical patterns in different places.
* Root cause: A decomposition problem, not a model capability or context-size problem.
* The two-part mandatory fix (neither part is enough alone):

| Part | What It Does | Limitation If Used Alone |
| --- | --- | --- |
| 1. Per-unit local passes | Analyses each file, section, or document individually for consistent depth on every unit. | Blind to cross-unit issues by design, because each pass only sees its own unit. |
| 2. Separate integration pass | Searches specifically for cross-unit issues (data flows between files, rules spanning sections). | Without local passes first, a single integrated pass suffers from attention dilution again. |

* Exam Rule: Never fix attention dilution by switching to a larger model or bigger context window. Always choose local passes plus integration.
* Example:
* Auditing 18 mall tenant leases in one single Claude pass catches a missing liability insurance certificate in Lease #2, misses the exact same missing certificate in Lease #11, and skims Leases #14 to #18.
* Moving to a larger-context model does not fix the uneven review; instead, the firm runs 18 separate local passes (one per lease) for uniform clause checks, followed by one integration pass that catches a cross-lease conflict where two competing coffee shops were both granted "exclusive coffee rights" in the same mall wing.



---

#### Interface Discipline and Acceptance Gates

* Structured intermediate outputs: Between stages, pass data structured against a defined schema, never free prose. This produces three concrete benefits:
    1. Independent testing: You can test each stage alone by validating its output against its schema.
    2. No prose re-interpretation: Downstream stages consume exact fields instead of guessing what earlier text meant.
    3. Preserved attribution: Source locations and clause references travel through the entire pipeline as explicit fields.


* Acceptance gates: Programmatic checks (code) placed between stages to block bad intermediate output from spreading.
* Error compounding: Unchecked errors grow worse across stages. One hallucinated field in Stage 2 becomes a confident, wrong conclusion in Stage 5.
* Example:
    * Stage 1 outputs each lease's extracted terms as strict JSON (`tenant_id`, `monthly_rent`, `clause_ref: "Lease_07_Sec_4.2"`) instead of a summary paragraph.
    * Before Stage 2 calculates overdue balances, a code-based acceptance gate checks that every `tenant_id` actually exists in the property management database so a hallucinated unit number cannot turn into a false default notice at the end of the pipeline.



---

#### 3. When Not to Decompose

* The cost of splitting: Every stage split adds latency, cost, an interface to maintain, and the risk of errors propagating across stage boundaries.
* Decompose ONLY when at least one of these three conditions holds:
1. Quality measurably improves.
2. The task cannot fit in one context.
3. Stages need independent verification.


* Default rule: If a task fits comfortably in one call and shows no symptoms of dilution, keep it in one call. A multi-stage pipeline for a simple task is pure overhead.
* Example:
* Answering one tenant's question about whether their 2-page parking addendum permits overnight delivery trucks fits easily in a single Claude call with consistent depth, so splitting it into a five-stage pipeline would be pure overhead.

---
#### Exam traps:

* Choosing Dynamic when steps can be written in advance: 
    
    Exam distractors often pitch dynamic decomposition (orchestrator-workers) as "more intelligent." Apply the exam test: *Can you write the steps in advance?* If yes, fixed decomposition in code is the right answer because dynamic decomposition sacrifices predictability.
* Confusing when decomposition happens: 

    Fixed happens at design time (by the architect, mapped to prompt chaining). Dynamic happens at run time (by the model, mapped to orchestrator-workers). Mixing these up is a common MCQ trap.
* Splitting along the wrong axis: 

    Watch for distractors that split dependent steps by section (breaks because units interact) or force different modalities/tools into one prompt instead of splitting by specialism.
* Decomposing unnecessarily: 

    You only decompose when a task is too large, too varied, or too important to trust to a single pass. If one pass handles it reliably, decomposing adds unnecessary latency and cost.
* Picking only HALF of the attention-dilution fix: 

    Both parts of the structural fix are mandatory, and neither works alone. Watch for distractors that only split the job into per-unit local passes (which miss cross-unit issues by design) or only run a single integrated pass (which dilutes attention again). The right answer is always local passes plus a separate integration pass.
* Passing free prose between pipeline stages: 

    Any option that has Stage 1 write a natural-language summary for Stage 2 to read is a distractor. Free prose forces downstream stages to re-interpret text, breaks independent stage testing, and drops source attribution. Always enforce structured schemas between stages.
* Relying on the next LLM stage to catch errors instead of code gates: 

    Unchecked errors compound across stages (a hallucinated field in Stage 2 turns into a confident wrong conclusion in Stage 5). Acceptance gates must be programmatic checks (code) placed between stages, not just an instruction asking the next prompt to double-check.
* Decomposing by default: 

    Exam distractors love proposing multi-stage pipelines for small, straightforward tasks. Every split adds latency, cost, interface maintenance, and error propagation. If a task fits comfortably in one call with no symptoms of dilution, keeping it in one call is the right answer.