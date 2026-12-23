# ISAAC AI-Ready Records

## Definition

An ISAAC record is a standardized unit of **interpreted scientific knowledge**. It captures the essential scientific meaning extracted from an experiment, calculation, or analysis, structured specifically for machine reasoning.

Crucially, a record is **not** a raw data archive. It does not replace the raw detector outputs, time-series logs, or binary instrument files generated during acquisition. Instead, the record serves as the semantic layer that sits above raw data, encapsulating:
1.  **Context**: The physical system and the conditions it was under.
2.  **Provenance**: The exact origin of the information.
3.  **Interpretation**: Reduced data payloads and discrete performance metrics.
4.  **Pointers**: Explicit references to the underlying raw data stored in external repositories.

As stable, versioned interfaces, records are built for long-term comparison and reuse across evolving experimental campaigns.

Concretely, one record holds **one result**: one sample or one model, one measurement or one calculation, one set of conditions, the values it produced, and its source. Read [What an ISAAC record is](Record-Granularity) before writing any record, by hand or with an agent.

## A record at a glance

A record answers a fixed set of questions, each in its own part. Each part has its page, and that page describes every field of the part.

| Part | The question it answers | When it is there | Page |
|---|---|---|---|
| `record_id`, `isaac_record_version` | Which record is this, and which version of the schema does it follow? | always | [Record-Overview](Record-Overview) |
| `record_type`, `record_domain`, `source_type` | A result, a plan or a synthesis? Which kind of science? Where does the record take it from? | always | [Record-Overview](Record-Overview) |
| `timestamps` | When was the record written, and when was the work done? | always | [Record-Overview](Record-Overview) |
| `attribution` | Who produced the result, and who deposited it? | every result | [Record-Overview](Record-Overview) |
| `sample` | What was measured or modelled? | every result | [Sample](Sample) |
| `context` | Under which conditions? | every result | [Context](Context) |
| `system` | Measured or computed, by which technique, where, on which instrument? | every result | [System](System) |
| `measurement` | What was observed, how was it processed, how good is it? | when the record holds data, or a judgment on their quality | [Measurement](Measurement) |
| `computation` | How was it computed? | every calculation | [Computation](Computation) |
| `descriptors` | What are the values, with their units and uncertainties? | every result | [Descriptors](Descriptors) |
| `assets` | Which files, paper or database entry stand behind it? | every result taken from a paper or a database, and whenever there are files | [Assets](Assets) |
| `links` | Which relation to another record does the source state? | only then; most records have none | [Links](Links) |
| `tags` | To which named set does it belong? | an optional convenience | [Record-Overview](Record-Overview#tags-an-optional-convenience) |

The parts are the same for every science and every technique. What changes from one field to another is the vocabulary inside them ([Controlled-Vocabulary](Controlled-Vocabulary)), and a few optional layers, such as `context.electrochemistry` or `computation.slab_model`, which a record that does not need them leaves out.

**Records find each other without anyone connecting them.** Every record of one paper, one specimen, one group, one instrument or one computational method is found through fields the records already carry ([Ecosystem](Ecosystem), [Query-API](Query-API)).

**The life of a record.** It is checked (`POST /validate`), submitted (`POST /records`) and then published, held until its author repairs it, or rejected with the reason ([Write-Your-First-Record](Write-Your-First-Record)). Its owner can correct it at any time: the record keeps its ID, gets a new version, and the history keeps who changed what and why ([Query-API](Query-API#correcting-a-record)). When the rules tighten, stored records stay, and their owner is shown what to improve ([Validation-Rules](Validation-Rules#your-stored-records-when-the-rules-tighten)).

## Design Philosophy

The ISAAC record model is designed to solve the "n+1" integration problem in scientific AI. Rather than training models on heterogeneous file formats from dozens of instruments, AI agents interact with a single, uniform representation of scientific knowledge.

### 1. Distinction from Raw Data
ISAAC records enforce a clean separation from raw data, excluding raw data streams by design.
*   **Raw Data**: High-frequency detector logs, full camera frames, uncorrected spectral scans. Stored in immutable facility archives.
*   **Record**: Averaged spectra, calculated reaction rates, phase identifications. Stored in a searchable, queryable document repository.

Records reference raw data via **Asset URIs**, ensuring traceability without semantic bloat.

### 2. Semantic Consistency Across Sources
Scientific meaning does not depend on the acquisition method. An XAS edge position, a phase fraction from XRD, or a catalytic turnover frequency has the same meaning whether it is measured at a synchrotron beamline, observed on a benchtop, computed via Density Functional Theory (DFT), or extracted from a 1990 journal table.

The ISAAC model treats acquisition source as orthogonal to scientific domain. One record structure spans all five domains (`characterization`, `performance`, `simulation`, `theory`, `derived`) and all six sources (`facility`, `laboratory`, `computation`, `literature`, `database`, `industrial`). A plain ex-situ XRD, XPS, or XAS spectrum of an arbitrary material is a complete, first-class `characterization` record — it needs no electrochemistry or transport block at all. Those blocks are a tailored layer that performance and operando records add when the science calls for them; many records omit them entirely.

An AI agent can query "XRD records with lattice_parameter in [3.6, 3.7] angstrom" or "Cu catalysts with faradaic_efficiency.CO > 0.5" and retrieve results from current experiments, past literature, and simulations in a single pass.

### 3. AI-Driven Reasoning
*   **Units**: Every number carries its unit, `dimensionless` or `fraction` when it has none.
*   **Enums**: Categorical fields (e.g., `record_domain`, `system.technique`) draw from controlled vocabularies to prevent ambiguity.
*   **Closed blocks, named open places**: An unknown field is rejected with the list of the fields allowed there. A few places are open on purpose, for what differs from one laboratory to the next ([Schema-Architecture](Schema-Architecture#open-places) lists them).
*   **Descriptors**: Interpreted features (e.g., `edge_position` for a spectrum, `onset_potential` for a voltammogram) are first-class, enabling direct ML training without bespoke pre-processing.

## Intended Usage

This standard is intended for use by facility staff, data scientists, and autonomous agents to:
1.  **Publish** reduced experimental outcomes in real-time during facility runs.
2.  **Ingest** legacy data from literature for historical benchmarking.
3.  **Train** surrogate models across measurement, computation, and literature in one schema.
4.  **Drive** autonomous experimental loops by providing structured feedback on prior iterations.


## Reading paths (start here)

> Truth order: `schema/isaac_record_v1.json` > `data/vocabulary.json` > wiki prose. Generated sections (marked) are provably synced.

| Your task | Read (in order) | ~tokens |
|---|---|---|
| **Author a record (people and agents)** | [What an ISAAC record is](Record-Granularity) (agents: `GET /portal/api/contract`, the same rules as data) → [Write-Your-First-Record](Write-Your-First-Record) → your block page's generated vocabulary | ~5k |
| **Query the database, or correct a record** | [Query-API](Query-API) (incl. cookbook) | ~3k |
| **See how records belong together, and which are independent** | [Ecosystem](Ecosystem) | ~1k |
| **Understand the structure** | [Schema-Architecture](Schema-Architecture) (generated diagram, required fields, open places) | ~2k |
| **Place a field correctly** | [Context](Context) Potential Contract + block one-line rules | ~2k |
| **Know what gets rejected (one table)** | [Constraint-Matrix](Constraint-Matrix) (every rule × scope × tier, generated) | ~1.5k |
| **See the warning/error codes** | [Validation-Rules](Validation-Rules) (codes + doctrine) | ~1.5k |
