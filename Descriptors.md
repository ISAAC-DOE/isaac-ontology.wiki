# Descriptors Definition

## 1. Conceptual Framing

A **Descriptor** is a discrete scientific claim extracted from a record. A descriptor represents an asserted scientific claim, not a raw or intermediate observation. It represents interpreted knowledge—a property, a classification, or a derived parameter—that is decoupled from the raw data used to generate it.

Descriptors are distinct from metadata. Metadata describes context (temperature, date); Descriptors assert findings (band gap, reaction rate, phase identity).

**Rule**: If a quantity can be directly used in reasoning, comparison, or modeling without further processing, it belongs in a descriptor.

**Claim Grounding**: Every descriptor implicitly asserts a claim grounded in either the current record’s Measurement or an explicit cross-record reference. Descriptors must not exist without a grounding path, even if that path is implicit.
*   **Grounding Pathways**: Satisfied by (1) Implicit grounding in the current record's **Measurement** (default), (2) Explicit grounding via cross-record references (`relative_to`, `reference_target`), or (3) Imported grounding when `source = imported` (e.g., literature).
*   **Note**: Grounding does not require a pointer to raw data, only to an interpreted Measurement context.

Descriptors are the primary unit of belief used by autonomous agents. Payloads support inspection; descriptors support reasoning. Descriptors **MUST NOT** duplicate raw vectors or payload data.

## 2. Descriptor Envelope

Every descriptor must adhere to a strict structural envelope. The following fields are **mandatory**:

*   `name`: Unique identifier string (lowercase, dot-delimited).
*   `kind`: Enumerated type classification (see Section 3).
*   `value`: The asserted quantity. Allowed types are:
    *   **scalar numeric**
    *   **scalar string** (categorical)
    *   **boolean**
    *   **small fixed-length numeric vectors** (model parameters only)
    Nested JSON objects are **forbidden** inside `value`.
*   `unit`: Physical unit (Required for all numeric values).
*   `definition`: Operational definition of the quantity (not narrative).
*   `source`: Origin type (`auto` | `manual` | `imported`).
*   `generated_utc`: Timestamp of generation (ISO 8601).
*   `generated_by`: Identity of the agent or human author, including version/affiliation.
*   `uncertainty`: Quantitative confidence or error bounds (see Section 4).

**Constraint**: Descriptors without explicit uncertainty are invalid.

## 3. Descriptor Kinds

The `kind` field must be one of the following enumerated values:

### `absolute`
Intrinsic quantitative properties of the system.
*   **Value Type**: Numeric.
*   **Example**: `edge_position`, `turnover_frequency`, `mass`.

### `differential`
Quantities defined relative to a specific reference state or record.
*   **Value Type**: Numeric.
*   **Required Field**: `relative_to` object containing:
    *   `record_id`: UUID of the reference record (Required).
    *   `descriptor_name`: Name of the specific descriptor in the reference record (Optional).
    *   `operation`: The comparison operation (e.g., `subtract`, `ratio`, `delta`).
*   **Constraint**: Must represent a mathematically defined operation between this record and a specific reference record (no abstract similarity). Ambiguous references (e.g., "baseline") without an explicit `record_id` are **prohibited**.

### `categorical`
Discrete classifications or labels assigned to the system.
*   **Value Type**: String (from controlled vocabulary).
*   **Vocabulary Rule**: Values must come from either a **Canonical ISAAC Vocabulary** or an **Explicitly Declared Namespaced Vocabulary**. If no canonical vocabulary exists, the descriptor name itself must be namespaced (e.g., `group_x.oxidation_state_proxy`).
*   **Example**: `oxidation_state_proxy`, `coordination_geometry`.

### `similarity`
Claims about distance, similarity, or nearest neighbors in a feature space.
*   **Value Type**: Numeric [0-1] or Distance metric.
*   **Required Field**: `reference_target` containing `record_id` (UUID).
*   **Required Field**: `metric` (e.g., `cosine`, `euclidean`).
*   **Required Field**: `feature_space` or `method` definition.
*   **Constraint**: Must represent a distance or similarity metric in a declared feature space (no simple numeric deltas). Similarity descriptors without declared metric semantics are **prohibited**.

### `model`
Parameters derived from fitting physical or statistical models.
*   **Value Type**: Numeric or Vector.
*   **Required Field**: `model_id` (pointer to model definition).
*   **Example**: `coordination_number_fit`, `diffusion_coefficient`.

### `theoretical_metric`
Key theoretical outcomes from computational studies.
*   **Value Type**: Numeric.
*   **Values**:
    *   `adsorption_energy`
    *   `pourbaix_stability`
    *   `activation_barrier`
    *   `projected_density_of_states`
    *   `band_gap`
    *   `surface_energy`

## 4. Uncertainty Model

Uncertainty is **mandatory** for all descriptors. "Unknown" or omitted uncertainty is not allowed. The representation depends on the nature of the claim:

**Constraint**: Exactly one uncertainty representation is required per descriptor (sigma OR confidence_interval OR bounds, not multiple). Uncertainty represents confidence in the descriptor value, not raw measurement noise.

### Numeric
*   `sigma`: Standard deviation (normal distribution assumption).
*   `confidence_interval`: Explicit lower/upper bounds at a stated confidence level (e.g., 95%).
*   `bounds`: Hard physical limits (min/max).

### Categorical
*   `confidence`: Probability score [0.0 - 1.0] for the assigned label.
*   `distribution`: Optional map of probabilities for alternative labels.

### Model
*   `covariance`: Covariance matrix for coupled parameters.

Qualitative descriptors (e.g., manual classification) require an estimated confidence score.

## 5. Provenance and Method

Traceability is enforced via the `generated_by` field and an optional `method` block.

*   `generated_by`: Must identify the specific agent version (e.g., `isaac_xas_agent_v1.2`) or human reviewer.
*   `method`: A descriptive summary of the extraction logic. This block is **descriptive**, not executable.

Code, scripts, and workflows are never embedded in the descriptor. They must be referenced via `asset_ids` in the parent record if reproducibility is required.

## 6. Product keys

See the generated Controlled Vocabulary appendix below — product tokens and alias maps are rendered from `data/vocabulary.json` (Decision B: formula-style, e.g. `CH3COO` not `acetate`, `n_C3H7OH` not `C3H7OH`, `C1`/`C2plus` not `total_*`).


## 7. Descriptor Outputs and Versioning

Descriptors are grouped into **Descriptor Outputs**.
*   Each output represents a single generation pass (e.g., "Auto-Analysis Run 1", "Expert Review 2").
*   Descriptors are **immutable** once published.
*   Corrections or improved analyses must appear as **new descriptors** in a new Descriptor Output.
*   Historical descriptors are never deleted or overwritten.
*   Descriptor names must be unique *within* a single output block.

## 8. Explicit Prohibitions

To maintain integrity and performance, Descriptors **must not contain**:
1.  **Raw Data**: No signals, images, or spectra.
2.  **Large Vectors**: No arrays exceeding ~32 elements. Use Payloads for data.
3.  **Embedded Binaries**: No encoded objects.
4.  **Free-Text Interpretations**: No unstructured paragraphs without a keyed value.
5.  **Hardware Details**: No motor positions or valve states (metadata, not descriptors).
6.  **Ungrounded Claims**: Encoding `edge_position = 8980 eV` without uncertainty or grounding is invalid.
7.  **Null Values**: A descriptor with `"value": null` is not a scientific claim. The validator rejects evidence records where every descriptor has a null value. If measurements have not been performed yet, do not create the record until results are available.

**Note on intent records**: Records with `record_type = "intent"` may omit the `descriptors` block entirely, since no measurement or calculation has been performed. The schema enforces descriptors only for `record_type = "evidence"`.

**Note on `theoretical_metric` descriptors**: When comparing `theoretical_metric` descriptors (e.g., `activation_barrier`) across records, agents must verify that both records use the same `computation.output_quantity (and corrections_applied)`. A raw DFT barrier and a grand canonical free energy barrier are fundamentally different quantities and must not be compared without correction. See the Computation page, Section 7.4 for details.

## 6. Naming Policy

Descriptor names must follow a strict policy to ensure cross-record queryability:
1.  **Format**: Lowercase, dot-delimited (e.g., `xanes.edge_position`).
2.  **No Free Text**: Names must be structured keys, not sentences.
3.  **Tiers**:
    *   **Canonical**: Standard names defined in the ISAAC core glossary (e.g., `mass`, `temperature`).
    *   **Namespaced**: Extension names specific to a facility or group (e.g., `lbnl.als.beam_stability_index`).
4.  **Unit Canonicalization**: Each canonical descriptor name has a single canonical unit. Unit conversions **MUST NOT** generate new descriptors. If alternative units are required, they must appear in a separate Descriptor Output with explicit justification.

### 6.1 Faradaic Efficiency Product Naming Convention

Faradaic efficiency descriptors **MUST** use the pattern `faradaic_efficiency.{PRODUCT}` where `{PRODUCT}` is drawn from the controlled vocabulary below. Use molecular formulas for unambiguous species. The canonical unit is `fraction` (0–1), not percent.

| Key | Common Name | Formula |
|-----|-------------|---------|
| `H2` | Hydrogen | H₂ |
| `CO` | Carbon Monoxide | CO |
| `CH4` | Methane | CH₄ |
| `HCOO` | Formate | HCOO⁻ |
| `C2H4` | Ethylene | C₂H₄ |
| `C2H6` | Ethane | C₂H₆ |
| `CH3COO` | Acetate | CH₃COO⁻ |
| `C2H5OH` | Ethanol | C₂H₅OH |
| `C3H7OH` | n-Propanol | C₃H₇OH |
| `CH3OH` | Methanol | CH₃OH |
| `total_C1` | Total C1 products | (sum) |
| `total_C2plus` | Total C2+ products | (sum) |

**Prohibited aliases**: Do not use common-name variants (`EtOH`, `ethanol`, `formate`, `acetate`, `n_propanol`) as descriptor keys. These create cross-record interoperability failures. Include both the common name and formula in the `definition` field for human readability.

**Example**:
```json
{
  "name": "faradaic_efficiency.C2H5OH",
  "kind": "absolute",
  "source": "auto",
  "value": 0.181,
  "unit": "fraction",
  "uncertainty": { "sigma": 0.01, "unit": "fraction" },
  "definition": "Faradaic efficiency for Ethanol (C2H5OH) production."
}
```

### 6.2 Electrochemical Performance Descriptor Names

For electrochemical performance records, descriptor names **SHOULD** use the canonical keys below. Using standard names enables cross-record queries like "find all records with onset_potential < 0.9 V" without name normalization.

| Key | Description | Canonical Unit |
|-----|-------------|----------------|
| `onset_potential` | Potential at which measurable current begins | `V_RHE` |
| `half_wave_potential` | Potential at half the limiting current density | `V_RHE` |
| `limiting_current_density` | Plateau current in mass-transport limited region | `mA/cm2` |
| `steady_state_current_density` | Mean current density during potentiostatic hold | `mA/cm2` |
| `tafel_slope` | Slope of log(j) vs overpotential in kinetic region | `mV/dec` |
| `exchange_current_density` | Extrapolated current at zero overpotential | `mA/cm2` |
| `mass_activity` | Current normalized by catalyst mass | `A/mg` or `A/mg_Pt` |
| `specific_activity` | Current normalized by ECSA | `mA/cm2_ECSA` |
| `ecsa` | Electrochemical surface area | `cm2` |
| `roughness_factor` | ECSA / geometric area | `dimensionless` |
| `electron_transfer_number` | Average electrons transferred per reaction | `dimensionless` |
| `overpotential` | Deviation from thermodynamic equilibrium potential | `V` |
| `cell_voltage` | Full cell potential difference | `V` |
| `energy_efficiency` | Product of voltage and Faradaic efficiency | `fraction` |
| `turnover_frequency` | Catalytic cycles per active site per second | `1/s` |
| `stability_retention_percent` | Current retained after duration (specify in definition) | `percent` |
| `total_faradaic_efficiency` | Sum of all measured product FEs | `fraction` |
| `partial_current_density.{product}` | Product-specific current density (FE x total j) | `mA/cm2` |

**Note**: Product-specific descriptors like `partial_current_density.C2H4` follow the same product key vocabulary as `faradaic_efficiency.{product}`.

## Canonical namespaces (2026-06-13)

*   **Theoretical metrics**: `adsorption_energy.{species}`, `activation_barrier.{path}`, `reaction_energy`, `total_energy`, `formation_energy`, `surface_energy`, `band_gap`, `work_function`, `d_band_center`, `pourbaix_stability`, `vibrational_frequency`. Deprecated spellings (`activation_energy`, `dE_ads`, `dft.total_energy`, ...) are alias-mapped and rejected with a rename message.
*   **Spectroscopy claims**: `edge_position`, `white_line_energy`, `oxidation_state.{element}`, `binding_energy.{level}`, `phase_fraction.{phase}`, ... — see Controlled-Vocabulary. Spectra live in `measurement.series`; descriptors carry what was LEARNED.
*   **Faradaic efficiency (ADR-001)**: FE is a derived claim — single values are descriptors ONLY; FE-vs-time traces may exist in `measurement.series` solely as `role: derived_signal` with the steady-state value still present as a descriptor.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`descriptors.electrochemical_performance`** — Canonical descriptor names for electrochemical performance metrics. Descriptor names SHOULD use these keys for cross-record queryability.
```
steady_state_current_density, onset_potential, half_wave_potential, limiting_current_density, tafel_slope, exchange_current_density, mass_activity, specific_activity, ecsa, roughness_factor, electron_transfer_number, overpotential, cell_voltage, energy_efficiency, turnover_frequency, stability_retention_percent, total_faradaic_efficiency, partial_current_density, steady_state_potential, production_rate, work_function, degradation_rate, operating_duration
```

**`descriptors.faradaic_efficiency_products`** — Canonical product keys for {faradaic_efficiency|partial_current_density|production_rate}.{KEY} descriptors (Decision B, 2026-06-11: formula-style tokens). Single species use molecular formulas (CH3COO not acetate). Class tokens: C1 (all single-carbon), C1plus (all carbon products), C2plus, C3plus, C2plus_alcohols. Pragmatic-exception trivial names (no practical formula): urea, lactate. Aliases in descriptors.product_aliases are REJECTED by the validator on new submissions.
```
H2, CO, CH4, HCOO, C2H4, C2H6, CH3COO, C2H5OH, C3H7OH, CH3OH, C3H6, n_C3H7OH, i_C3H7OH, CH3CHO, C3H5OH, lactate, urea, NH3, CH3NH2, C1, C1plus, C2plus, C3plus, C2plus_alcohols
```

**`descriptors.outputs.descriptors.kind`** — Mathematical nature of the descriptor.
```
absolute, differential, categorical, similarity, model, theoretical_metric
```

**`descriptors.outputs.descriptors.source`** — Origin of the descriptor value.
```
auto, manual, imported
```

**`descriptors.product_aliases`** — DEPRECATED product tokens and their canonical replacements (Decision B). All existing records migrated 2026-06-11.
| rejected alias | canonical |
|---|---|
| `1_propanol` | `n_C3H7OH` |
| `C2plus_alcohol` | `C2plus_alcohols` |
| `C3H7OH` | `n_C3H7OH` |
| `CH3COOH` | `CH3COO` |
| `HCOOH` | `HCOO` |
| `acetaldehyde` | `CH3CHO` |
| `acetate` | `CH3COO` |
| `allyl_alcohol` | `C3H5OH` |
| `lactic_acid` | `lactate` |
| `n_propanol` | `n_C3H7OH` |
| `total_C1` | `C1` |
| `total_C2plus` | `C2plus` |

**`descriptors.spectroscopy`** — Canonical descriptor names for spectroscopy-derived knowledge claims (added 2026-06-12). XAS: edge_position, white_line_energy, white_line_intensity, inflection_point_energy, edge_shift (kind=differential with relative_to), oxidation_state.{element}. XPS: binding_energy.{level}, spin_orbit_splitting.{level}. XRD: phase_fraction.{phase}, lattice_parameter.{phase}, peak_position.{reflection}, peak_intensity.{reflection}. Spectra themselves live in measurement.series; descriptors carry what was LEARNED from them.
```
edge_position, white_line_energy, white_line_intensity, inflection_point_energy, edge_shift, oxidation_state, binding_energy, spin_orbit_splitting, phase_fraction, lattice_parameter, peak_position, peak_intensity
```

**`descriptors.theoretical`**
```
adsorption_energy, activation_barrier, reaction_energy, total_energy, formation_energy, surface_energy, band_gap, pourbaix_stability, work_function, vibrational_frequency, d_band_center
```

**`descriptors.theoretical_metric`** — [In Silico] Key theoretical outcomes. Use dot-notation for specificity (e.g., adsorption_energy.CO, activation_barrier.OCCO_coupling, d_band_center.Cu_surface).
```
adsorption_energy, pourbaix_stability, activation_barrier, projected_density_of_states, band_gap, surface_energy, d_band_center, total_energy, bond_length, reaction_energy
```

**`theoretical_aliases`** — Deprecated theoretical descriptor spellings -> canonical (validator rejects aliases with rename message).
| rejected alias | canonical |
|---|---|
| `Eads` | `adsorption_energy` |
| `activation_energy` | `activation_barrier` |
| `binding_energy_eV` | `adsorption_energy` |
| `dE_ads` | `adsorption_energy` |
| `dft.total_energy` | `total_energy` |
| `reaction_energy.dE` | `adsorption_energy` |

<!-- END GENERATED:vocab -->
