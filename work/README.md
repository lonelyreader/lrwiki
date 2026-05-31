# Work Packages

`work/` is the natural-language operating layer.

When the user describes a goal, Codex should create a dated work package:

```txt
work/YYYY-MM-DD-short-slug/
  00-request.md
  01-plan.md
  research/
  data/
  content/
  web/
  qa/
  outputs/
  handoff.md
```

## Purpose

The work package answers:

- What did the user ask for?
- What plan did Codex make?
- What sources were researched?
- What data was gathered or derived?
- What wiki/content assets were created?
- What web page or visualization was built?
- What was verified?
- What canonical files were changed?

## Promotion Rule

Work package files are execution records. Stable outputs should be promoted into canonical locations:

```txt
topics/         topic declarations and visual specs
sources/        stable source registry
entities/       canonical entity IDs
data/           raw, canonical, derived, and view datasets
content/        wiki pages and claims
apps/           built web surfaces
indexes/        deterministic retrieval indexes
context-packs/  LLM context presets and generated packs
artifacts/      generated reports, screenshots, and snapshots
```

