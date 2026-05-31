# Public Export Workflow

Use this when the private workspace has produced a reusable framework improvement that should be published to the public starter.

## Principle

Private is upstream. Public is a sanitized export.

Do not push the private repository wholesale to the public remote. Export only allowlisted framework files.

## Exportable Paths

Normally safe to export after review:

```txt
AGENTS.md
FIRST-PROMPT.md
README.md
.gitignore
docs/
contracts/
starter/
topics/_template/
work/_template/
tools/              only generic framework tools
packages/           only generic framework packages
tests/              only generic framework tests
examples/           only small safe examples
```

Do not export by default:

```txt
work/<real-task>/
inbox/
knowledge/
deliverables/
maintenance/<real-review>/
data/raw/
data/canonical/
data/derived/
data/topics/
data/views/
artifacts/generated/
artifacts/snapshots/
context-packs/generated/
sources/registry.yml with private sources
entities/ with private or sensitive entities
content/ with private pages or claims
```

## Export Steps

1. Identify the reusable framework change in the private workspace.
2. Remove topic-specific assumptions and private examples.
3. Update starter docs, templates, and contracts if needed.
4. Copy or cherry-pick only allowlisted files into the public starter repo.
5. Run verification:

```bash
find . -path ./.git -prune -o -name .DS_Store -print
ruby -ryaml -e 'ARGV.each { |f| YAML.load_file(f); puts "ok #{f}" }' $(find . -path ./.git -prune -o \( -name '*.yml' -o -name '*.yaml' \) -type f -print | sort)
git status --short
git diff --cached --name-only
```

6. Inspect staged paths manually before committing.

## Commit Rule

Prefer explicit path staging:

```bash
git add AGENTS.md FIRST-PROMPT.md README.md .gitignore
git add docs contracts starter topics/_template work/_template
git add tools packages tests examples
```

Avoid:

```bash
git add -A
git add .
```

Those commands are acceptable only after an explicit privacy scan.

