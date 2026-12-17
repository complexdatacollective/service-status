# Upptime operations

This repository maintains its own workflows while continuing to use Upptime v1.46.5.
Every GitHub token comes from the current job's short-lived `github.token`.
The existing `GH_PAT`, `GH_APP_ID`, and `GH_APP_PRIVATE_KEY` are not used.
The environment variable named `GH_PAT` is Upptime's API input; it receives the
job token, never the repository secret of the same name.

## Monitoring and data

Uptime CI checks the seven configured endpoints hourly at minute 17, preserving
the Fresco Sandbox database wake-up limit. It commits history when status changes,
and opens/resolves incident issues. Response Time CI checks and records a sample
daily at 23:00 UTC. Summary CI and Graphs CI refresh the README, summary, API data,
and graphs daily at 00:00 UTC. The existing contextual notification secret
references are preserved; no secret values are logged or copied.

All data writers share a concurrency group for their ref and retain checkout
credentials for Upptime's Git pushes. Only monitoring needs Issues write access;
Summary CI needs Issues read access. Upptime's repository metadata edits and
automatic deletion of short-lived incident issues are disabled in .upptimerc.yml,
so these jobs do not require repository administration access.

Schedules in .upptimerc.yml are documentation/configuration for upstream tooling.
Update the matching workflow cron too when changing a schedule here.

Setup CI refreshes response times, README/summary, and graphs in order, then calls
Static Site CI. It never regenerates workflows or dispatches another writer while
holding its concurrency lock.

## Publishing

Static Site CI builds on pull requests with a read-only token, checks that the
homepage, history-route fallback, and custom-domain CNAME exist, and uploads a Pages artifact. Pull requests and
manual runs on feature branches cannot run its deploy job. Only a successful
default-branch build can deploy, with `pages: write` and `id-token: write`, using
`actions/deploy-pages` and the existing `github-pages` environment. The build job
cannot publish or push repository contents; the deploy job does not check out or
execute repository code.

Daily publishing remains at 01:00 UTC. Asset pushes on master and manual runs
also build the site. Built-in-token pushes do not need to trigger another workflow
or a branch-based Pages build.

### Approval required before activation

Production currently publishes `gh-pages` / `(root)`. Its `github-pages`
environment allows only the `gh-pages` branch. After reviewing this PR, approve
these coordinated changes before merging or changing any settings:

1. Change Pages > Build and deployment > Source to **GitHub Actions**, retaining
   the existing custom domain `status.networkcanvas.com`.
2. In the existing `github-pages` environment, replace the selected deployment
   branch `gh-pages` with `master`. Keep selected-branch enforcement and all other
   protection settings. Do not allow all branches or add feature branches.
3. Merge the reviewed PR and run Uptime CI, Response Time CI, and Static Site CI
   on master through the Actions tab. Check checkout, all endpoint results,
   a committed history sample, and the distinct Publish status site job.
4. Visit the public status homepage and a history page, and check the Pages
   deployment's artifact/commit. Confirm the next hourly scheduled Uptime run.

These setting changes are not performed by the workflows. A successful build or
artifact upload is not proof of publishing. A failed workflow is not itself a
service outage. Incident creation/resolution permissions cannot be proven by an
all-up run without deliberately creating an outage; do not fabricate one.

### Rollback

Keep the existing `gh-pages` branch and deployed site. If activation fails, revert
the PR, restore Pages to `gh-pages` / `(root)`, and restore the environment's single
allowed branch to `gh-pages`. This restores the old publishing configuration;
the old workflows still need working authentication. Do not reuse a disclosed PAT.

## Workflow maintenance

Upptime's `update-template` command deletes and rewrites eight workflow files
(including Setup CI and Static Site CI), restoring PAT/App selection and
branch-based publishing. Its automatic Update Template CI is therefore removed,
and Setup CI no longer invokes that command. The upstream Updates CI currently
only validates token presence and prints OK; that redundant legacy workflow is
also removed.

Dependabot proposes weekly GitHub Actions updates as PRs. Upptime and first-party
actions are pinned to reviewed commit SHAs with version comments. Review changes
to upstream commands, permissions, output directories, and this integration before
merging dependency updates. Workflow validation and the PR site build run without
production write permissions. Never import regenerated upstream workflows over
these repository-owned files.

References:
- [Upptime template replacement](https://github.com/upptime/uptime-monitor/blob/v1.46.5/src/update-template.ts)
- [Upptime monitoring commands](https://github.com/upptime/uptime-monitor/blob/v1.46.5/src/index.ts)
- [Artifact deployment permissions](https://github.com/actions/deploy-pages#security-considerations)
