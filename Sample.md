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

**Normative Rule**: A valid Sample block defines both a **Material Identity** (`material`) and a **Realization Form** (`sample_form`). The validator rejects a block without either.

## 2. Normative Object Structure

The minimal universal sample is `material` (Identity) + `sample_form` (Realization) — both mandatory for ANY record, including a plain ex-situ spectrum of an arbitrary material. Optional fields layer on as needed: `composition`, `geometry`, `electrode_type` (electrochemistry), `sample_id` (physical-object identity, basis of `same_sample_as` links), and `library` (high-throughput plate membership). The generated vocab block below is the authoritative field/enum list.

### 2.1 `sample.material` (Identity)
The intrinsic chemical identity of the substance.

*   **`name`**: (String, expected on every record) Common name (e.g., "Platinum on Carbon", "Cu(111) Slab"). It names one material: no conditions of the measurement, no paper, no second sample. A step of the preparation may stand in it when it tells two samples apart; the full account goes in `notes`.
    *   *Constraint*: If no conventional name exists, use a short descriptive label (e.g., "Cu slab model").
    *   *Phase Rule*: Phase names (e.g., "Anatase", "Rutile") may appear here **only if** they are intended defining polymorphs. If the phase is expected to evolve, coexist, or be uncertain during measurement, it must not be encoded in Identity; use Descriptors instead.
*   **`formula`**: (String, expected on every record) A semantic composition label (e.g., "Pt/C", "LiFePO4", "NiFeOx").
    *   *Constraint*: Represents a conventional or community-accepted composition label. It is **not** an exact stoichiometric ratio; a measured or nominal ratio goes in `composition`.
*   **`identifiers`**: (List<Object>, Optional) External references for cross-linking.
    *   `scheme`: (Enum) `doi`, `inchi`, `cas`, `materials_project`, `internal`, `ase_db`.
    *   `value`: (String) The identifier string.
    *   *Note*: Identifiers are references, not assertions of strict equivalence. Absence does not invalidate the record.
    *   A batch code or a device number goes here, with `scheme: "internal"`; the identifier of the one physical object is `sample_id` (2.6).
*   **`provenance`**: (Enum, expected on every record; a measured sample without it draws the warning `MISSING_PROVENANCE`) Where the material came from: `commercial`, `synthesized`, `fabricated` (made by patterning or assembling), `natural`, `theoretical` for a model, or `not_reported`. For a sample from a paper write what the paper says of it.
    *   *When the source does not say*: write `not_reported`. The record is accepted with a warning that keeps the gap visible (see "When nobody says" below). `literature` says only that the sample is described in a paper, not where its material came from. It draws the same warning as an empty field. Stored records keep it; in its place write one of the other terms, or `not_reported`.
    *   *Constraint*: One of these words and nothing else. How the sample was made goes in `notes`.
*   **`notes`**: (String, Optional) **The home of the preparation.** How this sample was made and treated before the measurement, and what its name and formula do not say: the route, the precursors, the support, the loading method, an anneal or a reduction in H2 with its temperature and duration, a pre-treatment in the cell that recorded no trace. Facts as the source states them, values with units, no interpretation.
    *   A full protocol is a file: attach it as an asset (`content_role: documentation`). When the specimen this one was made from has its own record, link to it with `derived_from`.
    *   Example: `"Electrodeposited from 0.1 M CuSO4 on carbon paper, then annealed in air at 350 C for 2 h."`

### 2.2 `sample.sample_form` (Realization)
Defines the physical or logical manifestation of the specimen.

*   **Type**: Enum (**Mandatory** for all records).
*   **Values** (authoritative list in the generated vocab block below, each with its meaning): Physical — `powder`, `pellet`, `film`, `bulk_solid`, `monolith`, `membrane`, `liquid`, `gas`, `single_crystal`, `nanoparticle`, `membrane_electrode_assembly`, `fluids`; Computational — `slab_model` (a periodic surface), `cluster_model` (a finite piece of a solid or a nanoparticle), `unit_cell` (any periodic simulation cell, including a molecular-dynamics box), `molecule_model` (a molecular complex, as in homogeneous catalysis), `continuum_model` (a microkinetic or continuum model with no atomistic structure).
*   **Consistency Rule (enforced, `DOMAIN_INCONSISTENT`)**: a calculation uses a computational form and a measurement a physical one. `slab_model` with `system.domain: experimental`, or `film` on a DFT record, is rejected. The same holds for `provenance`: `theoretical` is the provenance of a model, and `commercial`, `synthesized`, `fabricated` and `natural` are provenances of a physical material. A calculation reported in a paper uses the model form and `theoretical`.
*   **Which solid form**: ask what the material the record is about looks like, as it was measured.

    | The sample | `sample_form` |
    |---|---|
    | A bare metal foil, sheet, plate, disk, rod, wire or ingot | `bulk_solid` |
    | The same foil with a deposited, grown or cast layer that is the material studied | `film` |
    | A layer grown or cast and then lifted off its substrate | `film` |
    | A catalyst ink on glassy carbon or on a gas diffusion layer | `film` |
    | One crystal with a cut face, whatever its size | `single_crystal` |
    | Powder pressed for a transmission measurement | `pellet` |
    | Loose powder, a packed bed, a supported catalyst as made (Pt/C) | `powder` |
    | Nanoparticles in suspension or on a microscopy grid | `nanoparticle` |
    | A honeycomb, a foam, a woven gauze or mesh | `monolith` |
    | An ion-exchange membrane, a separator, or a palladium foil or ceramic layer studied for what it lets through | `membrane` |

    The shape goes in `sample.material.name` and its size in `sample.geometry`; as an electrode, a foil also has `electrode_type: foil`. A foil that serves as the standard for a spectrum is a `bulk_solid` like any other foil. A name that describes a bare foil, wire or disk on a `film` or a `powder` draws an information note (`SOLID_PIECE_FILED_AS_LAYER`).
*   **When the source does not say**: write `not_reported`, never the nearest form.

### 2.3 `sample.electrode_type` (Optional, electrochemistry layer)
Defines the electrode or substrate configuration when the sample is part of an electrochemical device. For a general ex-situ spectrum (XRD/XPS/XAS of an arbitrary material) this field is simply absent.

*   **Type**: Enum (Optional).
*   **Values**: in the list at the end of this page, e.g. `GDE`, `foil`, `foam`, `RDE`, `MEA`. A rotating cylinder (`RCE`) states its outer diameter and immersed length in `sample.geometry`.
*   **Distinction from `sample_form`**: `sample_form` describes the material morphology (e.g., `film`, or `bulk_solid` for a bare foil), while `electrode_type` describes the functional electrode assembly (e.g., `GDE`). A catalyst `film` can be on a `GDE` or an `RDE`.
*   **Token overlap warning**: `pellet`, `single_crystal`, and `nanoparticle` appear in BOTH the `electrode_type` and `sample_form` enums with different meanings — `sample_form: single_crystal` is the material morphology, `electrode_type: single_crystal` is the electrode assembly. Do not conflate them.

### 2.4 `sample.composition` (Realization-Level)
Defines uniform loading or ratios specific to this realization.

*   **Structure**: `composition` is a flat object containing scalar, unit-qualified fields (e.g., `loading_wt_percent`). It is an **open namespace** — any unit-qualified key is accepted.
*   **Rule**: `composition` describes material ratios or loadings; `geometry` describes physical dimensions or normalization areas. Write a quantity in one of them, never in both.
*   **Constraint**: Dynamic or measured composition changes belong in **Descriptors**, not Sample.
*   **Keys in use (6,412 records, 2026-12-22; reuse before inventing):** loading per area: `catalyst_loading_mg_cm2` (133 records), `catalyst_loading_nmol_mm2` (1,101), per element `loading_nmol_{El}_mm2`; atomic fractions `{El}_at_fraction` (`Au_at_fraction` 97, `Cu_at_fraction` 66), which extend to any element; atoms in a model cell `n_{El}` (`n_O` 515). Always carry the unit in the key name (`_mg_cm2`, `_at_fraction`) so the value is self-describing.

### 2.5 `sample.geometry`
Defines macroscopic physical dimensions relevant to the measurement, for ANY sample (e.g. `particle_size_nominal_nm` for an XRD powder). For electrochemical records this also carries electrode/device geometry — there is no separate Device block.

*   **Structure**: a flat object and an **open namespace**: a dimension without a key below gets a key of its own with its unit (`Cu_line_width_um`, `outer_diameter_mm`).
*   **Canonical keys**:
    *   `geometric_area_cm2` — Projected exposed area. The current-density normalization area in electrochemistry, or the relevant exposed/illuminated area otherwise.
    *   `loading_mg_cm2` — Loading per unit area. Prefer `composition.catalyst_loading_mg_cm2`, the key the records use, so that one search finds them all.
    *   `thickness_um` — Film or layer thickness.
    *   `particle_size_nominal_nm` — Nominal particle size.
*   **Prohibition**: Atomic coordinates, relaxed structures, bond lengths, or optimized geometries **must not** appear in Sample. The structure is an **Asset** (`input_structure`); a bond length is a **Descriptor**.

### 2.6 `sample.sample_id` (Optional)
Stable identifier of the **physical** sample or electrode. Two records share a `sample_id` if and only if they measured the same physical object: this is the basis that gives `same_sample_as` links their meaning (e.g. a plain XRD record and an XPS record of the SAME powder). The format is free (lab convention) but must be stable across all records of that object.

State the `sample_id` on the first record of an object and repeat it on every later record of the same object, including every record of one upload. Records that share it are grouped in any upload order, and no record needs to know another record's ID, as a `same_sample_as` link does. One value per record replaces a link between every pair of records.

Use a value that is unique beyond your lab whenever the object may be measured elsewhere: a UUID, an IGSN, a URI or a DOI. Such a value groups records from any lab. A local value such as `S1` groups only the records of one organization (or, where no organization is stated, one research group), because two institutions that both write `S1` mean two objects. Start a local value with something that names your group (`smithlab-cu-foil-07`), so that it cannot meet another group's. When another facility measures your object, its record states the same globally unique value, or links to one of your records with `same_sample_as`; a local value the facility gives the object then stands as another name for it. Two different values from one issuer in one group (two globally unique ids, or two local ids of one organization) contradict each other, and the group stays unresolved until one is corrected.

This is the practice of physical-sample identifier systems such as IGSN: one identifier per object, stated in every record that measures it, and a new identifier for each portion cut or split from it, since a portion is another object.

### 2.7 `sample.library` (Optional)
High-throughput library membership: locates this sample on a composition-spread plate. Required context for HTE records (e.g. scanning droplet cell screening). Fields: `plate_id` (string), `sample_no` (integer), `position_x_mm`, `position_y_mm`.

> **Note**: Electrode assembly type (GDE, RDE, MEA, foil...) has exactly ONE home: `sample.electrode_type`. Morphology (powder, film, nanoparticle...) is `sample.sample_form`. Device tracking IDs belong in `sample.material.identifiers` with `scheme: "internal"`.

### 2.8 When nobody says

`not_reported` in `provenance` or `sample_form` (and in `context.environment` and `system.technique`) records an honest gap. The record is accepted and carries a warning that names what a reader cannot know. Which warning depends on who can be asked:

*   **A paper or a database entry** (`source_type` `literature` or `database`): `NOT_REPORTED_BY_THE_SOURCE`. Search the whole work first: text, methods, tables, figure captions and supporting information.
*   **Any other record**: `NOT_REPORTED_ON_OWN_DATA`. Whoever made the sample or the measurement can be asked. Ask, and write the answer. Keep `not_reported` only when nobody can tell any more, and say why in the notes.

A likely value in place of the gap is worse than the gap: no check can find it later. A calculation never has the first three gaps, because its environment is `in_silico`, its material `theoretical` and its form the kind of model (`DOMAIN_INCONSISTENT`). Its technique is known to whoever ran it.

## 3. Computational Samples

For records where `system.domain = "computational"`:

*   **Identity**: Names the system that was modelled (e.g., "Cu(111) slab"), never why.
*   **Authoritative Definition**: The actual atomic coordinates are defined in the **Assets** block (e.g., `input_structure` pointing to a POSCAR file).
*   **Sample Block Role**: Provides the searchable abstractions (Formula, Form) that agents use to group simulations with experiments.

## 4. Prohibitions

The Sample block **must not contain**:

1.  **Preparation in the wrong field**: "Calcined at 400 C" goes in `material.notes`. A short form may stand in the `name` when it tells two samples apart ("Cu2O, annealed at 400 °C"); it is no part of the `formula`, and `material.provenance` is a closed list of origins.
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

### Example: A bare foil from a paper that does not say where it came from
```json
"sample": {
  "material": {
    "name": "Cobalt foil",
    "formula": "Co",
    "provenance": "not_reported"
  },
  "sample_form": "bulk_solid"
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
}
```
The model's dimensions are in its `input_structure` asset and in `computation.slab_model`.

### Example 3: Experimental Catalyst Film (Electrode)
```json
"sample": {
  "material": {
    "name": "Pt/C",
    "formula": "Pt/C",
    "provenance": "commercial",
    "identifiers": [{"scheme": "internal", "value": "Dev-2025-PtC-005"}],
    "notes": "Commercial 40 wt% Pt on carbon, cast as a layer on the disk of a rotating disk electrode."
  },
  "sample_form": "film",
  "composition": {
    "loading_wt_percent": 40.0,
    "catalyst_loading_mg_cm2": 0.5
  },
  "electrode_type": "RDE",
  "geometry": {
    "geometric_area_cm2": 0.196
  }
}
```

> **Migration Note**: Electrode and device properties (geometric area, catalyst loading, electrode type) are part of the Sample block — there is no separate `device` block in the schema.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`record.not_stated`** — Version 1. Field values that say a condition is missing, and what a reader cannot know because of it. Each is accepted and draws a warning, so the gap stays visible: NOT_REPORTED_BY_THE_SOURCE when the record comes from a source nobody here can ask (source_type listed under not_askable: a paper, a database), NOT_REPORTED_ON_OWN_DATA on every other record, whose producer can be asked.
| field = value | what the reader cannot know |
|---|---|
| `context.electrochemistry.reference_electrode.calibration.method=not_reported` | how the pseudo-reference was placed on the potential scale |
| `context.electrochemistry.setpoint_basis=not_reported` | at what potential or current the electrode was held |
| `context.environment=not_reported` | whether the measurement was made under reaction conditions |
| `sample.material.provenance=not_reported` | where the material came from: bought, made, or natural |
| `sample.sample_form=not_reported` | in what form the material was measured |
| `system.technique=ICP` | whether detection was optical (ICP_OES) or by mass (ICP_MS) |
| `system.technique=not_reported` | which method produced the values |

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

**`sample.material.provenance`** — Origin of the material. 'not_reported' when the source does not say; on your own data, ask whoever made or bought it. A calculation is theoretical.
```
commercial, synthesized, fabricated, theoretical, literature, natural, not_reported
```

**`sample.sample_form`** — Physical realization of the sample. A calculation uses a model form: slab_model, cluster_model, unit_cell (any periodic simulation cell, including a molecular-dynamics box), molecule_model (a molecular complex, as in homogeneous catalysis) or continuum_model (a microkinetic or continuum model with no atomistic structure). A measurement uses a physical form, defined in sample.sample_form_definitions. The two sets never mix (DOMAIN_INCONSISTENT). 'not_reported' when the source does not say; never the nearest form.
```
powder, pellet, film, bulk_solid, monolith, membrane, liquid, gas, single_crystal, nanoparticle, membrane_electrode_assembly, slab_model, cluster_model, unit_cell, fluids, molecule_model, continuum_model, not_reported
```

**`sample.sample_form_definitions`** — What each sample form means. The form is that of the material the record is about, as it was measured: a catalyst layer on a foil or a foam is film, the bare foil is bulk_solid.
| sample form | meaning |
|---|---|
| `bulk_solid` | One dense, solid piece of material that stands on its own: a foil, sheet, plate, disk, rod, wire or ingot. A single crystal is single_crystal; a layer on such a piece is film; pressed powder is pellet. |
| `cluster_model` | Calculation: a finite cluster of atoms. |
| `continuum_model` | Calculation: a microkinetic or continuum model with no atomistic structure. |
| `film` | A thin layer: deposited, grown or cast on something else, or a catalyst layer on an electrode; also a layer made this way and then lifted off. A metal foil is bulk_solid. |
| `fluids` | A flowing mixture that is neither one liquid nor one gas. |
| `gas` | A gas or a gas mixture. |
| `liquid` | A liquid or a solution. |
| `membrane` | A material studied for keeping two sides apart and letting chosen species through, self-standing or on a support: an ion-exchange membrane, a separator, a ceramic layer or a palladium foil in a permeation test. The same foil as a catalyst, an electrode or a reference is bulk_solid. With its electrodes a membrane is membrane_electrode_assembly. |
| `membrane_electrode_assembly` | A membrane with its catalyst layers, and usually its gas diffusion layers, as one device. |
| `molecule_model` | Calculation: a molecule or a molecular complex. |
| `monolith` | One open body that the fluid passes through: a honeycomb, a foam. A woven gauze or mesh is filed here too, although it is made of wire. |
| `nanoparticle` | Nanometre-sized particles studied one by one or as a colloid: in suspension, on a grid, in a beam. As a dry catalyst powder they are powder. |
| `not_reported` | The source does not say in what form the material was measured. |
| `pellet` | A powder pressed into a solid body, also when it was sintered afterwards. |
| `powder` | Loose particles, used or measured in bulk. A supported catalyst is a powder also when its metal is nanoparticles (Pt/C). |
| `single_crystal` | One crystal, whatever its size or the face studied. |
| `slab_model` | Calculation: a surface as a periodic slab. |
| `unit_cell` | Calculation: any periodic simulation cell, including a molecular-dynamics box. |

<!-- END GENERATED:vocab -->
