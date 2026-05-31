# Open Source Boundary

The private workspace is the real upstream. The public GitHub repository is a sanitized starter export.

This matters because real use will make the private workspace technically stronger than the public starter. New workflows, validators, tools, components, and maintenance practices should be proven in private first, then exported only after they are generalized and cleaned.

```mermaid
flowchart LR
  P["private workspace: real research + stronger framework"] --> G["generalize"]
  G --> S["sanitize"]
  S --> E["export allowlisted files"]
  E --> O["public starter"]
```

## Repository Roles

```txt
private workspace
  Source of truth for real use.
  Contains private research, evolving knowledge, stronger local tools, and real deliverables.

public starter
  Distribution artifact.
  Contains reusable architecture, templates, contracts, docs, starter prompts, and safe examples.
```

## Public Starter Should Include

- architecture docs
- contracts
- empty registries
- templates
- prompts
- checklists
- small safe examples

## Public Starter Should Not Include

- private research outputs
- paid or account-bound data
- large captured raw sources
- unreviewed AI extractions
- confidential user deliverables
- real client/user materials

## Default Privacy Design

The `.gitignore` keeps local research outputs out of public-starter version control by default for:

- `inbox/`
- `work/` except `work/_template/`
- `knowledge/`
- `deliverables/`
- `maintenance/`
- generated data and artifacts

Users who want to version their own private knowledgebase can adjust `.gitignore` in their private copy.

## Recommended Remote Model

Use two independent repositories:

```txt
gewiki-private  private GitHub repo or local-only repo
gewiki-starter  public GitHub repo
```

Do not rely on a GitHub fork relationship for privacy. The safer model is independent repos plus an explicit export workflow.

## Promotion Rule

Only promote from private to public when a change is:

- reusable across topics
- free of private research content
- free of account-bound or paid data
- documented for beginner users
- covered by a simple verification or review step

Public starter is downstream of private practice.

