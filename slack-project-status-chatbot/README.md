# Slack Project Status Chatbot (n8n)

A Slack bot that answers project status questions in plain language. A teammate asks something like "Which projects are at risk?" in a channel; the bot reads the live project tracker in Google Sheets, has GPT-4o-mini compose an answer from that data only, and replies in Slack within seconds.

Built in n8n for the AI Product Architecture module (Week 5).

**Workflow file:** [`slack-project-status-chatbot.n8n.json`](slack-project-status-chatbot.n8n.json) (course reference implementation of the build)

## The problem

Project status lives in a tracker most people don't open. Anyone who needs an owner, a due date or what's blocked either digs through the sheet or messages the PM or TPM, who becomes the human lookup service. The bot puts the tracker where the team already works.

## How it works

```mermaid
flowchart LR
    A[Slack message] --> B[Webhook<br/>POST from Slack] --> C{Slack handshake?}
    C -- yes --> X[Echo challenge, stop]
    C -- no --> D[Filter<br/>skip bots, retries] --> E[Google Sheets<br/>fetch tracker] --> F[Format data] --> G[Project Status Agent<br/>GPT-4o-mini] --> H[Reply in Slack<br/>#project_updates]
    T[Error Trigger] --> U[Error alert<br/>#errors]
```

## Tools used

| Tool | Used for |
| --- | --- |
| n8n | Workflow platform |
| Slack app ("ProjectBot") | Bot user from a manifest; Events API subscription |
| n8n Webhook + Filter | Receives events, answers URL verification, drops bot messages and retries |
| Google Sheets | Project tracker: name, owner, status, priority, phase, due date, notes |
| n8n AI Agent + OpenAI GPT-4o-mini | Writes the answer from the sheet data |
| n8n Error Trigger | Posts failures to #errors |

## Design choices

- **Grounded answers only:** "never make up data"; if no project matches, the bot says so.
- **Answer shape fits the question:** single lookups return all fields; broad questions return a bulleted summary under 400 words in Slack formatting.
- **No loops or duplicates:** the filter ignores the bot's own messages and Slack retries.
- **Live data:** the sheet is read on every question.
- **Errors are visible:** a separate error path alerts #errors instead of failing silently.
