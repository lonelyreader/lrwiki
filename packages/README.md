# Packages

Shared implementation should live here.

- `contracts/`: executable schemas and validators.
- `wiki-core/`: pages, claims, entities, indexes, and graph logic.
- `ingest/`: source capture and parsing helpers.
- `topic-runtime/`: topic registry and build orchestration.
- `llm-pipeline/`: context pack and LLM processing logic.
- `ui-kit/`: reusable wiki UI.
- `charts/`: reusable visualization components.

Shared packages should not contain topic-specific logic.

