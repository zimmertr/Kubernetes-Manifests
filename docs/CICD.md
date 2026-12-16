# CI/CD

How a change gets from a PR to the cluster.

```mermaid
flowchart LR
  pr["PR to main<br/>(TJ, Renovate, or another repo's release)"] --> checks["Required checks"]
  checks -->|all green| merge["Squash merge<br/>(auto-merge for bumps)"]
  merge --> argo["Argo CD syncs main<br/>prune + self-heal"]
```

## PR checks

| Workflow | Check | What it does |
|---|---|---|
| `pr.yml` | `Validate manifests` | argocd-diff-preview renders the apps the PR touches with Argo CD, in a throwaway kind cluster on the runner, for both `main` and the PR, and posts the rendered diff as a sticky comment. A manifest Argo CD can't render fails it. argocd-diff-preview's image and kind's node image come through `mirror.gcr.io`, Google's cache of Docker Hub, so a Docker Hub outage doesn't fail it (zimmertr/yggdrasil record 0070). The node image is the one the release's kind defaults to, and moves by hand when a bump moves kind. Record: [0001](architectural-decision-records/0001-argo-cd-renders-every-pr.md) |
| `pr-title.yml` | `PR Title / PR Title` | zimmertr/yggdrasil's `pr-title` module: the title must be `type(scope): summary`. |
| `lint.yml` | `Lint / actionlint`, `Lint / zizmor`, `Lint / semgrep`, `Lint / shellcheck`, `Lint / docs` | zimmertr/yggdrasil's `lint` module: actionlint and zizmor over the workflows, shellcheck over the scripts, and lychee and an em dash check over the Markdown. Semgrep's Dockerfile rule finds nothing to scan here. |

Branch protection requires all seven, with admins included. Renaming a job means updating the required checks in the same change.

`scorecard.yml` runs zimmertr/yggdrasil's `scorecard` module weekly and on every push to `main`. OpenSSF Scorecard's findings land in the Security tab, and nothing fails a PR.

### What `Validate manifests` renders

- Each ApplicationSet and each app it generates carries an `argocd-diff-preview/watch-pattern` annotation ([CONFIGURATION.md](CONFIGURATION.md#watch-patterns)). Only the apps whose folder the PR touches are rendered, plus any ApplicationSet whose own file changed.
- A PR that touches no app selects nothing, and the tool stops before it creates a cluster.
- The throwaway Argo CD is the chart version `argo/argo-cd/kustomization.yml` pins in the PR, with `--enable-helm`, so it renders the way the cluster does.
- The annotations are read from `main`, so a PR that adds one renders every app once.

## Bump PRs from other repos

bluebird, bluebird-helm, hevy-garmin-sync, Personal-Website and Mountaineers-Activity-Scraper release through zimmertr/yggdrasil's `release` module. After a release, it opens a PR here that sets the new image tag or chart version, titled `chore: bump ...`, and arms auto-merge. The PR merges itself once the checks above pass. Renovate leaves those packages alone (`.github/renovate.json`), so no bot PR races the release.

## Renovate

Renovate keeps the charts, images and tools current ([CONFIGURATION.md](CONFIGURATION.md#renovate)). Its PRs are titled `chore(deps): update ...`. Everything below a major merges itself once it is seven days old and the checks pass, or 30 days for the riskiest upstreams the preset names, such as the argocd-diff-preview image (zimmertr/yggdrasil record 0062). yggdrasil's module pin, and an image whose registry gives no publish date (GHCR, Quay, ECR), merge with no wait. Majors wait for TJ.

## After the merge

Argo CD polls `main` and syncs every app with prune and self-heal. To skip the wait for one app:

```bash
kubectl -n argo-system annotate application <app> argocd.argoproj.io/refresh=normal --overwrite
```
