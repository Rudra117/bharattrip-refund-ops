# AI Operations Associate Screening Task: AI Prompt History & Co-Pilot Workflow
**Candidate:** Rudra Panchal  
**Role:** AI Operations Associate | **Project:** BharatTrip Refund Reconciliation & AI Ops Prototype  
**Tools Used:** Antigravity (Advanced Agentic Assistant), Claude 3.5 Sonnet (Strategic Review & Copy Calibration), Google Gemini 2.5 Flash SDK  
**Methodology:** Using AI iteratively as a data analysis co-pilot, systems architect, debugging engineer, and copy reviewer to solve messy operational challenges under tight deadlines.

---

### STAGE 1: Problem Ingestion, Brief Deconstruction & Strategic Framing

#### Prompt 1.1 (Problem Framing & Data Landscape)
> *"I'm working on an AI Operations screening task for BharatTrip, a B2B travel platform. Leadership has seen escalations climb over May and June while refund request volume has remained flat. We have an Excel file `BharatTrip_Refund_Data.xlsx` with four tabs: Read_Me, Support_Tracker, Finance_Tracker, and Escalations, plus three raw unstructured messages (from Peak Journeys, Nomad Travel, and a Support internal note). Help me unpack this: what are the operational handoff hypotheses between Support and Finance, and what should we look for before assuming external blame?"*

#### Prompt 1.2 (Unstructured Message Significance)
> *"Look at the three unlogged messages from Page 2 of the task brief:
> 1. Email from Peak Journeys (5 June) regarding DEL-DXB with no reference number (later RF-1099).
> 2. WhatsApp from Nomad Travel (8 June) in Hinglish asking 'Bhai refund ka kya hua? BLR-MAA wala. 2 hafte ho gaye' (later RF-1098).
> 3. Support internal note (11 June): 'Finance says they never received several of the refunds I closed last month. I marked them done on my side. Not sure where they went.'
> What does the 11 June note tell us about how Support defines 'Closed' versus when Finance actually gets the request? What does this imply for our reconciliation data model?"*

---

### STAGE 2: Data Audit, ID Normalization & The Critical "98 vs 69" Discovery

#### Prompt 2.1 (Initial Cross-Tracker Reconciliation Script)
> *"Write a Python script to parse `BharatTrip_Refund_Data.xlsx`. Clean column names, check total rows in Support_Tracker and Finance_Tracker, perform an outer join on Ticket ID, and identify the gap buckets. Output exact counts for Support-only, Finance-only, and mutual matches."*

#### Prompt 2.2 (Investigating ID Formatting Mismatches: The 98 vs 69 Breakthrough)
> *"Wait, when I do a raw exact match on Ticket ID, I get 98 tickets in Support marked Closed that have no match in Finance. But when I inspect the IDs closely, I see variations: `REF-0421`, `421`, `RF- 0421` (with spaces), and lowercase `rf-`. 
> Write a normalizer function that strips whitespace, removes `REF-` or `RF-`, extracts the numeric part, and pads it to 4 digits (`RF-####`). Re-run the outer join with normalized IDs. How many unmatched Support-closed rows remain after this normalization?"*
> *(AI Outcome: Verified that 29 of the 98 were false discrepancies caused purely by messy ID formatting, bringing the true Gap B count down to exactly 69 tickets worth INR 1,080,700).*

#### Prompt 2.3 (Amount Differences & Deduction Math Audit)
> *"We have 50 tickets where Support and Finance both have records marked paid, but the amounts differ. Check Finance's `Deduction` column. Does `Support Refund Amount - Finance Amount Paid == Finance Deduction` across all 50 cases? Give me the exact formula verification and distribution."*
> *(AI Outcome: Proved that 100% of the 50 differences are mathematically explained by recorded deductions/cancellation fees).*

#### Prompt 2.4 (The Approval Bottleneck & Managerial Threshold)
> *"Analyze the `Approver` column in Finance_Tracker by month and refund amount. 
> Notice that in June, almost no payouts list an approver (only 1 out of 59). Why did this happen? Check the distribution of amounts for rows with an approver versus rows without. Is there an implicit approval tier in the company policy? Check if payouts >= INR 20,000 behave differently in turnaround time."*
> *(AI Outcome: Inferred the INR 20,000 approval tier; discovered that all approved payouts were >= INR 20,100, and identified the 25 stalled refunds worth INR 696,600 waiting on management in June).*

---

### STAGE 3: Operational Solution Architecture & Zero-Headcount Design

#### Prompt 3.1 (State Machine Decoupling & Single Source of Truth)
> *"Leadership wants escalations brought down without adding headcount. We cannot hire coordinators to manually check both spreadsheets. Design an operational architecture where:
> 1. Support and Finance retain their role-specific operational views.
> 2. A central database serves as the Single Source of Truth.
> 3. Support is physically prevented from marking a ticket 'Closed'. How should the state machine transition work so Gap B is structurally eliminated?"*

#### Prompt 3.2 (Explicit Automation vs. Manual Trade-Offs Matrix)
> *"Create a clear trade-offs table for the leadership report. Be explicit about:
> - What we automate (reconciliation math, intake extraction, UTR notifications).
> - What we DELIBERATELY KEEP MANUAL (disbursement execution, decline communication, large approvals).
> For each manual choice, provide a risk-control justification (e.g. fraud prevention, partner relationship management)."*

---

### STAGE 4: AI Prototype Engineering (FastAPI, React Dashboard & Gemini Intake)

#### Prompt 4.1 (Full-Stack Prototype Architecture)
> *"Let's build a working prototype that solves the core problem:
> 1. A Python core (`clean.py`, `reconcile.py`) that deterministically loads and reconciles the Excel data, creates an Action Queue ranked by Priority Score (`Amount * Age`), and exports a 9-sheet `ledger.xlsx`.
> 2. A FastAPI backend (`api.py`) exposing summary KPIs, monthly metrics, gap queues, and the intake assistant.
> 3. A modern single-page dashboard in React + TypeScript + Tailwind CSS with dark/light mode and interactive visualizations.
> 4. Ensure it has a zero-Node production deployment (`/dist` served directly by FastAPI) and a Streamlit fallback."*

#### Prompt 4.2 (Gemini LLM Intake Assistant with Strict Schema)
> *"In `core/intake.py`, use the Google Gemini API to parse messy unstructured agent messages (like the Peak Journeys and Nomad Travel examples).
> Requirements:
> - Use the official SDK with structured JSON output schema.
> - Extract: `agent_name`, `route`, `ticket_ref`, `channel`, `issue_type`, `urgency`.
> - Strict rule: The LLM must NEVER decide financial status, ETA, or whether money was paid. It only does entity extraction. Status lookup must be done deterministically against the reconciled ledger.
> - Include a built-in regex rules parser fallback if the API key is missing or the call fails."*

#### Prompt 4.3 (Plausibility Guard for Edge Cases)
> *"Look at Preset (b): Nomad Travel asks about a BLR-MAA refund that is 2 weeks old. If the ledger has an older settled ticket on BLR-MAA from 5 months ago marked 'Refund Done', the prototype must NOT tell the agent 'Your refund has been disbursed'. That would cause a major escalation!
> Implement a Plausibility Guard: only classify as `UNIQUE_MATCH` if the ticket ref matches or if there is exactly 1 candidate within a 45-day window whose status does not contradict the message. Otherwise, classify as `POSSIBLE_MATCH_LOW_CONFIDENCE`, generate a new tracking ID (`RF-NEW-###`), and draft a reply asking for the PNR and cancellation date."*

---

### STAGE 5: Edge-Case Debugging, Resilience & Testing

#### Prompt 5.1 (FastAPI 500 Starlette NaN Serialization Error)
> *"When calling `/api/monthly` and `/api/intake` on Preset (b), FastAPI throws a 500 Internal Server Error: `ValueError: Out of range float values are not JSON compliant: nan`. This happens because settled tickets have `priority_score: NaN` and pandas timestamps.
> Write a recursive sanitizer `sanitize_json_value(val)` that converts `NaN`, `Inf`, `-Inf` to `None`, and `pd.Timestamp` to ISO strings. Apply it to all API endpoint responses and add a global exception handler."*

#### Prompt 5.2 (Light/Dark Theme Toggle Fix)
> *"The light/dark mode button in the top navbar toggles state, but Tailwind's `light:` classes are not compiling because Tailwind doesn't have a default `light:` variant.
> Rewrite the styling in `frontend/src/index.css` using wildcard class attribute selectors (e.g. `html.light [class*='bg-ink-panel'] { background-color: #FFFFFF !important; }`), persist the theme choice in `localStorage`, and rebuild the Vite bundle into `/dist`."*

#### Prompt 5.3 (Gemini 503 Retry & Fallback Chain)
> *"In `core/intake.py`, add automated retry logic: on HTTP 503 or 429 from Gemini, wait 1 second and retry once. If it still fails, iterate through the fallback models specified in `GEMINI_FALLBACK_MODELS`. If all fail, fall back to the regex parser within a 10-second total budget. Return `engine_model` in the JSON response so the UI tooltip displays which engine handled the request."*

---

### STAGE 6: Copy Calibration, Tone Review & Strategic Co-Pilot Iteration (with Claude)

#### Prompt 6.1 (Tone Calibration & Removing AI Speculation)
> *"Review the draft write-up. It sounds too speculative and uses corporate consulting buzzwords like 'proves', 'entirely internal', 'silent hand-off disconnect', and 'airline error'. 
> Rephrase these into objective, empirical operational observations:
> - Replace 'silent hand-off disconnect' with 'Closed in Support does not mean Finance has the refund'.
> - Replace 'airline error' with 'deduction recorded in Finance'.
> - Keep hedges honest: 'I am inferring this threshold from the data; cause not visible in the dataset'.
> - Do not claim the app automatically queues unverified Gap B items into payment batches (that risks double payouts); state that Finance audits them first."*

#### Prompt 6.2 (Strict Layout & Page Ceiling Constraint)
> *"The brief specifies a write-up of MAX 3 PAGES (PDF) covering Questions 1, 2, 3, and 5.
> Build a Python script using `fpdf2` that compiles this exact text into a clean 3-page PDF (`BharatTrip_AI_Operations_Writeup.pdf`).
> Constraints:
> - Exactly 3 pages (page 4 is an instant disqualification).
> - Clean typography, navy header, 5-month metrics table, escalation breakdown table, and trade-offs matrix.
> - Zero banned words: no 'airline', 'uncommunicated', 'never sent', 'eliminates all', 'normal processing lag', or 'preventable'."*

---

### STAGE 7: Final Verification & Metric Grounding

#### Prompt 7.1 (Metric Calibration & North Star Definition)
> *"For Question 5 (Measure), the brief asks for 'the one or two metrics you'd watch, and what a good result looks like after, say, a month.'
> Keep it laser-focused:
> 1. Gap B Creation Rate (Baseline: 33.0% in June $\to$ Target: < 1.0%).
> 2. Escalation Frequency (Baseline: ~35-50 per 100 refunds $\to$ Target: < 5 per 100 refunds).
> What does a good result look like after 30 days? Detail the discrepancy elimination, backlog liquidation (the 69 Gap B tickets and 25 stalled approvals), and partner transparency."*

#### Prompt 7.2 (Final Parity Test Suite Execution)
> *"Run pytest across the entire test suite: `test_known_answers.py`, `test_api.py`, `test_intake.py`, and `test_rendered_parity.py`. Assert that all known numbers (733, 680, 664, 69, 16, 50, 155, 141) match with zero test failures."*
> *(AI Outcome: 38 passed, 1 skipped live key test; 100% parity verified).*

---
*End of Prompt History Export*
