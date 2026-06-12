# Context Definition v1.05

## 1. Definition

The **Context Block** is the semantic container that defines the external conditions, thermodynamic state, and environmental assumptions under which the record’s evidence applies. It answers the question: *Under what conditions was this entity observed?*

Context represents the **Setpoints and Assumptions** of the record—the constraints imposed on the system—as opposed to the **Measured Responses** (Measurement Payload) or the **Entity Identity** (Sample).

## 2. Role and Scope

### 2.1 Role
The Context block normalizes the environment across diverse domains. Whether a temperature is applied via a heater in a lab or a thermostat in a Molecular Dynamics simulation, it appears in the Context block as `context.thermodynamics.temperature_K`. This enables agents to query conditions (e.g., "Find all spectra taken at pH 7") without understanding the specific hardware or software used to achieve them.

### 2.2 Scope
*   **Record-Scoped**: The Context applies to the specific temporal window or logical scope of the record. It does not describe the history of the sample (Provenance) or the global state of the facility (System).
*   **Normative**: While optional in the schema (for simple records), when present, the Context block is the authoritative source for environmental data.
*   **Separation**: Context parameters must be strictly separated from:
    *   **Sample**: What the material *is* (Identity).
    *   **Measurement**: What was *observed* (Response).
    *   **Descriptors**: What was *concluded* (Interpretation).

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
    *   If `operando`: Must include at least one active control setpoint (`potential_setpoint_V` or `current_setpoint_mA_cm2`).

### 3.2 `context.thermodynamics`
Macroscopic state variables imposed on the system.
*   **`temperature_K`**: The temperature of the sample/simulation (Scalar).
*   **`pressure_Pa`**: Total pressure (Scalar).
*   **`atmosphere`**: Composition of the externally imposed bulk gas phase (e.g., "Air", "Ar", "UHV") (String).
    *   *Constraint*: Specific species partial pressures belong in `context.transport.feed.partial_pressures`.

### 3.3 `context.electrochemistry`
For records involving electrochemical cells or half-cell simulations.
*   **`reaction`**: (Enum) The intended electrochemical reaction.
    *   Values: `CO2RR`, `CORR`, `OER`, `HER`, `ORR`, `NRR`, `N2RR`, `AOR` (alcohol oxidation), `FOR` (formic acid oxidation), `water_splitting`, `surface_oxidation`, `stripping_voltammetry`, `None`.
*   **`cell_type`**: (Enum) The specific hardware rig body.
    *   Values: `flow_cell`, `microfluidic_flow_cell`, `h_cell`, `beaker_cell`, `gde_cell`, `mea_cell`, `zero_gap_cell`, `coin_cell`, `three_electrode`.
*   **`control_mode`**: (Enum) `potentiostatic`, `galvanostatic`, `potentiodynamic`, `open_circuit`, `mixed`.
    *   Use `potentiodynamic` for techniques that sweep potential (CV, LSV).
*   **`electrolyte`**: (Object) Canonical structured form:
    *   **`name`**: (String, Required) Chemical name of the electrolyte (e.g., "KHCO3", "HClO4").
    *   **`concentration_M`**: (Scalar, Required) Molar concentration.
    *   *Prohibition*: Free-text composition strings (e.g., "1.0 M KHCO3") are not permitted. Use the structured `name` + `concentration_M` fields.
*   **`pH`**: (Scalar) Acid-base scale.
    *   **`pH_basis`**: (Enum) `measured`, `nominal`, `buffered_assumed`.
    *   *Prohibition*: pH estimated from simulation post-processing is a **Descriptor**, not Context.
*   **`reference_electrode`**: (Object) Structured specification of the physical reference: `{type, filling_solution, offset_V_vs_SHE, offset_basis, model}`. See "The Potential Contract" below. The old free-text string form is deprecated and rejected.
*   **`potential_scale`**: (Enum) The thermodynamic scale of reported potentials (e.g., `RHE`, `SHE`).
*   **`potential_setpoint_V`**: (Scalar) The applied potential vs the declared scale.
    *   *Constraint*: Invalid without `potential_scale`.
    *   *Constraint*: When `potential_scale` names a physical electrode, the structured `reference_electrode` object is required. (`scale_is_converted` no longer exists — conversion status lives in `potential_vs_RHE`.)
    *   *Prohibition*: Open Circuit Potentials (OCP) are **Measured Responses** and belong in the Measurement Payload, not Context.
*   **`current_setpoint_mA_cm2`**: (Scalar) The applied current density.
*   **`scan_rate_mV_s`**: (Scalar, Optional) Potential sweep rate for voltammetry techniques (CV, LSV). Essential for interpreting kinetic vs capacitive contributions.
*   **`ir_compensation`**: (Object, Optional) iR compensation applied during measurement.
    *   **`method`**: (Enum) `none`, `automatic`, `manual`, `post_hoc`, `EIS_based`.
    *   **`percent`**: (Scalar) Percentage of iR compensation applied (e.g., 85).

### 3.4 `context.transport`
External mass transport conditions imposed on the sample.
*   **`flow_mode`**: (Enum) `stagnant`, `flow_cell`, `rotating_disk`.
*   **`rotation_speed_rpm`**: (Scalar).
    *   *Constraint*: Valid only if `flow_mode` is `rotating_disk`.
*   **`feed`**: (Object)
    *   **`phase`**: (Enum) `gas`, `liquid`.
    *   **`composition`**: (String) e.g., "CO2", "0.1M KHCO3".
    *   **`flow_rate`**: (Scalar) Value.
    *   **`flow_rate_unit`**: (String) e.g., "sccm", "mL/min".
    *   **`partial_pressures`**: (Map<String, Scalar>) Optional map of species to pressure (e.g., `{"CO2": 1.0}`).
    *   *Prohibition*: Do not include "conversion" or "outlet composition" (Measurement/Descriptors).

### 3.5 `context.simulation_assumptions`
For `in_silico` records, defines constraints in the Hamiltonian/Model that map to physical conditions.
*   **`solvation_model`**: (Enum) `none`, `implicit`, `explicit`.
    *   **`model_name`**: (String) e.g., "VASPsol", "Poisson-Boltzmann".
    *   **`dielectric_constant`**: (Scalar) Physical parameter epsilon.
*   **`applied_field`**: (Scalar) Magnitude of external field imposed in the calculation.
    *   *Constraint*: Vector specifications must be stored as **Assets** or detailed in `computation.method`.
*   **`thermostat`**: (Enum) e.g., "Nose-Hoover", "Andersen".
*   **`barostat`**: (Enum) e.g., "Parrinello-Rahman".
*   *Prohibition*: Numerical parameters like time steps, k-point meshes, energy cutoffs, or smearing widths belong in **Computation.method**, not Context.

## 4. Minimal Required for Semantic Completeness

Records that omit these fields are valid but downgrade the ability of agents to reason about them.

### 4.1 Operando
*   `context.electrochemistry.control_mode`
*   `context.electrochemistry.potential_setpoint_V` (or current)
*   `context.electrochemistry.potential_scale`
*   `context.electrochemistry.electrolyte`
*   `context.electrochemistry.pH` (if aqueous)

### 4.2 In Silico
*   `context.thermodynamics.temperature_K` (0 for static DFT)
*   `context.simulation_assumptions.solvation_model`

## 5. Prohibitions

To maintain semantic clarity, the Context block **must not contain**:

1.  **Hardware Details**: "Heater Model 3000" or "Beamline Slit Size" belongs in the **System** block or **Assets** metadata. Context records the *Temperature*, not the *Heater*.
2.  **Sample Preparation History**: "Calcined at 400C" is **Sample Provenance**, not Context. Context describes the state *during* the record's acquisition, not prior to it.
3.  **Measured Responses**: Use the **Measurement Payload** for dependent variables. Do not put the *measured* current in Context if it was the response to a voltage step; only the voltage *setpoint* belongs in Context.
4.  **Method Parameters**: DFT cutoffs, basis sets, or integration times belong in **Computation.method** or **Measurement.series**, not Context. Context describes the *physical system's state*, not the *probe's parameters*.

## 6. Design Principles

1.  **Agent-Centric**: Context fields are strictly scalar or categorical to support easy SQL-like filtering by agents (e.g., `WHERE context.electrochemistry.pH > 7`).
2.  **No Vectors**: Context **must not** contain vectors, arrays, or time-series data. Any dynamic condition is either a Measurement Payload (if observed) or an Asset (if complex protocol).
3.  **Minimalism**: Only include conditions that actively define the thermodynamic or physical state relative to the scientific claim. Irrelevant factors (e.g., room humidity for a vacuum chamber experiment) should be omitted.
4.  **Composability**: Sub-blocks can be mixed. A "heated electrochemical flow cell" record will contain `thermodynamics`, `electrochemistry`, and `transport` blocks simultaneously.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`context.electrochemistry.cell_type`** — The specific hardware rig body.
```
flow_cell, microfluidic_flow_cell, h_cell, beaker_cell, gde_cell, mea_cell, zero_gap_cell, coin_cell, three_electrode, scanning_droplet_cell
```

**`context.electrochemistry.control_mode`** — Method of electrochemical control.
```
potentiostatic, galvanostatic, potentiodynamic, open_circuit, mixed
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
measured_direct, derived_calibrated, reported_as_RHE, derived_nominal, in_silico_setpoint, not_convertible_no_pH, not_convertible_no_reference_offset, not_reported
```

**`context.electrochemistry.reaction`** — Target electrochemical reaction. urea_synthesis = co-electrosynthesis from CO2 + nitrate.
```
CO2RR, CORR, OER, HER, ORR, NRR, N2RR, AOR, FOR, water_splitting, surface_oxidation, stripping_voltammetry, None, NO3RR, urea_synthesis
```

**`context.electrochemistry.reference_electrode.type`** — Physical reference electrode chemistry.
```
Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4, RHE, SHE, pseudo_reference, other
```

**`context.environment`** — The surrounding condition.
```
operando, in_situ, ex_situ, in_silico
```

**`context.simulation_assumptions.solvation_model`** — [In Silico] Solvation handling.
```
none, implicit, explicit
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
