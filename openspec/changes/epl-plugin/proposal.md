## Why

The plugin architecture (umbrella change `FullTime#1`,
`openspec/changes/league-data-plugin-system`) defines a `fulltime-plugin-api` contract
that is validated by a single reference implementation (Bundesliga, wrapping
`Libs/openligadb`). The EPL plugin extends coverage to the English Premier League: it
exercises the same contract against a different upstream data source and confirms the API
generalizes beyond the reference case.

## What Changes

- Scaffold this repo as a WASM component crate implementing `fulltime-plugin-api`'s
  data-provider WIT interface.
- Select and integrate an upstream data source for the EPL (leagues, seasons, matches,
  tables); no existing `Libs/` crate provides this today, so this includes evaluating and
  choosing a provider before implementation begins (see `design.md`).
- Implement mapping from the selected upstream's response types to `fulltime-plugin-api`'s
  canonical schema (competitions, teams, fixtures, results, standings).
- Write the plugin manifest declaring the selected upstream's API host as the sole network
  capability, and the schema/interface versions this plugin targets.
- Validate plugin output against the canonical schema, following the same verification
  approach the Bundesliga reference plugin established.

## Capabilities

### New Capabilities

- `epl-plugin`: a `fulltime-plugin-api`-conformant WASM component supplying EPL fixtures,
  results, standings, and team/competition metadata.

### Modified Capabilities

- (none — new repo, no existing specs predate this change)

## Impact

- **This repo (`FullTime-Plugin-EPL`)**: net-new. Builds to a WASM component bundled with
  `FullTime.rs` as a first-party plugin.
- **Upstream EPL data source**: unresolved dependency. Unlike the Bundesliga reference
  plugin, no existing `Libs/` crate wraps an EPL data provider; the provider choice and any
  resulting crate work must be settled (see `design.md` Open Questions) before Task 1
  begins.
- Depends on `fulltime-plugin-api`'s `define-league-data-contract` change for the WIT
  interface, canonical schema, and manifest format this plugin implements against.
- Depends on `Apps/rust`'s `plugin-host-runtime` change existing (or at least its manifest
  format/loading contract being stable) for this plugin to actually be loaded and run
  end-to-end; this change can be built and unit-tested independently in the meantime.
- Out of scope: cutting `fulltime-core` over to load this plugin — that cutover is tracked
  in `Apps/rust`'s `plugin-host-runtime` change, coordinated once both sides are ready.
