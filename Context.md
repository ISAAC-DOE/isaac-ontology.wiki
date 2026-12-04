# Context Definition v1.05

## 1. Definition

The **Context Block** is the semantic container that defines the external conditions, thermodynamic state, and environmental assumptions under which the record’s evidence applies. It answers the question: *Under what conditions was this entity observed?*

It holds the **Setpoints and Assumptions** of the record — the constraints imposed on the system (the four-way separation from Sample, Measurement, and Descriptors is detailed in section 2.2).

## 2. Role and Scope

### 2.1 Role
The Context block normalizes the environment across diverse domains. Whether a temperature is applied via a heater in a lab or a thermostat in a Molecular Dynamics simulation, it appears in the Context block as `context.temperature_K`. This enables agents to query conditions (e.g., "Find all spectra taken at pH 7") without understanding the specific hardware or software used to achieve them.

### 2.2 Scope
*   **Record-Scoped**: The Context applies to the specific temporal window or logical scope of the record. It does not describe the history of the sample (Provenance) or the global state of the facility (System).
*   **Normative**: Optional, but when present it is the authoritative source for environmental conditions.
*   **Separation**: Context parameters must be strictly separated from:
    *   **Sample**: What the material *is* (Identity).
    *   **Measurement**: What was *observed* (Response).
    *   **Descriptors**: What was *concluded* (Interpretation).
*   **Generality**: The electrochemistry, transport, and simulation_assumptions sub-blocks are all optional, tailored layers. For a bare ex-situ spectrum of an arbitrary sample (XRD/XPS/XAS of any material), Context may contain only `environment = ex_situ` and `temperature_K` — and the record is still complete and first-class.

## 3. Normative Structure

The Context block is composed of specific normative objects. Ad-hoc fields at the top level are prohibited.

### 3.1 `context.environment`
The high-level category of the environment.
*   **Type**: Enum
*   **Values**:
    *   `ex_situ`: Ambient, non-reactive conditions, often post-preparation.
    *   `in_situ`: Environment matches operation conditions, but the device is not necessarily functioning/active.
    *   `operando`: Device is active and functioning under relevant reaction conditions during measurement.
    *   `in_silico`: Purely computational/theoretical environment.
*   **Enforcement Rules**:
    *   If `in_silico`: The `electrochemistry` block describes model intent (e.g., Computational Hydrogen Electrode conditions), not physical cell state.
    *   If `operando`: at least one active driving condition must be specified — an electrochemical setpoint (`potential_setpoint_V` / `current_setpoint_mA_cm2`) or sweep (`control_mode` `potentiodynamic` with its window, see "Sweeps (CV, LSV)"), OR a non-electrochemical one (a reactive `transport.feed`, an elevated `temperature_K`). Operando is not exclusively electrochemical: an operando XRD under reactive gas flow, or operando heating with no applied potential, is a valid first-class record.

### 3.1b `context.reaction` (the one home of the reaction, for every kind of chemistry)
The chemical transformation the record is about. It serves every kind of catalysis and chemistry, not only electrochemistry. **Required on performance records** (`MISSING_REACTION`); optional elsewhere (a spectrum of a pellet has no reaction).
*   **`name`**: (Required) Controlled token for WHAT is transformed, from `context.reaction.name` (listed in the vocabulary appendix below). Electrochemical: `CO2RR`, `CORR`, `OER`, `HER`, `ORR`, `HOR`, `N2RR`, `NO3RR`, `urea_synthesis`, ... Thermal and molecular: `NH3_synthesis`, `CO_oxidation`, `methanol_synthesis`, `methane_dry_reforming`, `propane_dehydrogenation`, `acetylene_semihydrogenation`, `NH3_SCR`, `hydroformylation`, ... A reaction that is not listed is added through a vocabulary proposal; never invent a token in a record.
*   **`drive`**: (Required) WHAT DRIVES it: `electrochemical` (an applied potential or current), `thermal` (temperature), `photochemical` (light), `photoelectrochemical` (light plus an applied bias), `plasma`, `mechanochemical`, `biochemical`. The token and the drive are independent: photocatalytic CO2 reduction is `name: CO2RR, drive: photochemical`.
*   **`catalysis`**: (Required) `heterogeneous` (a solid catalyst, electrodes included), `homogeneous` (a dissolved molecular catalyst), `enzymatic`, or `uncatalyzed`.
*   **`equation`**: (Optional) Balanced overall equation, e.g. `N2 + 3 H2 -> 2 NH3`, when the token alone does not fix the stoichiometry or the products.
*   **`notes`**: (Optional) Free text about the reaction.
*   **Consistency rules**: a measured `electrochemical` or `photoelectrochemical` reaction requires the `context.electrochemistry` block (the cell, the control mode, the applied potential or current), and an electrochemical control mode requires an electrochemical drive (`REACTION_DRIVE_INCONSISTENT`). A calculation of an electrochemical reaction has no cell: its potential treatment lives in `computation.potential_method` and `context.simulation_assumptions`.
*   **Deprecated**: `context.electrochemistry.reaction`. Stored records that still carry it keep validating on the old field with a `REACTION_FIELD_DEPRECATED` warning. When both are present they must agree (`REACTION_MISMATCH`). New records state the reaction here only.

Examples:
```json
"reaction": {"name": "CO2RR", "drive": "electrochemical", "catalysis": "heterogeneous"}
"reaction": {"name": "NH3_synthesis", "drive": "thermal", "catalysis": "heterogeneous", "equation": "N2 + 3 H2 -> 2 NH3"}
"reaction": {"name": "hydroformylation", "drive": "thermal", "catalysis": "homogeneous"}
"reaction": {"name": "water_splitting", "drive": "photochemical", "catalysis": "heterogeneous"}
```
A thermally driven record states the actual reaction temperature in `context.temperature_K`, the gas feed in `context.transport.feed` and the total pressure in `context.thermodynamics.pressure_Pa`. The ambient default of 298.15 K is wrong for a reactor run at 673 K.

### 3.2 `context.thermodynamics`
Macroscopic state variables imposed on the system.
*   **`pressure_Pa`**: Total pressure (Scalar).
*   **`atmosphere`**: Composition of the externally imposed bulk gas phase (e.g., "Air", "Ar", "UHV") (String).
    *   *Constraint*: Specific species partial pressures belong in `context.transport.feed.partial_pressures`.
    *   *Note*: `temperature_K` is NOT in thermodynamics — it is the top-level required field `context.temperature_K` (see 3.3).

### 3.3 `context.electrochemistry`
For records involving electrochemical cells or half-cell simulations.
*   **`reaction`**: DEPRECATED. The reaction lives in `context.reaction` (section 3.1b), which serves every kind of chemistry. Kept only so stored records validate; when present it must equal `context.reaction.name`.
*   **`cell_type`**: (Enum, **required on electrochemical performance records**) The cell body. Performance is a property of a catalyst in a cell; without the cell, two performance records cannot be compared (`CELL_TYPE_MISSING`).
    *   Values: `flow_cell`, `microfluidic_flow_cell`, `h_cell`, `beaker_cell`, `gde_cell`, `mea_cell`, `zero_gap_cell`, `coin_cell`, `scanning_droplet_cell`. `not_reported` when the source does not state the cell; never a guessed cell. `three_electrode` names the wiring, draws a `DEPRECATED_CELL_TYPE` warning and stays in the enum only so stored records validate (see "cell_type = cell BODY" below).
    *   `gde_cell`, `mea_cell` and `zero_gap_cell` are fed cells and require `context.transport.feed` (section 3.4). `mea_cell` and `zero_gap_cell` are two-electrode devices with a required device description (see "Full-cell electrolyzers" below).
*   **`control_mode`**: (Enum) `potentiostatic`, `galvanostatic`, `potentiodynamic`, `open_circuit`, `mixed`.
    *   Use `potentiodynamic` for techniques that sweep potential (CV, LSV). A sweep has no single potential: see "Sweeps (CV, LSV)" under the Potential Contract.
*   **`electrolyte`**: (Object) Canonical structured form:
    *   **`name`**: (String, Required) Chemical name of the electrolyte (e.g., "KHCO3", "HClO4").
    *   **`concentration_M`**: (Scalar, Required) Molar concentration.
    *   **`co_reactant`**: (Object, Optional) A second solute the electrolyte carries for the reaction, `{name, concentration_M, notes}`: 1 M KOH + 0.33 M urea is `{"name": "KOH", "concentration_M": 1.0, "co_reactant": {"name": "urea", "concentration_M": 0.33}}`.
    *   *Prohibition*: Free-text composition strings (e.g., "1.0 M KHCO3") are not permitted. Use the structured `name` + `concentration_M` fields.
*   **`pH`**: (Scalar) Acid-base scale.
    *   **`pH_basis`**: (Enum) `measured`, `nominal`, `buffered_assumed`.
    *   *Prohibition*: pH estimated from simulation post-processing is a **Descriptor**, not Context.
*   **`temperature_K`**: (Number or `null`, **REQUIRED whenever context is present**) — lives at the context TOP LEVEL (`context.temperature_K`), not inside thermodynamics. `null` only when the source does not state it, with `temperature_basis` `not_reported`.
*   **`temperature_basis`**: (Enum, optional) Where `temperature_K` comes from: `stated` (the source or the instrument gives the number), `room_temperature` (the source says room temperature without a number: store 298.15 K), `not_reported` (the source does not say: `temperature_K` is `null`). `temperature_K` may be `null` only with `not_reported`, and `not_reported` requires `null`. A default is never a stated temperature: the ambient 298.15 K written in for a reactor run at 673 K is the error this field exists to prevent.
*   **`reference_electrode`**: (Object) Structured specification of the physical reference: `{type, filling_solution, offset_V_vs_SHE, offset_basis, model}`. See "The Potential Contract" below. The old free-text string form is deprecated and rejected.
*   **`potential_scale`**: (Enum) The thermodynamic scale of reported potentials (e.g., `RHE`, `SHE`).
*   **`potential_setpoint_V`**: (Scalar) The applied potential vs the declared scale.
    *   *Constraint*: Invalid without `potential_scale`.
    *   *Constraint*: When `potential_scale` names a physical electrode, the structured `reference_electrode` object is required. (`scale_is_converted` no longer exists — conversion status lives in `potential_vs_RHE`.)
    *   *Prohibition*: Open Circuit Potentials (OCP) are **Measured Responses** and belong in the Measurement Payload, not Context.
*   **`current_setpoint_mA_cm2`**: (Scalar) The applied current density.
*   **`scan_rate_mV_s`**: (Scalar, Optional) Potential sweep rate of a sweep (CV, LSV), in mV/s, positive whatever the direction (`SWEEP_VALUE_INVALID`). Essential for interpreting kinetic vs capacitive contributions.
*   **`sweep_type`**: (Enum, Optional) `cyclic` (back and forth between the limits, `n_cycles` times) or `linear` (one sweep in one direction, an LSV). Stated whatever technique recorded the data: an operando XAS or Raman record taken during a CV is `cyclic`.
*   **`initial_sweep_direction`**: (Enum, Optional) `anodic` (positive-going, potential increasing) or `cathodic` (negative-going). On a linear sweep it is the only direction; on a cyclic sweep it is the branch that came first.
*   **`potential_lower_V`**, **`potential_upper_V`**: (Scalar or `null`, Optional) The lower and upper limits of a sweep, on `potential_scale`, whatever the direction. They are the applied potential, as programmed or read back, and never iR-corrected. `null` means the source states no such limit: a window with one known limit writes the other as `null` rather than leaving it out (`SWEEP_LIMITS_INCONSISTENT`, `SWEEP_LIMITS_WITHOUT_SCALE`). A sweep's limits go here, never in `potential_setpoint_V`.
*   **`potential_start_V`**: (Scalar, Optional) Where the sweep started, on `potential_scale`: inside the window or at one of its limits (a CV may start at the open-circuit potential).
*   **`n_cycles`**: (Integer ≥ 1, Optional) How many cycles the protocol ran: sweep cycles of a cyclic sweep (one cycle is one sweep up and one down), or charge–discharge cycles of a galvanostatic cycling protocol. It is a count, never an index. The cycle a value or a series comes from is `cycle_number`, in the descriptor's `at` or in `series[].conditions`: a file holding cycle 2 of a CV has `cycle_number` 2, and `n_cycles` is the number of cycles that were run. A linear sweep has none (`CYCLES_ON_A_LINEAR_SWEEP`). Cycles run before this measurement, such as an accelerated durability test before an LSV, are the sample's history, not this record's `n_cycles`. A record that also carries `context.modulation` for the same drive states the same number in both.
*   **`sweep_values_basis`**: (Enum, Optional) Where the sweep's programme values (limits, start, scan rate, cycles) come from: `programmed` (set on the potentiostat, or stated by the source as the programme), `measured_readback` (derived from the recorded potential and time), `not_reported`.
    *   These fields describe a sweep. On a record whose `control_mode` is not `potentiodynamic` or `mixed` they draw `SWEEP_FIELDS_WITHOUT_SWEEP` (`n_cycles` excepted, since it also counts charge–discharge cycles). A sweep that was a protocol step with no result of its own (a conditioning CV before a hold) is a series of its own, with these keys in its `series[].conditions`; it makes that series a sweep, not the record. When the sweep differs between series, each series states it there under the same keys, on the record's `potential_scale` unless the series states its own `potential_scale` in its conditions (a protocol step measured on another scale, as in [Record-Granularity](Record-Granularity.md#multi-step-protocols)).
*   **`ir_compensation`**: (Object, Optional) iR compensation applied during measurement.
    *   **`method`**: (Enum) `none`, `automatic`, `manual`, `post_hoc`, `EIS_based`.
    *   **`percent`**: (Scalar) Percentage of iR compensation applied (e.g., 85).

### 3.4 `context.transport`
External mass transport conditions imposed on the sample.
*   **`flow_mode`**: (Enum) `stagnant`, `flowing_liquid`, `bubbling_gas`, `gas_diffusion`, `rotating_disk`. (Note: `flow_cell` is a `cell_type`, NOT a `flow_mode`.)
*   **`rotation_speed_rpm`**: (Scalar).
    *   *Constraint*: Valid only if `flow_mode` is `rotating_disk`.
*   **`feed`**: (Object; **required when `cell_type` is `gde_cell`, `mea_cell` or `zero_gap_cell`**, `FEED_UNDECLARED`) The reactant stream the cell is fed. What a gas-diffusion or membrane cell is fed decides the reaction environment, so it is part of the cell description. For a two-electrode device, name the side in `notes` ("cathode"); a liquid anolyte goes in `context.electrochemistry.anolyte`.
    *   **`phase`**: (Enum) `gas`, `liquid`.
    *   **`composition`**: (String) e.g., "CO2", "0.1M KHCO3".
    *   **`flow_rate`**: (Scalar) Value.
    *   **`flow_rate_unit`**: (String) e.g., "sccm", "mL/min".
    *   **`partial_pressures`**: (Map<String, Scalar>) Optional map of species to pressure (e.g., `{"CO2": 1.0}`).
    *   *Prohibition*: Do not include "conversion" or "outlet composition" (Measurement/Descriptors).

### 3.5 `context.simulation_assumptions`
For `in_silico` records, the model-level handling of physical conditions.
*   **`solvation_model`**: (Enum) `none`, `implicit`, `explicit` — the ONLY field defined in v1.05.

*   *Prohibition*: Numerical/engine parameters (dielectric constant, applied field, thermostat, barostat, time steps, k-point meshes, energy cutoffs, smearing widths) belong in **Computation.method**, not Context. They are not Context fields in v1.05; if intended as such, the schema must be amended first.

### 3.6 `context.modulation`
A control variable **driven periodically** rather than held constant. One structure serves a
modulated electrode potential, chopped illumination, a temperature programme, pulsed reactant
dosing and modulation-excitation spectroscopy — which is why it sits in Context and not inside
`context.electrochemistry`. Optional; omit entirely for a static experiment.
*   **`driven_variable`**: (String) Which condition is driven. Canonical list in
    `context.modulation_driven_variables`: `potential`, `current`, `temperature`, `pressure`,
    `illumination`, `reactant_concentration`, `flow_rate`, `magnetic_field`, `electric_field`,
    `strain`, `pH`, `composition`.
*   **`waveform`**: (Enum) `square`, `pulse_train`, `sine`, `triangle`, `sawtooth`, `step`,
    `ramp`, `arbitrary`.
*   **`frequency_Hz`** / **`period_s`**: (Scalar) The rate.
    *   *Constraint*: give ONE. Both together can disagree (`MODULATION_RATE_OVERSPECIFIED`).
*   **`duty_cycle`**: (Scalar, 0–1) Fraction of each cycle spent at the first level.
*   **`levels`**: (Array<Object>) The values the variable alternates between, in order.
    *   **`value`**, **`unit`** (required), **`hold_s`**, **`label`**.
*   **`amplitude`**, **`mean`**: (Object) `{value, unit}`. Amplitude is peak-to-peak unless
    `notes` says otherwise; `mean` is the cycle time-average.
*   **`n_cycles`**: (Integer).
*   **`descriptors_represent`**: (Enum) `cycle_averaged`, `phase_resolved`,
    `at_a_single_level`, `transient`, `unspecified`. **The load-bearing field.** A
    cycle-averaged quantity is a DIFFERENT PHYSICAL QUANTITY from a steady-state one of the
    same name and unit; without this a consumer cannot tell them apart, and a query for
    performance at one setpoint silently mixes the two.
*   **`phase_deg`**: (Scalar) For `phase_resolved` descriptors, the phase within the cycle.
*   **`settling`**: (Object) `reached_periodic_steady_state`, `equilibration_cycles`, `basis`.
*   *Prohibition*: do not encode the drive in a filename, a technique string or free text. A
    record whose assets or notes mention modulated/pulsed/chopped behaviour with no
    `context.modulation` block reads to every machine as a **static** measurement at its
    setpoints, and the validator says so (`MODULATION_EVIDENT_BUT_UNDECLARED`).
*   *Note*: "pulsed" and "modulated" are the same concept — a pulse train is a square wave
    with a duty cycle away from 0.5. There is no separate pulsed-experiment structure.
*   *Boundary*: a potential sweep whose response is read against the potential (a CV, an LSV,
    spectra taken at potentials along a CV) is a sweep, described in `context.electrochemistry`
    (section 3.3 and "Sweeps (CV, LSV)"), not a modulation. A triangle-wave potential analysed by
    phase-sensitive detection takes both blocks.

**Example — modulated potential**
```json
"modulation": {
  "driven_variable": "potential", "waveform": "square", "frequency_Hz": 1.3,
  "levels": [{"value": -1.3, "unit": "V_RHE", "hold_s": 0.38},
             {"value": -0.6, "unit": "V_RHE", "hold_s": 0.38}],
  "descriptors_represent": "cycle_averaged",
  "settling": {"reached_periodic_steady_state": true, "equilibration_cycles": 50}
}
```

**Example — chopped illumination, phase-resolved**
```json
"modulation": {
  "driven_variable": "illumination", "waveform": "pulse_train",
  "frequency_Hz": 10, "duty_cycle": 0.5,
  "levels": [{"value": 100, "unit": "mW_cm2"}, {"value": 0, "unit": "mW_cm2"}],
  "descriptors_represent": "phase_resolved", "phase_deg": 90
}
```

## 4. Minimal Required for Semantic Completeness

These fields are optional but strongly recommended; omitting them limits agent reasoning.

### 4.0 Ex-situ / Characterization
*   `context.environment` (`ex_situ`)
*   `context.temperature_K`
*   `context.thermodynamics.atmosphere` (if it matters)
*   Nothing electrochemical is required — a plain spectrum of any material is complete with just these.

### 4.1 Operando
*   `context.reaction` (name, drive, catalysis)
*   `context.electrochemistry.control_mode`
*   `context.electrochemistry.potential_setpoint_V` (or current, or for a sweep its window)
*   `context.electrochemistry.potential_scale`
*   `context.electrochemistry.electrolyte`
*   `context.electrochemistry.pH` (if aqueous)

### 4.2 In Silico
*   `context.temperature_K` (0 for static DFT)
*   `context.simulation_assumptions.solvation_model`

## 5. Prohibitions

To maintain semantic clarity, the Context block **must not contain**:

1.  **Hardware Details**: "Heater Model 3000" or "Beamline Slit Size" belongs in the **System** block or **Assets** metadata. Context records the *Temperature*, not the *Heater*.
2.  **Sample Preparation History**: "Calcined at 400C" is **Sample Provenance**, not Context. Context describes the state *during* the record's acquisition, not prior to it.
3.  **Measured Responses**: Use the **Measurement Payload** for dependent variables. Do not put the *measured* current in Context if it was the response to a voltage step; only the voltage *setpoint* belongs in Context.
4.  **Method Parameters**: DFT cutoffs, basis sets, or integration times belong in **Computation.method** or **Measurement.series**, not Context. Context describes the *physical system's state*, not the *probe's parameters*.

## 6. Design Principles

1.  **Agent-Centric**: Context fields are strictly scalar or categorical to support easy SQL-like filtering by agents (e.g., `WHERE context.temperature_K = 300` or `WHERE context.electrochemistry.pH > 7`).
2.  **No Vectors**: Context **must not** contain vectors, arrays, or time-series data. Any dynamic condition is either a Measurement Payload (if observed) or an Asset (if complex protocol).
3.  **Minimalism**: Only include conditions that actively define the thermodynamic or physical state relative to the scientific claim; omit irrelevant factors.
4.  **Composability**: Sub-blocks can be mixed. A "heated electrochemical flow cell" record will contain `thermodynamics`, `electrochemistry`, and `transport` blocks simultaneously.

## The Potential Contract (2026-06-12)

**Principle: the as-measured potential is inviolable PRIMARY data. A derived RHE value lives alongside it for queryability — clearly labeled, carrying its full conversion provenance. Conversions never overwrite measurements.**

### The three slots

| Slot | Field | Rule |
|---|---|---|
| PRIMARY | `potential_setpoint_V` + `potential_scale` (and descriptor/channel potentials via their unit token) | Exactly as measured/reported. Never altered. |
| REFERENCE SPEC | `reference_electrode` {type, filling_solution, offset_V_vs_SHE, offset_basis, model} | Required when `potential_scale` names a physical electrode. The filling solution is the INTERNAL liquid inside the reference electrode body — not the cell electrolyte (that is `electrolyte`). It sets the reference potential via the Cl⁻ activity at the Ag/AgCl wire: sat. KCl → 0.197 V, 3 M → 0.210 V, 1 M → 0.235 V vs SHE. Vendor naming "Ag/AgCl (3 M KCl)" refers to this filling. |
| DERIVED | `potential_vs_RHE` {value_V, lower_V, upper_V, rhe_basis, uncertainty_V, ir_corrected, conversion} | The canonical query axis. `value_V` may be null only with an explicit `not_*` rhe_basis, so records can never silently fall off the potential axis, or on a sweep, which has no single potential and states its window on RHE in `lower_V` and `upper_V` (below). |

### Trust tiers (`rhe_basis`)

| Tier | Value | Meaning |
|---|---|---|
| 1 | `measured_direct` | Physical RHE reference; value IS the measurement |
| 2 | `derived_calibrated` | Converted with a calibrated reference offset |
| 3 | `reported_as_RHE` | Source stated RHE; conversion unrecoverable |
| 4 | `derived_nominal` | Converted with tabulated/assumed offset + nominal pH |
| — | `in_silico_setpoint` | CHE / grand-canonical applied potential |
| ∅ | `not_convertible_no_pH`, `not_convertible_no_reference_offset`, `not_reported` | value_V null, reason explicit |
| ∅ | `not_applicable` | value_V null; no potential on RHE exists: a two-electrode device with no reference (a full-cell electrolyzer, a battery), or a non-aqueous cell referenced to Li/Li⁺ or ferrocene. Distinct from `not_reported`. A record that states an aqueous reference electrode (Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4, RHE, SHE) or a `potential_scale` has a potential on RHE, and `not_applicable` on it draws `NOT_APPLICABLE_WITH_A_REFERENCE`. |

On a sweep, `value_V` is null and `rhe_basis` keeps its meaning: the trust tier of the conversion that places the swept axis on RHE, which also places the window (`lower_V`, `upper_V`). A `not_*` tier has no RHE values at all.

Meta-analysis filter: `rhe_basis IN ('measured_direct','derived_calibrated')`.

A derived tier carries its `conversion`: `derived_calibrated` requires `rhe_conversion_offset_V` and `formula`; `derived_nominal` requires `offset_V_vs_SHE_used`, `pH_used` and `formula` (`offset_basis_used`: `tabulated`, `vendor_spec`, `calibrated`, `reported_by_source`, `assumed`). Both recompute from the potential on the reference's own scale. When the source reports its potentials already converted to RHE, the record states them on RHE (`potential_scale` RHE) with `rhe_basis` `reported_as_RHE`, and the source's own formula may be kept in `conversion.formula`; a derived tier on potentials already on RHE would convert them twice.

### Sweeps (CV, LSV)

A sweep has no single potential. A record whose `control_mode` is `potentiodynamic`:

- states the sweep in `context.electrochemistry` (section 3.3): `sweep_type`, the window `potential_lower_V` and `potential_upper_V` on `potential_scale`, `potential_start_V` and `initial_sweep_direction` when the source gives them, `scan_rate_mV_s`, `n_cycles` for a cyclic sweep, and `sweep_values_basis`;
- leaves `potential_setpoint_V` out and keeps `potential_vs_RHE` with `value_V` null and its `rhe_basis` the trust tier of the potentials on RHE. When this record converted them (`derived_calibrated`, `derived_nominal`), `conversion` holds the conversion with `input_path` naming the swept potential (the potential axis of the series, or `context.electrochemistry.potential_lower_V` when the record holds no series); a record on a physical RHE (`measured_direct`) or on the source's RHE values (`reported_as_RHE`) needs no conversion, and a `conversion` it carries is provenance only (the source's own formula), never recomputed. The block also carries the window on RHE in `lower_V` and `upper_V` (null where the limit is null), which the validator recomputes like `value_V` for a derived tier; a mismatch warns (`SWEEP_WITH_SINGLE_POTENTIAL`, `RHE_WINDOW_MISMATCH`). A reader can then ask for "sweeps that reach 1.65 V_RHE" without converting anything;
- states each value read off the sweep in its descriptor's `at`: the point (a `current_density` at `at.potential_V_RHE`, an `electrode_potential` at `at.current_density_mA_cm2`), on a cyclic sweep the branch (`at.sweep_branch`: `anodic`, `cathodic`, `branch_mean` for the current-averaged curve, or `not_reported`), and the cycle (`at.cycle_number`) when the record holds several; a record whose series holds one cycle of several states it in `conditions.cycle_number`, and its values repeat it in `at`. See [Descriptors](Descriptors.md). `ir_corrected` (`yes`, `no`, `unknown`) says whether those potentials are iR-corrected; the window never is. A sweep has no steady state (`STEADY_STATE_ON_A_SWEEP`), and a value read off it lies inside its window (`READ_OUT_OUTSIDE_WINDOW`);
- gives a series taken during the sweep (a spectrum during a CV) its place on the sweep in `series[].conditions` with the same keys: `potential_V_RHE`, `sweep_branch`, `cycle_number` ([Measurement](Measurement.md));
- holds no descriptor for where the scan ended (`END_OF_SCAN_VALUE` on a name that says final or last). The last row of the recorded file (the last potential and current, or their mean over the last points) describes the acquisition and stays in the raw file; a converter that takes it from the file has not found a result. A value the source itself reports as a result (in its text, a table or a figure) at a point of the sweep, such as the current at the upper limit, is a read-out located there like any other. A value of a hold is a value of the hold's own record or series.

The window converts with the same constant as the axis. A Hg/HgO reference in 1 M KOH calibrated at +0.923 V against RHE, swept from 0.20 to 0.75 V:

```json
"electrochemistry": {
  "control_mode": "potentiodynamic", "sweep_type": "cyclic", "initial_sweep_direction": "anodic",
  "potential_scale": "Hg/HgO",
  "reference_electrode": {"type": "Hg/HgO", "filling_solution": "1.0 M KOH", "offset_V_vs_SHE": 0.098, "offset_basis": "tabulated"},
  "potential_start_V": 0.2, "potential_lower_V": 0.2, "potential_upper_V": 0.75,
  "scan_rate_mV_s": 10, "n_cycles": 3, "sweep_values_basis": "programmed",
  "potential_vs_RHE": {"value_V": null, "lower_V": 1.123, "upper_V": 1.673, "rhe_basis": "derived_calibrated", "ir_corrected": "no",
    "conversion": {"input_path": "measurement.series[0].independent_variables[0]", "from_scale": "Hg/HgO",
      "formula": "E_RHE = E_measured + rhe_conversion_offset_V", "rhe_conversion_offset_V": 0.923,
      "converted_by": "lab conversion script v2.1", "converted_utc": "2026-11-30T16:00:00Z"}}
}
```

The reference's `offset_V_vs_SHE` (tabulated, 0.098 V) describes the electrode; the RHE values come from the constant calibrated against RHE, so the tier is `derived_calibrated`. The whole record, with its read-outs on a named branch and cycle, is [`examples/oer_cyclic_voltammetry_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/oer_cyclic_voltammetry_record.json); a linear sweep is [`examples/echem_performance_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/echem_performance_record.json).

**Sweep or modulation.** A sweep whose response is read against the potential (a CV, an LSV, spectra taken at potentials along a CV) is described here. `context.modulation` (section 3.6) says what descriptors mean relative to a periodic drive: cycle-averaged, phase-resolved, at one level. A triangle-wave potential analysed by phase-sensitive detection, as in modulation-excitation spectroscopy, takes both: the sweep fields for its window and scale, and `context.modulation` for what the demodulated descriptors represent.

### Only this experiment's potential goes on the axis (enforced 2026-09-27)

A potential on an experimental record is a statement about this experiment: measured in it, or reported for it by the source. The axis never carries:

- **a potential the source states for its DFT model or simulation.** Nothing was measured at it. If the calculation matters, it is its own record with `system.domain: computational` and `rhe_basis: in_silico_setpoint` (see Computation).
- **a potential from another experiment**, in the same paper or another one. Each record carries its own potential, and `links` relate the records.
- **a number the curator estimated.** A curator's own conversion is `derived_nominal` or `derived_calibrated` with its full `conversion` block, and the validator recomputes it.

The validator rejects a `steady_state_potential`, `onset_potential` or `half_wave_potential` on an experimental record whose definition says it was stated for a model or a calculation (`POTENTIAL_FROM_OTHER_CONTEXT`).

### When the source reports only the current

Many papers on gas-diffusion and membrane-electrode-assembly cells run at a fixed current report the current and the products, and never the electrode potential. The record then carries exactly what the source reports, and says so:

- `control_mode: galvanostatic` and `current_setpoint_mA_cm2` (negative for a reduction, ADR-001);
- `potential_vs_RHE: {value_V: null, rhe_basis: "not_reported"}` for a half cell, or `"not_applicable"` for a two-electrode device, with `cell_voltage` in `V_cell` when the source gives it;
- the complete cell description: `cell_type`, the feed (`context.transport.feed`), the electrolyte and any anolyte, the temperature, and for a two-electrode device the membrane, the active area and the catalyst and loading on each side.

A galvanostatic performance record that says nothing about its potential is rejected (`GALVANOSTATIC_NO_POTENTIAL`). A record that states the potential was not reported is complete: it stays off the potential axis and is found by its current, its cell and its products.

Example, a literature CO2RR record at a fixed current in a gas-diffusion cell:

```json
"context": {
  "environment": "in_situ", "temperature_K": 298.15, "temperature_basis": "room_temperature",
  "reaction": {"name": "CO2RR", "drive": "electrochemical", "catalysis": "heterogeneous"},
  "electrochemistry": {
    "cell_type": "gde_cell", "control_mode": "galvanostatic", "current_setpoint_mA_cm2": -200.0,
    "electrolyte": {"name": "KOH", "concentration_M": 1.0}, "pH": 14.0, "pH_basis": "nominal",
    "potential_vs_RHE": {"value_V": null, "rhe_basis": "not_reported"}
  },
  "transport": {"flow_mode": "gas_diffusion",
                "feed": {"phase": "gas", "composition": "CO2", "flow_rate": 20, "flow_rate_unit": "sccm"}}
}
```

### Conversion provenance

`conversion` snapshots its inputs (`pH_used`, `offset_V_vs_SHE_used`) even though they duplicate context fields — deliberately, so a later context edit cannot silently invalidate the derivation. The validator recomputes derived values from their own frozen inputs and rejects records where value and provenance disagree by more than 5 mV.

### Calibrated conversion constants (added 2026-06-12, with JCAP/Caltech)

When a lab calibrates its reference electrode against a master reference, the bundled constant lives in `potential_vs_RHE.conversion.rhe_conversion_offset_V`:

> **E_RHE = E_measured + rhe_conversion_offset_V**  *or*  **E_RHE = E_measured − rhe_conversion_offset_V**

The validator follows the SIGN in `conversion.formula`, so you may keep the source convention verbatim. Caltech, for example, reports a **negative** `rhe_conversion_offset_V` with a **subtractive** formula, and that is preserved as-is (raw-data preservation). Just keep `value_V`, the offset, and the formula mutually consistent. Example: a reference calibrated at +1.04 V vs RHE → store `rhe_conversion_offset_V: 1.04` with the formula `E_RHE = E_measured + rhe_conversion_offset_V`; for a measured 0.1495 V the derived value is 0.1495 + 1.04 = 1.19 V. The validator recomputes with the formula's sign (`E_measured + offset` when the formula adds it, `E_measured − offset` when it subtracts it) and rejects a `value_V` mismatch beyond 5 mV, so a wrong sign is caught immediately. A sweep's `lower_V` and `upper_V` are recomputed the same way (`RHE_WINDOW_MISMATCH`).

This single additive value includes both the electrode offset and the Nernst pH term, corrected for individual-electrode drift. Records using it carry `rhe_basis: derived_calibrated` — the trust tier meta-analyses filter for. The as-measured value remains untouched, always.

### Deprecated by this contract (validator rejects on new writes)

| Old | New home |
|---|---|
| `scale_is_converted` | gone — primaries are by definition unconverted; conversion status lives in `potential_vs_RHE` |
| free-text `system.configuration.reference_electrode` | structured `context.electrochemistry.reference_electrode` |
| formula strings in `system.configuration.potential_conversion` | `potential_vs_RHE.conversion.formula` |
| `actual_iR_corrected_potential_V_vs_RHE` | `potential_vs_RHE` with `ir_corrected: "yes"` |

Descriptor potentials declare scale by unit token only: `V_RHE`, `V_SHE`, `V_ref` (requires the reference_electrode block), `V_cell` (full-cell, never on the RHE axis).



## Full-cell electrolyzers (cell voltage, not half-cell potential)

A 2-electrode electrolyzer (PEM/AEM, `cell_type: mea_cell` or `zero_gap_cell`) is driven galvanostatically at a fixed **current density** and its **cell voltage** is the measured response. The half-cell RHE potential **does not exist** for such a device, so:

- Report cell voltage as a descriptor named `cell_voltage`, unit `V_cell` (never as a half-cell potential). Degradation studies use `degradation_rate` (`uV/h`/`mV/h`), `operating_duration` (`h`), and `cell_voltage` sampled at `at.time_s`.
- Declare `potential_vs_RHE: {value_V: null, rhe_basis: "not_applicable"}` — distinct from `not_reported` (which means a half-cell potential exists but was withheld). `not_applicable` states honestly that no half-cell projection exists.
- **Voltage may be absent entirely.** Many electrolyzer papers report only the current density (and duration). A record whose sole performance metric is `steady_state_current_density` (+ optionally `operating_duration`) is complete and valid — the validator does not require voltage for a full-cell record.
- Device identity (anode + cathode + membrane) lives in the open `sample.composition` (`anode_catalyst`, `cathode_catalyst`, `membrane`, `anode_loading_mg_cm2`, `cathode_loading_mg_cm2`, `active_area_cm2`); the separator also has `context.electrochemistry.membrane`; anolyte/catholyte split via `anolyte`/`electrolyte`.

**Required device description (enforced 2026-09-27).** An `mea_cell` or `zero_gap_cell` record declares:

| What | Where | Code when missing |
|---|---|---|
| Membrane | `context.electrochemistry.membrane` or `sample.composition.membrane` | `FULL_CELL_DESCRIPTION_INCOMPLETE` |
| Active area | `sample.geometry.geometric_area_cm2` or `sample.composition.active_area_cm2` | `FULL_CELL_DESCRIPTION_INCOMPLETE` |
| Feed | `context.transport.feed` (e.g. humidified CO2 to the cathode, deionized water to the anode) | `FEED_UNDECLARED` |

A two-electrode device has no half-cell potential. A non-null `potential_vs_RHE.value_V` on an `mea_cell` or `zero_gap_cell` is rejected unless the record declares the integrated reference electrode in `context.electrochemistry.reference_electrode` (`HALF_CELL_POTENTIAL_IN_FULL_CELL`).

## cell_type = cell BODY; wiring is electrode_configuration (ADR-001, 2026-06-13)

`cell_type` answers "what physical cell architecture": `h_cell` (divided/undivided noted in `notes`), `flow_cell`, `mea_cell`, `scanning_droplet_cell`, ... The two/three-electrode distinction is WIRING and lives in `system.configuration.electrode_configuration`. `three_electrode` remains in the enum only so legacy records validate; a record using it draws the warning `DEPRECATED_CELL_TYPE`.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`context.electrochemistry.cell_type`** — The specific hardware rig body. 'not_reported' when the source does not state the cell; never a guessed cell.
```
flow_cell, microfluidic_flow_cell, h_cell, beaker_cell, gde_cell, mea_cell, zero_gap_cell, coin_cell, three_electrode, scanning_droplet_cell, not_reported
```

**`context.electrochemistry.control_mode`** — How the working electrode was driven during the measurement. potentiostatic: held at one potential (potential_setpoint_V). galvanostatic: held at one current (current_setpoint_mA_cm2). potentiodynamic: the potential was swept (CV, LSV), see sweep_type and the sweep limits; a sweep has no single potential. open_circuit: no applied potential or current. mixed: a protocol that combines holds and sweeps.
```
potentiostatic, galvanostatic, potentiodynamic, open_circuit, mixed
```

**`context.electrochemistry.initial_sweep_direction`** — Direction of the first sweep: anodic = positive-going (potential increasing), cathodic = negative-going. On a linear sweep, its only direction.
```
anodic, cathodic
```

**`context.electrochemistry.ir_compensation.method`** — Method used for iR compensation.
```
none, automatic, manual, post_hoc, EIS_based
```

**`context.electrochemistry.pH_basis`** — Basis for the pH value.
```
measured, nominal, buffered_assumed
```

**`context.electrochemistry.potential_scale`** — Thermodynamic reference scale for voltage.
```
RHE, SHE, Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4
```

**`context.electrochemistry.potential_vs_RHE.rhe_basis`** — Trust tier of the derived RHE potential. Filter meta-analyses with rhe_basis IN (measured_direct, derived_calibrated).
```
measured_direct, derived_calibrated, reported_as_RHE, derived_nominal, in_silico_setpoint, not_convertible_no_pH, not_convertible_no_reference_offset, not_reported, not_applicable
```

**`context.electrochemistry.reaction`** — DEPRECATED: use context.reaction.name. Kept so stored records validate; when present it must equal context.reaction.name.
```
CO2RR, CORR, OER, HER, ORR, NRR, N2RR, AOR, FOR, water_splitting, surface_oxidation, stripping_voltammetry, None, NO3RR, urea_synthesis
```

**`context.electrochemistry.reference_electrode.type`** — Physical reference electrode chemistry.
```
Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4, RHE, SHE, pseudo_reference, other
```

**`context.electrochemistry.sweep_type`** — The shape of a sweep, whatever technique recorded the data. cyclic = back and forth between the limits, n_cycles times; linear = one sweep in one direction (LSV), with initial_sweep_direction.
```
cyclic, linear
```

**`context.electrochemistry.sweep_values_basis`** — Where a sweep's programme values (limits, start potential, scan rate, number of cycles) come from: programmed = set on the potentiostat or stated by the source as the programme; measured_readback = derived from the recorded potential and time; not_reported = the source does not say. When the values come from different places, give the basis of the window and say the rest in notes.
```
programmed, measured_readback, not_reported
```

**`context.environment`** — The surrounding condition.
```
operando, in_situ, ex_situ, in_silico
```

**`context.modulation_descriptor_semantics`** — What a record's descriptors mean relative to the drive. This is the field that decides whether a number is comparable to one from a static experiment: a cycle-averaged quantity and a steady-state quantity of the same name are DIFFERENT QUANTITIES.
```
cycle_averaged, phase_resolved, at_a_single_level, transient, unspecified
```

**`context.modulation_driven_variables`** — Control variables that can be DRIVEN PERIODICALLY instead of held constant. The list is deliberately cross-domain: modulating a potential in electrocatalysis, chopping illumination in photocatalysis, cycling temperature in a programmed-desorption experiment and pulsing a reactant in a transient-kinetics reactor are the same structure with a different driven variable. Add one when a new technique needs it; do not add a technique-specific block.
```
potential, current, temperature, pressure, illumination, reactant_concentration, flow_rate, magnetic_field, electric_field, strain, pH, composition
```

**`context.modulation_waveforms`** — Shape of the drive. `pulse_train` is a square wave with a duty cycle far from 0.5; `step` and `ramp` describe a single non-repeating change, for which frequency_Hz is left unset.
```
square, pulse_train, sine, triangle, sawtooth, step, ramp, arbitrary
```

**`context.reaction.catalysis`** — Where the catalyst is relative to the reactants. heterogeneous = a solid catalyst, electrodes included; homogeneous = a dissolved molecular catalyst; enzymatic; uncatalyzed.
```
heterogeneous, homogeneous, enzymatic, uncatalyzed
```

**`context.reaction.drive`** — What drives the reaction. electrochemical = an applied potential or current; thermal = temperature; photochemical = light; photoelectrochemical = light plus an applied bias; plasma; mechanochemical; biochemical.
```
electrochemical, thermal, photochemical, photoelectrochemical, plasma, mechanochemical, biochemical
```

**`context.reaction.name`** — The transformation a record is about, for any chemistry. The token names what is transformed; context.reaction.drive says what drives it (photocatalytic CO2 reduction is CO2RR with drive photochemical). Electrochemical: CO2RR, CORR (CO reduction), OER, HER, ORR, HOR, N2RR (N2 reduction), NO3RR (nitrate reduction), urea_synthesis (from CO2 + nitrate), AOR (alcohol oxidation), FOR (formic acid oxidation), UOR (urea oxidation), CER (chlorine evolution), H2O2_electrosynthesis, water_splitting (full cell), H_absorption (hydrogen uptake into a host lattice, e.g. PdHx), sulfur_redox (Li-S and related cathodes), surface_oxidation and stripping_voltammetry (surface processes, not catalytic turnover). Thermal and molecular: NH3_synthesis, NH3_decomposition, CO_oxidation, CO_hydrogenation, CO2_hydrogenation, CO2_methanation, methanol_synthesis, methane_dry_reforming, methane_steam_reforming, methane_partial_oxidation, water_gas_shift, Fischer_Tropsch_synthesis, propane_dehydrogenation, ethane_dehydrogenation, acetylene_semihydrogenation, alkene_hydrogenation, hydrodeoxygenation, NH3_SCR (selective catalytic reduction of NOx by NH3), ethylene_epoxidation, hydroformylation, olefin_metathesis, cross_coupling. Request an addition through a vocabulary proposal.
```
CO2RR, CORR, OER, HER, ORR, HOR, N2RR, NO3RR, urea_synthesis, AOR, FOR, UOR, CER, H2O2_electrosynthesis, water_splitting, H_absorption, sulfur_redox, surface_oxidation, stripping_voltammetry, NH3_synthesis, NH3_decomposition, CO_oxidation, CO_hydrogenation, CO2_hydrogenation, CO2_methanation, methanol_synthesis, methane_dry_reforming, methane_steam_reforming, methane_partial_oxidation, water_gas_shift, Fischer_Tropsch_synthesis, propane_dehydrogenation, ethane_dehydrogenation, acetylene_semihydrogenation, alkene_hydrogenation, hydrodeoxygenation, NH3_SCR, ethylene_epoxidation, hydroformylation, olefin_metathesis, cross_coupling
```

**`context.simulation_assumptions.solvation_model`** — [In Silico] Solvation handling.
```
none, implicit, explicit
```

**`context.temperature_basis`** — Where context.temperature_K comes from. 'stated': the source or the instrument gives the number. 'room_temperature': the source says room temperature without a number (store 298.15 K). 'not_reported': the source does not say (temperature_K is null). A default is never a stated temperature.
```
stated, room_temperature, not_reported
```

**`context.transport.feed.phase`** — Phase of the transport feed.
```
gas, liquid
```

**`context.transport.flow_mode`** — Hydrodynamic conditions.
```
stagnant, flowing_liquid, bubbling_gas, gas_diffusion, rotating_disk
```

<!-- END GENERATED:vocab -->
