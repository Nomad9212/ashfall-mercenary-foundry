# Ashfall Foundry — Management architecture

Status: approved development direction; implementation foundation v1.26. All simulated company events, dates, characters, costs and relationships are proposals, not automatic canon.

## Boundaries

Retain the existing standalone generator, its 107 fields / 1,845 choices, saved collection, optional artwork, rune references and crowns ledger. Management is opt-in on a saved company. The original profile stays the source of founding facts and creator-approved lore. No live combat simulation, operational planning, procurement optimization, real-world tactical specifications, faction-exclusive equipment or classified lore. Contract outcomes remain abstract narrative and administrative records. No new images or media are required.

## Implemented data contract

The existing localStorage key ashfall-foundry-v04 still stores a JSON array of company entries. Entries have an id, data, meta, art and artPrefs, with optional simulation. Version 3 collection exports include the additional field and remain readable through the existing merge importer. Existing entries are not migrated to active simulations automatically.

simulation (schemaVersion: 1) contains a nonnegative revision, date {year,month,day}, stats {morale,reputation,cohesion,facility,satisfaction} (null or integer 0–100), and journal [{sequence,type,date,text}]. The journal starts at sequence 0, increases monotonically, and its latest date matches the current simulation date. Each accepted command increments the revision and appends exactly one journal record. Initial types: campaign.started, calendar.advanced, chronicle.note. Dates have 13 months of 35 days and advance only through explicit commands. The default 755/1/1 is a proposed starting point, editable on initialization; dates after 755 are hypothetical simulation dates. No charges or consequences automatically follow calendar advancement at this phase.

Pure functions: validSimDate, simDayIndex, advanceSimDate, newSimulation, validSimulation, transitionSimulation. Persistence boundary: commitSimulation(companyId, expectedRevision, next). It validates state, checks revision, persists the updated collection, and restores prior in-memory state on failure. Revision checks currently protect a single loaded application state, not simultaneous browser sessions. Unrecognized or invalid simulation records are preserved, exposed as read-only, and exported rather than silently reset. Alternate dossier copies start without a management record; importing a conflicting entry ID creates an alternate independent company under existing import semantics.

## Single sources of truth

- Profile: generated/creator-edited data, including founding year and declared company headcount.
- Finance: data.finance, existing crown ledger. Management reads saved balance; do not introduce a second balance.
- Management: simulation, dated proposed developments and later module-owned records.
- Canon: existing meta.status applies to dossier; journal developments are separate proposed lore.
- Identity: company entry id. No names-as-keys. Cross-company relationships need stable references and import conflict remapping before implementation.

## Proposed future module contracts (not implemented)

Add modules through explicit schema migrations. Keep state transitions deterministic, validated, and atomic across affected records. Each command should identify its company, expected revision, simulation date, input and result. No silent random state changes during display or reload. If an event offers choices, store the event ID and resolved choice to prevent duplicate resolution. Preserve source and proposal labels. Finance-affecting commands must validate the existing ledger, commit changes together and reject invalid balances. Future effective dates and recurring obligations must be tracked explicitly, with previews and consent before posting. Do not silently alter an approved dossier as a side effect of simulation.

| Phase | Module | Acceptance gate |
|---|---|---|
| 1 | Foundation / headquarters shell | Versioned optional state, calendar and chronicle, compatibility, safe save failure. Implemented in v1.26. |
| 2 | Statistics and event/consequence engine | Proposed baseline or creator-set values; bounded stats; non-combat events with clear choices and recorded consequences; replay protection. |
| 3 | Named personnel | Stable person IDs, names, civilian/professional backgrounds, roles, administrative records, joins/leaves, count reconciliation without automatic edits to approved dossier. |
| 4 | Economy | Existing ledger integration, ordinary expenses, recurring obligations, due-date preview, explicit postings and rollback. |
| 5 | Inventory and headquarters development | Ordinary assets, condition, provenance, facilities and maintenance records; no automated combat-equipment loadouts or acquisition. |
| 6 | Relationships and abstract contracts | Stable linked companies, commercial/social relationships, fictional narrative contracts, administrative milestones and creator-entered abstract outcomes. |
| 7 | Calendar and chronicle integration | Due events and obligations, dated notes, consistent processing of time advances, no retroactive duplicate charges. |
| 8 | Shared world | Private authenticated service, per-world membership and permissions, explicit consent, revision conflicts, backups, access control, migration and deletion procedures. No service chosen or connected yet. |

The first phase does not pretend that the later modules exist. Unassessed statistics remain null. No automatic time progression or background tasks.

## Shared world design (proposed)

GitHub Pages is static hosting; do not store private creator data, credentials or company databases in public repository commits. Future adapter interface: list/read company and world records, conditional write with expected revision, export/import, authorization and conflict resolution. Start with local adapter semantics; when a service is approved, enforce access control on the server, not merely in UI. Shared world relationships need scoped stable IDs, ownership and deterministic remapping when importing alternatives. No silent overwrite or automatic merge of conflicting histories. Select a provider and budget only after creator approval. Existing local workflow should remain available offline.

## Verification

v1.26 tests: 5,000 generated profiles; no automatic simulation; month/year rollover; valid dates and journal sequencing; immutable transitions; stale-command rejection; unsupported-schema detection; JSON round trip; alternate copy without simulation; simulated UI initialization, day advancement, note creation, dossier/ledger/metadata preservation, failed-write rollback, revision conflict, reroll/save/open persistence. Actual iPhone browser testing is still needed. Simultaneous tabs/devices are not synchronized; use one active editing session and export regular backups. Management dates and journal are optional and non-canon.
