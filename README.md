# Photobooth n8n

Automated photobooth web frontend integrated with an **n8n** workflow.

## Structure

- `frontend/index.html` — Browser-based photobooth capture interface
- `n8n-workflow/workflow.json` — Exported n8n automation workflow for processing captured photos

## Usage

1. Import `n8n-workflow/workflow.json` into your n8n instance and activate the webhook.
2. Open `frontend/index.html` in a browser (or serve it via a local HTTP server) and point it to your n8n webhook URL.
