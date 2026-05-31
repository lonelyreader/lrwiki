# Decision 0001: Initial Repository Skeleton

Date: 2026-05-31

## Decision

Initialize Gewiki as a contract-first vectorless LLM wiki and topic visualization workspace.

## Rationale

The project needs to support many future topics, data sources, wiki pages, and small visual pages. The main risk is not the absence of a vector database; it is unstable identity, unclear data lineage, and topic-specific code leaking into shared layers.

## Consequences

- Contracts are introduced before implementation.
- Topic modules are registered under `topics/`.
- Data is split into raw, canonical, derived, and views.
- Apps consume stable views and context packs.
- Generated outputs are kept under `artifacts/`, `indexes/`, and `context-packs/generated/`.

