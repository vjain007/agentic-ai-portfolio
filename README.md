# Agentic AI Project Portfolio

Eight agentic AI systems I built during Interview Kickstart's **Transformative GenAI & Agentic AI** program (PM/TPM track, June–December 2026). They cover no-code automation, retrieval-augmented generation (RAG), multi-agent orchestration, voice AI, and a capstone with evaluation and observability, built on **Zapier, n8n, LangFlow and ElevenLabs**.

One design rule runs through all of them: **outputs stay grounded in source data, and missing information is flagged rather than invented.**

— Vaibhav Jain · [LinkedIn](https://www.linkedin.com/in/vaibhavvj)

## Projects

| Project | Module | What it does | Built with | Files |
| --- | --- | --- | --- | --- |
| [PRD Genie](prd-genie/) (capstone) | Capstone | Turns meeting transcripts, briefs and interview notes into a 10-section PRD plus epics and user stories; thin input gets ranked clarifying questions instead. Every item carries a verbatim source quote. | LangFlow, 4 GPT-4.1 agents, If-Else router, Langfuse | LangFlow JSON |
| [NovaCart Finance Reporting Agent](novacart-finance-reporting-agent/) | RAG knowledge agents | Monthly agent that correlates internal product performance with external market reports and emails leadership a cited HTML report. | n8n, Pinecone, OpenAI, Gmail | 2 n8n JSON |
| [NovaChat Knowledge Agent](novachat-knowledge-agent/) | RAG knowledge agents | Public chat assistant that answers business questions only from retrieved company documents, and says so when it can't. | n8n, Pinecone, Cohere, OpenAI | 2 n8n JSON |
| [Slack Project Status Chatbot](slack-project-status-chatbot/) | AI product architecture | Answers status, owner, risk and deadline questions in Slack from a live Google Sheets tracker. | n8n, Slack, Google Sheets, OpenAI | n8n JSON |
| [Project Nightingale](project-nightingale/) | Multi-modal & conversational agents | Voice "command center" for a product launch: a greeter routes callers to Technical Readiness, GTM & Marketing or Executive Briefing specialists, each with scoped knowledge. [Live demo](https://talk-to-nightingale.lovable.app) | ElevenLabs Agents, React, Lovable | — |
| [Multi-Agent Decision Copilot](multi-agent-decision-copilot/) | Multi-agent orchestration | Turns a product decision brief into a decision memo through Planner, Researcher, two Analyzers, Synthesis, Critic, Reviser and Confidence Scorer agents. | LangFlow | — |
| [Checkout Incident Detection Agent](checkout-incident-detection-agent/) | Agentic AI fundamentals | Triages checkout failures against baseline rates, issues one ALERT or LOG command per event, keeps state, and posts each decision to a webhook. | Zapier, Google Sheets, webhooks | — |
| [E-commerce Review Response Agent](ecommerce-review-response-agent/) | Agentic AI fundamentals | Classifies customer reviews and drafts an apology and resolution email for each negative one. | No-code agent builder, Google Sheets | — |

## Importing the workflows

- **n8n:** in a workflow, open the ⋮ menu → *Import from file…* and pick the `.n8n.json` file. Then connect your own credentials (OpenAI, Pinecone, Cohere, Google, Slack, Gmail) and point Drive folders, sheets and Pinecone indexes at your own resources. Credential references and email addresses have been removed from the exported files.
- **LangFlow:** *Upload a flow* / drag the `.json` file onto the LangFlow home page, then set your OpenAI API key.

All company names and data (NovaCart, NeuronForge, BankCo) are fictional course scenarios.
