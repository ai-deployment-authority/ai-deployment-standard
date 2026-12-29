# AI Deployment Standard

**Version:** 1.0  
**Status:** Open Operational Specification  
**Publisher:** [AI Deployment Authority](https://www.aideploymentauthority.org)  
**Author:** Troy Assoignon  
**License:** MIT

## 1. Scope and Purpose

This specification defines the minimum operational standard for moving a single business workflow from manual execution to live AI-assisted production inside a 30-day sprint.

It is written for operator-led service and B2B businesses (for example: staffing, trades and HVAC, accounting, insurance, professional services, and B2B SaaS operations) running production workflows inside existing business tools such as CRMs, ERPs, ticketing systems, billing tools, and email platforms.

This standard is **vendor-neutral**. It applies equally regardless of which model provider or orchestration layer executes the workflow.

## 2. Core Principles

1. **One workflow at a time.** Multi-department rollouts hide failure modes. Prove one workflow live before expanding.
2. **Baseline before build.** An improvement claim without a pre-deployment measurement is guesswork.
3. **Existing accounts and ownership.** Workflows run inside the business's own accounts so the team retains control of credentials, logs, and outputs.
4. **Human authority on edge cases.** AI drafts, classifies, extracts, and routes. Named humans approve irreversible, high-risk, or out-of-policy actions.
5. **Reversible by design.** Every live workflow must have a documented rollback switch back to the prior manual process.

## 3. The Five Production Gates

A workflow is **not** considered deployed under this standard until it passes all five gates in order.

---

### Gate 1: Baseline Measurement

**Timing:** Week 1 (before model or tool selection)  
**Objective:** Capture the true current-state performance of the manual workflow using real historical samples.

#### Required Measurements
- **Volume:** Average executions per week and per month over the prior 30-90 days.
- **Manual touch time:** Median minutes of human labor per execution (timed on real examples, not guessed).
- **End-to-end cycle time:** Elapsed time from trigger event (for example: missed call, form fill, intake packet) to completed outcome.
- **Rework / error rate:** Share of records requiring correction, re-entry, or follow-up due to missing or wrong details.
- **Drop-off rate:** Share of eligible inputs that never receive a timely action (for example: unanswered quotes or missed callbacks).
- **Cost per unit:** Direct recoverable cost or opportunity value tied to the bottleneck.

#### Exit Criteria
- At least 15-25 representative historical records sampled (or a full 7-day live sample for high-volume queues).
- One primary success metric and one guardrail metric (quality or error ceiling) agreed in writing.
- Explicit go/no-go payback expectation documented before building.

---

### Gate 2: Tool & Data Boundary Check

**Timing:** Week 1 to Week 2  
**Objective:** Verify where data travels, who controls access, and how vendors handle customer records.

#### Required Checks
- **Account ownership:** Orchestration, API keys, prompts, logs, and connected app credentials reside in accounts owned by the client organization, not a third-party agency.
- **Data minimization:** Pass only the fields required to complete the workflow step. Exclude unnecessary PII, payment details, or sensitive attachments.
- **Retention & training review:** Review the current retention window and model-training policy of every model and SaaS provider in the path. Prioritize providers and tiers whose terms state customer data is not used to train public models.
- **Least-privilege permissions:** Scoped API tokens or service accounts grant only the read/write permissions needed for the target records.
- **Audit logging:** Every automated read, draft, classification, and routing decision writes a structured record (timestamp, input record ID, model/version, output summary, escalation flag, reviewer ID).

#### Exit Criteria
- Written data-flow diagram listing every system touched, fields sent, retention term, and training opt-out status.
- No production credentials stored in plaintext documents, spreadsheets, or shared chat threads.
- Named internal owner assigned to credential rotation and vendor policy checks.

---

### Gate 3: Human-in-the-Loop Approval Contract

**Timing:** Week 2  
**Objective:** Establish clear boundaries between automated preparation and human sign-off before connecting live traffic.

#### Required Definitions
- **Auto-draft vs. auto-execute:** Explicitly separate safe preparation steps (extracting fields, summarizing history, drafting messages, flagging missing items) from irreversible external actions (sending client commitments, altering invoices, submitting claims, issuing quotes, changing account status).
- **Threshold rules:** Numerical or categorical rules deciding when a record proceeds to normal review versus immediate human escalation (for example: dollar value, confidence score, missing required document, unrecognized entity, policy exception, sentiment flag).
- **Source-linked outputs:** Every drafted message or recommendation shown to a reviewer must link directly to the source record, transcript, email, or document used to produce it.
- **Named reviewer and backup:** Primary owner and backup owner responsible for the review queue, plus response SLA during business hours and after-hours handling.
- **Override capture:** Human edits or rejections are logged with a brief reason code so rules improve from real operator feedback.

#### Exit Criteria
- Validated [`human-review-contract.yaml`](./schemas/human-review-contract.yaml) stored in version control or the team's operations wiki.
- Both primary and backup reviewers have walked through the review queue interface end to end.

---

### Gate 4: Edge-Case Stress Testing

**Timing:** Week 3 (pre-production staging or shadow mode)  
**Objective:** Expose brittle assumptions using messy real records rather than clean demo inputs.

#### Required Test Categories
1. **Missing or incomplete data:** Blank fields, missing attachments, cut-off voicemails, or half-filled forms.
2. **Ambiguous or conflicting inputs:** Two quotes on one account, duplicate contacts, changed dates, or contradictory instructions across email threads.
3. **Out-of-scope requests:** Inquiries outside service lines, unsupported file formats, or requests asking for pricing/legal exceptions.
4. **Adversarial / injection-like text:** Unstructured external emails or web forms containing instructions that contradict workflow rules.
5. **Upstream failure:** API timeout, rate limit, expired token, or malformed webhook payload.

#### Exit Criteria
- Stress-test batch executed across real historical edge cases with results recorded (pass, escalate safely, or fail).
- Every critical failure patched or routed to the manual escalation queue before live cutover.
- Upstream failures trigger an alert to the named owner rather than silently dropping records.

---

### Gate 5: Day-30 Uplift & Rollback Verification

**Timing:** Week 4 go-live through Day 30 review  
**Objective:** Prove measurable operational impact in production and verify the team can run or stop the workflow independently.

#### Required Verification
- **Baseline comparison:** Re-measure volume, manual touch time, cycle time, rework/error rate, and drop-off rate over live production records and place them side by side against the Gate 1 baseline.
- **Exception audit:** Review escalated records and human overrides to confirm the Gate 3 contract caught risky cases without overwhelming reviewers.
- **Rollback drill:** Verify the documented disable switch pauses automated steps and returns traffic cleanly to the manual workflow with zero lost records.
- **Runbook handoff:** Deliver concise operator documentation covering daily review steps, common error codes, alert routing, credential renewal dates, and rollback commands.

#### Exit Criteria
- Written Day-30 report showing live before/after numbers (including honest notes on what did *not* improve).
- Rollback switch tested once with a timed recovery note.
- Decision recorded: **keep & standardize**, **tune thresholds**, or **roll back**.

## 4. Versioning and Conformance

A workflow may state it conforms to **AI Deployment Standard v1.0** when it maintains completed artifacts for all five gates and re-verifies Gate 2 (provider terms) and Gate 5 (error/override sampling) at least quarterly or after any major model or upstream tool change.

## 5. Related References

- [AI Deployment Overview](https://www.aideploymentauthority.org/ai-deployment)
- [AI Workflow Go-Live Checklist](https://www.aideploymentauthority.org/briefings/ai-deployment-checklist)
- [Human-in-the-Loop AI Workflow Examples](https://www.aideploymentauthority.org/briefings/human-review-points-ai-workflows)
- [First Workflow Selection Rubric](https://www.aideploymentauthority.org/ai-readiness-matrix/first-workflow-selection-rubric)
