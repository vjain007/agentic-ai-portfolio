# Project Nightingale — Product Launch Command Center

A multi-agent voice AI "command center" that answers launch questions for every stakeholder, so the PM or TPM stops acting as the organization's status switchboard. A caller speaks to one agent, which routes them to a Technical Readiness, GTM & Marketing, or Executive Briefing specialist, each grounded only in the launch documents relevant to its role.

**Live demo:** [talk-to-nightingale.lovable.app](https://talk-to-nightingale.lovable.app) — press *Start a conversation*, allow the microphone, and talk to the agent.

Built for the Multi-modal & Conversational Agents module. The agent itself lives in ElevenLabs Agents (no exportable workflow file); the demo page is a React app on Lovable using the official `@elevenlabs/react` SDK.

## The problem

During a launch, the PM or TPM answers the same core questions from five angles, every day, for weeks. Engineering wants the rollback plan, marketing wants the press embargo timeline, the VP wants a 30-second on-track check, and sales wants competitor objection handling. That time should go to decisions and unblocking.

## How it works

```mermaid
flowchart LR
    A[Caller<br/>any stakeholder] --> B[Greeter<br/>routes by intent]
    B -- LLM routing --> C[Technical Readiness<br/>KB: Plan, Technical]
    B --> D[GTM and Marketing<br/>KB: Plan, GTM]
    B --> E[Executive Briefing<br/>KB: Plan, Technical, GTM]
    C <-.-> D
    D <-.-> E
    C --> F[End call]
    D --> F
    E --> F
```

| Specialist | Handles | Tone |
| --- | --- | --- |
| Technical Readiness | Engineering, QA, deployment, infrastructure, bug status | Precise |
| GTM & Marketing | Campaigns, press timeline, sales enablement, positioning, messaging | Energetic |
| Executive Briefing | High-level summary, risks, budget, timeline | Concise |

Built in ElevenLabs' Workflow Builder: a greeter node classifies each question with an LLM condition, subagent nodes answer it, backward edges let a caller switch specialists mid-call, and an end-call node closes the conversation.

## Why multi-agent, not one big agent

- **Focus:** each subagent has a short prompt, so it knows which role it is playing.
- **Information boundaries:** each subagent sees only its scoped knowledge-base files, so a technical answer never quotes the marketing budget.
- **Distinct personas:** each specialist has its own tone.
- **Testability:** each node can be tested and fixed on its own.

## Launch scenario

| Detail | Value |
| --- | --- |
| Product | Mobile App v3.0: redesigned checkout + "Perks" loyalty program |
| Launch | April 15, 2026, staged rollout 5% → 25% → 50% → 100% |
| Status | Sprint 9 of 11, on track; yellow flag on app store review timing |
| Budget | $220,000 total, $210,000 projected spend |

## Demo web client

| Tool | Used for |
| --- | --- |
| ElevenLabs Agents | Voice agent, workflow routing, scoped knowledge bases |
| `@elevenlabs/react` | Starts the call from the page (WebRTC, with WebSocket fallback), live transcript |
| React + Tailwind on Lovable | Hosting the public demo page |
