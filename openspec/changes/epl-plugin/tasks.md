## 1. Data Source Selection

- [ ] 1.1 Evaluate candidate upstream EPL data sources for coverage, historical depth,
  update timeliness, and licensing; select one (see `design.md` Open Questions)
- [ ] 1.2 If no existing crate wraps the selected source, scope a minimal client for it
  (either as a new `Libs/` crate or inline in this plugin, per the source's complexity)

## 2. Crate Setup

- [ ] 2.1 Scaffold the WASM component crate (Cargo.toml targeting `wasm32-wasip2` or the
  Component Model target used by `fulltime-plugin-api`, license, CI)
- [ ] 2.2 Add dependencies on the selected EPL data source (TBD, see `design.md`) and
  `fulltime-plugin-api`

## 3. Transport Shim

- [ ] 3.1 Implement request construction against the selected upstream source
- [ ] 3.2 Route requests through the host `fetch` capability instead of a direct HTTP
  client
- [ ] 3.3 Implement response deserialization for the selected source's types
- [ ] 3.4 Add integration tests for the shim using recorded/fixture HTTP responses (no live
  calls in tests)

## 4. Schema Mapping

- [ ] 4.1 Implement mapping from the upstream source's league/team types to canonical
  competition/team types
- [ ] 4.2 Implement mapping from the upstream source's match types to canonical
  fixture/result types
- [ ] 4.3 Implement mapping from the upstream source's table types to canonical standings
- [ ] 4.4 Return `schema-mapping-failure` for any upstream shape that can't be represented
  in the canonical schema, rather than partial data

## 5. Plugin Interface Implementation

- [ ] 5.1 Implement the data-provider WIT interface (list-competitions, fetch-fixtures,
  fetch-results, fetch-standings, fetch-metadata) against the shim and mapping layers
- [ ] 5.2 Write the plugin manifest declaring the selected upstream source's host as the
  sole network capability and the targeted schema/interface versions

## 6. Validation

- [ ] 6.1 If a prior direct EPL integration exists in this codebase, run this plugin's
  path and the direct call side by side for a sample of seasons/matchdays, diffing output
  against the canonical schema; otherwise validate against recorded fixture data and manual
  spot checks against the upstream source's own published data
- [ ] 6.2 Document any fields the canonical schema doesn't carry that the upstream source
  provides, and confirm with the `fulltime-plugin-api` change owner whether the schema
  needs to account for them
