# SENSE Helm Charts

Helm charts for deploying the SENSE Orchestrator (SENSE-O) platform on Kubernetes. The full installation guide is at
https://stackv.github.io/sense-docs/operator-guide/installation/kubernetes/, and each chart's README covers its
values, required secrets and upgrade notes.

![SENSE-Dev-Env-planning-review-v2-sense-helm](https://github.com/user-attachments/assets/4bc74735-8b59-482f-9d26-51f071ebc367)

## Charts

| Chart                                          | Description                                                                                |
|------------------------------------------------|--------------------------------------------------------------------------------------------|
| [`sense-orchestrator`](orchestrator/README.md) | The SENSE-O application, with an embedded MySQL server.                                    |
| [`sense-keycloak`](keycloak/README.md)         | Keycloak SSO server with SENSE theming and realm data, with an embedded PostgreSQL server. |
| [`sense-portal`](portal/README.md)             | Stateless standalone SENSE-P web portal and API proxy for one or more orchestrators.       |
| [`sense-commons`](common/README.md)            | Library chart of helpers shared by the charts above; it cannot be installed on its own.    |

`sense-orchestrator` and `sense-keycloak` can be deployed separately: an orchestrator can point to a previously
deployed or shared Keycloak server.

## Installation

Add the repository and list the published versions:

```sh
helm repo add sense-helm https://stackv.github.io/sense-helm/
helm repo update
helm search repo sense-helm --versions
```

Each chart expects some secrets to exist before it is installed. Their names and keys are listed in the chart's README,
and `bin/create_secrets.sh` in the chart directory has example `kubectl` commands. Then copy the chart's `values.yaml`
into an override file, keep only the values you need to change, and install:

```sh
helm -n sense install sense-orchestrator sense-helm/sense-orchestrator --version <version> -f override.values.yaml
```

### Available versions

The repository publishes chart versions released within the last year. Older versions (`sense-keycloak` 0.8.0 and
earlier, `sense-orchestrator` 1.14.7 and earlier) were removed on 2026-12-05 together with their GitHub releases.
Installed releases are unaffected because Helm keeps each deployed chart in the release history, but upgrades must
target a published version. Check each chart's README for upgrade notes before moving between major versions.

## Maintaining the charts

Each chart change needs a SemVer bump of `version` in that chart's `Chart.yaml`. A change to `common/` affects every
chart that depends on it, so lint and render each of them. Before linting or rendering a chart with dependencies, run
`helm dependency build <chart-directory>`.

### Releasing

`./release.sh <chart-directory>` publishes a chart with [`cr`](https://github.com/helm/chart-releaser), configured by
`$HOME/.cr.yaml` (`token`, `owner`, `git-repo`). It packages the chart into `.cr-release-packages/`, creates a GitHub
release for each package there that does not have one yet, and adds them to `index.yaml` on the `gh-pages` branch.
Run it from an up-to-date `main` with a clean working tree.

Published packages are public, so check them before releasing:

- `helm package` includes every file in the chart directory unless `.helmignore` excludes it; `.gitignore` does not
  apply. Keep realm dumps, override files, keystores and other credentials out of chart directories, or make sure the
  chart's `.helmignore` excludes them. List a package's contents with `tar -tzf .cr-release-packages/<package>.tgz`.
- Keep only packages that should be published in `.cr-release-packages/`, because `cr` creates a release for every
  package there that is missing one, including packages for removed versions.
- Scan for secrets with `gitleaks git --log-opts=--all .`. The repository's `.gitleaks.toml` allowlists the empty
  placeholder keystore in `orchestrator/templates/blank-keystore.yaml`.

GitHub secret scanning and push protection are enabled for this repository.
