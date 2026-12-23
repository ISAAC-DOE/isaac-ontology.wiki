# Context Definition v1.05

## 1. Definition

The **Context Block** is the semantic container that defines the external conditions, thermodynamic state, and environmental assumptions under which the record’s evidence applies. It answers the question: *Under what conditions was this entity observed?*

It holds the **Setpoints and Assumptions** of the record — the constraints imposed on the system (the four-way separation from Sample, Measurement, and Descriptors is detailed in section 2.2).

## 2. Role and Scope

### 2.1 Role
The Context block normalizes the environment across diverse domains. Whether a temperature is applied via a heater in a lab or a thermostat in a Molecular Dynamics simulation, it appears in the Context block as `context.temperature_K`. This enables agents to query conditions (e.g., "Find all spectra taken at pH 7") without understanding the specific hardware or software used to achieve them.

### 2.2 Scope
*   **Record-Scoped**: The Context applies to the specific temporal window or logical scope of the record. It does not describe the history of the sample (Provenance) or the global state of the facility (System).
*   **Normative**: Expected on every evidence record, with `environment` and `temperature_K` at the least (the validator rejects a Context without them). It is the authoritative source for environmental conditions.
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
    *   `ex_situ`: Outside reaction conditions: in air, in vacuum or in an instrument, often after the preparation. A diffraction pattern, a micrograph or a surface area of a sample outside any cell or reactor is `ex_situ` whether or not the source uses the word.
    *   `in_situ`: Environment matches operation conditions, but the device is not necessarily functioning/active.
    *   `operando`: Device is active and functioning under relevant reaction conditions during measurement.
    *   `in_silico`: Purely computational/theoretical environment.
    *   `not_reported`: The source gives a measurement and does not say under which of these conditions it was made (a spectrum whose methods section is silent). Accepted with a warning (Sample, "When nobody says"). Never on a calculation, which is always `in_silico`.
*   **Enforcement Rules**:
    *   A performance record is measured while the reaction runs; `ex_situ` and `not_reported` hold it (`PERFORMANCE_EX_SITU`). Decide from what was measured, not from a word in the paper: a rate, a current or a product analysis of the running reaction is `operando` by the definition above, whether or not the source uses the word. When the source does not let you tell whether the reaction was running, the record is a characterization with `environment: not_reported`. Never write an environment only to pass the check.
    *   If `in_silico`: The `electrochemistry` block describes model intent (e.g., Computational Hydrogen Electrode conditions), not physical cell state.
    *   If `operando`: state at least one active driving condition — an electrochemical setpoint (`potential_setpoint_V` / `current_setpoint_mA_cm2`) or sweep (`control_mode` `potentiodynamic` with its window, see "Sweeps (CV, LSV)"), OR a non-electrochemical one (a reactive gas in `transport.streams`, an elevated `temperature_K`). Operando is not exclusively electrochemical: an operando XRD under reactive gas flow, or operando heating with no applied potential, is a valid first-class record.

### 3.1a `context.temperature_K`
The temperature of the sample during the measurement or the calculation, at the top level of Context. The validator rejects a Context without it.
*   **`temperature_K`**: (Number or `null`, **Required**) `null` only when the source does not state it, with `temperature_basis` `not_reported`. An electronic energy with no thermal correction has 0, unless the source states another temperature; a free energy, a molecular-dynamics or a microkinetic result has the temperature the source states.
*   **`temperature_basis`**: (Enum, optional) Where `temperature_K` comes from: `stated` (the source or the instrument gives the number), `room_temperature` (the source says room temperature without a number: store 298.15 K), `not_reported` (the source does not say: `temperature_K` is `null`). `temperature_K` may be `null` only with `not_reported`, and `not_reported` requires `null`. A calculated electronic energy at 0 K leaves `temperature_basis` out. A default is never a stated temperature: the ambient 298.15 K written in for a reactor run at 673 K is the error this field exists to prevent.

### 3.1b `context.reaction` (the one home of the reaction, for every kind of chemistry)
The chemical transformation the record is about. It serves every kind of catalysis and chemistry, not only electrochemistry. **Required on performance records** (`MISSING_REACTION`); optional elsewhere (a spectrum of a pellet has no reaction).
*   **`name`**: (Required) Controlled token for WHAT is transformed, from `context.reaction.name` (listed in the vocabulary appendix below). Electrochemical: `CO2RR`, `CORR`, `OER`, `HER`, `ORR`, `HOR`, `N2RR`, `NO3RR`, `urea_synthesis`, ... Thermal and molecular: `NH3_synthesis`, `CO_oxidation`, `methanol_synthesis`, `methane_dry_reforming`, `propane_dehydrogenation`, `acetylene_semihydrogenation`, `NH3_SCR`, `hydroformylation`, ... A reaction that is not listed is added through a vocabulary proposal; never invent a token in a record.
    *   Neighbours: the narrowest term that fits is the right one, so `CO_hydrogenation` and `CO2_hydrogenation` are for other or mixed products. `CO_methanation` (CO and H2 to CH4) is neither `CO2_methanation` nor `Fischer_Tropsch_synthesis` (longer chains). `HCl_oxidation` is 4 HCl + O2 → 2 Cl2 + 2 H2O; the electrochemical evolution of Cl2 is `CER`. `alkyne_hydrogenation` covers every alkyne except acetylene to ethylene, `acetylene_semihydrogenation`. `NO_reduction` is of nitric oxide, `NO2_reduction` of the gas nitrogen dioxide, `nitrite_reduction` of the anion NO2⁻ (what papers call NO2RR), each with its `drive`; NOx with NH3 as the reductant is `NH3_SCR`.
    *   **A single step on a surface is not a reaction.** When N2, CO or H2 adsorbs, desorbs or splits into adsorbed atoms, nothing turns over. The measurement of such a step is a characterization record without `context.reaction` (`system.technique` `chemisorption` or `temperature_programmed_desorption`), with the gas and its pressure in the conditions. The calculation gives an `adsorption_energy` or an `activation_barrier`. When the source measured the step inside a reaction (N2 dissociation during ammonia synthesis), the record states that reaction. A gas converted into product gases is a reaction (`NH3_decomposition`).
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
A thermally driven record states the actual reaction temperature in `context.temperature_K`, the gas feed in `context.transport.streams` (with each species in `supply`) and the total pressure in `context.thermodynamics.pressure_Pa`. The ambient default of 298.15 K is wrong for a reactor run at 673 K.

### 3.2 `context.thermodynamics`
Macroscopic state variables imposed on the system.
*   **`pressure_Pa`**: Total pressure (Scalar).
*   **`atmosphere`**: Composition of the externally imposed bulk gas phase (e.g., "Air", "Ar", "UHV") (String), for a sample outside a reaction: an anneal, a spectrum in air, a sample under vacuum.
    *   *Constraint*: A gas at the catalyst during a reaction, consumed or not, is a `context.transport.supply` entry (role `reactant`, `atmosphere` or `carrier`), with its partial pressure there.
    *   *Note*: The temperature is not here: it is `context.temperature_K` (3.1a).

### 3.3 `context.electrochemistry`
For records involving electrochemical cells or half-cell simulations.
*   **`reaction`**: DEPRECATED. The reaction lives in `context.reaction` (section 3.1b), which serves every kind of chemistry. Kept only so stored records validate; when present it must equal `context.reaction.name`.
*   **`cell_type`**: (Enum, **required on electrochemical performance records**) The cell body. Performance is a property of a catalyst in a cell; without the cell, two performance records cannot be compared (`CELL_TYPE_MISSING`).
    *   Values: `flow_cell`, `microfluidic_flow_cell`, `h_cell`, `beaker_cell`, `gde_cell`, `mea_cell`, `zero_gap_cell`, `coin_cell`, `scanning_droplet_cell`. `not_reported` when the source does not state the cell; never a guessed cell. `three_electrode` names the wiring, draws a `DEPRECATED_CELL_TYPE` warning and stays in the enum only so stored records validate (see "cell_type = cell BODY" below).
    *   `gde_cell`, `mea_cell` and `zero_gap_cell` are fed cells and state what they are fed in `context.transport` (section 3.4, `FEED_UNDECLARED`). `mea_cell` and `zero_gap_cell` are two-electrode devices with a required device description (see "Full-cell electrolyzers" below).
*   **`control_mode`**: (Enum) `potentiostatic`, `galvanostatic`, `potentiodynamic`, `open_circuit`, `mixed`.
    *   Use `potentiodynamic` for techniques that sweep potential (CV, LSV). A sweep has no single potential: see "Sweeps (CV, LSV)" under the Potential Contract.
*   **`electrolyte`**: (Object) Canonical structured form:
    *   **`name`**: (String, Required) Chemical name of the electrolyte (e.g., "KHCO3", "HClO4").
    *   **`concentration_M`**: (Scalar, Required) Molar concentration.
    *   **`co_reactant`**: (Object, Optional) A second solute the electrolyte carries for the reaction, `{name, concentration_M, notes}`: 1 M KOH + 0.33 M urea is `{"name": "KOH", "concentration_M": 1.0, "co_reactant": {"name": "urea", "concentration_M": 0.33}}`.
    *   **`notes`**: (String, Optional) What name and concentration do not say: a buffer, an additive, the solvent of a non-aqueous electrolyte, the purity.
    *   *Prohibition*: Free-text composition strings (e.g., "1.0 M KHCO3") are not permitted. Use the structured `name` + `concentration_M` fields.
*   **`anolyte`**: (Object, Optional) The liquid at the counter electrode of a divided cell or a two-electrode device, when it differs from the catholyte: `{name, concentration_M, notes}`. `electrolyte` is then the liquid at the working electrode.
*   **`membrane`**: (String, Optional) The membrane or separator between the two sides, e.g. `Nafion_117`, `Selemion_AEM`. Required on an `mea_cell` or `zero_gap_cell` (see "Full-cell electrolyzers" below).
*   **`pH`**: (Scalar) Acid-base scale.
    *   **`pH_basis`**: (Enum) `measured`, `nominal`, `buffered_assumed`.
    *   **`pH_notes`**: (String) What the number does not say: how it was estimated, a local pH the source discusses, that the source gives none.
    *   *Prohibition*: pH estimated from simulation post-processing is a **Descriptor**, not Context.
*   **`reference_electrode`**: (Object) Structured specification of the physical reference: `{type, filling_solution, offset_V_vs_SHE, offset_basis, model, calibration}`. `type` is the electrode that was in the cell. See "The Potential Contract" and "A calibrated pseudo-reference" below. The old free-text string form is deprecated and rejected.
*   **`potential_scale`**: (Enum) The scale of the reported potentials, as the source states it.
    *   Aqueous: `RHE`, `SHE`, `NHE`, `Ag/AgCl`, `SCE`, `Hg/HgO`, `Hg/HgSO4`. `NHE` is kept as the source writes it: most authors mean SHE, while strictly the two differ by a few millivolts. A conversion to RHE that treats NHE as SHE is `derived_nominal`, with `offset_V_vs_SHE_used` 0, `offset_basis_used` `assumed`, and the assumption in `formula`.
    *   Non-aqueous: `Ag/Ag+`, a silver wire in a non-aqueous Ag⁺ solution. Ag/AgNO3 and Ag⁺/Ag are the same couple. The salt, its concentration and the solvent go in `reference_electrode.filling_solution`, and potentials on two different fillings are not comparable without a ferrocene calibration.
    *   Non-aqueous: `Fc/Fc+`, the ferrocene couple used as an internal standard, also written Fc⁺/Fc. The electrode that actually measured goes in `reference_electrode`: a `pseudo_reference`, an `Ag/Ag+`, or another electrode.
    *   Non-aqueous: `Li/Li+` and `Na/Na+`, also written Li⁺/Li and Na⁺/Na.
    *   When the scale names an electrode (`Ag/AgCl`, `SCE`, `Hg/HgO`, `Hg/HgSO4`, `Ag/Ag+`, `Li/Li+`, `Na/Na+`), `reference_electrode.type` is the same term, or `pseudo_reference` for a bare wire or another quasi-reference calibrated to that scale, with `reference_electrode.calibration` saying how ("A calibrated pseudo-reference" below); anything else is rejected. If the electrode in the cell was another reference electrode of known potential and the source gives its potentials on this scale only (an Ag/AgCl electrode, potentials given against SCE), the type is the scale's and `reference_electrode.model` names the electrode that was used. With `RHE`, `SHE`, `NHE` and `Fc/Fc+` the type is the electrode that was used.
    *   A non-aqueous scale governs, even when an aqueous double-junction reference measured the potential. Its potential has no RHE value (`rhe_basis` `not_applicable`, `value_V` null), unless the source calibrated the reference against RHE in that medium. That case is `derived_calibrated`, with the calibration in `conversion`. Any other RHE tier on a non-aqueous scale draws `NON_AQUEOUS_SCALE_ON_RHE`.
    *   A rotating electrode is not a cell. An RDE, RRDE or rotating cylinder (`sample.electrode_type` `RCE`) sits in a cell body named by `cell_type`. Its rotation is `liquid_flow` mode `rotating_electrode` with `rotation_rpm`. A rotating cylinder's mass transfer depends on its size, so it states its outer diameter and immersed length in `sample.geometry`.
*   **`potential_setpoint_V`**: (Scalar or `null`) The applied potential vs the declared scale. Required for `control_mode` `potentiostatic`; `null` only when the source does not give it, with `setpoint_basis: not_reported`.
    *   *Constraint*: States its `potential_scale`, in context or in the series' `conditions`. A setpoint without one draws `POTENTIAL_WITHOUT_SCALE`. A two-electrode device with no reference, whose voltage is a cell voltage, is not checked.
    *   *Constraint*: When `potential_scale` names a physical electrode, the structured `reference_electrode` object is required. (`scale_is_converted` no longer exists — conversion status lives in `potential_vs_RHE`.)
    *   *Prohibition*: Open Circuit Potentials (OCP) are **Measured Responses** and belong in the Measurement Payload, not Context.
*   **`current_setpoint_mA_cm2`**: (Scalar or `null`) The applied current density. Required for `control_mode` `galvanostatic`; `null` only when the source does not give it, with `setpoint_basis: not_reported`.
*   **`setpoint_basis`**: (Enum, Optional) `stated` or `not_reported`. See "When the source does not give the setpoint". `stated` needs a hold and its number. May be left out when the setpoint is a number.
*   **`scan_rate_mV_s`**: (Scalar, Optional) Potential sweep rate of a sweep (CV, LSV), in mV/s, positive whatever the direction (`SWEEP_VALUE_INVALID`). Essential for interpreting kinetic vs capacitive contributions.
*   **`sweep_type`**: (Enum, Optional) `cyclic` (back and forth between the limits, `n_cycles` times) or `linear` (one sweep in one direction, an LSV). Stated whatever technique recorded the data: an operando XAS or Raman record taken during a CV is `cyclic`.
*   **`initial_sweep_direction`**: (Enum, Optional) `anodic` (positive-going, potential increasing) or `cathodic` (negative-going). On a linear sweep it is the only direction; on a cyclic sweep it is the branch that came first.
*   **`potential_lower_V`**, **`potential_upper_V`**: (Scalar or `null`, Optional) The lower and upper limits of a sweep, on `potential_scale`, whatever the direction. They are the applied potential, as programmed or read back, and never iR-corrected. `null` means the source states no such limit: a window with one known limit writes the other as `null` rather than leaving it out (`SWEEP_LIMITS_INCONSISTENT`, `SWEEP_LIMITS_WITHOUT_SCALE`). A sweep's limits go here, never in `potential_setpoint_V`.
*   **`potential_start_V`**: (Scalar, Optional) Where the sweep started, on `potential_scale`: inside the window or at one of its limits (a CV may start at the open-circuit potential).
*   **`n_cycles`**: (Integer ≥ 1, Optional) How many cycles the protocol ran: sweep cycles of a cyclic sweep (one cycle is one sweep up and one down), or charge–discharge cycles of a galvanostatic cycling protocol. It is a count, never an index. The cycle a value or a series comes from is `cycle_number`, in the descriptor's `at` or in `series[].conditions`: a file holding cycle 2 of a CV has `cycle_number` 2, and `n_cycles` is the number of cycles that were run. A linear sweep has none (`CYCLES_ON_A_LINEAR_SWEEP`). Cycles run before this measurement, such as an accelerated durability test before an LSV, are the sample's history (`sample.material.notes`), not this record's `n_cycles`. A record that also carries `context.modulation` for the same drive states the same number in both.
*   **`sweep_values_basis`**: (Enum, Optional) Where the sweep's programme values (limits, start, scan rate, cycles) come from: `programmed` (set on the potentiostat, or stated by the source as the programme), `measured_readback` (derived from the recorded potential and time), `not_reported`.
    *   These fields describe a sweep. On a record whose `control_mode` is not `potentiodynamic` or `mixed` they draw `SWEEP_FIELDS_WITHOUT_SWEEP` (`n_cycles` excepted, since it also counts charge–discharge cycles). A sweep that was a protocol step with no result of its own (a conditioning CV before a hold) is a series of its own, with these keys in its `series[].conditions`; it makes that series a sweep, not the record. When the sweep differs between series, each series states it there under the same keys, on the record's `potential_scale` unless the series states its own `potential_scale` in its conditions (a protocol step measured on another scale, as in [Record-Granularity](Record-Granularity.md#multi-step-protocols)).
*   **`ir_compensation`**: (Object, Optional) iR compensation applied during measurement.
    *   **`method`**: (Enum) `none`, `automatic`, `manual`, `post_hoc`, `EIS_based`.
    *   **`percent`**: (Scalar) Percentage of iR compensation applied (e.g., 85).
    *   **`cell_resistance_ohm`**: (Scalar) The uncompensated resistance the correction used, in ohm, e.g. from impedance.
    *   **`applied_to_reported_potential`**: (Boolean) `true` when `potential_setpoint_V` already contains the correction, `false` when it is the potential as applied. For the value on RHE the same question is answered by `potential_vs_RHE.ir_corrected`.
    *   **`notes`**: (String) Anything else about the correction.
*   **`potential_vs_RHE`**: (Object) The potential on the RHE scale, with how it was obtained. See "The Potential Contract" below.
*   **`reaction_notes`**: (String, Optional) A detail of the electrode reaction that the token cannot express. New records write `context.reaction.notes`.
*   **`notes`**: (String, Optional) What no field above holds: a pre-conditioning step that recorded no trace, a detail of the cell or the protocol. Never a value that has a field.

### 3.4 `context.transport`
How reactants and liquids reach the catalyst. CO2 or CO passed through a gas-diffusion electrode reaches the catalyst from the gas phase; bubbled into the electrolyte it reaches it dissolved, and CO dissolves about 30 times less than CO2. A Faradaic efficiency is comparable with another only when both routes are known. Three questions, three lists. **Read `supply` first**: it is the statement about the catalyst.

*   **`liquid_flow`**: (Array) How each liquid that touches the catalyst or an electrode moves, one entry per compartment.
    *   **`compartment`**: (Enum, Required) `electrolyte` (the one liquid of an undivided cell), `catholyte`, `anolyte`, `reaction_liquid` (a slurry or a batch liquid).
    *   **`mode`**: (Enum, Required) `none` (the compartment holds no liquid: the dry cathode of a zero-gap cell, a gas-solid reactor), `stagnant`, `gas_agitated` (moved only by a gas sparged through it), `stirred`, `rotating_electrode`, `single_pass` (pumped once past the catalyst and not returned), `recirculating` (pumped from a reservoir through the cell and back, a closed loop; an electrolyte the source calls circulated or circulating is recirculating), `flowing_unspecified` (pumped, with nothing that tells once-through from a loop), `not_reported`.
    *   **`rotation_rpm`**, **`stir_rate_rpm`**, **`flow_rate`** `{value, unit}` (unit `mL/min`, `uL/min`, `L/min`). A compartment with mode `none` has none of them.
    *   A compartment the record leaves out is not stated. A dry compartment is stated with mode `none`.
*   **`streams`**: (Array) What enters the cell or reactor from outside, one entry per inlet.
    *   **`stream_id`** (Required, unique), **`phase`** (`gas`, `liquid`), **`to`** (`cathode_gas_side`, `anode_gas_side`, `catholyte`, `anolyte`, `electrolyte`, `reaction_liquid`, `reservoir`, `reactor`), **`composition`** (Required, verbatim: "10% CO2 in H2").
    *   **`mole_fractions`** (species token to fraction, summing to at most 1), **`flow_rate`** `{value, unit}` (`sccm`, `slm` for a gas; `mL/min`, `uL/min`, `L/min`), **`pressure`** `{value, unit, basis: absolute | gauge | not_reported}`, **`relative_humidity_percent`**, **`temperature_K`**.
    *   A sealed headspace or a batch charge is not a stream: its gases are supply entries with source `initial_charge`.
*   **`supply`**: (Array) How each species that matters reaches the catalyst: one entry per species and route. CO2 through a gas-diffusion electrode and CO2 dissolved in the catholyte are two entries.
    *   **`species`** (Required): a token from `context.transport.species` (CO2, O2, H2O, OH-, CO3^2-, ...). Aliases are read as their token; an isotope label is a prefix (13CO2). An unknown species is kept with an information note.
    *   **`role`** (Required): `reactant` (consumed by the declared reaction at the working electrode), `intermediate` (consumed here, made elsewhere in the device), `atmosphere` (present, not consumed: an O2 saturation in OER, an Ar purge), `carrier` (the diluent of a stream).
    *   **`source`** (Required): `external_stream` (with `stream_id`), `electrolyte_equilibrium` (the electrolyte itself: OH- in KOH, CO2 from bicarbonate with no CO2 feed), `generated_in_situ` (with `generated_by`), `initial_charge`, `none` (deliberately not supplied: a control run without the reactant), `not_reported`.
    *   **`path`** and **`arrival_phase`** (Required unless source is `none`, which has neither). Path: `porous_electrode` (from the gas side of a porous electrode: a GDE, an MEA, the porous electrode of a solid-oxide cell), `sparged_in_cell`, `presaturated_liquid`, `headspace`, `membrane_contactor`, `bulk_gas_flow`, `bulk_liquid`, `not_reported`. Arrival phase at the catalyst: `gas`, `dissolved` (any solute: CO2(aq), nitrate, urea), `liquid` (the species is the liquid itself, such as water as the solvent), `not_reported`.
    *   **Bubbled, saturated or circulated.** A gas bubbled through the liquid in the cell during the measurement is `sparged_in_cell`. A gas bubbled only before it (and perhaps kept above the liquid as a blanket), or an "X-saturated" electrolyte with no more detail, is `presaturated_liquid`. A gas-saturated electrolyte circulated through a flow cell is a closed loop: the gas is bubbled into a reservoir, and the liquid is pumped through the cell and back to it. That is `liquid_flow` `recirculating`, the stream entering the `reservoir`, and the path `presaturated_liquid`. All of these arrive `dissolved`.
    *   **`side`**: `cathode` or `anode`. An entry without a side is read as at the working electrode; a species consumed at the counter electrode (OH- at the anode of a CO2 electrolyzer) states its side.
    *   **`partial_pressure`** `{value, unit}` (absolute, in `bar`, `kPa`, `Pa` or `atm`); **`dissolved_concentration`** `{value, unit: M | mM | uM, basis: measured | stated_by_source}`; **`dissolved_concentration_estimate`** `{value, unit, method, inputs, reference, estimated_by}`, kept apart so an estimate is never read as a measurement and can be recomputed from its inputs.
    *   **`generated_by`**: what makes an `intermediate` or a `generated_in_situ` species ("Au stripes").

**Checks** (all warnings unless noted; tables in [Validation-Rules](Validation-Rules.md)):
*   `REACTANT_DELIVERY_UNSTATED`: a performance record (not computational) of a reaction listed in `context.reaction_delivered_reactants` (CO2RR, CORR, ORR, HOR, N2RR) with no supply entry of role `reactant` or `intermediate` for its consumed species. `not_reported` answers it with the note `DELIVERY_NOT_REPORTED`; a `reactant` entry with source `none` answers it for a control. The earlier fields never answer it.
*   `SUPPLY_ROLE_NOT_IN_REACTION`: a `reactant` the reaction does not consume (`context.reaction_allowed_reactants`).
*   `LEGACY_FEED_IS_A_PRODUCT`: a stored feed that names a gas the reaction makes (O2 for OER), with no supply entry for it.
*   `DELIVERY_CONTRADICTS_ELECTRODE`: a route through a porous electrode on a film, a foil, a single crystal, an RDE or a pellet. A catalyst on a gas-diffusion layer is `electrode_type` GDE.
*   `SUPPLY_PHASE_INCONSISTENT`, `STREAM_ROUTE_INCONSISTENT` (a stream cannot deliver what supply says), `TRANSPORT_REFERENCE_INVALID`, `SUPPLY_FEED_CONFLICT`; information notes `TRANSPORT_FIELD_DEPRECATED`, `SPECIES_NOT_IN_VOCABULARY` (also for an alias written instead of its token).
*   `FEED_UNDECLARED` (error): a `gde_cell`, `mea_cell` or `zero_gap_cell` that states no stream.

**Example: a GDE flow cell** ([`examples/co2rr_performance_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/co2rr_performance_record.json))
```json
"transport": {
  "liquid_flow": [{"compartment": "catholyte", "mode": "recirculating"}],
  "streams": [{"stream_id": "co2", "phase": "gas", "to": "cathode_gas_side", "composition": "CO2",
               "flow_rate": {"value": 20.0, "unit": "sccm"}}],
  "supply": [{"species": "CO2", "role": "reactant", "source": "external_stream", "stream_id": "co2",
              "path": "porous_electrode", "arrival_phase": "gas", "side": "cathode"}]
}
```

**Example: the same gas bubbled into an H-cell**
```json
"transport": {
  "liquid_flow": [{"compartment": "catholyte", "mode": "gas_agitated"}],
  "streams": [{"stream_id": "co2", "phase": "gas", "to": "catholyte", "composition": "CO2"}],
  "supply": [{"species": "CO2", "role": "reactant", "source": "external_stream", "stream_id": "co2",
              "path": "sparged_in_cell", "arrival_phase": "dissolved", "side": "cathode"}]
}
```

**Example: a CO2-saturated catholyte circulated through a flow cell** (a film electrode: the gas is bubbled into the reservoir, the liquid loops through the cell)
```json
"transport": {
  "liquid_flow": [{"compartment": "catholyte", "mode": "recirculating", "flow_rate": {"value": 10, "unit": "mL/min"}}],
  "streams": [{"stream_id": "co2", "phase": "gas", "to": "reservoir", "composition": "CO2", "flow_rate": {"value": 5, "unit": "sccm"}}],
  "supply": [{"species": "CO2", "role": "reactant", "source": "external_stream", "stream_id": "co2",
              "path": "presaturated_liquid", "arrival_phase": "dissolved", "side": "cathode"}]
}
```

**Example: OER in O2-saturated KOH** ([`examples/oer_cyclic_voltammetry_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/oer_cyclic_voltammetry_record.json)). O2 is what OER makes; a saturation fixes the O2/H2O equilibrium potential, so O2 is an `atmosphere`.
```json
"transport": {
  "liquid_flow": [{"compartment": "electrolyte", "mode": "stagnant"}],
  "streams": [{"stream_id": "o2", "phase": "gas", "to": "electrolyte", "composition": "O2"}],
  "supply": [{"species": "OH-", "role": "reactant", "source": "electrolyte_equilibrium", "path": "bulk_liquid", "arrival_phase": "dissolved"},
             {"species": "O2", "role": "atmosphere", "source": "external_stream", "stream_id": "o2",
              "path": "presaturated_liquid", "arrival_phase": "dissolved"}]
}
```

**Example: a water electrolyzer with a dry cathode** ([`examples/electrolyzer_durability_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/electrolyzer_durability_record.json))
```json
"transport": {
  "liquid_flow": [{"compartment": "anolyte", "mode": "flowing_unspecified"}, {"compartment": "catholyte", "mode": "none"}],
  "streams": [{"stream_id": "water", "phase": "liquid", "to": "anolyte", "composition": "deionized water"}],
  "supply": [{"species": "H2O", "role": "reactant", "source": "external_stream", "stream_id": "water",
              "path": "bulk_liquid", "arrival_phase": "liquid", "side": "anode"}]
}
```

**Example: a fixed bed fed 10% CO2 in H2** (a gas-solid reactor: no liquid, both reactants from one stream)
```json
"transport": {
  "liquid_flow": [{"compartment": "reaction_liquid", "mode": "none"}],
  "streams": [{"stream_id": "feed", "phase": "gas", "to": "reactor", "composition": "10% CO2 in H2",
               "mole_fractions": {"CO2": 0.1, "H2": 0.9}, "flow_rate": {"value": 50, "unit": "sccm"},
               "pressure": {"value": 30, "unit": "bar", "basis": "absolute"}}],
  "supply": [{"species": "CO2", "role": "reactant", "source": "external_stream", "stream_id": "feed", "path": "bulk_gas_flow", "arrival_phase": "gas"},
             {"species": "H2", "role": "reactant", "source": "external_stream", "stream_id": "feed", "path": "bulk_gas_flow", "arrival_phase": "gas"}]
}
```

**Example: CO made on Au and reduced on Cu**, next to the CO2 that feeds the Au
```json
"transport": {
  "streams": [{"stream_id": "co2", "phase": "gas", "to": "catholyte", "composition": "CO2"}],
  "supply": [{"species": "CO2", "role": "reactant", "source": "external_stream", "stream_id": "co2",
              "path": "sparged_in_cell", "arrival_phase": "dissolved"},
             {"species": "CO", "role": "intermediate", "source": "generated_in_situ", "generated_by": "Au stripes",
              "path": "not_reported", "arrival_phase": "not_reported"}]
}
```

**Example: an Ar control of N2 reduction** (the reactant deliberately absent)
```json
"transport": {
  "streams": [{"stream_id": "ar", "phase": "gas", "to": "catholyte", "composition": "Ar"}],
  "supply": [{"species": "N2", "role": "reactant", "source": "none"},
             {"species": "Ar", "role": "atmosphere", "source": "external_stream", "stream_id": "ar",
              "path": "presaturated_liquid", "arrival_phase": "dissolved"}]
}
```

**Reading a stored record.** Read `supply` first. A record written before 2026-12-04 may carry only the earlier fields, and its route is then unknown: `flow_mode` `gas_diffusion` is not evidence of a porous electrode (93 stored film records say it, `DELIVERY_CONTRADICTS_ELECTRODE`); a `feed` says what flowed, not where nor whether it was consumed; an O2 feed on an OER record is either a saturation or a converter's error (`LEGACY_FEED_IS_A_PRODUCT`). To find CO2RR records where CO2 reached the catalyst as gas, select supply entries whose species is the token CO2 (or an isotope label such as 13CO2), with role `reactant`, `arrival_phase` `gas` and a side that is absent or `cathode`, and leave out records that draw `DELIVERY_CONTRADICTS_ELECTRODE`. Records with only the earlier fields belong to neither answer.

**Updating a stored record.** The owner states the route from the source; the old fields are never converted in bulk. A stored record is sent again only when the source states something it lacks: a route the source does not state stays a warning, and not_reported is written only within an edit sent for another reason. A record that gains the new lists drops the earlier fields in the same edit. A checklist for the person or agent reading the source:

| Earlier field | Check in the source | New statement |
|---|---|---|
| `flow_mode` `stagnant`, `flowing_liquid`, `rotating_disk` (+ `rotation_speed_rpm`) | How the liquid moved, in which compartment | `liquid_flow` (`stagnant`; `recirculating` for a circulated electrolyte, `single_pass` when it is not returned, `flowing_unspecified` when nothing tells; `rotating_electrode` with `rotation_rpm`) |
| `flow_mode` `gas_diffusion` | That the electrode is porous and gas-fed (a GDE, an MEA) | `supply` path `porous_electrode`, arrival `gas`; on a film or a foil, the route the source describes instead |
| `flow_mode` `bubbling_gas` | A sparge in the cell, a pre-saturation, a purge followed by a blanket, or a saturated electrolyte circulated from a reservoir | path `sparged_in_cell` or `presaturated_liquid` (for the circulated loop, the stream to `reservoir` and `liquid_flow` `recirculating`), arrival `dissolved` |
| `feed` | Where each gas entered and whether it is consumed | `streams` (verbatim composition), one `supply` entry per species with its role; a pressure only with its basis |
| `feed` naming a product (O2 on OER) | Whether the electrolyte was saturated with it | `supply` role `atmosphere`, or no entry |

When the new fields are written, the earlier ones, `flow_mode_notes` included, are removed (`TRANSPORT_FIELD_DEPRECATED`).

*   **Earlier fields**, kept so stored records validate: `flow_mode` (`stagnant`, `flowing_liquid`, `bubbling_gas`, `gas_diffusion`, `rotating_disk`), `rotation_speed_rpm`, `feed` `{phase, composition, flow_rate, flow_rate_unit, partial_pressures, CO_percent, pressure_bar, notes}`, `flow_mode_notes`. New records write the three lists.

### 3.5 `context.simulation_assumptions`
For `in_silico` records, the model-level handling of physical conditions.
*   **`solvation_model`**: (Enum) `none`, `implicit`, `explicit` — the ONLY field defined in v1.05.

*   *Prohibition*: Numerical and engine parameters are not Context. K-points, cutoffs and smearing have fields in `computation.method`, the dielectric constant of the solvent in `computation.potential_method`; a thermostat, a barostat, a time step or an applied field goes in `computation.method.notes`.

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
*   `context.temperature_K` (0 for an electronic energy; section 3.1a)
*   `context.simulation_assumptions.solvation_model`

## 5. Prohibitions

To maintain semantic clarity, the Context block **must not contain**:

1.  **Hardware Details**: "Heater Model 3000" or "Beamline Slit Size" belongs in the **System** block or **Assets** metadata. Context records the *Temperature*, not the *Heater*.
2.  **Sample Preparation History**: "Calcined at 400 C" goes in `sample.material.notes`, not Context. Context describes the state *during* the record's acquisition, not prior to it.
3.  **Measured Responses**: Use the **Measurement Payload** for dependent variables. Do not put the *measured* current in Context if it was the response to a voltage step; only the voltage *setpoint* belongs in Context.
4.  **Method Parameters**: DFT cutoffs, basis sets, or integration times belong in **Computation.method** or **Measurement.series**, not Context. Context describes the *physical system's state*, not the *probe's parameters*.

## 6. Design Principles

1.  **Agent-Centric**: A condition is a number or a term in a field of its own, to support easy SQL-like filtering by agents (e.g., `WHERE context.temperature_K = 300` or `WHERE context.electrochemistry.pH > 7`).
2.  **No Data**: Context holds no measured vector and no time series. A condition that was recorded over time is a series in Measurement; a periodic one is described by `modulation`; a complex protocol is an Asset. The lists Context does hold (`transport.liquid_flow`, `streams`, `supply`, `modulation.levels`) describe the set-up, one entry per compartment, inlet, species or level.
3.  **Minimalism**: Only include conditions that actively define the thermodynamic or physical state relative to the scientific claim; omit irrelevant factors.
4.  **Composability**: Sub-blocks can be mixed. A "heated electrochemical flow cell" record will contain `thermodynamics`, `electrochemistry`, and `transport` blocks simultaneously.

## The Potential Contract (2026-06-12)

**Principle: the as-measured potential is inviolable PRIMARY data. A derived RHE value lives alongside it for queryability — clearly labeled, carrying its full conversion provenance. Conversions never overwrite measurements.**

### The three slots

| Slot | Field | Rule |
|---|---|---|
| PRIMARY | `potential_setpoint_V` + `potential_scale` (and descriptor/channel potentials via their unit token) | Exactly as measured/reported. Never altered. |
| REFERENCE SPEC | `reference_electrode` {type, filling_solution, offset_V_vs_SHE, offset_basis, model, calibration} | Required when `potential_scale` names a physical electrode; `type` is that electrode, or `pseudo_reference` with its `calibration`. The filling solution is the INTERNAL liquid inside the reference electrode body — not the cell electrolyte (that is `electrolyte`). It sets the reference potential via the Cl⁻ activity at the Ag/AgCl wire: sat. KCl → 0.197 V, 3 M → 0.210 V, 1 M → 0.235 V vs SHE. Vendor naming "Ag/AgCl (3 M KCl)" refers to this filling. |
| DERIVED | `potential_vs_RHE` {value_V, lower_V, upper_V, rhe_basis, uncertainty_V, ir_corrected, conversion} | The canonical query axis. `value_V` is null only with an explicit `not_*` rhe_basis, so that no record silently falls off the potential axis, or on a sweep, which has no single potential and states its window on RHE in `lower_V` and `upper_V` (below). The validator does not catch a null under another basis. |

### Trust tiers (`rhe_basis`)

| Tier | Value | Meaning |
|---|---|---|
| 1 | `measured_direct` | Physical RHE reference; value IS the measurement |
| 2 | `derived_calibrated` | Converted with a calibrated reference offset |
| 3 | `reported_as_RHE` | Source stated RHE; conversion unrecoverable |
| 4 | `derived_nominal` | Converted with tabulated/assumed offset + nominal pH |
| — | `in_silico_setpoint` | CHE / grand-canonical applied potential |
| ∅ | `not_convertible_no_pH`, `not_convertible_no_reference_offset`, `not_reported` | value_V null, reason explicit |
| ∅ | `not_applicable` | value_V null; no potential on RHE exists: a two-electrode device with no reference (a full-cell electrolyzer, a battery), or a non-aqueous cell (`potential_scale` `Ag/Ag+`, `Fc/Fc+`, `Li/Li+` or `Na/Na+`). Distinct from `not_reported`. A record that states an aqueous reference electrode (Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4, RHE, SHE) or an aqueous `potential_scale` has a potential on RHE unless its `potential_scale` is non-aqueous, and `not_applicable` on it draws `NOT_APPLICABLE_WITH_A_REFERENCE`. |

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
- the complete cell description: `cell_type`, what it is fed (`context.transport.streams` and `supply`), the electrolyte and any anolyte, the temperature, and for a two-electrode device the membrane, the active area and the catalyst and loading on each side.

A galvanostatic half-cell performance record that says nothing about its potential is rejected (`GALVANOSTATIC_NO_POTENTIAL`). A record that states the potential was not reported is complete: it stays off the potential axis and is found by its current, its cell and its products.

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
  "transport": {"streams": [{"stream_id": "co2", "phase": "gas", "to": "cathode_gas_side", "composition": "CO2",
                              "flow_rate": {"value": 20, "unit": "sccm"}}],
                "supply": [{"species": "CO2", "role": "reactant", "source": "external_stream", "stream_id": "co2",
                            "path": "porous_electrode", "arrival_phase": "gas", "side": "cathode"}]}
}
```

### When the source does not give the setpoint

Some papers show the product of a hold and never print the potential, or give only a range for a set of runs. The setpoint is then `null`, and `setpoint_basis` says why:

```json
"electrochemistry": {
  "control_mode": "potentiostatic", "potential_setpoint_V": null, "setpoint_basis": "not_reported",
  "potential_scale": "Ag/AgCl", "reference_electrode": {"type": "Ag/AgCl"},
  "potential_vs_RHE": {"value_V": null, "rhe_basis": "not_reported"},
  "notes": "The text gives a range for all runs: between -2.0 and -3.0 V vs Ag/AgCl."
}
```

- The two come together, and the field is written: `not_reported` with no setpoint field is rejected, on a `mixed` protocol too. A `null` without `setpoint_basis: not_reported` is rejected, because it may be a converter's accident, and `not_reported` beside a number is rejected.
- It is for a hold: `potentiostatic` (`potential_setpoint_V`), `galvanostatic` (`current_setpoint_mA_cm2`) and `mixed`. A sweep has limits and no setpoint; open circuit has none either. Both leave the fields out.
- A range or a list of potentials goes in `notes`. Never store its middle or one of its ends as the setpoint.
- With a null potential, `potential_vs_RHE.value_V` is `null` too, on a potentiostatic hold and on a mixed protocol. If the source gives the potential on RHE only, that value is the setpoint: `potential_setpoint_V` with `potential_scale: RHE`.
- The record carries a warning: `NOT_REPORTED_BY_THE_SOURCE` for a paper, `NOT_REPORTED_ON_OWN_DATA` for your own data, where the log book or the potentiostat's file has the number.

### A calibrated pseudo-reference

Nothing fixes the potential of a bare silver or platinum wire: it depends on the solution and can drift. Its potentials mean something only on the scale it was calibrated to. Name the electrode that was in the cell, and say how it was placed on the scale:

```json
"potential_scale": "Li/Li+",
"reference_electrode": {
  "type": "pseudo_reference",
  "model": "bare silver wire in the cell electrolyte",
  "calibration": {
    "method": "scale_couple_in_cell",
    "description": "Li/Li+ from the zero-current crossover of lithium plating and stripping in the same cell"
  }
}
```

- `method`: `internal_standard` (a couple of known potential in the same electrolyte, such as ferrocene), `scale_couple_in_cell` (the couple the scale is named after, observed in the cell), `against_reference_electrode` (measured against another reference), or `not_reported`.
- `description` says what was done, as the source states it. It is required unless the method is `not_reported`, which draws the warning of any other gap. `offset_V` is the electrode's potential on the scale, when the source gives it.
- On `Ag/AgCl`, `SCE`, `Hg/HgO`, `Hg/HgSO4`, `Ag/Ag+`, `Li/Li+` and `Na/Na+` a pseudo-reference without a calibration is rejected. On `RHE`, `SHE` and `NHE` state the calibration too, although the validator does not ask for it yet. On `Fc/Fc+` the scale itself names the internal standard, so the block is optional.
- Never write `type: Li/Li+` or `type: Ag/AgCl` for a wire that was only calibrated to that scale.
- The complete record: [`examples/nonaqueous_foil_calibrated_wire_record.json`](https://isaac.slac.stanford.edu/portal/api/examples/nonaqueous_foil_calibrated_wire_record.json).

### The fields of `potential_vs_RHE`

| Field | Meaning |
|---|---|
| `value_V` | The operating potential on RHE: the setpoint of a potentiostatic hold, the steady measured potential of a galvanostatic one. `null` on a sweep and with a `not_*` tier. |
| `lower_V`, `upper_V` | The window of a sweep on RHE. |
| `rhe_basis` | (Required) The trust tier, above. |
| `uncertainty_V` | The estimated uncertainty of the value on RHE, in V: the reference offset and the pH together. |
| `ir_corrected` | `yes`, `no` or `unknown`: whether the RHE value contains an iR correction. It may differ from the primary potential. |
| `conversion` | How the value was computed (next). |

### Conversion provenance

| Field of `conversion` | Meaning |
|---|---|
| `input_path` | Which value of the record was converted: `context.electrochemistry.potential_setpoint_V`, `descriptors:steady_state_potential`, or on a sweep the potential axis of the series. |
| `from_scale` | The scale it was on, e.g. `Ag/AgCl`. |
| `formula` | The formula used, e.g. `E_RHE = E_meas + offset_V_vs_SHE + 0.0591*pH`; the source's own when it gives one. |
| `offset_V_vs_SHE_used`, `offset_basis_used` | The reference's offset against SHE that went into the formula, and where it comes from (`tabulated`, `vendor_spec`, `calibrated`, `reported_by_source`, `assumed`). |
| `pH_used`, `pH_basis_used` | The pH that went into the formula, and whether it was `measured`, `nominal` or `buffered_assumed`. |
| `rhe_conversion_offset_V` | One calibrated constant in place of offset and pH (below). |
| `converted_by`, `converted_utc` | Who or which program converted it, and when. |

`conversion` snapshots its inputs (`pH_used`, `offset_V_vs_SHE_used`) even though they duplicate context fields — deliberately, so a later context edit cannot silently invalidate the derivation. The validator recomputes derived values from their own frozen inputs and rejects records where value and provenance disagree by more than 5 mV.

### Calibrated conversion constants (added 2026-06-12, with JCAP/Caltech)

When a lab calibrates its reference electrode against a master reference, the bundled constant lives in `potential_vs_RHE.conversion.rhe_conversion_offset_V`:

> **E_RHE = E_measured + rhe_conversion_offset_V**  *or*  **E_RHE = E_measured − rhe_conversion_offset_V**

The validator follows the SIGN in `conversion.formula`, so you may keep the source convention verbatim. Caltech, for example, reports a **negative** `rhe_conversion_offset_V` with a **subtractive** formula, and that is preserved as-is (raw-data preservation). Just keep `value_V`, the offset, and the formula mutually consistent. Example: a reference calibrated at +1.04 V vs RHE → store `rhe_conversion_offset_V: 1.04` with the formula `E_RHE = E_measured + rhe_conversion_offset_V`; for a measured 0.1495 V the derived value is 0.1495 + 1.04 = 1.19 V. The validator recomputes with the formula's sign (`E_measured + offset` when the formula adds it, `E_measured − offset` when it subtracts it) and rejects a `value_V` mismatch beyond 5 mV, so a wrong sign is caught immediately. A sweep's `lower_V` and `upper_V` are recomputed the same way (`RHE_WINDOW_MISMATCH`).

This single additive value includes both the electrode offset and the Nernst pH term, corrected for individual-electrode drift. Records using it carry `rhe_basis: derived_calibrated` — the trust tier meta-analyses filter for. The as-measured value remains untouched, always.

### Deprecated by this contract (rejected in the block named)

| Old | New home |
|---|---|
| `context.electrochemistry.scale_is_converted` | gone — primaries are by definition unconverted; conversion status lives in `potential_vs_RHE` |
| free-text `system.configuration.reference_electrode` | structured `context.electrochemistry.reference_electrode` |
| formula strings in `system.configuration.potential_conversion` | `potential_vs_RHE.conversion.formula` |
| `context.electrochemistry.actual_iR_corrected_potential_V_vs_RHE` | `potential_vs_RHE` with `ir_corrected: "yes"` |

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
| What it is fed | `context.transport.streams` and `supply` (e.g. humidified CO2 to the cathode gas side, deionized water to the anode) | `FEED_UNDECLARED` |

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

**`context.electrochemistry.potential_scale`** — The scale of the reported potentials, as the source states it. Aqueous: RHE, SHE, NHE (kept as the source writes it; a conversion to RHE that treats it as SHE is derived_nominal and says so in its formula), Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4. Non-aqueous: Ag/Ag+ (Ag/AgNO3 and Ag+/Ag are the same couple; the salt, its concentration and the solvent go in reference_electrode.filling_solution), Fc/Fc+ (the ferrocene couple as an internal standard, also written Fc+/Fc), Li/Li+ and Na/Na+ (also written Li+/Li, Na+/Na). A potential on a non-aqueous scale has no RHE value (rhe_basis not_applicable) unless the source calibrates one (derived_calibrated with its conversion).
```
RHE, SHE, NHE, Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4, Ag/Ag+, Fc/Fc+, Li/Li+, Na/Na+
```

**`context.electrochemistry.potential_vs_RHE.rhe_basis`** — Trust tier of the derived RHE potential. Filter meta-analyses with rhe_basis IN (measured_direct, derived_calibrated).
```
measured_direct, derived_calibrated, reported_as_RHE, derived_nominal, in_silico_setpoint, not_convertible_no_pH, not_convertible_no_reference_offset, not_reported, not_applicable
```

**`context.electrochemistry.reaction`** — DEPRECATED: use context.reaction.name. Kept so stored records validate; when present it must equal context.reaction.name.
```
CO2RR, CORR, OER, HER, ORR, NRR, N2RR, AOR, FOR, water_splitting, surface_oxidation, stripping_voltammetry, None, NO3RR, urea_synthesis
```

**`context.electrochemistry.reference_electrode.calibration.method`** — How a reference electrode was placed on potential_scale. internal_standard: a redox couple of known potential in the same electrolyte (ferrocene). scale_couple_in_cell: the couple the scale is named after, observed in the cell itself (lithium plating and stripping for Li/Li+). against_reference_electrode: measured against another reference electrode. not_reported: the source gives the scale and not how the electrode was placed on it.
```
internal_standard, scale_couple_in_cell, against_reference_electrode, not_reported
```

**`context.electrochemistry.reference_electrode.type`** — Physical reference electrode chemistry. Ag/Ag+ (a silver wire in a non-aqueous Ag+ solution, also written Ag/AgNO3), Li/Li+ and Na/Na+ are non-aqueous references. pseudo_reference: a quasi-reference such as a bare wire: nothing fixes its potential, which depends on the solution and can drift. Its potentials go on the scale it was calibrated to (often Fc/Fc+, by an internal standard); on a scale named after another electrode (Li/Li+, Ag/AgCl) the calibration is stated in reference_electrode.calibration. other: a reference not listed, named in notes.
```
Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4, RHE, SHE, Ag/Ag+, Li/Li+, Na/Na+, pseudo_reference, other
```

**`context.electrochemistry.setpoint_basis`** — Where the setpoint of a hold (potential_setpoint_V, current_setpoint_mA_cm2) comes from. 'stated': the source or the instrument gives the number. 'not_reported': the source does not give one value; the setpoint is null, and a range or a list the source gives goes in notes. For potentiostatic, galvanostatic and mixed control only: a sweep has limits, no setpoint.
```
stated, not_reported
```

**`context.electrochemistry.sweep_type`** — The shape of a sweep, whatever technique recorded the data. cyclic = back and forth between the limits, n_cycles times; linear = one sweep in one direction (LSV), with initial_sweep_direction.
```
cyclic, linear
```

**`context.electrochemistry.sweep_values_basis`** — Where a sweep's programme values (limits, start potential, scan rate, number of cycles) come from: programmed = set on the potentiostat or stated by the source as the programme; measured_readback = derived from the recorded potential and time; not_reported = the source does not say. When the values come from different places, give the basis of the window and say the rest in notes.
```
programmed, measured_readback, not_reported
```

**`context.environment`** — The surrounding condition. operando: while the reaction runs, with its activity measured. in_situ: under reaction conditions. ex_situ: outside them, in air, in vacuum or in an instrument, whether or not the source uses the word. in_silico: a calculation, always. 'not_reported': the source does not say how a measurement was made. A performance record is measured while the reaction runs, so it is operando; in_situ is accepted.
```
operando, in_situ, ex_situ, in_silico, not_reported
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

**`context.reaction.name`** — The transformation a record is about, for any chemistry. The token names what is transformed; context.reaction.drive says what drives it (photocatalytic CO2 reduction is CO2RR with drive photochemical). Electrochemical: CO2RR, CORR (CO reduction), OER, HER, ORR, HOR, N2RR (N2 reduction), NO3RR (nitrate reduction), urea_synthesis (from CO2 + nitrate), AOR (alcohol oxidation), FOR (formic acid oxidation), UOR (urea oxidation), CER (chlorine evolution), H2O2_electrosynthesis, water_splitting (full cell), H_absorption (hydrogen uptake into a host lattice, e.g. PdHx), sulfur_redox (Li-S and related cathodes), surface_oxidation and stripping_voltammetry (surface processes, not catalytic turnover). Thermal and molecular: NH3_synthesis, NH3_decomposition, CO_oxidation, CO_hydrogenation, CO_methanation (CO + 3 H2 -> CH4 + H2O), CO2_hydrogenation, CO2_methanation, methanol_synthesis, methane_dry_reforming, methane_steam_reforming, methane_partial_oxidation, water_gas_shift, Fischer_Tropsch_synthesis, propane_dehydrogenation, ethane_dehydrogenation, acetylene_semihydrogenation, alkyne_hydrogenation (an alkyne to its alkene or alkane; acetylene to ethylene is acetylene_semihydrogenation), alkene_hydrogenation, hydrodeoxygenation, NH3_SCR (selective catalytic reduction of NOx by NH3), ethylene_epoxidation, hydroformylation, olefin_metathesis, cross_coupling, HCl_oxidation (4 HCl + O2 -> 2 Cl2 + 2 H2O, the Deacon process; the electrochemical evolution of Cl2 is CER). The narrowest term that fits is the right one: CO_hydrogenation and CO2_hydrogenation are for other or mixed products. Any drive: NO_reduction (nitric oxide), NO2_reduction (nitrogen dioxide, the gas), nitrite_reduction (the anion NO2-, NO2RR); with NH3 as the reductant, NOx reduction is NH3_SCR. One surface step (a gas adsorbs, desorbs or splits) is not a reaction: a characterization record without context.reaction, or a computed adsorption energy or barrier. Request an addition through a vocabulary proposal.
```
CO2RR, CORR, OER, HER, ORR, HOR, N2RR, NO3RR, urea_synthesis, AOR, FOR, UOR, CER, H2O2_electrosynthesis, water_splitting, H_absorption, sulfur_redox, surface_oxidation, stripping_voltammetry, NH3_synthesis, NH3_decomposition, CO_oxidation, CO_hydrogenation, CO_methanation, CO2_hydrogenation, CO2_methanation, methanol_synthesis, methane_dry_reforming, methane_steam_reforming, methane_partial_oxidation, water_gas_shift, Fischer_Tropsch_synthesis, propane_dehydrogenation, ethane_dehydrogenation, acetylene_semihydrogenation, alkyne_hydrogenation, alkene_hydrogenation, hydrodeoxygenation, NH3_SCR, ethylene_epoxidation, hydroformylation, olefin_metathesis, cross_coupling, HCl_oxidation, NO_reduction, NO2_reduction, nitrite_reduction
```

**`context.reaction_allowed_reactants`** — Version 1. The species a supply entry of role reactant may name for each reaction, at the working electrode (SUPPLY_ROLE_NOT_IN_REACTION). A reaction not listed is not checked. H2O2_electrosynthesis covers both the two-electron reduction of O2 and the oxidation of water.
| reaction | allowed reactants |
|---|---|
| `CER` | `Cl-` |
| `CO2RR` | `CO2`, `HCO3-`, `CO3^2-`, `H2O`, `H+` |
| `CORR` | `CO`, `H2O`, `H+` |
| `FOR` | `HCOOH`, `HCOO-`, `OH-`, `H2O` |
| `H2O2_electrosynthesis` | `O2`, `H2O`, `OH-`, `H+` |
| `HER` | `H2O`, `H+` |
| `HOR` | `H2`, `OH-`, `H2O` |
| `N2RR` | `N2`, `H2O`, `H+` |
| `NO3RR` | `NO3-`, `H2O`, `H+` |
| `OER` | `H2O`, `OH-` |
| `ORR` | `O2`, `H2O`, `H+` |
| `UOR` | `urea`, `OH-`, `H2O` |
| `water_splitting` | `H2O`, `OH-`, `H+` |

**`context.reaction_delivered_reactants`** — Version 1. For a performance record of these reactions, how one of these species reached the catalyst is stated in supply (REACTANT_DELIVERY_UNSTATED): any one of them answers. A reaction not listed is not checked; gas-solid reactors are left out because their gas arrives as gas.
| reaction | species, any one |
|---|---|
| `CO2RR` | `CO2`, `HCO3-`, `CO3^2-` |
| `CORR` | `CO` |
| `HOR` | `H2` |
| `N2RR` | `N2` |
| `ORR` | `O2` |

**`context.reaction_product_gases`** — Version 1. Gases each reaction makes. A stored feed that names one (O2 fed to OER) says the product was fed (LEGACY_FEED_IS_A_PRODUCT): either the electrolyte was saturated with it, which supply states as role atmosphere, or the feed is not the work's.
| reaction | product gases |
|---|---|
| `CER` | `Cl2` |
| `HER` | `H2` |
| `OER` | `O2` |
| `water_splitting` | `H2`, `O2` |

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

**`context.transport.flow_mode`** — Earlier field, kept so stored records validate: it mixes how the electrolyte moves with how a gas is delivered. New records write liquid_flow and supply.
```
stagnant, flowing_liquid, bubbling_gas, gas_diffusion, rotating_disk
```

**`context.transport.flow_rate.unit`** — Units of a flow rate (liquid_flow[].flow_rate, streams[].flow_rate). sccm and slm are standard gas volumes per minute.
```
mL/min, uL/min, L/min, sccm, slm
```

**`context.transport.liquid_flow.compartment`** — electrolyte: the one liquid of an undivided cell. catholyte, anolyte: the liquids of a divided cell or a two-electrode device. reaction_liquid: the liquid of a non-electrochemical reactor (a slurry, a batch).
```
electrolyte, catholyte, anolyte, reaction_liquid
```

**`context.transport.liquid_flow.mode`** — How the liquid moves at the catalyst. none: the compartment holds no liquid (the dry cathode of a zero-gap cell; a gas-solid reactor). stagnant: no forced motion. gas_agitated: moved only by a gas sparged through it. stirred: a stirrer (stir_rate_rpm). rotating_electrode: an RDE or RRDE (rotation_rpm). single_pass: pumped once past the catalyst and not returned. recirculating: pumped from a reservoir through the cell and back, a closed loop; an electrolyte the source calls circulated or circulating is recirculating. flowing_unspecified: pumped, and the source says nothing that tells once-through from a loop. not_reported: the source does not say.
```
none, stagnant, gas_agitated, stirred, rotating_electrode, single_pass, recirculating, flowing_unspecified, not_reported
```

**`context.transport.species`** — Species tokens for supply[].species and streams[].mole_fractions keys. A charge is written after the formula with a caret for more than one (OH-, CO3^2-); an isotope label is a prefix (13CO2, 15N2) and counts as the species. A species outside the list is accepted with an information note (SPECIES_NOT_IN_VOCABULARY); the aliases below are read as their token.
```
CO2, CO, O2, H2, N2, Ar, He, H2O, NH3, NO, N2O, NO2, NO3-, NO2-, HCO3-, CO3^2-, OH-, H+, Cl-, Cl2, CH4, C2H4, C2H6, C2H2, C3H6, C3H8, CH3OH, C2H5OH, HCOOH, HCOO-, CH3COO-, H2O2, urea, glycerol
```
| written | species token |
|---|---|
| `CO(NH2)2` | `urea` |
| `CO3(2-)` | `CO3^2-` |
| `CO3--` | `CO3^2-` |
| `CO32-` | `CO3^2-` |
| `acetate` | `CH3COO-` |
| `argon` | `Ar` |
| `bicarbonate` | `HCO3-` |
| `carbon dioxide` | `CO2` |
| `carbon monoxide` | `CO` |
| `carbonate` | `CO3^2-` |
| `chloride` | `Cl-` |
| `chlorine` | `Cl2` |
| `ethanol` | `C2H5OH` |
| `formate` | `HCOO-` |
| `formic acid` | `HCOOH` |
| `helium` | `He` |
| `hydrogen` | `H2` |
| `hydroxide` | `OH-` |
| `methanol` | `CH3OH` |
| `nitrate` | `NO3-` |
| `nitrite` | `NO2-` |
| `nitrogen` | `N2` |
| `oxygen` | `O2` |
| `water` | `H2O` |

**`context.transport.streams.pressure.basis`** — absolute: the pressure itself. gauge: above the ambient pressure. not_reported: the source does not say which.
```
absolute, gauge, not_reported
```

**`context.transport.streams.pressure.unit`** — Units of a stream's pressure.
```
bar, kPa, Pa, atm, psi
```

**`context.transport.streams.to`** — Where the stream enters. cathode_gas_side, anode_gas_side: the gas side of a porous electrode or an MEA. catholyte, anolyte, electrolyte, reaction_liquid: into that liquid (a sparge, or a liquid feed). reservoir: an external reservoir feeding a recirculating liquid. reactor: a gas-solid reactor (a fixed or fluidized bed).
```
cathode_gas_side, anode_gas_side, catholyte, anolyte, electrolyte, reaction_liquid, reservoir, reactor
```

**`context.transport.supply.arrival_phase`** — The phase in which the species reaches the catalyst surface. gas: from a gas phase (a GDE, a fixed bed). dissolved: from solution, for any solute (CO2(aq), nitrate, urea). liquid: the species is the liquid itself (water as the solvent, a neat organic feed). not_reported. Required unless source is none.
```
gas, dissolved, liquid, not_reported
```

**`context.transport.supply.dissolved_concentration.basis`** — measured: the work measured it. stated_by_source: the work states it without saying it was measured. An estimate goes in dissolved_concentration_estimate.
```
measured, stated_by_source
```

**`context.transport.supply.dissolved_concentration.unit`** — Units of a dissolved concentration: M (mol/L), mM (mmol/L), uM.
```
M, mM, uM
```

**`context.transport.supply.dissolved_concentration_estimate.method`** — How an estimated concentration was computed; the inputs and the reference let it be recomputed.
```
henry_law, henry_law_with_salting_out, carbonate_speciation, other
```

**`context.transport.supply.partial_pressure.unit`** — Units of a supplied species' partial pressure (absolute).
```
bar, kPa, Pa, atm
```

**`context.transport.supply.path`** — How it reaches the catalyst. porous_electrode: through a porous electrode from its gas side: a gas-diffusion electrode, an MEA, the porous electrode of a solid-oxide cell. sparged_in_cell: bubbled into the liquid in the cell. presaturated_liquid: dissolved beforehand or in a reservoir, then delivered with the liquid. headspace: from a gas above the liquid or the solid. membrane_contactor: dissolved through a gas-permeable membrane. bulk_gas_flow: a gas flowing over or through a solid (a fixed or fluidized bed). bulk_liquid: as part of the liquid (water, nitrate, a dissolved substrate, CO2 from the electrolyte's carbonate equilibrium). not_reported: the source does not say. Required unless source is none.
```
porous_electrode, sparged_in_cell, presaturated_liquid, headspace, membrane_contactor, bulk_gas_flow, bulk_liquid, not_reported
```

**`context.transport.supply.role`** — reactant: consumed by the declared reaction at the working electrode. intermediate: consumed here but made elsewhere in the same device (CO made on Au and reduced on Cu), with source generated_in_situ and generated_by. atmosphere: present, not consumed (an O2 saturation that fixes the O2/H2O equilibrium in OER; an Ar purge). carrier: the diluent of a stream (Ar in 10% CO/Ar).
```
reactant, intermediate, atmosphere, carrier
```

**`context.transport.supply.side`** — The electrode it reaches, in a divided cell or a two-electrode device. The reaction checks read the working electrode's side.
```
cathode, anode
```

**`context.transport.supply.source`** — Where the species comes from. external_stream: a stream of this record (stream_id). electrolyte_equilibrium: the electrolyte itself, a species it contains or forms by equilibrium (OH- in KOH; CO2 from bicarbonate with no CO2 feed). generated_in_situ: made in the device (generated_by). initial_charge: put in before the run and not replenished (a sealed headspace, a batch). none: deliberately not supplied, as in a control run without the reactant (no path, phase or amount). not_reported: the source does not say.
```
external_stream, electrolyte_equilibrium, generated_in_situ, initial_charge, none, not_reported
```

<!-- END GENERATED:vocab -->
