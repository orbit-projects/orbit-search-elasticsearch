# Orbit Elasticsearch: development

The package declares Python `>=3.11,<3.15` support. CI configuration and actual hosted results are
the evidence for which interpreter versions were exercised; a version range in the manifest alone
is not a test result.

## Local checks

Install the adapter, capability, development tools, and official async client in the Orbit workspace:

```bash
python -m pip install -e ../orbit-search
python -m pip install -e '.[dev,elasticsearch]'
pytest
ruff check src tests
ruff format --check src tests
mypy
python -m pip install --upgrade 'setuptools>=84.1.0'
python -m pip_audit --skip-editable --progress-spinner off
```

The regular tests use a fake async client and do not need Elasticsearch. The live test is skipped
unless `ORBIT_ELASTICSEARCH_URL` is set. Use a disposable local service for it; remote access needs
the explicit `ORBIT_ELASTICSEARCH_ALLOW_REMOTE_TESTS=1` opt-in. The test creates and deletes one
randomly named index. Review environment values before running it and use credentials with access
limited to that disposable test cluster.

The current local quality matrix passes on CPython 3.11, 3.12, 3.13, and 3.14: 7 fake-client tests
pass on each interpreter, and the opt-in live Elasticsearch test is skipped when no endpoint is
configured. Ruff lint and format checks, strict mypy, and wheel/sdist builds also pass for each
version. These are local checks, not hosted CI evidence.

## Contribution guidance

Add tests for query translation, provider response validation, exception normalization, request
timeouts, cancellation, PIT cleanup, and lifecycle changes. Keep fake-client tests deterministic;
add live checks only for behavior that the SDK or a server version must confirm. When behavior
changes, update the package README and the specific architecture, operations, or security guide that
describes it. Report client/server versions for live checks and keep deployment validation distinct
from local unit-test results.

## Release readiness

Before publication, align the alpha version and supported Python 3.11–3.14 range in
`pyproject.toml`, `CHANGELOG.md`, and release notes. Inspect the wheel and source distribution for
the adapter, optional Elasticsearch extra, license, typing marker, and dependency metadata. Verify
the official async client and Elasticsearch server version range against the vendor's current
compatibility policy and record the versions actually exercised.

Review query translation and pagination against the README. Confirm portable text/exact filters
map to parameterized Query DSL; page size remains bounded at 100; PIT plus `search_after` preserves
the documented snapshot behavior; and signed opaque cursors reject invalid or mismatched secrets.
Keep PIT expiration, shared high-entropy cursor secret requirements, one-minute PIT lifetime, and
the no-retry policy visible to operators. Verify partial or timed-out results are rejected,
cancellation propagates, vendor failures are sanitized, and client shutdown drains active searches
and closes owned resources. Do not claim index provisioning, ingestion, mapping management, or
application retry behavior.

Review TLS and privilege guidance: SDK TLS verification stays enabled, there are no default
credentials, and all credentials, CA roots, and cursor secrets come from protected configuration.
Treat cursors as sensitive because they contain snapshot identifiers, and do not log them.

Separate fake-client and hosted CI evidence from disposable Elasticsearch integration checks. A
live check should identify client/server versions, TLS/auth configuration, index mappings, filters,
partial/timeout behavior, pagination and shared-secret configuration, PIT cleanup, and client
shutdown exercised. Remote live checks require the explicit opt-in and must not use shared or
production indexes. One local server/client combination does not establish compatibility across
the supported matrix or production topology; state those gaps in release notes.
