# .github (org-level defaults)

This repo provides default issue/PR templates and starter workflow templates for all repositories in the org.

## What lives here

| Path | Purpose |
|---|---|
| `.github/ISSUE_TEMPLATE/` | ADR and RFC issue templates inherited by all repos |
| `.github/PULL_REQUEST_TEMPLATE.md` | Default PR template for all repos |
| `.github/workflow-templates/` | Starter workflows shown in each repo's "Actions" tab |

## How to use

### Templates

Any repo in the org that does **not** define its own `.github/ISSUE_TEMPLATE/` or `.github/PULL_REQUEST_TEMPLATE.md` will automatically inherit the ones here.

### Starter workflows

Files under `.github/workflow-templates/` are **starter workflow templates** — they appear as suggestions in each repo's "Actions → New workflow" UI. They are not reusable workflows and cannot be called with `uses:`.

When a contributor adds one to a repo, they should review and adjust the triggers for that repo's needs. The templates ship with conservative defaults:

- `push` to `main` — runs on trusted pushes only
- `workflow_dispatch` — allows manual runs
- `workflow_call` — allows calling from another workflow if desired

These defaults mean the workflow **will not run automatically on every pull request**, including pull requests from forks or external contributors. If you want PR-triggered CI, add a `pull_request` trigger explicitly in the repo that adopts the template, after considering the fork/external-contributor implications for that repo.

## Setup steps

1. Create a repo named exactly `.github` in your GitHub org.
2. Push the contents of this directory to its `main` branch.
3. The templates go live immediately — no per-repo action needed.

## Customizing

- Replace `<your-org>` in any inline references with your actual org slug.
- Edit label names, path lists, and language jobs in `workflow-templates/polyglot-ci.yml` to match the languages your org uses.
