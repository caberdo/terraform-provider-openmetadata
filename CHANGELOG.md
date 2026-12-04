# Changelog

All notable changes to this project are documented here. The format is based on
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and this project
adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## Unreleased

## [0.3.0] - 2026-12-04

IMPROVEMENTS:
- The acceptance window in `.github/openmetadata-versions.txt` now tracks the current stable
  releases — `1.13.6`, `1.13.7`, `2.0.10`, `2.1.0` and `2.1.1` — and `make testacc-matrix` runs
  the same matrix locally that CI runs. `make testacc-docker` still runs one version, the newest by
  default, and accepts `OPENMETADATA_VERSION` to select another.

BUG FIXES:
- `openmetadata_ingestion_pipeline` and the matching data source now work against OpenMetadata 2.0,
  which returns `pipelineStatuses` as an array. The provider ignores that field when decoding a
  pipeline, so create, read, update, import and lookups all succeed on 1.13 and 2.0.

CHORES:
- The CI, release and coverage tooling moves to `caberdo/terraform-provider-kit` at `v0.17.0`. Its
  weekly maintenance check no longer asks the supported-versions matrix for stable releases below
  the declared support floor, so a young support window no longer produces a version-matrix issue
  that cannot be fixed without testing releases the provider does not support.

## [0.2.0] - 2026-11-17

CHORES:
- **The project moves from MPL-2.0 to the MIT License.** `LICENSE` now holds the MIT text;
  `NOTICE` records the upstream works the project derives from, including the scaffolding lineage,
  and which third-party material the MIT licence does not cover; `README.md` states MIT. Releases
  published up to 2026-11-16 stay available under MPL-2.0; this applies from the next release
  onward. `main.go` was rewritten against the public `providerserver` API, so no MPL-2.0 source
  remains in the entry point. The build/release configuration that follows HashiCorp's scaffolding
  is called out in `NOTICE`. No provider behaviour, schema or state changes.
- The CI, release and coverage tooling now comes from `caberdo/terraform-provider-kit` at
  `v0.16.0`. The released version is the last git tag rather than a `VERSION` file, every pull
  request that changes code, workflows, docs or examples adds a fragment under `changelog.d/`, and
  the README install constraint and changelog headings were repaired where they disagreed. The
  scripts named in the 0.1.0 entry below (`scripts/coverage-*.sh`, `scripts/merge-coverage.sh`,
  `scripts/validate-examples.sh`, `scripts/check-branch-protection.sh`,
  `scripts/setup-branch-protection.sh`) and `.github/workflows/create-release-tag.yml` were replaced
  by the kit's reusable workflows; that entry is left as released.
- The repository now runs a **weekly maintenance pipeline**: it reports which upstream release the
  supported-versions matrix does not cover, runs the acceptance suite against that release as a canary so a
  version bump can be judged as a matrix edit or a code change, and reports when the repository is behind
  the shared CI kit or pins two different kit versions. Findings appear as one issue per category and
  close themselves when resolved; nothing is bumped automatically.

## [0.1.0] - 2026-10-28

### Added

- Module, provider configuration and the `openmetadata_glossary` resource and
  data source, the reference slice for every other entity.
- Wave 1 taxonomy and governance: `classification`, `tag`, `glossary_term`,
  `domain`, `data_product` and `metric` resources and data sources.
- Wave 2 database stack: `database_service`, `database`, `database_schema`,
  `table`, `stored_procedure` and `query` resources and data sources, including
  nested fully-qualified-name handling from service down to columns.
- `openmetadata_query` uses the REST `DELETE /api/v1/queries/{id}` endpoint via
  the raw delete helper because the SDK exposes no `Delete`; destroy is a soft
  delete on the server.
- Wave 3 BI stack: `chart`, `dashboard`, `dashboard_data_model` and
  `dashboard_service` resources and data sources, including dashboard/chart
  relationships, data model columns and JSON connector configuration.
- Wave 4 pipelines and messaging: `pipeline_service`, `pipeline`,
  `messaging_service` and `topic` resources and data sources, including pipeline
  tasks and topic message schemas, retention and cleanup policies.
- Wave 5 platform services: `storage_service`, `container`,
  `ml_model_service`, `ml_model`, `search_service`, `search_index`,
  `metadata_service` and `security_service` resources and data sources,
  including container parent resolution and search index field management.
- Wave 6 drives and documents: `drive_service`, `directory`, `file`,
  `spreadsheet`, `worksheet` and `document` resources and data sources,
  including directory/file parent resolution and worksheet spreadsheet
  derivation.
- Wave 7 API assets: `api_service`, `api_collection` and `api_endpoint`
  resources and data sources, including collection/endpoint fully-qualified-name
  derivation and sensitive JSON connector configuration.
- Wave 8 data quality and operations: `test_definition`, `test_case`,
  `test_suite`, `data_contract`, `ingestion_pipeline`, `event_subscription`,
  `notification_template` and `workflow_definition` resources and data sources,
  including table and service UUID references for test cases and ingestion
  pipelines, and the default `noOp` workflow trigger.
- Wave 9 access and organisation: `user`, `team`, `policy`, `role`, `bot` and
  `persona` resources and data sources, including bot-user JWT provisioning,
  team hierarchy and default roles, policy rules, and the reference
  relationships between users, teams, roles, policies and personas. Reference
  collections are sets because OpenMetadata returns them sorted.
- `openmetadata_persona` uses the REST `DELETE /api/v1/personas/{id}` endpoint
  via the raw delete helper because the SDK exposes no `Delete`; destroy is a
  hard delete on the server.
- `openmetadata_event_subscription` uses the REST
  `DELETE /api/v1/events/subscriptions/{id}` endpoint with `hardDelete` and
  `recursive` because the SDK exposes no `Delete`; destroy is a hard delete on
  the server.
- `openmetadata_document` uses the REST `DELETE /api/v1/docStore/{id}` endpoint
  via the raw delete helper because the SDK exposes no `Delete`; destroy is a
  hard delete on the server. Its `data` attribute is canonicalized JSON so
  `jsonencode()` configuration does not drift.
- A narrow raw `DELETE` helper in `internal/client` for domains and data
  products. The Go SDK exposes no `Delete` for those services even though the
  REST API supports a permanent delete.
- Build tooling: `GNUmakefile`, `.golangci.yml` and generated documentation from
  `examples/` and `templates/`.
- CI: lint, race-enabled unit tests, cross-platform build, generated-doc drift,
  example validation and the acceptance suite in Docker Compose.
- Acceptance stack: postgres, Elasticsearch, one-shot migration and the
  OpenMetadata server, pinned by `.github/openmetadata-versions.txt`.
- Release pipeline: GPG-signed GoReleaser archives for linux, darwin and windows
  on amd64 and arm64, registry manifest, build provenance and SBOM.
- Community files: README, AGENTS, CONTRIBUTING, SECURITY, CODE_OF_CONDUCT,
  ARCHITECTURE, LICENSE, NOTICE, dependabot, CODEOWNERS and pull-request/issue
  templates.
- Coverage tooling ported from the trino provider: `scripts/coverage-summary.sh`,
  `scripts/merge-coverage.sh`, `scripts/coverage-gate.sh` and
  `scripts/coverage-readme.sh`, with the module baseline and per-package floors
  in `.github/coverage-baseline.txt` and `.github/coverage-floors.txt`. The unit
  gate runs in the `Test` job, the acceptance container writes
  `coverage-acceptance.out` for the combined report, and the README badge is
  checked against the baseline.

### Fixed

- Username/password login now Base64-encodes the password, as the OpenMetadata
  login endpoint requires.
- `openmetadata_glossary.mutually_exclusive` forces replacement instead of a
  patch: OpenMetadata keeps the value set at creation, so an in-place update
  produced an inconsistent result.

[0.1.0]: https://github.com/caberdo/terraform-provider-openmetadata/releases/tag/v0.1.0
