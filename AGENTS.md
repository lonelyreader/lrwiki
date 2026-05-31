# Gewiki Operating Rules

This repository is a Codex-native research knowledgebase system with a public starter export.

The normal user interface is natural language. The user describes the desired research or presentation outcome; Codex is responsible for planning, researching, building, and filing results into the right directories.

The private workspace is the real upstream. It may contain stronger framework code, real research, real knowledge, and private deliverables. The public starter is a sanitized export of reusable architecture, templates, contracts, prompts, and safe examples.

## Default Start

For non-trivial work:

1. Read `README.md`, `docs/START-HERE.md`, `docs/current-state.md`, and the relevant contract or topic files.
2. Create or update a work package under `work/YYYY-MM-DD-short-slug/`.
3. Capture the user's original request in `00-request.md`.
4. Write the plan, acceptance criteria, and output map in `01-plan.md`.
5. Treat repo files as source of truth. Use memory only as lookup.
6. Keep changes scoped to the active work package, topic, or contract.
7. Do not let topic-specific logic leak into shared packages.
8. Do not use a vector database for core retrieval unless a future contract explicitly adds an optional compatibility layer.

## Codex-Operated Workflow

When the user says something like "我要做一个 X 主题展示页":

1. Identify whether this is a new topic or existing topic work.
2. Create `work/YYYY-MM-DD-x/` from `work/_template/`.
3. Save request, assumptions, plan, and acceptance criteria.
4. Put unreviewed research captures under `inbox/` or `work/.../research/`.
5. Promote stable reusable knowledge into `knowledge/`.
6. Promote stable sources into `sources/registry.yml`.
7. Promote stable entities into `entities/`.
8. Promote stable data into `data/raw`, `data/canonical`, `data/derived`, and `data/views`.
9. Promote wiki pages and claims into `content/`.
10. Promote topic declarations and visual specs into `topics/`.
11. Build deliverables under `deliverables/` and web surfaces under `apps/`.
12. Store QA notes, screenshots, and handoff in `work/.../qa/`, `work/.../outputs/`, and `work/.../handoff.md`.

## Core Boundaries

- `requests/` stores optional captured user requests and queues.
- `work/` stores per-request execution records and handoffs.
- `inbox/` stores unreviewed or partially reviewed captures.
- `knowledge/` stores reviewed, reusable cross-topic knowledge.
- `deliverables/` stores user-facing outputs such as reports, posters, slides, diagrams, datasets, and webpage exports.
- `maintenance/` stores freshness, conflict, merge, and cleanup reviews.
- `contracts/` defines durable data and content shapes.
- `entities/` stores canonical entity registries.
- `sources/` stores source registration and usage policy.
- `data/raw/` stores immutable source snapshots.
- `data/canonical/` stores cleaned reusable facts.
- `data/derived/` stores metrics, scores, and formulas.
- `data/views/` stores stable payloads for wiki and visualization apps.
- `content/` stores wiki pages, claims, and source notes.
- `topics/` stores topic declarations, local notes, visual specs, and task lists.
- `indexes/` stores deterministic vectorless indexes.
- `context-packs/` stores LLM context assembly presets and generated packs.
- `apps/` is only an output surface.
- `packages/` contains reusable logic.
- `artifacts/` contains rebuildable generated outputs.
- `examples/` contains publishable demos only, not private research output.
- `starter/` contains beginner-facing prompts, checklists, and templates.

## Design And Copy

- Visible UI copy must be short labels, headings, actions, statuses, and necessary errors.
- Do not use long explanatory prose in UI to compensate for weak structure.
- For Chinese writing, be direct, plain, and concise.
- For visualization pages, show source and freshness without turning the page into a tutorial.

## Data Rules

- Raw source snapshots are append-only and should not be rewritten.
- Inbox captures are not stable knowledge.
- Normalized data must keep source references and units.
- Derived scores must keep formula version, input versions, and caveats.
- Topic pages and visuals must consume `data/views/` or generated topic packs, not raw crawler outputs.
- Claims used by wiki or LLM output must be traceable to source IDs.

## Open Source Boundary

- Treat public starter publishing as an export operation, not the main development flow.
- Keep the public starter free of private user research outputs.
- Let private work and framework experiments happen in the private workspace first.
- Promote only reusable, sanitized framework improvements into the public starter.
- Keep examples small, synthetic, and safe to publish.
- Do not commit paid, private, or account-bound data unless the user explicitly asks and understands the risk.

## Quality Gates

Before calling a topic slice publishable:

- Schema validates.
- Required source IDs exist.
- Entity IDs resolve.
- Indexes are fresh.
- Visual inputs match the declared visual contract.
- LLM context packs expose known gaps instead of inventing missing facts.
