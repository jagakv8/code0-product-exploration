# Code0 – Three Product Feature Proposals

**Product:** Code0 (CodeZero) – Frigga Cloud Labs  
**Exploration repository:** [FastAPI](https://github.com/fastapi/fastapi)

## 1. Proposal: Evidence Explorer

**Priority:** High  
**Recommendation:** First feature to investigate

### Problem

Code0 already provides repository context, code relationships, feature mapping and AI-assisted exploration. However, developers also need a way to assess whether individual statements in an AI-generated explanation are adequately supported by the current source code.

During my FastAPI exploration, Code0 returned the symbol `_get_oath_scopes` in an explanation. I independently searched the repository and found the actual function name to be `_get_oauth_scopes`.

I also noticed that an initial explanation omitted the `max_concurrency` detail from its discussion of dependency concurrency.

These observations demonstrate two different problems:

- **Reference validity:** An explanation can contain an incorrect file or symbol reference.
- **Explanation completeness:** An explanation can omit an important implementation detail even when its cited references are valid.

A reference existing does not prove that the associated claim is correct.

### Target users

- New developers exploring unfamiliar repositories.
- Experienced developers investigating complex implementations.
- Technical leads reviewing AI-generated technical explanations.
- AI coding agents that need structured, grounded repository context.

### Proposed solution

Introduce Evidence Explorer as a verification layer that works alongside Code0's existing repository context and AI-assisted exploration capabilities.

It would:

1. Identify important claims in an AI-generated explanation.
2. Associate claims with relevant source files, functions and line ranges.
3. Check whether the referenced files and symbols exist.
4. Discover potentially relevant tests.
5. Identify references that have become stale after repository changes.
6. Display an evidence status for each claim.

**Proposed evidence statuses:**

| Status | Meaning |
|---|---|
| Verified reference | The referenced file, symbol or line range exists in the selected repository version. |
| Partial evidence | Some supporting source is available, but it does not fully support the claim. |
| Unverified | Sufficient supporting references have not been found. |
| Stale | The reference no longer matches the current repository version. |

These statuses describe reference and evidence coverage, not guaranteed semantic correctness.

### Example workflow

1. A developer asks Code0 how FastAPI resolves dependencies.
2. Code0 generates an explanation.
3. Evidence Explorer identifies important technical claims.
4. It locates the relevant implementation files and symbols.
5. It checks reference validity and discovers related tests.
6. The developer sees evidence statuses alongside the explanation.
7. The developer opens the source code to inspect the implementation.

### Expected benefits

- Less manual source-code searching.
- Better visibility into the evidence behind AI-generated answers.
- Easier identification of incorrect or stale references.
- Better technical review and debugging workflows.
- More reusable, grounded context for AI coding agents.

### Technical considerations and dependencies

- Source-code symbol and file indexing.
- Claim-to-source reference association.
- Deterministic file, symbol and line-range validation.
- Test discovery and association.
- Repository version and commit tracking.
- Semantic evaluation for assessing whether evidence actually supports a claim.
- Structured evidence output for compatible AI coding agents.

### MVP

Display important claims with linked source files, symbols and line references. Add deterministic reference validation and the four evidence statuses.

The MVP should not claim that a valid reference proves the associated explanation is correct.

---

## 2. Proposal: Request Lifecycle Trace

**Priority:** High  
**Recommendation:** Second feature to investigate

### Problem

Code0 already offers Code Graph and Feature Mapping to help developers understand code relationships and trace product features.

However, understanding a specific execution path can require additional detail. Developers may need to understand the order of function calls, dependency resolution, conditional branches and transitions between synchronous and asynchronous execution.

A high-level feature map may not answer every question about the exact execution sequence of a particular request.

### Target users

- Backend developers.
- Developers debugging request execution.
- Engineers investigating complex dependency chains.
- Developers learning an unfamiliar framework.

### Proposed solution

Extend Code0's existing code exploration capabilities with a focused Request Lifecycle Trace.

The feature would convert a developer's execution question into a step-by-step, navigable trace of relevant functions and their relationships.

It would complement Code Graph and Feature Mapping rather than replace them.

### Example workflow

1. Developer asks what happens internally when a FastAPI endpoint receives a request.
2. Code0 identifies relevant entry points and implementation functions.
3. Request Lifecycle Trace constructs an ordered execution path.
4. The visualisation displays function calls, dependency resolution and response handling.
5. Developers expand individual steps to inspect source code.
6. Developers can inspect conditional branches and asynchronous transitions where supported.

### Example flow

`Incoming request → ASGI application → Router → APIRoute → Dependency resolution → Endpoint execution → Response serialization`

This is an illustrative FastAPI request flow, not a claim that every request follows an identical path.

### Expected benefits

- Easier understanding of execution sequences.
- Faster investigation of complex backend workflows.
- Better debugging context.
- Reduced manual effort connecting functions across files.
- Improved developer understanding of framework internals.

### Technical considerations and dependencies

- Function and symbol relationship extraction.
- Call-graph and dependency analysis.
- Execution-order inference.
- Conditional branch representation.
- Sync and async execution handling.
- Interactive graph visualisation.
- Source navigation and evidence linking.

### MVP

Generate a focused request lifecycle diagram from a developer's question, with clickable nodes linking to relevant source files and functions.

Clearly distinguish inferred execution paths from paths confirmed through runtime tracing.

---

## 3. Proposal: Guided Developer Onboarding

**Priority:** Medium–High  
**Recommendation:** Third feature to investigate

### Problem

Code0 already provides repository exploration through Code Graph, Feature Mapping and context-aware chat.

However, developers who are completely new to a repository may still need guidance on what to explore first, which concepts to understand and how to progress from an initial overview to meaningful development tasks.

A repository overview alone may not provide a structured learning journey for developers with different experience levels.

### Target users

- Junior developers.
- New engineering team members.
- Open-source contributors.
- Developers joining unfamiliar projects.
- Engineering teams onboarding new employees.

### Proposed solution

Introduce Guided Developer Onboarding, a task-based experience that uses Code0's existing repository context to create a personalised exploration path.

Rather than simply generating another architecture summary, it would guide developers through progressively more practical learning activities.

### Example workflow

1. Developer opens an unfamiliar repository.
2. Code0 identifies the repository's main components and important entry points.
3. Developer selects an onboarding goal, such as understanding API development or authentication.
4. Code0 creates a sequence of learning tasks.
5. Each task links to relevant files, functions, feature maps and tests.
6. Developers complete tasks and ask follow-up questions.
7. Code0 recommends the next relevant area to explore.

### Example onboarding path

- Step 1: Understand the project structure.
- Step 2: Identify application entry points.
- Step 3: Understand request routing.
- Step 4: Explore dependency injection.
- Step 5: Inspect related tests.
- Step 6: Make a small, guided code change.

### Expected benefits

- More structured developer onboarding.
- Reduced time spent deciding where to start.
- Better understanding of repository architecture.
- More accessible open-source contributions.
- Improved discovery of relevant Code0 capabilities.

### Technical considerations and dependencies

- Repository structure and symbol analysis.
- Developer experience-level selection.
- Goal-based exploration recommendations.
- Integration with Code Graph and Feature Mapping.
- Test and documentation discovery.
- Progress tracking.
- Context-aware follow-up suggestions.

### MVP

Generate a guided onboarding checklist for a selected repository goal, with recommended files, functions, tests and follow-up questions.

---

## Comparative evaluation

Scores are qualitative product hypotheses based on my exploration, not measured user research or production analytics.

| Criteria | Evidence Explorer | Request Lifecycle Trace | Guided Developer Onboarding |
|---|---|---|---|
| Developer impact | Very high | High | High |
| Implementation complexity | Medium–High | High | Medium |
| MVP feasibility | High | Medium | High |
| Differentiation opportunity | High | Medium–High | Medium |
| Direct evidence from my exploration | Strong | Moderate | Moderate |

### Why these three?

**Evidence Explorer:** Selected because I directly observed a reference accuracy issue and an explanation completeness issue during FastAPI exploration. This provides the clearest problem-to-feature connection.

**Request Lifecycle Trace:** Selected because my request lifecycle and dependency injection experiments involved manually connecting multiple implementation functions. It is a focused extension of Code0's existing code exploration capabilities.

**Guided Developer Onboarding:** Selected because the initial architecture exploration demonstrated the value of beginner-friendly explanations and recommended reading paths. The opportunity is to turn this into a structured, goal-based learning experience.

## Recommendation and proposed sequencing

I recommend investigating Evidence Explorer first.

It addresses a concrete issue observed during hands-on exploration and could complement Code0's existing repository intelligence.

Proposed sequence:

1. **Now – Evidence Explorer:** Build reference validation, evidence statuses and source navigation.
2. **Next – Request Lifecycle Trace:** Add focused execution-path visualisation with source links.
3. **Later – Guided Developer Onboarding:** Build structured learning journeys using existing repository context.

A further strategic extension of Evidence Explorer would be exporting verified-reference metadata in a machine-readable format for compatible AI coding agents.

This could help developers and agents reuse repository evidence across multi-step engineering workflows.

**Overall recommendation:** Strengthen the trust and verification layer first, then build on it with execution tracing and guided onboarding.
