# WF2 · Lead Management

Turns a free-text lead message into a structured row in the `Leads` sheet.

## Trigger
- Called by **WF1** when the intent is `new_lead` (Execute Workflow, passthrough).

## Flow
1. **Extract Lead Text** — reads `chatId`, `text`, `intent` from the router.
2. **Extract Lead Data via OpenRouter** — LLM extracts structured fields and returns raw JSON.
3. **Parse Lead JSON** — repairs/normalizes the JSON, adds `leadId`, `status=New`, and dates.
4. **Save Lead to Google Sheets** — **appends** a new row to the `Leads` tab.
5. **Confirm Lead Saved** — replies to the requester on Telegram.

## Sheet: `Leads`
Header row:
```
chatId | leadId | name | phone | email | businessType | requirement | source | priority | followUpDate | notes | status | createdDate | lastUpdated
```

## Setup
- Replace `YOUR_LEADS_SHEET_ID`.
- Credentials: Google Sheets OAuth2, OpenRouter, Telegram.

## Example
> "New lead Ramesh, bakery owner, wants WhatsApp automation, high priority, follow up 2026-06-20"

## Notes
- Uses **append** (every lead becomes its own row) and replies to whichever chat sent the message.
