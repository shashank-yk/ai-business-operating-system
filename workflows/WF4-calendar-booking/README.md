# WF4 · Calendar Booking

Turns a plain-language scheduling request into a Google Calendar event.

## Trigger
- Called by **WF1** when the intent is `schedule`.

## Flow
1. **Extract Schedule Text** — reads `chatId` and `text` from the router.
2. **Parse Schedule Details via OpenRouter** — extracts `clientName`, `title`, `startDateTime`, `endDateTime`, `description` as ISO-8601, using **today's live date** for relative terms ("tomorrow", "Friday").
3. **Parse Meeting Details** — normalizes the parsed JSON.
4. **Create Calendar Event** — creates the event on your primary Google Calendar.
5. **Confirm Meeting Booked** — replies with the event link.

## Setup
- Credentials: Google Calendar OAuth2, OpenRouter, Telegram.

## Example
> "Schedule meeting with Ramesh tomorrow 4PM to 5PM about automation project"

## Notes
- Relative dates depend on your n8n instance timezone being set correctly.
