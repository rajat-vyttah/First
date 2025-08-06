# Hybrid: RAG + Text-to-SQL

## Overview

Combine strengths: use text-to-SQL for analytical/structured queries and RAG for explanations, context, and ambiguous questions. An intent classifier routes queries to the correct path.

## When to use it

Describe scenarios and fit.

## Detailed Steps

1. Build an intent classifier (lookup vs analytic vs action).
2. Implement RAG and Text-to-SQL components (as separate services).
3. Implement an orchestrator that routes based on classifier output.
4. For SQL answers, run validated SQL, then feed results to LLM for summarization.
5. For RAG answers, run retrieval + LLM generation with sources.
6. Provide unified UI and consistent provenance display.

## MVP Implementation (week-by-week)

Week 1: Implement intent classifier and basic RAG.
Week 2: Implement Text-to-SQL with validation and integrate summarizer.
Week 3: Orchestrator and UI integration.
Week 4: Testing with real user queries and performance tuning.

## Architecture / Diagram (ASCII / Mermaid)

ASCII:
User -> Intent Classifier -> {RAG | Text2SQL} -> LLM -> User

Mermaid:
```mermaid
graph TD
  User --> Classifier[Intent Classifier]
  Classifier -->|lookup| RAG[RAG Service]
  Classifier -->|analytic| T2S[Text-to-SQL Service]
  RAG --> LLM
  T2S --> PG
  PG --> Formatter
  Formatter --> LLM
  LLM --> User
```

## Pros and Cons

Pros:
- Accuracy for numbers + fluent explanations.
- Flexible across many query types.

Cons:
- More engineering and integration work.
- Latency may be higher for multi-step flows.

## Tech Stack / Tools / References

Tools:
- Components from RAG and Text-to-SQL sections.
- Orchestrator: custom backend or workflow engine (Temporal, AWS Step Functions).
- Intent classifier: small text classifier (fine-tuned model).

## Security, Compliance & Governance

Ensure consistent tenant & permission checks across both services.
Record full audit trail of decisions and executed SQL.

## Monitoring, Evaluation & Metrics

Monitor: routing accuracy, end-to-end latency, user satisfaction, hallucination occurrences.

## Risks, Failure Modes and Mitigations

List of common failure modes and mitigations.

## Next Steps & Estimated Effort

Suggested next steps and rough effort estimate.
