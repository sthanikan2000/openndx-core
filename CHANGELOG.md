# Changelog

All notable changes to OpenNDX Core are recorded here for the people who deploy and run it, and for the members and integrators who call its APIs and CLI. Each GitHub Release repeats its section from this file, then adds the image digests and the list of pull requests merged since the previous release.

The format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/), and versions follow [Semantic Versioning](https://semver.org/spec/v2.0.0.html). Until 1.0.0, a minor release (0.x.0) may contain breaking changes; they are always listed under **Upgrade notes**. Release dates are the day of release in UTC. Releases 0.7.0 and earlier are described on [GitHub Releases](https://github.com/openndx/openndx-core/releases).

## [Unreleased]

## [0.8.1] - 2026-12-01

### Fixed

- Rehearsal patch release on the 0.8 line, from the `release/0.8.x` maintenance branch, with no changes since 0.8.0. It checks that a patch to an older line is tagged 0.8.1 and 0.8 only, and leaves `latest` with 0.9.0.

## [0.8.0] - 2026-12-01

### TL;DR

- **What's new:** Audit records go to any OpenTelemetry (OTLP) collector, in place of the Argus audit service. Images are published for amd64 and arm64, each service's `/health` reports its version, and the Helm chart is published with each release. ThunderID is now 1.1.1.
- **What you need to do:** Move the Orchestration Engine's `foundationalIdArgName` to `consentEngine.ownerIdArgName`. Remove `audit.url` and `audit.apiKey` from the OE and PB configs, and set `otel.endpoint` to keep audit records. Install ThunderID 1.1.1, and refuse its `PUT /users/me` at your gateway. No database change is needed.
- **Watch for:** Without `otel`, the OE and PB drop audit records. Install the chart from its registry: a chart from a checkout now needs its image tags set.
- **Security:** Any signed-in ThunderID user can change the claim that names a consent's owner unless your gateway refuses `PUT /users/me`. This holds for earlier releases too.

### Upgrade notes

#### Every deployment

- The Orchestration Engine reads the owner ID argument from `consentEngine.ownerIdArgName`: move the top-level `foundationalIdArgName` there, under its new name. An OE whose config sets `consentEngine.url` without it fails at startup, naming the key. In Helm, set `orchestrationEngine.config.consentEngine.ownerIdArgName`. A deployment without a Consent Engine can drop the key. ([#794](https://github.com/openndx/openndx-core/pull/794))

  ```yaml
  consentEngine:
    url: http://consent-engine:8081/internal/api/v1
    ownerIdArgName: nic
  ```

- Audit records go over OTLP, not to Argus. Remove `audit.url` and `audit.apiKey` from the OE and PB configs: a config that still sets `apiKey: "{{env:ARGUS_API_KEY}}"` fails at startup once `ARGUS_API_KEY` is unset. To keep audit records, set `otel.endpoint` to an OTLP/HTTP collector or backend, and `otel.headers` for its credentials; in Helm, `orchestrationEngine.config.otel` and `portalBackend.config.otel`. ([#816](https://github.com/openndx/openndx-core/pull/816))
- A Portal Backend database created before 0.5 still has the `members.idp_user_id` column unless 0.5 or 0.6 ran with `runMigration` on, and `schema.sql` doesn't remove it. Drop it once: `ALTER TABLE members DROP COLUMN IF EXISTS idp_user_id;` ([#822](https://github.com/openndx/openndx-core/pull/822))

#### ThunderID

- Install ThunderID 1.1.1; with Helm, `--version 1.1.1`. Its chart values haven't changed, and existing data needs no migration. ([#814](https://github.com/openndx/openndx-core/pull/814))
- Refuse ThunderID's `PUT /users/me` at the ingress or gateway in front of it, as [Refuse self-service attribute changes](https://github.com/openndx/openndx-core/blob/v0.8.0/deploy/helm/openndx/README.md#refuse-self-service-attribute-changes) in the chart README shows. OpenNDX doesn't call the route. ([#832](https://github.com/openndx/openndx-core/pull/832))

#### Helm

- Install the chart from `oci://ghcr.io/openndx/charts/openndx` at the release's version; it deploys that release's images by default. A chart from a checkout has placeholder versions, so its install fails until you package it with `--app-version` set to a release or set each `image.tag`. ([885d214](https://github.com/sthanikan2000/openndx-core/commit/885d214e0e17e37888d06cab6b2f880822224e17))

### Added

- Images for `linux/amd64` and `linux/arm64`, with an SBOM and build provenance attached. ([a345a13](https://github.com/sthanikan2000/openndx-core/commit/a345a13d613257bfa2e4538075e87715f03d52de), [4afa491](https://github.com/sthanikan2000/openndx-core/commit/4afa49171f0d037443a9cd265ce65ee512ba6c6c))
- Each service's `GET /health` reports the version it was built as, and the Consent Portal shows it in a footer. ([14ad0fa](https://github.com/sthanikan2000/openndx-core/commit/14ad0fa30a1dcc0676e164eb58b3cf19e87dd880))

### Changed

- The OE and PB send audit records as OpenTelemetry logs, to any OTLP collector or backend. ([#816](https://github.com/openndx/openndx-core/pull/816))
- The Orchestration Engine reads the owner ID only when it asks the Consent Engine for consent. ([#794](https://github.com/openndx/openndx-core/pull/794))
- Images run on Alpine 3.24, and the Consent Portal on nginx's stable release, in place of the end-of-life Alpine 3.17. ([a345a13](https://github.com/sthanikan2000/openndx-core/commit/a345a13d613257bfa2e4538075e87715f03d52de))
- A release's images get their version tags only once a scan of every image finds no fixable CRITICAL CVE, and `latest` moves only to the highest release. ([4afa491](https://github.com/sthanikan2000/openndx-core/commit/4afa49171f0d037443a9cd265ce65ee512ba6c6c), [fc483f7](https://github.com/sthanikan2000/openndx-core/commit/fc483f793556f18f4773da168d234613e1b8bce0))
- The local stack runs the sample data providers from the published images of [openndx-farajaland](https://github.com/openndx/openndx-farajaland), and the local `observability/` stack is gone. ([#832](https://github.com/openndx/openndx-core/pull/832), [#817](https://github.com/openndx/openndx-core/pull/817))
- The documentation starts at [docs/README.md](https://github.com/openndx/openndx-core/blob/v0.8.0/docs/README.md), and the README is an overview. ([#837](https://github.com/openndx/openndx-core/pull/837), [#807](https://github.com/openndx/openndx-core/pull/807))

### Security

- The chart README says how to stop signed-in ThunderID users from changing the claim that names a consent's owner. ([#832](https://github.com/openndx/openndx-core/pull/832))
- The local callback server that `ondx` starts for sign-in drops a request whose headers take more than 10 seconds. ([#801](https://github.com/openndx/openndx-core/pull/801))
- Vulnerabilities can also be reported by email, and SECURITY.md lists the supported versions. ([#809](https://github.com/openndx/openndx-core/pull/809))

### Known issues

- Removing a field from an application's policy doesn't revoke the application's access to it: `PUT /api/v1/applications/{applicationId}/policy` grants the fields it is sent but never revokes the others. Revoke each field with `DELETE /api/v1/schemas/{schemaId}/field-policies/{id}/allowlist/{applicationId}`. ([#775](https://github.com/openndx/openndx-core/issues/775))
- The Portal Backend doesn't validate request bodies against `cmd/pb/openapi.yaml`. Send valid input, and when approving a submission, set `status` to exactly `approved`. ([#776](https://github.com/openndx/openndx-core/issues/776))
- A member that can update its own submission can approve it, since there is no separate reviewer scope ([Submission approval](https://github.com/openndx/openndx-core/blob/v0.8.0/cmd/pb/AUTHORIZATION.md#submission-approval)). Grant the submission write scopes only to members you trust to approve their own.

## [0.8.0-rc.2] - 2026-12-01

### TL;DR

- **What's new:** Audit records go to any OpenTelemetry (OTLP) collector, in place of the Argus audit service. Images are published for amd64 and arm64, each service's `/health` reports its version, and the Helm chart is published with each release. ThunderID is now 1.1.1.
- **What you need to do:** Move the Orchestration Engine's `foundationalIdArgName` to `consentEngine.ownerIdArgName`. Remove `audit.url` and `audit.apiKey` from the OE and PB configs, and set `otel.endpoint` to keep audit records. Install ThunderID 1.1.1, and refuse its `PUT /users/me` at your gateway. No database change is needed.
- **Watch for:** Without `otel`, the OE and PB drop audit records. Install the chart from its registry: a chart from a checkout now needs its image tags set.
- **Security:** Any signed-in ThunderID user can change the claim that names a consent's owner unless your gateway refuses `PUT /users/me`. This holds for earlier releases too.

### Upgrade notes

#### Every deployment

- The Orchestration Engine reads the owner ID argument from `consentEngine.ownerIdArgName`: move the top-level `foundationalIdArgName` there, under its new name. An OE whose config sets `consentEngine.url` without it fails at startup, naming the key. In Helm, set `orchestrationEngine.config.consentEngine.ownerIdArgName`. A deployment without a Consent Engine can drop the key. ([#794](https://github.com/openndx/openndx-core/pull/794))

  ```yaml
  consentEngine:
    url: http://consent-engine:8081/internal/api/v1
    ownerIdArgName: nic
  ```

- Audit records go over OTLP, not to Argus. Remove `audit.url` and `audit.apiKey` from the OE and PB configs: a config that still sets `apiKey: "{{env:ARGUS_API_KEY}}"` fails at startup once `ARGUS_API_KEY` is unset. To keep audit records, set `otel.endpoint` to an OTLP/HTTP collector or backend, and `otel.headers` for its credentials; in Helm, `orchestrationEngine.config.otel` and `portalBackend.config.otel`. ([#816](https://github.com/openndx/openndx-core/pull/816))
- A Portal Backend database created before 0.5 still has the `members.idp_user_id` column unless 0.5 or 0.6 ran with `runMigration` on, and `schema.sql` doesn't remove it. Drop it once: `ALTER TABLE members DROP COLUMN IF EXISTS idp_user_id;` ([#822](https://github.com/openndx/openndx-core/pull/822))

#### ThunderID

- Install ThunderID 1.1.1; with Helm, `--version 1.1.1`. Its chart values haven't changed, and existing data needs no migration. ([#814](https://github.com/openndx/openndx-core/pull/814))
- Refuse ThunderID's `PUT /users/me` at the ingress or gateway in front of it, as [Refuse self-service attribute changes](https://github.com/openndx/openndx-core/blob/v0.8.0-rc.2/deploy/helm/openndx/README.md#refuse-self-service-attribute-changes) in the chart README shows. OpenNDX doesn't call the route. ([#832](https://github.com/openndx/openndx-core/pull/832))

#### Helm

- Install the chart from `oci://ghcr.io/openndx/charts/openndx` at the release's version; it deploys that release's images by default. A chart from a checkout has placeholder versions, so its install fails until you package it with `--app-version` set to a release or set each `image.tag`. ([885d214](https://github.com/sthanikan2000/openndx-core/commit/885d214e0e17e37888d06cab6b2f880822224e17))

### Added

- Images for `linux/amd64` and `linux/arm64`, with an SBOM and build provenance attached. ([a345a13](https://github.com/sthanikan2000/openndx-core/commit/a345a13d613257bfa2e4538075e87715f03d52de), [4afa491](https://github.com/sthanikan2000/openndx-core/commit/4afa49171f0d037443a9cd265ce65ee512ba6c6c))
- Each service's `GET /health` reports the version it was built as, and the Consent Portal shows it in a footer. ([14ad0fa](https://github.com/sthanikan2000/openndx-core/commit/14ad0fa30a1dcc0676e164eb58b3cf19e87dd880))

### Changed

- The OE and PB send audit records as OpenTelemetry logs, to any OTLP collector or backend. ([#816](https://github.com/openndx/openndx-core/pull/816))
- The Orchestration Engine reads the owner ID only when it asks the Consent Engine for consent. ([#794](https://github.com/openndx/openndx-core/pull/794))
- Images run on Alpine 3.24, and the Consent Portal on nginx's stable release, in place of the end-of-life Alpine 3.17. ([a345a13](https://github.com/sthanikan2000/openndx-core/commit/a345a13d613257bfa2e4538075e87715f03d52de))
- A release's images get their version tags only once a scan of every image finds no fixable CRITICAL CVE, and `latest` moves only to the highest release. ([4afa491](https://github.com/sthanikan2000/openndx-core/commit/4afa49171f0d037443a9cd265ce65ee512ba6c6c), [fc483f7](https://github.com/sthanikan2000/openndx-core/commit/fc483f793556f18f4773da168d234613e1b8bce0))
- The local stack runs the sample data providers from the published images of [openndx-farajaland](https://github.com/openndx/openndx-farajaland), and the local `observability/` stack is gone. ([#832](https://github.com/openndx/openndx-core/pull/832), [#817](https://github.com/openndx/openndx-core/pull/817))
- The documentation starts at [docs/README.md](https://github.com/openndx/openndx-core/blob/v0.8.0-rc.2/docs/README.md), and the README is an overview. ([#837](https://github.com/openndx/openndx-core/pull/837), [#807](https://github.com/openndx/openndx-core/pull/807))

### Security

- The chart README says how to stop signed-in ThunderID users from changing the claim that names a consent's owner. ([#832](https://github.com/openndx/openndx-core/pull/832))
- The local callback server that `ondx` starts for sign-in drops a request whose headers take more than 10 seconds. ([#801](https://github.com/openndx/openndx-core/pull/801))
- Vulnerabilities can also be reported by email, and SECURITY.md lists the supported versions. ([#809](https://github.com/openndx/openndx-core/pull/809))

### Known issues

- Removing a field from an application's policy doesn't revoke the application's access to it: `PUT /api/v1/applications/{applicationId}/policy` grants the fields it is sent but never revokes the others. Revoke each field with `DELETE /api/v1/schemas/{schemaId}/field-policies/{id}/allowlist/{applicationId}`. ([#775](https://github.com/openndx/openndx-core/issues/775))
- The Portal Backend doesn't validate request bodies against `cmd/pb/openapi.yaml`. Send valid input, and when approving a submission, set `status` to exactly `approved`. ([#776](https://github.com/openndx/openndx-core/issues/776))
- A member that can update its own submission can approve it, since there is no separate reviewer scope ([Submission approval](https://github.com/openndx/openndx-core/blob/v0.8.0-rc.2/cmd/pb/AUTHORIZATION.md#submission-approval)). Grant the submission write scopes only to members you trust to approve their own.

## [0.8.0-rc.1] - 2026-12-01

### TL;DR

- **What's new:** Audit records go to any OpenTelemetry (OTLP) collector, in place of the Argus audit service. Images are published for amd64 and arm64, each service's `/health` reports its version, and the Helm chart is published with each release. ThunderID is now 1.1.1.
- **What you need to do:** Move the Orchestration Engine's `foundationalIdArgName` to `consentEngine.ownerIdArgName`. Remove `audit.url` and `audit.apiKey` from the OE and PB configs, and set `otel.endpoint` to keep audit records. Install ThunderID 1.1.1, and refuse its `PUT /users/me` at your gateway. No database change is needed.
- **Watch for:** Without `otel`, the OE and PB drop audit records. Install the chart from its registry: a chart from a checkout now needs its image tags set.
- **Security:** Any signed-in ThunderID user can change the claim that names a consent's owner unless your gateway refuses `PUT /users/me`. This holds for earlier releases too.

### Upgrade notes

#### Every deployment

- The Orchestration Engine reads the owner ID argument from `consentEngine.ownerIdArgName`: move the top-level `foundationalIdArgName` there, under its new name. An OE whose config sets `consentEngine.url` without it fails at startup, naming the key. In Helm, set `orchestrationEngine.config.consentEngine.ownerIdArgName`. A deployment without a Consent Engine can drop the key. ([#794](https://github.com/openndx/openndx-core/pull/794))

  ```yaml
  consentEngine:
    url: http://consent-engine:8081/internal/api/v1
    ownerIdArgName: nic
  ```

- Audit records go over OTLP, not to Argus. Remove `audit.url` and `audit.apiKey` from the OE and PB configs: a config that still sets `apiKey: "{{env:ARGUS_API_KEY}}"` fails at startup once `ARGUS_API_KEY` is unset. To keep audit records, set `otel.endpoint` to an OTLP/HTTP collector or backend, and `otel.headers` for its credentials; in Helm, `orchestrationEngine.config.otel` and `portalBackend.config.otel`. ([#816](https://github.com/openndx/openndx-core/pull/816))
- A Portal Backend database created before 0.5 still has the `members.idp_user_id` column unless 0.5 or 0.6 ran with `runMigration` on, and `schema.sql` doesn't remove it. Drop it once: `ALTER TABLE members DROP COLUMN IF EXISTS idp_user_id;` ([#822](https://github.com/openndx/openndx-core/pull/822))

#### ThunderID

- Install ThunderID 1.1.1; with Helm, `--version 1.1.1`. Its chart values haven't changed, and existing data needs no migration. ([#814](https://github.com/openndx/openndx-core/pull/814))
- Refuse ThunderID's `PUT /users/me` at the ingress or gateway in front of it, as [Refuse self-service attribute changes](https://github.com/openndx/openndx-core/blob/v0.8.0-rc.1/deploy/helm/openndx/README.md#refuse-self-service-attribute-changes) in the chart README shows. OpenNDX doesn't call the route. ([#832](https://github.com/openndx/openndx-core/pull/832))

#### Helm

- Install the chart from `oci://ghcr.io/openndx/charts/openndx` at the release's version; it deploys that release's images by default. A chart from a checkout has placeholder versions, so its install fails until you package it with `--app-version` set to a release or set each `image.tag`. ([885d214](https://github.com/sthanikan2000/openndx-core/commit/885d214e0e17e37888d06cab6b2f880822224e17))

### Added

- Images for `linux/amd64` and `linux/arm64`, with an SBOM and build provenance attached. ([a345a13](https://github.com/sthanikan2000/openndx-core/commit/a345a13d613257bfa2e4538075e87715f03d52de), [4afa491](https://github.com/sthanikan2000/openndx-core/commit/4afa49171f0d037443a9cd265ce65ee512ba6c6c))
- Each service's `GET /health` reports the version it was built as, and the Consent Portal shows it in a footer. ([14ad0fa](https://github.com/sthanikan2000/openndx-core/commit/14ad0fa30a1dcc0676e164eb58b3cf19e87dd880))

### Changed

- The OE and PB send audit records as OpenTelemetry logs, to any OTLP collector or backend. ([#816](https://github.com/openndx/openndx-core/pull/816))
- The Orchestration Engine reads the owner ID only when it asks the Consent Engine for consent. ([#794](https://github.com/openndx/openndx-core/pull/794))
- Images run on Alpine 3.24, and the Consent Portal on nginx's stable release, in place of the end-of-life Alpine 3.17. ([a345a13](https://github.com/sthanikan2000/openndx-core/commit/a345a13d613257bfa2e4538075e87715f03d52de))
- A release's images get their version tags only once a scan of every image finds no fixable CRITICAL CVE, and `latest` moves only to the highest release. ([4afa491](https://github.com/sthanikan2000/openndx-core/commit/4afa49171f0d037443a9cd265ce65ee512ba6c6c), [fc483f7](https://github.com/sthanikan2000/openndx-core/commit/fc483f793556f18f4773da168d234613e1b8bce0))
- The local stack runs the sample data providers from the published images of [openndx-farajaland](https://github.com/openndx/openndx-farajaland), and the local `observability/` stack is gone. ([#832](https://github.com/openndx/openndx-core/pull/832), [#817](https://github.com/openndx/openndx-core/pull/817))
- The documentation starts at [docs/README.md](https://github.com/openndx/openndx-core/blob/v0.8.0-rc.1/docs/README.md), and the README is an overview. ([#837](https://github.com/openndx/openndx-core/pull/837), [#807](https://github.com/openndx/openndx-core/pull/807))

### Security

- The chart README says how to stop signed-in ThunderID users from changing the claim that names a consent's owner. ([#832](https://github.com/openndx/openndx-core/pull/832))
- The local callback server that `ondx` starts for sign-in drops a request whose headers take more than 10 seconds. ([#801](https://github.com/openndx/openndx-core/pull/801))
- Vulnerabilities can also be reported by email, and SECURITY.md lists the supported versions. ([#809](https://github.com/openndx/openndx-core/pull/809))

### Known issues

- Removing a field from an application's policy doesn't revoke the application's access to it: `PUT /api/v1/applications/{applicationId}/policy` grants the fields it is sent but never revokes the others. Revoke each field with `DELETE /api/v1/schemas/{schemaId}/field-policies/{id}/allowlist/{applicationId}`. ([#775](https://github.com/openndx/openndx-core/issues/775))
- The Portal Backend doesn't validate request bodies against `cmd/pb/openapi.yaml`. Send valid input, and when approving a submission, set `status` to exactly `approved`. ([#776](https://github.com/openndx/openndx-core/issues/776))
- A member that can update its own submission can approve it, since there is no separate reviewer scope ([Submission approval](https://github.com/openndx/openndx-core/blob/v0.8.0-rc.1/cmd/pb/AUTHORIZATION.md#submission-approval)). Grant the submission write scopes only to members you trust to approve their own.

[Unreleased]: https://github.com/openndx/openndx-core/compare/v0.8.1...HEAD
[0.8.1]: https://github.com/openndx/openndx-core/compare/v0.8.0...v0.8.1
[0.8.0]: https://github.com/openndx/openndx-core/compare/v0.7.0...v0.8.0
[0.8.0-rc.2]: https://github.com/openndx/openndx-core/compare/v0.8.0-rc.1...v0.8.0-rc.2
[0.8.0-rc.1]: https://github.com/openndx/openndx-core/compare/v0.7.0...v0.8.0-rc.1
