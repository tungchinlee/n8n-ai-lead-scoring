# Free n8n workflow: AI lead scoring → Google Sheets + Slack

![workflow](images/3-leads.jpg)

A ready-to-import n8n workflow. Point any website form at the webhook. An AI model scores each lead 1-10 and writes a one-line reason. Every lead is saved to Google Sheets; leads scoring 7+ also ping a Slack channel.

## Import
1. In n8n: top-right menu > **Import from File** > pick `ai-lead-scoring.json`
2. Open each node with a red warning and connect your credentials (OpenAI, Google Sheets, Slack)
3. Follow the green sticky note in the workflow (Sheet ID, Slack channel, form fields)
4. Activate, then POST your form data to `/webhook/new-lead`

Tested: imports cleanly into n8n 3.4.5 (self-hosted, Docker). Default model is gpt-5-mini; you can swap the chat model node for Claude / Anthropic.

AI scores can be wrong. Treat them as a sorting hint, not a decision.

## Want more?
- **Full pack ($19):** this workflow plus AI Gmail triage with reply drafts, and invoice PDF → Google Sheets extraction: https://tungli.gumroad.com/l/ecjzgd
- **Custom build:** I build n8n automations and AI agents for your stack: https://www.fiverr.com/tungchin_lee

## License
MIT
