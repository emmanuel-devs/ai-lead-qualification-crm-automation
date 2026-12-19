# Workflow Architecture

This document describes the workflow graphs currently saved in the n8n instance. It is an architecture reference, not evidence of live external-service delivery.

## System overview

```mermaid
flowchart TD
    A[Website enquiry] --> B[Lead Intake & Validation]
    B -->|New valid lead| C[AI Qualification & Scoring]
    C --> D[Qualification result validation]
    D --> E[CRM qualification update]
    E --> F{Human review required?}
    F -->|No| G{HOT or WARM?}
    G -->|HOT / WARM| H[Slack sales notification]
    H --> I[Gmail follow-up draft - not sent]
    I --> J[CRM: draft awaiting approval]
    G -->|COLD| K[CRM nurture-only route]
    F -->|Yes| L[Manual review queue + Slack alert]
    B -->|Invalid| M[Invalid lead review + Slack alert]
    B -->|Returning lead| N[Duplicate flag + Slack alert]
    O[Daily follow-up schedule] --> P[Follow-up Tracking]
    P --> Q[CRM lookup and eligibility checks]
    Q --> R[Gmail follow-up draft - not sent]
    R --> S[CRM follow-up tracking]
    S --> T[Slack review reminder]
    U[Shared error handler] -. monitors configured workflows .-> B
    U -.-> C
    U -.-> P
```

The main intake workflow invokes the AI qualification workflow as a sub-workflow. The error handler is configured as the shared error workflow for the main, AI qualification and follow-up workflows.

## 1. Lead Intake & Validation (Main Workflow)

```mermaid
flowchart TD
    A[Receive Lead Enquiry] --> B[Intake Config]
    B --> C[Validate & Normalize Lead]
    C --> D{Is Lead Valid?}
    D -->|No| E[Log Invalid Lead for Review]
    E --> F[Alert Sales - Invalid Enquiry]
    D -->|Yes| G[Find Existing Lead by Email]
    G --> H[Detect Duplicate]
    H --> I{Is Duplicate?}
    I -->|Yes| J[Flag Duplicate in CRM]
    J --> K[Alert Sales - Returning Lead]
    I -->|No| L[Create Lead in CRM]
    L --> M[Qualify Lead - AI Sub-workflow]
    M --> N{AI Result Valid?}
    N -->|No| O[Mark Lead for Manual Review]
    N -->|Yes| P[Update CRM with Qualification]
    P --> Q{Requires Human Review?}
    Q -->|Yes| O
    O --> R[Alert Sales - Human Review Required]
    Q -->|No| S{HOT or WARM?}
    S -->|HOT / WARM| T[Notify Sales in Slack]
    T --> V[Create Follow-up Draft - NOT sent]
    V --> W[Record Draft Awaiting Approval]
    S -->|COLD| X[COLD - CRM Nurture Only]
```

## 2. AI Qualification & Scoring

```mermaid
flowchart LR
    A[Receive Lead for Qualification] --> B[Qualification Config]
    B --> C[Qualify Lead with AI]
    C --> D[Validate AI Response]
    D --> E[Structured qualification result]
```

Scoring weights: budget fit 25, service fit 25, purchase intent 20, timeline 15 and enquiry quality 15 (100 total). Categories: HOT 75–100, WARM 45–74 and COLD 0–44. These are demonstration assumptions, not universal sales rules.

## 3. Follow-up Tracking

```mermaid
flowchart TD
    A[Daily Follow-up Check] --> B[Follow-up Config]
    B --> C[Find Due Leads]
    C --> D[Normalise Due Leads]
    D --> E{Follow-ups Remaining?}
    E -->|Yes| F[Create Follow-up Draft - NOT sent]
    F --> G[Record Follow-up in CRM]
    G --> H[Remind Sales to Review Draft]
    E -->|No| I[Mark Follow-up Limit Reached]
    I --> J[Tell Sales Limit Reached]
```

Eligibility filtering excludes leads that are invalid, duplicates, under review, awaiting approval, replied to or closed. Draft creation is not equivalent to sending an email; the sent count and previous last-follow-up timestamp are preserved.

## 4. Error Handling & Monitoring

```mermaid
flowchart LR
    A[Error Trigger] --> B[Classify Failure]
    B --> C[Alert Admin in Slack]
    C -->|Slack error output| D[Fallback Email to Admin]
```

The fallback email path is connected but has not been dynamically tested because it could send a real message.

## Evidence and implementation boundary

- Diagrams are derived from the saved n8n node and connection definitions.
- Workflow tests use synthetic lead data and pinned external-node outputs.
- Pinned outputs simulate credentialed services; they do not prove live Airtable writes, Slack delivery or Gmail operations.
- The main intake, AI qualification and follow-up workflows are not published/active. The shared error handler is published/active.
- Email drafts are created for human review; automated approval and sending are not implemented.
