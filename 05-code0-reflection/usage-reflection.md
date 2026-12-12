# Code0 – Hands-on Usage Reflection

**Product:** Code0 – Frigga Cloud Labs  
**Repository:** [FastAPI](https://github.com/fastapi/fastapi)  
**Environment:** macOS, Visual Studio Code  
**Author:** Jagadeesh K V

## 1. Objective

I used Code0 to explore an unfamiliar open-source repository and evaluate how effectively it helps developers understand code structure, execution flow, dependencies, implementation behaviour and related tests.

I selected FastAPI because it is a Python framework with multiple interconnected components, making it a useful environment for evaluating repository understanding and cross-file reasoning.

## 2. Experiments performed

### Experiment 1: Understanding repository architecture

**Objective:** Understand FastAPI's overall architecture and identify important files and modules.

**Prompt used:**

> I am a new developer exploring this repository. Explain the overall architecture, important folders and files, how the main components interact, and provide a beginner-friendly explanation using actual files and functions.

**What Code0 helped with:**
- Identified important repository folders.
- Explained responsibilities of major modules.
- Connected applications, routing, dependency injection and OpenAPI generation.
- Suggested a reading order.

**Observation:** Code0 reduced the initial effort required to navigate an unfamiliar codebase and provided a structured introduction.

**Learning:** AI-assisted repository exploration can help new developers build an initial mental model.

### Experiment 2: Understanding the request lifecycle

**Objective:** Understand what happens internally when a developer creates an endpoint using `@app.get("/users")`.

**Prompt used:**

> Explain what happens internally when a developer creates a FastAPI endpoint using @app.get('/users'). Trace route registration, important classes and functions, incoming request handling, dependency resolution, endpoint execution and response generation. Use actual file paths and functions. Do not modify any code.

**What Code0 helped with:**
- Explained route registration.
- Identified the role of `APIRoute`.
- Connected routing with dependency resolution.
- Explained endpoint execution and response serialization.
- Described relationships between FastAPI, Starlette and Pydantic.

**Observation:** Handling an HTTP request involves multiple interconnected stages rather than a single function.

**Learning:** Code0 can help developers understand execution across multiple files and architectural layers.

### Experiment 3: Analysing dependency injection

**Objective:** Investigate how FastAPI implements dependency injection internally.

**Prompt used:**

> Analyse how FastAPI implements dependency injection. Explain dependency discovery, nested dependencies, caching, synchronous and asynchronous execution, yield dependencies and dependency overrides. Identify actual classes, functions and files, their relationships and limitations. Do not modify source code.

**What Code0 helped with:**
- Identified `get_dependant()`.
- Explained the `Dependant` model.
- Connected recursive dependency resolution with `solve_dependencies()`.
- Explained caching and overrides.
- Identified generator-based dependency handling.
- Connected implementation details across multiple files.

**Independent verification:**
- Confirmed `Dependant` in `fastapi/dependencies/models.py`.
- Confirmed `_get_oauth_scopes` in `fastapi/dependencies/models.py`.
- Confirmed `solve_dependencies()` and `_solve_generator()` in `fastapi/dependencies/utils.py`.
- Inspected `fastapi/concurrency.py` and `tests/test_dependency_concurrency.py` for `max_concurrency`.

**What I discovered:** Code0 initially reported `_get_oath_scopes`, whereas the actual function is `_get_oauth_scopes`. The initial explanation also did not highlight the `max_concurrency` capability.

**Observation:** The explanation was useful for navigating complex implementation details, but it was not completely comprehensive or error-free.

**Learning:** Developers should independently verify important AI-generated technical claims.

### Experiment 4: Exploring dependency override tests

**Objective:** Understand how FastAPI implements dependency overrides and how the behaviour is tested.

**Prompt used:**

> Find the tests related to FastAPI dependency overrides. Explain how dependency_overrides works, how overrides are applied during dependency resolution, and which tests validate simple, nested and security-related overrides. Show the relevant implementation and test files. Do not modify the code.

**What Code0 helped with:**
- Identified `tests/test_dependency_overrides.py`.
- Located security-related override tests.
- Connected application configuration with runtime dependency resolution.
- Identified the role of `dependency_overrides`.
- Explained how replacement dependencies are resolved.

**Independent verification:** I inspected `fastapi/dependencies/utils.py` and `tests/test_route_handler_wrapping.py`. I confirmed that overrides are looked up dynamically during dependency resolution. The test demonstrated that changing an override after application setup affected subsequent requests.

**Observation:** Code0 connected implementation logic with tests that demonstrate expected behaviour.

**Learning:** Linking source code with relevant tests can help developers understand how a feature is implemented and how its behaviour is tested.

## 3. Overall strengths observed

| Area | Observation |
|---|---|
| Repository exploration | Helped identify important files and modules |
| Technical explanations | Explained complex framework concepts in accessible language |
| Cross-file reasoning | Connected functions and classes across modules |
| Test discovery | Helped locate relevant test files |
| Developer onboarding | Reduced initial effort to understand an unfamiliar repository |

## 4. Limitations and friction observed

### Authentication setup
The first experiment encountered a GitHub Copilot authentication error. After signing in, I was able to continue. This was an initial setup interruption that was resolved.

### Incorrect technical references
The dependency injection experiment contained an incorrectly reported function name. I identified and corrected this through source inspection.

### Incomplete explanations
The initial dependency injection analysis did not mention the `max_concurrency` implementation that I later discovered.

### Indexing status clarity
The interface appeared to show a not-indexed state while the agent could still inspect source files. I could not establish the exact meaning of this status.

## 5. How I evaluated Code0

1. Asked Code0 a specific technical question.
2. Reviewed its explanation and identified important claims.
3. Used terminal searches to locate functions and classes.
4. Inspected relevant source files.
5. Compared implementation details with related tests.
6. Recorded discrepancies and missing details.

I used standard terminal tools such as `grep` and `sed` for source inspection.

## 6. What I learned as an aspiring Product Manager

**User value matters:** A feature is valuable when it solves a real developer problem, such as reducing the time required to understand an unfamiliar repository.

**Trust matters in AI products:** A convincing explanation containing incorrect details can create additional work.

**Feedback should come from usage:** The authentication interruption, incorrect function reference and missing implementation detail gave me concrete observations to investigate.

**Prioritisation matters:** Improvements should be evaluated based on user impact, feasibility and measurable outcomes.

**AI should assist, not replace judgement:** Code0 helped me explore the repository, but independent verification remained important.

## 7. Final reflection

My hands-on exploration demonstrated that Code0 can be useful for understanding unfamiliar repositories, tracing technical relationships and discovering relevant implementation and test files.

I also observed opportunities to improve the trustworthiness and clarity of AI-generated explanations.

My strongest product opportunity is Evidence Explorer: a proposed feature that connects AI-generated explanations with relevant source code and tests, while clearly communicating uncertainty.

This exercise helped me move beyond simply using an AI coding tool. I evaluated its user experience, identified friction points, verified technical claims and translated my observations into product improvement opportunities.
