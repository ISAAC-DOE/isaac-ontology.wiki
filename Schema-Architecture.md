# ISAAC Record Architecture (v1.05)

**This diagram is GENERATED from `schema/isaac_record_v1.json`** by `tools/generate_schema_diagram.py`; CI fails if it goes stale.

Legend: **[locked]** = `additionalProperties: false` — unknown fields are rejected with a teaching message listing the allowed fields. **[OPEN namespace]** = deliberately extensible ([Open places](#open-places) below).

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
    +number/null potential_setpoint_V
    +number/null current_setpoint_mA_cm2
    +enum setpoint_basis
    +enum potential_scale
    +number scan_rate_mV_s
    +enum sweep_type
    +enum initial_sweep_direction
    +number/null potential_lower_V
    +number/null potential_upper_V
    +number potential_start_V
    +integer n_cycles
    +... 12 more
    }
    Context *-- Electrochemistry

    class ReferenceElectrode["ReferenceElectrode [locked]"] {
    +enum type
    +string filling_solution
    +number offset_V_vs_SHE
    +enum offset_basis
    +string model
    +object calibration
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

The diagram shows the first fields of each block. The page of each block describes all of them.

## The blocks, one line each

| Block | Role | One-line rule |
|---|---|---|
| **Sample** | the physical (or model) object | properties of the THING: identity, form, composition, geometry, how it was made, `sample_id` |
| **Context** | the conditions | what the sample is under: `environment` and `temperature_K` always; the reaction, the electrochemistry (with the Potential Contract), the transport of reactants, the pressure and atmosphere, a modulation, when the science calls for them |
| **System** | how it was probed | measured or computed, technique, facility, instrument, session; `configuration` = the open place for station specifics |
| **Measurement** | observations | data series + processing + energy axis + quality; simulated observables use `role: simulated_observable` |
| **Computation** | method declaration ONLY | HOW the theory was done, never numerical results (those are descriptors, series or assets) |
| **Descriptors** | the values | the queryable scientific results, each with unit and uncertainty, in blocks that say who or what generated them |
| **Assets** | files and sources | pointers with checksums; the cited paper and the database entry live here; small input files travel inside |
| **Links** | record graph | typed relations the source states (`derived_from`, `same_sample_as`, ...) |
| **Timestamps** | when | the record's creation, the acquisition, the last revision (RFC 3339) |
| **Attribution** | who | `produced_by` (who made the result), `contributors[]` with roles and ORCID, `uploaded_by` (stamped by the server) |

Six fields sit at the root, outside the blocks: `isaac_record_version`, `record_id`, `record_type`, `record_domain`, `source_type` and the optional `tags` ([Record-Overview](Record-Overview)).

A plain ex-situ spectrum of any material needs Sample, Context (environment and temperature), System, Measurement, Descriptors and Attribution. Computation and the electrochemistry and transport parts of Context are optional layers, present when the science calls for them. Which fields a record must carry is in Record-Overview, [section 7.1](Record-Overview#71-schema-validation-structural).

## Open places

Nearly everywhere else an unknown field is rejected. In these places a record may write its own keys. Reuse a key other records use before inventing one, and put the unit in the key (`pass_energy_eV`, `loading_nmol_Ni_mm2`).

| Open place | For |
|---|---|
| `sample.composition` | amounts and loadings of this sample ([Sample](Sample)) |
| `sample.geometry` | its dimensions ([Sample](Sample)) |
| `system.configuration` | settings of the station that have no field of their own ([System](System)) |
| `measurement.series[].conditions` | how one series differs from the record's context ([Measurement](Measurement)) |
| `context.transport.streams[].mole_fractions`, `supply[].dissolved_concentration_estimate.inputs` | one key per species; the numbers an estimate used ([Context](Context)) |
| `context.electrochemistry.anolyte`, `electrolyte.co_reactant` | further constituents beside name and concentration ([Context](Context)) |
| `assets[].citation`, `assets[].caption_highlights` | bibliographic details; how a figure was read ([Assets](Assets)) |
| `computation.corrections_applied` | one true or false per correction ([Computation](Computation)) |

The schema also leaves `sample.library`, `context.thermodynamics`, `context.simulation_assumptions`, `measurement.processing`, `measurement.processing.recipe_link`, `computation.method.convergence`, `computation.method.smearing`, the object form of a descriptor's `relative_to` and the deprecated `context.transport.feed.partial_pressures` unlocked. Do not add keys of your own there: write only the fields their pages describe.

For the full placement decision tree, see the Block Boundary Doctrine (Validation-Rules) and the Potential Contract (Context).
