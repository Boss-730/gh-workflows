<!--
Paste everything below this comment into the consuming project's CLAUDE.md,
then fix the REPLACE markers. It is the contract the shared workflows enforce,
written for a future Claude Code session (or a new teammate) in that project.
-->

## Git conventions (mandatory)

### Branches

All work happens on a branch — never commit directly to `main`. Name it
`<prefix>/<short-kebab-description>` (three or four words):

| Prefix | Use for |
|---|---|
| `feature/` | New user-facing capability |
| `fix/` | Bug fix |
| `doc/` | Documentation only |
| `chore/` | CI, build, dependencies, tooling, refactors |
| `hotfix/` | Urgent production fix (deploys on merge, if this project has a hotfix lane) |

The branch prefix is `doc/` (singular); the commit type is `docs:` (plural).
Both are correct in their own place.

### Branch lifecycle — trunk-based

1. `main` is the only long-lived branch. No `develop`, no `release/*`.
2. A branch lives **two days at most**. Older means too big: merge what works, continue on a new branch.
3. **Never stack PRs.** Every branch is based on `main`. Merge the parent before branching again.
4. Long features ship as many small merges behind a feature flag, not one long branch.
5. Repo-wide formatting/codemod PRs merge the same day, alone, before feature work.
6. **Three open PRs maximum.**

### Commits and PR titles — Conventional Commits

`<type>(<scope>)!: <description>` — lowercase after the colon, imperative
("add", not "added"), no trailing full stop, 72 characters max.

Types: `feat` `fix` `docs` `style` `refactor` `perf` `test` `build` `ci`
`chore` `revert`. Only `feat` (minor) and `fix`/`perf` (patch) produce a
release; the rest are hidden from the changelog.

A breaking change takes `!` in the title **and** a `BREAKING CHANGE:` footer.
Any line in a merged commit body that *starts* with `BREAKING CHANGE:` bumps
the major version — so never let one appear by accident (see below).

PR body headings: `## What changed`, `## Why`, `## Testing`, and
`## Breaking changes` if any.

### Merging

Squash-merge only, and **always set the commit message explicitly**:

```bash
gh pr merge <n> --squash --delete-branch --subject "<PR title> (#<n>)" --body ""
```

`gh pr merge --squash` without `--body` concatenates every commit body on the
branch into the commit on `main`, and release-please reads that. Dependabot
PR bodies quote upstream release notes containing "BREAKING CHANGES".

## CI/CD

Shared, product-agnostic workflow logic lives in
[`Boss-730/gh-workflows`](https://github.com/Boss-730/gh-workflows) — read its
`CLAUDE.md` before changing any workflow here. Files in this repo that call it
are thin wrappers (trigger + `uses:` + `with:`); put real logic in the shared
repo, not in a wrapper.

| File | What it does | Blocks merge? |
|---|---|---|
| `ci.yml` → `quality.yml` (fast) | This project's checks on every PR | Yes |
| `pr-title.yml` | Conventional Commits title check | Yes |
| `branch-name.yml` | Branch prefix + kebab-case | Yes |
| `labeler.yml` | Area labels from `.github/labeler.yml` | No |
| `actionlint.yml` | Lints workflow files when they change | Yes |
| `pr-lifecycle.yml` | Flags PRs over 2 days old / more than 3 open | No — warns |
| `release.yml` | quality (full) → release-please → deploy → alert on failure | — |
| `.github/dependabot.yml` | Weekly grouped dependency PRs | — |

"Blocks" is only enforced if branch protection is on; on a free-plan private
repo it is advisory — a red PR can still be merged, so don't.

**Releasing:** merge PRs as normal; release-please keeps one standing release
PR up to date. Merging that PR tags, publishes the GitHub Release and deploys.

**An open `ci-failure` issue** means the release/deploy path failed. Fix it
before merging anything else; close the issue when resolved.

REPLACE: deploy target, health URL, rollback procedure, and any
project-specific workflows (migration checks, hotfix lane, e2e).
