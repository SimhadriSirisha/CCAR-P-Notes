#### What Lives Inside the Context Window

The context window is everything Claude sees in a single request, measured in tokens. 

- Every token in the window is billed on every request where it appears.

    As the Claude API is stateless, every request resends the full conversation history you want Claude to see. Tracing the tokens turn by turn:
    1. Request 1: Contains 25 tokens total (for example, 15 input tokens + 10 output tokens).
        - Billed on Request 1: 25 tokens.
    2. Request 2: To keep the conversation going, your app sends the 25 tokens from Request 1 again as history, plus 25 new tokens for the new user prompt.
        - Input tokens sent in Request 2: 25 (re-sent history) + 25 (new prompt) = 50 input tokens.
        - Plus Request 2's reply: any new output tokens (including thinking tokens) Claude generates on Request 2 are billed on top of those 50 input tokens.
    3. Cumulative billing across both calls: 25 (from Request 1) + 50 (Request 2 input) = 75 tokens (plus Request 2's new output tokens).

It holds four things:

1. The system prompt
2. Every message in the history, including tool results, images, and documents
3. All tool definitions
4. The output Claude generates, including thinking tokens (Claude's built-in reasoning)

---

#### Counting the Window (Two Free Instruments)

Estimate request sizes before sending as part of your system design (for example, measuring your largest expected payload before launch).

| Instrument | Cost | When It Runs | Key Exam Caveats |
| --- | --- | --- | --- |
| `usage` field (on every response) | Free | After the request | Reports exact tokens consumed. With caching, splits input into plain, cache-read, and cache-write; all three count toward the window. |
| Token counting API | Free | Before sending the request | Count is inexact (estimate only), and it has its own rate limits. |

---

#### Context Window Overflow (Two Hard Failure Cases)

Overflowing the context window is a hard failure. Both cases are detectable, so set alerts on both and plan a token budget so routine requests never approach either limit.

| Overflow Case | What Happens | How You Detect It |
| --- | --- | --- |
| Oversized input | Request is rejected outright before generation. | API rejection error. |
| Generation reaches limit (current models) | Output stops early mid-response. | Check the documented `stop_reason` response field. |

---

#### Context Rot and the Attention Budget

Each model has a window size tier and a separate output limit. More space does not decide what belongs in that space.

* Context rot: As token count grows, accuracy and recall degrade. Curating context matters just as much as total capacity.
* Attention budget: Treat context as a finite attention budget. Aim for the smallest possible set of high-signal tokens (tokens carrying information the task actually needs) that maximizes the chance of the right outcome.
* Design mindset: Ask "Is every token worth including?", not "Does it fit?"

Why dumping an entire library into a massive (e.g., 1M-token) window fails in 3 ways:

1. Quality drops: Context rot degrades answer accuracy and recall.
2. Cost spikes: You pay for the full token load on every request.
3. Latency increases: Response time grows as input size grows.

---
#### The Replay Bill (Context Economics)

Every turn in a conversation resends the entire history. Over 20 turns with a 50k-token history, you pay for 50k input tokens twenty times. At high volume, sloppy context costs more than model choice and becomes your biggest cost line (a Domain 2 economics decision).

* Curation, caching, and compaction each reduce a different part of this replay bill.
de
---

#### The Context Management Toolkit

| Tool | What It Does | Key Exam Rule / Status |
| --- | --- | --- |
| 1. Curate first | Send only needed fields (not the whole file), summarize verbose history, strip formatting noise. | Cheapest optimization is leaving out tokens the task does not need. Put longform documents at the top of the prompt, above the query. |
| 2. Retrieve instead of sending everything | Fetch only relevant passages when the corpus is larger than a sensible context. | Whether to retrieve = Domain 2. How to build the RAG pipeline = Domain 3. |
| 3. Compact long conversations | Server-side compaction (beta, Claude 4.6+) summarizes earlier turns into a compaction block so sessions continue past the window limit. | Recommended primary strategy for long conversations and agentic sessions. Two modes: on-demand (app requests summary) and threshold (API summarizes at a token trigger). Use on-demand wherever available. |
| 4. Edit agentic context | Context editing (beta) clears the oldest tool results (and optionally thinking blocks) server-side at a threshold, replacing them with placeholders. | Best where full old tool outputs add zero value to current steps. |
| 5. Structural savings | Use tight output contracts, minimal tool definitions, and deferred definitions. | Shrinks generated output length and fixed per-request overhead (deferred definitions load only when a request needs them). |

---

#### Truncation vs. Curation

* Curation selects content by relevance and preserves everything the task needs.
* Truncation cuts content by position to a fixed token count regardless of task needs.
* Why truncation fails: It looks like optimization, but it causes silent quality loss because critical information in later sections disappears without any warning or flag.

---

#### Caching Does Not Free Window Space

* Prompt caching changes what you pay for repeated prefixes and improves latency (objective 2.5), not whether those tokens count against the window.
* Cached tokens still occupy the exact same space inside the context window.

| Goal | Right Instrument |
| --- | --- |
| Lower cost and latency on repeated prefixes | Prompt caching (objective 2.5) |
| Free up / manage context window space | Curation, compaction, and context editing |

---
#### Highest-risk exam traps

* Trap 1: Thinking cached tokens do not count against the context window. 

    With prompt caching, input tokens fall into three types: plain, cache-read, and cache-write. A classic distractor claims cached tokens sit "outside" the window. In reality, all three kinds count toward the context window.

* Trap 2: Forgetting hidden items inside the context window. 

    Candidates often remember only the system prompt and user messages. Exam questions test whether you remember that tool definitions, tool results, images/documents, and output tokens (including thinking tokens) all consume the same context window and are billed on every request where they appear.

* Trap 3: Treating the token counting API as exact or unlimited. 

    Both token-counting instruments are free, which distractors sometimes invert. However, the token counting API has two key limits you must remember: its count is inexact (an estimate), and it has its own rate limits.

* Trap 4: Treating a giant context window as a replacement for curation. 
    
    A tempting wrong option says, *"Switch to a million-token window and load the entire document library so nothing is missed."* This fails in three ways: context rot degrades accuracy and recall, you pay for the full load on every request, and latency grows with input size.

* Trap 5: Waiting until runtime to check token sizes. 

    You must estimate requests before sending them as part of the design (such as measuring worst-case payloads before launch), plan a token budget so routine calls never get close to either limit, and set alerts on both overflow cases.

* Trap 6: Thinking prompt caching frees up context window space. 
    
    A very common wrong option suggests turning on prompt caching to prevent a context window overflow. Caching does not free window space. Cached prefixes still occupy the exact same number of tokens in the window; caching only reduces cost and latency (objective 2.5). Window space is managed by curation, compaction, and context editing.

* Trap 7: Assuming model tier is always the biggest cost driver. 

    At high volume, careless context management (the replay bill, where history is resent on every turn) costs more than model choice and becomes the largest cost line. That makes context strategy a Domain 2 economics decision.

* Trap 8: Treating truncation as a safe optimization. 

    Truncation looks like optimization because it enforces a token cap, but it cuts by position regardless of what the task needs and loses quality silently (important later sections disappear unflagged). Curation selects by relevance; truncation cuts by position.

* Trap 9: Picking threshold compaction over on-demand compaction. 

    Both are server-side compaction modes (beta, Claude 4.6-generation and later), but Anthropic's docs explicitly say to use on-demand compaction wherever it is available. Also remember that both compaction and context editing are beta features (not yet final).
    
* Trap 10: Placing long documents below the user query. 

    Anthropic's long-context guidance says to put longform documents at the top of the prompt, above the query, not at the bottom.

* Trap 11: Overlooking structural savings on overhead and outputs. 

    Smaller savings add up across high volume: tight output contracts shrink generated tokens, while minimal tool definitions and deferred definitions (loaded only when needed) shrink fixed input overhead.