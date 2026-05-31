# Start Here

Use this order when entering the repository:

1. Read `README.md`.
2. Read `FIRST-PROMPT.md`.
3. Read `docs/current-state.md`.
4. Read `docs/architecture.md`.
5. If continuing active work, read the relevant folder under `work/`.
6. Read the relevant files under `contracts/`.
7. If working on a topic, read `topics/<topic_id>/topic.yml`, `data-model.md`, `indicators.md`, and `wiki-map.md`.

## Natural-Language Work Mode

The user should not need to choose directories manually.

When the user describes a goal, Codex should create a work package:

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

The work package stores the execution trail. Stable results are promoted into canonical directories.

Example:

```txt
User: 我要做一个中国新一线城市潜力展示页，先抓核心数据，做排名和城市对比。

Codex:
1. Creates `work/YYYY-MM-DD-topic-slug/`.
2. Writes the plan and acceptance criteria.
3. Researches sources into inbox/ and work/.../research/.
4. Promotes reviewed knowledge into knowledge/.
5. Registers sources in sources/registry.yml.
6. Writes city data into data/.
7. Creates or updates `topics/<topic_id>/`.
8. Builds deliverables and a lab page.
9. Records QA and screenshots under work/.../qa/ and outputs/.
```

## Current Architecture Intent

Gewiki is a knowledge production system.

```mermaid
flowchart LR
  R["natural language request"] --> W["work package"]
  W --> X["inbox"]
  X --> K["knowledge"]
  K --> A["sources"]
  K --> T["topics"]
  A --> B["data/raw"]
  B --> C["data/canonical"]
  C --> D["data/derived"]
  D --> E["data/views"]
  C --> F["content/claims"]
  F --> G["content/pages"]
  G --> H["indexes"]
  E --> H
  H --> I["context-packs"]
  E --> J["apps/wiki + apps/lab + deliverables"]
  I --> J
  J --> O["work outputs + QA"]
  O --> M["maintenance"]
```

## Non-Negotiable Boundaries

- Facts need source IDs.
- Entities need stable IDs.
- Pages need stable page IDs.
- Metrics and scores need versioned formulas.
- Visuals read stable views or topic packs.
- LLM output reads context packs and must expose known gaps.
- Stale or conflicting knowledge needs maintenance records.
- Private research outputs should not enter the public starter by accident.
