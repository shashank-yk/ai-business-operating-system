# WF6 · Daily CEO Report

A morning snapshot of your business: leads, tasks, and meetings, plus an AI-generated "focus for today".

## Triggers
- **Daily 8 AM** (Schedule Trigger) — the automated morning report.
- **On-demand** via WF1 when the intent is `report`.

## Flow
1. **Read Leads Sheet**, **Read Tasks Sheet**, **Read Todays Calendar Events** — run in parallel.
2. **Aggregate Lead / Task / Calendar Stats** — compute totals, hot leads, follow-ups due, pending/overdue tasks, meetings today.
3. **Combine All Stats** — a Merge (3 inputs, by position) into a single object.
4. **Generate CEO Insight via OpenRouter** — a 2-sentence actionable recommendation.
5. **Build CEO Report** → **Send CEO Report to Telegram**.

## Setup
- Replace `YOUR_LEADS_SHEET_ID` (the sheet must have both `Leads` and `Tasks` tabs) and `YOUR_TELEGRAM_CHAT_ID`.
- Credentials: Google Sheets OAuth2, Google Calendar OAuth2, OpenRouter, Telegram.

## Notes
- The Merge node is configured for **3 inputs** so lead, task, and calendar stats all reach the report.
- Hot leads = rows with `priority = High`; follow-ups due = `followUpDate` equals today.
