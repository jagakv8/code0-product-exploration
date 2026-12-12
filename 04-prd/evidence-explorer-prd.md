# Product Requirements Document (PRD)
## Evidence Explorer – Making AI Code Explanations Verifiable

**Product:** Code0 – Frigga Cloud Labs  
**Feature:** Evidence Explorer  
**Status:** Proposed  
**Version:** 1.0

## 1. Executive summary

AI-powered coding assistants can explain complex codebases, identify functions and describe execution flows. However, developers may struggle to determine whether these explanations are accurate. An explanation may reference an incorrect symbol, omit an important implementation detail or describe behaviour without showing supporting source code.

Evidence Explorer is a proposed feature that connects important AI-generated claims to verifiable repository evidence: source files, symbols, relevant line ranges and related tests where identifiable.

**Product vision:** Make important AI-generated code explanations easier to inspect, verify and trust.

## 2. Problem discovery

During four hands-on experiments with Code0 and FastAPI:
- Code0 reported `_get_oath_scopes`; source inspection confirmed the actual function is `_get_oauth_scopes` in `fastapi/dependencies/models.py`.
- The initial dependency injection explanation did not highlight `max_concurrency`; further inspection found related implementation in `fastapi/concurrency.py` and tests in `tests/test_dependency_concurrency.py`.
- The dependency override exploration connected implementation logic with relevant tests.

These are observations from one exploration, not evidence of how frequently the problems occur across Code0 users.

## 3. Goals and non-goals

### Goals
1. Help developers inspect evidence behind AI-generated technical explanations.
2. Reduce effort spent locating supporting source code.
3. Connect explanations with potentially relevant tests.
4. Make uncertainty and unsupported claims visible.
5. Improve the experience of exploring unfamiliar repositories.

### Non-goals
- Guarantee every AI-generated statement is correct.
- Automatically modify source code.
- Replace code review or testing.
- Perform formal verification of program behaviour.
- Replace existing IDE navigation.

## 4. Target users

### New developer
Needs to understand repository structure and find the implementation behind an explanation.

### Experienced developer
Needs to validate technical claims and inspect related implementation and tests quickly.

### Technical lead or reviewer
Needs to distinguish source-backed statements from assumptions when reviewing AI-assisted analysis.

## 5. User stories

| ID | User story | Priority |
|---|---|---|
| US-01 | As a developer, I want source references beside an AI explanation so I can inspect its claims. | Must have |
| US-02 | As a developer, I want to open the referenced code directly. | Must have |
| US-03 | As a developer, I want to see potentially related tests. | Must have |
| US-04 | As a developer, I want unsupported claims identified clearly. | Must have |
| US-05 | As a developer, I want evidence refreshed when repository files change. | Must have |
| US-06 | As a developer, I want to copy or export an explanation with its references. | Should have |
| US-07 | As a technical lead, I want to inspect evidence coverage. | Could have |

## 6. Proposed user experience

1. Developer asks Code0 a repository question.
2. Code0 generates an explanation.
3. Evidence Explorer identifies important technical claims.
4. The system searches accessible repository content for relevant source references.
5. It identifies related tests where possible.
6. The developer opens a claim to inspect its evidence.
7. The developer can mark evidence helpful, incorrect or insufficient.

### Example

**Question:** How does FastAPI resolve dependencies when an HTTP request arrives?

**Claim:** FastAPI resolves dependencies recursively before calling the endpoint.

Potential evidence:
- `fastapi/dependencies/utils.py` – `get_dependant()`
- `fastapi/dependencies/utils.py` – `solve_dependencies()`
- `fastapi/dependencies/models.py` – `Dependant`
- Related tests, where a meaningful match is found.

A related test should not be described as proof of correctness merely because it exists.

## 7. Functional requirements

### FR-01: Claim identification
Identify important technical claims such as function behaviour, class responsibilities, execution flow and dependency relationships.

### FR-02: Source evidence retrieval
For each claim, attempt to identify file path, symbol name, relevant line range and a supporting snippet.

### FR-03: Evidence navigation
Allow the user to open the referenced file and location in the editor.

### FR-04: Test association
Search for potentially relevant tests using symbols, references, imports and repository search. Label these as related tests, not proof.

### FR-05: Evidence status
Use understandable statuses:
- **Verified reference:** The referenced symbol or location was found in the current repository. This does not prove the whole claim.
- **Partial evidence:** Some supporting material was found, but it does not fully support the claim.
- **Unverified:** No suitable evidence was identified.
- **Stale reference:** The source changed or the location is no longer valid.

### FR-06: Repository freshness
Associate evidence with the repository version or file state against which it was generated. Recheck affected references when files change.

### FR-07: User feedback
Allow users to mark evidence helpful, incorrect or insufficient.

## 8. Non-functional requirements

| Requirement | Proposed expectation |
|---|---|
| Performance | Evidence should load without making normal explanation generation feel unresponsive. |
| Reliability | Broken or outdated references should not be presented as current verified references. |
| Usability | Evidence should be understandable without requiring retrieval-system knowledge. |
| Security | Repository content must follow existing workspace access and privacy controls. |
| Scalability | Support repositories of different sizes and structures. |
| Compatibility | Integrate with supported Code0 IDE workflows. |
| Transparency | Distinguish found evidence, inferred relationships and missing evidence. |

These are proposed requirements, not claims about Code0's existing architecture or performance.

## 9. User journey

**Current:** Ask question → Receive explanation → Manually search repository → Inspect implementation and tests → Decide whether to trust the explanation.

**Proposed:** Ask question → Receive explanation with evidence → Open source and related tests → Evaluate evidence → Use the explanation with better context.

## 10. Workflow diagram

```mermaid
flowchart TD
    A[Developer asks a code question] --> B[Code0 generates explanation]
    B --> C[Identify technical claims]
    C --> D[Search repository evidence]
    D --> E{Evidence found?}
    E -->|Yes| F[Attach source references]
    E -->|Partial| G[Mark partial evidence]
    E -->|No| H[Mark unverified]
    F --> I[Find related tests]
    G --> I
    H --> J[Display explanation and evidence status]
    I --> J
    J --> K[Developer inspects evidence]
    K --> L[Feedback: helpful, incorrect or insufficient]
```

## 11. Proposed wireframes

### Screen A – AI explanation

```text
--------------------------------------------------
Code0
--------------------------------------------------
Question:
How does FastAPI resolve dependencies?

Answer:
FastAPI builds a dependency graph and resolves
the dependencies before calling the endpoint.

Evidence Explorer

[1] Dependency discovery
    Status: Verified reference
    fastapi/dependencies/utils.py
    get_dependant()
    [Open source] [View details]

[2] Recursive resolution
    Status: Verified reference
    fastapi/dependencies/utils.py
    solve_dependencies()
    [Open source] [View details]

[3] Related tests
    tests/test_dependency_overrides.py
    [Open test]
--------------------------------------------------
```

### Screen B – Evidence detail

```text
--------------------------------------------------
Evidence detail
--------------------------------------------------
Claim:
Dependencies are resolved recursively.

Source:
fastapi/dependencies/utils.py

Symbol:
solve_dependencies()

Evidence status:
Verified reference

Why this source is relevant:
This function contains dependency-solving logic
referenced by the explanation.

Related tests:
tests/test_dependency_overrides.py

[Open source] [Open test]

Was this evidence useful?
[Helpful] [Incorrect] [Insufficient]
--------------------------------------------------
```

## 12. Technical considerations and dependencies

Potential components:
1. **Claim extraction:** Identify statements making technical claims about the repository.
2. **Repository retrieval:** Search indexed or accessible repository content.
3. **Evidence matching:** Associate claims with source locations and assess relevance.
4. **Test discovery:** Identify potentially related tests using symbols, imports and repository search.
5. **Evidence status service:** Maintain reference status and detect stale locations.
6. **IDE interface:** Display references, status and navigation actions.

Dependencies include repository access, explanation generation, IDE navigation, test search, repository change detection and existing workspace permissions.

**Key risk:** A source reference can exist without fully supporting a claim. Finding `solve_dependencies()` verifies that a symbol exists; it does not automatically prove every statement about its behaviour. Evidence matching must avoid overstating verification.

## 13. MVP and milestones

| Milestone | Scope | Deliverable |
|---|---|---|
| M1 | Claim references and source navigation | Open a source location from an explanation |
| M2 | Evidence status and stale-reference handling | Distinguish verified references, partial evidence, unverified and stale |
| M3 | Related test discovery | Show potentially relevant tests |
| M4 | User feedback | Collect evidence-quality feedback |

The first pilot should focus on source references and navigation before expanding to richer evidence assessment.

## 14. Success metrics

These are proposed pilot targets and should be validated against baseline measurements.

| Metric | Definition | Initial target |
|---|---|---:|
| Evidence coverage | Eligible technical claims with at least one relevant source reference | 80% |
| Reference validity | Displayed source references that open a valid location | 95% |
| Evidence interaction rate | Eligible explanations where users inspect at least one reference | 30% |
| Verification time | Time to locate supporting implementation | 20% reduction against baseline |
| Evidence usefulness | Submitted feedback marked helpful | 75% |

### Guardrail metrics
- Broken reference rate.
- Incorrectly verified claim rate from sampled human review.
- Additional response latency.
- User-reported misleading evidence.
- Repository access or privacy incidents.

## 15. Acceptance criteria

1. Generated explanations can display relevant source references.
2. Users can open references in the correct repository file and location.
3. Missing evidence is labelled unverified.
4. A claim is not labelled verified solely because a file exists.
5. Changed or deleted references can be detected and marked stale.
6. Potentially related tests can be inspected when identified.
7. Evidence navigation does not modify repository files.
8. Existing workspace permissions are respected.
9. Reference validity is distinguished from semantic correctness.
10. Pilot evaluation can measure reference validity, evidence coverage and verification time.

## 16. Risks and mitigations

| Risk | Impact | Mitigation |
|---|---|---|
| Incorrect source matching | Misleading explanations | Relevance checks and human-reviewed samples |
| Missing evidence | Users may assume answer is unreliable | Explain missing evidence and communicate uncertainty |
| Large repositories | Slow retrieval | Efficient search and caching where appropriate |
| Stale references | Wrong source location | Revalidate against current file state |
| Interface clutter | Poor developer experience | Compact inline references and expandable details |
| False confidence | Users over-trust AI | Separate reference verification from claim correctness |

## 17. Product prioritisation rationale

Evidence Explorer is recommended first because it addresses a limitation observed during hands-on exploration, supports multiple developer personas, has an incremental MVP and can be evaluated with measurable outcomes.

## 18. Open discovery questions

1. How frequently do users manually verify AI-generated explanations?
2. Which explanation types need evidence most: architecture, debugging, code generation or dependency analysis?
3. Do developers prefer inline references or a dedicated panel?
4. What evidence is sufficient for developers to consider an explanation useful?
5. How should uncertainty be communicated without overwhelming users?
6. Which repository sizes and languages should be supported in the first pilot?

## Final recommendation

Start with a focused MVP that attaches source references and enables direct navigation from an AI-generated explanation to the relevant code. Measure whether this reduces manual verification effort and whether developers find the references useful. If validated, expand Evidence Explorer to connect explanations, implementation details and tests.
