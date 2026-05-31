# Runbook: Natural-Language Task

Use this when the user describes a goal instead of asking for a specific file edit.

## 1. Create A Work Package

Create:

```txt
work/YYYY-MM-DD-short-slug/
```

Copy the shape of `work/_template/`.

## 2. Capture The Request

Write `00-request.md`:

- original request
- interpreted goal
- scope
- assumptions
- open questions

Ask only if a missing answer would materially change the plan or cause risky work.

## 3. Write The Plan

Write `01-plan.md`:

- acceptance criteria
- research tasks
- data tasks
- content tasks
- web tasks
- QA tasks
- canonical output map

## 4. Research And File Evidence

Put working notes under:

```txt
work/.../research/
```

Put unreviewed captures under:

```txt
inbox/web-clips/
inbox/raw-notes/
inbox/ai-extractions/
inbox/pending-review/
```

Promote durable reusable knowledge into:

```txt
knowledge/
```

Promote durable source identities into:

```txt
sources/registry.yml
```

## 5. Promote Stable Outputs

Use canonical directories:

```txt
entities/       canonical IDs
topics/         topic declarations and visual specs
data/           raw, canonical, derived, and views
content/        pages, claims, source notes
apps/           built web surface
deliverables/   Markdown, posters, slides, diagrams, webpage exports, datasets
indexes/        deterministic indexes
context-packs/  LLM context packs
artifacts/      generated reports and snapshots
```

## 6. Finish With QA And Handoff

Write:

```txt
work/.../qa/
work/.../outputs/
work/.../handoff.md
```

The handoff should list canonical files changed, generated outputs, verification, and remaining work.
