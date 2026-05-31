# Repository Topology

Recommended setup:

```txt
gewiki-private
  private repo
  primary development workspace
  real research data
  stronger local framework
  private deliverables

gewiki-starter
  public repo
  sanitized starter export
  beginner-facing templates
  safe examples only
```

## Why Private Is Upstream

The private workspace is where real usage happens. It will naturally develop better tools, stronger validators, richer workflows, and sharper Codex instructions.

The public starter should not try to be the source of truth for the private workspace. It is a cleaned release channel for reusable parts.

## Local Layout

Recommended local folders:

```txt
/Volumes/External/gewiki-private
/Volumes/External/gewiki-starter
```

The current repository can become either one. For real work, prefer making it private first and exporting starter-safe files to a separate public repo.

## Remote Layout

```txt
gewiki-private
  origin -> private GitHub repo

gewiki-starter
  origin -> public GitHub repo
```

Optional: add public starter as a remote in private for comparison only.

```bash
git remote add starter git@github.com:<owner>/gewiki-starter.git
```

Do not treat `starter` as authoritative over private. Pull from it only when you intentionally want public-starter changes.

## Sync Direction

Normal direction:

```txt
private -> sanitize/generalize -> public starter
```

Rare direction:

```txt
public starter -> private
```

Use the rare direction only for fixes made directly in public starter, such as typo fixes, README clarifications, or external contributions.

