# Setup Guide

This guide takes the AI Business Operating System from zero to running in your own n8n instance.

---

## 1. Prerequisites

- An **n8n** instance (self-hosted via Docker, or n8n Cloud).
- A **Telegram bot** — create one with [@BotFather](https://t.me/BotFather) and copy its token.
- An **OpenRouter** account + API key — [openrouter.ai](https://openrouter.ai).
- A **Google account** with access to Google Sheets, Calendar, and Gmail.

---

## 2. Create credentials in n8n

In **n8n → Credentials**, create the following. (Names can be anything; you'll select them on each node after import.)

| Credential type | Used by | Notes |
|-----------------|---------|-------|
| **Telegram API** | WF1, WF2, WF3, WF4, WF5, WF6, WF7 | Paste your BotFather token. |
| **HTTP Header Auth** (for OpenRouter) | all AI nodes | Header **Name:** `Authorization`, **Value:** `Bearer YOUR_OPENROUTER_KEY`. |
| **Google Sheets OAuth2** | WF2, WF3, WF6, WF7 | Authorize your Google account. |
| **Google Calendar OAuth2** | WF4, WF6 | Authorize your Google account. |
| **Gmail OAuth2** | WF5 | Authorize your Google account. |

---

## 3. Set up the Google Sheet

Create one Google Sheet (this is the system's database). Add **two tabs**:

**Tab 1 — `Leads`** with this header row (row 1, exact names):

```
chatId | leadId | name | phone | email | businessType | requirement | source | priority | followUpDate | notes | status | createdDate | lastUpdated
```

**Tab 2 — `Tasks`** with this header row:

```
chatId | taskId | taskName | description | priority | dueDate | notes | status | createdDate | completedDate
```

Copy the Sheet **ID** from its URL:
`https://docs.google.com/spreadsheets/d/`**`THIS_IS_THE_ID`**`/edit`

---

## 4. Import the workflows

Import all seven JSON files (**WF1 → WF7**) from the `workflows/` folder into n8n.

> **Re-linking sub-workflows:** WF1 calls the others through *Execute Workflow* nodes that reference internal workflow IDs. After importing into a **new** instance, open WF1 and confirm each Execute Workflow node (WF2–WF7) points to the correct imported workflow; re-select it from the dropdown if needed.

---

## 5. Replace the placeholders

Search each workflow for these placeholders and fill them in:

| Placeholder | Where | Replace with |
|-------------|-------|--------------|
| `YOUR_LEADS_SHEET_ID` | WF2, WF3, WF6, WF7 (Google Sheets nodes) | Your Google Sheet ID from step 3. |
| `YOUR_TELEGRAM_CHAT_ID` | WF3, WF6 (Send nodes) | The chat ID the daily reports/reminders should go to (your own). |

> Tip: message your bot, then check `https://api.telegram.org/bot<TOKEN>/getUpdates` to find your numeric chat ID.

---

## 6. Choose your LLM (optional)

Every AI call uses `mistralai/mistral-7b-instruct` (very low cost). To change it, edit the `model` field inside the **JSON body** of each HTTP Request node. For a free option, try an OpenRouter free model such as `meta-llama/llama-3.1-8b-instruct:free`.

---

## 7. Activate

1. **Activate WF1** — this is the always-on Telegram listener.
2. **Activate WF3 and WF6** — these run on their daily schedules (9 AM and 8 AM).
3. WF2, WF4, WF5, WF7 do **not** need to be active — they run when WF1 calls them.

---

## 8. Test it

Message your Telegram bot:

| Command | Expected result |
|---------|-----------------|
| `New lead Ramesh, bakery, wants automation, high priority` | Lead saved to the `Leads` sheet + confirmation. |
| `Schedule meeting with Priya tomorrow 4-5pm about demo` | Calendar event created + confirmation. |
| `Write a proposal email for Arjun for coaching automation` | Gmail draft created + confirmation. |
| `Add task: Prepare demo, high, due Friday` | Task saved to the `Tasks` sheet + confirmation. |
| `report` | On-demand CEO report. |
| `follow up` | Today's follow-ups sent. |
| `hello` | Help message listing available commands. |

---

## Troubleshooting

- **401 on an AI step** → the OpenRouter HTTP Header Auth credential isn't selected on that node, or the key is wrong.
- **Empty follow-ups / report** → `followUpDate` must be stored as `YYYY-MM-DD`, and the Sheet tab must be named exactly `Leads` / `Tasks`.
- **Sub-workflow "not found"** → re-link the Execute Workflow nodes in WF1 (see step 4).
- **Wrong dates from "tomorrow/Friday"** → make sure your n8n instance timezone is set correctly (Settings → timezone).
