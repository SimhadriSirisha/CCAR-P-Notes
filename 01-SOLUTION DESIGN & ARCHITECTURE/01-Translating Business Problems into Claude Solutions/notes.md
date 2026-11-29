1. When you translate a business problem into a Claude solution, you produce three non-negotiable guardrails:
    - A measurable success criterion: How do we know if this thing is actually working?
    - A Bounded scope: AI models try to be helpful about everything, which makes them dangerous in production. You have to draw a tight fence around the exact tasks it handles and explicitly route everything else to a human or a different system.
    - A defensible boundary between the model and ordinary software: Do not use a massive, expensive probabilistic LLM to do a job that a deterministic Python script or SQL query can do faster and with 100% accuracy. Use Claude for messy language, reasoning, and ambiguity; use traditional code for math, database lookups, state management, and strict rule enforcement.

    The Claude Architecture Example: **An Internal HR Bot**

    - The Measurable Success Criterion: Resolve 80% of employee leave questions without HR intervention, with zero incorrect policy citations on a 100-question test suite.
    - The Bounded Scope: The bot only answers questions about Paid Time Off (PTO) and Sick Leave. If an employee asks about salaries, health insurance, or harassment, a fast router model detects the out-of-scope topic and hands off a link to the HR ticketing portal.
    - The Defensible Boundary (Data Flow):
        - Claude (Language): Employee asks, "Can I take next Friday off for a wedding?" Claude extracts the intent (check_pto_balance) and date (2026-11-27).
        - Ordinary Software (Data & Math): A standard SQL query checks the HR database for the employee's exact remaining hours (16 hours) and subtracts 8 hours. Claude never touches the math.
        - Claude (Response): Your backend passes remaining_hours: 8 to Claude, which writes a friendly reply: "Yes, you have 16 PTO hours available. Taking next Friday off will leave you with 8 hours."

2. Problem-First Design : This means you don't start by playing with shiny AI tools ("Let's build a multi-agent RAG system!"). Instead, you act like an investigator before writing any code. The architect establishes three things:
    - A Job to be done: The architect establishes who performs this work today, how long the work takes, what it costs, and where it goes wrong. Basically, What is the exact, boring manual task costing the company money or time right now? A job should name a task and measurable cost.
    - The Constraint Set: This set contains latency tolerance, maximum cost, minimum accuracy, acceptable risk, data sensitivity, and regulatory context. Constraints eliminate architectures.  
    - The Success Criterion: It is a metric, a baseline, and a target. The architect states them before the build.

3. The professionally correct sequence is problem, constraints, success criterion, then solution shape.

4. Claude is the right choice where a task intrinsically involves language understanding, synthesis, judgement over unstructured input, or flexible conversation. Where deterministic rules fully specify a task (tax calculation, fixed-schema validation, threshold checks), conventional software is better in every way. It is cheaper, faster, exactly correct, auditable and testable.

5. Most production solutions are hybrids: deterministic code around a core that Claude handles. The architect places the boundary between the code and Claude deliberately.

6. Capability Mapping

    | Task shape | Typical architecture implication | Evaluation implication | Why | Example |
    |------------| ---------------------------------|------------------------|-----|---------|
    |Classification | Single call, constrained output (force Claude to pick 1 exact label)| Accuracy against a labelled set| There is only one right bucket, so you stop Claude from ramblin.| Sorting an incoming bank email into Fraud, Billing, or General. You test 1,000 past emails and score % right.
    |Extraction | Structured output (JSON) + schema validation. | Field-level precision & recall (grading each extracted field separately).| Your SQL database will crash if a field is missing or formatted wrong.|Pulling invoice_number, date, and total from a PDF receipt. You grade each field separately (e.g., did it extract the date accurately 99% of the time?).|
    |Summarisation|Single call + grounding checks (forcing citations/quotes from source text).|Faithfulness rubric or similarity scoring.|The #1 failure mode here is Claude inventing facts that weren't in the original document.|Condensing a 20-page doctor-patient transcript. Your test checks faithfulness—making sure Claude didn't hallucinate a diagnosis the doctor never said.|
    |Generation|Draft-for-review delivery (Human-in-the-loop) + tone constraints.|Rubric-graded quality (1–5 scale scored by humans or an LLM-judge).|There is no single "exact right answer," so a human reviews the draft before it goes to a customer.|Drafting a personalized sales outreach email or legal clause. You grade it on a rubric for brand voice, clarity, and politeness.|
    |Conversation|Context management + session state (memory/history tracking).|Multi-turn quality + safety checks across full chat logs.|Users change their minds, say "undo that" referring to 4 messages ago, or try to jailbreak the bot over long chats.|A multi-turn IT helpdesk chatbot. You test entire 10-turn conversations to verify it remembers earlier context and never breaks safety rules.|
    |Agentic Action|Tools (APIs) + strict guardrails + observability (full logging of every step).|End-to-end task success rate (checking the final database state).|Claude is actually modifying databases, sending emails, or spending money—mistakes cause real-world damage.|A travel agent that cancels a flight and books a new one. You don't just grade its chat reply; you check the airline database to verify the right ticket was actually booked.|

7. Start with the narrowest workflow that delivers measurable value. Prove that the workflow delivers that value, then expand. A targeted workflow embedded in an existing tool is better than a general-purpose assistant on every business value pillar (objective 1.6). Its value is measurable and its risk is bounded. The general assistant has no baseline to beat. Its risk is spread across many areas, and nobody can state its success criterion. At the security firm, the targeted workflow drafts summaries inside the supervisors' existing reporting tool.

8. Key Exam Traps and Wrong-Option Distractors
- Jumping straight to the solution: Any exam option that starts by picking a Claude model, writing prompts, or designing an agent before defining the job, constraints, and success criterion is a distractor. Always follow the strict sequence: Problem -> Constraints -> Success Criterion -> Solution Shape.
- No baseline = demo, not an architecture: Distractors often propose launching a solution and "monitoring user feedback" or "seeing if it helps." If an option has no baseline metric and no target metric defined before implementation, eliminate it.
- Using Claude for deterministic logic: Exam questions love sneaking math, tax/billing rules, threshold checks, or fixed-schema validation into a model call. If deterministic rules fully specify the task, ordinary code is always the right answer. Using Claude there adds cost, latency, and error risk with zero added capability.
- Mismatching constraints to architecture: Watch for two classic traps:
    - Strict latency SLA paired with long sequential prompt chains (wrong, because each step adds latency).
    - Audit or regulatory requirements paired with open-ended agentic paths (wrong, because auditors cannot verify paths that change from run to run).
- The "General-Purpose Chatbot" trap: If a business wants consistent fields extracted or reports summarized, an option proposing a "general-purpose AI assistant" or "chatbot" is almost always wrong. It throws away schema validation, loses field-level scoring, spreads risk, and has no clear baseline to beat.

9. Difference between Faithfulness Rubric, Rubric-Graded Quality, and LLM Judge

Think of a rubric as the *scoring checklist* (what you are measuring) and an LLM judge as the *grader* (who is doing the measuring).

| Term | Role | What It Actually Means | Used For (Task Shape) |
| --- | --- | --- | --- |
| Faithfulness Rubric | Scoring checklist (narrow, factual) | Checks whether every claim in the output is strictly supported by the source text, with zero invented facts or hallucinations. | Summarisation (and grounded Q&A) |
| Rubric-Graded Quality | Scoring checklist (broad, subjective) | Scores open-ended outputs against multiple defined criteria like tone, clarity, policy compliance, completeness, and style, because there is no single "exact" right answer. | Generation (drafts, emails, reports) |
| LLM Judge | The automated grader | Using a language model (like Claude) to read an output and score it against a rubric, instead of paying humans to grade every output manually. | Can execute *either* a faithfulness rubric or a quality rubric at scale. |

* Exam distinction: Faithfulness asks *"Did the model stay truthful to the source?"* Rubric-graded quality asks *"Is this a good draft according to our standards?"* An LLM judge is simply the tool you might use to run either rubric automatically.

10. Difference between Precision and Recall

    In Extraction tasks (pulling specific fields like dates, names, or incident types from unstructured text), you measure accuracy at the field level using two complementary metrics:

    * Precision (Don't make things up / Don't over-extract): Out of all the fields the model extracted, what percentage were actually correct?
    * Recall (Don't miss anything): Out of all the fields that actually existed in the source document, what percentage did the model successfully find?

    * How they trade off: If an extractor only fills in a field when it is 99% sure, you get high precision (rarely wrong) but low recall (misses a lot of real data). If it guesses aggressively so it never leaves a blank, you get high recall (catches everything) but low precision (lots of junk/wrong values).
