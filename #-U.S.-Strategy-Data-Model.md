# U.S. Strategy Data Model

The model connects **what government intends to achieve, how progress is measured, who is involved, and what could help carry out the work**. Each finding should lead back to the public source that supports it.

USA Goals makes this data useful to strategy teams. This guide explains the model's main ideas, its relationship to StratML, and what remains to build. The [technical reference](US_STRATEGY_DATA_MODEL_REFERENCE.md) contains the table inventory, schema details, and database audit.

## Start with a plan

The core is a familiar hierarchy: an **agency** publishes a **document**, which sets out **goals** and **objectives**. Measures, stakeholders, and related evidence add context around that structure.

```mermaid
flowchart TD
    A[Agency] -->|publishes| D[Strategic plan]
    D -->|sets out| G[Goal]
    G -->|includes| O[Objective]
    O -->|measured by| I[Performance indicator]
    I -->|has values for a period| M[Measurement instance]
```

This is the common path. Real plans vary: some attach measures directly to goals, and others include strategies, initiatives, or additional levels. The model preserves those differences.

| Concept | What it means |
|---|---|
| **Agency** | The organization responsible for a plan, sometimes within a larger department. |
| **Document** | The source publication, with its title, date, type, agency, and source location. A plan can also supply mission, vision, and values. |
| **Goal** | A broad intended result. |
| **Objective** | A more specific commitment within a goal. |
| **Plan element** | Another piece of the source's structure, such as a strategy or initiative. This lets us retain detail without forcing everything into goals and objectives. |
| **Performance indicator** | What is being measured, including its name, unit, and definition where available. |
| **Measurement instance** | The baseline, target, or actual values reported for a particular period. |

## Follow one example

Consider this **illustrative example, not an actual agency record**:

| Part of the model | Example |
|---|---|
| Document | An agency's 2026–2030 strategic plan |
| Goal | Improve access to public services |
| Objective | Reduce the time needed to process applications |
| Plan element | Introduce a simpler application process |
| Performance indicator | Median application processing time, measured in days |
| Measurement instance | For a particular fiscal year: baseline 30 days, target 20 days, actual 24 days |
| Stakeholder relationship | A program office named in the plan as responsible for the objective |
| Source evidence | The page and passage supporting each extracted statement or value |

The indicator and its values are separate so the same measure can have results for multiple periods. A plan may define the commitment and target, while a later report supplies the actual result. Connecting those sources reliably is part of the work still to do.

## Add context around the objective

Three kinds of information make the hierarchy more useful for execution:

**Stakeholders describe who is involved.** The model stores organizations or groups and their source-supported roles. A named stakeholder is not necessarily a verified contact person or a confirmed collaborator.

**Progress evidence describes reported developments.** Press releases can be linked to objectives and presented as Wins. In the example, an announcement might report the launch of the simpler application process. That supports a claim about the launch; evidence of reduced processing time would need to come from reported results.

**Connections identify relevant work or resources.** An objective can connect to another plan, a Federal AI use case, or an accepted congressional budget justification record. In the example, another agency's application-processing project might be worth investigating. The connection preserves why it appears relevant and the evidence behind that assessment. It does not establish that the project is available for reuse.

These layers bring together the product's four building blocks: strategic plans, performance reports, more timely updates, and information about resources.

## Keep the evidence attached

A useful record needs to answer three questions:

- **Where did this come from?** The document or source record, with a page, passage, or source field where applicable.
- **How was it produced?** Whether it came from human preparation, extraction, or a later interpretation.
- **Has it been reviewed?** Its extraction, review, and publication state.

The pipeline builds that trust in stages: register the source, extract its structure, resolve evidence, normalize metadata, add optional enrichment, review, and publish. A stored row may still be a candidate or historical record; being in the database does not mean it is ready for use.

Source statements and interpretations remain distinguishable. “The plan names this office” is a source claim. “This other project could help” is an interpretation that needs its own evidence and review.

## How StratML fits

**StratML provides a common vocabulary for exchanging strategy and performance information.** Part 1 describes strategic plans; Part 2 adds performance-plan and reporting concepts. See the [StratML overview](https://stratml.us/).

The U.S. Strategy Data Model adapts those concepts: mission, vision, values, goals, objectives, stakeholders, indicators, and measurement instances. It also keeps the source excerpts, original hierarchy, extraction history, and review information needed to build a trustworthy corpus from public documents.

The intended approach is to **keep this internal model and translate accepted records into StratML for exchange**. A working StratML exporter is not implemented yet. It needs explicit field mappings, stable identifiers, rules for unusual hierarchies and missing information, and validation against a chosen schema version. The [detailed crosswalk](US_STRATEGY_DATA_MODEL_REFERENCE.md#8-adaptation-of-stratml) explains the adaptation work.

## What exists, and what needs work

The core hierarchy, measures, stakeholders, source evidence, and Connection structures are implemented. Coverage and readiness vary across the supporting layers.

| Area | Next work |
|---|---|
| **Reliable data foundation** | Repair known broken references and duplicate matches, preserving human-prepared records and review history; complete the migration to the reviewed database schema. |
| **Performance over time** | Link report values to the right plan commitments and distinguish comparable measures from similar labels across years. |
| **Resource intelligence** | Accept current budget-source records and develop evidence about availability, access conditions, and reuse. Existing legacy budget matches are not ready to serve as accepted Connections. |
| **StratML exchange** | Build and validate the export mapping described above. |
| **Learning from product use** | Define a separate way to capture product activity, user feedback, and studied mission contribution. |

That final item is separate from agency performance measures. A source opened or finding shared is a **product clue**; a user saying it helped is **reported benefit**; follow-up showing a changed decision and its consequences is **studied contribution**. The current corpus schema does not yet provide dedicated records for that measurement work.

For implementation details, use the [technical reference](US_STRATEGY_DATA_MODEL_REFERENCE.md). It records the inspected local state as of September 18, 2026, and separates implemented structures from accepted data and proposed work.
