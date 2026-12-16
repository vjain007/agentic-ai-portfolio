# Multi-Agent Decision Copilot (LangFlow)

A LangFlow pipeline that turns a product decision brief into a structured, decision-ready memo. Instead of one overloaded agent, specialized agents plan, research, analyze from two lenses, synthesize, red-team, revise and score confidence.

Built for the Multi-Agent Orchestration module (Week 3).

## Scenario

NovaCart (fictional) is considering a **Premium Subscription Tier** for its top product line — priority shipping, exclusive discounts, early access — with a target of +15% customer lifetime value in 6 months (current blended CLV ≈ $1,420), piloted on a 5% cohort with a kill switch. Options: (A) launch a Q3 pilot with the top 2 SKUs, (B) delay until full catalog analysis, (C) launch a limited free tier first. Decision needed within 2 weeks.

## How it works

```mermaid
flowchart LR
    A[Decision brief] --> B[Planner<br/>tasks, missing info, criteria]
    B --> C[Researcher<br/>facts vs assumptions, risk triggers]
    C --> D[Analyzer A<br/>customer and revenue lens]
    C --> E[Analyzer B<br/>risk and reliability lens]
    D --> F[Synthesis<br/>resolves conflicts]
    E --> F
    F --> G[Critic<br/>red-team review]
    G --> H[Reviser<br/>one pass]
    H --> I[Confidence scorer<br/>0-100]
```

| Agent | Output |
| --- | --- |
| Planner | Task decomposition, missing information, decision criteria — no recommendation yet |
| Researcher | Facts (explicitly stated only), labeled assumptions, unknowns, risk triggers |
| Analyzer A / B | Decision memos through a customer-revenue lens and a risk-reliability lens |
| Synthesis | One memo that resolves disagreements explicitly ("A suggests X, B warns Y; we choose Z because…") |
| Critic | Top critiques, missing info, hallucination risks, escalate yes/no, what would change its mind |
| Reviser | Addresses each critique in a single pass, moves gaps into assumptions and unknowns |
| Confidence scorer | 0–100 score with reasons and specific actions that would raise it |

## Design choices

- **No invented metrics:** every prompt forbids made-up numbers; missing data becomes "Unknown" or something to measure.
- **Explicit tradeoffs:** "We gain X; we risk Y."
- **Escalation rule:** unmet constraints or missing approvals set Escalate = Yes.
- **Parallel lenses, then synthesis:** two analyzers disagree on purpose so the final memo shows how the tension was resolved.

## Tools used

LangFlow Agent components chained with prompt templates; OpenAI models.
