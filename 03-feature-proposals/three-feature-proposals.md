# Code0 – Three Product Feature Proposals

**Product:** Code0 – Frigga Cloud Labs

## Proposal 1: Evidence Explorer

**Priority:** High

### Problem
Developers using AI coding assistants may receive explanations containing incorrect references, missing implementation details or unsupported technical claims. They must manually inspect source files to establish whether an explanation is accurate.

### Target users
- New developers exploring unfamiliar repositories.
- Experienced developers investigating complex code.
- Technical leads reviewing AI-generated explanations.

### Proposed solution
Introduce an Evidence Explorer that attaches relevant source-code references and related tests to AI-generated explanations.

### Example workflow
1. Developer asks how FastAPI resolves dependencies.
2. Code0 generates an explanation.
3. Evidence Explorer identifies technical claims.
4. It finds relevant functions, files and tests.
5. The developer opens references to inspect the evidence.

### Expected benefits
- Less manual source-code searching.
- Greater transparency.
- Easier technical verification.
- Better-informed developer confidence.

### Technical considerations
Repository search, claim identification, source-reference matching, test discovery and stale-reference detection.

### MVP
Display source file, symbol and line references alongside important claims, with direct navigation to the source.

---

## Proposal 2: Interactive Code Flow

**Priority:** High

### Problem
Understanding how a request travels through a large codebase can be difficult. Developers often need to read multiple files and manually connect functions, classes and dependencies.

### Target users
- Developers new to a codebase.
- Backend engineers.
- Developers debugging request execution.
- Technical leads reviewing system architecture.

### Proposed solution
Introduce an interactive visualisation that converts an AI-generated execution explanation into a navigable code-flow diagram.

### Example workflow
1. Developer asks what happens when a FastAPI endpoint receives a request.
2. Code0 identifies important execution stages.
3. The feature creates a flow diagram.
4. Each diagram node links to corresponding source code.
5. Developers expand nodes to inspect implementation details.

### Example flow
Request received → Router → APIRoute → Dependency resolution → Endpoint execution → Response serialization.

### Expected benefits
- Easier understanding of execution paths.
- Faster codebase onboarding.
- Better debugging context.
- Reduced need to manually trace multiple files.

### Technical considerations
Function and symbol relationship extraction, dependency graph generation, graph visualisation, source navigation, and handling conditional and asynchronous execution.

### MVP
Generate an interactive request-flow diagram from a developer's question, with clickable nodes linked to source files.

---

## Proposal 3: Smart Repository Onboarding

**Priority:** Medium–High

### Problem
When developers join an unfamiliar project, they often struggle to understand its folder structure, important modules, architecture and recommended reading order.

### Target users
- Junior developers.
- New engineering team members.
- Open-source contributors.
- Developers exploring unfamiliar repositories.

### Proposed solution
Create a guided onboarding experience that analyses a repository and provides a structured introduction to its architecture and important components.

### Example workflow
1. Developer opens an unfamiliar repository.
2. Code0 analyses the repository structure.
3. It identifies important folders and entry points.
4. It creates a beginner-friendly architecture overview.
5. It recommends important files to explore.
6. Developers can ask follow-up questions about each component.

### Expected benefits
- Faster onboarding.
- Reduced time spent locating important files.
- Better understanding of repository architecture.
- More accessible open-source contributions.

### Technical considerations
Repository structure analysis, entry-point identification, architecture summarisation, programming-language detection and guided exploration recommendations.

### MVP
Generate a repository overview with important folders, key files, component descriptions and a suggested reading order.

---

## Comparative evaluation

| Criteria | Evidence Explorer | Interactive Code Flow | Smart Onboarding |
|---|---|---|---|
| Developer impact | Very high | High | High |
| Implementation complexity | Medium | High | Medium |
| MVP feasibility | High | Medium | High |
| Differentiation opportunity | High | High | Medium |
| Direct evidence from exploration | Strong | Strong | Strong |

## Recommendation

Prioritise Evidence Explorer for the first implementation because it addresses a limitation observed during hands-on Code0 exploration. Interactive Code Flow should follow because it can make complex technical explanations easier to understand. Smart Repository Onboarding can become a broader developer-experience feature.

These are proposals for future product development, not claims about existing Code0 capabilities.
