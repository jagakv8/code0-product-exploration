# Code0 Product Experience Report

**Product:** Code0 – Frigga Cloud Labs  
**Repository explored:** [FastAPI](https://github.com/fastapi/fastapi)  
**Environment:** macOS, Visual Studio Code, Code0 with GitHub Copilot provider

## 1. Objective

Evaluate how effectively Code0 helps a developer understand an unfamiliar codebase, navigate its architecture, trace application behaviour, and investigate implementation details.

## 2. Exploration activities

| Experiment | Task | What Code0 helped explain |
|---|---|---|
| 1. Architecture exploration | Understand repository structure and major components | Important modules, files and relationships |
| 2. Request lifecycle | Trace an endpoint from registration to response | Routing, dependency resolution, endpoint execution and response handling |
| 3. Dependency injection | Investigate nested dependencies, caching, async execution and yield dependencies | Cross-file implementation and dependency resolution |
| 4. Dependency override tests | Find implementation and tests for dependency overrides | Runtime override behaviour and related tests |

## 3. Positive observations

### Faster codebase onboarding
Code0 helped turn an unfamiliar repository into a navigable overview by identifying important modules and suggesting a reading order.

### Cross-file understanding
It connected related classes and functions across files instead of treating each source file independently.

### Understanding complex implementation
The dependency injection exploration explained how dependency declarations become a graph and how that graph is resolved at request time.

### Connecting implementation to tests
The dependency override exploration identified relevant test files and connected implementation behaviour with expected outcomes.

## 4. Friction and limitations observed

### Provider authentication
The first experiment encountered a GitHub Copilot authentication error. Signing in resolved it. This was an initial setup interruption, not an unresolved failure.

### Verification is still necessary
During dependency analysis, Code0 reported `_get_oath_scopes`. A source search confirmed the actual function is `_get_oauth_scopes` in `fastapi/dependencies/models.py`.

### Important details can be omitted
The initial dependency injection explanation did not highlight `max_concurrency`. Further source inspection and tests revealed related implementation in `fastapi/concurrency.py` and `tests/test_dependency_concurrency.py`.

### Repository indexing status needs clarity
The interface appeared to show a not-indexed state while the agent could still inspect source files. I could not establish exactly what that status meant; clearer status messaging would help users understand available capabilities.

## 5. Independent verification

I used terminal searches and source inspection rather than treating generated explanations as automatically correct.

Examples:
- Confirmed `Dependant` in `fastapi/dependencies/models.py`.
- Confirmed `_get_oauth_scopes` and `_get_cache_key` in `fastapi/dependencies/models.py`.
- Confirmed `solve_dependencies` and `_solve_generator` in `fastapi/dependencies/utils.py`.
- Inspected `fastapi/concurrency.py` and `tests/test_dependency_concurrency.py`.
- Verified through `tests/test_route_handler_wrapping.py` that dependency overrides are looked up dynamically at request time.

## 6. Overall assessment

Code0 demonstrated value in repository exploration, cross-file reasoning and technical onboarding. Its strongest observed use case was helping a developer form a mental model of an unfamiliar codebase.

The main opportunity is to make explanations more trustworthy and actionable by connecting generated claims directly to source code and relevant tests.

**Takeaway:** Code0 can accelerate understanding, but developers should retain control over verification and implementation decisions.
