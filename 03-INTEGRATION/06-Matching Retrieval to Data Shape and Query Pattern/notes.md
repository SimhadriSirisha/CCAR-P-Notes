#### Choosing a Retrieval Strategy
The Core Decision Framework

* Choosing a retrieval strategy depends on two factors: Data shape (the form the information takes) and Query pattern (how people ask for it).
* Next, identify which failure mode matters most: staleness, missed recall, wrong precision, or latency.
* Golden rule: Pick the cheapest strategy whose failure mode is acceptable. (Objective 3.5 built one RAG pipeline; this objective decides *when* that pipeline is actually the right choice.)

The Data-Shape Axis (Which Source Holds the True Data)

* Live structured data (databases, catalogues, account records):
* *Strategy:* A query tool against the system of record (API tool or text-to-SQL).
* *Why not embed:* Creates a stale copy immediately and loses queryable structure.


* Narrative documents (policies, manuals, articles):
* *Strategy:* Semantic retrieval over well-chunked text (the standard RAG pipeline's strongest use case because these docs have no query language).


* Code and rigidly structured text:
* *Strategy:* Follow the structure (search, open, follow references), because similarity search alone fails on exact symbols and cross-references.

The Query-Pattern Axis (How the Same Corpus Is Queried)

| Query Pattern | Cue in the Question | Native Strategy |
| --- | --- | --- |
| Exact lookup | An identifier (part number, error code, clause reference) | Keyword or filtered search against the right source |
| Conceptual | "Summarise", "explain", "what is our policy on" | Semantic retrieval over chunked text |
| Multi-hop / exploratory | Comparison across documents, unknown search path | Agentic retrieval: search, read, refine, search again |
| Recall-critical | "Must not miss a relevant document" (compliance, legal) | Hybrid search (embeddings + keyword) plus reranking |

Just-in-Time Retrieval (Anthropic's Context-Engineering Guidance)

* Describes the multi-hop pattern: instead of guessing and loading a giant pile of data upfront, the agent keeps lightweight identifiers and loads full data progressively as questions arise.

----

#### When Costs Are Justified vs. Unjustified

- Agentic retrieval: Spends extra latency and tokens to gain precision on questions no single query can answer.
    - Justified: Exploratory and comparative work across documents.
    - Unjustified: Simple lookups that a metadata filter can answer in one step.
- Hybrid search + reranking: Justified for recall-critical corpora, where a missed document is the expensive failure.
- Single query: Justified for lookups with a latency budget, where a slow answer is the expensive failure.
- Cached prompt (no retrieval): Best for a small, stable, high-value corpus.

---
#### HYBRID IS A DESIGN ANSWER, NOT A COMPROMISE

- Notice that here, "hybrid" does not just mean BM25 + embeddings, it means a hybrid system architecture that combines multiple retrieval strategies inside the same assistant.
- Many engineers think an AI product must pick one pure pattern ("we are a RAG app" or "we are an agentic app") and treat mixing approaches as a messy compromise.
- In reality, one real-world assistant receives different kinds of questions over different data shapes. Combining a system-of-record tool (for live lookups), semantic retrieval (for manuals), agentic retrieval (for cross-document comparisons), and a cached prompt (for small, stable rules) inside one system is the proper engineering design, not a compromise.

---
#### The 4-Step Selection Method

- Name the data shape (live structured, narrative, code/rigidly structured, or small & stable).
- Name the query pattern (exact lookup, conceptual, multi-hop/exploratory, or recall-critical).
- Name the failure that matters most (staleness, missed recall, wrong precision, or latency).
- Pick the cheapest strategy whose failure mode is acceptable.

---
#### Acceptable Failure Mode / Trade-off for Each Strategy

| Strategy | Expensive Failure It Prevents | Acceptable Trade-off / Failure Mode |
| --- | --- | --- |
| **Cached prompt (whole corpus)** | Any retrieval failure (0% missed recall) | Only works for **small, stable** corpora; not viable for large or rapidly changing data |
| **System-of-record query tool (API / text-to-SQL)** | **Staleness** and exact-lookup precision errors | Cannot search unstructured narrative prose; depends on live structured interfaces |
| **Single query + metadata filter** | **High latency** (protects strict latency budgets) | Lower recall/precision on complex or multi-hop questions (acceptable because the task is a simple lookup) |
| **Semantic retrieval (standard RAG)** | High cost/latency on narrative text queries | Can miss exact string IDs or cross-document links (acceptable for general conceptual questions) |
| **Hybrid search + reranking** | **Missed recall** (missing a critical document) and low precision | Higher **latency and compute cost** than a single search (acceptable when missing a document is far costlier than extra milliseconds) |
| **Agentic retrieval (multi-hop loop)** | **Wrong precision / incomplete answers** on comparisons or unknown paths | **High latency and high token cost** (acceptable because no single query can answer the question) |

##### Example

**Scenario: A Global Hotel Chain's Operations & Guest-Service Assistant**

A hotel chain builds one internal assistant for front-desk staff and regional managers. Rather than forcing every question through a single RAG pipeline, they use a **hybrid architecture**—picking the cheapest strategy whose failure mode is acceptable for each task:

* **Task 1: Checking a Guest's Room Status and Bill**
1. *Data shape:* Live structured data (reservation database).
2. *Query pattern:* Exact lookup by booking ID.
3. *Failure that matters most:* **Staleness** (and latency at the front desk).
4. *Strategy:* **API query tool** against the live booking system of record. (Acceptable trade-off: cannot search policy manuals, which it does not need to do here.)


* **Task 2: Answering "What Is Our Late-Checkout Policy for Loyalty Members?"**
1. *Data shape:* Large collection of narrative brand manuals.
2. *Query pattern:* Conceptual.
3. *Failure that matters most:* **Latency and cost** (front desk needs a quick answer).
4. *Strategy:* **Single-query semantic retrieval** with a metadata filter (`region="Europe"`). (Acceptable trade-off: no multi-hop synthesis, which is unnecessary for a single policy lookup.)


* **Task 3: Comparing Cancellation Penalties Across 4 Resort Brands for a Corporate Event**
1. *Data shape:* Multiple narrative contract guides.
2. *Query pattern:* Multi-hop / comparative.
3. *Failure that matters most:* **Wrong precision / incomplete comparison**.
4. *Strategy:* **Agentic retrieval**. (Acceptable trade-off: higher **latency and token spend**, which is justified because a regional manager can wait 10 seconds for an accurate cross-brand comparison.)


* **Task 4: Auditing All 2026 Guest Safety Incident Reports for Fire-Alarm Faults**
1. *Data shape:* Large corpus of incident logs containing both narratives and exact equipment error codes.
2. *Query pattern:* Recall-critical (compliance).
3. *Failure that matters most:* **Missed recall** (missing even one incident report is a legal risk).
4. *Strategy:* **Hybrid search (embeddings + BM25) plus reranking**. (Acceptable trade-off: extra compute and latency.)


* **Task 5: Following the 2-Page Emergency Fire Evacuation Protocol**
1. *Data shape:* Small, stable, high-value document.
2. *Strategy:* **No retrieval at all** serve the full 2 pages inside a **cached prompt** so retrieval failure is impossible.