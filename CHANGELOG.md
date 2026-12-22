# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](http://keepachangelog.com/en/1.0.0/)
and this project's packages adheres to [Semantic Versioning](http://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [2.15.0] - 2026-11-30

### Changed

- Render either a CiliumNetworkPolicy or a NetworkPolicy per workload, and narrow them to the flows each workload needs: metrics scraping from the monitoring agent, the kube-apiserver only when Secrets or Certificates are monitored, and Vault only when the token exporter is configured.
- Add values to override the CiliumNetworkPolicy egress and ingress rules.

### Fixed

- Replace the deprecated VPA `updateMode: Auto` with its alias `Recreate`.

## [2.14.2] - 2026-11-27

### Fixed

- Only render the `policies.kyverno.io/v1` PolicyException when the cluster serves that API, so the chart installs on clusters without the CEL PolicyException CRD.

## [2.14.1] - 2026-11-26

### Added

- Add a `policies.kyverno.io/v1` PolicyException next to the `kyverno.io/v2` one, so the exception also applies to the CEL (ValidatingPolicy) versions of the policies. The CEL one is always rendered; set `kyvernoPolicyExceptions.legacy.enabled: false` to stop rendering the legacy one.
- Label the `kyverno.io/v2` PolicyException with `policy.giantswarm.io/migrated-to-cel: "true"`, to mark it as migrated to CEL.

## [2.14.0] - 2026-11-16

### Added

- `daemonset.updateStrategy` Helm value to configure the DaemonSet update strategy.

### Changed

- The DaemonSet rolling update replaces up to 10% of the pods at a time by default (previously one pod at a time), so the rollout finishes within the Helm timeout on large workload clusters.

## [2.13.0] - 2026-11-03

### Added

- `fingerprint` label (first 16 hex characters of the certificate's SHA-256 fingerprint) on `cert_exporter_not_after` and `cert_exporter_secret_not_after`.

### Changed

- `/metrics` now logs gather and encoding errors (such as a dropped duplicate series) instead of discarding them silently.
- A truly identical certificate duplicated within one secret key or file is reported once, without producing a gather error on every scrape.

### Fixed

- Certificates sharing a serial number in one secret key or file no longer collide into one series. Previously only the first, expired certificate was exported.

## [2.12.2] - 2026-10-29

### Fixed

- The `helm.sh/chart` label is valid for long chart versions: the 63-character cut trims the whole trailing run of `-`, `.` and `_`.

## [2.12.1] - 2026-09-17

### Fixed

- A cert file that cannot be read no longer aborts the scan of its whole cert path. Previously one unreadable file (such as a root-only `0600` `ca.crt` on an AKS node, where the exporter runs as an unprivileged user) stopped the walk, silently dropping every file sorting after it from the metrics. Unreadable files are now logged and skipped individually.

## [2.12.0] - 2026-07-29

### Added

- Regression tests covering the v2.11.1 metrics endpoint fix: concatenated and repeated certificates in secrets and files, and an endpoint level test asserting `/metrics` keeps returning 200 and serving the remaining metrics when a duplicate series is emitted.
- ATS: End to end test for a TLS secret whose `tls.crt` holds a concatenated certificate chain.

### Changed

- ATS: `cert_gen` now sets a certificate serial number, which defaulted to `0` for every generated certificate.

## [2.11.2] - 2026-07-28

### Changed

- Go: Update dependencies.
- Templates: Move PolicyException to `kube-system` namespace.

## [2.11.1] - 2026-06-26

### Fixed

- Add a `serialnumber` label to the `cert_exporter_not_after` and `cert_exporter_secret_not_after` metrics so concatenated certificates no longer collide into identical series. The collision made the registry fail `Gather()`, which blanked out the entire `/metrics` endpoint (regression from v2.10.1).
- Serve `/metrics` with `ContinueOnError` so a single problematic metric can no longer fail the whole scrape.

## [2.11.0] - 2026-05-10

### Changed

- Build and publish a multi-arch (linux/amd64 + linux/arm64) container image. Required so the cert-exporter daemonset can run on Graviton/arm64 nodepools without `exec format error`.

## [2.10.1] - 2026-04-08

### Fixed

- Parse all PEM blocks in secrets and certificate files, not just the first one. This fixes false alerts when multiple certificates are concatenated (e.g. Kyverno webhook cert rotation).

## [2.10.0] - 2026-03-10

### Added

- DaemonSet: Add VPA.

### Changed

- Values: Tune resources.

## [2.9.16] - 2026-02-04

### Changed

- Go: Update dependencies.

## [2.9.15] - 2025-12-19

### Changed

- Go: Update dependencies.

## [2.9.14] - 2025-11-25

### Changed

- Go: Update dependencies.

## [2.9.13] - 2025-11-01

### Changed

- Go: Update dependencies.

## [2.9.12] - 2025-10-09

### Changed

- Go: Update dependencies.

## [2.9.11] - 2025-10-07

### Changed

- Chart: Add value to toggle creation of Daemonset resources.

## [2.9.10] - 2025-10-02

### Changed

- Go: Update dependencies.

## [2.9.9] - 2025-08-26

### Changed

- Go: Update dependencies.

## [2.9.8] - 2025-07-31

### Changed

- Go: Update dependencies.

## [2.9.7] - 2025-06-07

### Changed

- Go: Update dependencies.

## [2.9.6] - 2025-06-03

### Changed

- Fix linting issues.
- Go: Update dependencies.

## [2.9.5] - 2025-03-17

### Changed

- Go: Update dependencies.

## [2.9.4] - 2025-02-17

### Changed

- Repository: Some chores. ([#418](https://github.com/giantswarm/cert-exporter/pull/418))
- Go: Update `go.mod` and `.nancy-ignore`. ([#437](https://github.com/giantswarm/cert-exporter/pull/437))

## [2.9.3] - 2024-11-05

### Changed

- Chart: Enable `global.podSecurityStandards.enforced`. ([#420](https://github.com/giantswarm/cert-exporter/pull/420))

## [2.9.2] - 2024-08-13

### Added

- Chart: Add VPA and resources configuration for deployment and daemonset. ([#382](https://github.com/giantswarm/cert-exporter/pull/382))

## [2.9.1] - 2024-07-05

### Changed

- Chart: Update PolicyExceptions to v2beta1. ([#358](https://github.com/giantswarm/cert-exporter/pull/358))

## [2.9.0] - 2024-01-12

### Added

- Add cert name to secret metric.

## [2.8.5] - 2024-01-08

### Changed

- Configure `gsoci.azurecr.io` as the default container image registry.

## [2.8.4] - 2023-10-26

### Fixed

- Fix daemonset and deployment Kyverno PolicyException.

## [2.8.3] - 2023-10-26

### Fixed

- Fix daemonset and deployment Kyverno PolicyException.

## [2.8.2] - 2023-10-23

### Changed

- Fix daemonset Kyverno PolicyException namespace.

## [2.8.1] - 2023-10-23

### Changed

- Make Kyverno PolicyExceptions configurable.

## [2.8.0] - 2023-10-18

### Changed

- Replace condition for PSP CR installation.

## [2.7.0] - 2023-09-27

### Changed

- Add Service Monitor.

## [2.6.0] - 2023-06-01

### Changed

- Remove the `Exist` toleration from deployment. This allows the pod to be rescheduled on a drained node sometimes causing the drain of a node to fail and require a manual fix

## [2.5.1] - 2023-05-04

### Changed

- Allow requests from the api-server.

## [2.5.0] - 2023-05-04

### Changed

- Update icon
- Disable PSPs for k8s 1.25 and newer.

## [2.4.0] - 2023-04-03

### Added

- Add cilium network policies.

## [2.3.1] - 2022-12-13

### Fixed

- Allow eviction for cert-exporter-deployment.

## [2.3.0] - 2022-09-05

### Changed

- Update base container image to quay.io/giantswarm/alpine:3.16.2-giantswarm.
- Update go to 1.18.
- Update github.com/giantswarm/k8sclient to v7.0.1.
- Update github.com/hashicorp/vault/api to v1.7.2.
- Update github.com/prometheus/client_golang to v1.13.0.
- Update github.com/spf13/afero to v1.9.2.
- Update k8s.io/api to v0.23.10.
- Update k8s.io/apimachinery to v0.23.10.
- Update k8s.io/client-go to v0.23.10.

### Added

- Add /etc/kubernetes/pki to --cert-paths flag in DaemonSet deployment.

## [2.2.0] - 2022-03-24

### Changed

- Change priorityClass to `system-node-critical` for the daemonset.

## [2.1.1] - 2022-03-16

### Fixed

- Allow egress to port 1053 to make in-cluster DNS queries work.
- Allow egress to port 443 to allow accessing vault.

## [2.1.0] - 2022-02-01

### Changed

- Make exporter's monitor flags configurable.

## [2.0.1] - 2021-12-15

### Changed

- Equalise labels in the helm chart.

## [2.0.0] - 2021-10-20

### Changed

- Export presence of `giantswarm.io/service-type: managed` label in cert-manager `Issuer` and `ClusterIssuer` CR referenced by `Certificate` CR `issuerRef` spec field to `cert_exporter_certificate_cr_not_after` metric as `managed_issuer` label.
- Add `--monitor-files` and `--monitor-secrets` flags.
- Add Deployment to helm chart to avoid exporting secrets and certificate metrics from DaemonSets.
- Build container image using retagged giantswarm alpine.
- Run as non-root inside container.

## [1.8.0] - 2021-08-25

### Added

- Add new `cert_exporter_certificate_cr_not_after` metric. This metric exports the `status.notAfter` field of cert-manager `Certificate` CR.

### Changed

- Remove static certificate source label from `cert_exporter_secret_not_after` (static value `secret`) and `cert_exporter_not_after` (static value `file`) metrics.

## [1.7.1] - 2021-05-26

### Fixed

- Fix configuration version in `Chart.yaml`.

## [1.7.0] - 2021-05-26

### Changed

- Prepare helm values to configuration management.
- Update architect-orb to v3.0.0.

## [1.6.1] - 2021-03-26

### Changed

- Set docker.io as the default registry

## [1.6.0] - 2021-01-27

### Added

- Add exceptions in NetworkPolicies to allow DNS to work correctly through port 53.

## [1.5.0] - 2021-01-05

### Changed

- Check ca.crt expiries in TLS secrets. ([#109](https://github.com/giantswarm/cert-exporter/pull/109))

## [1.4.0] - 2020-12-02

### Added

- Add new metric (`cert_exporter_secret_not_after`) which tracks expiry of TLS certificates stored in Kubernetes secrets. ([#92](https://github.com/giantswarm/cert-exporter/pull/92))

## [1.3.0] - 2020-09-17

### Added

- Add Network Policy.

### Changed

- Remove `hostNetwork` and `hostPID` capabilities.

## [1.2.4] - 2020-08-13

### Fixed

- Adjusted vault token format check for base62 tokens.

## [v1.2.3] 2020-05-15

### Changed
- Update prometheus/client_golang dependency
- Migrate from dep to go modules
- Move to App deployment

## [v1.2.2] 2020-04-01

### Changed

- Change daemonset to use release revision not time for Helm 3 support.

## [v1.2.1] 2019-12-24

### Changed

- Remove CPU limits.

## [v1.2.0] 2019-10-23

### Added

- Push cert-exporter to default app catalog.

## v1.1.0 2019-07-17

### Changed

- Tolerations changed to tolerate all taints.
- Change priority class to `giantswarm-critical`.

[Unreleased]: https://github.com/giantswarm/cert-exporter/compare/v2.15.0...HEAD
[2.15.0]: https://github.com/giantswarm/cert-exporter/compare/v2.14.2...v2.15.0
[2.14.2]: https://github.com/giantswarm/cert-exporter/compare/v2.14.1...v2.14.2
[2.14.1]: https://github.com/giantswarm/cert-exporter/compare/v2.14.0...v2.14.1
[2.14.0]: https://github.com/giantswarm/cert-exporter/compare/v2.13.0...v2.14.0
[2.13.0]: https://github.com/giantswarm/cert-exporter/compare/v2.12.2...v2.13.0
[2.12.2]: https://github.com/giantswarm/cert-exporter/compare/v2.12.1...v2.12.2
[2.12.1]: https://github.com/giantswarm/cert-exporter/compare/v2.12.0...v2.12.1
[2.12.0]: https://github.com/giantswarm/cert-exporter/compare/v2.11.2...v2.12.0
[2.11.2]: https://github.com/giantswarm/cert-exporter/compare/v2.11.1...v2.11.2
[2.11.1]: https://github.com/giantswarm/cert-exporter/compare/v2.11.0...v2.11.1
[2.11.0]: https://github.com/giantswarm/cert-exporter/compare/v2.10.1...v2.11.0
[2.10.1]: https://github.com/giantswarm/cert-exporter/compare/v2.10.0...v2.10.1
[2.10.0]: https://github.com/giantswarm/cert-exporter/compare/v2.9.16...v2.10.0
[2.9.16]: https://github.com/giantswarm/cert-exporter/compare/v2.9.15...v2.9.16
[2.9.15]: https://github.com/giantswarm/cert-exporter/compare/v2.9.14...v2.9.15
[2.9.14]: https://github.com/giantswarm/cert-exporter/compare/v2.9.13...v2.9.14
[2.9.13]: https://github.com/giantswarm/cert-exporter/compare/v2.9.12...v2.9.13
[2.9.12]: https://github.com/giantswarm/cert-exporter/compare/v2.9.11...v2.9.12
[2.9.11]: https://github.com/giantswarm/cert-exporter/compare/v2.9.10...v2.9.11
[2.9.10]: https://github.com/giantswarm/cert-exporter/compare/v2.9.9...v2.9.10
[2.9.9]: https://github.com/giantswarm/cert-exporter/compare/v2.9.8...v2.9.9
[2.9.8]: https://github.com/giantswarm/cert-exporter/compare/v2.9.7...v2.9.8
[2.9.7]: https://github.com/giantswarm/cert-exporter/compare/v2.9.6...v2.9.7
[2.9.6]: https://github.com/giantswarm/cert-exporter/compare/v2.9.5...v2.9.6
[2.9.5]: https://github.com/giantswarm/cert-exporter/compare/v2.9.4...v2.9.5
[2.9.4]: https://github.com/giantswarm/cert-exporter/compare/v2.9.3...v2.9.4
[2.9.3]: https://github.com/giantswarm/cert-exporter/compare/v2.9.2...v2.9.3
[2.9.2]: https://github.com/giantswarm/cert-exporter/compare/v2.9.1...v2.9.2
[2.9.1]: https://github.com/giantswarm/cert-exporter/compare/v2.9.0...v2.9.1
[2.9.0]: https://github.com/giantswarm/cert-exporter/compare/v2.8.5...v2.9.0
[2.8.5]: https://github.com/giantswarm/cert-exporter/compare/v2.8.4...v2.8.5
[2.8.4]: https://github.com/giantswarm/cert-exporter/compare/v2.8.3...v2.8.4
[2.8.3]: https://github.com/giantswarm/cert-exporter/compare/v2.8.2...v2.8.3
[2.8.2]: https://github.com/giantswarm/cert-exporter/compare/v2.8.1...v2.8.2
[2.8.1]: https://github.com/giantswarm/cert-exporter/compare/v2.8.0...v2.8.1
[2.8.0]: https://github.com/giantswarm/cert-exporter/compare/v2.7.0...v2.8.0
[2.7.0]: https://github.com/giantswarm/cert-exporter/compare/v2.6.0...v2.7.0
[2.6.0]: https://github.com/giantswarm/cert-exporter/compare/v2.6.0...v2.6.0
[2.6.0]: https://github.com/giantswarm/cert-exporter/compare/v2.5.1...v2.6.0
[2.5.1]: https://github.com/giantswarm/cert-exporter/compare/v2.5.0...v2.5.1
[2.5.0]: https://github.com/giantswarm/cert-exporter/compare/v2.4.0...v2.5.0
[2.4.0]: https://github.com/giantswarm/cert-exporter/compare/v2.3.1...v2.4.0
[2.3.1]: https://github.com/giantswarm/cert-exporter/compare/v2.3.0...v2.3.1
[2.3.0]: https://github.com/giantswarm/cert-exporter/compare/v2.2.0...v2.3.0
[2.2.0]: https://github.com/giantswarm/cert-exporter/compare/v2.1.1...v2.2.0
[2.1.1]: https://github.com/giantswarm/cert-exporter/compare/v2.1.0...v2.1.1
[2.1.0]: https://github.com/giantswarm/cert-exporter/compare/v2.0.1...v2.1.0
[2.0.1]: https://github.com/giantswarm/cert-exporter/compare/v2.0.0...v2.0.1
[2.0.0]: https://github.com/giantswarm/cert-exporter/compare/v1.8.0...v2.0.0
[1.8.0]: https://github.com/giantswarm/cert-exporter/compare/v1.7.1...v1.8.0
[1.7.1]: https://github.com/giantswarm/cert-exporter/compare/v1.7.0...v1.7.1
[1.7.0]: https://github.com/giantswarm/cert-exporter/compare/v1.6.1...v1.7.0
[1.6.1]: https://github.com/giantswarm/cert-exporter/compare/v1.6.0...v1.6.1
[1.6.0]: https://github.com/giantswarm/cert-exporter/compare/v1.5.0...v1.6.0
[1.5.0]: https://github.com/giantswarm/cert-exporter/compare/v1.4.0...v1.5.0
[1.4.0]: https://github.com/giantswarm/cert-exporter/compare/v1.3.0...v1.4.0
[1.3.0]: https://github.com/giantswarm/cert-exporter/compare/v1.2.4...v1.3.0
[1.2.4]: https://github.com/giantswarm/cert-exporter/compare/v1.2.3...v1.2.4
[v1.2.3]: https://github.com/giantswarm/cert-exporter/compare/v1.2.2...v1.2.3
[v1.2.2]: https://github.com/giantswarm/cert-exporter/compare/v1.2.1...v1.2.2
[v1.2.1]: https://github.com/giantswarm/cert-exporter/compare/v1.2.0...v1.2.1
[v1.2.0]: https://github.com/giantswarm/cert-exporter/releases/tag/v1.2.0
