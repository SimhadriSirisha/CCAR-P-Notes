#### The Handover Pack, the Six Artefacts, and Keeping Docs Alive**

* **Purpose of a Handover Pack:** Transfers **judgement, not history** (what was decided, on what evidence, what consequences were accepted, and how to detect breakage).

* **The Six Production Artefacts:**
    1. **Architecture View:** Components, data flows, **trust boundaries** (where data crosses between parts with different trust levels), and each external dependency with what it is trusted to do.
    2. **Decision Records (ADRs):** Context, options, criteria, choice, accepted consequences, and revisit condition. Must be **append-only** (mark old choices as superseded, never delete).
    3. **Operational Runbooks:** Likely failure modes, diagnostic path, containment options, and who to call. Written for an on-call engineer at **2:00 AM**.
    4. **The Evaluation Baseline (Most Important):** The evaluation suite, the datasets it runs on, the scores at handover (with **confidence intervals**), and instructions so a stranger can re-run it and get a comparable result.
    5. **Interface and Integration Contracts:** What each system boundary promises and requires.
    6. **Risk and Compliance Register with Owners:** The output of Domain 5 moved into daily operations, because obligations continue after launch.


* **Anthropic's Evaluation Baseline Standards:**
    * Match the real task distribution and include messy edge cases (irrelevant, overly long, poor, or ambiguous inputs).
    * Automate grading wherever possible; prefer **many automated items** over a few hand-graded ones.
    * Report the **interval with each score** so a re-run months later clearly reads as *better, worse, or indistinguishable* (not just a different number).


* **The Two-Question Test for Any Handover Pack:**
    1. **Can a competent stranger make a change safely?** Answered by: Architecture view, Decision records (with revisit conditions), Interface contracts, and Implementation guidance.
    2. **Will that engineer know when they have broken something?** Answered by: Operational runbooks (operational half) and Evaluation baseline (quality half).


    * *Rule:* A recorded walkthrough only helps Question 1 while the system still matches the recording. Page count answers neither question.


* **Keeping Documentation Current and Findable:**
    * Keep docs beside the code, version them with the code, and update them in the exact same code review that changes system behavior.
    * **Implementation guidance** for future changes must include: target architecture, exact sequence of steps, non-negotiable risky steps, **gates** (checks before the next step), and a **definition of done** for each step.


* **Exam Angle:**
    * Exam questions test **which artefact is missing**, not how many documents exist.
    * Domain 4 *builds* the eval suite; this objective *packages* it for handover.
    * ADRs and runbooks are standard industry practice, not Anthropic-specific products.



---

### 3. One Clear Example

**Scenario: Handing Over a Retail Bank's Claude Policy Assistant to an Operations Team**

An external build team finishes a Claude assistant that answers employee questions about internal lending rules, and hands it over to the bank's internal platform team.

* **Why a Bad Handover Fails (Missing Artefact):**
The build team leaves a 90-page Confluence wiki full of architecture diagrams and three Zoom walkthrough recordings, with **no evaluation baseline**. Three months later, a new lending law passes. The internal team is terrified to update the prompt because they have no way to check if they will break existing answers (Question 2 has no answer). So they touch nothing. Management brags that the bot has been "100% stable for a year," when it is actually just frozen and outdated. Recording a fourth Zoom walkthrough would not fix this.
* **What the Right Handover Pack Looks Like:**
    1. **Stored in the right place:** All six artefacts live inside the Git repository right beside the application code. Any pull request that changes the RAG pipeline or prompt requires updating the matching markdown docs in the same review, preventing **drifted documentation**.
    2. **Append-Only Decision Record:** `ADR-004` explains why the assistant refuses to answer questions about unapproved draft policies, listing the revisit condition. Later, if policy changes, the team adds `ADR-009` and marks `ADR-004` as *Superseded* rather than deleting it.
    3. **2:00 AM Runbook:** Gives step-by-step commands to diagnose a Claude API timeout, how to flip the containment switch to fall back to standard keyword search, and the exact on-call escalation phone number.
    4. **Packaged Evaluation Baseline:** Includes a single runnable command, 400 real employee questions (including ambiguous, overly long, and off-topic edge cases), automated grading scripts, and the handover score: **94.0% accuracy (interval: 91.7% to 96.3%)**. When the new team updates the prompt six months later and scores **89.0% (interval: 86.0% to 92.0%)**, they immediately know they broke quality before deploying.
    5. **Implementation Guidance for Adding a New Branch's Policies:** Instead of just listing the vector database component, it specifies the non-negotiable order:
        * *Step 1:* Run PII scrubbing script on new PDFs. (**Gate:** zero PII hits detected.)
        * *Step 2:* Index into staging environment. (**Gate:** retrieval recall above 95% on new test queries.)
        * *Step 3:* Run the full Evaluation Baseline. (**Gate:** overall score stays indistinguishable from or better than 94.0%.)
        * *Definition of Done:* All gates pass, risk register owner signs off, and staging is promoted to production.

---

#### EXAM TRAPS

* **Exam Trap 1: Writing a "history diary" instead of transferring judgement.** 
    
    - A handover pack is not a story of what the original team tried in week three. Every single page must pass one test: *"Does this change what a competent stranger would do?"* If not, cut it.
* **Exam Trap 2: Deleting old decision records.** 
    - Decision records must be **append-only** (you add new ones and never delete old ones). If a choice changes later, mark the old record as **superseded**. If you delete it, a settled debate looks wide open, and the next architect will waste months re-arguing the same question without the original evidence.
* **Exam Trap 3: Mistaking an "unchanged" system for a "stable" one.** 
    - The **evaluation baseline** is the single most important artefact. Without it, a competent inheriting team cannot tell if an edit broke quality, so they freeze and refuse to touch the system. Leadership praises the system as "stable," when in reality it is just paralyzed and unchanged.
* **Exam Trap 4: "More of the same artefact is not the fix."** 

    - This is a classic exam question pattern. If a handover fails because the new team is afraid to deploy changes, adding richer diagrams, a longer limitations list, or a second recorded video walkthrough is **wrong**. Those only strengthen what they already have. You must check which of the **Two Questions** is unanswered and add the **missing artefact type** (usually the evaluation baseline or runbooks).
* **Exam Trap 5: Thinking outdated docs are better than no docs (or relying on motivation to keep them fresh).** 
    - **Drifted documentation** (docs that no longer match the live system) is *worse* than no documentation, because a newcomer is the least able to spot the lie and will trust it blindly. You do not fix drift by telling people to "be more disciplined." You fix it structurally: keep docs **beside the code**, **version them with the code**, and **update them in the same review** that changes system behavior. Also, **location is part of correctness**: a great wiki in a tool nobody opens is useless.
* **Exam Trap 6: Incomplete implementation guidance.** 
    - Listing the target components is not enough. Real implementation guidance gives the **sequence of steps**, highlights **risky steps whose order is non-negotiable**, names the **gates (checks)** required before moving on, and sets a **definition of done** for each step.
