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

The minimal universal sample is `material` (Identity) + `sample_form` (Realization) — both mandatory for ANY record, including a plain ex-situ spectrum of an arbitrary material. Optional fields layer on as needed: `composition`, `geometry`, `electrode_type` (electrochemistry), `sample_id` (physical-object identity, basis of `same_sample_as` links), and `library` (high-throughput plate membership). The generated vocab block below is the authoritative field/enum list.

### 2.1 `sample.material` (Identity)
The intrinsic chemical identity of the substance.

*   **`name`**: (String, Required) Common name (e.g., "Platinum on Carbon", "Cu(111) Slab").
    *   *Constraint*: If no conventional name exists, use a concise intent-based label (e.g., "Cu slab model").
    *   *Phase Rule*: Phase names (e.g., "Anatase", "Rutile") may appear here **only if** they are intended defining polymorphs. If the phase is expected to evolve, coexist, or be uncertain during measurement, it must not be encoded in Identity; use Descriptors instead.
*   **`formula`**: (String, Required) A semantic composition label (e.g., "Pt/C", "LiFePO4", "NiFeOx").
    *   *Constraint*: Represents a conventional or community-accepted composition label. Must **not** be interpreted as an exact stoichiometric ratio unless explicitly stated elsewhere.
*   **`identifiers`**: (List<Object>, Optional) External references for cross-linking.
    *   `scheme`: (Enum) `doi`, `inchi`, `cas`, `materials_project`, `internal`, `ase_db`.
    *   `value`: (String) The identifier string.
    *   *Note*: Identifiers are references, not assertions of strict equivalence. Absence does not invalidate the record.
*   **`provenance`**: (Enum, Optional) `commercial`, `synthesized`, `fabricated`, `theoretical`, `literature`, `natural`.
    *   *Constraint*: Do not include synthesis parameters (temperatures, precursors) here. Use **Links** or **Assets** for extensive history.

### 2.2 `sample.sample_form` (Realization)
Defines the physical or logical manifestation of the specimen.

*   **Type**: Enum (**Mandatory** for all records).
*   **Values** (authoritative list in the generated vocab block below): Physical — `powder`, `pellet`, `film`, `monolith`, `liquid`, `gas`, `single_crystal`, `nanoparticle`, `membrane_electrode_assembly`, `fluids`; Computational — `slab_model`, `cluster_model`, `unit_cell` (any periodic simulation cell, including a molecular-dynamics box), `molecule_model` (a molecular complex, as in homogeneous catalysis), `continuum_model` (a microkinetic or continuum model with no atomistic structure).
*   **Consistency Rule (enforced, `DOMAIN_INCONSISTENT`)**: a calculation uses a computational form and a measurement a physical one. `slab_model` with `system.domain: experimental`, or `film` on a DFT record, is rejected. The same holds for `provenance`: `theoretical` is the provenance of a model, and `commercial`, `synthesized`, `fabricated` and `natural` are provenances of a physical material. A calculation reported in a paper uses the model form and `theoretical`.

### 2.3 `sample.electrode_type` (Optional, electrochemistry layer)
Defines the electrode or substrate configuration when the sample is part of an electrochemical device. For a general ex-situ spectrum (XRD/XPS/XAS of an arbitrary material) this field is simply absent.

*   **Type**: Enum (Optional).
*   **Values**: `GDE`, `thin_film`, `patterned_film`, `nanoparticle`, `foil`, `mesh`, `RDE`, `RRDE`, `pellet`, `single_crystal`, `MEA`, `flow_field_plate`.
*   **Distinction from `sample_form`**: `sample_form` describes the material morphology (e.g., `film`), while `electrode_type` describes the functional electrode assembly (e.g., `GDE`). A catalyst `film` can be on a `GDE` or an `RDE`.
*   **Token overlap warning**: `pellet`, `single_crystal`, and `nanoparticle` appear in BOTH the `electrode_type` and `sample_form` enums with different meanings — `sample_form: single_crystal` is the material morphology, `electrode_type: single_crystal` is the electrode assembly. Do not conflate them.

### 2.4 `sample.composition` (Realization-Level)
Defines uniform loading or ratios specific to this realization.

*   **Structure**: `composition` is a flat object containing scalar, unit-qualified fields (e.g., `loading_wt_percent`). It is an **open namespace** — any unit-qualified key is accepted.
*   **Rule**: `composition` describes material ratios or loadings; `geometry` describes physical dimensions or normalization areas. No field may appear in both.
*   **Constraint**: Dynamic or measured composition changes belong in **Descriptors**, not Sample.
*   **Observed keys (corpus snapshot 2026-06-24, reuse before inventing):** loading per area — `catalyst_loading_mg_cm2` (141), `catalyst_loading_nmol_mm2` (100), per-element `loading_nmol_{El}_mm2`; atomic fractions — `{El}_at_fraction` (e.g. `Au_at_fraction` 97, `Cu_at_fraction` 66); these generalize to any multi-element material. Always carry the unit in the key name (`_mg_cm2`, `_at_fraction`) so the value is self-describing.

### 2.5 `sample.geometry`
Defines macroscopic physical dimensions relevant to the measurement, for ANY sample (e.g. `particle_size_nominal_nm` for an XRD powder). For electrochemical records this also carries electrode/device geometry — there is no separate Device block.

*   **Allowed**:
    *   `geometric_area_cm2` — Projected exposed area. The current-density normalization area in electrochemistry, or the relevant exposed/illuminated area otherwise.
    *   `loading_mg_cm2` — Catalyst or active material loading per unit area.
    *   `thickness_um` — Film or layer thickness.
    *   `particle_size_nominal_nm` — Nominal particle size.
*   **Prohibition**: Atomic coordinates, relaxed structures, bond lengths, or optimized geometries **must not** appear in Sample. These belong in **Assets** (`input_structure`) or **Computation Results**.

### 2.6 `sample.sample_id` (Optional)
Stable identifier of the **physical** sample or electrode. Two records share a `sample_id` if and only if they measured the same physical object: this is the basis that gives `same_sample_as` links their meaning (e.g. a plain XRD record and an XPS record of the SAME powder). The format is free (lab convention) but must be stable across all records of that object.

State the `sample_id` on the first record of an object and repeat it on every later record of the same object, including every record of a batch. Records that share it are grouped in any upload order, and no record needs to know another record's ID, as a `same_sample_as` link does. One value per record replaces a link between every pair of records.

Use a value that is unique beyond your lab whenever the object may be measured elsewhere: a UUID, an IGSN, a URI or a DOI. Such a value groups records from any lab. A local value such as `S1` groups only the records of one organization (or, where no organization is stated, one research group), because two labs that both write `S1` mean two objects. When another facility measures your object, its record states the same globally unique value, or links to one of your records with `same_sample_as`; a local value the facility gives the object then stands as another name for it. Two different values from one issuer in one group (two globally unique ids, or two local ids of one organization) contradict each other, and the group stays unresolved until one is corrected.

This is the practice of physical-sample identifier systems such as IGSN: one identifier per object, stated in every record that measures it, and a new identifier for each portion cut or split from it, since a portion is another object.

### 2.7 `sample.library` (Optional)
High-throughput library membership: locates this sample on a composition-spread plate. Required context for HTE records (e.g. scanning droplet cell screening). Fields: `plate_id` (string), `sample_no` (integer), `position_x_mm`, `position_y_mm`.

> **Note**: Electrode assembly type (GDE, RDE, MEA, foil...) has exactly ONE home: `sample.electrode_type`. Morphology (powder, film, nanoparticle...) is `sample.sample_form`. Device tracking IDs belong in `sample.material.identifiers` with `scheme: "internal"`.

## 3. Computational Samples

For records where `system.domain = "computational"`:

*   **Identity**: Describes the *intent* of the simulation (e.g., "Cu(111) Surface").
*   **Authoritative Definition**: The actual atomic coordinates are defined in the **Assets** block (e.g., `input_structure` pointing to a POSCAR file).
*   **Sample Block Role**: Provides the searchable abstractions (Formula, Form) that agents use to group simulations with experiments.

## 4. Prohibitions

The Sample block **must not contain**:

1.  **Synthesis Parameters**: "Calcined at 400C" belongs in **Links** (lineage) or **Assets** (documentation), not Sample. `material.provenance` is a closed origin enum and must NOT hold free-text synthesis steps.
2.  **Environmental Conditions**: "In 0.1M KOH" at "-0.6 V vs RHE" is **Context**, not Sample — bias and environment belong there.
3.  **Global Registries**: Do not assume or require a global sample registry for validity.

## 5. Minimal Example

### Example 1: General Ex-Situ Spectrum Sample (no electrochemistry)
A plain XRD/XPS powder. Only the universal core (`material` + `sample_form`) plus one geometry key — no `electrode_type`, no electrochemistry.
```json
"sample": {
  "material": {
    "name": "LiFePO4 powder",
    "formula": "LiFePO4",
    "provenance": "commercial"
  },
  "sample_form": "powder",
  "geometry": {
    "particle_size_nominal_nm": 200.0
  }
}
```

### Example 2: Computational Slab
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

### Example 3: Experimental Catalyst Film (Electrode)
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

> **Migration Note**: Electrode and device properties (geometric area, catalyst loading, electrode type) are part of the Sample block — there is no separate `device` block in the schema.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`sample.composition`** — Canonical keys for the sample.composition free-form object. Domain-specific keys are allowed but these standard keys should be used when applicable.
```
Ag_at_fraction, Au_at_fraction, Cu_at_fraction, Pt_at_fraction, catalyst_loading_mg_cm2, support
```

**`sample.electrode_type`** — Type of electrode or substrate configuration. Captures the functional form of the electrode assembly, distinct from the sample_form which describes the material form. RDE, RRDE and RCE (rotating cylinder electrode) are rotated: the rotation is context.transport.liquid_flow mode rotating_electrode with rotation_rpm, the cell body stays cell_type, and an RCE states its outer diameter and immersed length in sample.geometry, since its mass transfer depends on them.
```
GDE, thin_film, patterned_film, nanoparticle, foil, mesh, foam, RDE, RRDE, RCE, pellet, single_crystal, MEA, flow_field_plate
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

**`sample.sample_form`** — Physical realization of the sample. A calculation uses a model form: slab_model, cluster_model, unit_cell (any periodic simulation cell, including a molecular-dynamics box), molecule_model (a molecular complex, as in homogeneous catalysis) or continuum_model (a microkinetic or continuum model with no atomistic structure). A measurement uses a physical form. The two sets never mix (DOMAIN_INCONSISTENT).
```
powder, pellet, film, monolith, liquid, gas, single_crystal, nanoparticle, membrane_electrode_assembly, slab_model, cluster_model, unit_cell, fluids, molecule_model, continuum_model
```

<!-- END GENERATED:vocab -->
