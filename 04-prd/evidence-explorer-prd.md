# Product Requirements Document (PRD)
## Evidence Explorer – Making AI Code Explanations Verifiable

**Product:** Code0 – Frigga Cloud Labs  
**Feature:** Evidence Explorer  
**Document Status:** Proposed  
**Version:** 2.0  
**Prepared by:** Jagadeesh K V  
**Product Stage:** Concept / MVP Proposal

---

# 1. Executive Summary

AI-powered coding assistants can help developers understand unfamiliar repositories, explain functions, identify dependencies and describe execution flows. However, developers may struggle to determine whether these explanations are accurate, complete and supported by the actual codebase.

An AI-generated explanation may reference an incorrect symbol, overlook an important implementation detail or describe behaviour without showing the source code that supports the explanation.

During my exploration of Code0 using the FastAPI repository, I identified two examples of this challenge:

- Code0 reported `_get_oath_scopes`, whereas source inspection confirmed the actual function is `_get_oauth_scopes` in `fastapi/dependencies/models.py`.
- An initial dependency-injection explanation did not highlight `max_concurrency`. Further repository inspection identified related implementation in `fastapi/concurrency.py` and tests in `tests/test_dependency_concurrency.py`.

These observations motivated Evidence Explorer.

Evidence Explorer is a proposed feature that connects important AI-generated technical claims to inspectable repository evidence, including source files, symbols, relevant line ranges and potentially related tests.

It also communicates uncertainty when supporting evidence is incomplete, unavailable or outdated.

**Product vision:** Make important AI-generated code explanations easier to inspect, verify and trust.

**Core value proposition:** Instead of asking developers to trust an AI-generated explanation, help them inspect the evidence behind it.

# 2. Problem Discovery and Research

## 2.1 Problem Statement

Developers working with unfamiliar or large codebases often need to understand how different components interact before making changes or debugging issues.

AI coding assistants can reduce the initial learning effort, but developers still need to manually verify important explanations.

This creates several problems:

1. Incorrect symbol or function references can send developers to the wrong location.
2. Important implementation details may be omitted from an explanation.
3. Developers must manually search for supporting source code.
4. Related tests may be difficult to identify.
5. Developers cannot always distinguish verified information from AI-generated assumptions.
6. Source references may become outdated when repository files change.

The central problem is not simply that AI explanations can be incorrect. It is that developers need a faster and clearer way to evaluate the evidence behind those explanations.

## 2.2 Findings from Hands-on Code0 Exploration

I explored Code0 using the public FastAPI GitHub repository and performed four practical experiments.

| Observation | What I found | Product implication |
|---|---|---|
| Incorrect symbol reference | Code0 reported `_get_oath_scopes`, while the actual function is `_get_oauth_scopes` in `fastapi/dependencies/models.py`. | Source references should be validated before being displayed as verified. |
| Missing implementation detail | The initial dependency-injection explanation did not highlight `max_concurrency`. Further inspection found related implementation and tests. | Evidence should help developers identify relevant details that an explanation may have missed. |
| Implementation and test relationship | Exploring dependency overrides connected implementation logic with relevant tests. | Linking implementation and tests can make explanations easier to evaluate. |
| Deeper request lifecycle exploration | Further investigation required following functions across multiple files. | Developers could benefit from evidence organised around execution flow and related components. |

These are observations from one hands-on exploration, not proof of how frequently these issues occur across all Code0 users.

## 2.3 Two Different Types of Explanation Problems

The exploration revealed two distinct problems that should not be treated as identical.

**Problem A – Reference accuracy**

Example: `_get_oath_scopes` versus `_get_oauth_scopes`.

The referenced symbol does not match the actual source code. This can be addressed through deterministic checks against repository files and symbols.

**Problem B – Explanation completeness**

Example: The initial explanation did not highlight `max_concurrency`.

The explanation may contain valid information but omit an important aspect of the implementation.

This requires broader evidence discovery and explanation-completeness assessment. A simple symbol-existence check cannot solve it.

**Product implication:** The MVP should prioritise deterministic source-reference validation. Completeness assessment should be developed as a separate, more advanced capability.

# 3. Product Goals and Non-goals

## 3.1 Goals

1. Help developers inspect evidence behind AI-generated technical explanations.
2. Reduce the effort required to locate supporting source code.
3. Connect explanations with potentially relevant tests.
4. Make unsupported, incomplete and outdated references visible.
5. Improve the experience of exploring unfamiliar repositories.
6. Establish a measurable approach to evaluating evidence quality.

## 3.2 Non-goals

The initial version will not:

- Guarantee that every AI-generated statement is correct.
- Automatically modify or refactor source code.
- Replace code reviews, debugging or software testing.
- Perform formal verification of program behaviour.
- Guarantee that a related test proves an explanation is correct.
- Replace existing IDE navigation.
- Provide autonomous code changes based on unverified evidence.

# 4. Target Users and Personas

The following personas are illustrative target-user profiles. They are not based on completed user interviews.

## Persona 1 – Maya, Junior Developer

**Role:** Junior Software Developer

**Goal:** Understand an unfamiliar repository and identify where important functionality is implemented.

**Pain points:**
- Finds it difficult to navigate large repositories.
- May not understand how different files and functions connect.
- Spends time searching for symbols mentioned in AI explanations.
- Needs confidence before making changes.

**How Evidence Explorer helps:**

Provides direct source references, relevant symbols and related tests alongside explanations.

## Persona 2 – Arjun, Backend Engineer

**Role:** Backend Software Engineer

**Goal:** Understand existing implementation behaviour and investigate technical issues efficiently.

**Pain points:**
- Needs to validate AI-generated explanations before using them.
- Must follow execution across multiple files.
- Wants to identify implementation details that may have been overlooked.
- Manually searches for relevant tests.

**How Evidence Explorer helps:**

Connects technical claims with implementation references and potentially related tests, reducing manual verification effort.

## Persona 3 – Priya, Technical Lead

**Role:** Technical Lead / Code Reviewer

**Goal:** Evaluate technical explanations and ensure developers are working with accurate repository information.

**Pain points:**
- Needs to identify unsupported technical claims.
- Cannot assume that an AI-generated explanation is complete.
- Wants developers to understand the evidence behind important decisions.
- Needs better visibility into explanation quality.

**How Evidence Explorer helps:**

Provides claim-level evidence statuses, source references and a clearer distinction between verified references and unverified explanations.

# 5. User Stories and Acceptance Criteria

| ID | User story | Priority |
|---|---|---|
| US-01 | As a developer, I want source references beside an AI explanation so I can inspect its claims. | Must have |
| US-02 | As a developer, I want to open the referenced code directly in the editor. | Must have |
| US-03 | As a developer, I want to see potentially related tests so I can understand how behaviour is tested. | Must have |
| US-04 | As a developer, I want unsupported claims identified clearly. | Must have |
| US-05 | As a developer, I want evidence refreshed when repository files change. | Must have |
| US-06 | As a developer, I want to copy or export an explanation with its references. | Should have |
| US-07 | As a technical lead, I want to inspect evidence coverage and quality. | Could have |

## Acceptance Criteria by User Story

**US-01 – Source references**
- Important technical claims should display relevant source references when available.
- Each reference should include a file path and symbol or location.
- Claims without suitable evidence should not receive a verified-reference status.

**US-02 – Direct navigation**
- Selecting a reference should open the correct repository file.
- The editor should navigate to the relevant line or symbol when available.
- If the location no longer exists, the reference should be identified as stale.

**US-03 – Related tests**
- The feature should identify potentially related tests using repository search and available code relationships.
- Tests should be labelled as related tests rather than proof of correctness.
- Users should be able to open the test file.

**US-04 – Unsupported claims**
- Claims without suitable supporting evidence should be labelled Unverified.
- Partial evidence should be distinguished from complete source references.
- The interface should communicate why a claim could not be verified.

**US-05 – Repository freshness**
- Evidence should be associated with the repository state against which it was generated.
- Changed or deleted source locations should be rechecked.
- A stale reference should not continue to appear as a current verified reference.

**US-06 – Copy and export**
- Users should be able to copy or export an explanation with its evidence references.
- The exported information should preserve source paths and evidence statuses.

**US-07 – Evidence coverage**
- A technical lead should be able to inspect the proportion of eligible claims with supporting references.
- The feature should distinguish reference availability from actual claim correctness.

# 6. Proposed User Experience

## 6.1 Main Workflow

1. The developer asks Code0 a question about the repository.
2. Code0 generates an explanation.
3. Evidence Explorer identifies important technical claims.
4. The system searches accessible repository content for supporting source references.
5. It checks whether referenced symbols and locations exist.
6. It identifies potentially related tests where possible.
7. The explanation is displayed with evidence statuses.
8. The developer opens the source or test to inspect the evidence.
9. The developer can mark the evidence as helpful, incorrect or insufficient.

## 6.2 Example User Scenario

**Developer question:**

"How does FastAPI resolve dependencies when an HTTP request arrives?"

**Example AI-generated claim:**

"FastAPI builds a dependency graph and resolves dependencies before calling the endpoint."

**Potential evidence displayed:**

| Source | Relevant symbol | Purpose |
|---|---|---|
| `fastapi/dependencies/utils.py` | `get_dependant()` | Dependency discovery |
| `fastapi/dependencies/utils.py` | `solve_dependencies()` | Dependency resolution |
| `fastapi/dependencies/models.py` | `Dependant` | Dependency representation |
| Relevant dependency tests | Test functions | Potentially related behaviour checks |

The feature should explain why each source is relevant.

A related test should not be described as proof of correctness merely because it exists.

## 6.3 Evidence Detail Interaction

When the developer selects a claim, the feature should display:

- Original AI-generated claim.
- Evidence status.
- Source file and relevant symbol.
- Supporting code snippet, where available.
- Why the source is considered relevant.
- Related tests, if identified.
- Repository version or freshness information.
- User feedback controls.

# 7. Evidence Verification Model

This is a key part of Evidence Explorer.

A source reference existing does not automatically mean that an entire AI-generated claim is correct.

The feature should use different levels of verification.

## Layer 1 – Deterministic Reference Validation

**Purpose:** Confirm that a referenced source location actually exists.

Possible checks:
- Does the file exist?
- Does the referenced symbol exist?
- Is the line range valid?
- Does the reference belong to the current repository state?
- Has the source file changed since the explanation was generated?

Example:

If the AI references `_get_oath_scopes`, but the repository contains `_get_oauth_scopes`, the reference should fail validation.

This layer should be the first MVP priority because its checks can be performed deterministically.

## Layer 2 – Evidence Relevance Assessment

**Purpose:** Evaluate whether the retrieved source is relevant to the claim.

Possible checks:
- Does the source contain relevant implementation logic?
- Is the referenced function connected to the behaviour being described?
- Does the evidence support the complete claim or only part of it?

AI-assisted relevance assessment may help here, but the result should not be presented as formal proof.

## Layer 3 – Explanation Completeness Assessment

**Purpose:** Identify potentially important implementation details that may have been omitted.

Possible checks:
- Are important related functions missing?
- Are relevant configuration parameters overlooked?
- Are important branches or conditions not discussed?
- Are related tests or dependencies worth inspecting?

The `max_concurrency` observation from my FastAPI exploration illustrates this type of problem.

This layer is more complex and should be considered for a later release.

## Evidence Status Definitions

| Status | Meaning |
|---|---|
| Verified reference | The referenced symbol or location was found in the current repository. This does not prove the complete claim. |
| Partial evidence | Some relevant supporting material was found, but it does not fully support the claim. |
| Unverified | No suitable supporting evidence was identified. |
| Stale reference | The referenced source location has changed or is no longer valid. |

**Important product principle:** Evidence Explorer must never imply that finding a source file or symbol automatically proves the complete AI-generated explanation.

# 8. Functional Requirements

## FR-01 – Claim Identification

Identify important technical claims such as:
- Function behaviour.
- Class responsibilities.
- Execution flow.
- Dependency relationships.
- Configuration behaviour.

## FR-02 – Source Evidence Retrieval

For each eligible claim, attempt to identify:
- File path.
- Symbol name.
- Relevant line range.
- Supporting code snippet.
- Repository version or file state.

## FR-03 – Evidence Navigation

Allow the developer to open the referenced file and location directly in the editor.

## FR-04 – Test Association

Search for potentially relevant tests using:
- Symbols.
- Function and class references.
- Imports.
- Repository search.
- Available implementation relationships.

Display these as potentially related tests, not proof of correctness.

## FR-05 – Evidence Status

Display one of the defined evidence statuses:

- Verified reference.
- Partial evidence.
- Unverified.
- Stale reference.

## FR-06 – Repository Freshness

Associate evidence with the repository version or file state against which it was generated.

Revalidate affected references when relevant repository files change.

## FR-07 – User Feedback

Allow developers to mark evidence as:
- Helpful.
- Incorrect.
- Insufficient.

Feedback should help identify areas where source matching and evidence presentation need improvement.

## FR-08 – Evidence Export

Allow users to copy or export explanations with:
- Original claims.
- Source references.
- Evidence statuses.
- Related tests.
- Known limitations.

# 9. Non-functional Requirements

The following are proposed initial engineering targets. They are hypotheses for MVP planning and should be validated through technical testing.

| Requirement | Proposed target |
|---|---|
| Reference validity | At least 95% of displayed verified references should open a valid source location. |
| Evidence processing overhead | Target a median additional processing time of no more than 2 seconds for a typical repository query, excluding unusually large repository indexing operations. |
| Reliability | A known deleted or invalid source location must not remain labelled as a current verified reference after revalidation. |
| Usability | Developers should be able to open a displayed source reference in one interaction. |
| Security | Repository content must follow existing workspace access and privacy controls. |
| Scalability | The system should support repositories of different sizes through appropriate search and indexing strategies. |
| Compatibility | The feature should integrate with supported Code0 IDE workflows. |
| Transparency | The interface must distinguish deterministic reference checks from AI-assisted relevance assessments. |

These are proposed targets, not claims about Code0's current performance or architecture.

# 10. User Journey

## Current Experience

1. Developer asks a question.
2. AI generates an explanation.
3. Developer manually searches the repository.
4. Developer locates the implementation.
5. Developer searches for related tests.
6. Developer decides whether the explanation is reliable.

**Problem:** The developer performs much of the evidence discovery and verification manually.

## Proposed Experience

1. Developer asks a question.
2. Code0 generates an explanation.
3. Evidence Explorer identifies technical claims.
4. Relevant source references are attached.
5. Potentially related tests are displayed.
6. Evidence status communicates confidence and limitations.
7. Developer opens the source and evaluates the explanation.

**Expected value:** Less manual source searching and clearer visibility into the evidence behind AI-generated explanations.

# 11. Workflow Diagram

```mermaid
flowchart TD
    A[Developer asks a code question] --> B[Code0 generates explanation]
    B --> C[Identify important technical claims]
    C --> D[Search repository evidence]
    D --> E[Validate source references]
    E --> F{Reference valid?}
    F -->|Yes| G[Attach source reference]
    F -->|No| H[Mark unverified or stale]
    G --> I[Assess evidence relevance]
    I --> J[Find potentially related tests]
    H --> J
    J --> K[Display explanation and evidence status]
    K --> L[Developer inspects source and tests]
    L --> M[Feedback: helpful, incorrect or insufficient]
```

# 12. Proposed Interface Wireframes

These are conceptual wireframes, not screenshots of an existing Code0 feature.

## Screen A – AI Explanation with Evidence Explorer

```text
--------------------------------------------------
Code0
--------------------------------------------------

Question:
How does FastAPI resolve dependencies?

AI Explanation:

FastAPI builds a dependency graph and resolves
dependencies before calling the endpoint.

--------------------------------------------------
EVIDENCE EXPLORER
--------------------------------------------------

[1] Dependency discovery

Status: VERIFIED REFERENCE

File:
fastapi/dependencies/utils.py

Symbol:
get_dependant()

[Open source]  [View details]

--------------------------------------------------

[2] Dependency resolution

Status: VERIFIED REFERENCE

File:
fastapi/dependencies/utils.py

Symbol:
solve_dependencies()

[Open source]  [View details]

--------------------------------------------------

[3] Related tests

File:
tests/test_dependency_overrides.py

Status: RELATED TEST

[Open test]

--------------------------------------------------

[Give feedback]
[Helpful] [Incorrect] [Insufficient]
--------------------------------------------------
```

## Screen B – Evidence Detail Panel

```text
--------------------------------------------------
EVIDENCE DETAIL
--------------------------------------------------

Claim:
Dependencies are resolved recursively.

Evidence status:
VERIFIED REFERENCE

Source:
fastapi/dependencies/utils.py

Symbol:
solve_dependencies()

Why this source is relevant:

This function contains dependency-solving logic
referenced by the explanation.

Repository state:
Current indexed repository version

Related tests:
tests/test_dependency_overrides.py

[Open source]  [Open test]

--------------------------------------------------

Was this evidence useful?

[Helpful] [Incorrect] [Insufficient]

--------------------------------------------------
```

## Screen C – Unverified Claim

```text
--------------------------------------------------
EVIDENCE DETAIL
--------------------------------------------------

Claim:
The function uses a particular concurrency limit.

Evidence status:
UNVERIFIED

Reason:
No suitable supporting source reference was
identified for this claim.

Suggested next step:
Search related implementation and configuration
before relying on this explanation.

[Search repository] [Give feedback]

--------------------------------------------------
```

# 13. Technical Considerations and Dependencies

## 13.1 Potential Components

**1. Claim Extraction**

Identifies important technical claims in an AI-generated explanation.

**2. Repository Retrieval**

Searches accessible repository content to find relevant source files, symbols and code snippets.

**3. Evidence Matching**

Associates claims with potential source locations and evaluates relevance.

**4. Deterministic Reference Validator**

Checks whether files, symbols and line ranges exist in the current repository state.

**5. Test Discovery**

Identifies potentially related tests using symbols, imports and repository search.

**6. Evidence Status Service**

Maintains evidence statuses and detects stale references.

**7. IDE Interface**

Displays references, evidence status and navigation actions within the developer workflow.

## 13.2 Deterministic Checks vs AI-assisted Checks

| Capability | Preferred approach | Reason |
|---|---|---|
| File existence | Deterministic | Can be checked directly against the repository. |
| Symbol existence | Deterministic where language tooling permits | Reduces incorrect symbol references. |
| Line-range validity | Deterministic | Can be checked against the current file. |
| Evidence relevance | AI-assisted with supporting context | Requires understanding the relationship between a claim and source code. |
| Explanation completeness | AI-assisted and human review | Requires identifying potentially omitted implementation details. |
| Test association | Repository search and code relationships, with relevance assessment | A matching test is not necessarily proof of a claim. |

## 13.3 Dependencies

The feature may depend on:

- Repository access and indexing.
- Code0 explanation generation.
- Source navigation in the IDE.
- Repository search capabilities.
- Language-aware symbol resolution where available.
- Test discovery.
- Repository change detection.
- Existing workspace permissions and privacy controls.

## 13.4 Key Technical Risk

A source reference can exist without fully supporting a claim.

For example, finding `solve_dependencies()` confirms that the symbol exists. It does not automatically prove every statement made about its behaviour.

Therefore, reference validation and semantic correctness must remain separate concepts.

# 14. MVP Scope and Release Roadmap

The proposed roadmap is organised into four milestones over approximately eight weeks. Actual delivery time would depend on engineering capacity, existing Code0 architecture and technical feasibility.

| Milestone | Timeline | Scope | Expected deliverable |
|---|---|---|---|
| M1 – Source References | Weeks 1–2 | Identify important claims and attach source references. | Developers can open referenced source locations. |
| M2 – Reference Validation | Weeks 3–4 | Validate files, symbols and line ranges; introduce evidence statuses. | Invalid references are not presented as verified. |
| M3 – Test Association | Weeks 5–6 | Identify and display potentially related tests. | Developers can inspect implementation and related tests. |
| M4 – Feedback and Pilot | Weeks 7–8 | Add feedback controls and evaluate pilot metrics. | Initial evidence-quality feedback and pilot results. |

## 14.1 V1 Scope

The first version should focus on:

- Important claim identification.
- Source file and symbol references.
- Deterministic reference validation.
- Direct source navigation.
- Basic evidence statuses.
- Initial stale-reference detection.

## 14.2 Not Included in V1

To keep the MVP focused, the following should be excluded:

- Guaranteeing semantic correctness of complete explanations.
- Formal verification of program behaviour.
- Automatic code fixes.
- Full runtime execution tracing.
- Advanced autonomous agent orchestration.
- Comprehensive support for every programming language.
- Complex explanation-completeness analysis.

These capabilities may be considered after the initial product value is validated.

# 15. Success Metrics

The following are proposed pilot targets, not measured results. They should be evaluated against baseline measurements.

| Metric | Definition | Initial target |
|---|---|---:|
| Evidence coverage | Eligible technical claims with at least one relevant source reference | 80% |
| Reference validity | Displayed verified references that open a valid location | 95% |
| Evidence interaction rate | Eligible explanations where users inspect at least one reference | 30% |
| Verification time | Time taken to locate supporting implementation compared with baseline | 20% reduction |
| Evidence usefulness | Submitted feedback marked helpful | 75% |

## 15.1 Guardrail Metrics

The team should also monitor:

- Broken reference rate.
- Incorrectly verified claim rate based on sampled human review.
- Additional response latency.
- User-reported misleading evidence.
- Repository access or privacy incidents.

A high evidence coverage rate should not be treated as success if the references are inaccurate or misleading.

# 16. Risks and Mitigations

| Risk | Potential impact | Mitigation |
|---|---|---|
| Incorrect source matching | Developers may trust misleading explanations. | Use deterministic reference validation and relevance checks. |
| Missing evidence | Developers may not know whether an explanation is incomplete. | Display clear Unverified or Partial evidence statuses. |
| Large repositories | Evidence retrieval may become slow. | Use efficient indexing, search and caching where appropriate. |
| Stale references | Developers may open incorrect or outdated locations. | Revalidate references against the current repository state. |
| Interface clutter | Evidence information may interrupt the coding workflow. | Use compact inline references and expandable details. |
| False confidence | Users may assume that a verified reference proves an entire claim. | Clearly distinguish reference validity from semantic correctness. |
| Language limitations | Symbol detection may be less reliable in some languages. | Communicate supported-language limitations and expand incrementally. |

# 17. Product Differentiation and Competitive Positioning

Evidence Explorer should not be positioned simply as another feature that displays source links.

AI coding tools and developer environments already provide different ways to search code, understand repositories and access contextual information.

Code0 also has existing repository-understanding capabilities. Therefore, the proposed feature should build on the existing experience rather than duplicate repository exploration.

## 17.1 Proposed Differentiation

The proposed differentiating capabilities are:

1. **Claim-level evidence status:** Show whether an individual technical claim has a verified reference, partial evidence, no evidence or a stale reference.
2. **Deterministic reference validation:** Check whether referenced files, symbols and locations actually exist.
3. **Test-linked evidence:** Show potentially related tests alongside implementation references.
4. **Stale-reference detection:** Recheck references when repository content changes.
5. **Evidence transparency:** Explain why a source is relevant and what remains unverified.

## 17.2 Positioning Against Existing Developer Tools

| Capability | Existing developer-tool experience | Proposed Evidence Explorer contribution |
|---|---|---|
| Repository understanding | Helps developers explore code and repository structure. | Adds claim-level evidence to generated explanations. |
| Code search | Helps locate files, functions and symbols. | Connects search results to specific AI-generated claims. |
| Source references | Can provide file or code references. | Adds explicit reference-validity statuses and stale-reference handling. |
| Test discovery | Developers can search for relevant tests. | Associates potentially related tests with individual claims. |
| AI explanation | Explains code and relationships. | Makes supporting evidence and uncertainty easier to inspect. |

This is a proposed positioning framework, not a verified feature-by-feature competitor audit. The exact capabilities of individual products should be validated through hands-on testing before making claims that a competitor does not support a feature.

# 18. Future Opportunity – Evidence for AI Coding Agents

As AI coding agents become more involved in understanding repositories and making code changes, they also need reliable context about the source code they are using.

A future extension of Evidence Explorer could provide a structured, machine-readable evidence package.

Possible information:

- Repository identifier.
- Commit or repository version.
- Original technical claim.
- Source file paths.
- Referenced symbols and line ranges.
- Evidence status.
- Related tests.
- Known limitations.

**Example future use case:**

An AI coding agent is asked to modify dependency resolution logic. Before making a change, it receives a structured evidence package containing the relevant implementation, related tests and any unverified assumptions.

This could help agents use more transparent repository context.

This is a future opportunity, not part of the initial MVP.

# 19. Product Prioritisation Rationale

Evidence Explorer is recommended as the first feature to develop because:

1. It addresses a concrete issue observed during hands-on Code0 exploration.
2. It provides value to junior developers, experienced engineers and technical leads.
3. It can be introduced incrementally without requiring a complete redesign of the existing product.
4. Its first milestone can focus on deterministic source-reference validation.
5. Its value can be measured through reference validity, evidence interaction and verification time.
6. It creates a foundation for more advanced capabilities such as explanation-completeness assessment and agent-facing evidence.

The recommended approach is to validate source-reference accuracy first, then expand into richer evidence relationships.

# 20. Open Discovery Questions

The following questions should be investigated through developer interviews, usability testing and an initial pilot.

1. How frequently do developers manually verify AI-generated code explanations?
2. Which explanation types need evidence most: architecture, debugging, code generation or dependency analysis?
3. Do developers prefer inline references or a dedicated evidence panel?
4. What level of evidence is sufficient for developers to consider an explanation useful?
5. How should uncertainty be communicated without overwhelming developers?
6. How frequently do repository changes make previously generated references stale?
7. Which programming languages and repository sizes should be supported in the first pilot?
8. Would developers use an evidence export when working with AI coding agents?

# 21. Final Recommendation

I recommend starting with a focused MVP of Evidence Explorer that attaches source references to important AI-generated technical claims and validates whether those references exist in the current repository.

The initial release should prioritise:

- Accurate file and symbol references.
- Direct source navigation.
- Clear evidence statuses.
- Basic stale-reference detection.
- Potentially related test discovery.

The FastAPI exploration demonstrated why this matters: an incorrect symbol reference can misdirect a developer, while an omitted implementation detail can require additional investigation.

The product should address these as separate challenges. Deterministic reference validation can improve reference accuracy, while deeper evidence and completeness assessment can be introduced incrementally.

The success of the MVP should be evaluated by whether developers can find supporting implementation more quickly and whether they consider the evidence useful and reliable.

**Final product principle: Do not just explain the code. Show developers where the explanation comes from, what supports it and what remains uncertain.**
