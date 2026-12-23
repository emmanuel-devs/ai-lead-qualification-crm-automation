# AI-Powered Lead Qualification & CRM Automation System

## Project Overview

An n8n-based lead management automation system designed for a digital agency receiving enquiries through its website.

The system validates incoming leads, detects returning prospects, uses AI to assess lead quality, updates a CRM, routes sales notifications according to qualification results, and prepares follow-up email drafts for human review.

The architecture separates lead intake, AI qualification, follow-up scheduling and error monitoring into reusable workflows.

**Project type:** Portfolio demonstration  
**Orchestration:** n8n  
**CRM:** Airtable  
**AI qualification:** OpenAI  
**Notifications:** Slack  
**Email drafting:** Gmail  
**Input:** Website enquiry webhook

> Portfolio disclosure: This project uses synthetic lead data and simulated external-service responses during testing. It demonstrates workflow architecture and decision logic. It is not presented as a fully live production deployment.

**For a business-focused explanation:** [Read the Client Overview](docs/client-overview.md) — the problem this system addresses, how the four workflows work together and what can be adapted for a client.

## Visual Architecture & Evidence

The workflow diagrams are documented in [Workflow Architecture](docs/architecture.md). The screenshots below show the n8n workflow canvases and Airtable CRM field configuration captured from the project.

These images document the implemented workflow structure and CRM schema. They do not claim live customer processing or independently prove that external Airtable, Slack or Gmail actions succeeded. Test limitations are described in [Testing and Verification](#5-testing-and-verification).

### n8n workflow canvases

#### 1. Lead Intake & Validation — main workflow

The main orchestration workflow receives enquiries, validates and normalizes lead data, checks for duplicates, invokes AI qualification, routes leads and records draft-approval status. Its saved canvas and repository screenshot now show a clearer left-to-right flow with exception branches.

![Main Lead Intake and Validation workflow](docs/screenshots/Lead%20Intake%20%26%20Validation%20(Main).PNG)

#### 2. AI Qualification & Scoring

A reusable sub-workflow receives lead details, applies qualification configuration, requests an AI assessment and validates the structured response.

![AI Qualification and Scoring workflow](docs/screenshots/Lead%20System%20-%20AI%20Qualification%20%26%20Scoring.PNG)

#### 3. Follow-up Tracking

The scheduled follow-up workflow identifies due leads, checks the follow-up limit and branches to draft preparation or a stop condition. The refreshed canvas exposes both decision branches and all ten nodes in one view.

![Follow-up Tracking workflow](docs/screenshots/Lead%20System%20-%20Follow-up%20Tracking.PNG)

#### 4. Error Handling & Monitoring

The shared error workflow classifies failures, attempts a Slack alert and includes a fallback email branch. Its recoverability label is guidance for an operator to assess and retry an execution manually; it does not automatically retry failed workflows. The fallback email path has not been live-tested because it could send a real message.

![Error Handling and Monitoring workflow](docs/screenshots/Lead%20System%20-%20Error%20Handling%20%26%20Monitoring.PNG)

### Airtable CRM schema

The **Agency CRM → Leads** table is configured with 22 fields covering lead identity, business and enquiry details, AI qualification, review status and follow-up tracking. The screenshots are split horizontally so the field names remain readable. Repeated anchor columns between captures help show continuity across the wide table.

**Lead identity and business details**

![CRM schema part 1](docs/screenshots/CRM%20Schema%20%E2%80%93%20Part%201.PNG)

**Enquiry details and qualification**

![CRM schema part 2](docs/screenshots/CRM%20Schema%20%E2%80%93%20Part%202.PNG)

**AI reasoning, review and validation**

![CRM schema part 3](docs/screenshots/CRM%20Schema%20%E2%80%93%20Part%203.PNG)

**Follow-up tracking fields**

![CRM schema part 4](docs/screenshots/CRM%20Schema%20%E2%80%93%20Part%204.PNG)

The Airtable grid is intentionally shown without customer records. These captures document the configured schema, not populated or processed lead data.

For the evidence inventory and capture notes, see the [Screenshot Evidence Guide](docs/screenshots/README.md).

---

## 1. System Architecture

The solution consists of four interconnected workflows.

### A. Lead Intake & Validation (Main Workflow)

**Purpose:** Receive and process new website enquiries.

Processing sequence:

1. Receive Lead Enquiry — accepts incoming webhook data.
2. Intake Config — holds configurable intake and follow-up settings.
3. Validate & Normalize Lead — checks required fields, validates email and normalizes input.
4. Is Lead Valid? — routes valid and invalid enquiries separately.
5. Find Existing Lead by Email — checks the CRM for an existing prospect.
6. Detect Duplicate — determines whether the enquiry belongs to a returning lead.
7. Is Duplicate? — routes duplicate and new enquiries separately.
8. Create Lead in CRM — creates a new lead record.
9. Qualify Lead (AI Sub-workflow) — invokes the dedicated AI qualification workflow.
10. AI Result Valid? — checks whether the AI response passed validation.
11. Update CRM with Qualification — saves the qualification outcome.
12. Requires Human Review? — determines whether the result needs manual assessment.
13. HOT or WARM? — separates priority sales enquiries from COLD enquiries.
14. Notify Sales in Slack — prepares a sales notification for HOT/WARM leads.
15. Create Follow-up Draft (NOT sent) — creates an email draft, not an outgoing email.
16. Record Draft Awaiting Approval — records the draft ID and pending-review status in the CRM.

Additional branches handle invalid enquiries, duplicate enquiries and leads requiring human review.

### B. AI Qualification & Scoring

**Purpose:** Evaluate lead quality consistently using structured criteria.

Processing sequence:

1. Receive Lead for Qualification — receives lead information from the main workflow.
2. Qualification Config — supplies the service and scoring assumptions.
3. Qualify Lead with AI — evaluates the supplied information.
4. Validate AI Response — checks the JSON structure, scoring breakdown, category thresholds and required fields.

Scoring model:

| Criterion | Maximum score |
|---|---:|
| Budget fit | 25 |
| Service fit | 25 |
| Purchase intent | 20 |
| Timeline | 15 |
| Enquiry quality | 15 |
| **Total** | **100** |

Lead classification:

- HOT: 75–100
- WARM: 45–74
- COLD: 0–44

The AI is instructed to assess only information supplied by the prospect. Unclear or incomplete information must not be treated as verified facts. Invalid AI output or uncertain qualification can trigger human review.

The current service and budget thresholds are demonstration assumptions and must be replaced with the actual agency's commercial policies before production use.

### C. Follow-up Tracking

**Purpose:** Identify due leads and prepare follow-up drafts for sales review.

Processing sequence:

1. Daily Follow-up Check — scheduled trigger.
2. Follow-up Config — defines follow-up intervals and limits.
3. Find Due Leads — retrieves relevant CRM records.
4. Normalise Due Leads — checks eligibility and excludes blocked records.
5. Follow-ups Remaining? — checks whether the lead is still within the follow-up limit.
6. Create Follow-up Draft (NOT sent) — prepares the next email draft.
7. Record Follow-up in CRM — records the draft ID and pending-approval status.
8. Remind Sales to Review Draft — notifies the sales team.

Leads marked for review, invalid, duplicate, awaiting approval, replied to or closed are excluded from normal follow-up processing. The workflow also checks the configured follow-up limit.

Draft creation does not count as a sent follow-up. The existing sent count and previous last-follow-up timestamp are preserved.

### D. Error Handling & Monitoring

**Purpose:** Centralize failure classification and administrator notification.

Processing sequence:

1. Error Trigger — receives production workflow failure events.
2. Classify Failure — extracts execution details and classifies the error.
3. Alert Admin in Slack — attempts to notify the administrator.
4. Fallback Email to Admin — provides an alternative notification route if Slack fails.

The error handler is configured as the shared error workflow for the main, AI qualification and follow-up workflows. Its recoverability classification is advisory: it identifies errors that may be safe for an operator to retry, but no automatic retry loop is implemented.

The fallback email node is configured to send an email. This branch has not been live-tested because doing so could send a real message.

---

## 2. Data Flow

The overall process is:

Website enquiry → Webhook intake → Validation → Duplicate detection → CRM record creation → AI qualification → Qualification validation → CRM update → Human-review gate → Sales routing → Draft creation → CRM draft tracking.

The follow-up process runs separately:

Scheduled check → CRM lookup → Eligibility filtering → Follow-up limit check → Draft creation → CRM tracking → Sales review notification.

Failure monitoring runs independently through the shared error handler.

---

## 3. CRM Data Structure

The Airtable base is named **Agency CRM**, with a **Leads** table.

The existing schema contains 22 fields:

- Lead identity: `lead_id`, `full_name`, `email`
- Business details: `company`, `website`, `service_required`
- Enquiry details: `budget`, `project_description`, `timeline`, `submitted_at`
- Qualification: `lead_score`, `lead_category`, `ai_summary`, `ai_reasoning`, `missing_information`, `recommended_action`, `requires_review`
- Operational tracking: `status`, `validation_notes`, `followup_count`, `next_follow_up_at`, `last_follow_up_at`

The implementation uses the existing `validation_notes` field to record duplicate-enquiry notes and email draft tracking information.

Dedicated fields for approval metadata and structured enquiry history are potential future improvements, not part of the verified current schema.

---

## 4. Human Oversight and Safety

The system is designed to avoid treating AI decisions as unquestionable.

- Invalid enquiries are routed for review.
- Invalid AI responses are prevented from proceeding as normal qualifications.
- Uncertain qualifications can be escalated.
- Duplicate enquiries are flagged rather than automatically treated as new prospects.
- Email content is drafted but not automatically sent.
- CRM records are updated to indicate that drafts are awaiting approval.
- Follow-up eligibility checks prevent repeated or inappropriate contact.

A complete human approval and controlled email-sending workflow remains a future implementation requirement.

---

## 5. Testing and Verification

The project has been tested with synthetic data and pinned external-node outputs.

Test scenarios include:

- HOT lead qualification
- WARM lead qualification
- COLD lead routing
- Duplicate lead detection
- Invalid enquiry handling
- Human-review routing
- Malformed AI response
- Follow-up eligibility and draft tracking
- Recoverable error classification

Recent verification also confirmed that the main HOT path reached its draft-tracking node and the follow-up workflow reached its CRM tracking and sales reminder nodes.

**Testing limitation:** Pinned outputs simulate credentialed external services. Successful workflow execution does not establish that live Airtable writes, Slack notifications or Gmail operations have all been verified.

The Slack-to-email fallback is structurally connected but has not been dynamically tested.

---

## 6. Current Implementation Status

| Component | Status |
|---|---|
| Main intake architecture | Implemented |
| Input validation | Implemented |
| Duplicate detection | Implemented |
| AI qualification and scoring | Implemented |
| AI response validation | Implemented |
| Lead routing | Implemented |
| Human-review routing | Implemented |
| Gmail draft generation | Implemented with simulated test evidence |
| Initial draft tracking | Implemented; simulated test evidence |
| Follow-up eligibility logic | Implemented |
| Follow-up draft tracking | Implemented; simulated test evidence |
| Shared error workflow | Configured and published |
| Live external integration verification | Pending |
| Human approval and controlled sending | Pending |
| Structured enquiry-history storage | Future improvement |
| Main intake canvas organization | Updated; all 23 nodes and exception branches visible |
| Follow-up canvas organization | Updated; all ten nodes and both branches visible |

---

## 7. Production Considerations

Before real business deployment:

1. Replace demonstration scoring assumptions with approved agency policies.
2. Verify all external credentials and integrations.
3. Implement a human approval interface and controlled email-sending workflow.
4. Confirm CRM field mappings and error recovery against real records.
5. Test Slack failure and fallback email safely.
6. Review follow-up consent, suppression and contact-frequency rules.
7. Perform end-to-end testing with authorized test accounts.
8. Activate the main and follow-up workflows only after approval.

---

## Project Objective

Demonstrate how a digital agency can use workflow automation and AI-assisted qualification to organize incoming enquiries, prioritize sales opportunities, maintain CRM records and reduce manual follow-up work while retaining human control over customer communication.
