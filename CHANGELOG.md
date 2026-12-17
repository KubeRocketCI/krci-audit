<a name="unreleased"></a>
## [Unreleased]

### Routine

- Update current development version


<a name="v0.3.0"></a>
## [v0.3.0] - 2026-12-17
### Bug Fixes

- Retry signature and Rekor lookups in the release workflow
- Bump kube-audit-rest to 1.0.33-distroless

### Routine

- Bump Go to 1.27.3
- Bump Go to 1.26.9
- Update current development version
- Update current development version


<a name="v0.2.0"></a>
## [v0.2.0] - 2026-09-23
### Features

- Update pgbackrest default image version
- add audit facets API for filter dropdown values

### Routine

- apply Dependabot version updates for Go modules and Actions
- bump vulnerable dependencies flagged by Dependabot
- configure Dependabot commit prefix to pass PR validation
- Update current development version


<a name="v0.1.0"></a>
## v0.1.0 - 2026-07-07
### Features

- add release pipeline with changelog generation
- add scheduled partition rotation and retention CronJob
- add optional namespace scoping to admission webhook
- add krci-audit read-only HTTP API
- add krci-audit admission capture and append-only store

### Bug Fixes

- suppress healthcheck logs by prioritizing Heartbeat middleware
- stop chart from creating unreliable DB credential Secrets
- align app image values path with CD Pipeline Operator convention

### Routine

- Align CI pipelines


[Unreleased]: https://github.com/KubeRocketCI/krci-audit/compare/v0.3.0...HEAD
[v0.3.0]: https://github.com/KubeRocketCI/krci-audit/compare/v0.2.0...v0.3.0
[v0.2.0]: https://github.com/KubeRocketCI/krci-audit/compare/v0.1.0...v0.2.0
