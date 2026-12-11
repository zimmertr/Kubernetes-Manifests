# Configuration

The settings that shape how this repo is checked and kept current. Each app's own settings live in its folder's `values.yml` and kustomization.

## Renovate

`.github/renovate.json` extends zimmertr/yggdrasil's shared preset, `github>zimmertr/yggdrasil//defaults/renovate`, so Renovate finds image tags and chart versions in the manifests, and actions in the workflows. The preset holds the rules every repo shares:

- Every release waits seven days, and everything below a major then merges itself.
- The riskiest upstreams, those that hold a write token or have one maintainer, wait 30 days instead. Here that is the argocd-diff-preview image (zimmertr/yggdrasil record 0062).
- An image whose registry gives no publish date (GHCR, Quay, ECR) can't be aged, so it merges with no wait.
- zimmertr/yggdrasil's module pin merges with no wait.

This repo adds only its own rules, and each carries its reason in its `description`:

- `ghcr.io/zimmertr/bluebird`, `ghcr.io/zimmertr/bluebird-helm`, `ghcr.io/zimmertr/hevy-garmin-sync-helm`, `ghcr.io/zimmertr/personal-website` and `ghcr.io/zimmertr/mountaineers-activity-scraper` are off: those repos' releases write their tags here ([CICD.md](CICD.md#bump-prs-from-other-repos)).
- `ghcr.io/ggml-org/llama.cpp` follows only its `light-b<build>` tags.
- The `llama-swap` chart's releases count as minors. It bumps its major on every release (273.0.0 to 275.0.0), so each would otherwise wait for TJ.
- The groundhog2k `postgres` chart never merges itself. It moves PostgreSQL's major inside a chart minor (1.6.10 took LiteLLM's database from 18 to 19), and a new major won't start on the old one's data, so a bump that changes the major needs [the upgrade steps](USAGE.md#upgrading-litellms-postgresql) first.
- A regex manager reads `# renovate:` comments on workflow `env:` lines, such as `DIFF_PREVIEW_IMAGE`. A value may carry `@sha256:` and a digest, and Renovate moves both.
- Folders matching `*/*.disabled/*` are ignored.
- `prConcurrentLimit` and `prHourlyLimit` are `0`, so Renovate opens every update as soon as it is old enough.

## Watch patterns

`Validate manifests` renders only the apps a PR touches ([CICD.md](CICD.md#what-validate-manifests-renders)). It reads the `argocd-diff-preview/watch-pattern` annotation, a regex matched against the PR's changed files:

| Where | Pattern | Renders when |
|---|---|---|
| Each folder's ApplicationSet | `<folder>/.*` | Anything in the folder changes |
| Each ApplicationSet's template, so each generated app | `{{ path }}/.*` | Anything in that app's folder changes |
| `public/bluebird-pr/applicationset.yml` | `public/bluebird-pr/.*` | The preview set or its project changes |
| `misc/hevy-garmin-sync-pr/applicationset.yml` | `misc/hevy-garmin-sync-pr/.*` | The preview set or its project changes |
| `root-applicationset.yml` | `(.*/)?applicationset\.yml` | Any ApplicationSet changes |
| `root-appproject.yml` | `(.*/)?appproject\.yml` | Any AppProject changes |

Argo CD itself ignores these annotations. A new folder of apps copies its ApplicationSet from a sibling, annotations included.

## The throwaway Argo CD

`pr.yml` gives argocd-diff-preview a `values.yaml` with `configs.cm."kustomize.buildOptions": "--enable-helm"`, the one setting from `argo/argo-cd/values.yml` the apps need to render, and the chart version from `argo/argo-cd/kustomization.yml`. The image is pinned by tag and digest in `DIFF_PREVIEW_IMAGE`.

## Secrets and volumes

Not in the repo. The README lists every Secret and ZFS volume to create by hand, and the outputs of zimmertr/yggdrasil's `terraform/cloudflare` some of them read.
