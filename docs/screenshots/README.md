# Screenshot Evidence

This folder contains eight genuine screenshots captured from the n8n workflow editor and Airtable CRM. The images document the current workflow canvases and the configured Leads table schema.

## n8n workflow screenshots

1. `Lead Intake & Validation (Main).PNG` — main intake canvas showing the validation, duplicate-check, AI qualification, routing and draft-tracking branches. **Refresh required:** the saved workflow canvas has since been rearranged, so this image shows the previous layout.
2. `Lead System - AI Qualification & Scoring.PNG` — AI sub-workflow showing the qualification input, configuration, AI assessment and response-validation nodes.
3. `Lead System - Follow-up Tracking.PNG` — scheduled follow-up overview showing the due-lead lookup, follow-up limit decision and its two outcomes. The refreshed capture shows all ten nodes and both decision branches in one view.
4. `Lead System - Error Handling & Monitoring.PNG` — shared error workflow showing failure classification, Slack notification and fallback email branches.

## Airtable CRM schema screenshots

5. `CRM Schema – Part 1.PNG` — lead identity and business-detail columns, including `lead_id`, `full_name`, `email`, `company`, `website`, `service_required` and `budget`.
6. `CRM Schema – Part 2.PNG` — enquiry and qualification columns, including `project_description`, `timeline`, `submitted_at`, `lead_score`, `lead_category` and `ai_summary`.
7. `CRM Schema – Part 3.PNG` — AI reasoning, missing information, recommended action, review status, lead status and validation notes.
8. `CRM Schema – Part 4.PNG` — final follow-up tracking columns: `followup_count`, `next_follow_up_at` and `last_follow_up_at`, with repeated anchor columns for continuity.

The Airtable captures show the configured schema with an empty grid. They document field configuration, not populated customer records or successful live processing. The screenshots overlap on a few anchor fields because the table is wider than one screen.

## Evidence and verification boundaries

- Workflow screenshots show the canvas structure and node connections at the time of capture; they do not by themselves prove that a workflow is active or that every external service operation succeeded. The main intake screenshot is older than the current saved canvas and should be replaced with a fresh capture.
- The AI qualification screenshot shows the workflow's four-node structure. The AI node is pinned in the captured editor view.
- The refreshed follow-up screenshot shows all ten nodes and both decision branches in one view; consult [the architecture diagrams](../architecture.md) and the root README for the documented processing sequence.
- The error-handler fallback email is configured but has not been live-tested because it could send a real message.
- Test executions used synthetic data and pinned external-node outputs. Do not describe those results as live customer transactions or verified external writes.

## Privacy and maintenance

- Use synthetic names, emails and company details only.
- Never commit API keys, credential values, authentication headers, private webhook URLs, personal email addresses or real customer data.
- If new screenshots are captured, keep node labels and connections readable. A full-canvas overview can be supplemented with close-ups when necessary.
- If a workflow changes materially, replace its screenshot and update the matching description in this guide and the root README.
