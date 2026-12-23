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
*   **Simulation**: Every calculation, whatever it computes: an adsorption energy, a barrier, a simulated spectrum, a microkinetic rate.
*   **Theory**: A quantity or relationship that follows from a theoretical framework without a calculation being run, such as an analytical limit. Rare; a DFT energy is `simulation`.
*   **Derived**: A value computed from several other records (section 8, Synthesis).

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
| another lab's measurement, received from that lab and not taken from a paper | `experimental` | `laboratory`, `facility` or `industrial`, where it was made | that lab | |
| a measurement reported in a paper | `experimental` | `literature` | the authors' group | a citation asset with the DOI, `relation: source` |
| a calculation you ran | `computational` | `computation` | your group | `computation.method` |
| a calculation reported in a paper | `computational` | `literature` | the authors' group | `computation.method` as the paper states it; a citation asset, `relation: source` |
| a database entry | what the entry is | `database` | the group that produced the entry | an asset with `database_entry {database, entry_id}` |

A record that cites a paper without having taken its numbers from it (the experiment a calculation models, a method paper, the paper that reports the producer's own data) says so with the citation's `relation` (Assets). Numbers taken from a paper, its figures, tables, supplementary information or data repository make the record `literature`, whatever else it is, and the validator rejects a record that shows such an origin under another source type (`LITERATURE_SOURCE_UNDECLARED`, `CITATION_RELATION_UNDECLARED`).

`uploaded_by` is stamped by the server and records who deposited the record; it cannot say who produced the result. A calculation reported in a paper is still a calculation: it keeps `source_type: literature` and carries every calculation field.

**The fields that say "calculation" agree with each other.** A calculation has `system.domain: computational`, `context.environment: in_silico`, a model `sample.sample_form` (`slab_model`, `cluster_model`, `unit_cell`, `molecule_model`, `continuum_model`), `sample.material.provenance: theoretical` and a declared `computation.method`. A computational `system.technique` (`DFT`, `ab_initio_MD`, `classical_MD`, `kinetic_monte_carlo`, `microkinetic_modeling`, `machine_learning_potential`), `source_type: computation` and `record_domain: simulation` also say calculation. A measurement has `system.domain: experimental`, a physical sample form and a physical environment, each `not_reported` when the source does not say. A record whose fields point both ways is rejected, and the message names every field on each side (`DOMAIN_INCONSISTENT`).

Enforced at upload: `SYSTEM_DOMAIN_MISSING`, `DOMAIN_INCONSISTENT`, `COMPUTATION_METHOD_MISSING`, `COMPUTATION_METHOD_INCOMPLETE`, `PRODUCED_BY_MISSING`, `LITERATURE_CITATION_MISSING`, `LITERATURE_SOURCE_UNDECLARED`, `CITATION_RELATION_UNDECLARED`, `DATABASE_ENTRY_MISSING`. Intent records describe work that has not happened yet and are exempt. `CODE_OUTSIDE_METHOD` applies to every record type.

## 3. Core Entities

Every record must describe *what* is being studied and *how*:

*   **Sample**: The material being studied: its identity, physical form (`sample.sample_form`), composition, geometry and preparation. The sample can be anything: a powder, a metal foil, a single-crystal wafer, a thin film, a nanoparticle, an electrode, or the model of a calculation. An electrode's device properties live in the Sample block too; there is no separate Device block.
*   **Context**: The conditions the sample was under: the environment and the temperature always, and the reaction, the electrochemistry, the transport of reactants or the pressure when the science calls for them.
*   **System**: The hardware or software probing the sample (e.g., beamline endstation, potentiostat, DFT engine).

**Constraint**: Every evidence record describes its sample. The core is `material` and `sample_form`; a bare ex-situ spectrum of an arbitrary material needs nothing more. When the sample is an electrode, each device property has one home: geometric area and physical dimensions in `sample.geometry` (canonical key `geometric_area_cm2`), catalyst loading in `sample.composition` (canonical key `catalyst_loading_mg_cm2`), device tracking IDs in `sample.material.identifiers`.

## 4. Content Blocks

The scientific evidence is contained within composable content blocks. Every evidence record has Descriptors, the values; Measurement or Computation says what stands behind them:

*   **Measurement**: The observed data, how they were processed, and how good they are, e.g. an XRD, XPS or XAS scan of any material. A computed spectrum or curve is stored here too, marked as simulated.
*   **Computation**: The method of a calculation: method family, functional, code, settings. Never its results.
*   **Descriptors**: The interpreted knowledge claims extracted from either (see Section 5).

Multiple blocks may coexist. For example, a literature-derived record contains an **Assets** entry with `citation` metadata (there is NO top-level Literature block — the validator rejects it) alongside a **Descriptors** block carrying the claims extracted from that paper.

### `attribution`: who produced the result, and who deposited it

*   **`produced_by`**: (Object, **required on evidence records**, `PRODUCED_BY_MISSING`) Who **produced** the result: a measurement, a calculation or a
    curation pass alike. It needs a `group`, or an `organization` that names a real institution (the placeholders in `system.organization_placeholders`, such as `not_specified_in_source`, name none).
    *   **`group`**, **`organization`**, **`people`** (Array of names), **`contact`** (how to reach the producer, when they want to be reached).
    *   *Convention for `group`*: a PI's group is the PI's name as printed in the byline followed by "group" (`"Edward H. Sargent group"`; two PIs: `"David Sinton and Edward H. Sargent groups"`); a facility team, center or collaboration uses its own name (`"JCAP high-throughput experimentation"`, `"SUNCAT"`). For a paper, the group is the corresponding author's. Write the same producer the same way in every record: two spellings of one group count as two independent sources.
    *   *Constraint*: `organization` should use a canonical name from
        `system.organizations` in the [[Controlled-Vocabulary]], each of which carries its
        [ROR](https://ror.org) id. `SLAC` and `SLAC National Accelerator Laboratory` are one
        laboratory, and scoring them as two inflates how independent a body of evidence looks.
*   **`contributors`**: (Array, Optional; an evidence record without a `data_owner` draws the warning `NO_DATA_OWNER`) The people behind the record, one entry per person and role, so that each gets credit. One person with two roles has two entries. Being listed gives credit, not the right to edit the record.

    | Field | Meaning |
    |---|---|
    | `name` | (Required) The person, as they sign their work. |
    | `role` | (Required) `data_owner`: the PI, lab or authors whose data this is. `performed_measurement`: made the measurement, or ran the calculation. `performed_analysis`: reduced or analysed the data. `curated_record`: wrote the record. |
    | `affiliation` | Their institution. |
    | `orcid` | Their ORCID, as `0000-0002-1825-0097`. It tells two people of one name apart. |
    | `email` | Every ISAAC user can read it; give it only when the person wants to be contacted. |
    | `notes` | What the role does not say, e.g. "Built this record from the paper". |
*   **`uploaded_by`**: (String) Who deposited the record into ISAAC. The server writes it from the key used; a value sent with the record is ignored. It decides who may correct the record ([Query-API](Query-API#correcting-a-record)).

*Why producer and depositor are separate*: a curator depositing a hundred records from twenty groups
is **one uploader and twenty sources**, and only the second number says anything about
independence. Results from one group share method culture and systematic practice; see
[Ecosystem](Ecosystem#when-two-records-are-independent-evidence).

```json
"attribution": {
  "produced_by": {"group": "Example PI group", "organization": "University of Toronto"},
  "contributors": [
    {"name": "Example PI", "role": "data_owner"},
    {"name": "Example Curator", "role": "curated_record", "notes": "Built this record from the paper."}
  ]
}
```

### `timestamps`: when

Every time is a full date and time in UTC, `2026-06-11T14:30:00Z`. The validator rejects a date alone, a time without its zone, and a placeholder.

| Field | Meaning |
|---|---|
| `created_utc` | (**Required**) When this record was written. For a result from a paper it is the day the record was made; the paper's date is `citation.year` on its asset. |
| `acquired_start_utc`, `acquired_end_utc` | When the measurement or the calculation ran. Leave them out when you do not know them, as for most papers; never a guess and never the publication date. |
| `last_updated_utc` | When the content was last revised, written by whoever revises it. The repository also keeps its own time for every version (`GET /records/<id>/history`). |
| `revision_note` | Why it was last revised, in one sentence. The reason for an edit sent to the API goes in its `change_note`, which the history keeps with the version. |
| `split_operation` | For a record cut out of a larger one: the rule it was cut by, e.g. `one_record_per_sample_condition_measurement`. |
| `derived_from_record_id` | **Deprecated**: the record this one was cut out of. Kept so that stored records validate. New records never use it. If one sample or value really came from another, a `derived_from` link says so ([Links](Links)). |

### The root fields

| Field | What to write |
|---|---|
| `isaac_record_version` | The schema version, always `"1.05"`. |
| `record_id` | A new [ULID](https://github.com/ulid/spec): 26 uppercase letters and digits, generated once for this record. It never changes, also when the record is corrected, and it carries no meaning: never build it from a sample or a paper. |
| `record_type` | `evidence`, `intent` or `synthesis` (section 8). |
| `record_domain`, `source_type` | Section 2. |
| `tags` | Optional ([Tags](#tags-an-optional-convenience)). |

## 5. Descriptors

Descriptors are the primary machine-readable payload. They encode scientific meaning, not raw observables.
*   **Absolute Descriptors**: Intrinsic properties (e.g., "Edge Position = 8980.4 eV").
*   **Differential Descriptors**: Changes relative to a reference state (e.g., "Shift vs. Reference = +0.5 eV").

Every descriptor carries its **uncertainty**, or says that the source gives none (`{"basis": "not_reported"}`), and every block of descriptors says who or what generated it and when (`generated_by`, `generated_utc`; [Descriptors](Descriptors), section 6). Agents should reason over descriptors first and consult the full Measurement/Computation payload only for detailed inspection.

## 6. Assets

Assets are external digital objects referenced by URI. Only small text files travel inside the record, such as the inputs a reader needs to repeat a calculation ([Assets](Assets)).
*   **Raw Data Pointers**: URIs to immutable archives of instrument logs.
*   **Reduction Products**: URIs to full-resolution processed files (e.g., CSV, XDI) that are too large to embed.
*   **Processing Recipes**: URIs to the specific code/workflow versions used to generate the record.
*   **Sources**: The cited paper of a literature record, the entry of a database record.

## 7. Record Validity Requirements

An ISAAC record must satisfy three layers of validation before it can be persisted to the database. These rules are enforced by both the portal UI and the API.

### 7.1 Schema Validation (Structural)
The record must conform to the JSON Schema (`isaac_record_v1.json`): field types, terms from fixed lists, times as in section 4, and no field the schema does not know. The table says what a record must carry. The third column is what every record should carry and the validator does not yet ask for: such a record is accepted, and readers who search by that field never find it.

| Part | Rejected without it | Expected; its absence is accepted today |
|---|---|---|
| root | `isaac_record_version`, `record_id`, `record_type`, `record_domain`, `source_type`, `timestamps.created_utc` | |
| `descriptors` | on evidence, one output block with at least one descriptor; on each output block `label`, `generated_utc`, `generated_by`; on each descriptor `name`, `kind`, `source`, a `value` that is not null, `uncertainty` | the unit of every number (enforced for the canonical classes), `definition`, `relative_to` on a `differential` |
| `attribution` | on evidence, `produced_by` with a group or a real organization | a contributor who is the `data_owner` (warning) |
| `system` | on evidence, the block itself; whenever present, `domain` and `technique` | `facility`, and for a measurement `instrument` |
| `sample` | when present, `material` and `sample_form` | the block itself on evidence; `material.name`, `material.formula`; `material.provenance` (warning on a measurement) |
| `context` | when present, `environment` and `temperature_K`; on performance, `reaction`, and for electrochemistry the operating condition and the cell ([Context](Context)) | the block itself on evidence |
| `measurement` | when present, `series` (it may be empty) and `qc.status`; on each series `series_id`, `independent_variables` and `channels`, each axis with `name` and `unit`, each channel with `name`, `unit` and `role` | the data behind a value you measured |
| `computation` | on a calculation, `method.family`, `method.code` and what the family adds ([Computation](Computation)) | the settings the source states |
| `assets` | on each asset `asset_id`, `content_role`, `uri`, `sha256`; the cited paper of a `literature` record; the entry of a `database` record | |
| `links` | on each link `rel`, `target`, `basis` | nothing: most records have no link |
| `tags` | nothing | nothing: optional |

Whatever a record does say must agree with itself: on a calculation every field that says "calculation" does so (section 2).

### 7.2 Vocabulary Validation (Semantic)
Field values governed by the controlled vocabulary (e.g., `system.technique`, `links.rel`, `assets.content_role`) must match the controlled vocabulary exactly (`data/vocabulary.json`, printed at the end of each block's page). Ad-hoc or free-text values are rejected.

### 7.3 Integrity Validation (Scientific)
Hard semantic rules that enforce what constitutes a valid scientific record:

*   **An evidence record holds at least one value, and no descriptor has a null value.** A record without values is a template or facility description, not scientific evidence. Facility setup sheets, blank forms, and placeholder records are rejected at this stage.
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
The default record type. Represents a completed measurement, calculation, or extraction that has produced scientific claims (descriptors). **Must** contain a `descriptors` block with at least one value.

### Intent
A planned measurement, calculation, or synthesis that has **not yet been executed**. Intent records specify the full experimental or computational setup (sample, system, context, computation method) without descriptors; their `source_type` says where the work will be done. They enable pre-registration of computational experiments, calculation request queues, and reproducibility auditing.

**Validation**: Intent records may omit the `descriptors` block entirely. If descriptors are present, they represent target values or expected ranges, not measured results.

**Lifecycle**: When the plan is carried out, the result is a new evidence record that links to the intent record with `derived_from`. Leave the intent record as it was: it says what was planned, the evidence says what was obtained. If the plan is revised before execution, write a new intent record and link it to the original with `follows`. A measurement that has not run yet has `measurement.qc.status: pending`.

**Agent reasoning contract**: Never treat descriptor values on intent records as established facts. Filter by `record_type` when aggregating descriptors — exclude `"intent"` from statistical analyses. Compare intent and evidence computation blocks to detect methodology drift.

### Synthesis
A value computed from other records of the repository: the most stable surface termination at each potential, read from the energies of several calculations; an activation energy fitted to the rates of several records. Its `record_domain` is `derived`.

*   **It names what it was computed from**: one `derived_from` link to each record it used. If a value rests on numbers that are not in the repository, store those first.
*   **It says how**: the calculation in words in `descriptors.outputs[].method`, the script as an asset.
*   **It holds a value, with its uncertainty**, like any descriptor. A review, a conclusion, a mechanism or a ranking of hypotheses is not a synthesis record; it is no record at all (section 1).
*   **Reading it**: the numbers under a synthesis are already in the records it links to. Leave synthesis records out when you count results or judge independence. The rules that apply to evidence records only (Validation-Rules) are not checked on it.

## 9. Design Principles

1.  **Semantic Stability**: A field keeps its meaning. The schema grows by adding fields and terms; a field that is replaced stays valid, marked deprecated, so that stored records keep their meaning and are never rejected later.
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


## Tags: an optional convenience

`tags` is a short list of labels an owner may put on a record, so that people and agents can pull out a set that no other field names. A record without tags is complete. No rule asks for them, and nothing is judged by them.

**First look for the field that already does it.** It is filled in on every record and nobody has to agree on a spelling:

| To find | Use |
|---|---|
| every record of one paper | `GET /records?study=<DOI>` |
| every record of one specimen, group or institution | `sample_id=`, `lab=`, `organization=` |
| a reaction, a technique, a material, a method | the fields `context.reaction.name`, `system.technique`, `sample.material`, `computation.method` |

A tag that only repeats one of these (`XAS`, `PBE`, `co2rr`) adds nothing.

**A useful tag names a set**: a campaign or a dataset (`jcap-hte`), the samples of one study under a name people remember (`xu-2026-cuag-stripes`), a material system that many names and formulas describe (`mos2`). One to three are enough. A record may belong to a broad set and a narrow one; the narrow one is simply a more specific tag.

**How to write one**: lowercase, with hyphens, no spaces, and clear on its own: `co` could be carbon monoxide or cobalt. Look at the tags in use before making a new one ([Query-API](Query-API#tags)), since a second spelling splits the set. The validator rejects a tag that starts or ends with a space and a tag written twice on one record; the rest is convention.

**A tag describes the data, never its use.** One that names how the record is used (a benchmark case or item such as `case_3-LIT-0001`, a hypothesis) is rejected (`TAG_ENCODES_USE`); that bookkeeping lives with whatever uses the record.

**Tags belong to the record's owner.** Do not ask others to change theirs to fit yours.

The physical hierarchy of high-throughput data (which plate, which spot) stays in `sample.library.{plate_id, sample_no}`.
