# Lessons learned

Each of these actually happened while building the reference pipeline in
`Boss-730/healthcare-hr-portal` (October 2026). They are why the templates
look the way they do.

## Versioning

**A stray `BREAKING CHANGE:` line bumps the major version.** release-please
treats any commit-body line that *starts* with `BREAKING CHANGE:` as a
breaking change — including a line that only got there because prose
wrapped. The first release PR proposed 2.0.0 instead of 1.2.0 because of one.

**`gh pr merge --squash` without `--body` concatenates every branch commit's
body** into the commit on main. A branch where one intermediate commit had a
breaking-change footer leaked it onto main. Always pass `--subject` and
`--body` explicitly.

**Fixing a commit already on main without rewriting history:** add this to
the merged PR's description, then re-run the Release workflow:

```
BEGIN_COMMIT_OVERRIDE
feat(scope): the message release-please should read instead
END_COMMIT_OVERRIDE
```

## Tokens and triggers

**PRs opened with `GITHUB_TOKEN` trigger no `pull_request` workflows.** The
release PR would never get checks. Hence the GitHub App.

**A GitHub App created on the wrong account can't be moved.** Delete and
recreate it on the account that owns the repos.

**Reusable workflows in a private repo are uncallable by default**, even from
the same account — the `access_level=user` setting on *this* repo.

## Checks

**Predicted check names are wrong.** A job calling a reusable workflow is
named `<calling job id> / <called job name>`. Read names from
`gh pr checks`. A required check whose name nothing reports any more blocks
every PR forever.

**`continue-on-error: true` makes a job report success whatever happens.**
Integration tests ran "green" for weeks while being unable to fail anything.
To know whether a non-blocking job really passes, read its log, not its tick.

**Run expensive checks on PRs too, not only on main.** A failure found after
merge still stops the release, but the broken code is already on main and
everyone else is building on it.

**actionlint runs shellcheck on every `run:` block.** Intentional unquoted
expansions need `# shellcheck disable=SC2086` with a comment saying why.

## Deploys

**The host's own deploy-on-push and the pipeline will both deploy.** We had
two deploys per release (and un-released CI-only merges going live) until
Railway's auto-deploy was switched off. GitHub's deployments API shows who
created each deployment — use it to verify there is exactly one.

**A finished deploy command is not a working app.** Always follow it with a
health check loop, and put the version in the health response so you can
confirm *which* build is serving.

## Dependencies

**Dependabot's default PR titles fail Conventional Commits.** Set
`commit-message` in `dependabot.yml`.

**A lockfile refresh upgrades transitive packages you never named.** A
minor-updates PR pulled a lint plugin with new rules that failed seven
components. Pin it with `overrides` and handle the rules in their own PR.

**A grouped majors PR rarely lands.** Close it, upgrade one major at a time.

## Shared workflows

**`@main` means every merge here is a deploy to every consumer.** The library
was referenced as `@main` while it was being shaped; once it was proven it was
tagged `v1` and consumers pinned to that, so a change here reaches them only
when someone deliberately moves the tag.

## Plans

**Branch protection is a paid feature on private repos** (HTTP 403 on free).
Until upgraded, every gate is advisory — the discipline is the gate.
