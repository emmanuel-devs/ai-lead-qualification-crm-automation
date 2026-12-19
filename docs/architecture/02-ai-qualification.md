# AI Qualification & Scoring

Workflow ID: `FUSbzTKc4yt1JlRm`

```mermaid
flowchart LR
    A["Receive Lead for Qualification\nExecute Workflow Trigger"] --> B["Qualification Config"]
    B --> C["Qualify Lead with AI\nOpenAI"]
    C --> D["Validate AI Response\nJSON, score and category checks"]
    D --> E["Return structured qualification\nto calling workflow"]

    classDef ai fill:#eaf2ff,stroke:#356ac3,color:#10213b
    class C ai
```

## Scoring model

| Criterion | Maximum |
|---|---:|
| Budget fit | 25 |
| Service fit | 25 |
| Purchase intent | 20 |
| Timeline | 15 |
| Enquiry quality | 15 |
| **Total** | **100** |

## Classification thresholds

- **HOT:** 75–100
- **WARM:** 45–74
- **COLD:** 0–44

The AI is instructed to assess only the prospect-provided information. Missing or unclear details must not be invented. The response-validation node checks the expected structure and scoring rules before the result returns to the main workflow. The thresholds and service assumptions are demonstration settings, not universal sales policy.
