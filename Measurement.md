# Measurement Definition v1.05

## 1. Definition

The **Measurement Block** is a semantic container representing a quantitative observation of a physical system. It encapsulates the *interpreted outcome* of an experimental or computational procedure, decoupling the scientific result from the specific detectors, hardware protocols, or file formats used to acquire it.

It serves as the shared abstraction for both **Experiment** and **Simulation**, enabling direct quantitative comparison (e.g., Simulated Spectrum vs Experimental Spectrum).

## 2. Role and Scope

### 2.1 Role
The role of the Measurement block is to provide a machine-readable, physically meaningful report of the scientific outcome. It acts as a normalization layer, transforming instrument-specific raw data into domain-specific scientific quantities.

### 2.2 Separations
*   **Distinct from Acquisition**: It does not describe *where* the data came from (Sources/Assets).
*   **Distinct from Sample**: It does not describe *what* was measured (Sample Identity).
*   **Distinct from System**: It does not describe *with what instrument* it was measured (System Configuration).
*   **Distinct from Descriptors**: It describes the **Observed Signal** (data), not the **Claim** (conclusion).

**Normative Rule**: The Measurement block contains only **Interpreted Observables**—quantities that have been reduced, calibrated, or averaged to have physical meaning.

## 3. Normative Object Structure

The Measurement block must adhere to the following structure:

```json
"measurement": {
  "series": [ ... ],
  "processing": { ... },
  "qc": { ... }
}
```

### 3.1 `measurement.series` (Mandatory)
The `series` array defines the observable schema (axes + signals), not experimental repetition, sequencing, or iteration.
*   **Definition**: `series` describes the *shape* and *semantics* of the result (e.g., "This is an Energy vs Absorption dataset").
*   **Constraint**: Repeated cycles, time steps, or modulation phases are **not** separate series entries. Experimental repetition, cycling, or stepping is represented via **Assets** (array instances) and **Context** (temporal or state alignment), not by duplicating series entries.

Each entry in `series` represents a coherent dataset and must contain:

*   **`series_id`**: (String, Required) Unique identifier for this data series.
*   **`independent_variables`**: (List<Object>, Required) Defines the domain.
    *   *Constraint*: v1.05 recommends exactly one, but allows multiple. Order is meaningful (primary axis first).
    *   `name`: (String) e.g., "energy", "time".
    *   `unit`: (String) e.g., "eV", "s".
    *   *Example (2D)*: `[{"name": "energy", "unit": "eV"}, {"name": "delay", "unit": "ps"}]` for time-resolved spectra.
    *   **`values`**: (List<Number>, Optional) The curated data vector.
*   **`channels`**: (List<Object>, Required) Defines the dependent variables.
    *   `name`: (String) e.g., "absorption", "current_density".
    *   `unit`: (String) e.g., "mu", "mA/cm2".
    *   `role`: (Enum) **Closed Vocabulary** (see Section 4).
    *   **`values`**: (List<Number>, Optional) The curated data vector.

**Unit Rule**: `unit` values must come from a shared unit vocabulary. Enforcement may be soft in v1.05, but hard in v1.x. Free-text units remain semantically invalid even if temporarily tolerated. Unit strings are semantic identifiers, not display labels.

**Invariance Rule**: `measurement.series` must be invariant under reprocessing of the same raw data; changes in reduction parameters or algorithms create a new record, not a new series.

### 3.2 `measurement.processing`
Describes the reduction steps applied to transform raw data into the reported payload.
*   **`steps`**: (List<Enum>) Atomic processing steps applied, in order. Using atomic steps instead of compound strings avoids combinatorial explosion and enables precise querying (e.g., "find all records with iR_correction").
    *   Spectroscopy: `background_correction`, `averaging`, `normalization`, `calibration`, `spectrum_merging`, `energy_alignment`, `broadening`.
    *   Electrochemistry: `iR_correction`, `steady_state_extraction`, `gc_analysis`, `hplc_analysis`, `nmr_analysis`, `icpms_quantification`, `fe_calculation`.
*   **`recipe_link`**: (Link) Pointer to the `processing_script` or `workflow_recipe` Asset.

**Migration Note**: The former `processing.type` field used compound strings like `"averaged_background_subtracted_normalized_spectrum"`. New records should use `processing.steps` with atomic values instead. Existing records with `processing.type` remain valid but should be migrated.

### 3.3 `measurement.qc`
Structured flags indicating the validity of the observation.
*   **`status`**: (Enum) `valid`, `compromised`, `failed`.
*   **`evidence`**: (String) e.g., "Saturation observed at peak".
*   **Attachment Levels**:
    1.  **Measurement-level**: Global validity of the entire block.
    2.  **Series-level**: Validity of one observable series.
    3.  **Channel-level**: Validity of a specific signal channel.
*   **Note**: QC attachment levels are conceptual, not structural; v1.05 does not require separate QC objects per channel or series.
*   **Precedence Rule**: Channel QC overrides Series QC, which overrides Measurement QC.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`measurement.processing.steps`** — Atomic processing steps applied to transform raw data into the reported payload. Use a list of steps instead of compound strings. Extended 2026-06-11 with literature-mining pipeline steps (figure digitization, verification, record splitting).
```
background_correction, averaging, normalization, calibration, iR_correction, steady_state_extraction, gc_analysis, hplc_analysis, nmr_analysis, icpms_quantification, fe_calculation, spectrum_merging, energy_alignment, broadening, digitized_from_published_figure, user_verified, manual_record_split, user_verified_digitization_rules, duplicate_condition_deduplication, energy_referencing, thermodynamic_summation, rietveld_refinement, article_style_replot_checked, overlay_comparison_checked
```

**`measurement.qc.status`** — Quality control status of the measurement. pending = intent records awaiting execution.
```
valid, compromised, failed, pending
```

**`measurement.series.channels.role`** — Semantic role of a data channel.
```
primary_signal, measured_response, simulated_observable, derived_signal, auxiliary_signal, control_readback, quality_monitor
```

<!-- END GENERATED:vocab -->
