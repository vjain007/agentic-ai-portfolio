# NovaCart Finance Reporting Agent (n8n)

An AI Finance Reporting Agent that writes NovaCart's Monthly Financial Standing Report automatically. Once a month it retrieves internal product performance data and external market intelligence from a Pinecone vector database, correlates the two, and emails leadership an executive-ready HTML report with cited sources.

Built in n8n as the assignment for the RAG Knowledge Agents module (Week 2). NovaCart is a fictional consumer-tech company.

**Workflow files:** [`1-external-data-ingestion.n8n.json`](1-external-data-ingestion.n8n.json) · [`2-monthly-report.n8n.json`](2-monthly-report.n8n.json)

## The problem

NovaCart's Product Finance team owes leadership a monthly analysis by the 1st of every month. Building it means manually pulling internal product metrics and cross-referencing them against industry outlooks and consumer-behavior reports — slow, error-prone, and easy to deliver late or miss connections between internal results and market conditions.

## How it works

```mermaid
flowchart LR
    subgraph ingest["Offline ingestion"]
      A[Market reports<br/>PDFs in Drive] --> B[External ingestion<br/>200-char chunks, tagged] --> C[(external namespace)]
      I[(internal namespace<br/>internal data)]
    end
    subgraph run["Monthly run"]
      S[Schedule<br/>monthly, 12:00] --> P[Set period<br/>previous month] --> G[Finance report agent<br/>GPT-4o-mini] --> M[Gmail<br/>HTML report]
    end
    C -- retrieval tool --> G
    I -- retrieval tool --> G
```

The external ingestion workflow lists a Drive folder of market report PDFs, chunks and embeds each one, and tags every chunk with its file name, Drive link and source type. On the monthly run, the agent queries the `internal` and `external` namespaces as separate tools (top 12 chunks each), writes the report as HTML, and Gmail sends it.

## Tools used

| Tool | Used for |
| --- | --- |
| n8n (2 workflows) | External Data Ingestion and Monthly Report |
| Google Drive | Folder of external market report PDFs |
| Recursive character text splitter | 200-character chunks with 20 overlap |
| OpenAI text-embedding-3-large (1,024 dims) | Embeds chunks and queries |
| Pinecone | One index with `internal` and `external` namespaces |
| n8n Code nodes | Previous-month period, report request, HTML clean-up |
| n8n AI Agent + OpenAI GPT-4o-mini | Calls both tools and writes the report |
| Gmail | Sends the report |

## Design choices

- **Both sources, every report:** the agent must use the internal and the external tool at least once.
- **Evidence-backed claims:** every key claim must be grounded in retrieved evidence; thin evidence is called out.
- **Traceable sources:** chunks carry file name and Drive link from ingestion; the report cites them inline and in a Sources section.
- **Fixed executive structure:** title and period, executive summary, KPI table, performance deep dive, market context, drivers and correlations, risks and recommendations, sources.
- **Robust email output:** a code step strips stray Markdown fences and falls back to plain text if the model doesn't return HTML.

## Setup

Import both files, connect OpenAI, Pinecone, Google Drive and Gmail credentials, set your Drive folder and recipient, and align the Pinecone index names. The internal-data ingestion workflow (which fills the `internal` namespace) is not included in this export.
