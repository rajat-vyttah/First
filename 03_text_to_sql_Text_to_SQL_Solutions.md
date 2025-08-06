# Text-to-SQL Solutions

## Overview

Convert natural language queries into SQL, run queries against Postgres, and return structured results. Best for analytics, counts, lists, and precise factual answers.

## When to use it

Describe scenarios and fit.

## Detailed Steps

1. Inventory schema and sensitive fields.
2. Build or adopt a Text-to-SQL model or service.
3. Provide schema & column descriptions to the model (schema injection).
4. Implement SQL validation: allowlist tables/columns, parameterize values.
5. Implement execution sandbox: timeouts, row limits, EXPLAIN dry-run.
6. Build natural-language post-processing (summaries, visualizations).
7. Add provenance and query transparency.

## MVP Implementation (week-by-week)

Week 1: Schema inventory and select text-to-SQL approach (API vs open-source).
Week 2: Implement prompt template with schema injection and basic validator.
Week 3: Build execution sandbox and integrate with frontend.
Week 4: Test with analyst queries and iterate.

## Architecture / Diagram (ASCII / Mermaid)

ASCII:
User --> Text2SQL model --> SQL (validated) --> Postgres (read-only) --> Results --> NL summarizer --> User

Mermaid:
```mermaid
graph TD
  User -->|Natural query| T2S[Text-to-SQL Model]
  T2S -->|SQL| Validator[SQL Validator]
  Validator --> PG[Postgres (RO)]
  PG --> Formatter[Result Formatter]
  Formatter --> User
```

## Pros and Cons

Pros:
- Accurate for structured queries and aggregates.
- Deterministic when using templates.

Cons:
- Models can hallucinate schema names without proper schema injection.
- Requires strict validation to prevent dangerous queries.
- Less natural for open-ended conversational tasks.

## Tech Stack / Tools / References

Tools:
- OpenAI function-calling or instruction prompts.
- Specialized T2S systems: Microsoft/Google research models, open-source approaches (RAT-SQL variants).
- SQL validators and sandboxing libraries.

## Security, Compliance & Governance

Use least-privilege DB role and query timeouts.
Validate SQL AST against allowlist; prevent DDL/DML.
Log all generated SQL for audits.

## Monitoring, Evaluation & Metrics

Monitor: correctness vs ground truth for sample queries, query latency, failed query rate.

## Risks, Failure Modes and Mitigations

List of common failure modes and mitigations.

## Next Steps & Estimated Effort

Suggested next steps and rough effort estimate.
