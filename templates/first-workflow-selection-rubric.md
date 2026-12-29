# First Workflow Selection Rubric

Use this scored rubric before starting a 30-day AI deployment sprint to pick **one** workflow worth building first.

Score each dimension from **0** (poor fit) to **5** (ideal first workflow).

| Dimension | 0-1 (Weak Fit) | 2-3 (Moderate Fit) | 4-5 (Strong Fit) | Score (0-5) |
| :--- | :--- | :--- | :--- | :---: |
| **1. Weekly Volume** | Rare (fewer than 5/week) | Occasional (10-30/week) | Repetitive daily queue (40+/week) | ___ |
| **2. Manual Touch Time** | Under 2 min per item | 3-10 min per item | 10+ min of copying, checking, or drafting per item | ___ |
| **3. Data & Input Quality** | Locked in verbal memory or unstructured paper | Mixed PDFs, emails, and partial CRM entries | Digital records inside existing tools with consistent fields | ___ |
| **4. Human-Review Tolerance** | Must execute instantly with zero human review | Fast review possible for edge cases | Team can naturally approve drafts in seconds before send | ___ |
| **5. Measurable Business Impact** | Hard to link to revenue, cost, or SLA | Modest time savings / capacity freed | Direct drop-off recovery, faster quotes, or clear avoidable cost | ___ |
| **6. Clear Single Owner** | Split across departments with no sponsor | Shared queue with informal ownership | One named operator owns daily execution and exceptions | ___ |

**Total Score:** `___ / 30`

## Decision Thresholds

- **24-30 (Deploy First):** Strong candidate for a fixed-scope 30-day sprint. Proceed to Gate 1 baseline sampling.
- **16-23 (Tighten Scope or Fix Inputs First):** Do not automate end-to-end yet. Narrow to one repeatable sub-step (for example: extraction or triage only) or standardize missing fields first.
- **0-15 (Reject for Now):** Poor ROI or high failure risk. Choose a higher-volume, better-structured workflow or fix the underlying manual SOP first.

## Disqualifying Red Flags

Do not select a workflow for your first deployment if any of the following are true:

- Nobody can supply 15-25 real historical examples from the past 90 days.
- The process changes weekly or depends on undocumented exceptions held by one person.
- An error creates irreversible legal, financial, or safety harm with no human review step permitted.
- The primary bottleneck is lead generation or pricing strategy rather than operational execution.

## Related Resource

Interactive web version: [First Workflow Selection Rubric](https://www.aideploymentauthority.org/ai-readiness-matrix/first-workflow-selection-rubric)
