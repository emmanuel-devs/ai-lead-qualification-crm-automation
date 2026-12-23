# Screenshot Evidence Checklist

The portfolio evidence set contains eight genuine screenshots: four n8n workflow canvases and four Airtable schema views. Add the original image files to this folder using the filenames below.

## n8n workflow screenshots

1. `01-main-intake-workflow.png` — Lead Intake & Validation (Main) canvas.
2. `02-ai-qualification-workflow.png` — AI Qualification & Scoring sub-workflow canvas.
3. `03-follow-up-tracking-workflow.png` — Follow-up Tracking canvas.
4. `04-error-handling-workflow.png` — Error Handling & Monitoring canvas.

## Airtable CRM schema screenshots

5. `05-crm-schema-part-1.png` — first horizontal section of the Leads table fields.
6. `06-crm-schema-part-2.png` — second horizontal section of the Leads table fields.
7. `07-crm-schema-part-3.png` — third horizontal section of the Leads table fields.
8. `08-crm-schema-part-4.png` — final horizontal section, including follow-up tracking fields.

The Airtable table may contain no records. These images document the existing 22-field CRM schema; they are not intended to demonstrate populated customer data.

## Capture and privacy guidance

- Use genuine screenshots captured from the actual n8n editor and Airtable. Do not recreate workflow canvases in a graphics tool and label them as n8n screenshots.
- Keep workflow node names and connections as legible as practical. A full-canvas view is useful for context; add a close-up only if important labels cannot otherwise be read.
- Keep Airtable column headers visible. Multiple horizontal views are preferable to one compressed image with unreadable field names.
- Use synthetic names, emails and company details only.
- Blur or crop API keys, credential values, authentication headers, private webhook URLs, personal email addresses, workspace identifiers and customer data.
- Do not present pinned/mock node outputs as live integration proof. If execution screenshots are added later, label them as synthetic/pinned-data tests.
- Avoid testing the error-handler fallback if it could send a real email.

## Embedding screenshots

After the PNG files have been committed to this folder, embed selected images in the root README with relative paths, for example:

```md
![Main intake workflow](docs/screenshots/01-main-intake-workflow.png)
```

Until the image files are added, the diagrams in [docs/architecture.md](../architecture.md) provide the documented workflow architecture.
