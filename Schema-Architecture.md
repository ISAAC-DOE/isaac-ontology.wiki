# ISAAC Record Architecture (v1.05)

**This diagram is GENERATED from `schema/isaac_record_v1.json`** by `tools/generate_schema_diagram.py`; CI fails if it goes stale. Last regenerated: 2026-06-13 (schema v1.05).

Legend: **[locked]** = `additionalProperties: false` — unknown fields are rejected with a teaching message listing the allowed fields. **[OPEN namespace]** = deliberately extensible (`sample.composition`, `sample.geometry`, `system.configuration` — the designated home for instrument/station-specific settings).

```mermaid
classDiagram
    direction LR

    class Record {
    +String isaac_record_version
    +String record_id
    +String record_type
    +String record_domain
    +String source_type
    +String[] tags
    }

    class Sample["Sample [locked]"] {
    +object material
    +string sample_form
    +string electrode_type
    +object composition
    +object geometry
    +object library
    +string sample_id
    }
    Record *-- Sample

    class Context["Context [locked]"] {
    +enum environment
    +number/null temperature_K
    +enum temperature_basis
    +object reaction
    +object electrochemistry
    +object transport
    +object thermodynamics
    +object simulation_assumptions
    +object modulation
    }
    Record *-- Context

    class System["System [locked]"] {
    +enum domain
    +enum technique
    +object facility
    +object instrument
    +object configuration
    +object session
    }
    Record *-- System

    class Measurement["Measurement [locked]"] {
    +object processing
    +object energy_axis
    +array series
    +object qc
    }
    Record *-- Measurement

    class Computation["Computation [locked]"] {
    +object method
    +object spectroscopy
    +object slab_model
    +object potential_method
    +string output_quantity
    +object transition_state
    +string energy_reference
    +string notes
    +object corrections_applied
    }
    Record *-- Computation

    class Descriptors["Descriptors [locked]"] {
    +array outputs
    }
    Record *-- Descriptors

    class Assets["Assets (array) [locked]"] {
    +string asset_id
    +enum content_role
    +string uri
    +string sha256
    +string content
    +enum redistribution
    +string media_type
    +string notes
    +object citation
    +string caption_verbatim
    +object caption_highlights
    +array paper_conclusions_about_figure
    +string figure_label
    +number/string page
    +... 1 more
    }
    Record *-- Assets

    class Links["Links (array) [locked]"] {
    +enum rel
    +string target
    +enum basis
    +string notes
    }
    Record *-- Links

    class Timestamps["Timestamps [locked]"] {
    +string created_utc
    +string acquired_start_utc
    +string acquired_end_utc
    +string last_updated_utc
    +string revision_note
    +string split_operation
    +string derived_from_record_id
    }
    Record *-- Timestamps

    class Attribution["Attribution [locked]"] {
    +string uploaded_by
    +array contributors
    +object produced_by
    }
    Record *-- Attribution

    class Electrochemistry["Electrochemistry [locked]"] {
    +enum reaction
    +enum cell_type
    +enum control_mode
    +number potential_setpoint_V
    +number current_setpoint_mA_cm2
    +enum potential_scale
    +number scan_rate_mV_s
    +enum sweep_type
    +enum initial_sweep_direction
    +number/null potential_lower_V
    +number/null potential_upper_V
    +number potential_start_V
    +integer n_cycles
    +enum sweep_values_basis
    +... 11 more
    }
    Context *-- Electrochemistry

    class ReferenceElectrode["ReferenceElectrode [locked]"] {
    +enum type
    +string filling_solution
    +number offset_V_vs_SHE
    +enum offset_basis
    +string model
    }
    Context *-- ReferenceElectrode

    class PotentialVsRHE["PotentialVsRHE [locked]"] {
    +number/null value_V
    +number/null lower_V
    +number/null upper_V
    +enum rhe_basis
    +number uncertainty_V
    +enum ir_corrected
    +object conversion
    }
    Context *-- PotentialVsRHE

    class Transport["Transport [locked]"] {
    +array liquid_flow
    +array streams
    +array supply
    +enum flow_mode
    +number rotation_speed_rpm
    +object feed
    +string flow_mode_notes
    }
    Context *-- Transport

    class Series["Series [locked]"] {
    +string series_id
    +array independent_variables
    +array channels
    +object conditions
    +string data_source
    +string source_figure_ref
    +array source_figure_refs
    +string notes
    +string conditions_inherited_from
    }
    Measurement *-- Series

    class Method["Method [locked]"] {
    +enum family
    +enum functional_class
    +string functional_name
    +enum basis_type
    +string pseudopotential
    +number cutoff_eV
    +enum spin_treatment
    +enum dispersion
    +enum relativistic
    +object convergence
    +string kpoints
    +object smearing
    +string code
    +string code_version
    +... 2 more
    }
    Computation *-- Method

    class Spectroscopy["Spectroscopy [locked]"] {
    +object edge
    +object broadening
    +object transition
    +object site_average
    +string notes
    }
    Computation *-- Spectroscopy

    class EnergyAxis["EnergyAxis [locked]"] {
    +enum status
    +object detection
    +object gauge
    +object calibration
    +array ties
    +string notes
    }
    Measurement *-- EnergyAxis

    class SlabModel["SlabModel [locked]"] {
    +string surface_facet
    +number/string layers
    +string fixed_layers
    +string supercell
    +number vacuum_A
    +number lattice_constant_A
    +string adsorbate_coverage
    +string notes
    +boolean/string dipole_correction
    }
    Computation *-- SlabModel

    class Library["Library"] {
    +string plate_id
    +integer sample_no
    +number position_x_mm
    +number position_y_mm
    }
    Sample *-- Library
```

> **Attribution (2026-06-15)**: the tenth block — `uploaded_by` (server-stamped from the authenticated identity, tamper-proof) + `contributors[]` with roles `data_owner / performed_measurement / performed_analysis / curated_record` (+ ORCID). Whose data, who analyzed, who uploaded — queryable.

## The ten top-level blocks, one line each

The minimal record is Sample + System + Context + Measurement (+ Descriptors for evidence records): a measurement of a sample under stated conditions. Computation and all electrochemistry sub-blocks (Electrochemistry, Transport, the Potential Contract) are OPTIONAL domain layers — present for catalysis, absent for a plain ex-situ XRD/XPS/XAS of any material. **Attribution** is the tenth block (provenance; see its row below). One scalar-ish root field sits outside the blocks: **`tags[]`** — a free-form array of grouping labels (e.g. `["jcap-hte", "co2rr-flowcell"]`) for collecting records into datasets/campaigns without a typed link.

| Block | Role | One-line rule |
|---|---|---|
| **Sample** | the physical (or model) object | properties of the THING: identity, form, composition, geometry, plate position, `sample_id` |
| **Context** | applied conditions | the conditions the sample is under. Always: environment (ex_situ/in_situ/operando/in_silico) + temperature_K. Optionally, for electrochemistry: reaction, electrolyte, potential (the Potential Contract), feed. An ex-situ spectrum's Context is just environment + temperature. |
| **System** | how it was probed | facility, instrument, technique; `configuration` = the open namespace for station specifics |
| **Measurement** | observations | raw/derived data series + processing + qc; simulated observables use `role=simulated_observable` |
| **Computation** | method declaration ONLY | HOW the theory was done — never numerical results (those are descriptors or assets) |
| **Descriptors** | knowledge claims | the queryable scientific conclusions, with uncertainty and provenance |
| **Assets** | files | pointers with checksums; literature citations live on assets |
| **Links** | record graph | typed relations (`derived_from`, `same_sample_as`, ...) |
| **Timestamps** | record lifecycle | creation/acquisition/revision times (RFC3339, enforced) |
| **Attribution** | provenance | `uploaded_by` (server-stamped, tamper-proof) + `contributors[]` with roles + ORCID — whose data, who analyzed, who uploaded |

For the full placement decision tree, see the Block Boundary Doctrine (Validation-Rules) and the Potential Contract (Context).
