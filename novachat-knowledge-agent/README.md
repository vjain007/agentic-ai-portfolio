# NovaChat Knowledge Agent (n8n)

NovaChat is a public chat assistant that answers questions about NovaCart's business (targets, margins, revenue, year-on-year results) using only the company's own documents. A separate ingestion workflow loads those documents into a Pinecone vector database; the agent retrieves the relevant passages for every question and replies in a branded chat widget.

Built in n8n as the live-class project for the RAG Knowledge Agents module (Week 2). NovaCart is a fictional consumer-tech company.

**Workflow files:** [`1-data-ingestion.n8n.json`](1-data-ingestion.n8n.json) · [`2-knowledge-agent.n8n.json`](2-knowledge-agent.n8n.json)

## The problem

NovaCart's business facts are spread across an annual report, a product catalog and three years of weekly sales records. Answering a simple question means someone has to find the right document and dig. A general-purpose chatbot is no fix: it will confidently invent numbers it doesn't have.

## How it works

```mermaid
flowchart LR
    subgraph ingest["Offline ingestion"]
      A[Company docs<br/>Drive folder or form] --> B[Data ingestion<br/>500-char chunks] --> C[(Pinecone<br/>document chunks)]
    end
    subgraph online["Online Q&A"]
      D[Chat widget<br/>public, branded] <--> E[NovaChat agent<br/>GPT-4.1-mini]
      F[Memory<br/>last 10 msgs] --> E
      G[Web search<br/>vendor comparisons only] --> E
    end
    C -- retrieval tool, Cohere-reranked --> E
```

The ingestion workflow lists a Google Drive folder, downloads each file, splits and embeds it, and inserts the chunks into Pinecone. When a user asks a question, the agent turns it into a short search query, retrieves and reranks matching chunks, and answers from them, or says it doesn't have the information.

## Tools used

| Tool | Used for |
| --- | --- |
| n8n (2 workflows) | Data Ingestion and Knowledge Agent |
| Google Drive / n8n Form Trigger | Source documents (folder, or upload form) |
| Recursive character text splitter | 500-character chunks with 50 overlap |
| OpenAI text-embedding-3-large (1,024 dims) | Embeds chunks and questions |
| Pinecone | Vector database |
| Cohere Reranker | Re-orders retrieved chunks by relevance |
| OpenAI GPT-4.1-mini + built-in web search | The agent's model; web search only for comparisons with other vendors' products |
| n8n Chat Trigger + window memory | Public, custom-styled chat widget; remembers the last 10 messages |

## Design choices

- **Retrieve first, every time:** for any business question the agent must call the knowledge base exactly once before answering.
- **Refuse rather than guess:** if the retrieved text doesn't contain the requested metric or timeframe, the agent replies with a fixed "I don't have that information in my knowledge base" message.
- **Answer only from retrieved text**, short and direct.
- **Clean output:** never mentions tools, retrieval or its reasoning; greetings get a reply without a lookup.

## Setup

Import both files into n8n, connect your OpenAI, Pinecone, Cohere and Google Drive credentials, point the ingestion workflow at your Drive folder, and make sure both workflows use the same Pinecone index and namespace. Run ingestion once, then open the chat URL.
