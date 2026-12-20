# Jignesh Patel

**Principal Data Architect · I build harnesses that make AI agents ship data pipelines you can trust**

Scottsdale, AZ · [jigneshrpatel.dev](https://jigneshrpatel.dev) · [LinkedIn](https://www.linkedin.com/in/jigneshrpatel/)

Eighteen years of enterprise data platforms taught me what a pipeline has to survive: late data, schema drift, replays, bad rows. Now I build the layer that lets an AI agent do that work and proves whether it did: a clear spec, a bounded loop, guardrails on every write, and hidden tests the agent never sees.

---

## Flagship: [FlowSmith](https://github.com/neo-bumblebee-ai/flowsmith)

A six-agent harness that turns a data-engineering spec into a tested, reviewed pipeline, and measures how well it did.

| | |
| --- | --- |
| **First live run** | 3 of 7 specs passed. Every failure was in my harness, not the model. |
| **After fixing the harness** | 7 of 7, then 12 of 12, same model, no prompt changes. |
| **The correction** | I found my harness had been showing the tests to the coding agent. I hid them, relabelled every earlier result, and re-ran. |
| **Today, tests hidden** | Three hard specs, three rounds per model: Opus 5.5 passed 9 of 9 on the first try, Sonnet 5.5 9 of 9 with retries, Haiku 5.5 7 of 9. Cost per spec: $1.64, $0.61, $0.07. |
| **Testing the tests** | I planted 424 bugs in the reference code. The hidden tests caught 71% at first and 92% now. The hard specs are also graded on random feeds. |
| **Variance** | The hardest spec run five times: 4 of 5. Reported as measured. |
| **Cost** | Every run priced per agent. One ablation cut review cost from $2.22 to $0.10 and showed where that cost went instead. |

What it builds is a real warehouse on synthetic data: SCD2 dimensions, facts with late arrivals, data-quality rules, restartable batches, CDC, schema-drift handling, a streaming path, one automated daily load, and a reporting layer.

- [**Run Explorer**](https://neo-bumblebee-ai.github.io/flowsmith/explorer/): replay every agent call, tool call and guardrail check, with cost by agent
- [**Warehouse report**](https://neo-bumblebee-ai.github.io/flowsmith/report/): the dashboard built from the reporting marts
- [**Failure analysis**](https://github.com/neo-bumblebee-ai/flowsmith/blob/main/docs/FAILURE_ANALYSIS.md): how 3/7 became 7/7
- [**Ablations**](https://github.com/neo-bumblebee-ai/flowsmith/blob/main/docs/ABLATIONS.md): what a cheaper reviewer really costs

---

## Open source

Fixes merged into the data tools I use:

- **Delta Lake** (delta-rs): [expose `max_row_group_bytes` in WriterProperties](https://github.com/delta-io/delta-rs/pull/5193) · [depend on datafusion with `default-features = false`](https://github.com/delta-io/delta-rs/pull/5199)
- **Apache Iceberg** (iceberg-python): [render CLI metadata as literal text instead of Rich markup](https://github.com/apache/iceberg-python/pull/4660)
- **SQLFluff**: [CV11: parenthesize shorthand casts before a subscript](https://github.com/sqlfluff/sqlfluff/pull/9422)

More in review across dbt, Astronomer Cosmos, Delta Lake, Iceberg and SQLFluff: [all pull requests](https://github.com/pulls?q=is%3Apr+author%3Aneo-bumblebee-ai+-user%3Aneo-bumblebee-ai).

---

## Building in public

| Project | What it shows |
| --- | --- |
| [FlowSmith](https://github.com/neo-bumblebee-ai/flowsmith) | Agent harness with guardrails, hidden-test evals, cost tracking and ablations |
| [Finance RAG: Ask My 10-Ks](https://github.com/neo-bumblebee-ai/finance-rag) | Cited answers over SEC filings, with a RAGAS gate in CI that blocks a merge when quality drops |
| [Vectorless RAG](https://github.com/neo-bumblebee-ai/vectorless-rag) | BM25 retrieval with no embeddings and no vector store |
| [Agentic RAG with LangGraph](https://github.com/neo-bumblebee-ai/agentic-rag-langgraph) | A self-correcting loop over hybrid BM25 and dense retrieval |
| [Traditional RAG Pipeline](https://github.com/neo-bumblebee-ai/traditional-rag-pipeline) | Local classical RAG: chunking, embeddings, ChromaDB and Ollama |
| [Databricks AI Engineering Challenge](https://github.com/neo-bumblebee-ai/databricks-ai-engineering-challenge) | 14-day lakehouse: medallion pipeline, Delta Lake, MLflow, Genie and Mosaic AI |
| [FMUCD Facility Maintenance Analytics](https://github.com/neo-bumblebee-ai/fmucd-facility-maintenance-analytics) | Medallion model and a ranked work-order risk queue |

---

## Experience

**Principal Data Architect, Data Engineering** · Vixxo · *Aug 2022 – Present*
I lead data engineering and architecture for the enterprise data warehouse behind analytics for 300+ users. I designed an AI-agent engineering system (a harness, role-based skills and repeatable loops) that builds, tests and ships production data pipelines under human-approved guardrails.

**Technology Lead** · Infosys · *Dec 2010 – Aug 2022* · Phoenix, Toronto, Dubai, Amsterdam, Pune, Mumbai

**Software Engineer, Data Integration** · Tech Mahindra · *May 2008 – Nov 2010*

---

## Stack

**Agents and evals:** Python, Claude, Claude Code, MCP, LangGraph, RAGAS, Langfuse
**Data:** SQL, DuckDB, PySpark, Delta Lake, Databricks, Kafka, AWS (Glue, Step Functions, S3), Oracle, PostgreSQL
**Delivery:** GitHub Actions, Docker, Linear
