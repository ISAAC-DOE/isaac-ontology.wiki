# ISAAC AI-Ready Record Model

## 1. Definition

An **ISAAC Record** is a stable, versioned unit of interpreted scientific knowledge—whether experimental, computational, or theoretical. A record represents one coherent, interpreted unit of scientific evidence, distinct from a single raw scan or an entire experimental campaign, and is structured for meaningful exchange between automated systems.

Records are designed to be:
*   **Comparable**: A "Performance" record from a synchrotron facility is structurally identical to one from a benchtop lab or a simulation.
*   **Ingestible**: AI agents can reason over the record content without requiring ad hoc data cleaning or file parsing.
*   **Traceable**: Every record maintains precise provenance and chain of custody back to its origin.

**Note**: Raw data (e.g., detector logs, binary files) is **external** to the record. The record contains only the interpreted meaning and pointers to the raw assets.

**A record is knowledge, never reasoning about it.** The repository holds records of knowledge and nothing else. A record states what was measured, computed or reported; on what sample or model; under which conditions; by whom; and from which source. It does not state a hypothesis, a verdict, what the record proves or refutes, why it was collected, which benchmark case or item it belongs to, or which analysis will use it. That reasoning belongs to whatever uses the records (a discovery project, a benchmark, a paper), outside the repository. The same record must serve every future question equally, so it cannot carry the framing of one of them. Enforced at upload: free text that a curator writes (sample name and notes, QC notes and evidence, descriptor definitions, context notes) is rejected when it contains hypothesis labels, verdicts, benchmark machinery or case identifiers (`REASONING_IN_RECORD`). Quotes of a source are not affected.

## 2. Orthogonal Dimensions

Every record is classified by two orthogonal dimensions: **Record Domain** (What is it?) and **Acquisition Source** (Where did it come from?).

### Record Domain
Answers: *What kind of scientific knowledge is represented?*
*   **Characterization**: Observation of inherent material properties and structure.
*   **Performance**: Functional behavior under active or operative conditions.
*   **Theory**: Derived quantities, energetic relationships, or governing parameters defined by theoretical frameworks.
*   **Simulation**: Forward-modeled observables or computed outputs intended to reproduce or predict physical measurements.
*   **Derived**: Synthesis and aggregation of multiple primary records to create higher-level summaries.

### Acquisition Source
Answers: *Where did this knowledge originate?*
*   **Facility**: Large-scale shared user facilities.
*   **Laboratory**: Individual PI laboratories or benchtop instruments.
*   **Computation**: High-performance computing clusters or local workstations.
*   **Literature**: Extracted data from published scientific manuscripts.
*   **Database**: Federated material databases.
*   **Industrial**: Corporate R&D datasets.

**Design Rationale**: Decoupling *Source* from *Domain* ensures that a "Performance" record has a consistent schema regardless of whether it was measured yesterday or extracted from a 1980s paper. Literature is treated as a valid *Source* of data, not a separate schema.

### Measurement or calculation, where it came from, and who produced it (enforced 2026-09-27)

Three fields answer three separate questions, and every evidence record answers all three:

| Question | Field | Values |
|---|---|---|
| Was the result measured or computed? | `system.domain` | `experimental`, `computational` |
| Where does the record take it from? | `source_type` | your own `laboratory`, `facility`, `computation` or `industrial` work; `literature`; a `database` |
| Who produced it? | `attribution.produced_by` | `{group, organization, people}` |

The combinations a reader must be able to tell apart:

| The result is | `system.domain` | `source_type` | `produced_by` | Also required |
|---|---|---|---|---|
| a measurement you made | `experimental` | `laboratory`, `facility` or `industrial` | your group | |
| another lab's measurement you curate | `experimental` | where it was made | that lab | |
| a measurement reported in a paper | `experimental` | `literature` | the authors' group | a citation asset with the DOI, `relation: source` |
| a calculation you ran | `computational` | `computation` | your group | `computation.method` |
| a calculation reported in a paper | `computational` | `literature` | the authors' group | `computation.method` as the paper states it; a citation asset, `relation: source` |
| a database entry | what the entry is | `database` | the group that produced the entry | an asset with `database_entry {database, entry_id}` |

A record that cites a paper without having taken its numbers from it (the experiment a calculation models, a method paper, the paper that reports the producer's own data) says so with the citation's `relation` (Assets). Numbers taken from a paper, its figures, tables, supplementary information or data repository make the record `literature`, whatever else it is, and the validator rejects a record that shows such an origin under another source type (`LITERATURE_SOURCE_UNDECLARED`, `CITATION_RELATION_UNDECLARED`).

`uploaded_by` is stamped by the server and records who deposited the record; it cannot say who produced the result. A calculation reported in a paper is still a calculation: it keeps `source_type: literature` and carries every calculation field.

**The fields that say "calculation" agree with each other.** A calculation has `system.domain: computational`, `context.environment: in_silico`, a model `sample.sample_form` (`slab_model`, `cluster_model`, `unit_cell`, `molecule_model`, `continuum_model`), `sample.material.provenance: theoretical` and a declared `computation.method`. A computational `system.technique` (`DFT`, `ab_initio_MD`, `classical_MD`, `kinetic_monte_carlo`, `microkinetic_modeling`, `machine_learning_potential`), `source_type: computation` and `record_domain: simulation` also say calculation. A measurement has `system.domain: experimental`, a physical sample form and a physical environment. A record whose fields point both ways is rejected, and the message names every field on each side (`DOMAIN_INCONSISTENT`).

Enforced at upload: `SYSTEM_DOMAIN_MISSING`, `DOMAIN_INCONSISTENT`, `COMPUTATION_METHOD_MISSING`, `COMPUTATION_METHOD_INCOMPLETE`, `PRODUCED_BY_MISSING`, `LITERATURE_CITATION_MISSING`, `LITERATURE_SOURCE_UNDECLARED`, `CITATION_RELATION_UNDECLARED`, `DATABASE_ENTRY_MISSING`. Intent records describe work that has not happened yet and are exempt. `CODE_OUTSIDE_METHOD` applies to every record type.

## 3. Core Entities

Every record must describe *what* is being studied and *how*:

*   **Sample**: The material being studied — its identity, physical form (`sample.sample_form`), composition, and geometry. The sample can be anything: a powder, a single-crystal wafer, a thin film, a nanoparticle, or an electrode. When the sample is an electrode, its device properties (geometric area in `sample.geometry`, catalyst loading in `sample.composition`, electrode type in `sample.electrode_type`) live in the Sample block — there is no separate Device block.
*   **System**: The hardware or software probing the sample (e.g., beamline endstation, potentiostat, DFT engine).

**Constraint**: The Sample block must be present for all evidence records, but the only universal cores are `material` and `sample_form` — a bare ex-situ spectrum of an arbitrary material needs nothing more. When the sample is an electrode, device-level properties have one home each: geometric area and physical dimensions in `sample.geometry` (canonical key `geometric_area_cm2`), catalyst loading in `sample.composition` (canonical key `catalyst_loading_mg_cm2`; note `sample.geometry` also exposes a distinct `loading_mg_cm2`), device tracking IDs in `sample.material.identifiers` — there is no separate Device block.

## 4. Content Blocks

The scientific evidence is contained within composable content blocks; at least one must be present:

*   **Measurement**: Quantitative observations from physical instruments (Facility/Laboratory sources) — e.g., an XRD, XPS, or XAS scan of any material.
*   **Computation**: Parameters and outputs from numerical simulations (Computation source).
*   **Descriptors**: The interpreted knowledge claims extracted from either (see Section 5).

Multiple blocks may coexist. For example, a literature-derived record contains an **Assets** entry with `citation` metadata (there is NO top-level Literature block — the validator rejects it) alongside a **Descriptors** block carrying the claims extracted from that paper.

### `attribution` — who deposited, and who produced

*   **`uploaded_by`**: (String) Who deposited the record into ISAAC.
*   **`produced_by`**: (Object, **required on evidence records**, `PRODUCED_BY_MISSING`) Who **produced** the result — a measurement, a calculation or a
    curation pass alike. It needs a `group`, or an `organization` that names a real institution (the placeholders in `system.organization_placeholders`, such as `not_specified_in_source`, name none).
    *   **`group`**, **`organization`**, **`people`** (Array), **`contact`**.
    *   *Convention for `group`*: a PI's group is the PI's name as printed in the byline followed by "group" (`"Edward H. Sargent group"`; two PIs: `"David Sinton and Edward H. Sargent groups"`); a facility team, center or collaboration uses its own name (`"JCAP high-throughput experimentation"`, `"SUNCAT"`). For a paper, the group is the corresponding author's. Write the same producer the same way in every record: the discovery engine matches producers exactly, and two spellings of one group count as two independent sources.
    *   *Constraint*: `organization` should use a canonical name from
        `system.organizations` in the [[Controlled-Vocabulary]], each of which carries its
        [ROR](https://ror.org) id. `SLAC` and `SLAC National Accelerator Laboratory` are one
        laboratory, and scoring them as two inflates how independent a body of evidence looks.
    *   *Why the two are separate*: a curator depositing a hundred records from twenty groups
        is **one uploader and twenty sources**, and only the second number says anything about
        independence. Results from one group share method culture and systematic practice; see
        [[Links]].

## 5. Descriptors

Descriptors are the primary machine-readable payload. They encode scientific meaning, not raw observables.
*   **Absolute Descriptors**: Intrinsic properties (e.g., "Edge Position = 8980.4 eV").
*   **Differential Descriptors**: Changes relative to a reference state (e.g., "Shift vs. Reference = +0.5 eV").

Every descriptor must carry **provenance** (who/what generated it, via `generated_by` / `generated_utc`) and **uncertainty** (an error bar). Agents should reason over descriptors first and consult the full Measurement/Computation payload only for detailed inspection.

## 6. Assets

Assets are external digital objects referenced by URI; never embedded.
*   **Raw Data Pointers**: URIs to immutable archives of instrument logs.
*   **Reduction Products**: URIs to full-resolution processed files (e.g., CSV, XDI) that are too large to embed.
*   **Processing Recipes**: URIs to the specific code/workflow versions used to generate the record.

## 7. Record Validity Requirements

An ISAAC record must satisfy three layers of validation before it can be persisted to the database. These rules are enforced by both the portal UI and the API.

### 7.1 Schema Validation (Structural)
The record must conform to the JSON Schema (`isaac_record_v1.json`). This enforces:
*   All required fields are present (`isaac_record_version`, `record_id`, `record_type`, `record_domain`, `source_type`, `timestamps`).
*   Field types are correct (strings, numbers, arrays, objects).
*   Enum-constrained fields use values from the controlled vocabulary.
*   `record_id` matches the ULID pattern (`^[0-9A-Z]{26}$`).
*   Timestamps are valid ISO 8601 date-time strings — placeholder text is rejected.

### 7.2 Vocabulary Validation (Semantic)
Field values governed by the controlled vocabulary (e.g., `system.technique`, `links.rel`, `assets.content_role`) must match the wiki-sourced vocabulary exactly. Ad-hoc or free-text values are rejected.

### 7.3 Integrity Validation (Scientific)
Hard semantic rules that enforce what constitutes a valid scientific record:

*   **Evidence records must contain at least one descriptor with a non-null value.** A record with all-null descriptor values is a template or facility description, not scientific evidence. Facility setup sheets, blank forms, and placeholder records are rejected at this stage.
*   **Descriptor timestamps must be real.** Placeholder strings like `"PLACEHOLDER"` or `"TBD"` in `generated_utc` are rejected.

### 7.4 What Is NOT a Valid Record

The following are common patterns that fail validation:

| Pattern | Why It Fails | What To Do Instead |
| :--- | :--- | :--- |
| **Facility setup template** (instruments, protocols, naming conventions, all descriptor values null) | No scientific claim is asserted — all descriptor values are null | Record actual measurement results with real descriptor values |
| **Blank form** with placeholder timestamps | `generated_utc` is not a valid ISO 8601 timestamp | Fill in real timestamps when data is generated |
| **Equipment inventory** (what instruments exist, where files are stored) | This is metadata about infrastructure, not interpreted scientific evidence | Store as facility documentation outside the record database |

**Rule**: Every record in the ISAAC database must represent a discrete quantum of *interpreted scientific knowledge* (the no-empty-claims test from 7.3).

## 8. Record Types

### Evidence
The default record type. Represents a completed measurement, calculation, or extraction that has produced scientific claims (descriptors). **Must** contain a `descriptors` block with at least one non-null value.

### Intent
A planned measurement, calculation, or synthesis that has **not yet been executed**. Intent records specify the full experimental or computational setup (sample, system, context, computation method) without descriptors. They enable pre-registration of computational experiments, calculation request queues, and reproducibility auditing.

**Validation**: Intent records may omit the `descriptors` block entirely. If descriptors are present, they represent target values or expected ranges, not measured results.

**Lifecycle**: An intent record produces an evidence record linked via `links.rel = "derived_from"`. Both records are immutable — the intent captures what was planned, the evidence captures what was obtained. If the plan is revised before execution, a new intent record is created and linked to the original via `links.rel = "follows"`.

**Agent reasoning contract**: Never treat descriptor values on intent records as established facts. Filter by `record_type` when aggregating descriptors — exclude `"intent"` from statistical analyses. Compare intent and evidence computation blocks to detect methodology drift.

### Synthesis
A record that aggregates or synthesizes information from multiple primary records into a higher-level conclusion. (Documentation forthcoming.)

## 9. Design Principles

1.  **Semantic Stability**: The schema definition is versioned and immutable once published.
2.  **Minimal Required Structure**: Optionality is maximized so authors fill in only what is scientifically meaningful, provided the core semantic contract is met.
3.  **Extensibility**: New domains or techniques can be added without breaking existing parsers.
4.  **Agentic Reasoning**: The structure prioritizes unambiguous key-value pairs and relationships over free-text descriptions, enabling autonomous agents to traverse the knowledge graph.
5.  **No Empty Claims**: A record exists to assert scientific findings. Infrastructure descriptions, blank templates, and equipment inventories belong outside the record database.

## Controlled Vocabulary

```yaml
source_type:
  description: "Origin of the data acquisition."
  values: [facility, laboratory, computation, literature, database, industrial]
record_domain:
  description: "Scientific domain of the record content."
  values: [characterization, performance, simulation, theory, derived]
record_type:
  description: "Fundamental nature of the record."
  values: [evidence, intent, synthesis]
```


## Grouping records with tags

`tags` (root-level, optional) is a free-form array of labels for grouping an arbitrary SET of records — a campaign, a material system, a study, an imported archive. A record may carry several (e.g. `["jcap-hte", "nifecoce-oer-screen"]`): it belongs to the broad archive AND a specific campaign. Finer sub-groupings are simply more specific tags — there is no rigid hierarchy to maintain.

**Convention:** lowercase, hyphenated, scoped — `org-topic-year` style (`jcap-hte`, `caltech-2014-oer`). Tags must have no leading/trailing whitespace and be unique within a record.

**Tags describe the data, never its use.** A tag names a dataset, a campaign, a material system, a facility or a publication (`jcap-hte`, `xu-2026-cuag-stripes`). A tag that names how the record is used (a benchmark case or item such as `case_3-LIT-0001`, a hypothesis) is rejected (`TAG_ENCODES_USE`); that bookkeeping lives with whatever uses the record.

The physical hierarchy of high-throughput data (which plate, which spot) stays in `sample.library.{plate_id, sample_no}`; tags are the human/agent-facing grouping on top. A record with at least one tag is considered grouped and does not raise the `NO_LINKS` advisory.
