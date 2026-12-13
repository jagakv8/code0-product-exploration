# Code0 – Product Improvement Opportunities

**Prepared by:** Jagadeesh K V  
**Product:** Code0 – Frigga Cloud Labs  
**Document:** Product Improvement Backlog  
**Status:** Exploratory product assessment

## 1. Purpose

This document identifies potential product improvements for Code0 based on hands-on exploration using the FastAPI public GitHub repository.

The goal is to identify problems developers may encounter when understanding unfamiliar codebases, evaluate possible improvements and recommend features that could improve the developer experience.

The opportunities are exploratory product hypotheses. They are not validated customer requirements or measured product-performance issues.

## 2. Product Improvement Backlog

**Scoring methodology**

- Impact: How significantly the opportunity could improve the developer experience (1 = low, 5 = high).
- Feasibility: How practical the opportunity may be to implement, considering likely technical complexity and dependencies (1 = difficult, 5 = relatively straightforward).
- Priority score = Impact × Feasibility.

The scores are initial product judgments, not engineering estimates or customer research results.

| # | Opportunity | User problem | Impact | Feasibility | Score |
|---|---|---|---:|---:|---:|
| 1 | Evidence-linked answers | Developers cannot easily verify important claims in generated explanations. | 5 | 4 | 20 |
| 2 | Interactive dependency graph | Text explanations make complex dependency relationships difficult to understand. | 5 | 3 | 15 |
| 3 | Request lifecycle visualiser | Developers struggle to follow execution across multiple files and functions. | 5 | 3 | 15 |
| 4 | Test-to-code mapping | Developers must manually discover which tests may relate to an explanation. | 4 | 4 | 16 |
| 5 | Guided repository onboarding | Developers need a structured introduction to unfamiliar repositories. | 5 | 4 | 20 |
| 6 | Confidence and uncertainty indicators | Users need to distinguish source-backed references from partial or inferred explanations. | 5 | 3 | 15 |
| 7 | Provider connection diagnostics | Authentication or provider setup failures can interrupt initial use. | 4 | 4 | 16 |
| 8 | Repository indexing status clarity | Users need to understand indexing status and which capabilities are available. | 4 | 4 | 16 |
| 9 | Follow-up exploration suggestions | Developers may not know which file, function or concept to investigate next. | 3 | 5 | 15 |
| 10 | Advanced concept coverage | Important implementation details, such as concurrency controls, may be missed in an explanation. | 4 | 3 | 12 |
| 11 | Agent-ready evidence export | Coding agents may benefit from reusable, structured evidence about repository implementation. | 4 | 3 | 12 |

## 3. Opportunity Themes and Prioritisation

Some opportunities are related and should be considered as connected product themes rather than entirely independent features.

### Theme A – Trustworthy AI explanations

Includes:
- Evidence-linked answers.
- Test-to-code mapping.
- Confidence and uncertainty indicators.
- Advanced concept coverage.

**User problem:** Developers need to understand where an explanation comes from, whether its references are valid and what information may be missing.

**Product direction:** Evidence Explorer.

This theme addresses the gap between generating an explanation and helping developers evaluate the evidence behind it.

### Theme B – Understanding code relationships and execution

Includes:
- Interactive dependency graph.
- Request lifecycle visualiser.

**User problem:** Developers may understand individual functions but still struggle to follow how different components interact during execution.

**Product direction:** Interactive Code Flow.

This theme would make relationships and execution paths easier to explore visually.

### Theme C – First-use experience and repository discovery

Includes:
- Guided repository onboarding.
- Follow-up exploration suggestions.
- Provider connection diagnostics.
- Repository indexing status clarity.

**User problem:** Developers need to get started successfully and understand where to begin when exploring an unfamiliar repository.

**Product direction:** Smart Repository Onboarding.

This theme combines setup guidance with a structured introduction to repository architecture and important concepts.

### Theme D – AI-agent interoperability

Includes:
- Agent-ready evidence export.

**User problem:** An explanation that helps a human developer may not provide structured, reusable evidence that another coding agent can reliably consume.

**Product direction:** Agent-ready Evidence Export.

This is a longer-term opportunity that could extend Code0's repository-understanding capabilities into agent workflows.

## 4. Prioritisation Rationale

The initial scores identify two highest-scoring opportunities:

- Evidence-linked answers: 20.
- Guided repository onboarding: 20.

However, a score alone should not determine the development sequence.

| Opportunity | Score | Why it matters | Recommended timing |
|---|---:|---|---|
| Evidence-linked answers | 20 | Directly addresses an issue observed during FastAPI exploration and provides a focused first implementation. | Next |
| Guided repository onboarding | 20 | Could improve the experience of developers unfamiliar with a repository. | Later |
| Test-to-code mapping | 16 | Helps connect implementation with potentially relevant tests. | Next |
| Provider connection diagnostics | 16 | Can reduce setup friction during initial use. | Now |
| Repository indexing status clarity | 16 | Makes product state and available capabilities easier to understand. | Now |
| Interactive dependency graph | 15 | Could make complex code relationships easier to explore. | Next |
| Request lifecycle visualiser | 15 | Could help developers understand execution across multiple components. | Next |
| Confidence and uncertainty indicators | 15 | Helps users distinguish different levels of evidence. | Next |
| Follow-up exploration suggestions | 15 | Helps users continue investigating without having to formulate every next question. | Now / Next |
| Advanced concept coverage | 12 | Could improve the completeness of technical explanations, but needs more advanced evaluation. | Later |
| Agent-ready evidence export | 12 | Could provide reusable repository context to compatible coding agents. | Later |

### Why Evidence Explorer is the first recommended feature

Although Guided Repository Onboarding has the same initial score, Evidence Explorer is the stronger first feature proposal for this assignment because:

1. I observed a concrete incorrect symbol reference during my FastAPI exploration.
2. I independently checked the actual source code and identified the correct symbol.
3. The initial version can start with deterministic checks for file, symbol and line-reference validity.
4. It can be evaluated using measurable outcomes such as reference validity and evidence interaction.
5. It creates a foundation for test mapping, uncertainty indicators and future agent-ready evidence.

This is a product prioritisation decision based on the available exploration evidence, not a claim that onboarding is less valuable to customers.

## 5. Detailed Opportunity – Agent-ready Evidence Export

### Problem

Code0 is designed to help developers and AI coding agents understand software projects. However, an explanation that is useful to a human developer may not provide structured, reusable evidence that another coding agent can reliably consume.

A coding agent may need to understand which files and symbols are relevant, which tests may be related and which assumptions remain unverified.

### Proposed solution

Allow Code0 to export evidence as structured, machine-readable context that can be supplied to compatible coding agents.

### Example workflow

1. A developer asks Code0 how authentication or dependency injection works.
2. Code0 identifies relevant implementation files and functions.
3. Evidence Explorer checks reference validity and identifies potentially related tests.
4. Code0 generates a structured evidence package.
5. A compatible coding agent receives the package as additional context before proposing a code change.
6. The agent or developer can inspect the source references and limitations.

### Illustrative output

```json
{
  "topic": "dependency injection",
  "repository": "fastapi",
  "repository_version": "commit-or-version-id",
  "evidence": [
    {
      "file": "fastapi/dependencies/utils.py",
      "symbol": "solve_dependencies",
      "status": "verified_reference",
      "related_tests": [
        "tests/test_dependency_overrides.py"
      ]
    }
  ],
  "limitations": [
    "Reference validity does not prove complete claim correctness",
    "Related tests are not proof of every described behaviour"
  ]
}
```

This is an illustrative proposed schema, not an existing Code0 output format.

### Expected benefits

- Reduces repeated repository investigation.
- Gives compatible agents reusable source-code context.
- Makes evidence easier to inspect and audit.
- Supports more transparent multi-step coding workflows.
- Creates an opportunity for Code0 to serve as an evidence provider within AI-assisted development workflows.

### Technical considerations

- Structured JSON evidence schema.
- Repository and commit identifiers.
- Source-reference validation.
- Test association.
- Agent context integration.
- Repository permission and access checks.
- Clear handling of stale or unverified evidence.

### Limitations

This would be a proposed extension, not a capability I claim Code0 currently provides.

The feature should be considered only after the underlying evidence validation and export experience has been tested.

## 6. Proposed Roadmap

The following roadmap is a suggested sequence based on expected user value, feasibility and technical dependencies. It is not a delivery commitment from Frigga Cloud Labs.

| Phase | Priorities | Opportunities | Intended outcome |
|---|---|---|---|
| Now – Quick wins | Improve first-use clarity | Provider connection diagnostics, repository indexing status clarity, basic follow-up suggestions | Reduce setup confusion and help developers understand the product state. |
| Next – Core developer experience | Improve code understanding and verification | Evidence Explorer, test-to-code mapping, confidence indicators, interactive dependency graph, request lifecycle visualiser | Make explanations easier to inspect and code relationships easier to understand. |
| Later – Platform capabilities | Expand guided exploration and agent workflows | Smart Repository Onboarding, advanced concept coverage, agent-ready evidence export | Support deeper repository learning and reusable evidence for compatible agents. |

### Roadmap dependencies

- Provider diagnostics and indexing clarity can be investigated independently as first-use improvements.
- Evidence Explorer should establish reliable source references before more advanced evidence capabilities are introduced.
- Test-to-code mapping can build on source and symbol identification.
- Interactive Code Flow can build on repository relationships and execution-path discovery.
- Agent-ready evidence export depends on a sufficiently reliable evidence model and stable structured output.

## 7. Recommended Three Feature Proposals

Based on the exploration findings and prioritisation, I recommend developing the following three proposals.

### 1. Evidence Explorer

**Problem:** Developers cannot easily verify important AI-generated claims against the actual repository.

**Proposed solution:** Attach source references, relevant symbols, potentially related tests and clear evidence statuses to important technical claims.

**Why prioritise it:** It addresses the most concrete issue observed during hands-on exploration and has a practical first implementation based on source-reference validation.

### 2. Interactive Code Flow

**Problem:** Developers may struggle to understand dependency relationships and follow request execution across multiple files.

**Proposed solution:** Provide an interactive visual representation of dependency relationships and request execution, allowing developers to navigate between connected components.

**Why prioritise it:** It builds on repository-understanding workflows and makes complex implementation relationships easier to explore.

### 3. Smart Repository Onboarding

**Problem:** Developers unfamiliar with a repository may not know which files, modules or concepts to explore first.

**Proposed solution:** Provide a guided onboarding journey with architecture summaries, important entry points, key modules and suggested exploration tasks.

**Why prioritise it:** It could reduce the initial learning effort and help developers become productive in unfamiliar repositories.

## 8. Evidence from Hands-on Exploration

The opportunities above were informed by four practical Code0 exploration sessions using the FastAPI public GitHub repository.

### Observation 1 – Incorrect symbol reference

During dependency-injection exploration, Code0 reported `_get_oath_scopes`.

Independent source inspection identified the actual function as `_get_oauth_scopes` in:

`fastapi/dependencies/models.py`

**Related opportunities:**
- Evidence-linked answers.
- Confidence and uncertainty indicators.

**Product implication:** Source references should be checked against the actual repository before being presented as verified.

### Observation 2 – Missing implementation detail

The initial dependency-injection explanation did not highlight `max_concurrency`.

Further inspection identified related implementation in:

- `fastapi/params.py`
- `fastapi/concurrency.py`

Related tests were found in:

- `tests/test_dependency_concurrency.py`

**Related opportunities:**
- Advanced concept coverage.
- Test-to-code mapping.
- Interactive Code Flow.

**Product implication:** Evidence discovery should help developers investigate important implementation details that may not appear in an initial explanation.

### Observation 3 – Provider authentication

My initial setup was interrupted by a provider authentication error. I resolved it after completing the required sign-in.

**Related opportunity:**
- Provider connection diagnostics.

**Product implication:** Clear authentication status and actionable troubleshooting guidance could make initial setup easier.

**Limitation:** This was an observed setup issue in my environment. It does not establish that authentication problems are widespread among Code0 users.

### Observation 4 – Repository indexing status

The interface appeared to show a not-indexed state while agent inspection was still possible.

I could not establish the exact meaning of this state or whether it represented an issue.

**Related opportunity:**
- Repository indexing status clarity.

**Product implication:** The interface could explain what indexing means, which capabilities depend on it and what actions are available.

**Limitation:** This is an observation requiring clarification, not evidence of an indexing defect.

## 9. External Research and Product References

The following sources provide supporting context for the opportunity areas. They complement the hands-on exploration but do not validate the prevalence of each issue among Code0 users.

### 9.1 Developer code comprehension

**Measuring Program Comprehension: A Large-Scale Field Study with Professionals (2018)**

The study examined seven real projects, 78 professional developers and 3,148 working hours. It reported that developers spent approximately 58% of their time on program-comprehension activities.

**Relevance:** Supports the importance of repository understanding, code navigation and tools that help developers locate relevant information.

Source: [IEEE Transactions on Software Engineering – DOI](https://doi.org/10.1109/TSE.2017.2734091)

### 9.2 Understanding unfamiliar codebases

**How Do Developers Approach Their First Bug in an Unfamiliar Code Base? (2024)**

This exploratory study examined how professional developers approach their first bug in an unfamiliar large codebase.

**Relevance:** Provides context for guided repository onboarding, code navigation and helping developers identify relevant areas of a project.

Source: [PPIG 2024 – Research paper](https://ppig.org/files/2024-PPIG-35th-bexell.pdf)

### 9.3 Trust in AI-generated code

**Investigating and Designing for Trust in AI-powered Code Generation Tools (2024)**

This research used interviews with 17 developers to explore how developers evaluate the trustworthiness of AI-powered code-generation tools.

**Relevance:** Supports further investigation into how developers judge AI-generated code and why evidence, perceived correctness and understandable explanations matter.

Source: [FAccT 2024 – Research paper](https://facctconference.org/static/papers24/facct24-99.pdf)

### 9.4 Trust in AI coding assistants

**Trust Dynamics in AI-Assisted Development: Definitions, Factors, and Implications (2025)**

This research included an exploratory survey of 29 developers and an observation study involving 10 developers. It examined how developers evaluate the trustworthiness of code suggestions.

**Relevance:** Provides additional context for evidence-linked answers and confidence indicators.

Source: [IEEE Xplore – Conference publication](https://xplorestaging.ieee.org/document/11029928/)

### 9.5 Existing product and competitor references

The following official product materials are useful for understanding existing developer-tool workflows and positioning the proposed improvements.

1. [GitHub Copilot – Asking questions in your IDE](https://docs.github.com/en/copilot/how-tos/copilot-in-your-ide/chat-with-copilot/chat-in-ide)
2. [Cursor – Best practices for coding with agents](https://cursor.com/blog/agent-best-practices)
3. [Cursor – Improving agent semantic search](https://cursor.com/blog/semsearch)
4. [Code0 – VS Code Marketplace listing](https://marketplace.visualstudio.com/items?itemName=frigga.code0)
5. [Code0 – Official documentation](https://www.frigga.cloud/docs/code0)

**Positioning note:** Code0 and other developer tools already provide repository exploration, contextual assistance or code-navigation capabilities. The proposed opportunities should therefore be positioned around specific improvements to those workflows, not as claims that these tools lack repository understanding or source references.

In particular, Evidence Explorer's proposed differentiation is claim-level evidence status, deterministic reference validation, stale-reference detection and potentially related test discovery.

## 10. Research Limitations and Next Steps

The current assessment has three limitations:

1. The hands-on exploration was performed using one public repository, FastAPI.
2. The observations were generated from a small number of exploratory sessions, not a controlled usability study.
3. The priority scores are product judgments and have not been validated through customer interviews, usage telemetry or engineering estimates.

### Recommended validation activities

Before treating these opportunities as confirmed product requirements, I would recommend:

- Interview developers who regularly work with unfamiliar repositories.
- Observe how developers verify AI-generated explanations.
- Test whether source references and related tests reduce manual investigation.
- Evaluate whether developers understand the difference between verified references and verified claims.
- Review provider setup and indexing-status experiences with new users.
- Assess the technical feasibility of structured evidence export with compatible coding agents.

## 11. Final Recommendation

I recommend prioritising Evidence Explorer as the first major product proposal, followed by Interactive Code Flow and Smart Repository Onboarding.

Evidence Explorer addresses a concrete issue identified during hands-on exploration: an AI-generated explanation can contain an incorrect source reference, or omit an important implementation detail.

The first version should focus on validating source references and making supporting evidence easier to inspect. More advanced capabilities, such as explanation-completeness assessment and agent-ready evidence export, should follow once the evidence model has been validated.

**Overall product direction:** Help developers understand unfamiliar codebases, inspect the evidence behind AI-generated explanations and make better-informed decisions when working with AI coding assistants and agents.

*All proposed opportunities, scores, roadmap phases and feature concepts in this document are exploratory recommendations, not measured customer findings or commitments from Frigga Cloud Labs.*
