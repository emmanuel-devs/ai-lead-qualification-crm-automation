# System Architecture Overview

This diagram summarizes the four n8n workflows in the portfolio project. It reflects the saved workflow connections; it does not imply that all workflows are currently active or that external services have been live-verified.

```mermaid
flowchart TB
    Prospect["Website prospect"] --> Intake["A. Lead Intake & Validation\nWebhook-driven main workflow"]
    Intake -->|Execute sub-workflow| AI["B. AI Qualification & Scoring\nOpenAI + response validation"]
    AI -->|Validated result| Intake
    Intake --> CRM[("Airtable\nAgency CRM / Leads")]
    Intake --> Slack["Slack sales notifications"]
    Intake --> Drafts["Gmail draft creation\nNot sent automatically"]
    Drafts --> CRM
    Schedule["C. Daily Follow-up Check"] --> CRM
    Schedule --> Drafts
    Schedule --> Slack
    Intake -. "production failure" .-> Errors["D. Error Handling & Monitoring"]
    AI -. "production failure" .-> Errors
    Schedule -. "production failure" .-> Errors
    Errors --> SlackAdmin["Slack admin alert"]
    SlackAdmin -. "Slack failure branch" .-> Fallback["Gmail fallback email"]

    classDef workflow fill:#eaf2ff,stroke:#356ac3,color:#10213b
    classDef service fill:#f3f4f6,stroke:#64748b,color:#111827
    classDef safety fill:#fff4df,stroke:#b7791f,color:#422006
    class Intake,AI,Schedule,Errors workflow
    class CRM,Slack,Drafts,SlackAdmin,Fallback,Prospect service
```

## Workflow responsibilities

| Workflow | Trigger / role | Main outputs |
|---|---|---|
| Lead Intake & Validation | Website enquiry webhook; validates and routes leads | CRM updates, sales Slack alert, unsent Gmail draft |
| AI Qualification & Scoring | Called by the main workflow | Structured score, category and qualification reasoning |
| Follow-up Tracking | Daily schedule | Unsent follow-up draft, CRM tracking, sales reminder |
| Error Handling & Monitoring | Shared production error handler | Slack admin alert, Gmail fallback branch |

## Current activation state

- **Lead Intake & Validation:** inactive / unpublished
- **AI Qualification & Scoring:** inactive / unpublished
- **Follow-up Tracking:** inactive / unpublished
- **Error Handling & Monitoring:** active / published

All external-service behavior shown in the portfolio test evidence must be interpreted in light of the synthetic data and pinned test outputs described in the project README.
