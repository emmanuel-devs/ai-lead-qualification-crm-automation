# Lead Intake & Validation — Main Workflow

Workflow ID: `cya4UWst29BiHaMv`

The flow below follows the saved n8n node connections. On IF nodes, the **true** output is shown on the upper/left branch and the **false** output on the alternate branch.

```mermaid
flowchart TD
    A["Receive Lead Enquiry\nWebhook"] --> B["Intake Config"]
    B --> C["Validate & Normalize Lead"]
    C --> D{"Is Lead Valid?"}

    D -->|False| E["Log Invalid Lead for Review\nAirtable"]
    E --> F["Alert Sales - Invalid Enquiry\nSlack"]

    D -->|True| G["Find Existing Lead by Email\nAirtable"]
    G --> H["Detect Duplicate"]
    H --> I{"Is Duplicate?"}
    I -->|True| J["Flag Duplicate in CRM\nAirtable"]
    J --> K["Alert Sales - Returning Lead\nSlack"]
    I -->|False| L["Create Lead in CRM\nAirtable"]
    L --> M["Qualify Lead\nAI sub-workflow"]
    M --> N{"AI Result Valid?"}
    N -->|False| O["Mark Lead for Manual Review\nAirtable"]
    N -->|True| P["Update CRM with Qualification\nAirtable"]
    P --> Q{"Requires Human Review?"}
    Q -->|True| O
    O --> R["Alert Sales - Human Review Required\nSlack"]
    Q -->|False| S{"HOT or WARM?"}
    S -->|True| T["Notify Sales in Slack"]
    T --> U["Create Follow-up Draft\nGmail — NOT sent"]
    U --> V["Record Draft Awaiting Approval\nAirtable"]
    S -->|False| W["COLD - CRM Nurture Only"]

    classDef decision fill:#fff4df,stroke:#b7791f,color:#422006
    classDef external fill:#f3f4f6,stroke:#64748b,color:#111827
    class D,I,N,Q,S decision
    class E,F,G,J,K,L,O,R,P,T,U,V external
```

## Routing behavior

- Invalid enquiries are logged and surfaced to sales.
- Returning prospects are flagged in the CRM and sales is notified; they do not continue through new-lead qualification.
- New leads are created in Airtable and sent to the AI qualification sub-workflow.
- Invalid AI output and leads requiring review are routed to manual review.
- HOT/WARM leads trigger a Slack notification and an unsent Gmail draft, which is tracked in Airtable.
- COLD leads are placed on the CRM nurture-only branch.

## Notes

The diagram represents the configured workflow graph. It does not claim live Airtable, Slack or Gmail operations were verified. Refer to the README's testing disclosure and implementation status.
