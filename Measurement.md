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

**Normative Rule**: The Measurement block holds the **observables**: what was measured or simulated, reduced, calibrated or averaged as far as it needs to have physical meaning. What is concluded from them (an edge position, a Faradaic efficiency) is a descriptor.

## 3. Normative Object Structure

The Measurement block must adhere to the following structure:

```json
"measurement": {
  "series": [ ... ],
  "processing": { ... },
  "energy_axis": { ... },
  "qc": { ... }
}
```

`energy_axis` belongs to spectra, and every X-ray and photoelectron spectrum states it (section 3.4).

A record that holds results and no curve (the coordination number of an EXAFS fit, read from a table) has no `measurement`
block, with one exception: when the results come from a spectrum, the block holds `energy_axis` alone, without `series` and `qc`.

### 3.1 `measurement.series` (Mandatory, except in a block that holds `energy_axis` alone)
The `series` array defines the observable schema (axes + signals), not experimental repetition, sequencing, or iteration.
*   **Definition**: `series` describes the *shape* and *semantics* of the result (e.g., "This is an Energy vs Absorption dataset").
*   **Constraint**: Repeated cycles, time steps, or modulation phases are **not** separate series entries. A CV's cycles stay in one series, in recording order; a series that holds one cycle only says which in `conditions.cycle_number`, and a value read in one cycle says it in `at.cycle_number`. Experimental repetition, cycling, or stepping is represented via **Assets** (array instances) and **Context** (temporal or state alignment), not by duplicating series entries. The one exception is a protocol step with no result of its own (a pre-conditioning or post-test hold): its trace is a series of its own, with its `role` and conditions in `conditions` ([Record-Granularity](Record-Granularity.md#multi-step-protocols)).

Each entry in `series` represents a coherent dataset and must contain:

*   **`series_id`**: (String, Required) Identifier of this data series, unique within the record.
*   **`independent_variables`**: (List<Object>, Required) Defines the domain.
    *   *Constraint*: v1.05 recommends exactly one, but allows multiple. Order is meaningful (primary axis first).
    *   `name`: (String) e.g., "energy", "time".
    *   `unit`: (String) e.g., "eV", "s".
    *   *Example (2D)*: `[{"name": "energy", "unit": "eV"}, {"name": "delay", "unit": "ps"}]` for time-resolved spectra.
    *   **`values`**: (List<Number>, Optional) The curated data vector.
    *   `notes`: (String, Optional) What name and unit do not say.
*   **`channels`**: (List<Object>, Required) Defines the dependent variables.
    *   `name`: (String) e.g., "absorption", "current_density".
    *   `unit`: (String) e.g., "mu_normalized", "mA/cm2".
    *   `role`: (Enum) What the channel is to the result: `primary_signal` (the curve a characterization was made for, such as the absorption in a spectrum), `measured_response` (what a test measured, such as the current at a potential), `simulated_observable` (what was computed), `derived_signal` (computed from other channels, such as a Faradaic efficiency), `auxiliary_signal` (recorded beside it, such as a beam monitor), `control_readback` (the value a controlled quantity really had), `quality_monitor`.
    *   **`values`**: (List<Number>, Optional) The curated data vector, one number per point of the axis.
    *   **`string_values`**: (List<String>, Optional) For a channel of labels, in place of `values`, one per point: the phase present at each potential, the reaction step each energy belongs to.
    *   `notes`: (String, Optional) What name, unit and role do not say.

Five optional fields say where a series comes from:

| Field | Meaning |
|---|---|
| `data_source` | Where the numbers come from, when they are not the instrument's own: `digitized_from_published_figure`, or the output file of a code (`OSZICAR`). |
| `source_figure_refs` | (List<String>) The figures or tables of the source they were read from, as the source numbers them: `["Fig. 3a", "Table S2"]`. It says the numbers come from a publication, so the record is `source_type: literature` (`LITERATURE_SOURCE_UNDECLARED`). |
| `source_figure_ref` | (String) The same for one figure. Prefer the list. |
| `conditions_inherited_from` | (String) For a record cut out of a larger one: the `series_id` whose conditions this series took over. |
| `notes` | (String) Anything else a reader needs to use the series. |

**Unit Rule**: `unit` values come from the shared unit vocabulary ([Controlled-Vocabulary](Controlled-Vocabulary)). A known wrong spelling (`mA_cm-2`) is rejected with the right one named. A unit the vocabulary does not know is accepted; write it in plain ASCII and propose it. Unit strings are semantic identifiers, not display labels.

**Invariance Rule**: `measurement.series` must be invariant under reprocessing of the same raw data; changes in reduction parameters or algorithms create a new record, not a new series.

#### `series[].conditions` (open namespace) — the per-series operating point

Each series entry may carry an optional `conditions` object recording the operating point *for that series* (distinct from the record-level `context`, which holds the conditions shared by the whole record). It is **open**, so it adapts to any technique. The recurring keys, with the number of records that use them (of 6,412, 2026-12-22):

| Key | Records | Notes |
|---|---|---|
| `control_mode` | 238 | per-series acquisition mode |
| `electrolyte_name`, `electrolyte_concentration_M` | 222 | EC series condition |
| `feed_gas_composition` | 187 | EC/gas-feed series |
| `potential_setpoint_V` / `..._V_vs_RHE` | 101 | the applied point for this series |
| `sweep_type`, `initial_sweep_direction`, `potential_lower_V`, `potential_upper_V`, `potential_start_V`, `scan_rate_mV_s`, `n_cycles`, `sweep_values_basis` | new | a sweep's programme when it differs between series, or a sweep that was a protocol step: the same keys and meanings as in `context.electrochemistry`, potentials on the record's `potential_scale` |
| `potential_V_RHE`, `sweep_branch`, `cycle_number` | new | where on a sweep the series was taken: a spectrum recorded at 1.45 V_RHE on the anodic branch of cycle 2 of a CV. The same keys and meanings as in a descriptor's `at`; on a cyclic sweep a series located at `potential_V_RHE` states its branch (`SWEEP_BRANCH_UNSTATED`). A key that does not hold what it means draws `SWEEP_VALUE_INVALID` |

Reuse these spellings rather than inventing synonyms. **Do not** use `current_density_mA_cm-2` (deprecated unit grammar → `mA/cm2`) or `actual_iR_corrected_potential_V_vs_RHE` (the canonical home for a derived RHE potential is `context.electrochemistry.potential_vs_RHE`, the Potential Contract). For a non-EC technique, put that technique's per-series setpoints here with descriptive keys (e.g. a temperature point in a variable-T XRD scan).

A protocol step with no result of its own (a pre-conditioning hold, a post-test hold) is stored once, as a series of the next measurement's record (the one before when none follows; never both), with `role` (`pre_test` or `post_test`), `technique` and every condition in which it differs from `context` here: `control_mode`, setpoint and scale, `duration_s`, and for a sweep its limits, scan rate and cycle count. See [Record-Granularity](Record-Granularity.md#multi-step-protocols).

### 3.2 `measurement.processing`
Describes the reduction steps applied to transform raw data into the reported payload.
*   **`steps`**: (List<Enum>) Atomic processing steps applied, in order. Using atomic steps instead of compound strings avoids combinatorial explosion and enables precise querying (e.g., "find all records with iR_correction").
    *   Values come from the `measurement.processing.steps` controlled vocabulary (see the generated Controlled Vocabulary section below for the full authoritative list, which spans spectroscopy, electrochemistry, crystallography, and literature-mining pipelines).
*   **`recipe_link`**: (Object, Optional) The script or workflow that did the processing: `{rel, target}`.
    *   **`rel`**: always `processing_recipe`.
    *   **`target`**: the `asset_id` of the `processing_script` or `workflow_recipe` asset in this record, or the address of the workflow.
    *   It points to a file or a program. It is unrelated to the record's `links`, which join records.

**Deprecated**: `processing.type`, a compound string such as `"averaged_background_subtracted_normalized_spectrum"`. It stays valid on stored records; new records write `steps`.

### 3.3 `measurement.qc`
Structured flags indicating the validity of the observation.
*   **`status`**: (Enum) what is known about the measurement's quality. The generated Controlled Vocabulary section below is the authoritative list.
    *   `valid` = judged usable, and nothing known compromises it.
    *   `compromised` = usable, with a stated problem. Say what in `evidence` (`QC_COMPROMISED_NO_EVIDENCE`).
    *   `failed` = not usable as a result.
    *   `not_assessed` = no judgment exists: nobody checked it, the source marks it unassessed, it comes from a database that records no check, or it is a preprint or a deposited dataset its authors do not discuss and the source states no check. It says nothing for or against the data. A measurement that has run and awaits its check is `not_assessed`, never `pending`. `valid` with QC text saying the data were not checked draws `QC_VALID_BUT_NOT_ASSESSED`.
    *   `pending` = an intent record awaiting execution.
*   **`basis`**: (Enum, optional) where the status comes from: one value, chosen by the first rule below that applies.
    *   `publication` = the status follows a peer-reviewed source's own account of a published result: `valid` when it reports no defect, `compromised` or `failed` for a defect it reports. Use it even when the paper describes the authors' check.
    *   `source_flag` = the uploader copied the status, without running or re-reading the check, from a QC flag recorded in the source data (a database, an instrument pipeline's output), including a flag that marks the data unassessed.
    *   `producer_check` = the producing lab ran a check on this measurement, by hand or automated with pass/fail criteria, and states its outcome.
    *   `uploader_check` = the uploader checked the measurement against its raw data. Checking that a record transcribes its source is not a check of the measurement.
    *   `not_assessed` takes `source_flag` or no basis; `pending` takes none (`QC_BASIS_CONTRADICTS_STATUS`). Leave `basis` out when the status's origin is unknown.
*   **`evidence`**: (String) the sentence behind the status. For `compromised` or `failed`: what and why, e.g. "Saturation observed at peak". For `not_assessed`: where that comes from, e.g. "The source database marks these screening data unassessed." For `valid`: what was checked, when known.
*   **`assumptions`**: (List<String>) The judgment calls made while writing the record, one sentence each, so that a reader can check them: `"The axis label gives mA; read as mA/cm2, since the caption normalizes to the electrode area."` An assumption about a value never replaces the field that says so (`temperature_basis`, `pH_basis`, `uncertainty.basis`).
*   **`notes`**: (String) Anything else about the quality of the data.
*   **Reading the status.** Among measurements that have run (everything but `pending`), `valid` selects data someone judged usable, and `valid` with `not_assessed` selects everything not known to be compromised or failed: it leaves out `compromised`, `failed` and `pending`. The list of statuses can grow: a reader maps a status it does not know to `not_assessed` before filtering, never to `valid`.
*   **One `qc` for the whole block.** A series or a channel has no `qc` of its own: when only one of them has a defect, name it in `evidence`.

### 3.4 `measurement.energy_axis` (spectra)

A spectrum's energies are only as good as its energy axis. A measured spectrum reaches the experimental energy
scale through a calibration of its monochromator against a standard. A computed spectrum has no energy on that
scale of its own: its axis is relative
to a reference the code chooses (in a Bethe-Salpeter code such as OCEAN, the core offset C of an anchor
calculation), and it reaches that scale only through a calibration against a standard. This block says
which of these holds and how, so a reader can tell whether two spectra may be compared and how far their energies
can be trusted. Measured and computed spectra use the same block.

**Who states it.** Every measured X-ray absorption, emission or scattering spectrum (`XAS`, `HERFD-XAS`, `XES`, `RIXS`,
`XRS`), whatever the record takes from it, and every `XPS`, `UPS` or Auger record that holds an energy in eV or a spectrum
on an eV axis; a width, a splitting or a shift alone needs no zero. Without it the record draws `ENERGY_AXIS_NOT_STATED`.
Four answers pass:

| The source says | Write |
| :--- | :--- |
| what the axis was calibrated on | `absolute_calibrated` with the `calibration`, as far as the source describes it. A part it leaves out, often the energy, is named in `calibration.notes`. |
| only that the spectra were aligned to each other | `aligned`, and in `notes` what to |
| that no calibration was applied | `as_recorded`, and that in `notes` |
| nothing, in the text, the methods, the captions and the supporting information | `not_reported`. When a part could not be read, say in `notes` which. |

"Calibrated with a Cu foil" without a number stays without a number: groups set the same foil to 8979.0, 8980.3 or
8980.5 eV, and a value the source does not give would look like a fact. A calibration written in `system.configuration`
or in a note is found by no query; it belongs here. `XES`, `RIXS` and `XRS` have a second energy: the block describes the axis
the stored spectrum is plotted on, and the other one (the excitation energy, the elastic line that sets zero loss) goes in
`detection` or `calibration.notes`.

| Field | Type | Meaning |
| :--- | :--- | :--- |
| `status` | enum, required | The state of the axis this record stores (the series energies and the energy descriptors). `as_recorded`: used as the instrument or code wrote it, with no alignment or calibration applied, and `notes` say so. `not_reported`: the whole source does not say which of these holds. `aligned`: placed on an axis shared with other records (a computed series using one anchor's core offset; measured spectra aligned to a common reference), comparable within it but not on the experimental energy scale. `absolute_calibrated`: placed on the experimental energy scale, in eV, by the `calibration` below and under the convention it states. |
| `detection` | object | For a measured spectrum: how it was detected, as far as that sets its energy resolution and the shape of its features (below). |
| `calibration` | object | How the axis was placed on the experimental energy scale, and under which convention (below). |
| `gauge` | object | For a computed spectrum: the anchor and core offset it shares with its series, and its own run settings (below). |
| `ties` | array | Measured offsets to other gauges (below). |
| `notes` | string | What the source leaves unstated, such as a calibration it does not describe. |

**`detection`** (measured spectra): `mode` (`transmission`, `TFY`, `PFY`, `TEY`, `HERFD`, `XRS`, ...),
`incident_resolution_eV`, and for HERFD the `emission_line` the analyzer selects (e.g. `Ka1`, `Kb1,3`, `La1`),
`emission_energy_eV`, `analyzer` {`crystal`, `reflection`} and `analyzer_resolution_eV`. The effective core-hole
broadening of a HERFD spectrum depends on the final-state width of the selected line, so its features are sharper
than in conventional XAS and first-inflection and first-peak positions move. For X-ray Raman scattering (XRS): the
momentum transfer `q_inverse_angstrom` at the edge (always inverse angstrom; it changes slightly as the incident
energy is scanned; `XRS_WITHOUT_Q`), with `q_as_written` {`value`, `unit`} when the source writes one; when the
source gives only the scattering angle 2theta and the energies, compute \|q\| = sqrt(E_in^2 + E_out^2 - 2 E_in E_out
cos 2theta) / 1973.27 eV angstrom and say so in `notes` (not the crystallographic s = \|q\|/2pi). Also the
`scattering_angle_deg`, the `analyzer_energy_eV` (the outgoing energy E_out the analyzer selects) and, on a single
crystal, `q_direction_hkl`; the spectrum's axis is the energy loss E_in - E_out. A source may call XRS "XAS by inelastic scattering": the technique is XRS
(`XRS_TECHNIQUE_MISMATCH`). A computed and a measured XRS spectrum are matched on \|q\| for a powder, on \|q\| and direction for a crystal. Other
instrument settings stay in System.

**`calibration`.** What the axis was aligned to and the value it was set to: one standard, one feature with its
definition, the energy that feature was set to, and one constant shift. It means two things:

- **A measured spectrum:** the calibration of the instrument. The standard was measured (`standard_detection_mode`,
  `standard_acquisition`), its feature was set to a value, and the spectrum was shifted with it.
- **A computed series:** a choice, and the record still states the feature with its definition, the set value and
  the shift: which computed compound, which feature under which definition, set to which value, the shift that
  placed it there, and why when the work says (a group convention, a table, or simply picked). For example: "the
  first inflection of computed Cu metal, the maximum of the first derivative of its normalized spectrum, set to
  8979.0 eV, with a shift of +8811.7 eV". One calibration per series, edge and functional; the feature is located
  on the computed standard (usually the anchor). Nothing about measuring a standard applies.

ISAAC records the convention used and privileges none: groups set the same edge to different energies (the Fe or
Cu K edge of a foil is set to different values by different teams). A spectrum A is expressed on the convention of
a spectrum B set on the same standard material and feature definition (and, between two measured spectra, the
same standard detection mode) by `E_B = E_A + (reference_value_eV of B - reference_value_eV of A)`; equivalently,
`E - reference_value_eV` is the energy relative to the standard's feature, the same under any convention. A
computed series that set the first inflection of computed Cu metal to 8979.0 eV and a measurement that set the
first inflection of its Cu foil to 8979.0 eV are referenced to the same material, feature and value: that is how a
computed spectrum is compared with a measured one. What remains between the computed and the measured feature
(broadening, the standard's detection mode, the feature definitions where they differ) belongs to the comparison's
uncertainty. `CALIBRATION_INCOMPLETE` flags
a calibration without its standard, feature definition or set value, and a computed one without its shift.

| Field | Meaning |
| :--- | :--- |
| `standard` | The material whose feature was set: the measured standard (`Cu foil`, `LiF`), or for a computed series the computed compound (`Cu metal`, usually the anchor). |
| `standard_record_id` | The ISAAC record of the standard's spectrum: a measured standard with a record of its own, or the computed standard (often the anchor). Null otherwise; a reference channel recorded with the sample usually has no record of its own. |
| `standard_detection_mode` | Measured spectra only: how the standard was measured. It is often another mode than the sample's (`detection.mode`): a foil in transmission while the sample is in HERFD. The mode changes the shape of the feature and so where its definition locates it. |
| `standard_acquisition` | Measured spectra only: `same_scan` (recorded with the spectrum, as a reference channel), `same_session` or `other_session`. |
| `feature` | `name` and `definition` of the feature that was set. Always give the definition: on MnF2 and MnF3 F K, two definitions of the first peak move the computed shift between the two compounds by 1.5 eV. Examples: `first_inflection`, "maximum of the first derivative of the normalized spectrum"; `first_peak`, "first resolved peak at least 0.6 x maximum, at the experiment-matched broadening"; `centre_of_mass`, "centre of mass over 536-542 eV". |
| `reference_value_eV` | The energy the feature was set to: this record's convention, e.g. a Cu foil (or computed Cu metal) first inflection set to 8979.0 eV. Write the value the work used, even when other groups use another; never replace it with another convention's. It is not a claim about the edge's true energy. |
| `reference_source` | Where the set value comes from, when the work states it: a table, a paper, a group or beamline convention, or that it was simply chosen. Left out when the work does not say. Never invented. |
| `shift_applied_eV` | The constant shift that places the axis on the stated convention: `E_calibrated = E_before + shift_applied_eV`, so that the standard's feature lies at `reference_value_eV`. `E_before` is the axis before calibration: for a measured spectrum, the monochromator reading; for a computed spectrum, the code's energy (for a BSE series, with the gauge's core offset added back; for OCEAN, the absspct energy plus C). The energies this record stores (series and descriptors) are after the shift. Required for a computed spectrum. |
| `uncertainty` | Measured: `experimental_eV` (the uncertainty of placing the standard's feature at its set value, null when not stated). Computed: `broadening_sweep_eV` (half the range of the feature's position over the broadening sweep). |
| `notes` | Anything the fields do not say, such as per-scan shifts or what the source leaves unstated. |

**`gauge`** (computed spectra; defined for method family `BSE`). `anchor_record_id`, `core_offset_eV` and
`core_offset_source` name the anchor and the core offset the series shares; every other field describes this
record's own run. Spectra share a gauge when they use one anchor and core offset, one base functional, the same U
on any species they share, and the same absorber pseudopotential and core-level projectors, core-hole treatment,
screening model and scale factor, and code major version; their screening radii need not be equal once both are
at least 9 Bohr. Recorded elsewhere in the record and not required to match: the dielectric constant (set per
compound on purpose), k-point grids, band counts, cell size and the code's minor version.

| Field | Meaning |
| :--- | :--- |
| `anchor_record_id` | The record of the anchor calculation whose core offset C this series uses. The anchor is a record, never a number alone: two anchors of one compound can differ (two 64-atom LiF anchors: 137.059 and 137.129 eV). The anchor record carries `calibration_of` links to the records that use it (Links). |
| `core_offset_eV`, `core_offset_source` | The value of C this run used, frozen from the anchor, and how the anchor computed it. OCEAN's absspct energy is E - C; adding C back gives the axis the calibration shifts. |
| `functional` | This run's functional with its U, e.g. `PBE+U (Mn 1.5 eV)`, `r2SCAN`. U can select a different electronic basin. |
| `magnetic_state` | This run's magnetic state: `non-spin-polarized`, `FM`, or which AFM ordering. With the functional and U it selects the basin; two records of one compound in different magnetic states are two models. |
| `absorber_pseudopotential`, `core_level_projectors` | The absorber's pseudopotential, and the source of its core-level projectors (OCEAN's OPF projectors set the core-hole potential). |
| `screening_radius_bohr`, `screening_grid_rmax_bohr` | The radius of the screening shells, and the extent of the screening calculation's radial grid. The grid must extend more than 2 Bohr beyond the shells. |
| `core_hole` | `full` or `half`. |
| `screening_model`, `screening_scale_factor` | e.g. `RPA` and 0.8. |
| `code_major_version` | e.g. `OCEAN 3`. |
| `total_offset_added_to_axis` | Must be false. The total offset that OCEAN's core_shift.log reports is diagnostic: the spectrum already contains it. |
| `transfer_residual_eV` | The uncertainty each comparison between different cells adds in this gauge (default 0.3 eV when absent). |

**`ties`.** A measured offset between this record's gauge and another: `to_record_id` (a record in the other
gauge, usually its anchor), `offset_eV` (E on the target's axis = E on this record's axis + `offset_eV`, for the
feature in scope), `sigma_eV` (null until measured), `scope` {`compound`, `edge`, `feature` {`name`,
`definition`}} and `notes`. `offset_eV` is the feature's energy on the target's axis minus its energy on this record's axis; the other direction is the negative. A tie holds for the compound, edge and feature it was measured on, for example two
functionals' anchors tied on one compound's O K first peak.

**Comparing two spectra.** Spectra in one gauge share one energy axis. A differential between them (`edge_shift`,
kind `differential`, with `relative_to`) needs no absolute calibration when both use the same broadening and the
same feature definition; a comparison between different cells (another compound, or the same compound in another
supercell) still carries the gauge's transfer residual. Spectra in different gauges, or a computed and a measured
spectrum, compare through their calibrations and ties. Calibrations on the same standard, feature definition and
standard detection mode but set to different values convert by the difference of the set values (above). A calibration both share cancels only when the
standard, the feature definition and the detection mode are the same; independent uncertainties combine, and a tie used
outside its scope adds the transfer residual.

**Checks** (warnings): `ENERGY_AXIS_NOT_STATED` (a measured spectrum, or a computed one that reports an edge or peak
energy, does not say what its energies refer to), `CALIBRATION_INCOMPLETE`, `GAUGE_INCOMPLETE`, `TIE_WITHOUT_SCOPE`, `SCREENING_GRID_TOO_SMALL`,
`TOTAL_OFFSET_ADDED_TO_AXIS`, and for the transition operator and XRS `XRS_TECHNIQUE_MISMATCH`, `XRS_WITHOUT_Q`,
`QUADRUPOLE_WITHOUT_WAVE_VECTOR` and `Q_CONVERSION_MISMATCH` (Validation-Rules; Computation, section 7.7). When a source gives a computed energy in eV without saying
how its axis was placed, store the value as it gives it, with status `not_reported`.

The spectra in the served examples are illustrations: their energies and calibrations were written for teaching. Two of them set
a Cu foil to different energies (8979.0 and 8980.5 eV) on purpose.

A photoelectron spectrum has its reference in the same block: the line or edge its binding energies were set to. Charging
moves a spectrum by a volt or more, and groups set C 1s to 284.5, 284.8 or 285.0 eV:

```json
"energy_axis": {
  "status": "absolute_calibrated",
  "calibration": {
    "standard": "adventitious carbon",
    "feature": {
      "name": "C 1s",
      "definition": "maximum of the fitted C-C/C-H component"
    },
    "reference_value_eV": 284.8
  }
}
```

For a metal in contact with the spectrometer the standard is often `Fermi edge of the sample`, with `reference_value_eV` 0. The
block says what the binding energies were finally set to. How the spectrometer itself was calibrated (Au 4f7/2, Cu 2p3/2) is a
different step and goes in `calibration.notes`. Adventitious carbon is a convention with known limits; ISAAC records that it
was used and does not judge it.

A computed Cu K spectrum of CuO: the first inflection of the computed Cu metal anchor was set to 8979.0 eV
([`examples/ocean_xas_calibrated_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/ocean_xas_calibrated_record.json)):

```json
"energy_axis": {
  "status": "absolute_calibrated",
  "gauge": {
    "anchor_record_id": "01JFH8SPECXAS0000000000001",
    "core_offset_eV": 151.7,
    "core_offset_source": "computed on the Cu metal anchor at r = 9.5 Bohr, then frozen for the series",
    "functional": "PBE",
    "magnetic_state": "AFM (tenorite ground-state ordering)",
    "absorber_pseudopotential": "ONCVPSP Cu, norm-conserving",
    "core_level_projectors": "OPF projectors generated for the Cu 1s core hole",
    "screening_radius_bohr": 9.5,
    "screening_grid_rmax_bohr": 12.0,
    "core_hole": "full",
    "screening_model": "RPA",
    "screening_scale_factor": 0.8,
    "code_major_version": "OCEAN 3",
    "total_offset_added_to_axis": false
  },
  "calibration": {
    "standard": "Cu metal",
    "standard_record_id": "01JFH8SPECXAS0000000000001",
    "feature": {
      "name": "first_inflection",
      "definition": "maximum of the first derivative of the anchor's normalized spectrum, located once at the series' nominal broadening"
    },
    "reference_value_eV": 8979.0,
    "reference_source": "set to the value this group uses for the first inflection of its measured Cu foil",
    "shift_applied_eV": 8811.7,
    "uncertainty": {
      "broadening_sweep_eV": 0.1
    }
  }
}
```

A measured HERFD spectrum of CuO, its monochromator calibrated on a Cu foil recorded in transmission in the same
scan ([`examples/ex_situ_xanes_cuo2_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/ex_situ_xanes_cuo2_record.json)):

```json
"energy_axis": {
  "status": "absolute_calibrated",
  "detection": {
    "mode": "HERFD",
    "emission_line": "Ka1",
    "emission_energy_eV": 8047.8,
    "analyzer": {
      "crystal": "Si",
      "reflection": "(444)"
    },
    "incident_resolution_eV": 0.3,
    "analyzer_resolution_eV": 0.6
  },
  "calibration": {
    "standard": "Cu foil",
    "standard_detection_mode": "transmission",
    "standard_acquisition": "same_scan",
    "feature": {
      "name": "first_inflection",
      "definition": "maximum of the first derivative of the Cu foil's normalized absorption"
    },
    "reference_value_eV": 8979.0,
    "shift_applied_eV": -0.6,
    "uncertainty": {
      "experimental_eV": 0.1
    }
  }
}
```

## 4. Prohibitions

To maintain semantic stability, the Measurement block **must not contain**:

1.  **Raw/Bulk Data**: Massive raw binary dumps or instrument logs belong in **Assets**. However, **Production-Level Data** (the final, curated, normalized vectors) **must** be embedded in `measurement.series` via the `values` field whenever you hold them. A record from a paper whose data you do not have leaves `series` empty (section 4.1).
2.  **Environmental Variables**: A temperature, a pressure or a feed that holds for the whole record belongs in **Context**. Only what differs from one series to the next stands in `series[].conditions`.
3.  **Instrument Configuration**: Detector settings, Monochromator crystals, or Slit sizes belong in **System**. How the energy axis was calibrated (standard, feature, set value, shift) and the detection settings that set a spectrum's energy resolution (mode, emission line, analyzer, resolutions) are `measurement.energy_axis`.
4.  **Scientific Claims**: "Peak position = 8980 eV" is a **Descriptor**. The Measurement block contains the data itself.
5.  **Derived Quantities**: Faradaic efficiencies, turnover frequencies, selectivities, and other values calculated from raw observables are **Descriptors**, not Measurements. Only the raw observables from which they were derived (e.g., current vs time, GC concentrations in ppm, HPLC peak areas) belong in `measurement.series`. See the Faradaic Efficiency guidance under Example 2b for the one narrow exception (multi-point FE traces).

### 4.1 Literature Records and Empty Series

When `source_type = "literature"`, raw measurement data is typically not available from the publication. In this case:

*   `measurement.series` **may be empty** (`[]`). The record remains valid because the scientific claims are fully captured in the `descriptors` block.
*   `measurement.processing.steps` should still record the analysis steps used by the original authors, using atomic vocabulary values (e.g., `["gc_analysis", "hplc_analysis", "fe_calculation"]`), providing provenance for how the descriptors were derived.
*   `measurement.qc` should reference the peer-review status and any visible quality indicators (e.g., error bars in figures). A peer-reviewed result its source reports without a defect is `valid` with `basis` `publication`; a defect the source reports makes it `compromised` or `failed` with the same basis; a published dataset the source marks unassessed is `not_assessed` with `basis` `source_flag`.

This is not limited to electrochemistry: an ex-situ literature XRD or XPS claim is the same case — `series = []`, with the descriptors carrying the conclusions (e.g., `phase_fraction`, `binding_energy`).

## 5. Shared Abstraction for Comparison

**Rule**: Experiment and Simulation must share the same `measurement.series` abstraction.
*   An experimental XAS spectrum and a simulated XAS spectrum both have the photon energy in eV as their axis (`energy`, or `incident_energy` where an emission energy exists too) and an `absorption` channel: in `mu_normalized` for a measured spectrum; a computed spectrum may carry its code's intensity unit (`ocean_intensity_au`) and is normalized before an overlay.
*   This isomorphism enables agents to automatically overlay and compare theoretical predictions with experimental reality.
*   Overlaying them on one energy axis needs both `energy_axis` blocks: the computed spectrum's calibration and the measured spectrum's (section 3.4).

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
      "conditions": { "cycle_number": 3 },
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
    "recipe_link": { "rel": "processing_recipe", "target": "fe_calculation_script" }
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
  "processing": { "steps": ["broadening", "energy_alignment", "calibration"] },
  "energy_axis": {
    "status": "absolute_calibrated",
    "calibration": {
      "standard": "Cu metal",
      "feature": { "name": "first_inflection", "definition": "maximum of the first derivative of the computed Cu metal spectrum" },
      "reference_value_eV": 8979.0,
      "reference_source": "set to the value this group uses for its measured Cu foil",
      "shift_applied_eV": 8977.2
    }
  },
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

**`measurement.energy_axis.calibration.standard_acquisition`** — Measured spectra only: when the standard of a calibration was measured relative to the spectrum. same_scan: recorded with it (a reference channel). same_session: in the same beamtime. other_session: another time.
```
same_scan, same_session, other_session
```

**`measurement.energy_axis.detection.q_as_written.unit`** — Unit of a measured momentum transfer as the source states it.
```
inverse_angstrom, inverse_bohr, inverse_nm
```

**`measurement.energy_axis.gauge.core_hole`** — Core-hole treatment of a computed spectrum's final state.
```
full, half
```

**`measurement.energy_axis.status`** — How a spectrum's energy axis stands, for the axis the record stores (the series energies and the energy descriptors). as_recorded: used as the instrument or code wrote it, no alignment or calibration applied; notes say so. aligned: placed on an axis shared with other records (a computed series using one anchor's core offset; measured spectra aligned to a common reference, named in notes), comparable within it but not on the experimental energy scale. absolute_calibrated: placed on the experimental energy scale, in eV, by the calibration stated here and under the convention it states. not_reported: the whole source does not say which of these holds; its energies compare only within the source.
```
as_recorded, aligned, absolute_calibrated, not_reported
```

**`measurement.energy_axis.techniques`** — The techniques whose measured records state their energy axis in measurement.energy_axis (ENERGY_AXIS_NOT_STATED). An X-ray absorption, emission or scattering spectrum always states it. A photoelectron or Auger spectrum states it when the record holds an energy in eV or a spectrum on an eV axis; a composition alone does not need it. When the source does not say how the axis was calibrated, status 'not_reported' passes.
| technique | when |
|---|---|
| `Auger_electron_spectroscopy` | `with an energy` |
| `HERFD-XAS` | `always` |
| `RIXS` | `always` |
| `UPS` | `with an energy` |
| `XAS` | `always` |
| `XES` | `always` |
| `XPS` | `with an energy` |
| `XRS` | `always` |

**`measurement.processing.publication_extraction_steps`** — Processing steps that mean the record's numbers were extracted from a publication. A record carrying one is source_type literature (LITERATURE_SOURCE_UNDECLARED).
```
digitized_from_published_figure, user_verified_digitization_rules
```

**`measurement.processing.steps`** — Atomic processing steps applied to transform raw data into the reported payload. Use a list of steps instead of compound strings. Extended 2026-06-11 with literature-mining pipeline steps (figure digitization, verification, record splitting).
```
background_correction, averaging, normalization, calibration, iR_correction, steady_state_extraction, gc_analysis, hplc_analysis, nmr_analysis, icpms_quantification, fe_calculation, spectrum_merging, energy_alignment, broadening, digitized_from_published_figure, user_verified, manual_record_split, user_verified_digitization_rules, duplicate_condition_deduplication, energy_referencing, thermodynamic_summation, rietveld_refinement, exafs_fitting, linear_combination_fitting, peak_fitting, equivalent_circuit_fitting, article_style_replot_checked, overlay_comparison_checked
```

**`measurement.qc.basis`** — Where the status comes from; one value, chosen by the first rule that applies. publication = the status follows a peer-reviewed source's own account of a published result (valid when it reports no defect; compromised or failed for a defect it reports), even when the paper describes the authors' check. source_flag = the uploader copied the status, without running or re-reading the check, from a QC flag recorded in the source data (a database, an instrument pipeline's output), including a flag that marks the data unassessed. producer_check = the producing lab ran a check on this measurement, by hand or automated with pass/fail criteria, and states its outcome. uploader_check = the uploader checked the measurement against its raw data (checking a transcription is not a check of the measurement). not_assessed takes source_flag or no basis; pending takes none. Leave it out when the status's origin is unknown.
```
producer_check, uploader_check, publication, source_flag
```

**`measurement.qc.status`** — Quality control status of the measurement. What is known about the measurement's quality. valid = judged usable, and nothing known compromises it. compromised = usable, with a stated problem (say what in evidence). failed = not usable as a result. not_assessed = no judgment exists: nobody checked it, the source marks it unassessed, it comes from a database that records no check, or it is a preprint or a deposited dataset its authors do not discuss and the source states no check; it says nothing for or against the data, and a measurement that has run and awaits its check is not_assessed. pending = an intent record awaiting execution. qc.basis says where the status comes from. The list can grow: a reader that meets a status it does not know treats it like not_assessed, never like valid.
```
valid, compromised, failed, not_assessed, pending
```

**`measurement.series.channels.role`** — Semantic role of a data channel.
```
primary_signal, measured_response, simulated_observable, derived_signal, auxiliary_signal, control_readback, quality_monitor
```

<!-- END GENERATED:vocab -->
