# AI Business Operating System

A connected, AI-powered business assistant built entirely on **n8n**. You talk to it through a single **Telegram** bot, and it routes your message to the right workflow — capturing leads, drafting emails, booking meetings, managing tasks, sending follow-ups, and delivering a daily "CEO report" — all backed by **Google Sheets**, **Google Calendar**, **Gmail**, and an **LLM** (via OpenRouter).

Instead of seven disconnected automations, this is one **command-center**: a Telegram intent-router fans out to six specialized sub-workflows that share a single Google Sheet as their database.

---

## How it works

```mermaid
flowchart TD
    TG([Telegram User]) --> R[WF1 · Command Router<br/>AI intent classification]
    R -->|new_lead| W2[WF2 · Lead Management]
    R -->|followup| W3[WF3 · Follow-Up Reminder]
    R -->|schedule| W4[WF4 · Calendar Booking]
    R -->|email| W5[WF5 · Email Drafting]
    R -->|report| W6[WF6 · Daily CEO Report]
    R -->|task| W7[WF7 · Task Manager]
    R -->|unknown| H[Help reply]

    C1([Cron · 9 AM]) --> W3
    C2([Cron · 8 AM]) --> W6

    W2 --> SH[(Google Sheets<br/>Leads / Tasks)]
    W3 --> SH
    W6 --> SH
    W7 --> SH
    W4 --> CAL[(Google Calendar)]
    W6 --> CAL
    W5 --> GM[(Gmail Drafts)]
```

Every workflow that needs natural-language understanding calls an LLM through OpenRouter (model: `mistralai/mistral-7b-instruct`, swappable).

---

## The 7 workflows

| # | Workflow | Trigger | What it does |
|---|----------|---------|--------------|
| **WF1** | [Telegram Command Router](workflows/WF1-telegram-command-router) | Telegram message | Classifies your message intent with AI and routes it to the right sub-workflow (or replies with help). |
| **WF2** | [Lead Management](workflows/WF2-lead-management) | Called by WF1 (`new_lead`) | Extracts structured lead details from free text and appends them to the `Leads` sheet. |
| **WF3** | [Follow-Up Reminder](workflows/WF3-followup-reminder) | Daily 9 AM + on-demand | Finds leads due for follow-up today and sends AI-drafted reminder messages. |
| **WF4** | [Calendar Booking](workflows/WF4-calendar-booking) | Called by WF1 (`schedule`) | Parses a meeting request and creates a Google Calendar event. |
| **WF5** | [Email Drafting Agent](workflows/WF5-email-drafting-agent) | Called by WF1 (`email`) | Writes a professional email and saves it as a Gmail draft for review. |
| **WF6** | [Daily CEO Report](workflows/WF6-daily-ceo-report) | Daily 8 AM + on-demand | Aggregates leads, tasks, and meetings, then sends an AI "focus for today" summary. |
| **WF7** | [Task Manager](workflows/WF7-task-manager) | Called by WF1 (`task`) | Parses a task from text and appends it to the `Tasks` sheet. |

---

## Tech stack

- **n8n** — workflow orchestration (self-hosted or cloud)
- **Telegram Bot API** — the single user interface
- **OpenRouter** — LLM access for intent detection, extraction, and drafting
- **Google Sheets** — lightweight database (`Leads` + `Tasks` tabs)
- **Google Calendar** — meeting creation
- **Gmail** — email drafts

---

## Quick start

1. Import the seven JSON files from [`workflows/`](workflows) into your n8n instance.
2. Create the required credentials (Telegram, OpenRouter, Google Sheets, Google Calendar, Gmail).
3. Set up the Google Sheet and replace the placeholders.
4. Activate WF1 and the scheduled workflows.

👉 Full step-by-step instructions: **[docs/SETUP.md](docs/SETUP.md)**

---

## Repository structure

```
ai-business-operating-system/
├── README.md
├── LICENSE
├── docs/
│   └── SETUP.md
└── workflows/
    ├── WF1-telegram-command-router/   (workflow + README)
    ├── WF2-lead-management/
    ├── WF3-followup-reminder/
    ├── WF4-calendar-booking/
    ├── WF5-email-drafting-agent/
    ├── WF6-daily-ceo-report/
    └── WF7-task-manager/
```

---

## Author

**Shashank Y K** — Generative AI & Automation Engineer
[Portfolio](https://shashank-yk.github.io/Portfolio-website/) · [GitHub](https://github.com/shashank-yk) · [LinkedIn](https://www.linkedin.com/in/shashank-yk)

## License

Released under the [MIT License](LICENSE).
