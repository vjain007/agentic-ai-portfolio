# PRD Genie — Multi-Agent PRD Assistant

PRD Genie turns scattered meeting notes, transcripts and product briefs into standardized PRDs automatically, so PMs save hours, engineers estimate faster, and no requirement gets lost. It is a gated pipeline of four GPT-4.1 agents built in LangFlow: it extracts requirements, checks whether there is enough to work with, then produces either a PRD plus user stories or a list of clarifying questions. Every output traces back to a verbatim quote from the source.

Capstone project for the Applied Agentic AI course, built for the fictional company NeuronForge Technologies.

**Workflow file:** [`prd-genie-langflow.json`](prd-genie-langflow.json) (LangFlow)

## The problem

Requirements arrive as raw transcripts, briefs and interview notes of varying quality: some detailed, some vague, some self-contradictory, some effectively empty. Turning them into a PRD by hand is slow and error-prone. Requirements get dropped, conflicts get quietly resolved by whoever writes the doc, and generic AI drafting makes it worse by inventing plausible goals, metrics and acceptance criteria nobody agreed to.

## How it works

```mermaid
flowchart LR
    A[Source text<br/>notes, briefs] --> B[Requirement Extractor<br/>JSON with quotes]
    B --> C{"extractable?"}
    C -- yes --> D[PRD Generator<br/>10-section PRD]
    D --> E[User Story Generator<br/>epics and stories]
    C -- no --> F[Gap Analyzer<br/>ranked questions]
```

| Stage | Role | Produces |
| --- | --- | --- |
| Requirement Extractor | Requirements analyst | JSON of stakeholders, deadlines, functional and non-functional requirements, personas, constraints, dependencies, contradictions and ambiguities, each with a verbatim quote, plus an `extractable` flag |
| Sufficiency gate (If-Else) | Router | Sends the JSON to the PRD path if it contains `"extractable": true`, otherwise to the Gap Analyzer |
| PRD Generator | Technical writer | A fixed 10-section Markdown PRD; any section without source content says "NOT SPECIFIED IN SOURCE" |
| User Story Generator | Technical product owner | Epics and user stories from the PRD, with priority, blockers and the source quote carried onto each story |
| Gap Analyzer | Business analyst | Clarification questions ranked Blocking, Important or Minor, each with an owner, plus unresolved contradictions |

## Tools used

| Tool | Used for |
| --- | --- |
| LangFlow Desktop (v1.11) | Visual build platform: 11 nodes, 9 connections |
| LangFlow Agent component (×4) | Each agent, with its own system prompt |
| LangFlow If-Else (Conditional Router) | The sufficiency gate |
| Chat Input / Chat Output | Source text in; each stage's output shown in the Playground |
| OpenAI GPT-4.1 | Model behind all four agents |
| Langfuse | Observability: traces each run through the pipeline |
| Ground-truth test set (JSON / JSONL) | 10 test inputs with expected extractor output and MUST / MUST NOT checks |

## Design choices

- **JSON between agents, not prose:** the gate needs a reliable flag to route on.
- **Verbatim quotes for traceability:** every extracted item carries a source quote that travels into the PRD and onto each user story.
- **Never fill a gap:** missing sections are written as "NOT SPECIFIED IN SOURCE", unknown values as "UNKNOWN", and priority is set only when the source states it.
- **Contradictions stay open:** conflicting statements are recorded side by side as UNRESOLVED and turned into questions, never decided by the model.
- **Source-aware reading:** the Extractor detects transcripts, briefs, interview notes or loose notes and applies different rules for what counts as a stated requirement.
- **Fail safe on thin input:** if nothing can be extracted, no PRD or stories are produced.
