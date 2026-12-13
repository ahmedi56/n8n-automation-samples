# n8n automation samples

Two ready-to-import n8n workflows to show as portfolio pieces and sell as setup jobs.
All credentials are placeholders (`REPLACE_WITH_YOUR_CREDENTIAL`), so the files are safe to share.

| Folder | What it does | Services |
|---|---|---|
| `01-lead-capture/` | Website form lead → Google Sheets row + instant email reply + owner alert | Webhook, Google Sheets, Gmail |
| `02-daily-ai-email-digest/` | Every morning, AI summary of the last 24h of email → Telegram | Gmail, OpenAI, Telegram |

Each folder has:
- the workflow `.json` (import in n8n: *Workflows → Import from File*),
- `README.md` with a diagram and setup steps in English and Arabic,
- `PITCH.md` with a one-paragraph sales pitch in English and Arabic.

Built for n8n 1.x. The JSON structure is checked, but the files have not yet been run inside a live n8n, so do one test import before showing them to a client.

## License
MIT, see `LICENSE`.
