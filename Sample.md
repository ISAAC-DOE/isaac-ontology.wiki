# Sample Definition v1.05

## 1. Definition and Scope

### 1.1 Definition
The **Sample Block** defines the material identity and how that identity is instantiated for measurement. It answers the question: *What is being measured?*

### 1.2 Separation of Concerns
The Sample block is strictly separated from other domains:
*   **Identity (Sample)**: What the material is.
*   **State (Context)**: What environment it is in (Temperature, Pressure, Potentials).
*   **Execution (System)**: What hardware/code is probing it.
*   **Evidence (Assets)**: The files containing the data.

**Normative Rule**: A valid Sample block must define both a **Material Identity** and a **Realization Form**. Omission of either renders the sample definition ambiguous and invalid.

## 2. Normative Object Structure

The sample object is composed of two mandatory sub-blocks: `material` (Identity) and `sample_form` (Realization), with optional realization-level descriptors (`composition`, `geometry`).

### 2.1 `sample.material` (Identity)
Defines the intrinsic chemical identity of the substance.

*   **`name`**: (String, Required) Common name (e.g., "Platinum on Carbon", "Cu(111) Slab").
    *   *Constraint*: If no conventional name exists, use a concise intent-based label (e.g., "Cu slab model").
    *   *Phase Rule*: Phase names (e.g., "Anatase", "Rutile") may appear here **only if** they are intended defining polymorphs. If the phase is expected to evolve, coexist, or be uncertain during measurement, it must not be encoded in Identity; use Descriptors instead.
*   **`formula`**: (String, Required) A semantic composition label (e.g., "Pt/C", "LiFePO4", "NiFeOx").
    *   *Constraint*: Represents a conventional or community-accepted composition label. Must **not** be interpreted as an exact stoichiometric ratio unless explicitly stated elsewhere.
*   **`identifiers`**: (List<Object>, Optional) External references for cross-linking.
    *   `scheme`: (Enum) `doi`, `inchi`, `cas`, `materials_project`, `internal`.
    *   `value`: (String) The identifier string.
    *   *Note*: Identifiers are references, not assertions of strict equivalence. Absence does not invalidate the record.
*   **`provenance`**: (Enum, Optional) `commercial`, `synthesized`, `theoretical`, `literature`, `natural`.
    *   *Constraint*: Do not include synthesis parameters (temperatures, precursors) here. Use **Links** or **Assets** for extensive history.

### 2.2 `sample.sample_form` (Realization)
Defines the physical or logical manifestation of the specimen.

*   **Type**: Enum (**Mandatory** for all records).
*   **Values**:
    *   `powder`, `pellet`, `film`, `monolith`, `liquid`, `gas`, `single_crystal` (Physical)
    *   `slab_model`, `cluster_model`, `unit_cell` (Computational)
*   **Consistency Rule**: `sample.sample_form` must be logically compatible with `system.domain`. Incompatible combinations (e.g., `slab_model` with `system.domain = experimental`) are invalid.
*   **Constraint**: If `system.domain = computational`, `sample_form` must be one of `slab_model`, `cluster_model`, or `unit_cell`.

### 2.3 `sample.electrode_type` (Optional)
Defines the electrode or substrate configuration when the sample is part of an electrochemical device.

*   **Type**: Enum (Optional).
*   **Values**: `GDE`, `thin_film`, `patterned_film`, `nanoparticle`, `foil`, `mesh`, `RDE`, `RRDE`, `pellet`, `single_crystal`, `MEA`, `flow_field_plate`.
*   **Distinction from `sample_form`**: `sample_form` describes the material morphology (e.g., `film`), while `electrode_type` describes the functional electrode assembly (e.g., `GDE`). A catalyst `film` can be on a `GDE` or an `RDE`.
*   **Note**: Device tracking IDs belong in `sample.material.identifiers` with `scheme: "internal"`.

### 2.4 `sample.composition` (Realization-Level)
Defines uniform loading or ratios specific to this realization.

*   **Structure**: `composition` is a flat object containing scalar, unit-qualified fields (e.g., `loading_wt_percent`).
*   **Rule**: `composition` describes material ratios or loadings; `geometry` describes physical dimensions or normalization areas. No field may appear in both.
*   **Constraint**: Dynamic or measured composition changes belong in **Descriptors**, not Sample.

### 2.5 `sample.geometry`
Defines macroscopic physical dimensions relevant to the measurement normalization. This includes electrode and device geometry — there is no separate Device block.

*   **Allowed**:
    *   `geometric_area_cm2` — Electrode or sample exposed area (used for current density normalization).
    *   `loading_mg_cm2` — Catalyst or active material loading per unit area.
    *   `thickness_um` — Film or layer thickness.
    *   `particle_size_nominal_nm` — Nominal particle size.
*   **Prohibition**: Atomic coordinates, relaxed structures, bond lengths, or optimized geometries **must not** appear in Sample. These belong in **Assets** (`input_structure`) or **Computation Results**.

> **Note**: Electrode assembly type (GDE, RDE, MEA, foil...) has exactly ONE home: `sample.electrode_type`. Morphology (powder, film, nanoparticle...) is `sample.sample_form`. Device tracking IDs belong in `sample.material.identifiers` with `scheme: "internal"`.

## 3. Computational Samples

For records where `system.domain = "computational"`:

*   **Identity**: Describes the *intent* of the simulation (e.g., "Cu(111) Surface").
*   **Authoritative Definition**: The actual atomic coordinates are defined in the **Assets** block (e.g., `input_structure` pointing to a POSCAR file).
*   **Sample Block Role**: Provides the searchable abstractions (Formula, Form) that agents use to group simulations with experiments.

## 4. Prohibitions

To maintain semantic clarity, the Sample block **must not contain**:

1.  **Synthesis Parameters**: "Calcined at 400C" belongs in **material.provenance**, **Links** (lineage), or **Assets** (documentation), not Identity.
2.  **Environmental Conditions**: "In 0.1M KOH" is **Context**, not Sample.
3.  **Global Registries**: Do not assume or require a global sample registry for validity.
4.  **Anti-pattern**: Encoding "CuO under CO2 at -0.6 V vs RHE" in Sample is invalid; bias and environment belong in **Context**.

## 5. Minimal Example

### Example 1: Computational Slab
```json
"sample": {
  "material": {
    "name": "Cu(111) Surface",
    "formula": "Cu",
    "provenance": "theoretical",
    "identifiers": [
      {
        "scheme": "materials_project",
        "value": "mp-30"
      }
    ]
  },
  "sample_form": "slab_model"
  // Model dimensions are defined in the input_structure asset.
}
```

### Example 2: Experimental Catalyst Film (Electrode)
```json
"sample": {
  "material": {
    "name": "Pt/C on RDE",
    "formula": "Pt/C",
    "provenance": "commercial",
    "identifiers": [{"scheme": "internal", "value": "Dev-2025-PtC-005"}],
    "notes": "40% Pt on Carbon. Commercial catalyst layer on RDE disk."
  },
  "sample_form": "film",
  "composition": {
    "loading_wt_percent": 40.0
  },
  "geometry": {
    "geometric_area_cm2": 1.0,
    "loading_mg_cm2": 0.5
  }
}
```

> **Migration Note**: Electrode and device properties (geometric area, catalyst loading, electrode type, device ID) are part of the Sample block. There is no separate `device` block in the schema. Device tracking IDs use `identifiers` with `scheme: "internal"`.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`sample.composition`** — Canonical keys for the sample.composition free-form object. Domain-specific keys are allowed but these standard keys should be used when applicable.
```
Ag_at_fraction, Au_at_fraction, Cu_at_fraction, Pt_at_fraction, catalyst_loading_mg_cm2, support
```

**`sample.electrode_type`** — Type of electrode or substrate configuration. Captures the functional form of the electrode assembly, distinct from the sample_form which describes the material form.
```
GDE, thin_film, patterned_film, nanoparticle, foil, mesh, RDE, RRDE, pellet, single_crystal, MEA, flow_field_plate
```

**`sample.geometry`** — Canonical keys for the sample.geometry free-form object. Use these exact key names to ensure cross-record queryability.
```
geometric_area_cm2, thickness_um, particle_size_nominal_nm, loading_mg_cm2
```

**`sample.material.identifiers.scheme`** — Scheme for external identifiers.
```
doi, inchi, cas, materials_project, internal, ase_db
```

**`sample.material.provenance`** — Origin of the material.
```
commercial, synthesized, fabricated, theoretical, literature, natural
```

**`sample.sample_form`** — Physical realization of the sample.
```
powder, pellet, film, monolith, liquid, gas, single_crystal, nanoparticle, membrane_electrode_assembly, slab_model, cluster_model, unit_cell, fluids
```

<!-- END GENERATED:vocab -->
