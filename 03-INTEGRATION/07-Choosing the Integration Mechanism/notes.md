#### Integration Mechanisms

The Four Integration Mechanisms (Each Serves One Consumer Pattern)
- MCP (Model Context Protocol): An open standard for connecting AI applications to external systems (built for reuse across multiple consumers).
- Direct API / SDK integration: Calls the model directly from one application's own code.
- Headless run: Embeds an agent inside automation (no interactive user session).
- Agent-to-agent integration: One agent delegates work to another agent.

---
#### MCP: Collapsing M×N to M+N

- The problem: Without a standard, M applications connecting to N external systems require M×N custom integrations.
- The MCP solution (USB-C analogy): Build an MCP server once, and any MCP client can connect to it. Clients discover tools and resources dynamically (nothing hard-coded), cutting total builds to M+N.
- When to use MCP vs. skip it:
    - Cue = Reuse: Worth building when multiple clients will share the server.
    - Anti-pattern: Building an MCP server for a single consumer that will never share it adds ongoing auth and operational burden with no reuse ("infrastructure without a beneficiary").

---
#### The Two Standard MCP Transports

| Transport | How It Runs | Scope & Clients | Key Features / Auth |
| --- | --- | --- | --- |
| `stdio` | Client launches the server as a subprocess; communicates via `stdin` / `stdout` | Local (same machine), single-client | Simple local process pipe; no remote HTTP endpoint |
| Streamable HTTP | Server runs as an independent process over one HTTP endpoint | Remote and shared (multiple clients) | Optional Server-Sent Events (SSE) for streaming; OAuth authorisation model (Objective 3.2) applies |

---
**Example**

Scenario: A SaaS Software Company Connecting Claude to Its Tools

A SaaS company has 3 AI clients (a Support Desk Assistant, an Engineering IDE Assistant, and an Account-Manager Slack Bot) that all need access to the same Customer Ticketing System.

* Why MCP Wins Here (Reuse: $M + N$ instead of $M \times N$):
* Instead of writing 3 separate custom ticketing integrations, the company builds one Ticketing MCP Server. All 3 clients connect to it and dynamically discover its tools (like `get_ticket` and `update_status`) without hard-coding tool schemas into every app.
* Because those 3 remote clients share the server, they run it over Streamable HTTP as an independent process behind one HTTP endpoint, with optional SSE for streaming updates and OAuth (Objective 3.2) enforcing per-user permissions.


* When `stdio` Makes Sense: An engineer also wants their local desktop coding assistant to read a private SQLite database sitting on their own laptop. Here, the client uses `stdio`—it launches the MCP server as a local subprocess on the same machine and talks over `stdin`/`stdout` for that single client.
* When MCP Is the Wrong Choice (Single Consumer): The company's billing team has one standalone script that calls Claude once a night to classify invoice line items, and no other app will ever share that logic. Building an MCP server here would be infrastructure without a beneficiary (extra auth and ops burden, zero reuse). Instead, they use a direct API/SDK integration inside that script—or a headless run if they embed an automated agent directly into their nightly batch pipeline.

---
#### Direct API / SDK Integration

* How it works: The application controls the entire loop in its own code—calling the model, executing tools, and handling results directly.
* Strengths: Lowest overhead, full control, and supports a custom loop.
* Limitation: Provides no reuse.
* When to use: Only one application consumes the capability.
* When it becomes wrong: As soon as a second surface or team appears, because every new surface/team would have to duplicate the same connection code.
---
#### Headless Runs (Agent SDK / Non-Interactive CLI)

* Two ways to run headless:
* Agent SDK: A library that runs the same agent loop as Claude Code inside your code.
* CLI: Runs non-interactively as a subprocess and returns parsed output.


* Exam cues: "runs nightly", "in CI", "unattended", or cron/pipeline jobs.
* Consumer: A script consumes the output with no human in the loop.
* When it is wrong: When a human interactive surface is the consumer.

---

#### Agent-to-Agent Integration

* The Core Test: Does the counterpart reason and decide for itself?
* If YES (reasons/judges): Agent-to-agent is justified.
* If NO (fixed, fully specified operation): Use a plain tool call. Adding an agent wrapper wastes tokens, adds latency, and creates a new point of failure.


* Subagents (Inside One System):
* Each subagent runs in its own fresh context.
* Has its own instructions and a restricted tool set.
* Intermediate work stays inside the subagent; only the final result returns to the parent agent.
* Two key benefits: Context isolation and parallel execution inside one system.


* Peer Agent Service (Across Different Owners):
* Extends the same concept across organizational boundaries to a separately owned system that brings its own tools and judgement.



4. Master Exam Selection Table

| Mechanism | Selection Cue (Right When) | Wrong When |
| --- | --- | --- |
| MCP server | Capability is reused across surfaces, teams, or clients | One consumer, no sharing ambition |
| Direct API / SDK | One application needing full control and a custom loop | A second surface or team appears |
| Headless (SDK / CLI) | Pipelines, CI, cron, nightly, unattended: a script consumes parsed output | A human interactive surface is the consumer |
| Agent-to-agent | The counterpart reasons and decides for itself | The counterpart executes a fixed operation |

---

**Example**

Scenario: An E-Commerce Fulfillment Platform

An e-commerce company builds AI workflows across its warehouse and order operations. Each workflow maps cleanly to one of the four mechanisms:

* Direct API / SDK: The company's internal Returns Portal has one custom step that drafts a damage-inspection summary for warehouse clerks. No other app or team uses this step. Calling the API directly inside the portal's own code gives the lowest overhead and full control over the loop. *(If the Customer Support app later asks to share this same capability, direct integration becomes wrong and should move to an MCP server.)*
* Headless Run (Agent SDK / CLI): Every night at 2:00 AM, an unattended cron job runs a non-interactive CLI subprocess that scans failed shipping labels, generates corrected address patches, and outputs structured JSON consumed directly by a warehouse script—no human in the loop.
* Agent-to-Agent (Subagents + Peer Agent Service) vs. Plain Tool Call:
* *Subagents (inside one system):* When auditing a delayed international shipment, the parent agent spawns three subagents in parallel (one for customs rules, one for carrier weather delays, one for warehouse stock). Each runs in a fresh context with a restricted tool set; their messy intermediate searches stay hidden, and only each subagent's final result returns to the parent.
* *Peer agent service (different owner):* To renegotiate an urgent freight reroute, the platform delegates to a third-party carrier's routing agent—a separately owned system with its own pricing tools and judgement.
* *Plain tool call (NOT an agent):* Printing a shipping barcode label is a fixed, fully specified operation. Calling it as a plain tool avoids wasting tokens, latency, and a new point of failure on an unnecessary agent wrapper.