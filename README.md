## Key Features

* **Text & Voice Chat** — Interact naturally using text or voice commands.
* **Email Automation** — Read, summarize, and send emails automatically.
* **Calendar Management** — Create events and check Google Calendar schedules.
* **Voice AI** — Converts speech to text and replies with text or audio.
* **Image Analysis** — Understands and describes images using GPT-4o.
* **Web Search** — Fetches real-time information from the internet.

## Tech Stack

| Component       | Technology                     |
| --------------- | ------------------------------ |
| Automation      | n8n                            |
| Messaging       | Telegram Bot API               |
| AI Models       | Google Gemini, OpenAI GPT-4o   |
| Google Services | Gmail API, Google Calendar API |
| Web Search      | SERP API                       |
| AI Framework    | LangChain                      |

## Setup

1. Import `ai-agent.json` into n8n.
2. Add API keys and Google credentials.
3. Run or activate the workflow.

## Workflow

Telegram → Message Processing → AI Response → Email/Calendar/Web Actions → Reply to User.
