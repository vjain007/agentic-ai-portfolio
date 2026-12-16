# E-commerce Review Response Agent

An agent that reads customer product reviews, decides which ones need a response, and drafts a personalized apology and resolution email for each negative review. Positive and neutral reviews are marked "No response required".

Built for the E-commerce Customer Support project in the Agentic AI Fundamentals module (Week 1).

## How it works

```mermaid
flowchart LR
    A[Reviews sheet] --> B{Sentiment and issue}
    B -- positive / neutral --> C[No response required]
    B -- negative --> D[Draft email<br/>apology, ownership, remedy, next step]
    C --> E[Write back to sheet]
    D --> E
```

## Example

| Review | Agent output |
| --- | --- |
| "Works as expected. The quality is good and delivery was on time." | No response required |
| "The product arrived damaged and is not working properly… broken packaging." | Apology, full replacement with expedited shipping, request for order details, note that packaging and QC will be investigated |
| "Worked fine for first few days, but later it stopped working, I am looking to have refund." | Apology, immediate refund (or replacement if preferred), request for order number |

## Design choices

- **Respond only where it matters:** the agent drafts replies only for negative reviews.
- **Remedy matches the complaint:** refunds when asked for, replacements for damage, escalation to quality control for defects.
- **Human in the loop:** drafts are written to the sheet for a support agent to review and send.

## Tools used

No-code agent builder with an LLM, Google Sheets.
