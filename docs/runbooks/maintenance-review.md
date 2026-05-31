# Runbook: Maintenance Review

Use this for stale, conflicting, duplicated, or low-quality knowledge.

## Freshness Review

1. Pick a target from `knowledge/`, `content/`, `data/`, `sources/`, or `topics/`.
2. Check its `last_verified_at`, source dates, and time sensitivity.
3. Search current sources if the fact may have changed.
4. Record the result under `maintenance/freshness/`.
5. Update or deprecate the target if needed.

## Conflict Review

1. Identify conflicting claims, pages, datasets, or sources.
2. Record the conflict under `knowledge/conflicts/` or `maintenance/conflict-reviews/`.
3. Split by scope or time if both statements are valid in different contexts.
4. Prefer primary sources and newer source versions when scope is the same.
5. Update indexes and context packs so LLM output sees the conflict or resolution.

## Merge Review

1. Find duplicate entities, concepts, sources, or topics.
2. Record the merge proposal under `maintenance/merge-reviews/`.
3. Preserve aliases and redirect old IDs where possible.
4. Update references and indexes.

## Cleanup Report

Use `maintenance/cleanup-reports/` for broader audits and repository hygiene summaries.

