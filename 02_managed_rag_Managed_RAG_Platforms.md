# Managed Retrieval-Augmented Generation (RAG) Platforms

## Overview

Use a managed platform that ingests data (DB exports, documents, or API), builds embeddings, and provides a chat endpoint/UI. The platform handles vector indexing, retrieval, and integration with LLMs.

## When to use it

Describe scenarios and fit.

## Detailed Steps

1. Identify the data sources to ingest (tables, docs, exports).
2. Decide on sync cadence and transformation (row -> document mapping).
3. Provision account with a managed RAG vendor (examples: Chatbase, CustomGPT, Pinecone + UI providers).
4. Configure data ingestion, map metadata (tenant id, row id, table).
5. Configure retrieval parameters and LLM provider.
6. Set up chat UI or embed widget into product.
7. Test and iterate retrieval tuning and prompts.

## MVP Implementation (week-by-week)

Week 1: Data export & mapping, vendor selection.
Week 2: Ingest initial dataset (critical docs and sample rows).
Week 3: Tune retrieval and prompt; internal testing.
Week 4: Pilot and collect feedback; enable provenance display.

## Architecture / Diagram (ASCII / Mermaid)

ASCII:
[Postgres export] --> [Managed RAG Platform] --> [Chat UI] --> [User]
                      |-> Vector Store (managed)
                      |-> LLM (managed)

Mermaid:
```mermaid
graph TD
  PG[Postgres (export/connector)] -->|ingest| RAG[Managed RAG Platform]
  RAG --> LLM[LLM Provider]
  RAG --> UI[Chat Widget]
```

## Pros and Cons

Pros:
- Minimal infra and ops.
- Fast deployment and scaling handled by vendor.
- Often includes UI and analytics.

Cons:
- Data residency and privacy concerns.
- Less control over fine-tuning retrieval & index structure.
- Cost can grow with usage.

## Tech Stack / Tools / References

Tools:
- Chatbase, CustomGPT, Pinecone (for vector storage), Weaviate Cloud, Kapa.ai.
References: vendor onboarding docs and pricing pages.

## Security, Compliance & Governance

Ensure contractual data handling for PII.
Use data filters and metadata to enforce tenant separation.
Keep ingestion logs and deletion workflows.

## Monitoring, Evaluation & Metrics

Monitor: retrieval precision (human-labeled), cost per query, latency, user feedback.

## Risks, Failure Modes and Mitigations

List of common failure modes and mitigations.

## Next Steps & Estimated Effort

Suggested next steps and rough effort estimate.
