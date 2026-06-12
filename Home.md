# ISAAC AI-Ready Records

## Definition

An ISAAC record is a standardized unit of **interpreted scientific knowledge**. It captures the essential scientific meaning extracted from an experiment, calculation, or analysis, structured specifically for machine reasoning.

Crucially, a record is **not** a raw data archive. It does not replace the raw detector outputs, time-series logs, or binary instrument files generated during acquisition. Instead, the record serves as the semantic layer that sits above raw data, encapsulating:
1.  **Context**: The physical system, experimental conditions, and intent.
2.  **Provenance**: The exact origin of the information.
3.  **Interpretation**: Reduced data payloads and discrete performance metrics.
4.  **Pointers**: Explicit references to the underlying raw data stored in external repositories.

ISAAC records are stable, versioned interfaces intended for long-term comparison and reuse across evolving experimental campaigns.

## Design Philosophy

The ISAAC record model is designed to solve the "n+1" integration problem in scientific AI. Rather than training models on heterogeneous file formats from dozens of instruments, AI agents interact with a single, uniform representation of scientific knowledge.

### 1. Distinction from Raw Data
Raw data is ephemeral, voluminous, and instrument-specific. Scientific knowledge is persistent, condensed, and domain-specific. ISAAC records enforce this separation by excluding raw data streams by design.
*   **Raw Data**: High-frequency detector logs, full camera frames, uncorrected spectral scans. Stored in immutable facility archives.
*   **Record**: Averaged spectra, calculated reaction rates, phase identifications. Stored in a searchable, queryable document repository.

Records reference raw data via **Asset URIs**, ensuring traceability without semantic bloat.

### 2. Semantic Consistency Across Sources
Scientific reality does not depend on the acquisition method. A catalytic turnover frequency (TOF) has the same physical meaning whether it is measured at a synchrotron beamline, observed in a benchtop reactor, computed via Density Functional Theory (DFT), or extracted from a table in a 1990 journal article.

The ISAAC model treats these sources as orthogonal to the scientific domain. A single "Performance" record structure can represent data from:
*   **Facility Experiments**: Large-scale characterization.
*   **Laboratory Experiments**: Benchtop measurements.
*   **Computations**: Simulation outputs.
*   **Literature**: Curated historical data.

This architecture enables seamless cross-interrogation. An AI agent can query for "Cu catalysts with Faradaic Efficiency > 50%" and retrieve results from current experiments, past literature, and predictive simulations in a single pass.

### 3. AI-Driven Reasoning
Records are primarily optimized for algorithmic consumption while remaining human-inspectable.
*   **Strict Typing**: Numerical values are always paired with explicit units.
*   **Enums**: Categorical fields (e.g., `measurement_type`) use controlled vocabularies to prevent ambiguity.
*   **Descriptors**: High-level features (e.g., "coordination number", "onset potential") are first-class citizens, enabling direct training of ML models without complex pre-processing pipelines.

## Intended Usage

This standard is intended for use by facility staff, data scientists, and autonomous agents to:
1.  **Publish** reduced experimental outcomes in real-time during facility runs.
2.  **Ingest** legacy data from literature for historical benchmarking.
3.  **Train** surrogate models on harmonized datasets spanning multiple modalities.
4.  **Drive** autonomous experimental loops by providing structured feedback on prior iterations.


## Current state (2026-06-13, schema v1.05 (June 2026 revision))

*   16 of 17 sub-blocks locked with teaching rejections; 3 designated open namespaces
*   Validation: errors / warnings / info tiers at a single chokepoint (all ingestion doors identical); CI battery on every PR
*   Key pages: [Schema-Architecture](Schema-Architecture) (generated from schema), [Controlled-Vocabulary](Controlled-Vocabulary), [Validation-Rules](Validation-Rules), [Query-API](Query-API), [Context — The Potential Contract](Context)


## Reading paths (start here)

> Truth order: `schema/isaac_record_v1.json` > `data/vocabulary.json` > wiki prose. Generated sections (marked) are provably synced.

| Your task | Read (in order) | ~tokens |
|---|---|---|
| **Author a record** | [Write-Your-First-Record](Write-Your-First-Record) → your block page's generated vocabulary | ~3k |
| **Query the database** | [Query-API](Query-API) (incl. cookbook) | ~2k |
| **Understand the structure** | [Schema-Architecture](Schema-Architecture) (generated diagram + 9-block table) | ~1.5k |
| **Place a field correctly** | [Context](Context) Potential Contract + block one-line rules | ~2k |
| **Know what gets rejected** | [Validation-Rules](Validation-Rules) (tiers + warning codes) | ~1.5k |
