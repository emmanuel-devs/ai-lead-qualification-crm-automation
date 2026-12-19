# Screenshot Evidence Checklist

Add genuine screenshots exported or captured from the n8n editor and Airtable. Do not recreate workflow canvases in a graphics tool and label them as n8n screenshots.

## Recommended files

Save screenshots in this folder using these filenames:

1. `01-system-overview.png` — optional overview image or a clean composite showing how the four workflows relate.
2. `02-main-intake-workflow.png` — full Lead Intake & Validation canvas, zoomed so node names and branches are legible.
3. `03-ai-qualification-workflow.png` — AI qualification sub-workflow canvas.
4. `04-follow-up-workflow.png` — Follow-up Tracking canvas.
5. `05-error-handling-workflow.png` — Error Handling & Monitoring canvas.
6. `06-crm-leads-schema.png` — Airtable Leads table field names, with synthetic records or empty rows.
7. `07-execution-evidence.png` — a successful synthetic test execution showing the relevant node path, if the execution view can be captured without exposing private data.

## Capture guidance

- Capture from the actual n8n editor, not a recreated diagram.
- Use fit-to-screen, then zoom in enough that the node labels remain readable.
- For the main workflow, capture the complete canvas and, if needed, a second close-up of the validation, duplicate, review and HOT/WARM branches.
- Keep the AI and follow-up workflows separate; do not combine them into one image if labels become too small.
- Use synthetic names, emails and company details only.
- Blur or crop API keys, credential names if sensitive, webhook URLs, personal email addresses, workspace identifiers and any customer data.
- Do not show credential values, authentication headers, private webhook URLs or live customer records.
- Do not present pinned/mock node outputs as live integration proof. Label any execution screenshot as a synthetic/pinned-data test.
- Avoid screenshots of the error fallback test unless it is safe and cannot send a real email.

## Embedding screenshots

Once the PNG files have been added to this folder, embed them in the root README with relative paths, for example:

```md
![Main intake workflow](docs/screenshots/02-main-intake-workflow.png)
```

Until genuine screenshots are added, the architecture diagrams in [docs/architecture.md](../architecture.md) provide the visual workflow explanation.
