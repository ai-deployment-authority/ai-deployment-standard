# 30-Day AI Workflow Go-Live Checklist

Use this operator checklist to verify conformance with the [AI Deployment Standard v1.0](../STANDARD.md).

## Week 1 - Gate 1: Baseline Measurement
- [ ] Scored candidate workflows using [`first-workflow-selection-rubric.md`](../templates/first-workflow-selection-rubric.md) and selected **one** workflow.
- [ ] Pulled 15-25 real historical examples (or a full 7-day sample for high-volume queues).
- [ ] Recorded median manual touch time, end-to-end cycle time, rework/error rate, and drop-off rate.
- [ ] Agreed on one primary success metric and one quality guardrail metric in writing.
- [ ] Confirmed named business owner, primary reviewer, and backup reviewer.

## Week 1-2 - Gate 2: Tool & Data Boundary Check
- [ ] Confirmed all workflow accounts, API keys, prompts, and logs sit inside client-owned accounts.
- [ ] Mapped exact input fields sent to each provider and stripped unnecessary sensitive fields.
- [ ] Checked current retention period and model-training terms for every model and SaaS vendor in the path.
- [ ] Prioritized providers/plans whose terms confirm customer data is not used for public model training.
- [ ] Applied least-privilege API scopes and removed secrets from docs, spreadsheets, and chat messages.
- [ ] Verified structured audit logging is active for every automated step.

## Week 2 - Gate 3: Human-in-the-Loop Approval Contract
- [ ] Completed and committed [`human-review-contract.yaml`](../schemas/human-review-contract.yaml).
- [ ] Separated allowed automated steps (extract, classify, draft, route) from actions requiring human approval.
- [ ] Configured escalation rules for high-value records, missing fields, complaints, and duplicate/conflicting records.
- [ ] Verified every draft shown to reviewers links straight to the source record or document.
- [ ] Set business-hours SLA and after-hours queuing behavior.
- [ ] Enabled override reason-code logging (approved / edited / rejected).

## Week 3 - Gate 4: Edge-Case Stress Testing
- [ ] Tested missing/incomplete inputs (blank fields, missing files, partial transcripts).
- [ ] Tested ambiguous/conflicting inputs (duplicate contacts, revised dates, competing quotes).
- [ ] Tested out-of-scope requests and unsupported file types.
- [ ] Tested prompt-injection-style text embedded inside untrusted emails or web forms.
- [ ] Simulated upstream failures (timeout, expired token, rate limit, malformed payload).
- [ ] Verified failures trigger an immediate alert and never silently drop customer records.

## Week 4 / Day 30 - Gate 5: Verification & Rollback
- [ ] Ran the rollback switch once and confirmed clean return to the manual workflow with zero lost records.
- [ ] Measured live production volume, touch time, cycle time, error rate, and drop-off rate against Gate 1.
- [ ] Reviewed escalated cases and reviewer override reasons to confirm thresholds are calibrated.
- [ ] Delivered operator runbook (daily review guide, error handling, alert routing, credential renewal dates).
- [ ] Documented honest Day-30 decision: **Keep & Standardize** / **Tune Thresholds** / **Roll Back**.

## Related Resource

Full guide: [AI Workflow Go-Live Checklist](https://www.aideploymentauthority.org/briefings/ai-deployment-checklist)
