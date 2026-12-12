# Code0 – Product Improvement Opportunities

**Scoring:** Impact and feasibility are rated from 1 (low) to 5 (high). Priority score = Impact × Feasibility. These are initial product hypotheses based on four hands-on experiments, not measured customer data.

| # | Opportunity | User problem | Impact | Feasibility | Score |
|---:|---|---|---:|---:|---:|
| 1 | Evidence-linked answers | Developers cannot easily verify every generated claim. | 5 | 4 | 20 |
| 2 | Interactive dependency graph | Text explanations make complex dependency relationships difficult to visualise. | 5 | 3 | 15 |
| 3 | Request lifecycle visualiser | Developers struggle to follow execution across multiple files. | 5 | 3 | 15 |
| 4 | Test-to-code mapping | Users must manually discover which tests validate an explanation. | 4 | 4 | 16 |
| 5 | Repository onboarding mode | New developers need a structured introduction to unfamiliar repositories. | 5 | 4 | 20 |
| 6 | Confidence and uncertainty indicators | Users need to distinguish source-backed facts from inferred explanations. | 5 | 3 | 15 |
| 7 | Provider connection diagnostics | Authentication failures interrupt first use. | 4 | 4 | 16 |
| 8 | Repository indexing status clarity | Users need to understand whether the repository is indexed and what capabilities are available. | 4 | 4 | 16 |
| 9 | Follow-up exploration suggestions | Developers may not know which file or concept to investigate next. | 3 | 5 | 15 |
| 10 | Advanced concept coverage | Important implementation details, such as concurrency controls, can be missed. | 4 | 3 | 12 |

## Prioritisation rationale

The strongest initial opportunities by impact × feasibility are Evidence-linked answers and Repository onboarding (20 each), followed by Test-to-code mapping, Provider diagnostics and Indexing status clarity (16 each).

## Recommended first three proposals

1. **Evidence Explorer:** Connect important AI-generated claims to source code and relevant tests.
2. **Interactive Code Flow:** Visualise request lifecycles and dependency relationships.
3. **Smart Repository Onboarding:** Guide new developers through repository structure, important files and suggested exploration tasks.

## Evidence and limitations

The evidence for these opportunities comes from personal exploration:
- An incorrect function name was identified and corrected through source inspection.
- An implementation detail (`max_concurrency`) was found through further inspection after it was absent from the initial explanation.
- The first experiment was interrupted by provider authentication, which was resolved after sign-in.
- The UI appeared to show a not-indexed state while agent inspection was possible; the exact meaning was not established.

These observations should be treated as exploratory signals, not proof of a widespread product problem. Customer interviews, telemetry and usability testing would be needed to validate prevalence and impact.
