# Measurement Definition v1.05

## 1. Definition

The **Measurement Block** is a semantic container representing a quantitative observation of a physical system. It encapsulates the *interpreted outcome* of an experimental or computational procedure, decoupling the scientific result from the specific detectors, hardware protocols, or file formats used to acquire it.

The simplest Measurement block is completely general: a single ex-situ scan of an arbitrary sample — one independent variable, one `primary_signal` channel, and `qc.status = valid` — is a complete, first-class Measurement, with no electrochemistry or simulation involved. The same block also serves as the shared abstraction for both **Experiment** and **Simulation** (the comparison story is detailed in Section 5).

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
    *   `unit`: (String) e.g., "mu_normalized", "mA/cm2".
    *   `role`: (Enum) **Closed Vocabulary** (see the generated Controlled Vocabulary section below).
    *   **`values`**: (List<Number>, Optional) The curated data vector.

**Unit Rule**: `unit` values must come from a shared unit vocabulary. Enforcement may be soft in v1.05, but hard in v1.x. Free-text units remain semantically invalid even if temporarily tolerated. Unit strings are semantic identifiers, not display labels.

**Invariance Rule**: `measurement.series` must be invariant under reprocessing of the same raw data; changes in reduction parameters or algorithms create a new record, not a new series.

#### `series[].conditions` (open namespace) — the per-series operating point

Each series entry may carry an optional `conditions` object recording the operating point *for that series* (distinct from the record-level `context`, which holds the conditions shared by the whole record). It is **open** — the validator accepts any key — so it adapts to any technique. This is the most-used open namespace in the corpus; the recurring keys (counts of 678) are:

| Key | Count | Notes |
|---|---|---|
| `control_mode` | 305 | per-series acquisition mode |
| `electrolyte_name`, `electrolyte_concentration_M` | 292 | EC series condition |
| `feed_gas_composition` | 254 | EC/gas-feed series |
| `potential_setpoint_V` / `..._V_vs_RHE` | ~100 | the applied point for this series |

Reuse these spellings rather than inventing synonyms. **Do not** use `current_density_mA_cm-2` (deprecated unit grammar → `mA/cm2`) or `actual_iR_corrected_potential_V_vs_RHE` (the canonical home for a derived RHE potential is `context.electrochemistry.potential_vs_RHE`, the Potential Contract). For a non-EC technique, put that technique's per-series setpoints here with descriptive keys (e.g. a temperature point in a variable-T XRD scan).

### 3.2 `measurement.processing`
Describes the reduction steps applied to transform raw data into the reported payload.
*   **`steps`**: (List<Enum>) Atomic processing steps applied, in order. Using atomic steps instead of compound strings avoids combinatorial explosion and enables precise querying (e.g., "find all records with iR_correction").
    *   Values come from the `measurement.processing.steps` controlled vocabulary (see the generated Controlled Vocabulary section below for the full authoritative list, which spans spectroscopy, electrochemistry, crystallography, and literature-mining pipelines).
*   **`recipe_link`**: (Link) Pointer to the `processing_script` or `workflow_recipe` Asset.

**Migration Note**: The former `processing.type` field used compound strings like `"averaged_background_subtracted_normalized_spectrum"`. New records should use `processing.steps` with atomic values instead. Existing records with `processing.type` remain valid but should be migrated.

### 3.3 `measurement.qc`
Structured flags indicating the validity of the observation.
*   **`status`**: (Enum) `valid`, `compromised`, `failed`, `pending` (pending = intent record awaiting execution). See the generated Controlled Vocabulary section below for the authoritative list.
*   **`evidence`**: (String) e.g., "Saturation observed at peak".
*   **Attachment Levels**:
    1.  **Measurement-level**: Global validity of the entire block.
    2.  **Series-level**: Validity of one observable series.
    3.  **Channel-level**: Validity of a specific signal channel.
*   **Note**: QC attachment levels are conceptual, not structural; v1.05 does not require separate QC objects per channel or series.
*   **Precedence Rule**: Channel QC overrides Series QC, which overrides Measurement QC.

## 4. Prohibitions

To maintain semantic stability, the Measurement block **must not contain**:

1.  **Raw/Bulk Data**: Massive raw binary dumps or instrument logs belong in **Assets**. However, **Production-Level Data** (the final, curated, normalized vectors) **must** be embedded in `measurement.series` via the `values` field to enable immediate AI usage.
2.  **Environmental Variables**: Temperature setpoints, Pressure, or Feed rates belong in **Context**.
3.  **Instrument Configuration**: Detector settings, Monochromator crystals, or Slit sizes belong in **System**.
4.  **Scientific Claims**: "Peak position = 8980 eV" is a **Descriptor**. The Measurement block contains the data itself.
5.  **Derived Quantities**: Faradaic efficiencies, turnover frequencies, selectivities, and other values calculated from raw observables are **Descriptors**, not Measurements. Only the raw observables from which they were derived (e.g., current vs time, GC concentrations in ppm, HPLC peak areas) belong in `measurement.series`. See the Faradaic Efficiency guidance under Example 2b for the one narrow exception (multi-point FE traces).

### 4.1 Literature Records and Empty Series

When `source_type = "literature"`, raw measurement data is typically not available from the publication. In this case:

*   `measurement.series` **may be empty** (`[]`). The record remains valid because the scientific claims are fully captured in the `descriptors` block.
*   `measurement.processing.steps` should still record the analysis steps used by the original authors, using atomic vocabulary values (e.g., `["gc_analysis", "hplc_analysis", "fe_calculation"]`), providing provenance for how the descriptors were derived.
*   `measurement.qc` should reference the peer-review status and any visible quality indicators (e.g., error bars in figures).

This is not limited to electrochemistry: an ex-situ literature XRD or XPS claim is the same case — `series = []`, with the descriptors carrying the conclusions (e.g., `phase_fraction`, `binding_energy`).

## 5. Shared Abstraction for Comparison

**Rule**: Experiment and Simulation must share the same `measurement.series` abstraction.
*   An experimental XAS spectrum and a simulated XAS spectrum must both define an `independent_variables` of "energy" (eV) and an "absorption" channel in `mu_normalized`.
*   This isomorphism enables agents to automatically overlay and compare theoretical predictions with experimental reality.

## 6. Minimal Examples

### Example 1: Experimental XAS
```json
"measurement": {
  "processing": { "steps": ["spectrum_merging", "calibration"] },
  "series": [
    {
      "series_id": "merged_spectrum",
      "independent_variables": [
        { "name": "incident_energy", "unit": "eV" }
      ],
      "channels": [
        { "name": "absorption", "unit": "mu_normalized", "role": "primary_signal" },
        { "name": "i0_monitor", "unit": "counts", "role": "auxiliary_signal" }
      ]
    }
  ],
  "qc": { "status": "valid" }
}
```

### Example 2: Electrochemistry Polarization
```json
"measurement": {
  "processing": { "steps": ["iR_correction"] },
  "series": [
    {
      "series_id": "cv_cycle_3",
      "independent_variables": [
        { "name": "potential", "unit": "V_RHE" }
      ],
      "channels": [
        { "name": "current_density", "unit": "mA/cm2", "role": "measured_response" },
        { "name": "time", "unit": "s", "role": "auxiliary_signal" }
      ]
    }
  ],
  "qc": { "status": "valid" }
}
```

### Example 2b: CO2RR Performance (Chronoamperometry + GC)
```json
"measurement": {
  "processing": {
    "steps": ["gc_analysis", "fe_calculation"],
    "recipe_link": { "rel": "processing_recipe", "target": "workflow://co2rr_fe_calculator/v3.0" }
  },
  "series": [
    {
      "series_id": "chronoamperometry_trace",
      "independent_variables": [
        { "name": "time", "unit": "s", "values": [0, 600, 1200, 1800, 2400, 3000, 3600] }
      ],
      "channels": [
        { "name": "current_density", "unit": "mA/cm2", "role": "measured_response",
          "values": [-150.1, -150.3, -150.8, -150.5, -150.2, -150.5, -150.4] },
        { "name": "potential_readback", "unit": "V_RHE", "role": "control_readback",
          "values": [-1.0, -1.0, -1.0, -1.0, -1.0, -1.0, -1.0] }
      ]
    },
    {
      "series_id": "gas_chromatography_samples",
      "independent_variables": [
        { "name": "injection_time", "unit": "s", "values": [900, 1800, 2700, 3600] }
      ],
      "channels": [
        { "name": "co_concentration", "unit": "ppm", "role": "measured_response",
          "values": [450, 455, 448, 452] },
        { "name": "ethylene_concentration", "unit": "ppm", "role": "measured_response",
          "values": [1200, 1250, 1240, 1260] }
      ]
    }
  ],
  "qc": { "status": "valid", "evidence": "Stable current within 5% over hold duration." }
}
```

**Guidance: Faradaic Efficiency in Measurement vs Descriptors**

Faradaic efficiency values are **derived quantities** — calculated from raw GC/HPLC concentrations and electrochemical charge. They are scientific conclusions, not raw observables, so they belong in the **Descriptors** block (per Prohibition #5 and the laboratory/literature split in Section 4.1). `measurement.series` holds only the raw observables they were derived from.

The one exception:

*   **FE traces (ADR-001, 2026-06-13)**: a multi-point FE-vs-time or FE-vs-potential trace MAY be stored in `measurement.series`, but the channel role MUST be `"derived_signal"` (never `"measured_response"` — FE is not directly measured), channel names MUST use canonical product tokens (`faradaic_efficiency.C2H4`), and the steady-state/representative FE value MUST still appear as a descriptor (the queryable claim).
*   **Prohibited**: a single-point series channel duplicating an FE descriptor.

### Example 3: Simulated XAS
```json
"measurement": {
  "processing": { "steps": ["broadening", "energy_alignment"] },
  "series": [
    {
      "series_id": "computed_k_edge",
      "independent_variables": [
        { "name": "energy", "unit": "eV" }
      ],
      "channels": [
        { "name": "absorption_cross_section", "unit": "arb", "role": "simulated_observable" }
      ]
    }
  ],
  "qc": { "status": "valid" }
}
```

## 7. Design Intent

The Measurement block defines **what was observed**, not **what it means** (Descriptors) and not **how it was executed** (System/Context). That single boundary is the whole job of the block.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`measurement.processing.publication_extraction_steps`** — Processing steps that mean the record's numbers were extracted from a publication. A record carrying one is source_type literature (LITERATURE_SOURCE_UNDECLARED).
```
digitized_from_published_figure, user_verified_digitization_rules
```

**`measurement.processing.steps`** — Atomic processing steps applied to transform raw data into the reported payload. Use a list of steps instead of compound strings. Extended 2026-06-11 with literature-mining pipeline steps (figure digitization, verification, record splitting).
```
background_correction, averaging, normalization, calibration, iR_correction, steady_state_extraction, gc_analysis, hplc_analysis, nmr_analysis, icpms_quantification, fe_calculation, spectrum_merging, energy_alignment, broadening, digitized_from_published_figure, user_verified, manual_record_split, user_verified_digitization_rules, duplicate_condition_deduplication, energy_referencing, thermodynamic_summation, rietveld_refinement, exafs_fitting, linear_combination_fitting, peak_fitting, equivalent_circuit_fitting, article_style_replot_checked, overlay_comparison_checked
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
