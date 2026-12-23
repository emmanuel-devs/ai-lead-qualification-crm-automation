# Client Architecture Diagram

## How the lead system fits together

This diagram shows the four workflow components, the services they interact with and the main information paths. It describes the portfolio architecture—not a claim that every external integration is live.

```mermaid
flowchart LR
    Prospect["Website visitor"] -->|Enquiry form| Webhook["Website enquiry webhook"]

    subgraph N8N["n8n automation layer"]
      direction LR
      Intake["1. Lead Intake & Validation"]
      Qualify["2. AI Qualification & Scoring"]
      Follow["3. Follow-up Tracking"]
      Errors["4. Error Handling & Monitoring"]
      Intake -->|New valid lead| Qualify
      Qualify -->|Validated score and category| Intake
      Intake -->|Eligible lead and next action| Follow
      Intake -.->|Execution failure| Errors
      Qualify -.->|Execution failure| Errors
      Follow -.->|Execution failure| Errors
    end

    Webhook --> Intake

    CRM[("Airtable CRM")]
    AI["OpenAI"]
    Slack["Slack notifications"]
    Gmail["Gmail drafts"]

    Intake <-->|Lead lookup, create and qualification updates| CRM
    Qualify <-->|AI assessment request and structured result| AI
    Intake -->|Priority and review alerts| Slack
    Intake -->|Prepare draft, not send| Gmail
    Follow <-->|Due leads, eligibility and tracking| CRM
    Follow -->|Prepare follow-up draft, not send| Gmail
    Follow -->|Review reminders and limit alerts| Slack
    Errors -->|Failure notification attempt| Slack
    Errors -.->|Configured fallback route| Gmail

    Human["Sales team"]
    Gmail -->|Draft awaits human review| Human
    Slack -->|Notifications and review prompts| Human

    classDef workflow fill:#e9f2ff,stroke:#3867a8,color:#172b4d
    classDef service fill:#f2f2f2,stroke:#777,color:#222
    classDef human fill:#fff2d8,stroke:#a87922,color:#47320b
    class Intake,Qualify,Follow,Errors workflow
    class CRM,AI,Slack,Gmail,Webhook service
    class Prospect,Human human
```

## Reading the diagram

1. **Capture:** A website enquiry enters the main intake workflow through a webhook.
2. **Validate and identify:** The workflow checks the submission and searches the CRM for an existing lead. Invalid and returning enquiries follow separate branches.
3. **Qualify:** New valid leads are assessed by the AI qualification workflow. The structured result is validated before routing.
4. **Coordinate:** The main workflow updates the CRM and routes priority, nurture and human-review cases.
5. **Follow up:** A scheduled workflow checks eligible CRM records, prepares a draft and records its review status. Drafts are not automatically sent.
6. **Monitor:** The shared error workflow classifies failures and attempts administrator notification. Its retry classification is advisory; automatic retries are not implemented.

## Systems and responsibilities

| Component | Role |
|---|---|
| n8n | Orchestrates the four workflows and their decision paths |
| Airtable | Stores lead details, qualification outcomes and follow-up tracking |
| OpenAI | Supports lead assessment using configurable qualification criteria |
| Slack | Carries sales, review and administrator notifications |
| Gmail | Holds prepared email drafts for human review |

## Important implementation boundary

The diagram documents the intended connections and saved workflow architecture. Portfolio tests use synthetic lead data and simulated or pinned external-service responses. They do not establish successful live processing across the connected services. Gmail draft creation is distinct from sending; a person remains responsible for reviewing and sending customer communication.
