# Connecting a new project

The order matters — each step depends on the ones before it. Steps 1–4 are
safe on day one of any project. Step 5 (releases) waits until there is
something to deploy.

The reference implementation of everything here is
`Boss-730/healthcare-hr-portal`: when a template comment says "see the
reference repo", that is where to look.

---

## 1. Conventions first

Paste `templates/CLAUDE-snippet.md` into the project's `CLAUDE.md` and fill
in the `REPLACE` markers. The workflows enforce those rules; the snippet is
what tells a human, or Claude, what the rules are.

## 2. PR gates

Copy into the project's `.github/`:

| From `templates/` | To | Edit |
|---|---|---|
| `workflows/pr-title.yml` | `.github/workflows/` | nothing |
| `workflows/branch-name.yml` | `.github/workflows/` | `prefixes` only if they differ |
| `workflows/actionlint.yml` | `.github/workflows/` | nothing |
| `actionlint.yaml` | `.github/actionlint.yaml` | list any `vars.*` you use |
| `workflows/quality.yml` | `.github/workflows/` | **replace the steps with this stack's checks** |
| `workflows/ci.yml` | `.github/workflows/` | nothing |
| `workflows/labeler.yml` | `.github/workflows/` | nothing |
| `labeler.yml` | `.github/labeler.yml` | **replace the area globs** |
| `workflows/pr-lifecycle.yml` | `.github/workflows/` | limits, if you want different ones |
| `CODEOWNERS` | `.github/CODEOWNERS` | owners |

Open a PR with them on a `chore/` branch. That PR is the test: every check
should appear on it and pass. **Copy check names from `gh pr checks <n>`**,
never predict them — a job that calls a reusable workflow is named
`<calling job id> / <called job name>`, e.g. `lint-title / Lint title`.

If a call fails with "workflow was not found", this repo's Actions access
setting is wrong (it is a property of *this* repo, not the caller):

```bash
gh api -X PUT repos/Boss-730/gh-workflows/actions/permissions/access -f access_level=user
```

Already set; only needed again if someone resets it.

## 3. Dependabot

Copy `templates/dependabot.yml` to `.github/dependabot.yml`, change the
ecosystem if not npm. Keep the `commit-message` block — it is what makes
Dependabot's PR titles pass the PR title check.

Its first PRs arrive within minutes of merging the file. A grouped *majors*
PR with many packages will usually fail; close it and upgrade one major at a
time.

## 4. Branch protection (paid plans only)

On a free-plan **private** repo, branch protection and rulesets return
HTTP 403 — every check above is advisory. Don't merge red PRs. When the plan
allows it: require a PR, require the checks by their exact names from
`gh pr checks`, require branches up to date, no bypass.

Without it, the one real hole is direct pushes to `main`. If the host deploys
on push, a direct push skips every gate — step 5 closes that.

## 5. Releases and deploys

### 5a. A GitHub App for release-please

One App can serve every project on the account — create it once, install it
on each repo.

1. GitHub → Settings → Developer settings → GitHub Apps → New GitHub App.
   Create it on the **account that owns the repos** — an App limited to
   "Only on this account" cannot be installed anywhere else, and cannot be
   moved; if you get this wrong, delete it and recreate.
2. Webhook → **untick Active**.
3. Repository permissions: **Contents: Read and write**, **Pull requests:
   Read and write**. Nothing else.
4. Create → **Generate a private key** (a `.pem` downloads). Note the App ID.
   Lost the `.pem`? Generate another and delete the old one — keys are not
   recoverable, but they are replaceable.
5. Install App → select the repository.
6. Set the secrets without the values ever touching chat or shell history:

```bash
gh secret set RELEASE_APP_ID --body "<app id>"
gh secret set RELEASE_APP_PRIVATE_KEY < path/to/key.pem   # whole file, BEGIN/END lines included
```

Then delete the `.pem`. GitHub Apps are free.

### 5b. Release config

- `templates/release-please-config.json` → repo root. Set `package-name` and
  `release-type` (`node`, `python`, `go`, `simple`…).
- `templates/.release-please-manifest.json` → repo root, set to the current
  version.
- `templates/workflows/release.yml` → `.github/workflows/`. **Replace the
  Deploy step and the health URL** — it fails until you do, on purpose.
- Host token as a secret (e.g. `RAILWAY_TOKEN`).

### 5c. Prove it, then switch off the host's auto-deploy

1. Merge any `feat:`/`fix:` PR → expect a **release PR**, no tag.
2. Check the release PR has CI checks. None means the App token isn't being
   used (step 5a).
3. Merge the release PR → expect version bump, `CHANGELOG.md`, tag, GitHub
   Release, deploy, health check.
4. Hit the health endpoint; confirm the version.
5. **Now** switch off the host's own deploy-on-push (Railway: service →
   Settings → Source). Before step 3 that would leave no deploy path; after
   it, leaving it on means every merge deploys twice and un-released code goes
   live. Verify with:

```bash
gh api "repos/<owner>/<repo>/deployments?per_page=10" \
  -q '.[] | "\(.created_at) \(.sha[0:7]) by=\(.creator.login)"'
```

Each release should show **one** deployment, created by the pipeline — not a
second one by the host's bot.

### 5d. Optional, per project

These stay in the project, not here, because they know the stack:

- **Rollback** — manual `workflow_dispatch`, type the tag twice, check for
  destructive migrations since that tag before deploying it.
- **Hotfix lane** — deploy immediately when a `hotfix/*` PR merges, sharing
  the `deploy-production` concurrency group.
- **Migration guard** — on PRs touching migrations, flag destructive SQL.

The reference repo has all three.

---

## Budget

Free plan, private repos: **2,000 Actions minutes a month**, spending limit
£0 by default (jobs stop rather than bill). The full set above costs roughly
3–5 minutes per PR and 6–8 per release. Scheduled jobs are the risk: a cron
every 5 minutes is ~9,000 minutes a month on its own — use an external
uptime monitor (UptimeRobot free tier) for uptime, not Actions.
