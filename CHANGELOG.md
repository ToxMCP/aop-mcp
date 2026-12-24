# Changelog

## [Unreleased]

## v0.10.2 — 2026-12-24

- Require certifi 2026.10.19 and opentelemetry-api 1.45.2 or newer in the package metadata, excluding versions with published advisories. Refresh both in the main and legacy client locks, and filelock in the audit toolchain.
- Illustrate an AOP 529 assay review in the README.
- No tool, schema or scientific contract changes.

## v0.10.1 — 2026-10-08

- Return the existing `sparse_evidence` confidence assessment for pathways with no KERs when optional supplemental signals are absent, instead of raising `KeyError`. Unassessed dimensions and limitations remain explicit; no evidence ratings are invented.
- Advertise only enabled MCP capabilities to legacy clients, matching the already merged discovery correction.
- Preserve all 42 tool contracts, source attribution, scientific schemas and legacy/modern transports.

## v0.10.0 — 2026-10-02

- Add the stable MCP SDK 2.2.0 protocol (2026-07-28) over the existing HTTP endpoint, retaining the released custom legacy handler and its aliases.
- Add optional `aop-mcp-stdio` with legacy and modern protocol negotiation.
- Retain the 42 scientific tool contracts, source attribution, scopes, explicit confirmations, draft state, output validation and tool-call audits. SDK2 tool-policy extensions use `org.toxmcp/toolPolicy` metadata.
- Add an explicit SDK2 HTTP Host allowlist and bound actual request bodies before either protocol parser, including streamed bodies.
- Add real SDK1/SDK2 client checks over both transports and installed-wheel CI. See [migration notes](docs/mcp-sdk2-migration.md).
- Retrieve independent key-event annotations separately, avoiding the large Cartesian result that stalled live confidence assessments involving KE 177. Preserve the response schema, annotation normalization, and AOP-title/reference pairings.


## v0.9.2 - 2026-10-01

### Fixed

- Parse development origins and accept only exact HTTP loopback hosts, rejecting hostname suffixes, credentials, and malformed origins.
- Preserve the documented `src.*` namespace in standalone wheels and bundle response schemas, SPARQL templates, and offline fixture data. Replay manifests now read the same installed schema resources as tool validation.

### Added

- A committed `uv.lock`, locked CI environments, and a clean installed-wheel MCP smoke on Python 3.11/3.12.
- Weekly and pull-request complete locked runtime, development and security-tool dependency auditing and Bandit SAST; governance CI uses supported Node 22.

## v0.9.1 - 2026-07-22

### Added

- Machine-readable trust evaluation Q/A pack for auditability, verifiability, Registry handoff trust, replay reproducibility, scientific value, and regulatory-boundary checks.
- Tighter MCP tool annotations for write-scope enforcement, live/open-world draft review helpers, and read-only export hints.
- Source descriptors on every registered tool for AOP-Wiki, AOP-DB, CompTox, local drafts, Registry handoffs, and audit records.
- Visible `Sources:` lines and matching `_meta.sources` on every successful tool result without changing scientific `structuredContent` schemas.
- MCP initialization guidance requiring assistants to preserve source labels and distinguish MCP evidence from separate web-search content.
- A post-install AOP search demo and safer local-only server examples.

## v0.9.0 - 2026-05-05

### Added

- Registry handoff review and draft-attachment tools for imported `aop_context` support bundles.
- External Registry support summaries in draft review bundles, saved artifacts, and replay packages.
- Central MCP tool-call audit records with schema validation, policy status, scopes, request/response hashes, and output-schema hashes.
- Optional durable MCP tool-call audit JSONL logging through `AOP_MCP_AUDIT_LOG_PATH`.
- `verify_tool_call_audit_log` for durable JSONL hash-chain verification.
- `list_tool_call_audit_records` for recent process-local MCP audit inspection.
- `export_tool_call_audit_log_evidence` for bounded, chain-verified durable audit evidence export with verified-prefix behavior on tamper.
- `export_draft_replay_package` runtime manifests with server/runtime/config posture, schema-root hash, selected response-schema hashes, tool-catalog hash, and best-effort git commit.
- Trust and auditability documentation plus stable read-only trust evaluation scenarios.

### Notes

- The v0.9.0 trust surface is intended for research-grade auditability, reproducibility, and scientific review support.
- Regulatory-grade controls such as immutable external retention, independent timestamping, validated e-signature workflows, formal RBAC approval gates, and deployment-specific retention policy remain out of scope.

## v0.8.2 - 2026-04-16

### Added

- Hardened SPARQL query construction with safe template rendering.
- Per-endpoint circuit-breaker resilience for upstream SPARQL calls.
- Strengthened draft graph audit-chain checks and electronic-signature metadata.
- Ontology drift protection scaffold with configurable CURIE resolution and ontology migration helpers.

## v0.8.1

### Added

- Expanded scientific review surface for assay ranking, KE assay search, KER citation concordance, taxonomic applicability inference, draft topology validation, directional concordance checks, and supplemental assay-cutoff ordering review.
- Draft review workflow covering bundle review, evidence-gap review, artifact export/save/list, and Linear-ready document planning.
- Orphan stressor discovery across one AOP, multiple AOPs, and phenotype or mechanism queries.
