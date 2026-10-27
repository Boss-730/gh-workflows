# gh-workflows

Shared, reusable GitHub Actions workflows for projects under this account.
Each file here is a `workflow_call` workflow — it does nothing on its own and
has no triggers of its own. A consuming repo references it like this:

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
    uses: Boss-730/gh-workflows/.github/workflows/pr-title.yml@main
    with:
      pr_title: ${{ github.event.pull_request.title }}
      pr_body: ${{ github.event.pull_request.body }}
```

## What's here

| File | What it checks |
|------|-----------------|
| `.github/workflows/pr-title.yml` | PR title follows Conventional Commits (`type(scope)!: description`) |
| `.github/workflows/actionlint.yml` | The calling repo's own `.github/workflows/**` files are valid |
| `.github/workflows/labeler.yml` | Applies PR labels from the calling repo's own `.github/labeler.yml` |
| `.github/workflows/branch-name.yml` | Branch is `<prefix>/<kebab-description>` (bot branches exempt) |
| `.github/workflows/pr-lifecycle.yml` | Flags PRs open too long and warns when too many are open (run on a schedule) |
| `.github/workflows/failure-issue.yml` | Opens or updates a GitHub issue when a caller's job fails |

See `CLAUDE.md` for the design rule on what belongs here versus what stays in
a product repo, and for versioning guidance.

## Adding a consuming repo

1. Add a thin wrapper workflow (see the example above) with the real trigger.
2. Reference `@main` while iterating; switch to a pinned tag once this
   library has a tagged release.
3. If the consuming repo's `CLAUDE.md` tracks CI/CD conventions, add a line
   pointing back here so a future Claude Code session in that repo knows
   where the actual check logic lives.
