# CLAUDE.md

Guidance for Claude Code when working in this repository, and for Claude Code
in a *consuming* repository that references workflows here.

## What this repo is

A shared library of `workflow_call` GitHub Actions workflows, plus the
templates and docs for connecting a new project to them. Consumed by other
repositories owned by `Boss-730` via:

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
linting workflow YAML, running release-please). It does **not** hold anything
that encodes a specific product's stack, business logic, or deploy target. If
a workflow needs to know "this project uses MySQL" or "this project deploys
to Railway," it belongs in the consuming repo, not here.

**Rule of thumb before adding a workflow here:** could a completely unrelated
project (different language, different host, different database) call this
with only its `with:` inputs changing? If no, it stays local to that project.

The reference consumer is `Boss-730/healthcare-hr-portal` — every workflow
here was extracted from a pipeline proven end to end there.

## Layout

| Path | What |
|---|---|
| `.github/workflows/*.yml` | The reusable workflows (table below), plus `self-lint.yml` |
| `templates/` | Copy-paste starting points for a consuming project: thin wrappers, a `quality.yml`/`ci.yml`/`release.yml` skeleton, `dependabot.yml`, `labeler.yml`, `actionlint.yaml`, `CODEOWNERS`, release-please config, and `CLAUDE-snippet.md` |
| `docs/new-project-setup.md` | Ordered checklist for connecting a project — **start here** |
| `docs/lessons-learned.md` | The traps hit while building the reference pipeline, and why the templates look the way they do |

## Reusable workflows

| File | Purpose | Inputs / secrets |
|------|---------|-----------------|
| `pr-title.yml` | Conventional Commits check on a PR title/body | `pr_title` (required), `pr_body`, `types`, `max_length`, `min_description_length` |
| `branch-name.yml` | Branch is `<prefix>/<kebab-description>`; bot branches exempt | `branch_name` (required), `prefixes`, `exempt_pattern` |
| `actionlint.yml` | actionlint over the caller's `.github/workflows/**` | `extra_paths` (optional, space-separated globs) |
| `labeler.yml` | `actions/labeler` with a config file in the calling repo | `configuration_path`, `sync_labels` |
| `pr-lifecycle.yml` | Labels/comments on PRs past an age limit; warns when too many are open. Call on a schedule. Caller job needs `pull-requests: write`, `issues: write` | `max_age_days` (2), `max_open_prs` (3), `exempt_pattern`, `stale_label` |
| `failure-issue.yml` | Opens an issue (or comments on the open one with the same title) when a caller job fails. Use with `if: failure()`. Caller job needs `issues: write` | `title`, `body` (required), `label` |
| `release-please.yml` | release-please with a GitHub App token. Outputs `release_created`, `tag_name`, `version` for the caller's deploy job. Caller job needs `contents: write`, `pull-requests: write` | secrets `app_id`, `app_private_key` (required); `config_file`, `manifest_file` |

`self-lint.yml` is not reusable — it runs actionlint over this repo's own
workflows **and** `templates/workflows/`, on every PR and push, since nothing
else would.

## Versioning

Everything here is currently referenced by consuming repos as `@main`. That
is appropriate while this library is new and actively shaped by real usage.
**Once it stabilises, tag releases (`v1`, `v1.1`, …) and have consuming repos
pin to a tag**, not `@main` — an untested change here should never be able to
silently break every connected project's CI on the same day. Breaking changes
to an existing workflow's inputs, outputs, or job names must bump a major tag.

**Job names are part of the interface.** A consumer's required check is
named `<their job id> / <job name here>`. Renaming a job here silently breaks
every consumer's branch protection — treat it as a breaking change.

## Changing this repo

1. Confirm it passes the "rule of thumb" above — generic, not product-specific.
2. Accept configuration as explicit `workflow_call` `inputs:`/`secrets:`, never
   by reading `github.event.*` directly unless that input is itself passed
   through explicitly. This keeps behaviour independent of what triggered the
   calling workflow. `github.repository`, `github.run_id` and similar
   run-level context are fine.
3. Update the table above, `README.md`, and any affected template in the same
   change.
4. Work on a branch and open a PR — `self-lint` must pass before merge.
   Conventional Commits apply here too (`feat(workflows): add …`).
5. Squash-merge with an explicit `--subject` and `--body`
   (see `docs/lessons-learned.md` for why).

## For a Claude Code session working in a CONSUMING repo

If you're reading this because a consuming repo's own `CLAUDE.md` points
here: the consuming repo's local workflow files that call into this repo are
thin wrappers only — they should contain the trigger (`on:`) and the `uses:`
line with its `with:`/`secrets:`, and nothing else. If you find yourself
wanting to add real logic to one of those wrapper files, that logic almost
certainly belongs in a new workflow in *this* repo instead, so every other
consuming project can use it too.

Setting up a brand-new consuming project: follow
`docs/new-project-setup.md` in order, copying from `templates/`.
