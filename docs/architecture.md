# Architecture

Gewiki separates request execution, unreviewed captures, durable knowledge, data, indexes, and presentation.

## Layers

```txt
request -> work -> inbox -> knowledge -> sources/entities/topics
                            \-> raw -> canonical -> derived -> views -> apps/deliverables
                            \-> claims -> pages -> indexes -> context-packs
```

## Request Layer

`work/` stores one execution trail per natural-language request. It contains the plan, research notes, data notes, content notes, web notes, QA, outputs, and handoff.

`requests/` can store queues or archived request briefs when durable request tracking is needed.

## Inbox Layer

`inbox/` stores unreviewed material:

- web clips
- raw notes
- AI extractions
- pending review items

Inbox material is not stable knowledge.

## Knowledge Layer

`knowledge/` stores reviewed, reusable cross-topic knowledge:

- claims
- concepts
- entities
- source evaluations
- topic maps
- conflicts
- deprecated material

## Source Layer

`sources/registry.yml` declares source identity, owner, trust level, license status, usage policy, and crawl policy.

## Data Layer

- `data/raw/`: immutable snapshots.
- `data/canonical/`: cleaned reusable datasets with stable entity IDs.
- `data/derived/`: formulas, rankings, scores, and aggregations.
- `data/views/`: stable payloads for apps and wiki.
- `data/topics/`: topic-pack outputs when a topic needs bundled data.

## Content Layer

- `content/pages/`: wiki pages by type.
- `content/claims/`: atomic source-backed facts.
- `content/source-notes/`: human-readable source notes and caveats.

## Deliverable Layer

`deliverables/` stores user-facing output files such as Markdown reports, webpage exports, posters, slides, diagrams, and exported datasets.

## Topic Layer

Each topic lives under `topics/<topic_id>/` and declares:

- topic scope
- data dependencies
- indicator definitions
- wiki map
- visual specs
- quality gates

Topic modules should not own generic crawler, UI, chart, or LLM logic.

## Maintenance Layer

`maintenance/` stores periodic care work:

- freshness checks
- conflict reviews
- merge reviews
- cleanup reports

Maintenance outputs should update `knowledge/`, `sources/`, `entities/`, `content/`, `indexes/`, or `context-packs/` when they produce durable changes.

## Vectorless Retrieval

Retrieval is deterministic:

1. Parse query into entities, topics, indicators, time scope, and intent.
2. Match exact IDs, aliases, titles, tags, and route rules.
3. Traverse explicit page, claim, source, and topic links.
4. Rank by source authority, freshness, page status, and declared relevance.
5. Assemble a context pack with citations and known gaps.

No vector similarity is required for core retrieval.
