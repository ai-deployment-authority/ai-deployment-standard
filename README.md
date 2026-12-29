# AI Deployment Standard (v1.0)

An open, vendor-neutral 5-gate operational standard for deploying one live AI workflow in 30 days with human approval and Day-30 verification.

Maintained by [AI Deployment Authority](https://www.aideploymentauthority.org) (founded by [Troy Assoignon](https://troyassoignon.com/about)) for operator-led service and B2B teams across the United States and Canada.

## Why This Standard Exists

Most "AI deployment" guidance falls into two extremes: abstract regulatory policy papers or vendor hype demos. Neither helps an operator move a single quoting, intake, triage, or onboarding workflow into production safely.

The AI Deployment Standard (v1.0) is a practical engineering and operations contract. It covers the five gates required before a team puts an AI-assisted workflow in front of live customer records and measures whether it actually paid off on Day 30.

## The 5 Production Gates

| Gate | Window | Purpose | Exit Artifact |
| :--- | :--- | :--- | :--- |
| **Gate 1: Baseline Measurement** | Week 1 | Quantify current cycle time, rework, drop-off, and unit cost before selecting tools. | Signed Week-1 baseline snapshot |
| **Gate 2: Tool & Data Boundary Check** | Week 1-2 | Keep execution inside existing team accounts; verify provider retention and model-training terms. | Data & access boundary sheet |
| **Gate 3: Human-in-the-Loop Approval Contract** | Week 2 | Specify what drafts automatically, what stops for review, and who owns exceptions. | Completed `human-review-contract.yaml` |
| **Gate 4: Edge-Case Stress Testing** | Week 3 | Test messy historical records, missing fields, and conflicting inputs before go-live. | Stress-test failure log & threshold updates |
| **Gate 5: Day-30 Uplift & Rollback Verification** | Week 4 / Day 30 | Measure live output against Week 1 and document an instant rollback path. | Day-30 verification report & owner handoff |

Read the full specification in [`STANDARD.md`](./STANDARD.md).

## Repository Structure

```text
ai-deployment-standard/
  README.md                                    Overview, adoption guide, and citation
  STANDARD.md                                  Full 5-gate specification (v1.0)
  LICENSE                                      MIT License
  schemas/
    human-review-contract.yaml                 Drop-in YAML contract for review gates & rollback
  templates/
    first-workflow-selection-rubric.md         Scored 0-5 rubric for picking the first workflow
  checklists/
    go-live-checklist.md                       Week 1 to Day 30 operator sign-off checklist
  benchmarks/
    ai-search-visibility-2026-12.json          10-site AI Search Visibility benchmark (Dec 2026)
```

## Quick-Start Adoption (30 Days)

1. Score candidate workflows with [`templates/first-workflow-selection-rubric.md`](./templates/first-workflow-selection-rubric.md) and select exactly **one** workflow.
2. Copy [`schemas/human-review-contract.yaml`](./schemas/human-review-contract.yaml) into your operational repo and fill in every owner, threshold, and rollback field.
3. Run your Week-1 through Day-30 implementation against [`STANDARD.md`](./STANDARD.md).
4. Track every sign-off in [`checklists/go-live-checklist.md`](./checklists/go-live-checklist.md).

## Related Guides & Tools

- [What is AI Deployment?](https://www.aideploymentauthority.org/ai-deployment)
- [Free AI Readiness Assessment](https://www.aideploymentauthority.org/ai-readiness-assessment)
- [Free AI Search Visibility Audit](https://www.aideploymentauthority.org/ai-visibility-audit)
- [10-Site AI Search Visibility Benchmark](https://www.aideploymentauthority.org/briefings/ai-search-visibility-benchmark)
- [AI Workflow Library](https://www.aideploymentauthority.org/workflow-library)
- [Book a 20-Minute Workflow Audit](https://www.aideploymentauthority.org/strategy-session)

## Citation

If you reference or adapt this standard in internal playbooks, articles, or tooling:

> AI Deployment Authority (2026). *AI Deployment Standard v1.0: Five Operational Gates for Deploying One Live AI Workflow in 30 Days*. https://github.com/ai-deployment-authority/ai-deployment-standard

## License

Released under the [MIT License](./LICENSE). Copyright (c) 2026 AI Deployment Authority.
