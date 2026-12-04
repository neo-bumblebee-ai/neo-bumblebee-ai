# Jignesh Patel

**Principal Data Architect & Engineering Leader** · Scottsdale, AZ

Turning AI agents into reliable engineers — agent loops, MCP, and guardrails. Leading enterprise data teams.

I build systems where AI agents do real engineering work: they write, review, run, and test production data pipelines, with humans approving every change. Agents become reliable engineers when you give them a clear spec, a repeatable loop, and hard stop rules. Otherwise they just make mistakes faster.

My background is 18 years across enterprise data platforms, leading teams at Vixxo, Infosys (Phoenix, Toronto, Dubai, Amsterdam, Pune, Mumbai), and Tech Mahindra.

[jigneshrpatel.dev](https://jigneshrpatel.dev) · [LinkedIn](https://www.linkedin.com/in/jigneshrpatel/)

---

## Experience

**Principal Data Architect — Data Engineering** · Vixxo · *Aug 2022 – Present*

Lead data engineering and architecture for the enterprise data warehouse behind VixxoLens, Power BI, and BusinessObjects for 300+ users. I designed an AI-agent engineering system in Cursor — a harness, role-based skills, and repeatable loops — that builds, tests, and ships production data pipelines under human-approved guardrails.

**Technology Lead** · Infosys · *Dec 2010 – Aug 2022*

**Software Engineer — Data Integration** · Tech Mahindra · *May 2008 – Nov 2010*

---

## Flagship — [Finance RAG: Ask My 10-Ks](https://github.com/neo-bumblebee-ai/finance-rag)

Production RAG for public-company 10-Ks and 10-Qs from SEC EDGAR. A question comes back as a structured answer: claims, a confidence score, and a decision recommendation, with every claim tied to a source.

- **Evals in CI.** Every pull request runs a 25-question RAGAS gate. The merge is blocked if faithfulness drops below 0.85, answer relevancy below 0.80, context precision below 0.78, or context recall below 0.75.
- **Guardrails.** A scope filter and a safety filter (LangChain, gpt-4o-mini) run before GPT-4o, so out-of-scope and unsafe queries never reach the model.
- **Observability.** Langfuse records cost, latency, and confidence on every request. LangSmith keeps the RAGAS trend.
- **Citations.** Each claim maps to ticker, filing type, filing date, and page, for example `[AAPL, 10-K, 2024-11-01, Page 3]`.

Retrieval is hybrid BM25 + FAISS with reciprocal rank fusion, then a Cohere rerank, so tickers and exact financial terms survive embedding.

---

## Projects

| Part | Project | Focus | Status |
|------|---------|-------|--------|
| — | [Databricks AI Engineering Challenge](https://github.com/neo-bumblebee-ai/databricks-ai-engineering-challenge) | 14-day lakehouse: medallion pipeline, Delta Lake, MLflow, Genie, and Mosaic AI | Shipped |
| — | [FMUCD Facility Maintenance Analytics](https://github.com/neo-bumblebee-ai/fmucd-facility-maintenance-analytics) | Databricks capstone: medallion model and a ranked long-duration work-order risk queue | Shipped |
| 2 | [Traditional RAG Pipeline](https://github.com/neo-bumblebee-ai/traditional-rag-pipeline) | Local classical RAG: chunking, embeddings, ChromaDB, and Ollama | Shipped |
| 3 | [Agentic RAG with LangGraph](https://github.com/neo-bumblebee-ai/agentic-rag-langgraph) | Self-correcting LangGraph loop; hybrid BM25 and dense retrieval with RRF | Shipped |
| 4 | [Vectorless RAG](https://github.com/neo-bumblebee-ai/vectorless-rag) | BM25 retrieval with no embeddings and no vector store | Shipped |
| 5 | [Finance RAG — Ask My 10-Ks](https://github.com/neo-bumblebee-ai/finance-rag) | Cited SEC-filing answers, RAGAS gate in CI, guardrails, observability | Shipped |
| — | Now building in public: Software Factory | Spec-in, tested-PR-out agent harness with skills, MCP tools, guardrails, and evals | In progress |

Part numbers follow the repositories. The numbered series starts at Part 2. Vectorless RAG is Part 4. Finance RAG is Part 5 here so each number is used once; its repository README still says Part 4.

---

## Stack

**Agents** — Python, Cursor, MCP, LangChain, LangGraph, OpenAI, RAGAS, Langfuse, LangSmith
**Data** — AWS (Glue, Step Functions, S3, IAM, CloudWatch), Databricks, PySpark, Delta Lake, Oracle, PostgreSQL
**BI** — Power BI, BusinessObjects
**Delivery** — GitHub, Linear, Docker, GitHub Actions
