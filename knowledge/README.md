# Knowledge

`knowledge/` is the durable, reusable knowledgebase layer.

It stores reviewed material that can inform future research tasks.

```txt
knowledge/
  claims/       Reviewed source-backed facts.
  concepts/     Durable concept notes.
  entities/     Cross-topic entity notes.
  sources/      Source evaluations and source history.
  topics/       Cross-topic summaries and maps.
  conflicts/    Known contradictions or unresolved disagreements.
  deprecated/   Outdated material retained for traceability.
```

## Relationship To `content/`

- `knowledge/` is the reusable knowledge substrate.
- `content/` is the authored human-facing wiki layer.

Some material may be represented in both places: a reviewed claim can live in `knowledge/claims/` and be referenced by a page in `content/pages/`.

