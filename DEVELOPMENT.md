# Mercenary Foundry — Development register

## Release 1.7
Standalone public Ashfall fiction generator; 83 catalog fields, 1,229 options. No account, backend or external AI dependency. index.html contains the data catalog, pure generation helpers and browser UI. The public repository must not contain unpublished source excerpts, private source URLs or sealed cosmology.

## Design rules
- One-click generation; optional custom choices, editable fields and field/section rerolls.
- Keep proposed company facts separate from established setting lore. The default generated dossier is not canon.
- Source-listed species with uncertain local availability are manual-only. Limbrins must never be automatically introduced. Do not distribute unique or restricted faction assets.
- Current setting year 755 A.S. Dustwatch fell in 749 A.S.; ruins may be an area of activity, not a functioning city.
- Principal pantheon, Forgotten Gods and Progenitor-centered beliefs are distinct; religious affiliation does not prove divine powers or secret knowledge.
- Keep equipment references descriptive and fictional, not technical operating instructions.
- Do not generate images automatically. Image prompt requires confirmation before image generation.

## Storage and exports
The legacy localStorage key ashfall-foundry-v04 is retained. Collections are local to the browser and device, not synced. Collection JSON preserves metadata and legacy artwork; creator notes are not included in copied AI prompts. Individual text exports are readable profiles. Import merges records and retains conflicting versions. Invalid original storage blocks writes until the creator explicitly chooses recovery/replacement; export the original first. Old records may have missing fields or unknown timestamps. Opening complete records preserves them; opening incomplete records proposes missing values until saved. Approval is a local label, and changing an approved saved profile resets it to Draft.

## Verification at 1.7
- 5,000 generated profiles with accumulated reserved names: no missing fields, invalid counts/founding dates, unauthorized random species, duplicate generated names or tested ancient pantheon mismatches.
- Custom species and deity choices, post-fall ruins, prompt field completeness, malformed import rejection and metadata backup round-trip checked.
- JavaScript syntax checked. Simulated DOM/storage smoke test executed startup, randomize, save, open, unchanged approval retention, edit-to-Draft, notes retention, and collection comparison rendering path.
- These are not real-browser layout, clipboard, file download, VoiceOver or physical iPhone tests. Pages deployment is asynchronous.

## Continuing backlog
Maintain this list as new needs are found. Do not treat an item as implemented without a verified change.

| Priority | Item | Status |
| --- | --- | --- |
| P0 | Real-device Safari/iPhone and desktop browser interaction tests, clipboard, printing, import/export, touch, keyboard and screen reader | Open |
| P0 | Export/recovery tests using real older collections, storage quota and malformed backups; validate imported data without silently discarding originals | Open |
| P1 | Complete source audit of locally available species, House classifications, settlements and districts, including unresolved House catalogs | Open |
| P1 | Resolve author-facing chronology and geographic disagreements; verify historical naming, calendars and regional language details | Open |
| P1 | Review all available bestiary, working animals and named public manufacturers; distinguish rare/unique assets and proposed options | Open |
| P1 | Audit dependency relationships between all fields and warnings; preserve manual selections | Open |
| P1 | Improve narrative prose variety and optional history depth while maintaining dates and continuity | Open |
| P1 | Consolidate public lore reference, distinguish source-established from proposed labels, and document restricted information boundaries | Open |
| P2 | More distinctive company names, mottos, emblems, regional customs, and narrative hooks | Open |
| P2 | Optional shared collection or version-control workflow, with explicit privacy and permissions; no automatic sync today | Open |
| P2 | User feedback and issue reporting workflow; add automated regression harness and release checklist | Open |

## Release workflow
Fetch current index.html and blob SHA before editing. Preserve existing data keys and collection compatibility. Check syntax, generation invariants, explicit custom values, rerolls, names, prompts, metadata and import/export behavior before committing. Review public content for private source information. Verify Pages deployment separately. Record changes, unresolved decisions and test limits in the release notes.

## Release 1.8 — Section 8 species review
83 fields, 1,239 options, 30 species and variant choices. Five starter species remain automatic; source-listed additional peoples are manually selectable with availability notes. Historical settlement evidence does not establish present population percentages. No automatic Limbrins, unique lineages or species-based professional assumptions. Mixed membership can occur in small companies. Tested 5,000 generations for complete profiles, valid membership size, distinct species and starter-pool membership; custom and legacy species preserved, dossier notes verified. Further regional species evidence and creator decisions remain open. Physical browser/device checks remain outstanding.

Next priority: Section 9 — review the public Great and minor House catalog and historical status; distinguish confirmed political institutions, uncertain classifications and restricted lore.

## Release 1.9 — Section 17 equipment design references
84 fields, 1,274 options. Added 28 optional manually selected fictional military-inspired equipment, transport, protective clothing and provenance references, plus seven design styles. References describe aesthetic families only, not actual weapon models or specifications. 5,000 generator tests passed; manual selection preservation and dossier/image prompt inclusion verified. Physical browser testing remains open. Resume Section 9 House catalog review next.

## Release 1.10 — Section 9 House review
84 fields, 1,289 options, 18 named Houses. Added eight original noble Houses and two further manuscript/historical House references as manual selections. Volkov classified as independent, not a Great House or Royal. Preserved historical status of Draeven; uncertain rankings and local availability remain unresolved. House status notes included in dossiers and prompts; no secret genealogies or unique faction assets included. 5,000 generation tests passed; manual House selections preserved. House-specific naming, comprehensive territory mapping and separate dedicated House dossiers remain follow-up work. Next: Section 10 bestiary and domesticated creatures.

## Release 1.11 — Section 10 animal catalog
88 fields, 1,342 options; added 53 choices and four fields for animal variety, care, individually tamed creatures and mascots. Reviewed livestock, Jancok expedition, selected compendium bestiary and companion entries, and proposed military equine source. Kept rare and individually bonded creatures manual, with no experimental program assets or named companions assigned automatically. Added animal source notes to prompts. 5,000 generation tests passed; custom and legacy animal data and prompt completeness checked. Further bestiary coverage and regional availability remain open; no claim of exhaustive audit. Next: Section 11 manufacturers and commercial product catalogs.

## Release 1.12 — Section 11 manufacturer and commercial identity review
92 fields, 1,421 options; added 79 options and four fields for manufacturing identity, reputation, naming and commercial relationships. Reviewed Valken Motorworks, technology register, district industrial references and compendium sponsor references. Four named source-attested commercial entities retained with evidence limits, sixteen proposed civilian brands added as manual choices. Expanded documented Valken family classifications and independent workshop options. No real-world vendor or restricted equipment access is inferred. 5,000 generation tests passed; custom/legacy manufacturer selections and prompt completeness checked. Detailed public manufacturer catalogs, additional source review, real browser testing and automated unique manufacturer-name creation remain open. Next: Section 12 regional languages, customs and holidays.

## Release 1.13 — Section 12 cultural references
100 fields, 1,527 options; eight new fields and 106 options covering holidays, speech, food, beverages, remembrance, hospitality, expressions and entertainment, plus expanded existing culture categories. Reviewed House Arakawa, food ideas, Copper Kettle, soda and coffee documents. Six local Arakawan celebrations; Hearthnight remains a creator-approved local vigil available manually. Source-status notes accompany cultural selections. 5,000 generation tests passed; manual selections, legacy language and prompt completeness checked. Remaining work: comprehensive language and naming review, Iron Skillet menu verification, wider regional cultural sources, additional beverage/food catalog coverage and physical browser testing. Next: Section 13 names, mottos and emblems.

## Release 1.14 — Soundtrack player
Added a collapsible native HTML audio player with play/pause, seeking, track selector, loop, mute, stored repeat/mute preferences and a local-file fallback. Audio never autoplays. Player lives outside the changing dossier view. Existing generation scripts unchanged. First track Bodark by grim_death42, 221.232 seconds, 5,358,024 bytes, creator-authorized public hosting; original MP3 extracted and verified. Shared source expects Bodark.mp3 in repository root; binary upload is still pending because available GitHub connector lacks a supported workspace-file binary transfer. Local file selection works in simulated tests. Actual audio playback and mobile browser tests remain outstanding. No generator catalog changes.

## Release 1.15 — visual overhaul
Creator-approved dark industrial fantasy palette, brass borders, charcoal panels, skyline banner and optional lazy-loaded reference galleries in Identity, History, Membership, Equipment, Geography and About Ashfall. Ten creator-supplied images optimized as WebP (7,385,840 to 2,760,000 bytes); no generated images. Upload the ten named ashfall-*.webp files to repository root alongside index.html. Image files not yet uploaded; missing artwork degrades gracefully. All 100 fields and 1,527 options retained. 5,000 generation tests and simulated gallery, save/open, collection status, comparison and legacy soundtrack source checks passed. Real mobile rendering and audio playback remain untested; Bodark.mp3 hosting remains separately pending unless creator has uploaded it. Future: personal artwork attachments, illustrated collection and dossier exports, shared collections. Prioritize utility and presentation over adding fields.

## Release 1.16 — first hosted soundtrack track
Kogda Nado.mp3 confirmed in main repository tree (5,070,913 bytes). Configured as initial shared track with URL-encoded space and general first-track fallback. Removed unavailable Bodark from active playlist pending upload. Existing generator scripts unchanged; simulated playback controls, local fallback and shared-source restoration passed. Browser playback remains unverified.

## Release 1.17 — soundtrack removal
Removed the soundtrack interface, scripts and styles at creator request following unsuccessful playback. Preserved uploaded audio in the repository, visual overhaul, reference galleries, generator and collection logic. Remaining scripts checked for exact equality and syntax. Do not restore the soundtrack without creator approval.

## Release 1.18 — tab navigation
On tab change, close expanded detail elements and clear remembered dossier section expansion. Ignore detached detail toggle events. Retain expansion during same-tab dossier edits/rerolls. Simulated navigation, stale event, data retention and save/open tests passed; 100 fields and 1,527 choices unchanged. Real mobile test pending. Proposed future improvements: searchable categorized equipment visual references, collapsible sections, company artwork attachments, collection organization and reduced scrolling.

## Release 1.19 — equipment reference library
Merged all 87 preview reference entries and 98 additional visual vocabulary and proposed fictional design entries into the live 1.18 codebase. 185 references in 18 categories; 60 proposed fictional designs and one conventional firearm visual reference added as optional manual gear selections. References do not establish real-world models, capabilities or operational loadouts. Existing 100 fields retained; 1,588 selectable choices. Searchable categorized gear and reference panels, Collapse all across views, tab collapse retained. 5,000 randomized profiles passed completeness and manual-reference exclusion; simulated UI tests passed search, manual selection, collapse and save/open. Actual mobile browser testing remains pending.

## Release 1.20 — collection organization
Added optional single-level named folders via company metadata. Legacy records default to Unfiled. Folder creation by assigning a company; move, rename, merge and remove folders without deleting companies. Search includes folder names, filtered groups expand, named folders collapsed by default. JSON backups version 2 preserve folder metadata; older backups remain importable. Alternates inherit folder. Existing local storage key and array format retained; failed folder writes roll back. Simulated tests passed creation, grouping, search, duplication, backup/import, legacy handling, rename, failed-write rollback, removal and approved metadata preservation. 100 fields / 1,588 choices unchanged. No empty or nested folders. Physical mobile test pending.

## Release 1.21 — armor and historical visual libraries
Integrated the armor expansion directly into the current 1.20 application rather than replacing it with the legacy standalone prototype. Added 130 protective equipment visual references across 11 categories and 65 historical/cultural/craft references across 7 categories. 55 historical or proposed craft references and 130 armor references are manual selectable entries in existing fields. New reference vocabulary is non-canon; no real-world equipment capabilities, operational loadouts, or historical cultures assigned to Ashfall. 380 library entries across 36 categories, 100 fields, 1,773 selectable choices. Searchable armor categories added using existing equipment controls. 5,000 generated profiles passed completeness and exclusion of new manual references; simulated selection, search, collapse, saved folder and approval preservation passed. Physical mobile testing pending. Existing artwork mappings preserved, but repository tree at integration contained no artwork binaries; soundtrack remains disabled. Legacy standalone implementation not deployed.

## Release 1.22 — rune lore separation
Reopened Basic runes.docx (Compendium of Practical Runes, Parts II–V and IX) and Native Rune documentation.docx. Added seven optional fictional lore fields, 65 named or creator-defined choices plus seven None recorded defaults: weapon, armor, shield, personnel, company repertoire/equipment, medical and native enchantments. Selected source vocabulary, not an exhaustive transcription; no faction-exclusive systems, technical architectures, quantitative effects or automatic combat combinations. Existing practice field retained. Native properties distinguished from manufactured enchantments. Manual rune choices survive generation; warnings flag inconsistent magic settings. Older records receive None recorded without rerolling existing complete profiles. 5,000 generation tests and manual selection, migration, metadata and warning checks passed; 107 fields, 1,845 choices. Actual mobile UI remains untested.

## Release 1.23 — proposed crown accounting
Source anchor: 11 — Technology, Infrastructure & Economy, T02 (Ashmere Year 740 respectable annual civilian earnings 2,100 crowns; 13 calendar months). Not a universal Year 755 price schedule; coin/crown equivalence remains unresolved. Proposed opening estimate: (100 + 200 per member) × wealth multiplier × bounded combined percentage adjustments for averaged founding origins and backgrounds, sponsor, hardship and age. Manual editable opening balance and optional ledger; 38 proposed ordinary civilian goods/services prices. No specific weapon/armor procurement prices or automated combat procurement. General income/expense recording and undo; reject negative balances and unsafe integer amounts. Finance stays inside saved company data and JSON backups; dossier summarizes it. Existing assets not billed automatically; rerolls retain established ledger. No automatic ledger assignment to legacy profiles. 5,000 generated profiles and accounting, import, UI, save/open and reroll tests passed. Physical mobile test pending. Existing approval-status rules apply when saving changed company data.

## Release 1.24 — concise weapon descriptions
Added 253 unique description keys, covering all 147 selectable weapon/shield entries and 221 distinct weapon-related library names (240 occurrences across categories). Descriptions are concise historical-style, appearance or proposed fictional design notes, not operating instructions, performance comparisons or technical specifications. Library and gear searches include description text. Optional Show weapon descriptions checkbox in gear editors, accessible descriptions on existing chips and selected-weapon descriptions in dossier UI. No new generator choices, data schema or finance changes. Syntax, 5,000 random profile checks and simulated description toggle, search, selection, dossier and save/open tests passed. Historical notes not individually externally verified; physical mobile test pending.

## Release 1.25 — armor descriptions
Added concise appearance and historical-style descriptions for all 161 selectable armor entries, including all 130 expanded armor reference entries. Armor search includes description text; optional Show armor descriptions checkbox, accessible labels, reference library descriptions and selected armor dossier UI. No new generator choices or schema changes; no protection ratings, equipment optimization, or verified performance claims. Syntax, full description coverage, 5,000 generation tests, simulated toggle, search, reference display, selection and save/open passed. Historical descriptions are introductory and not individually externally verified. Physical mobile testing pending.

## Release 1.26 — management simulator foundation
Approved development direction documented in MANAGEMENT_ARCHITECTURE.md. Added opt-in Management tab and collection action, independent schema-versioned simulation state, date core (13 × 35), manual calendar progression, dated journal, revision validation, saved treasury display and unassessed stats. No automatic effects, combat systems or cloud synchronization. Management writes preserve profile, ledger and canon status. Collection backup version 3 includes simulation; alternate dossier copies start without simulation. Save failure rolls back in-memory changes. 5,000 generator profiles and simulated state, rollover, persistence, migration, stale revision, rollback and UI tests passed. 107 fields / 1,845 choices retained. Physical mobile and concurrent-browser testing outstanding; no backend or provider selected. Default simulation date is proposed.
