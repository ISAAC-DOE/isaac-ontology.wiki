# Descriptors Definition

## 1. Conceptual Framing

A **Descriptor** is a discrete scientific claim extracted from a record: interpreted knowledge—a property, a classification, or a derived parameter—decoupled from the raw data used to generate it.

Descriptors are distinct from metadata, which describes context (temperature, date); descriptors assert findings (band gap, reaction rate, phase identity).

**Rule**: If a quantity can be directly used in reasoning, comparison, or modeling without further processing, it belongs in a descriptor.

**Claim Grounding**: Every descriptor rests on something the record names. A value without such a ground must not be written.
*   **What it can rest on**: the record's **Measurement** (the usual case); its **Computation**, for a calculated value; the cited paper or database entry, for a value taken from there (`source: imported`); another record, for a difference (`relative_to`).
*   **Note**: Grounding does not require a pointer to raw data, only to an interpreted Measurement context.

Descriptors are the primary unit of belief used by autonomous agents. Descriptors **MUST NOT** duplicate raw vectors or payload data.

The same envelope applies regardless of domain: whether the claim is a catalytic `turnover_frequency`, an XRD `phase_fraction`, or an XAS `edge_position`, it is the same machinery. What was read from a spectrum of any material is as much a descriptor as a catalytic rate; the spectrum itself stays in `measurement.series`.

## 2. Descriptor Envelope

Every descriptor object carries a strict structural envelope. The descriptor object has `additionalProperties: false` — only the fields below are permitted; any other key is **rejected** by the validator.

**Required** (schema-enforced):

*   `name`: The quantity, and nothing else: a lowercase class, optionally followed by dot-qualifiers (`half_wave_potential`, `adsorption_energy.CO`, `layer_thickness.CuOx`). Never a reaction, a technique, a condition or a sample. See Section 8; the validator enforces it.
*   `kind`: Enumerated type classification (see Section 3).
*   `source`: How the value came into the record: `auto` (a program computed it from the data), `manual` (a person or an agent determined it from the data), `imported` (taken from a paper, a database or another file, also when read off a figure).
*   `value`: The asserted quantity. Allowed types are:
    *   **scalar numeric**
    *   **scalar string** (categorical)
    *   **boolean**
    *   **small fixed-length numeric vectors** (model parameters only)
    Never `null` (rejected) and never a nested object: a value inside an object is found by no query.
*   `uncertainty`: Quantitative confidence or error bounds, or the statement that the source gives none (see Section 4).

**Optional**:

*   `unit`: Physical unit, given with every number; `dimensionless` or `fraction` when it has none. For a canonical class the validator requires the canonical unit (Section 8).
*   `definition`: Operational definition of the quantity (not narrative).
*   `relative_to`: Reference state for `differential` descriptors (see Section 3).
*   `aggregates`: Which descriptors of the same block this one sums (see Section 2b).
*   `conventions`: What this number refers to, where its name and unit do not say it (see Section 2c).
*   `at`: The condition at which this value holds, with the unit in the key. Values are numbers, except `sweep_branch` (a term) and `cycle_number` (a whole number). Two kinds:
    *   **A coordinate inside a series**: `time_s`, `temperature_K`, `pressure_bar`, `feed_CO_partial_pressure_bar`, `CO_partial_pressure_bar`, `glyoxal_concentration_mM`. Example: `cell_voltage` at `time_s` = 3600.
    *   **A read-out point on a sweep**: `current_density_mA_cm2` (geometric area), `current_density_ECSA_mA_cm2` (per electrochemically active area), `potential_V_RHE`. Example: `overpotential` = 0.32 V with `at.current_density_mA_cm2` = 10 is "the overpotential needed to reach 10 mA/cm2"; `mass_activity` with `at.potential_V_RHE` = 0.9 is "the mass activity at 0.9 V_RHE". Read-out keys are allowed only when `context.electrochemistry.control_mode` is `potentiodynamic` (a sweep) or `mixed` (a protocol of holds and sweeps); a record held at one potential or one current states that operating point once, in context (`potential_setpoint_V` + `potential_vs_RHE`, or `current_setpoint_mA_cm2`). Read-out current densities follow the IUPAC sign convention (ADR-001): negative for cathodic reactions, so the HER overpotential at 10 mA/cm2 carries `current_density_mA_cm2` = -10. A current density the source prints without a sign is stored with the sign of its current (negative for a reduction), and the definition says the source printed a magnitude. A current density that locates a value is the reaction's current and follows the reaction's sign (`SIGN_CONVENTION`), while a `current_density` value is the current measured at its point and carries that sign, positive in the anodic region of a CV of a cathodic reaction.
    *   **The branch of a cyclic sweep**: `sweep_branch`, one of `anodic` (the positive-going sweep), `cathodic` (the negative-going sweep), `branch_mean` (read off the current-averaged curve, j_mean(E) = (j_anodic(E) + j_cathodic(E))/2) or `not_reported` (the source does not say). The mean cancels the double-layer charging current, which adds on one branch and subtracts on the other; it does not cancel a redox wave that differs between the branches. A potential at a current on `branch_mean` is where the averaged curve reaches that current, never the mean of two potentials read off the two branches. A capacitive or background subtraction is processing (`measurement.processing`), not a branch. On a Ni oxide the anodic branch at 3 mA/cm2 can read about 90 mV lower than the branch mean because of the Ni oxidation wave, while at 10 mA/cm2 the two agree. On a cyclic sweep, state the branch on every value read at a point and on every value of a class read off the curve (`descriptors.sweep_curve_classes`: a Tafel slope, an onset potential), and follow the source's convention when it states one (`SWEEP_BRANCH_UNSTATED`, warning). A linear sweep has one branch, its direction (`context.electrochemistry.initial_sweep_direction`), and no branch mean (`BRANCH_CONTRADICTS_SWEEP`). Like the other read-out keys, only on a sweep.
    *   **The cycle**: `cycle_number`, the cycle a value was read in, counted from 1 at the start of the protocol: a CV cycle, or a charge–discharge cycle. It is an index, at most `context.electrochemistry.n_cycles` (the number of cycles run, `CYCLE_NUMBER_EXCEEDS_CYCLES`), and a linear sweep has none (`CYCLES_ON_A_LINEAR_SWEEP`): durability cycles run before a sweep are the sample's history and go in `sample.material.notes`. Unlike the read-out keys it is allowed on any record, since cycling protocols are not all sweeps: a capacity retention after 200 charge–discharge cycles carries `cycle_number` 200.

**Not descriptor fields**: `generated_utc` and `generated_by` are **not** part of the descriptor object — they belong to the enclosing **Descriptor Output** (see Section 6).

**Constraint**: A descriptor without the `uncertainty` object is rejected.


## 2b. Component Sets, Aggregates and Completeness

Some descriptors are **shares of a whole**: a product distribution, a selectivity slate, a
phase or composition breakdown, branching ratios, isotope abundances. Their members sum to a
known total, usually 1. Nothing here applies to descriptors with no total to close against — an
adsorption energy, a band gap, a barrier, an MLIP force.

### `aggregates` (descriptor field)
(Array<String>) Names of other descriptors **in the same output block** that this descriptor
sums. Two consequences, both arithmetic:
*   The aggregate is excluded from any closure sum, so it is not counted alongside its own
    members.
*   Where the members are present, their sum should equal the aggregate. The validator checks
    it when the aggregate's own name belongs to a component family, such as
    `faradaic_efficiency.C2plus` (`AGGREGATE_DISAGREES_WITH_ITS_MEMBERS` beyond 0.02).

For common families the aggregation is already known from
`descriptors.aggregate_descriptors` in the [[Controlled-Vocabulary]]; a record's own
`aggregates` takes precedence, so a novel grouping needs no vocabulary change.

### `completeness` (output-block field)
Does the block report ALL the components, or only some?
*   **`quantified`**: (Enum) `all_components`, `major_components_only`, `partial`, `unknown`.
*   **`unquantified`**: (Array<String>) Components believed present but not measured. Naming
    them is what makes the gap re-usable.
*   **`expected_total`**: (Scalar) Defaults to 1.0 for fractions.
*   **`notes`**: (String).

Calibration to better than ~10% is difficult and minor species routinely go unquantified, so a
slate that does not close is **normal science**. The closure band is symmetric at ±10% and
nothing inside 0.90–1.10 is flagged. What a machine cannot do is tell an undeclared gap from a
measurement that failed to balance. A block that says `major_components_only` or `partial`, or
names what is missing in `unquantified`, is therefore not flagged. A sum above the total is
always flagged.

```json
"completeness": {"quantified": "major_components_only",
                 "unquantified": ["liquid products", "carbonate crossover"],
                 "expected_total": 1.0}
```

## 2c. What a Number Refers To

### `conventions` (descriptor field)

A dispersion of 40 % from chemisorption becomes 80 % when one CO is counted for two surface atoms. A mean particle size of a
broad distribution is clearly larger when it is weighted by surface. A turnover frequency per exposed atom and one per atom of the whole
catalyst differ by the dispersion. In each case the name and the unit are the same, so a reader compares two numbers that
mean different things. `conventions` says which choice stands behind the number, in a key that a query finds:

```json
{
  "name": "particle_size.Ru",
  "kind": "absolute",
  "source": "imported",
  "value": 3.2,
  "unit": "nm",
  "definition": "Number-average Ru particle diameter after reduction, 210 particles (Table 1).",
  "conventions": {"size_average": "number mean", "particles_counted": 210},
  "uncertainty": {"basis": "not_reported"}
}
```

**Rules**

1.  Which key belongs to which quantity and technique is the table `descriptors.conventions` with
    `descriptors.conventions_scope`, in the generated section below. A number without its key draws
    `CONVENTION_NOT_STATED`, and the message names the key.
2.  Write what the source did, in its words. No convention is preferred, and a value is never converted from one to another.
3.  When the whole source (text, methods, captions, supporting information) does not say it, write `not_reported`. It passes
    and stays visible. Never the usual choice in its place: "probably H:Pt = 1" is a guess that looks like a fact, and a source
    that prints only "mean size" does not say which mean. When a part of the source could not be read, say it:
    `not_reported: the supporting information was not read`. For your own data, ask whoever made the measurement.
4.  When the key has no meaning for the way the number was obtained, say so with the reason: `not_applicable: read off the
    XANES` for the S0^2 of a coordination number that no EXAFS fit gave.
5.  Further keys are welcome where they help a reader (`particles_counted`, `energy_window_eV`). Keys are lowercase with
    underscores, values a short text or a number.
6.  The energy reference of a spectrum is in [`measurement.energy_axis`](Measurement.md#34-measurementenergy_axis-spectra), and
    the condition a value was read at is in `at`. A value of kind `differential` needs no key: what it is relative to is in
    `relative_to`.


## 3. Descriptor Kinds

The `kind` field must be one of the following enumerated values:

### `absolute`
Intrinsic quantitative properties of the system — any domain. Covers spectroscopic, structural, and catalytic quantities alike.
*   **Value Type**: Numeric.
*   **Example**: `edge_position` (XAS), `band_gap`, `mass`, `turnover_frequency`.

### `differential`
Quantities defined relative to a specific reference state or record.
*   **Value Type**: Numeric.
*   **Goes with it**: `relative_to`. The schema accepts **either** a bare string label (e.g., `"pure_Cu"`, `"IrO2"`) **or** a structured object containing:
    *   `record_id`: ULID of the reference record.
    *   `reference_label`: Human-readable name of the reference state.
    *   `operation`: The comparison operation (e.g., `subtract`, `ratio`, `delta`).
*   **Constraint**: A `differential` claim names the reference state it is measured against; without it the number means nothing (the validator does not check this yet). For machine-traceable comparisons, prefer the structured object with an explicit `record_id` (ULID) over a bare label.

### `categorical`
Discrete classifications or labels assigned to the system.
*   **Value Type**: String (from controlled vocabulary).
*   **Vocabulary Rule**: Values must come from either a **Canonical ISAAC Vocabulary** or an **Explicitly Declared Namespaced Vocabulary**. If no canonical vocabulary exists, the descriptor name itself must be namespaced (e.g., `group_x.oxidation_state_proxy`).
*   **Example**: `oxidation_state_proxy`, `coordination_geometry`.

### `similarity`
Claims about distance, similarity, or nearest neighbors in a feature space.
*   **Value Type**: Numeric [0-1] or Distance metric.
*   **Encoding**: The descriptor object has `additionalProperties: false`, so there is **no** `reference_target`, `metric`, or `feature_space` slot. Encode the reference record in `relative_to.record_id` (a ULID), and state the metric (e.g., `cosine`, `euclidean`) and feature space in `definition`.
*   **Constraint**: A similarity claim must declare its metric semantics in `definition` (no simple numeric deltas). If a structured similarity envelope is needed, propose a schema extension first — do not emit ad-hoc keys, as the validator rejects them.

### `model`
Parameters derived from fitting physical or statistical models.
*   **Value Type**: Numeric or Vector.
*   **Encoding**: The descriptor object permits no `model_id` slot (`additionalProperties: false`). Identify the model in `definition`, and attach the fitting code or workflow as an asset (`content_role: processing_script` or `workflow_recipe`).
*   **Example**: `coordination_number_fit`, `diffusion_coefficient`.

### `theoretical_metric`
Key theoretical outcomes from computational studies.
*   **Value Type**: Numeric.
*   **Values** (authoritative list in the generated vocab appendix below):
    *   `adsorption_energy`
    *   `pourbaix_stability`
    *   `activation_barrier`
    *   `projected_density_of_states`
    *   `band_gap`
    *   `surface_energy`
    *   `d_band_center`
    *   `total_energy`
    *   `bond_length`
    *   `reaction_energy`

## 4. Uncertainty Model

As stated in the envelope (Section 2), the `uncertainty` object is mandatory. When the source gives no uncertainty, say so: `"uncertainty": {"basis": "not_reported"}`. The **only** permitted keys are `sigma`, `unit`, `confidence`, `basis`, `notes`, and `bounds`. Uncertainty represents confidence in the descriptor value, not raw measurement noise.

### Numeric
*   `sigma` (+ `unit`): Standard deviation (normal distribution assumption). Preferred form.
*   `bounds`: `[lower, upper]` interval (alternative to `sigma`).
*   `confidence`: How often the interval in `bounds` is meant to hold the true value (`0.95` for a 95% interval).

### Categorical
*   `confidence`: How probable the assigned label is, from 0 to 1.

### Provenance of the uncertainty
*   `basis`: Where the uncertainty came from: `reported` (the source gives it), `digitization_estimate` (reading a value off a figure), `propagated` (computed from the uncertainties of the inputs), `method` (the known error of the method), `assumed`, `exact` (a counted or defined number), `not_reported`. Do **not** encode "not reported" as `sigma: 0`: a zero says the value is exact.
*   `notes`: Optional free-text qualifier.

## 5. Provenance and Method

Who or what produced a value, how, and from which figure is stated once per output block, not on each descriptor (Section 6). Code, scripts and workflows are never embedded in a descriptor: attach them as assets, and name the one that processed the data in `measurement.processing.recipe_link`.

## 6. Descriptor Outputs

`descriptors.outputs[]` holds one block for each pass that generated values: one analysis run, one reading of a paper, one expert's review.

| Field of an output block | Meaning |
|---|---|
| `label` | (Required) A short name for the block, unique in the record: `steady_state_metrics`, `fig_3a_readings`. |
| `generated_utc` | (Required) When the values were generated, `2026-06-11T14:30:00Z`. For a value read in a paper, when it was read. Placeholders are rejected. |
| `generated_by` | (Required) `{agent, version, author, notes}`: the program, pipeline or person that generated the values, its version, who ran it, and anything else. Give at least `agent`. |
| `method` | How the values were obtained from the data, in words: `"Gas chromatography of the cathode outlet gas, mean of the last three injections"`. Descriptive, not executable. |
| `source_figure_refs` | (Array) For values read from a paper: the figures and tables they were read from, as the paper numbers them, `["Fig. 3a", "Table S2"]`. It says that the numbers come from a publication, so the record is `source_type: literature` (`LITERATURE_SOURCE_UNDECLARED`). |
| `source_figure_ref` | (String) The same for one figure. Prefer the list. |
| `note` | Anything a reader needs to use the values of this block. |
| `completeness` | Whether the block reports all the parts of a whole (Section 2b). |
| `descriptors` | (Required) The values, each with the envelope of Section 2. |

*   A descriptor name is unique within a block for each `at` (Section 8, rule 4).
*   **Correcting a value**: the owner sends a corrected record, which becomes its next version; the earlier version stays in the history ([Query-API](Query-API#correcting-a-record)).
*   **A second analysis of the same data** that gives other values, both worth keeping, is a second output block with its own `label`, `generated_by` and `method`.

## 7. Explicit Prohibitions

To maintain integrity and performance, Descriptors **must not contain**:
1.  **Raw Data**: No signals, images, or spectra.
2.  **Large Vectors**: No arrays exceeding ~32 elements. Use Payloads for data.
3.  **Embedded Binaries**: No encoded objects.
4.  **Free-Text Interpretations**: No unstructured paragraphs without a keyed value.
5.  **Hardware Details**: No motor positions or valve states (metadata, not descriptors).
6.  **Ungrounded Claims**: Encoding `edge_position = 8980 eV` without uncertainty or grounding is invalid.
7.  **Null Values**: A descriptor with `"value": null` is not a scientific claim, and the validator rejects it. If the work has not been done yet, wait for the result, or write the plan as an `intent` record.

**Note on intent records**: Records with `record_type = "intent"` may omit the `descriptors` block entirely, since no measurement or calculation has been performed. The schema enforces descriptors only for `record_type = "evidence"`.

**Note on `theoretical_metric` descriptors**: When comparing `theoretical_metric` descriptors (e.g., `activation_barrier`) across records, agents must verify that both records state the same `computation.output_quantity`, `corrections_applied` and `energy_reference`. A raw DFT barrier and a grand canonical free energy barrier are fundamentally different quantities and must not be compared without correction. See the Computation page, Section 7.4 for details.

## 8. Naming Policy

Descriptor names must follow a strict policy to ensure cross-record queryability. Product tokens and alias maps are rendered from `data/vocabulary.json` in the generated Controlled Vocabulary appendix below (Decision B: formula-style, e.g. `CH3COO` not `acetate`, `n_C3H7OH` not `C3H7OH`, `C1`/`C2plus` not `total_*`).
A name says **what quantity** is claimed. Every other fact about the value already has a structured home, and writing it into the name instead gives the same quantity a new name in every upload, so no query can find it. The rules below are enforced at upload; each rejection names the rule and the fix.

1.  **Class, then qualifiers.** The part before the first dot is the class and is lowercase (`DESCRIPTOR_CLASS_NOT_LOWERCASE`). Element, species, layer, phase, site or reflection labels are qualifiers after the dot and keep their natural case: `oxidation_state.Cu`, `adsorption_energy.CO`, `layer_thickness.CuOx`, `binding_energy.Cu_2p3_2`.
2.  **No reaction, technique or method in the name** (`PREFIX_IN_DESCRIPTOR_NAME`). The reaction is stated in context, the technique in `system.technique`, and experimental vs computational in `system.domain`. The forbidden leading tokens are listed in `descriptors.name_prefix_tokens` below.
3.  **No condition in the name** (`CONDITION_IN_DESCRIPTOR_NAME`). A current density, potential, temperature, time or "at" point goes in `at` (Section 2) or in context. A second condition is a second descriptor or a second record, never a longer name.
4.  **One name, one value per condition** (`DUPLICATE_DESCRIPTOR_NAME`): the same name twice in one output block needs a different `at` (the same quantity read at two conditions); the same name with the same `at` is a duplicate.
5.  **One class, one unit** (`CLASS_UNIT_MISMATCH`). Each canonical class has its unit, listed in `descriptors.class_units` below; a few accept more than one, because a conversion would need something the source may not give (`V_RHE`, `V_SHE`) or only changes the scale (`mV/h`, `uV/h`). Convert the value; never relabel the unit, and never create a new descriptor for another unit. Known unit respellings (`mV_per_dec`, `per_s`, `Å`) are rejected with the canonical spelling named.
6.  **Use the canonical class when one exists.** Deprecated spellings (`activation_energy`, `d_band_centre`, `tof`, ...) are rejected with the replacement named (`DESCRIPTOR_CLASS_ALIAS`, map `descriptors.class_aliases`). When no canonical class fits, write a short lowercase name of your own, say in `definition` what the quantity is, and propose the name if others will need it ([Controlled-Vocabulary](Controlled-Vocabulary#proposing-a-term)). A quantity specific to one facility or group may use an organization namespace, `<organization>.<topic>.<quantity>` (`lbnl.xps.elements_detected`); organization namespaces are not affected by rule 2.
7.  **No free text.** Names are structured keys, not sentences or claims (`ecsa_normalisation_holds_then_fails` is a sentence).

| Written as | Why it is rejected | Write instead |
|---|---|---|
| `oer_overpotential_at_10mA_cm2` in `mV` | reaction prefix, condition in name, wrong unit | `overpotential` = 0.32 `V`, `at.current_density_mA_cm2` = 10, reaction OER in context |
| `orr_half_wave_potential` | reaction prefix | `half_wave_potential` (`V_RHE`) |
| `mass_activity_0p9V` | condition in name | `mass_activity`, `at.potential_V_RHE` = 0.9 |
| `xanes.edge_position` | technique namespace | `edge_position` (`eV`); technique in `system.technique` |
| `dft_o2_adsorption_energy` | method prefix | `adsorption_energy.O2` (`eV`); `system.domain` = computational |
| `Cu_thickness` in `angstrom^-1` | uppercase class, inverse length on a length | `layer_thickness.Cu` (`angstrom`) |
| `tafel_slope` in `mV_per_dec` | unit respelling | `tafel_slope` in `mV/dec` |
| two `faradaic_efficiency.C2H4` in one block, same `at` | duplicate name | one value per condition: give the second its own `at`, or make it a second record |

> **Instrument-derived names in active use.** Names outside the canonical class tables below are valid when namespaced or instrument-derived (tier 3). Common ones an agent will meet: `lbnl.xps.elements_detected` (XPS elemental survey, the de-facto home until a canonical spectroscopy descriptor is adopted), `i_mean_final` / `ewe_mean_final` (from one high-throughput OER screen; the values are means over the whole recorded trace, which is 0.6 to 3.9 s long, so they include the initial transient and are not steady-state quantities; on a sweep, the potential and current where the scan ended describe the acquisition, not a result, see [Context](Context.md#sweeps-cv-lsv)), `binding_site.{species}` (DFT site occupancy), `reaction_energy.dE` (Catalysis-Hub imports). These are recognized, not deprecated; where a canonical class exists (e.g. spectroscopy `edge_position`, `oxidation_state`), prefer it so claims are cross-queryable.

### 8.1 Characterization (Spectroscopy / Scattering) Descriptor Names

For a plain ex-situ spectrum of **any** material — with no electrochemistry at all — the learned claims are first-class descriptors. Spectra themselves live in `measurement.series`; descriptors carry what was **learned** from them. Using the canonical keys below enables cross-record queries like "find all XRD records with `lattice_parameter` in a given range."

| Key | Description | Typical Unit |
|-----|-------------|--------------|
| `edge_position` | Absorption edge energy (XAS) | `eV` |
| `white_line_energy` | White-line peak energy (XAS) | `eV` |
| `white_line_intensity` | White-line peak intensity (XAS) | `dimensionless` |
| `inflection_point_energy` | Edge inflection energy (XAS) | `eV` |
| `edge_shift` | Edge shift vs a reference (`kind=differential`, with `relative_to`) | `eV` |
| `oxidation_state.{element}` | Inferred oxidation state of an element | `dimensionless` |
| `binding_energy.{level}` | Core-level binding energy (XPS) | `eV` |
| `spin_orbit_splitting.{level}` | Spin-orbit splitting of a level (XPS) | `eV` |
| `phase_fraction.{phase}` | Weight/mole fraction of a phase (XRD) | `fraction` |
| `lattice_parameter.{axis}` | Lattice constant (XRD, or a relaxed cell): `lattice_parameter.a`, `lattice_parameter.c`. With several phases the phase comes first: `lattice_parameter.anatase.a` | `angstrom` |
| `peak_position.{reflection}` | Diffraction peak position (XRD) | `degree` or `angstrom^-1` |
| `peak_intensity.{reflection}` | Diffraction peak intensity (XRD) | `dimensionless` |

### 8.2 Faradaic Efficiency Product Naming Convention

Faradaic efficiency descriptors **MUST** use the pattern `faradaic_efficiency.{PRODUCT}` where `{PRODUCT}` is a name from the controlled vocabulary below or, for a product it does not list, the molecular formula (`faradaic_efficiency.H2O2`). The canonical unit is `fraction` (0–1), not percent.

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
| `n_C3H7OH` | n-Propanol | C₃H₇OH |
| `CH3OH` | Methanol | CH₃OH |
| `NH3` | Ammonia | NH₃ |
| `urea` | Urea | CO(NH₂)₂ |
| ... | the other listed products are at the end of this page (`descriptors.faradaic_efficiency_products`) | |
| `C1` | Total C1 products | (sum) |
| `C2plus` | Total C2+ products | (sum) |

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

### 8.3 Electrochemical Performance Descriptor Names

For electrochemical performance records, descriptor names **SHOULD** use the canonical keys below. Using standard names enables cross-record queries like "find all records with onset_potential < 0.9 V" without name normalization.

**Signs.** Current densities carry the sign of the current: a reduction is negative. An overpotential, a Tafel slope, an exchange current density, an area and a turnover frequency are stored as positive magnitudes, whatever sign the source prints (`NEGATIVE_MAGNITUDE`, vocabulary `descriptors.magnitude_classes`); the reaction gives the direction.

| Key | Description | Canonical Unit |
|-----|-------------|----------------|
| `onset_potential` | Potential at which measurable current begins; the criterion (the current density or the method used) goes in `definition` | `V_RHE` |
| `half_wave_potential` | Potential at half the limiting current density | `V_RHE` |
| `limiting_current_density` | Plateau current in mass-transport limited region | `mA/cm2` |
| `current_density` | Total current density per geometric area at a point stated in `at`: `at.potential_V_RHE` on a sweep (with `at.sweep_branch` on a cyclic sweep), the coordinate it was read at in a hold (`at.time_s`) (`VALUE_POINT_UNSTATED` without one). The steady value of a hold is `steady_state_current_density`. It carries the sign measured at its point (IUPAC: anodic positive), so a CV of a cathodic reaction has positive values in its anodic region | `mA/cm2` |
| `electrode_potential` | The working-electrode potential at a point stated in `at`, the mirror of `current_density`: at `at.current_density_mA_cm2` on a sweep ("the potential needed to reach 10 mA/cm2", with `at.sweep_branch` on a cyclic sweep), at the coordinate it was read at in a hold (`VALUE_POINT_UNSTATED` without one). The steady value of a hold is `steady_state_potential`; a potential above the equilibrium potential is `overpotential` | `V_RHE`, `V_SHE`, `V_ref` |
| `steady_state_current_density` | The steady value of a hold: its mean over the hold or over its steady part, the definition saying which. A mean over a trace of a few seconds is dominated by the initial transient and is not a steady value | `mA/cm2` |
| `tafel_slope` | Slope of log(j) vs overpotential in kinetic region | `mV/dec` |
| `exchange_current_density` | Extrapolated current at zero overpotential | `mA/cm2` |
| `mass_activity` | Current normalized by catalyst mass | `A/mg` or `A/mg_Pt` |
| `specific_activity` | Current normalized by ECSA | `mA/cm2` |
| `ecsa` | Electrochemical surface area | `cm2` |
| `roughness_factor` | ECSA / geometric area | `dimensionless` |
| `electron_transfer_number` | Average electrons transferred per reaction | `dimensionless` |
| `overpotential` | Deviation from thermodynamic equilibrium potential | `V` |
| `cell_voltage` | Full cell potential difference (two-electrode device) | `V_cell` |
| `energy_efficiency` | Share of the electrical energy that ends up in the product: voltage efficiency times Faradaic efficiency | `fraction` |
| `turnover_frequency` | Catalytic cycles per active site per second | `1/s` |
| `stability_retention_percent` | Current retained after duration (specify in definition) | `percent` |
| `total_faradaic_efficiency` | Sum of all measured product FEs | `fraction` |
| `partial_current_density.{product}` | Product-specific current density (FE x total j) | `mA/cm2` |
| `production_rate.{product}` | Amount of a product made per time and geometric area | `umol/cm2/h` |
| `steady_state_potential` | The steady working-electrode potential of a galvanostatic hold | `V_RHE`, `V_SHE`, `V_ref` |
| `degradation_rate` | Change of the cell voltage per time at constant current | `uV/h`, `mV/h` |
| `operating_duration` | How long the device ran | `h` |

**Note**: Product-specific descriptors like `partial_current_density.C2H4` follow the same product key vocabulary as `faradaic_efficiency.{product}`. The list fixes the spelling of the products it names. Any other product is its molecular formula: `faradaic_efficiency.H2O2`, `partial_current_density.O2`, `production_rate.C3H8`. A `production_rate` is per area of the electrode; the CO2 made per gram of catalyst in CO oxidation or the water-gas shift is `mass_specific_rate.CO2`. An ion is written without its charge, as `HCOO` is, and the `definition` says which it is when the formula leaves room for doubt (`NO2` for nitrite).

### 8.5 Catalytic Performance Descriptor Names (any drive)

For thermal, photo-, homogeneous and electrocatalysis alike. Products are formula-style qualifiers (`selectivity.C3H6`, `selectivity.CH3OH`). Conditions such as temperature, pressure or time on stream go in `at` or in context.

| Key | Description | Canonical Unit |
|-----|-------------|----------------|
| `conversion` | Fraction of the limiting reactant converted | `fraction` |
| `selectivity.{product}` | Fraction of converted reactant going to one product | `fraction` |
| `yield` | Conversion times selectivity to the target product | `fraction` |
| `mass_specific_rate` | Reaction rate per mass of catalyst | `umol/g/h` |
| `turnover_frequency` | Turnovers per active site per second | `1/s` |
| `apparent_activation_energy` | Arrhenius activation energy from rate vs temperature | `kJ/mol` |
| `reaction_order` | Order in one reactant (the reactant is the qualifier, `reaction_order.H2`) | `dimensionless` |
| `light_off_temperature` | Temperature at a stated conversion, e.g. 50% (state it in the definition) | `K` |

### 8.4 Structure Descriptor Names (reflectometry, scattering, microscopy, sorption)

| Key | Description | Canonical Unit |
|-----|-------------|----------------|
| `layer_thickness.{layer}` | Thickness of a layer in a layered model (neutron or X-ray reflectometry) | `angstrom` |
| `scattering_length_density.{layer}` | Scattering length density of a layer | `1e-6 angstrom^-2` |
| `interface_roughness.{layer}` | Roughness of the interface on top of a layer | `angstrom` |
| `coordination_number.{pair}` | Coordination number from EXAFS (e.g. `coordination_number.Cu_O`) | `dimensionless` |
| `crystallite_size.{phase}` | Crystallite size (e.g. Scherrer analysis) | `nm` |
| `particle_size` | Particle size from microscopy | `nm` |
| `specific_surface_area` | BET specific surface area | `m2/g` |

## Canonical namespaces (2026-06-13)

*   **Theoretical metrics**: `adsorption_energy.{species}`, `activation_barrier.{path}`, `reaction_energy`, `total_energy`, `formation_energy`, `surface_energy`, `band_gap`, `work_function`, `d_band_center`, `pourbaix_stability`, `vibrational_frequency`. Deprecated spellings (`activation_energy`, `dE_ads`, `dft.total_energy`, `d_band_centre`, ...) are listed in `descriptors.class_aliases` and rejected with the replacement named. `reaction_energy.dE` (Catalysis-Hub imports) remains a recognized name.
*   **Spectroscopy claims**: `edge_position`, `white_line_energy`, `oxidation_state.{element}`, `binding_energy.{level}`, `phase_fraction.{phase}`, ... — see Controlled-Vocabulary. Spectra live in `measurement.series`; descriptors carry what was LEARNED.
*   **Faradaic efficiency (ADR-001)**: FE is a derived claim — single values are descriptors ONLY; FE-vs-time traces may exist in `measurement.series` solely as `role: derived_signal` with the steady-state value still present as a descriptor.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`descriptors.aggregate_descriptors`** — Descriptors that AGGREGATE other descriptors in the same output block, mapped to the members they aggregate. Two uses, both arithmetic: an aggregate is excluded from a closure sum so it is not double-counted alongside its own members, and where both the aggregate and its members are present their values must agree. Domain-specific content lives HERE, as data, not in validator code - other domains extend this map without touching Python. A record may also declare aggregation inline via the descriptor's own `aggregates` field, which takes precedence over this table.
| aggregate descriptor | members it sums |
|---|---|
| `faradaic_efficiency.C1` | `faradaic_efficiency.CH4`, `faradaic_efficiency.CO`, `faradaic_efficiency.HCOO`, `faradaic_efficiency.CH3OH` |
| `faradaic_efficiency.C2` | `faradaic_efficiency.C2H4`, `faradaic_efficiency.C2H5OH`, `faradaic_efficiency.CH3COO`, `faradaic_efficiency.CH3CHO`, `faradaic_efficiency.C2H6` |
| `faradaic_efficiency.C2_products_sum` | `faradaic_efficiency.C2H4`, `faradaic_efficiency.C2H5OH`, `faradaic_efficiency.CH3COO`, `faradaic_efficiency.CH3CHO`, `faradaic_efficiency.C2H6` |
| `faradaic_efficiency.C2plus` | `faradaic_efficiency.C2H4`, `faradaic_efficiency.C2H5OH`, `faradaic_efficiency.CH3COO`, `faradaic_efficiency.CH3CHO`, `faradaic_efficiency.C2H6`, `faradaic_efficiency.n_C3H7OH`, `faradaic_efficiency.i_C3H7OH`, `faradaic_efficiency.C3H6` |
| `faradaic_efficiency.C3plus` | `faradaic_efficiency.n_C3H7OH`, `faradaic_efficiency.i_C3H7OH`, `faradaic_efficiency.C3H6`, `faradaic_efficiency.C3H5OH` |
| `faradaic_efficiency.gas` |  |
| `faradaic_efficiency.liquid` |  |
| `faradaic_efficiency.total` |  |

**`descriptors.catalytic_performance`** — Canonical descriptor names for catalytic performance under any drive (thermal, photo-, electro-, homogeneous). selectivity.{product} and the product qualifiers use formula-style tokens (selectivity.C3H6, selectivity.CH3OH). Conditions (temperature, pressure, time on stream) go in `at` or context, never in the name.
```
conversion, selectivity, yield, mass_specific_rate, apparent_activation_energy, reaction_order, light_off_temperature
```

**`descriptors.class_aliases`** — Deprecated descriptor spellings and their canonical replacements. The validator rejects a descriptor whose full name or class is listed here (DESCRIPTOR_CLASS_ALIAS) and names the replacement.
| rejected alias | canonical |
|---|---|
| `Eads` | `adsorption_energy` |
| `activation_energy` | `activation_barrier` |
| `dE_ads` | `adsorption_energy` |
| `d_band_centre` | `d_band_center` |
| `dft.total_energy` | `total_energy` |
| `e_ads` | `adsorption_energy` |
| `exchange_current` | `exchange_current_density` |
| `tof` | `turnover_frequency` |

**`descriptors.class_units`** — The canonical unit of each canonical descriptor class (the part of the name before the first dot). A numeric value of a listed class must carry one of these units, or the validator rejects it with CLASS_UNIT_MISMATCH: convert the value, never relabel the unit. One class, one unit, so values from different records compare without conversion. mass_activity lists two because the normalizing mass is part of the unit (all catalyst vs Pt only).
| descriptor class | canonical unit |
|---|---|
| `activation_barrier` | `eV` |
| `adsorption_energy` | `eV` |
| `apparent_activation_energy` | `kJ/mol` |
| `band_gap` | `eV` |
| `binding_energy` | `eV` |
| `bond_length` | `angstrom` |
| `cell_voltage` | `V_cell` |
| `conversion` | `fraction` |
| `coordination_number` | `dimensionless` |
| `crystallite_size` | `nm` |
| `current_density` | `mA/cm2` |
| `d_band_center` | `eV` |
| `degradation_rate` | `mV/h`, `uV/h` |
| `ecsa` | `cm2` |
| `edge_position` | `eV` |
| `edge_shift` | `eV` |
| `electrode_potential` | `V_RHE`, `V_SHE`, `V_ref` |
| `electron_transfer_number` | `dimensionless` |
| `energy_efficiency` | `fraction` |
| `exchange_current_density` | `mA/cm2` |
| `faradaic_efficiency` | `fraction` |
| `formation_energy` | `eV` |
| `half_wave_potential` | `V_RHE` |
| `inflection_point_energy` | `eV` |
| `interface_roughness` | `angstrom` |
| `lattice_parameter` | `angstrom` |
| `layer_thickness` | `angstrom` |
| `light_off_temperature` | `K` |
| `limiting_current_density` | `mA/cm2` |
| `mass_activity` | `A/mg`, `A/mg_Pt` |
| `mass_specific_rate` | `umol/g/h` |
| `onset_potential` | `V_RHE` |
| `operating_duration` | `h` |
| `overpotential` | `V` |
| `oxidation_state` | `dimensionless` |
| `partial_current_density` | `mA/cm2` |
| `particle_size` | `nm` |
| `phase_fraction` | `fraction` |
| `production_rate` | `umol/cm2/h` |
| `reaction_energy` | `eV` |
| `reaction_order` | `dimensionless` |
| `roughness_factor` | `dimensionless` |
| `scattering_length_density` | `1e-6 angstrom^-2` |
| `selectivity` | `fraction` |
| `specific_activity` | `mA/cm2` |
| `specific_surface_area` | `m2/g` |
| `spin_orbit_splitting` | `eV` |
| `stability_retention_percent` | `percent` |
| `steady_state_current_density` | `mA/cm2` |
| `steady_state_potential` | `V_RHE`, `V_SHE`, `V_ref` |
| `surface_energy` | `J/m^2` |
| `tafel_slope` | `mV/dec` |
| `total_energy` | `eV` |
| `total_faradaic_efficiency` | `fraction` |
| `turnover_frequency` | `1/s` |
| `vibrational_frequency` | `cm-1` |
| `white_line_energy` | `eV` |
| `work_function` | `eV` |
| `yield` | `fraction` |

**`descriptors.component_families`** — Descriptor name PREFIXES whose dotted members are SHARES OF A WHOLE, so that the members present in one output block can be summed and compared against a known total. This is what lets the validator check closure arithmetically without knowing any chemistry: it sums what the record declares and compares it to the total the record declares. Add a prefix here when a family has that shares-of-a-whole property in your domain; the default whole is 1.0 and a block may override it via descriptors.outputs[].completeness.expected_total.
```
faradaic_efficiency, mole_fraction, mass_fraction, atomic_fraction, phase_fraction, selectivity, branching_ratio, isotope_abundance
```

**`descriptors.conventions`** — What a number must say about itself before it compares with one from another work: the key to write in the descriptor's conventions, for which quantity and technique, and why. A quantity is the descriptor's class or its end: particle_size covers ru_particle_size. The check is CONVENTION_NOT_STATED; 'not_reported' passes when the source does not say it, and 'not_applicable: ' with the reason when the key has no meaning for this number (a coordination number read off XANES has no S0^2). No convention is preferred. Other keys may be added where they help a reader (particles_counted, energy_window_eV). Extend the table through a vocabulary proposal.
| key | meaning |
|---|---|
| `adsorption_stoichiometry` | how many adsorbed molecules or atoms count as one surface atom or one site; for a size or an area also the particle shape or the atoms per area. The same uptake with CO:Pd 0.5 instead of 1 gives twice the dispersion. Example: H:Ru = 1; CO:Pd = 0.67, spheres; O:Cu = 0.5 (N2O); NH3:acid site = 1. |
| `area_method` | how the active area was measured, with the constant that turned a charge or a capacitance into an area. Example: hydrogen underpotential deposition on Pt, 210 uC/cm2; double-layer capacitance, 40 uF/cm2. |
| `excitation_wavelength_nm` | the laser. Intensity ratios depend on it: the D to G area ratio of a nanocrystalline graphite about doubles from 532 to 633 nm. Example: 532. |
| `extinction_coefficient` | the absorption coefficients or the calibration that turned band areas into amounts, and the probe molecule. Example: pyridine, 1.67 (Bronsted) and 2.22 (Lewis) cm/umol. |
| `intensity_basis` | whether the ratio is one of peak heights or of fitted areas. Example: heights; areas of a four-band fit. |
| `radiation` | the radiation or wavelength a diffraction angle belongs to, as the source gives it. Example: Cu K-alpha; 0.4137 angstrom. |
| `s0_squared` | the amplitude reduction factor of the EXAFS fit, and whether it was fixed. The fit fixes the product of coordination number and S0^2, so 0.8 in place of 1.0 raises the coordination number by 25 %. Example: 0.84, fixed from the fit of a Pt foil; fitted, value not given. |
| `sensitivity_factors` | the factors, cross sections or standards that turned peak areas into amounts. Example: Scofield cross sections; factors of the instrument software; scaled to MoS2 with S:Mo = 2.0. |
| `shift_reference` | the compound the shift is relative to and the value it was given. Example: 1H, tetramethylsilane at 0 ppm; 13C, adamantane at 38.5 ppm; 57Fe, alpha-Fe at room temperature at 0. |
| `site` | what one site is and how the sites were counted. A rate per atom of the whole metal is the rate per exposed atom times the dispersion. Example: exposed Ru atom, H2 chemisorption; every Pt atom of the catalyst, ICP; 1 mol of the complex. |
| `size_average` | which average the size is. For a broad distribution the surface-weighted mean lies clearly above the number mean. A source that prints only 'mean' or 'average' does not say which: not_reported. Example: number mean; surface-weighted (sum d^3 / sum d^2); volume-weighted; median; most frequent; one particle. |
| `size_method` | how the line width or the curve became a size: equation, line, shape factor, kind of width, instrument correction; for a scattering curve the model and its weighting. Example: Scherrer, (111) line, K 0.9, FWHM, instrument width removed; Rietveld; Guinier radius. |
| `transition_type` | the transition the optical gap was read for and how it was read. Example: indirect, Tauc plot; absorption onset. |

**`descriptors.conventions_scope`** — Where each key of descriptors.conventions is required: 'techniques: quantities', with 'any' for every measured record whatever its technique. Units in brackets limit a row to values in those units.
| key | required for |
|---|---|
| `adsorption_stoichiometry` | `chemisorption: dispersion, exposed_fraction, particle_size, metal_surface_area, exposed_area, site_density, site_concentration` |
| `area_method` | `any: electrochemically_active_surface_area, ecsa, ecsa_per_mass, roughness_factor`, `any: specific_activity, current_density_ecsa [mA/cm2]` |
| `excitation_wavelength_nm` | `Raman: id_ig_ratio, intensity_ratio` |
| `extinction_coefficient` | `FTIR: acid_site_concentration, acid_site_density` |
| `intensity_basis` | `Raman: id_ig_ratio, intensity_ratio` |
| `radiation` | `XRD, WAXS, SAXS, PDF, neutron_diffraction, SANS: peak_position [degree, deg]` |
| `s0_squared` | `XAS, HERFD-XAS: coordination_number` |
| `sensitivity_factors` | `XPS, Auger_electron_spectroscopy: surface_composition, atomic_stoichiometry, surface_atomic_fraction, atomic_ratio`, `XPS, Auger_electron_spectroscopy: content, atomic_fraction [at%]` |
| `shift_reference` | `NMR: chemical_shift`, `Mossbauer_spectroscopy: isomer_shift` |
| `site` | `any: turnover_frequency, turnover_number` |
| `size_average` | `TEM, SEM, STM, AFM: particle_size, particle_diameter, grain_size, crystallite_size` |
| `size_method` | `XRD, WAXS, SAXS, PDF, neutron_diffraction, SANS: crystallite_size, particle_size, particle_diameter, grain_size` |
| `transition_type` | `UV_Vis: band_gap` |

**`descriptors.current_density_classes`** — Which current-density class to use. All are per geometric electrode area unless named otherwise. current_density = the total current density at a point the descriptor states in `at`: at.potential_V_RHE on a sweep (with at.sweep_branch on a cyclic sweep), the coordinate it was read at in a hold (at.time_s) (VALUE_POINT_UNSTATED); its mirror for a potential is electrode_potential. steady_state_current_density = the steady value of a hold. partial_current_density.{product} = the part of the current that makes one product. limiting_current_density = the transport-limited plateau. exchange_current_density = the current density at equilibrium, from a fit, stored as a magnitude (descriptors.magnitude_classes). specific_activity = per electrochemically active surface area. mass_activity is a current per catalyst mass (A/mg), not a current density. Signs follow the IUPAC convention of ADR-001 (anodic positive, cathodic negative). steady_state_current_density and partial_current_density are reaction currents, checked against the reaction (SIGN_CONVENTION); current_density carries the sign measured at its point, which on a CV of a cathodic reaction is positive in its anodic region, so it is not checked against the reaction.
```
current_density, steady_state_current_density, partial_current_density, limiting_current_density, exchange_current_density, specific_activity, mass_activity
```

**`descriptors.electrochemical_performance`** — Canonical descriptor names for electrochemical performance metrics. Descriptor names SHOULD use these keys for cross-record queryability.
```
current_density, electrode_potential, steady_state_current_density, onset_potential, half_wave_potential, limiting_current_density, tafel_slope, exchange_current_density, mass_activity, specific_activity, ecsa, roughness_factor, electron_transfer_number, overpotential, cell_voltage, energy_efficiency, turnover_frequency, stability_retention_percent, total_faradaic_efficiency, partial_current_density, steady_state_potential, production_rate, work_function, degradation_rate, operating_duration
```

**`descriptors.faradaic_efficiency_products`** — Canonical product keys for {faradaic_efficiency|partial_current_density|production_rate}.{KEY} descriptors (Decision B, 2026-06-11: formula-style tokens). Single species use molecular formulas (CH3COO not acetate). Class tokens: C1 (all single-carbon), C1plus (all carbon products), C2plus, C3plus, C2plus_alcohols. Pragmatic-exception trivial names (no practical formula): urea, lactate. This list fixes the spelling of the products it names. Any other product is written as one molecular formula without brackets (production_rate.CO2, faradaic_efficiency.H2O2) and accepted with an information note (PRODUCT_NOT_IN_VOCABULARY). In front of it may stand an isomer letter (n_, i_, s_, t_ for the carbon chain, o_, m_, p_ for the ring), a position number (1_C4H8) or an isotope label (15NH3). A group of products that the list does not name is written by its carbon number and noted as a group: C3 (exactly three), C5plus (five or more), C2_C4 (two to four). Refused: an alias in descriptors.product_aliases, a word, two formulas joined together (H2_O2), and a formula that differs from a listed product or species only in its capitals (Co for CO). A bare metal, or the formula of the sample itself, draws PRODUCT_NAME_DOUBTFUL unless the definition says that it was deposited, dissolved or formed.
```
H2, CO, CH4, HCOO, C2H4, C2H6, CH3COO, C2H5OH, C3H7OH, CH3OH, C3H6, n_C3H7OH, i_C3H7OH, CH3CHO, C3H5OH, lactate, urea, NH3, CH3NH2, C1, C1plus, C2plus, C3plus, C2plus_alcohols
```

**`descriptors.magnitude_classes`** — Descriptor classes stored as a non-negative magnitude. Some are positive by definition (an area, a turnover rate, an exchange current density). For the others the literature uses both signs, and ISAAC stores the magnitude: the direction is carried by the reaction and by the sign of the current density at which the value is read (ADR-001). An HER overpotential of 38 mV at -10 mA/cm2 is overpotential = 0.038 V with at.current_density_mA_cm2 = -10; a cathodic Tafel slope of -120 mV/dec is tafel_slope = 120 mV/dec. A negative value draws NEGATIVE_MAGNITUDE.
```
overpotential, tafel_slope, ecsa, roughness_factor, turnover_frequency, exchange_current_density
```

**`descriptors.name_prefix_tokens`** — Reaction, technique and method tokens that must not begin a descriptor name (PREFIX_IN_DESCRIPTOR_NAME). The reaction is stated in context, the technique in system.technique and experimental vs computational in system.domain, so the name carries only the quantity: half_wave_potential, not orr_half_wave_potential; edge_position, not xanes.edge_position; adsorption_energy.O2, not dft_o2_adsorption_energy. Organization namespaces (lbnl.xps.elements_detected) are not affected.
```
co2rr, corr, oer, her, orr, nrr, n2rr, aor, no3rr, hor, uor, mor, eor, xas, xanes, exafs, herfd, herfd_xas, herfd_xanes, xes, rixs, xps, ups, xrf, xrd, saxs, waxs, pdf, sans, cv, lsv, eis, tem, sem, afm, stm, dft, aimd, kmc, mkm, mlip, gc, hplc, icp, icp_ms, icp_oes, nmr, ftir, raman, uv_vis, uvvis, epr, tga, bet, tpd, tpr, sers, dems, secm
```

**`descriptors.outputs.descriptors.at.sweep_branch`** — The branch of a cyclic sweep a read-out was taken on. anodic = the positive-going sweep; cathodic = the negative-going sweep; branch_mean = read off the current-averaged curve (the mean of the anodic and cathodic currents at each potential), which cancels the double-layer charging current, not a redox wave that differs between the sweeps; not_reported = the source does not say.
```
anodic, cathodic, branch_mean, not_reported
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
| `glycerol` | `C3H8O3` |
| `lactic_acid` | `lactate` |
| `n_propanol` | `n_C3H7OH` |
| `total_C1` | `C1` |
| `total_C2plus` | `C2plus` |

**`descriptors.product_word_formulas`** — The products listed by a word, with the molecular formulas that mean them. A product written as one of these formulas draws a note that names the listed word.
| listed product | molecular formula |
|---|---|
| `lactate` | `C3H5O3`, `C3H6O3` |
| `urea` | `CH4N2O` |

**`descriptors.spectroscopy`** — Canonical descriptor names for spectroscopy-derived knowledge claims (added 2026-06-12). XAS: edge_position, white_line_energy, white_line_intensity, inflection_point_energy, edge_shift (kind=differential with relative_to), oxidation_state.{element}. XPS: binding_energy.{level}, spin_orbit_splitting.{level}. XRD: phase_fraction.{phase}, lattice_parameter.{phase}, peak_position.{reflection}, peak_intensity.{reflection}. Spectra themselves live in measurement.series; descriptors carry what was LEARNED from them.
```
edge_position, white_line_energy, white_line_intensity, inflection_point_energy, edge_shift, oxidation_state, binding_energy, spin_orbit_splitting, phase_fraction, lattice_parameter, peak_position, peak_intensity
```

**`descriptors.structure`** — Canonical descriptor names for structural claims from scattering, reflectometry, microscopy and sorption. Layer, phase or element labels go after the dot (layer_thickness.CuOx, coordination_number.Cu_O).
```
layer_thickness, scattering_length_density, interface_roughness, coordination_number, crystallite_size, particle_size, specific_surface_area
```

**`descriptors.sweep_curve_classes`** — Classes whose value is read off a sweep's current-potential curve. On a cyclic sweep each states its branch in at.sweep_branch (SWEEP_BRANCH_UNSTATED), as does any descriptor with a read-out key. Classes that use both branches by definition (ecsa and double-layer capacitance from the charging current, roughness_factor) are not listed.
```
current_density, electrode_potential, onset_potential, half_wave_potential, overpotential, tafel_slope, exchange_current_density, limiting_current_density, mass_activity, specific_activity
```

**`descriptors.theoretical`**
```
adsorption_energy, activation_barrier, reaction_energy, total_energy, formation_energy, surface_energy, band_gap, pourbaix_stability, work_function, vibrational_frequency, d_band_center
```

**`descriptors.theoretical_metric`** — [In Silico] Key theoretical outcomes. Use dot-notation for specificity (e.g., adsorption_energy.CO, activation_barrier.OCCO_coupling, d_band_center.Cu_surface).
```
adsorption_energy, pourbaix_stability, activation_barrier, projected_density_of_states, band_gap, surface_energy, d_band_center, total_energy, bond_length, reaction_energy
```

**`descriptors.uncertainty_basis`** — How the uncertainty on a descriptor value was arrived at. Generic across every domain and every descriptor class. `not_reported` is the honest entry when the source gives no uncertainty, and it is what a value should carry INSTEAD of sigma: 0 - a zero sigma tells a machine the value is exact.
```
reported, digitization_estimate, assumed, propagated, method, exact, not_reported
```

<!-- END GENERATED:vocab -->
