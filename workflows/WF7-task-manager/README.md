# WF7 · Task Manager

Turns a free-text task message into a structured row in the `Tasks` sheet.

## Trigger
- Called by **WF1** when the intent is `task`.

## Flow
1. **Extract Task Text** — reads `chatId` and `text` from the router.
2. **Parse Task Details via OpenRouter** — extracts `taskName`, `description`, `priority`, `dueDate`, `notes`, using **today's live date** for relative terms.
3. **Parse Task JSON** — adds `taskId`, `status=Pending`, and dates.
4. **Save Task to Google Sheets** — **appends** a new row to the `Tasks` tab.
5. **Confirm Task Saved** — replies to the requester on Telegram.

## Sheet: `Tasks`
Header row:
```
chatId | taskId | taskName | description | priority | dueDate | notes | status | createdDate | completedDate
```

## Setup
- Replace `YOUR_LEADS_SHEET_ID` (same sheet as WF2/WF6; this writes to the `Tasks` tab).
- Credentials: Google Sheets OAuth2, OpenRouter, Telegram.

## Example
> "Add task: Prepare automation demo, High priority, due Friday"
