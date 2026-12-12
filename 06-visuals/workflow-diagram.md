# Evidence Explorer – Workflow Diagram

The diagram below illustrates the proposed user workflow. It is a product concept, not an existing Code0 capability.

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

## Proposed interaction principles

- Keep evidence close to the explanation.
- Make source navigation one click away.
- Distinguish verified references from unverified claims.
- Do not imply that a related test proves a claim.
- Allow users to inspect details progressively.
