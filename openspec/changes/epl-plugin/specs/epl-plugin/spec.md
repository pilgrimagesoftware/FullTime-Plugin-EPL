## ADDED Requirements

### Requirement: Implements the Data-Provider Interface
This plugin SHALL implement `fulltime-plugin-api`'s data-provider WIT interface: list
competitions, fetch fixtures, fetch results, fetch standings, and fetch metadata, for the
EPL.

#### Scenario: Host calls fetch-fixtures
- **WHEN** the host invokes `fetch-fixtures` on this plugin for a given EPL season and
  matchday
- **THEN** the plugin returns fixture data conforming to the canonical `league-data-schema`

### Requirement: Requests Go Through the Host Fetch Capability
This plugin SHALL NOT open any direct network connection; all upstream EPL data calls
SHALL go through the host-provided `fetch` capability.

#### Scenario: Plugin fetches EPL data
- **WHEN** this plugin needs data from the selected upstream source
- **THEN** it issues the request via the host's `fetch` import rather than any direct
  socket or HTTP client call

### Requirement: Canonical Schema Mapping
This plugin SHALL map every upstream response type it consumes to `fulltime-plugin-api`'s
canonical schema before returning data to the host.

#### Scenario: League table is mapped to canonical standings
- **WHEN** this plugin fetches an EPL table via the selected upstream source's response
  types
- **THEN** the returned standings conform to the canonical schema as a single ranked table

#### Scenario: Upstream data cannot be mapped
- **WHEN** the upstream source returns a response this plugin cannot map to the canonical
  schema
- **THEN** the plugin returns the `schema-mapping-failure` error variant rather than
  partial or malformed schema data

### Requirement: Manifest Declares the Upstream Source as the Sole Network Capability
This plugin's manifest SHALL declare exactly the selected upstream EPL data source's host
as its required network capability, and no other host.

#### Scenario: Host loads this plugin
- **WHEN** the host parses this plugin's manifest
- **THEN** the declared network hosts list contains only the selected upstream source's
  host

### Requirement: Output Validated Against the Canonical Schema
This plugin's output SHALL be validated against the canonical schema before the plugin is
considered ready for the host to load, using a side-by-side diff against a prior direct
integration if one exists, or fixture-based and manual spot-check validation if it does
not.

#### Scenario: No prior direct integration exists
- **WHEN** no prior direct EPL integration exists in this codebase to diff against
- **THEN** this plugin's output is validated against recorded fixture data and manual
  spot checks against the upstream source's own published data instead
