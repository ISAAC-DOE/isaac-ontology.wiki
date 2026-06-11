# ISAAC AI-Ready Record Model

## 1. Definition

An **ISAAC Record** is a stable, versioned unit of interpreted scientific knowledge. It captures a discrete quantum of scientific evidence—whether experimental, computational, or theoretical—structured specifically for meaningful exchange between automated systems.

A record represents one coherent, interpreted unit of scientific evidence, distinct from a single raw scan or an entire experimental campaign.

Records are designed to be:
*   **Comparable**: A "Performance" record from a synchrotron facility is structurally identical to one from a benchtop lab or a simulation.
*   **Ingestible**: AI agents can reason over the record content without requiring ad hoc data cleaning or file parsing.
*   **Traceable**: Every record maintains precise provenance and chain of custody back to its origin.

**Note**: Raw data (e.g., detector logs, binary files) is **external** to the record. The record contains only the interpreted meaning and pointers to the raw assets.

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

## 3. Core Entities

Every record must describe *what* is being studied and *how*:

*   **Sample**: The material being studied, including its identity, physical form, composition, and geometry (e.g., "Cu nanoparticles on GDE, 1.5 mg/cm2, 1 cm2 area"). Electrode and device properties (geometric area, catalyst loading, electrode type) are part of the Sample block — see `sample.geometry` and `sample.composition`.
*   **System**: The hardware or software probing the sample (e.g., beamline endstation, potentiostat, DFT engine).

**Constraint**: The Sample block must be present for all evidence records. Device-level properties have one home each: geometric area and physical dimensions in `sample.geometry` (canonical key `geometric_area_cm2`), catalyst loading in `sample.composition` (canonical key `catalyst_loading_mg_cm2`), device tracking IDs in `sample.material.identifiers` — there is no separate Device block.

## 4. Content Blocks

The scientific evidence is contained within three logically distinct but composable blocks. At least one must be present:

*   **Measurement**: Quantitative observations from physical instruments (used by Facility/Laboratory sources).
*   **Computation**: Parameters and outputs from numerical simulations (used by Computation source).
*   **Literature**: Bibliographic metadata and extraction context (used by Literature source).

Multiple blocks may coexist. For example, a literature-derived record contains an **Assets** entry with `citation` metadata (there is NO top-level Literature block — the validator rejects it) alongside a **Descriptors** block carrying the claims extracted from that paper.

## 5. Descriptors

Descriptors are the primary machine-readable payload. They encode scientific meaning, not raw observables.
*   **Absolute Descriptors**: Intrinsic properties (e.g., "Edge Position = 8980.4 eV").
*   **Differential Descriptors**: Changes relative to a reference state (e.g., "Shift vs. Reference = +0.5 eV").

Descriptors are the preferred surface for autonomous agentic reasoning, with full payloads serving as supporting context when detailed inspection is required. Descriptors must always include **provenance** (who/what generated them) and **uncertainty** (strict error bars).

## 6. Assets

Assets are external digital objects linked to the record. They ensure reproducibility without bloating the semantic graph.
*   **Raw Data Pointers**: URIs to immutable archives of instrument logs.
*   **Reduction Products**: URIs to full-resolution processed files (e.g., CSV, XDI) that are too large to embed.
*   **Processing Recipes**: URIs to the specific code/workflow versions used to generate the record.

## 7. Record Validity Requirements

An ISAAC record must satisfy three layers of validation before it can be persisted to the database. These rules are enforced by both the portal UI and the API.

### 7.1 Schema Validation (Structural)
The record must conform to the JSON Schema (`isaac_record_v1.json`). This enforces:
*   All required fields are present (`record_id`, `record_type`, `record_domain`, `source_type`, `timestamps`).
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

**Rule**: Every record in the ISAAC database must represent a discrete quantum of *interpreted scientific knowledge*. If you can remove all descriptors and the record still "makes sense," it is not an evidence record — it is documentation.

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
2.  **Minimal Required Structure**: Optionality is maximized to prevent "schema fatigue," provided the core semantic contract is met.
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
