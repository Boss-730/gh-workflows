# CLAUDE.md

Guidance for Claude Code when working in this repository, and for Claude Code
in a *consuming* repository that references workflows here.

## What this repo is

A shared library of `workflow_call` GitHub Actions workflows, consumed by
other repositories owned by `Boss-730` via:

```yaml
jobs:
  some-job:
    uses: Boss-730/gh-workflows/.github/workflows/<file>.yml@main
    with:
      ...
    secrets:
      ...
```

It holds **only** generic, product-agnostic CI mechanics — things that are
identical in shape across unrelated projects (checking a PR title's grammar,
linting workflow YAML). It does **not** hold anything that encodes a specific
product's stack, business logic, or deploy target. If a workflow needs to
know "this project uses MySQL" or "this project deploys to Railway," it
belongs in the consuming repo, not here.

**Rule of thumb before adding a workflow here:** could a completely unrelated
project (different language, different host, different database) call this
with only its `with:` inputs changing? If no, it stays local to that project.

## Current contents

| File | Purpose | Required inputs |
|------|---------|-----------------|
| `pr-title.yml` | Conventional Commits check on a PR title/body | `pr_title` (required), `pr_body`, `types`, `max_length`, `min_description_length` (all optional, sensible defaults) |
| `actionlint.yml` | Runs `actionlint` against the calling repo's own `.github/workflows/**` | none |
| `labeler.yml` | Applies `actions/labeler` using a config file that lives in the calling repo | `configuration_path`, `sync_labels` (both optional, default to `.github/labeler.yml` and `true`) |
| `branch-name.yml` | Checks a PR's branch is `<prefix>/<kebab-description>`; bot branches exempt | `branch_name` (required), `prefixes`, `exempt_pattern` |
| `pr-lifecycle.yml` | Labels/comments on PRs open past an age limit, warns when too many are open. Call it on a schedule. Caller job needs `pull-requests: write` and `issues: write` | `max_age_days` (2), `max_open_prs` (3), `exempt_pattern`, `stale_label` — all optional |
| `failure-issue.yml` | Opens an issue (or comments on the open one with the same title) when a caller job fails. Use with `if: failure()`. Caller job needs `issues: write` | `title`, `body` (required), `label` (default `ci-failure`) |

`self-lint.yml` is not reusable — it runs actionlint over this repo's own files
on every PR and push, since nothing else would.

## Versioning

Everything here is currently referenced by consuming repos as `@main`. That
is appropriate while this library is new and actively shaped by real usage.
**Once it stabilises, tag releases (`v1`, `v1.1`, …) and have consuming repos
pin to a tag**, not `@main` — an untested change here should never be able to
silently break every connected project's CI on the same day. Breaking changes
to an existing workflow's inputs must bump a major tag.

## Adding a new reusable workflow

1. Confirm it passes the "rule of thumb" above — generic, not product-specific.
2. Accept configuration as explicit `workflow_call` `inputs:`/`secrets:`, never
   by reading `github.event.*` directly unless that input is itself passed
   through explicitly. This keeps behaviour independent of what triggered the
   calling workflow.
3. Document it in the table above in the same commit.
4. Conventional Commits apply here too (`feat(workflows): add …`, etc.) —
   this repo is dogfooding the same convention `pr-title.yml` enforces
   elsewhere.

## For a Claude Code session working in a CONSUMING repo

If you're reading this because a consuming repo's own `CLAUDE.md` points
here: the consuming repo's local workflow files that call into this repo are
thin wrappers only — they should contain the trigger (`on:`) and the `uses:`
line with its `with:`/`secrets:`, and nothing else. If you find yourself
wanting to add real logic to one of those wrapper files, that logic almost
certainly belongs in a new workflow in *this* repo instead, so every other
consuming project can use it too.
