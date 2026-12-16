# Checkout Incident Detection Agent (Zapier)

An e-commerce operations agent that reviews new checkout events, decides whether each one needs attention, and publishes a clean command for downstream systems. It does not execute fixes; it only publishes intent and keeps its own state.

Built in Zapier for the Agentic AI Fundamentals module (Week 1).

## The problem

At scale, hundreds of checkout events arrive every hour, and payment failures directly hit revenue. Manually triaging each one isn't practical, so teams either miss real incidents or drown in noise.

## How it works

```mermaid
flowchart LR
    A[Cart events sheet<br/>new rows] --> B[Read state<br/>last processed timestamp]
    B --> C[Filter to new events]
    C --> D{Severity rules}
    E[Baseline metrics sheet] --> D
    D -- HIGH --> F[ALERT]
    D -- LOW --> G[LOG]
    F --> H[Write command row]
    G --> H
    H --> I[POST webhook<br/>JSON, 9 fields]
    H --> J[Update state]
```

**Severity HIGH when:** the failure is at the Payment step, the cart value is significantly high, the failure rate exceeds the step's baseline, or multiple mobile failures occur (possible app bug). Otherwise LOG.

## Data model (Google Sheets)

| Sheet | Role | Columns |
| --- | --- | --- |
| Cart events | Input | timestamp, checkout_step, cart_value, device |
| Baseline metrics | Context | checkout_step, baseline_rate |
| State | Memory | key, value (`last_processed_timestamp`) |
| Agent commands | Output | command_id, action, severity, reason, checkout_step, cart_value, device, baseline_rate, timestamp |

## Design choices

- **Zero duplicates:** state is read at the start and updated at the end of every run, so no event is processed twice.
- **Exactly one command per decision**, written to the sheet and broadcast by webhook with all 9 fields.
- **Separation of decision and action:** the agent publishes intent; downstream systems act.

## Tools used

Zapier Agents, Google Sheets, Webhooks by Zapier.
