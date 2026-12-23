# AI Lead Qualification & CRM Automation

## Turn incoming enquiries into an organized sales process

When enquiries arrive through a website, the work does not end with receiving a form submission. Someone still has to check the details, identify returning prospects, decide which enquiries deserve attention first, update the CRM and remember when to follow up.

This system demonstrates how those steps can be connected into one coordinated workflow using automation and AI-assisted qualification.

**The business outcome:** a more organized enquiry pipeline, clearer sales priorities and less repetitive administrative work—while keeping people in control of customer communication.

## How the system works

### 1. Capture and organize every enquiry

A website enquiry enters through a webhook. The workflow checks required information, normalizes the submitted details and looks for an existing lead.

- Invalid submissions are separated for review.
- Returning prospects are identified rather than blindly added as new leads.
- New enquiries are added to the CRM for qualification.

### 2. Use AI to help prioritize opportunities

A dedicated AI workflow assesses each new enquiry against configurable criteria such as budget fit, service fit, purchase intent, timeline and enquiry quality.

The result is checked for a valid structure before it is used. Leads can then be categorized as HOT, WARM or COLD, with uncertain or invalid results routed for human review.

AI supports the decision process; it does not replace the sales team's judgment.

### 3. Route the next action

The main workflow uses the qualification result to determine the next step.

- Priority HOT and WARM enquiries are routed for sales attention.
- COLD enquiries are kept in the CRM nurture path.
- Enquiries that need clarification or manual assessment are flagged for review.

This gives the team a consistent starting point instead of treating every enquiry as equally urgent.

### 4. Prepare follow-ups without sending them automatically

A scheduled workflow checks which leads are eligible for follow-up, applies the configured contact limit and prepares an email draft for review.

The draft is recorded in the CRM and the sales team is reminded to review it. Creating a draft is not treated as sending an email; customer communication remains under human control.

### 5. Make failures easier to identify

A shared error-handling workflow classifies execution failures and attempts to notify an administrator through Slack, with a fallback email route configured.

The classification helps an operator assess whether a retry may be appropriate. It does not automatically retry failed workflows.

## The architecture

The solution is separated into four reusable n8n workflows. The diagram below the overview explains how they connect to the CRM, AI service, notification channels and sales team.

**[View the client-facing architecture diagram](client-architecture.md)**


| Workflow | Responsibility |
|---|---|
| Lead Intake & Validation | Receives enquiries, validates data, checks duplicates and coordinates the process |
| AI Qualification & Scoring | Assesses lead fit and validates the structured result |
| Follow-up Tracking | Finds eligible leads, prepares drafts and records review status |
| Error Handling & Monitoring | Classifies failures and routes administrator alerts |

**Connected services:** n8n for orchestration, Airtable for CRM records, OpenAI for AI-assisted qualification, Slack for notifications and Gmail for email drafts.

## Designed around the business—not just the tools

The workflow structure is an example of how these capabilities can be adapted to a real company's sales process. Qualification criteria, CRM fields, routing rules, notification channels, follow-up timing and approval steps can be configured around the client's services and operating policies.

The same approach can be adapted for agencies, service businesses and other teams that receive enquiries online and need a clearer way to manage them.

## What this implementation demonstrates

- A modular, multi-workflow automation architecture.
- Validation and duplicate-aware lead intake.
- AI-assisted scoring with structured-response checks.
- Separate paths for priority, nurture and human-review cases.
- CRM updates and follow-up draft tracking.
- Centralized failure classification and notification design.
- Human oversight before customer-facing email is sent.

## Implementation note

This repository is a portfolio architecture demonstration. Test scenarios use synthetic lead information and simulated or pinned external-service responses. It demonstrates the workflow design and decision logic; it does not claim live customer processing or verified production integrations.

A client implementation would be configured and tested against the client's actual CRM, communication accounts, qualification rules, consent requirements and approval process.

---

**Built by Bricks & Frame**  
AI automation and digital systems designed around practical business workflows.
