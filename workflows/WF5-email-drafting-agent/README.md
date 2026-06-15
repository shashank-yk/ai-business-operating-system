# WF5 · Email Drafting Agent

Writes a professional email from a short instruction and saves it as a Gmail **draft** for you to review and send.

## Trigger
- Called by **WF1** when the intent is `email`.

## Flow
1. **Extract Email Request** — reads `chatId` and `text` from the router.
2. **Generate Email via OpenRouter** — produces a `subject` and HTML `emailBody`.
3. **Parse Email Content** — normalizes the JSON.
4. **Save Draft to Gmail** — creates a draft (does **not** send).
5. **Confirm Email Drafted** — tells you the draft is ready.

## Setup
- Credentials: Gmail OAuth2, OpenRouter, Telegram.

## Examples
> "Write a proposal email for Ramesh for coaching automation"
> "Write a follow-up email for Priya real estate lead"

## Notes
- By design this only **drafts** — you review and hit send in Gmail. Safe by default.
