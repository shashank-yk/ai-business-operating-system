# WF1 · Telegram Command Router

The brain of the system. Every Telegram message hits this workflow first; it uses an LLM to classify your intent and routes the message to the correct sub-workflow.

## Trigger
- **Telegram message** received by the bot.

## Flow
1. **Telegram Message Received** — trigger on any incoming message.
2. **Extract Message Text** — pulls `chatId`, `text`, `userId`, `username` from the raw update.
3. **Detect Intent via OpenRouter** — LLM classifies the text into one intent word.
4. **Parse Intent** — normalizes the result to `{ chatId, text, intent }`.
5. **Route by Intent** — a Switch that forwards to the matching sub-workflow.

## Intents → routes

| Intent | Goes to |
|--------|---------|
| `new_lead` | WF2 · Lead Management |
| `followup` | WF3 · Follow-Up Reminder |
| `schedule` | WF4 · Calendar Booking |
| `email` | WF5 · Email Drafting Agent |
| `report` | WF6 · Daily CEO Report |
| `task` | WF7 · Task Manager |
| anything else | **Send Help Message** (lists available commands) |

## Setup
- **Telegram API** credential (the bot).
- **OpenRouter** HTTP Header Auth credential.
- After importing, confirm each *Execute Workflow* node points to the correct WF2–WF7.

## Notes
- The router passes a flat `{ chatId, text, intent }` object to every sub-workflow — the sub-workflows read these fields directly.
