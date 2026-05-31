# Data

Data is layered:

- `raw/`: immutable source snapshots.
- `canonical/`: cleaned reusable facts.
- `derived/`: formulas, rankings, and scores.
- `views/`: stable app and wiki payloads.
- `topics/`: topic-pack outputs.

Do not let apps read `raw/` directly.

