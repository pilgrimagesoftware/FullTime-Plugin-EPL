## Context

Unlike the Bundesliga reference plugin, which wraps the existing `openligadb` crate
(`Libs/openligadb/rust`), there is no existing FullTime library implementing HTTP calls
against an EPL data source. This plugin's design therefore starts one step earlier than
Bundesliga's — before transport and mapping can be designed, an upstream source must be
selected. Once resolved, the plugin follows the same shape as the Bundesliga reference
plugin: a WASM component that calls its upstream API through the host-provided `fetch`
capability (plugins have no direct network access, per the umbrella design) and maps
upstream response types to `fulltime-plugin-api`'s canonical schema.

## Goals / Non-Goals

**Goals:**
- Extend `fulltime-plugin-api`'s WIT interface and canonical schema to a third data source
  beyond the reference case, confirming the contract generalizes.
- Reuse an existing upstream client/parsing library if one is selected, rather than writing
  a bespoke HTTP client from scratch inside the plugin, consistent with the Bundesliga
  pattern.
- Produce output that is verifiably correct against the canonical schema for EPL fixtures,
  results, standings, and team/competition metadata.

**Non-Goals:**
- Naming or committing to a specific upstream provider in this document — that selection is
  an open question to resolve separately (see Open Questions).
- Implementing the plugin host runtime or the app cutover — those live in `Apps/rust`'s
  `plugin-host-runtime` change.
- Supporting any competition other than the EPL.

## Decisions

**Requests are routed through the host's `fetch` capability; no direct network access from
the plugin.**
Rationale: matches the umbrella design's capability model and the Bundesliga reference
plugin's pattern — plugins run inside a WASM sandbox with no socket access, so all upstream
calls must go through the host import.

**Schema mapping (upstream types → canonical schema) lives entirely in this plugin.**
Rationale: consistent with the Bundesliga reference plugin's decision — the canonical
schema is owned by the host, not by any single source, so mapping logic stays local to the
plugin that needs it rather than leaking into a shared library.

**Manifest declares exactly one upstream network host.**
Rationale: matches the principle of least privilege from the umbrella design's capability
model.

**Unmappable upstream data returns `schema-mapping-failure` rather than partial data.**
Rationale: matches the Bundesliga precedent — silently returning partial standings or
results risks misrepresenting the table.

## Risks / Trade-offs

- [No upstream data source is currently selected for the EPL] → Resolve source selection
  before Task 1 begins (see Open Questions); treat this as a real risk to the change's
  feasibility, not a formality to skip past.
- [No prior direct EPL integration exists in this codebase to diff against, unlike
  Bundesliga's `openligadb` baseline] → Validate against recorded fixture data and manual
  spot checks against the upstream source's own published data instead of a side-by-side
  diff.
- [WASM component tooling for Rust is still maturing] → Follow the pinned
  `wit-bindgen`/`wasmtime` toolchain versions documented in `fulltime-plugin-api`, don't pin
  independently here.
- [Transport and mapping code is new, not reused from a tested existing crate] → Add
  integration tests in this repo using recorded/fixture HTTP responses rather than live
  calls.

## Migration Plan

Not applicable — this is a new plugin with no prior version and no existing direct EPL
integration in this codebase. It becomes load-bearing only once `Apps/rust`'s
`plugin-host-runtime` change cuts the app over to it, coordinated separately.

## Open Questions

- **Which upstream data source will this plugin wrap?** Unresolved. No specific provider is
  assumed or named here; selection must weigh coverage, historical depth, update
  timeliness, and licensing, and must be resolved before Task 1 begins.
- Once a source is selected: should this plugin vendor a pinned client crate version (if one
  exists) or track its latest release? Deferred until the source question above is
  resolved.
