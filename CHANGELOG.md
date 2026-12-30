# Changelog

Notable changes to `orbit-search-elasticsearch` are recorded here. Entries describe this adapter;
the provider-neutral query contract is maintained by `orbit-search`.

## Unreleased

- Remove workspace-specific install paths from the README and development guide.
- Normalize non-finite provider timing metadata into a safe search error.
- Remove local test and build results from public documentation; hosted CI and live-service checks
  are reported separately.
- Initial release notes for the Elasticsearch adapter, including bounded PIT and `search_after`
  pagination, signed cursors, sanitized provider errors, and explicit client lifecycle behavior.
- The adapter translates the supported `orbit-search` query contract to Elasticsearch Query DSL.
  Index provisioning, document ingestion, mappings, and automatic retries remain outside its scope.
