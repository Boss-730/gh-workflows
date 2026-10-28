# gh-workflows

Shared, reusable GitHub Actions workflows for projects under this account,
with templates and a setup guide for connecting a new project.

**Connecting a new project? Start with
[`docs/new-project-setup.md`](docs/new-project-setup.md).**

## What you get

Once a project is connected:

- Every PR is checked for a Conventional Commits title, a valid branch name,
  valid workflow YAML, and the project's own quality gate.
- PRs are labelled by area automatically.
- PRs open longer than two days, or more than three open at once, get
  flagged.
- Dependencies update weekly in grouped PRs whose titles pass the checks.
- Merging to `main` keeps one standing release PR up to date. Merging that PR
  bumps the version, writes the changelog, tags, publishes a GitHub Release
  and deploys.
- A failed release or deploy opens a GitHub issue.

## Reusable workflows

| File | What it does |
|------|-----------------|
| `.github/workflows/pr-title.yml` | PR title follows Conventional Commits (`type(scope)!: description`) |
| `.github/workflows/branch-name.yml` | Branch is `<prefix>/<kebab-description>` (bot branches exempt) |
| `.github/workflows/actionlint.yml` | The calling repo's workflow files are valid |
| `.github/workflows/labeler.yml` | Applies PR labels from the calling repo's `.github/labeler.yml` |
| `.github/workflows/pr-lifecycle.yml` | Flags PRs open too long and warns when too many are open (run on a schedule) |
| `.github/workflows/failure-issue.yml` | Opens or updates a GitHub issue when a caller's job fails |
| `.github/workflows/release-please.yml` | Release PR / tag / GitHub Release via release-please and a GitHub App token |

Inputs, secrets and permissions for each are in [`CLAUDE.md`](CLAUDE.md).

## A consumer looks like this

```yaml
# .github/workflows/pr-title.yml in a consuming repo
name: PR title

on:
  pull_request:
    branches: [main]
    types: [opened, edited, reopened, synchronize]

permissions:
  contents: read

jobs:
  lint-title:
    uses: Boss-730/gh-workflows/.github/workflows/pr-title.yml@v1
    with:
      pr_title: ${{ github.event.pull_request.title }}
      pr_body: ${{ github.event.pull_request.body }}
```

Always reference `@v1`, not `@main`: changes on `main` reach consumers only
once they are tagged (see "Versioning" in [`CLAUDE.md`](CLAUDE.md)).

Ready-made versions of every wrapper, plus a quality/CI/release skeleton,
are in [`templates/`](templates/).

## Docs

- [`docs/new-project-setup.md`](docs/new-project-setup.md): the ordered checklist.
- [`docs/lessons-learned.md`](docs/lessons-learned.md): the traps behind the design.
- [`templates/CLAUDE-snippet.md`](templates/CLAUDE-snippet.md): conventions to paste into each project's `CLAUDE.md`.
