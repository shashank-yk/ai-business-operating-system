# WF3 · Follow-Up Reminder

Finds leads due for follow-up today and sends you AI-drafted reminder messages.

## Triggers
- **Daily 9 AM** (Schedule Trigger) — the primary, automated run.
- **On-demand** via WF1 when the intent is `followup`.

## Flow
1. **Read All Leads** — pulls the full `Leads` sheet.
2. **Filter Todays Follow-Ups** — keeps rows where `followUpDate` equals today.
3. **Generate Follow-Up Message via OpenRouter** — drafts a short professional message per lead.
4. **Build Follow-Up Item** — assembles the reminder payload.
5. **Send Follow-Up Reminder** — sends it to your Telegram chat.

## Setup
- Replace `YOUR_LEADS_SHEET_ID` and `YOUR_TELEGRAM_CHAT_ID`.
- Credentials: Google Sheets OAuth2, OpenRouter, Telegram.

## Notes
- `followUpDate` must be stored as `YYYY-MM-DD` for the date match to work.
- Set your n8n instance timezone so "today" matches your local day.
