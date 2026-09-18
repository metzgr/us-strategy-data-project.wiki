# U.S. Strategy Data Model — Technical Reference

## 1. What the model supports today

The U.S. Strategy Data Model represents public strategy evidence and the structured records derived from it. USA Goals uses those records to help teams understand commitments, progress, relationships, and possible resources for execution.

The strongest existing foundation is **documents → goals → objectives**, with supporting plan elements, measures, stakeholder relationships, and source evidence. Separate pipelines add press-release findings and reviewed Connections to other plans, Federal AI inventory records, and congressional budget justifications (CBJs).

| Product building block | Current representation | Main limitation |
|---|---|---|
| Strategic intent | Documents, goals, objectives, other plan elements, and stakeholder roles | Cross-version identity and historical continuity need further work. |
| Reported performance | Indicator definitions, measurement instances, and report facts awaiting linkage | The local snapshot has no report facts or performance-report documents; a schema exists, but an operational cross-document performance series is not demonstrated here. |
| More timely progress | Press releases, interpreted matches, evidence snippets, and curated Wins | Announcements are source-reported developments. They do not independently establish objective achievement. Existing matches also have integrity and identity debt. |
| Resources for execution | Federal AI use cases and CBJ source records, connected to strategic objectives | Resource relevance is partly represented; confirmed availability, access conditions, actual reuse, and a general contract-vehicle model are not. |

**Product use and mission contribution are a separate data need.** Agency performance indicators describe government commitments and reported results. They do not measure whether USA Goals helped a user or team. Section 7 describes that gap.

## 2. What counts as the current schema

There are three distinct references:

| Reference | What it establishes |
|---|---|
| [SQLAlchemy declarations](../backend/database.py) | The application's intended tables, fields, relationships, and constraints. There are 48 ORM tables. |
| [Versioned migrations](../backend/schema_migrations/versions/) | Frozen schema revisions and their supported migration path. The reviewed head is `20260813_03`. |
| Local `apex.db` | The physical database inspected for this document. It has 52 application tables and no `alembic_version` ledger. Some constraints differ from the declarations. |

The [table registry](../data/database_table_registry.json) classifies 54 tables: 48 ORM tables, four preserved tables without ORM models, and two release-control tables intended for migration targets. The two release-control tables are absent locally. The 52 local tables therefore do not imply two unregistered tables.

The [existing registry overview](DATABASE_TABLE_REGISTRY.md) describes an older 51-table snapshot in which `press_release_ingestion_runs` was absent. It is present but empty in the database inspected here. This document records that difference without changing the historical audit.

`backend/models/` contains Pydantic API response/request models, not the persisted ORM schema. API objects can combine several tables, derive fields, and apply publication rules. Use [API.md](API.md) and the generated OpenAPI contract for supported consumption.

### Inspection boundary

The inspection used static source reading and SQLite opened with `mode=ro`, `immutable=1`, and `query_only`, after checking for journal/WAL sidecars. The database hash was unchanged after the main inventory and integrity checks. No application bootstrap, migration, extraction, or repair was run.

- Code base: commit `70431a96`, with the existing working-tree documentation edits.
- Inspected database SHA-256: `fab9feec310d0c431206597e66ac40814585ca08a45860c3e5531c43fc1ebc69`.
- Counts below describe stored rows, including historical and unaccepted material. They are not counts of published API records.
- This is an inventory and focused integrity inspection, not a complete schema-adoption audit or live PostgreSQL verification.

## 3. Core entities and relationships

This diagram shows the principal declared relationships. Optional owners and additional hierarchy paths are explained below; it is not a complete physical-schema diagram.

```mermaid
erDiagram
    AGENCY o|--o{ DOCUMENT : owns
    DOCUMENT o|--o{ GOAL : contains
    GOAL o|--o{ OBJECTIVE : contains
    DOCUMENT ||--o{ PLAN_ELEMENT : contains
    PLAN_ELEMENT o|--o{ PLAN_ELEMENT : nests
    OBJECTIVE o|--o{ INDICATOR : contextualizes
    GOAL o|--o{ INDICATOR : directly_owns
    PLAN_ELEMENT o|--o{ INDICATOR : directly_owns
    INDICATOR ||--o{ MEASUREMENT_INSTANCE : has
    DOCUMENT ||--o{ REPORT_FACT : supplies
    OBJECTIVE o|--o{ REPORT_FACT : links
    STAKEHOLDER ||--o{ STAKEHOLDER_RELATION : participates
    DOCUMENT ||--o{ STAKEHOLDER_RELATION : evidences
```

### Documents and strategic structure

| Table | Important fields | Ownership and meaning |
|---|---|---|
| `agencies` | `id`, `name`, `abbreviation`, `code`, `parent_agency_id`, `is_cfo_act_agency` | Agency identity and optional parent/child organization structure. Codes are text to preserve leading zeros. |
| `documents` | `agency_id`, title variants, `document_type`, `plan_type`, fiscal periods, publication year, administration, `file_path`, `source_url`, `source_hash` | Registered source and its metadata. Also holds mission, vision, values, ingestion state, QA state, extraction profile, and full-extraction acceptance state. |
| `goals` | `document_id`, `agency_id`, `number`, `title`, `goal_kind`, `alias`, parent references, `sequence`, descriptions, provenance, `source` | Strategic goals and attached goal forms. Source-facing labels remain distinct from normalized structural type. |
| `objectives` | `goal_id`, `number`, `title`, description, provenance, `source`, `review_flag`, `drift_details` | Objectives interpreted in their parent-goal context. `goal_id` is nullable in the declaration, although the product's normal objective workflows require a parent. |
| `strategic_plan_elements` | `document_id`, optional goal/objective owners, `parent_element_id`, `element_type`, `agency_label`, `number`, title/text/description, sequence, provenance | Additional source-authored structure, including nested elements that do not belong in the core goal/objective spine. |

Goals can have a parent goal, objective, or plan element. Declared CHECK constraints allow at most one of these parent references and require one for an `agency_priority_goal`. Plan elements can nest through `parent_element_id` and retain goal/objective context.

A plan-level result commitment outside the strategic goal spine is represented as a document-owned `subgoal` plan element with its original agency label. It does not require inventing a goal or an orphan objective. See [Data Model Decision 15](DATA_MODEL_DECISIONS.md#decision-15-plan-level-result-commitments-remain-outside-the-strategic-goal-spine).

### Measures and reported values

| Table | Important fields | Meaning |
|---|---|---|
| `performance_indicators` | Owner references, `number`, `name`, `unit`, `indicator_type`, `keyness`, `agency_label`, data source, rationale, target-setting method, provenance | The definition and context of a measure. |
| `measurement_instances` | `performance_indicator_id`, start/end dates, baseline/target/actual values and years, `period_type`, provenance | A period-specific set of reported values for an indicator. |
| `report_measure_facts` | `document_id`, `agency_id`, source-authored goal/objective labels, measure name/unit/values, `linked_objective_id`, `link_method`, `link_confidence`, `link_status` | Report-owned facts that can be linked to the strategic hierarchy without treating the report as the source of that hierarchy. |

An indicator may have a direct goal or plan-element owner. `objective_id` can remain populated as an ancestor/roll-up reference, so three owner-related columns do **not** mean three independent measures. The declared CHECK prevents simultaneous direct goal and plan-element ownership; it does not enforce every ownership or same-document invariant.

Values, years, and measurement dates are stored as text. This preserves source expressions such as ranges, narrative targets, and unavailable values, but consumers need explicit parsing and comparability rules before calculating trends. There is no universal numeric observation or cross-document indicator identity table.

### Stakeholders and mentions

`stakeholders` stores names, types, optional agency identity, parent stakeholders, and inferred-field markers. `stakeholder_relations` attaches roles and evidence to documents, goals, or objectives. `plan_element_stakeholder_relations` does the same for other plan elements.

`goal_agency_mentions` and `objective_agency_mentions` record agency mentions, evidence, roles, match methods, and confidence. A mention or extracted role does not establish that the named organization has agreed to collaborate. These entities also do not provide a verified directory of people, contact details, or current responsibility assignments.

## 4. Enrichment, Connections, and progress evidence

### Connections to strategy and resources

The common pattern is **source snapshot → analysis run → connection → evidence**. A connection is an interpretation backed by specific source passages; it is not a source fact or a confirmed operational relationship.

| Source family | Source tables | Run, connection, and evidence tables |
|---|---|---|
| Other strategic plans | Core document/hierarchy tables | `strategy_connection_runs`, `strategy_connections`, `strategy_connection_evidence` |
| Federal AI inventory | `federal_ai_inventory_snapshots`, `federal_ai_use_cases` | Shared `strategy_connection_runs`, then `ai_use_case_connections`, `ai_use_case_connection_evidence` |
| CBJs | `cbj_source_runs`, `cbj_source_records` | `cbj_connection_runs`, `cbj_connections`, `cbj_connection_evidence` |

Runs retain provider/model, generation and reviewer modes, prompt/scoring versions, source and context hashes, settings, audit/error details, and publication/staleness timestamps. Connections retain an anchor objective, target, interpretation, potential actions, scores, reviewer outputs, adjudication, confidence, and review state. Evidence rows retain the anchor/target side, referenced entity, quote, hash, and source page or source field/URL where applicable.

For plan Connections, exactly one target goal, objective, plan element, or indicator is required by the declared schema. AI and CBJ Connections identify their own source record and have a unique run/anchor/target identity. Evidence ordering is unique within each connection and side.

AI snapshots preserve inventory version, reporting year, manifest, counts, and hashes; use-case identity is unique within a snapshot. Use cases carry reported development stage and narrative descriptions. Agency names in these records are source strings, not an `agencies.id` foreign key.

CBJ source records add bureau/account, source-authored amount units, funding-status semantics, deterministic dollar normalization, page evidence, validation details, and record hashes. The legacy tables `cbj_line_items`, `cbj_objective_matches`, and `cbj_line_item_agency_mentions` remain for preservation/compatibility; legacy match rows are not accepted Connection evidence.

The [source registry](../backend/services/connection_source_registry.py) unifies the read-side adapters. Campaign, source acceptance, and publication orchestration still have source-specific paths; `CONN-002` tracks that remaining work.

### Press releases and Wins

`press_releases` stores the source URL, title, body, publication date, and acquisition timestamps. URLs are unique. `press_release_ingestion_runs` records acquisition settings, counts, failures, and terminal status, with reconciliation CHECKs on its counters.

`press_release_objective_matches` links a release to an objective or plan element and stores match/alignment state, rationale, evidence snippets, model, and generated Win title/description. Supporting tables attach geographies, populations, key statistics, and organization mentions. `press_release_win_title_curations` preserves before/after curation, supporting quotes, review details, and a mapping hash.

Wins remain a separate product surface from Connections. Their evidence can describe reported action or results; it does not measure the effect of USA Goals on an agency's execution.

### Themes, priorities, and semantic access

`goal_theme_decisions` preserves document-scoped theme-tagging decisions and model inputs/outputs. Core goals/elements also carry tags. Theme tagging is an optional enrichment stage.

`administration_priority_sets` and `administration_priorities` hold versioned reference priorities and rubrics. `goal_priority_runs`, `goal_priority_classifications`, and `goal_priority_assignments` preserve classification context, evidence, review, and publication lineage.

`topic_canonicalizations` stores reviewed topic labels and aliases. `semantic_change_events` stores node identifiers and change/tombstone information for semantic consumption. These do not constitute a general user-activity log or a full history of every corpus row.

## 5. Provenance, state, and publication rules

Core extracted records commonly carry `source_page`, `source_text`, `source_highlight_text`, `source_heading`, `source_match_method`, and `source_confidence`. Descriptions can have their own provenance fields. Some source ownership is obtained by traversing the hierarchy rather than a direct document foreign key on every row.

Most entities use integer primary keys. Narrative fields, status labels, source labels, and many structured JSON payloads are stored as `Text`; timestamps generally use `DateTime`. JSON column names do not imply database-enforced payload schemas. Service validation and acceptance checks are part of the data contract.

The `source` field describes origin, not acceptance. Preserve `human` and `llm` distinctions, along with existing `pattern`, `pma`, or null historical values. Never relabel them merely to satisfy a new constraint. Human records and benchmark material must remain distinguishable from extraction candidates.

Documents have separate ingestion, QA, and full-extraction fields. The rich-profile gate requires explicit full-extraction acceptance and a completion timestamp; a goal count or generic QA result is insufficient. Source review, reviewed-content hashes, candidate snapshots, and acceptance manifests also live in campaign artifacts under [data/extraction_campaigns](../data/extraction_campaigns/), not entirely in normalized database tables.

Relevant contracts are [acceptance artifacts](ACCEPTANCE_ARTIFACTS.md), [full-extraction status](../backend/services/full_extraction_status.py), [source review](../backend/services/source_review_ledger.py), and [reviewed hash banking](../backend/services/reviewed_content_hash_banking.py).

Two local examples show why stored status alone is insufficient:

- All three stored CBJ source runs use `cbj-source-acceptance-v1` and label 18 records accepted. The current code uses v2; the existing field-level audit reports these source sets ineligible for new publication. There are no CBJ Connection rows locally. Re-extraction/review remains work, not a completed resource dataset.
- The eight plan Connection rows are accepted under one run marked published with `demo` generation/reviewer modes. The 24 AI Connections are accepted under two runs marked published with `production` modes. Those are historical stored attributes, not a fresh validation of current publication eligibility. Preserve their lineage and use the current service gates.

## 6. Local data coverage and confirmed integrity gaps

### Stored coverage on 2026-09-18

| Area | Local snapshot |
|---|---|
| Agencies and documents | 44 agencies; 48 documents: 27 strategic plans and 21 CBJs |
| Full-extraction state | 26 strategic-plan documents have `full_extraction_status='accepted'`; this count alone is not a fresh acceptance verification |
| Strategic structure | 119 goals, 359 objectives, 1,509 other plan elements |
| Measures | 589 indicators, 551 measurement instances, 0 report facts |
| Stakeholders | 361 entities, 480 document/goal/objective relations, 560 plan-element relations |
| Connections | 8 plan Connections and 24 AI Connections; 40 plan evidence rows and 104 AI evidence rows |
| AI source coverage | 1 snapshot containing 24 stored use cases; this is not a claim of inventory-wide coverage |
| CBJ source coverage | 301 legacy line items, 2,800 legacy matches; 3 v1 source runs and 18 source records; 0 CBJ Connection runs or Connections |
| Progress updates | 755 press releases, 2,900 match rows, 366 title-curation records |
| Empty enrichment/operations tables | Administration-priority sets/priorities/runs/classifications/assignments, topic canonicalizations, and press-release ingestion runs |

### Confirmed integrity and schema differences

SQLite `integrity_check` returned `ok`, while `foreign_key_check` returned **2,119 violations**. File consistency and relational integrity are different checks.

| Child table | Foreign-key violations |
|---|---:|
| `press_release_match_populations` | 1,405 |
| `press_release_match_geographies` | 572 |
| `press_release_organization_mentions` | 136 |
| `evidence_questions` | 3 |
| `evidence_activities` | 3 |

There are **620 duplicate `(press_release_id, objective_id)` groups**. The declared match uniqueness rule covers `(press_release_id, strategic_plan_element_id)` instead, leaving objective-based identity unresolved. See `DATA-001` and `MATCH-001` in [TECH_DEBT.md](TECH_DEBT.md).

The local database has neither the Alembic ledger nor the two declared registered-document unique indexes. It currently has zero duplicate non-empty source-hash or file-path groups, but that observation is not a database constraint.

Physical foreign keys also differ from current declarations. For example, local `objectives` retains a foreign key from retired `subgoal_id` to the absent `subgoals` table and lacks the declared `goal_id` foreign key. Local indicators lack the declared `strategic_plan_element_id` foreign key. Consequently, the 2,119 observed violations are not a complete audit against all intended relationships.

Four non-ORM tables remain preserved and unpublished pending review: `evidence_questions` (3 rows), `evidence_activities` (3), `evidence_activity_question_links` (3), and `fpi_program_objective_matches` (36). Migration revision 03 preserves their schemas; that does not approve their content for publication or deletion.

The migration foundation and content-addressed release tooling exist. They do not prove that this populated database has been adopted or that a deployed PostgreSQL target is ready. Consult [DATABASE_MIGRATIONS.md](DATABASE_MIGRATIONS.md) and [CORPUS_RELEASES.md](CORPUS_RELEASES.md) for supported boundaries and operator receipts.

## 7. Gaps relative to the product journey and return-on-mission

The inspected schema has no dedicated application users, teams, shared workspaces, saved investigations, product-event records, user feedback, or mission-contribution cases. These capabilities could use a separate application/analytics store; they do not all belong in the public corpus database.

| Need | Existing foundation | Missing representation or decision |
|---|---|---|
| Understand acquisition and activation | Source-linked pages and evidence identifiers | Define useful actions and instrument them; decide how pilot participants and teams are identified. |
| Observe return and sharing | Reusable corpus records and URLs | Events for repeat evidence use and recipient engagement; a share/export event alone cannot show that anyone used the output. |
| Collect brief feedback | Findings can be referenced by entity/run/source identity | Store the question, response, timestamp, relevant finding/version, and whether the answer describes intended or completed use. |
| Study mission contribution | Traceable findings can be linked to decisions and work artifacts | A case record for the priority, participants, finding, action, follow-through, evidence, observed benefit, study method, and limitations. |
| Support practical coordination | Stakeholder names and extracted roles | Verified current counterparts, responsibility, access routes, and permission to maintain contact information. |
| Investigate resource reuse | AI inventory and CBJ evidence | Source-specific availability, eligibility, conditions, status dates, owner confirmation, and actual reuse evidence; broader capability/contract sources need their own adapters. |

Keep three evidence types explicit when designing measurement:

1. **Observed product activity:** a source opened, finding revisited, or shared link followed. These are clues about potential value.
2. **User-reported benefit:** a participant says a finding helped a briefing or decision. Preserve the report as a report.
3. **Studied contribution:** follow-up and work evidence establish what changed, what followed, and what benefit or burden resulted. Stronger causal claims require stronger study designs.

These are proposed requirements, not existing tables or an approved schema. Product events must not be written into `measurement_instances`, and positive feedback must not become a source-backed claim about government performance. An initial pilot study can use a structured research register before a dedicated case-management feature is justified.

## 8. Adaptation of StratML

**The U.S. Strategy Data Model adapts StratML's strategy and performance concepts into a relational, document-derived corpus. It is not currently a StratML XML implementation.** The internal model should preserve source structure, review state, and evidence; an explicit export adapter should handle interchange.

StratML Part 1 addresses strategic plans. Part 2 extends that vocabulary for performance plans and reports, including stakeholder roles and performance indicators. Part 3 adds further context. The [StratML project overview](https://stratml.us/) distinguishes the original schemas from later revisions; an export implementation must name an exact schema version instead of claiming generic compliance.

### What is already adapted, and what still needs mapping

This is a conceptual crosswalk, not a claim that the current database satisfies XML cardinalities or semantic requirements. The references for this comparison are the [Part 1 ISO-version schema](https://stratml.us/references/StrategicPlanISOVersion20140401.xsd) and the [2016 Part 2 schema](https://stratml.us/references/PerformancePlanOrReport20160216.xsd); selecting the supported export version remains work.

| StratML concept | Current adaptation | Remaining mapping work |
|---|---|---|
| Plan and organization | `documents` describes the source; `agencies` supplies organizational identity. A document also retains registration and acceptance state. | Map plan/report metadata and organization identity; distinguish source author, publishing agency, and export submitter. |
| Vision, Mission, Value | Document fields already store mission, vision, descriptions, pages, and values JSON. | Define which source-authored fields supply descriptions and value entries; distinguish missing source content from extraction gaps. |
| Goal and Objective | `goals` and `objectives` supply the central hierarchy, names, descriptions, and source numbering. | Check semantic fit, required content, and ordering. A source's label does not by itself settle its StratML meaning. |
| Additional source hierarchy | `strategic_plan_elements` and attached goals retain agency-specific nesting and plan-level commitments. | Define loss-aware mappings for subgoals, strategies, and unusual nesting. Do not invent a parent goal merely to fit an export shape. |
| Stakeholder and Role | First-class stakeholders and evidence-backed role relationships already exist. | Map source roles and stakeholder types to the selected schema; do not infer accountability or a RACI role from a mention. |
| PerformanceIndicator | Indicator definitions are separate from their observations and can belong to several levels of the source hierarchy. | Map indicator type, unit, descriptions, and supported placement; explicitly handle direct goal/element measures. |
| MeasurementInstance, TargetResult, ActualResult | Instances keep baseline, target, and actual expressions together with years and periods. | Construct standard-shaped results and dates; define baseline treatment; preserve narrative values without inventing numbers. |
| Identifier and SequenceIndicator | Integer keys, source numbering, some explicit sequence fields, and content hashes serve different internal purposes. | Establish export-safe identifiers, version/continuity rules, and deterministic ordering. A database ID or content hash is not, by itself, the complete interchange identity policy. |
| Relationship | Connections and stakeholder links contain interpretations, source facts, and evidence with different certainty levels. | Assess compatible relationship mappings; preserve whether a link is inferred, reviewed, or source-declared rather than implying official alignment. |

The older [STRATML_GAP_ANALYSIS.md](STRATML_GAP_ANALYSIS.md) is partly outdated: mission, vision, values, first-class stakeholders, stakeholder roles, and some explicit sequence metadata now exist. Its proposed export-adapter approach remains useful. The remaining gap is chiefly **precise mapping, stable interchange identity, serialization, and validation**, alongside incomplete source coverage. A repository search found no StratML-specific exporter or bundled StratML XSD validation suite.

### Intentional differences from a direct StratML implementation

- **Preserve the document as evidence.** The model retains original labels and hierarchy, source pages and excerpts, extraction method, review artifacts, and acceptance hashes. Interchange mapping must not silently rewrite the source to make it fit.
- **Keep facts and interpretation distinguishable.** Connections, summaries, and classifications require lineage and review. Their presence in an export must not make them appear to be the agency's own commitments.
- **Separate definitions, observations, and sources.** A measure can be defined in a plan and reported elsewhere. Linking those documents and preserving their distinct evidence is a corpus requirement even when an export assembles one performance report.
- **Retain operational state internally.** Provider/model lineage, retries, QA, benchmarks, and publication state support corpus trust. Only export what the chosen profile can represent honestly; preserve additional provenance in a companion manifest or supported extension mechanism.

### Adaptation work and acceptance criteria

1. **Choose and pin an export profile.** Record the precise Part 1/Part 2 schema URLs, versions, checksums, and namespaces. Evaluate later revisions explicitly. Part 3 should be a separately justified extension, not a prerequisite for basic exchange.
2. **Write a field-level mapping contract.** For each field and hierarchy shape, record whether mapping is exact, transformed, lossy, omitted, or retained outside the XML. Include missing descriptions, plan-level commitments, nested strategies, stakeholder roles, fiscal dates, and narrative measures.
3. **Define durable external identity.** Specify how exported plan elements are identified across repeat exports, extraction revisions, and plan replacements. Keep record identity distinct from the hash of a particular version's content.
4. **Build a deterministic exporter from accepted records.** Retain source links and emit a mapping/omission receipt. If required information cannot be represented truthfully, return an explicit unsupported/incomplete result instead of inventing content.
5. **Validate syntax and meaning.** Validate against the pinned XSD and compare exported hierarchy, values, roles, and citations against the accepted source bundle. Include fixtures with irregular hierarchies and nonnumeric targets, and test import by an independent consumer. Schema-valid XML alone does not prove a faithful representation.

## 9. Work to do, in order

The first four items below build on tracked repository debt. The remaining modeling items are recommendations from this inspection and product direction; they need scoped designs before implementation.

| Order | Work | Completion evidence |
|---|---|---|
| 1 | Reconcile relational debt and Win identity (`DATA-001`, `MATCH-001`). Review every affected row/group, preserve human and curated content, and define both objective and element match identity. | Reviewed repair/preservation receipts; no unexplained loss; clean intended foreign keys; uniqueness and concurrent-write tests. |
| 2 | Complete existing-corpus migration and PostgreSQL promotion (`DB-002`, `DB-005`, `DB-006`, `DB-009`). Adopt the reviewed schema, including document identity indexes; prove restore and release replay. | Exact schema/version receipt, live PostgreSQL constraint/concurrency tests, preserved counts/hashes, idempotent release, and restore evidence. Existing release/quarantine tooling is a foundation to verify, not work to recreate. |
| 3 | Close extraction terminal-state gaps (`PIPE-001`) and make run history easier to inspect. Preserve existing campaign artifacts while making their linkage and recovery reliable. | Every core commit has a truthful durable terminal receipt; failed post-commit hooks can be resumed or explicitly reported without obscuring the accepted state. |
| 4 | Finish source acceptance and common Connection orchestration (`CONN-002`, `CONN-003`). Produce current, reviewed CBJ source records before publishing resource interpretations. | Current source-version validation, exact quotes/units/funding semantics, bounded run receipts, source freshness checks, and reviewed Connection publication. |
| 5 | Prove report-to-plan linkage and temporal comparability on a small document set. Define stable identities across plan/report revisions and rules for unit, definition, and period changes. | Source-verified report facts linked to the correct commitments; explicit unresolved links; comparable series distinguishable from merely similar labels. |
| 6 | Strengthen schema invariants deliberately. Review nullable owners, same-document consistency, hierarchy cycles, status vocabularies, and JSON payload versions. | Documented ownership rules and migration tests that reject invalid new data while preserving legacy evidence for review. Do not impose a simplistic exactly-one rule on indicator ancestor links. |
| 7 | Design the smallest useful product-measurement layer. Agree on events, feedback, cohort definitions, and a mission-study register before selecting storage. | One pilot journey traced from product clues to a reported benefit and, where supported, a studied contribution; unknowns and unsuccessful cases remain visible. |
| 8 | Extend operational resource and counterpart data only around validated user needs. | A source-backed resource opportunity can be checked with its owner, with current status and conditions; relevance is distinguishable from confirmed access or reuse. |
| 9 | Refresh documentation and simplify maintenance (`DB-008`). Reconcile dated counts/decisions with implementation, then separate ORM declarations from compatibility/bootstrap code. | Inventory and links agree with the reviewed schema; new tables require registry classification; module changes preserve migration behavior. |
| 10 | Implement the StratML adaptation contract above, starting with a narrow accepted-plan export and then performance reporting. Mapping design can proceed alongside data-integrity work. | Pinned schema/profile, stable external IDs, explicit mapping-loss receipt, deterministic source-faithful exports, XSD validation, and independent consumer verification. |

All corpus changes should follow registration → extraction → provenance → normalization → enrichment → review → publication. Benchmark records remain evaluation inputs, optional tagging remains independent, and model-dependent stages fail closed. This document does not authorize repairs, deletions, schema changes, or promotion of existing rows.

## 10. Complete table inventory by responsibility

This inventory covers all 54 registered tables. Exact column types, nullability, indexes, and CHECK predicates remain in the ORM and frozen migration snapshots linked above.

| Responsibility | Tables |
|---|---|
| Agency and source registration | `agencies`, `documents` |
| Strategy hierarchy | `goals`, `objectives`, `strategic_plan_elements` |
| Performance evidence | `performance_indicators`, `measurement_instances`, `report_measure_facts` |
| Stakeholders and agency mentions | `stakeholders`, `stakeholder_relations`, `plan_element_stakeholder_relations`, `goal_agency_mentions`, `objective_agency_mentions` |
| Themes and administration priorities | `goal_theme_decisions`, `administration_priority_sets`, `administration_priorities`, `goal_priority_runs`, `goal_priority_classifications`, `goal_priority_assignments` |
| Topics and semantic change feed | `topic_canonicalizations`, `semantic_change_events` |
| Plan Connections and shared plan/AI runs | `strategy_connection_runs`, `strategy_connections`, `strategy_connection_evidence` |
| AI sources and Connections | `federal_ai_inventory_snapshots`, `federal_ai_use_cases`, `ai_use_case_connections`, `ai_use_case_connection_evidence` |
| Current CBJ source/Connection model | `cbj_source_runs`, `cbj_source_records`, `cbj_connection_runs`, `cbj_connections`, `cbj_connection_evidence` |
| Legacy CBJ compatibility | `cbj_line_items`, `cbj_objective_matches`, `cbj_line_item_agency_mentions` |
| Press acquisition and matches | `press_release_ingestion_runs`, `press_releases`, `press_release_objective_matches` |
| Win descriptors and curation | `scope_tags`, `geographies`, `populations`, `press_release_key_stats`, `press_release_match_geographies`, `press_release_match_populations`, `press_release_match_key_stats`, `press_release_organization_mentions`, `press_release_win_title_curations` |
| Preserved legacy evidence/FPI, no ORM models | `evidence_questions`, `evidence_activities`, `evidence_activity_question_links`, `fpi_program_objective_matches` |
| Target-only release controls, absent locally | `corpus_releases`, `corpus_release_quarantine` |

`corpus_releases` records bundle/schema/source hashes, imported/quarantined counts, and application time. `corpus_release_quarantine` preserves excluded row payloads, identities, hashes, and reasons tied to a release. Quarantine is internal preservation, not published corpus content. Alembic's own ledger is separate from this 54-table application inventory.
