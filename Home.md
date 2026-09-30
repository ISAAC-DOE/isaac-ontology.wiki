# ISAAC AI-Ready Records

## Definition

An ISAAC record is a standardized unit of **interpreted scientific knowledge**. It captures the essential scientific meaning extracted from an experiment, calculation, or analysis, structured specifically for machine reasoning.

Crucially, a record is **not** a raw data archive. It does not replace the raw detector outputs, time-series logs, or binary instrument files generated during acquisition. Instead, the record serves as the semantic layer that sits above raw data, encapsulating:
1.  **Context**: The physical system, experimental conditions, and intent.
2.  **Provenance**: The exact origin of the information.
3.  **Interpretation**: Reduced data payloads and discrete performance metrics.
4.  **Pointers**: Explicit references to the underlying raw data stored in external repositories.

As stable, versioned interfaces, records are built for long-term comparison and reuse across evolving experimental campaigns.

Concretely, one record holds **one result**: one sample or one model, one measurement or one calculation, one set of conditions, the values it produced, and its source. Read [What an ISAAC record is](Record-Granularity) before writing any record, by hand or with an agent.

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
*   **Strict Typing**: Numerical values are always paired with explicit units.
*   **Enums**: Categorical fields (e.g., `record_domain`, `system.technique`) draw from controlled vocabularies to prevent ambiguity.
*   **Descriptors**: Interpreted features (e.g., `edge_position` for a spectrum, `onset_potential` for a voltammogram) are first-class, enabling direct ML training without bespoke pre-processing.

## Intended Usage

This standard is intended for use by facility staff, data scientists, and autonomous agents to:
1.  **Publish** reduced experimental outcomes in real-time during facility runs.
2.  **Ingest** legacy data from literature for historical benchmarking.
3.  **Train** surrogate models across measurement, computation, and literature in one schema.
4.  **Drive** autonomous experimental loops by providing structured feedback on prior iterations.


## Current state (2026-06-13, schema v1.05 (June 2026 revision))

*   Three designated open namespaces (`sample.composition`, `sample.geometry`, `system.configuration`); all other blocks locked with teaching rejections
*   Validation: errors / warnings / info tiers at a single chokepoint (all ingestion doors identical); CI battery on every PR
*   Key pages: [Schema-Architecture](Schema-Architecture) (generated from schema), [Constraint-Matrix](Constraint-Matrix) (every rule × scope × tier), [Controlled-Vocabulary](Controlled-Vocabulary), [Validation-Rules](Validation-Rules), [Query-API](Query-API), [Context — The Potential Contract](Context)


## Reading paths (start here)

> Truth order: `schema/isaac_record_v1.json` > `data/vocabulary.json` > wiki prose. Generated sections (marked) are provably synced.

| Your task | Read (in order) | ~tokens |
|---|---|---|
| **Author a record (people and agents)** | [What an ISAAC record is](Record-Granularity) (agents: `GET /portal/api/contract`, the same rules as data) → [Write-Your-First-Record](Write-Your-First-Record) → your block page's generated vocabulary | ~5k |
| **Query the database** | [Query-API](Query-API) (incl. cookbook) | ~2k |
| **Understand the structure** | [Schema-Architecture](Schema-Architecture) (generated diagram + 10-block table) | ~1.5k |
| **Place a field correctly** | [Context](Context) Potential Contract + block one-line rules | ~2k |
| **Know what gets rejected (one table)** | [Constraint-Matrix](Constraint-Matrix) (every rule × scope × tier, generated) | ~1.5k |
| **See the warning/error codes** | [Validation-Rules](Validation-Rules) (codes + doctrine) | ~1.5k |
