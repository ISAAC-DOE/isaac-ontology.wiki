

> Truth order: `schema/isaac_record_v1.json` > `data/vocabulary.json` > this page. Generated sections are provably synced; hand prose is not.

# Controlled Vocabulary (ISAAC v1.05+)

This page explains the controlled vocabulary: how values are named, which units they take, and how a missing term is added. The terms themselves live in `data/vocabulary.json`, which the validator reads and `GET /portal/api/ontology` returns; every list at the end of a wiki page is printed from it. Descriptors are how ANY interpreted result — an XAS edge position, an XRD phase fraction, a DFT band gap, or an electrocatalytic Faradaic efficiency — gets a canonical, queryable name. The general descriptor model comes first; the faradaic_efficiency / partial_current_density product apparatus is the electrocatalysis specialization layered on top. See the Schema enforcement table below for what the validator does with names, units and `at:` keys.

## Descriptor naming pattern

```
{descriptor_class}[.{species_or_target}]
```

The class comes from the canonical list where that has the quantity, and is otherwise a short lowercase name of your own. The optional suffix names a species or target and is **required only for per-species reaction or spectroscopy descriptors** (e.g. `faradaic_efficiency.CO`, `binding_energy.Cu_2p3`, `oxidation_state.Cu`). Global metrics carry **no suffix** (e.g. `band_gap`, `cell_voltage`, `white_line_energy`, `work_function`). For the product classes (`faradaic_efficiency`, `partial_current_density`, `production_rate`) the suffix comes from the products list below or, for a product the list lacks, is its molecular formula. **Do not** put sample identity in the descriptor name — that goes in `sample.material.name`.

Operating conditions go in `context`. For electrochemistry, potential/current setpoints go in `context.electrochemistry`; for any record, temperature/pressure and other physical conditions go in `context` (or the descriptor's `at:` for an operating point within a series).

### The most used descriptor classes

The complete list, with the unit each class takes, is on the [Descriptors](Descriptors) page (`descriptors.class_units`).

| Class | Example name | Unit | Notes |
|---|---|---|---|
| `faradaic_efficiency` | `faradaic_efficiency.HCOO` | `fraction` (0-1) | Per product |
| `partial_current_density` | `partial_current_density.C2H4` | `mA/cm2` | Per product |
| `production_rate` | `production_rate.HCOO` | `umol/cm2/h` | Per product |
| `steady_state_current_density` | `steady_state_current_density` | `mA/cm2` | Total |
| `limiting_current_density` | `limiting_current_density` | `mA/cm2` | Mass-transport limited |
| `turnover_frequency` | `turnover_frequency` | `1/s` | Per active site |
| `total_faradaic_efficiency` | `total_faradaic_efficiency` | `fraction` | Sum check |
| `onset_potential` | `onset_potential` | `V_RHE` | |
| `half_wave_potential` | `half_wave_potential` | `V_RHE` | |
| `tafel_slope` | `tafel_slope.HCOO` | `mV/dec` | Optional per product |
| `overpotential` | `overpotential.HCOO` | `V` | At a defined j |
| `exchange_current_density` | `exchange_current_density` | `mA/cm2` | |
| `mass_activity` | `mass_activity.C2H4` | `A/mg`, `A/mg_Pt` | Per mass of catalyst, or per mass of platinum |
| `specific_activity` | `specific_activity.C2H4` | `mA/cm2` | Normalized to ECSA |
| `ecsa` | `ecsa` | `cm2` | Electrochemically active surface area |
| `roughness_factor` | `roughness_factor` | `dimensionless` | |
| `electron_transfer_number` | `electron_transfer_number.HCOO` | `dimensionless` | n |
| `stability_retention_percent` | `stability_retention_percent.C2H4` | `percent` | Only place percent is canonical |
| `cell_voltage` | `cell_voltage` | `V_cell` | Between the two electrodes of a full cell |
| `energy_efficiency` | `energy_efficiency.HCOO` | `fraction` | |
| `adsorption_energy` | `adsorption_energy.CO` | `eV` | DFT |
| `activation_barrier` | `activation_barrier.OCCO` | `eV` | DFT |
| `pourbaix_stability` | `pourbaix_stability.stable_phase` | none | The stable phase as a category, or an energy above the hull in `eV` (say in `definition` per what) |
| `band_gap` | `band_gap` | `eV` | |
| `surface_energy` | `surface_energy` | `J/m^2` | DFT |
| `white_line_energy` | `white_line_energy` | `eV` | XANES |
| `edge_shift` | `edge_shift` | `eV` | XANES, `differential`, with `relative_to` |
| `d_band_center` | `d_band_center` | `eV` | DFT |
| `work_function` | `work_function` | `eV` | DFT |
| `oxidation_state` | `oxidation_state.Cu` | `dimensionless` | From XANES/XPS, per element |

### Products enum (suffix after `.`)

The products enum applies only when a descriptor's suffix names a **reaction product or species** (per-species CO2RR/CORR/NRR descriptors). Other classes take no product suffix (`band_gap`, `white_line_energy`), or an element, level or phase (`oxidation_state.Cu`; see the spectroscopy table below).

**Canonical tokens are formula-style** (Decision B, 2026-06-11). Single species use molecular formulas; class tokens cover category-level measurements; two trivial names are pragmatic exceptions where no practical formula exists.

**Single species:** `H2`, `CO`, `CH4`, `C2H4`, `C2H6`, `C3H6`, `HCOO`, `CH3COO`, `C2H5OH`, `CH3OH`, `n_C3H7OH`, `i_C3H7OH`, `CH3CHO`, `C3H5OH`, `NH3`, `CH3NH2`

**Any other product** is its molecular formula (`CO2`, `H2O`, `O2`, `H2O2`, `Cl2`, `C3H8`), accepted with an information note. The list above fixes one spelling where a product has several; it is not the set of products that exist.
- One formula, no brackets: `C6H6O2`. Two products are two descriptors.
- In front only an isomer letter (`n_C4H9OH`; `i_`, `s_`, `t_` for the chain, `o_`, `m_`, `p_` for the ring), a position (`1_C4H8`) or an isotope label (`15NH3`). A 2 or a 3 is a label only before H: `2H2` is deuterium, `2CH4` is refused.
- A noble gas is no product: a carrier gas or an internal standard has no efficiency and no rate.
- A group the list lacks is written by its carbon number and noted as a group: `C3` (exactly three), `C5plus` (five or more), `C2_C4` (two to four). The definition says which products it counts. One output block holds one value per group: the olefins and the paraffins of `C2_C4` cannot stand side by side yet, so give the products one by one or request the group's name.
- A bare metal or the sample's own formula (`faradaic_efficiency.Cu` on copper) draws `PRODUCT_NAME_DOUBTFUL`, unless the definition says that it was deposited, dissolved or formed.
- `turnover_frequency.{product}` uses the same names. How the sites were counted goes in the definition.

**Class tokens (sum-level measurements only):**
- `C1` — all single-carbon products
- `C1plus` — all carbon-containing products (i.e., total CO2RR/CORR-attributed current, excludes H2)
- `C2plus` — all products with two or more carbons
- `C3plus` — all products with three or more carbons
- `C2plus_alcohols` — C2+ alcohols subset

**Pragmatic exceptions (trivial names):** `urea`, `lactate`. No other word is a product name: glycerol is `C3H8O3`.

**Deprecated aliases — REJECTED by the validator** (the error message names the replacement):

| Deprecated | Canonical |
|---|---|
| `HCOOH` | `HCOO` |
| `acetate`, `CH3COOH` | `CH3COO` |
| `n_propanol`, `1_propanol`, `C3H7OH` | `n_C3H7OH` |
| `allyl_alcohol` | `C3H5OH` |
| `glycerol` | `C3H8O3` |
| `acetaldehyde` | `CH3CHO` |
| `lactic_acid` | `lactate` |
| `total_C1` | `C1` |
| `total_C2plus` | `C2plus` |
| `C2plus_alcohol` | `C2plus_alcohols` |

**DFT intermediates** (free-form, NOT a closed enum — common examples): `CO`, `OH`, `O`, `OOH`, `H`, `H2O`, `OCCO`, `CHO`, `COH`, `CHOH`, `CH2O`, etc.

## Unit grammar (Decision A, 2026-06-11)

**Slash-form is canonical**: `mA/cm2`, `V_RHE`, `umol/cm2/h`, `mmol/s/cm2`, `mol/L`, `eV`, `fraction`, `percent`, `dimensionless`, `arb`, `angstrom^-1`. Every canonical unit is listed in the generated appendix at the end of this page (sections `units.electrochemistry`, `units.spectroscopy`, `units.general`, the deprecated spellings in `units.aliases`, and `units.definitions`, which says what a code- or project-specific unit means, for example `ocean_intensity_au` and `e`). `data/vocabulary.json` and `GET /portal/api/ontology` are the machine-readable source. A unit not in these lists is accepted, with a note when it is the unit of a descriptor; propose it so the next reader knows what it means.

**Deprecated spellings — REJECTED by the validator:**

| Deprecated | Canonical |
|---|---|
| `mA_cm-2`, `mA_cm2`, `mA cm-2` | `mA/cm2` |
| `V_vs_RHE` | `V_RHE` |
| `V_vs_SHE` | `V_SHE` |
| `umol_cm-2_h-1`, `umol_h-1_cm-2` | `umol/cm2/h` |
| `mmol_s-1_cm-2` | `mmol/s/cm2` |
| `mol_L-1` | `mol/L` |
| `%` | `percent` |
| `Å⁻¹` (non-ASCII) | `angstrom^-1` |
| `unitless`, `none` | `dimensionless` |
| `arbitrary_units` | `arb` |

`percent` remains canonical only for quantities defined in percent (e.g. `stability_retention_percent`); FE values are fractions (0–1), as encoded in the class table and the error-tier rule below.


## `at:` sub-field controlled vocabulary

The `at:` sub-field says where in the record's own data a value holds: at which time, temperature or cycle of a series, or at which point of a sweep it was read. Never which catalyst.

### Allowed `at:` keys

| Key | Type | Example | Notes |
|---|---|---|---|
| `temperature_K` | number | `298.15` | E.g. the operating point in a variable-temperature XRD/XAS series, or if different from context.temperature_K |
| `time_s` | number | `3600` | Within a stability or time-resolved series |
| `pressure_bar` | number | `1.0` | |
| `feed_CO_partial_pressure_bar` | number | `0.1` | For CORR mixing studies (electrochemistry-specific) |
| `CO_partial_pressure_bar` | number | `0.1` | CO partial pressure at the measurement point |
| `glyoxal_concentration_mM` | number | `5.0` | For glyoxal (C2 oxygenate) reduction studies |
| `current_density_mA_cm2` | number | `-10` | Read-out point on a sweep (geometric area), e.g. the overpotential needed to reach 10 mA/cm2; negative for cathodic reactions. Sweep records only |
| `current_density_ECSA_mA_cm2` | number | `0.5` | As above, per electrochemically active area. Sweep records only |
| `potential_V_RHE` | number | `0.9` | Read-out potential on a sweep, e.g. the mass activity at 0.9 V_RHE. Sweep records only |
| `sweep_branch` | term | `anodic` | The branch of a cyclic sweep a value was read on: `anodic`, `cathodic`, `branch_mean`, `not_reported`. Sweep records only |
| `cycle_number` | integer | `3` | The cycle a value was read in, counted from 1 |

> This list is schema-enforced (`descriptors…at` is `additionalProperties:false`). These eleven keys are the complete allowed set. The four read-out keys (the two current densities, the potential and the branch) are accepted only when `context.electrochemistry.control_mode` is `potentiodynamic` or `mixed` (`AT_READOUT_WITHOUT_SWEEP`).

### Forbidden `at:` keys (validator error)

- `catalyst`, `sample`, `material`, `electrode` — these are sample identity. Different sample = different record.
- The operating point of a record held at ONE potential or ONE current: it belongs in `context.electrochemistry.potential_setpoint_V` (+ `potential_vs_RHE`) or `current_setpoint_mA_cm2`. Different condition = different record. (A value READ OFF a sweep at a potential or current density is different: use the read-out keys above.)
- `electrolyte`, `pH`, `concentration_M` — these are cell context. Different context = different record. Put in `context.electrochemistry`.

## Schema enforcement

What the validator does, rule by rule. The authoritative, generated list of every code with its tier and scope is on the Constraint-Matrix and Validation-Rules pages.

| Rule | Tier |
|---|---|
| Descriptor class (before the first dot) is lowercase | **error** (`DESCRIPTOR_CLASS_NOT_LOWERCASE`) |
| Descriptor name begins with a reaction, technique or method token | **error** (`PREFIX_IN_DESCRIPTOR_NAME`) |
| Descriptor name contains a condition (current density, potential, temperature, time, `_at_`) | **error** (`CONDITION_IN_DESCRIPTOR_NAME`) |
| Same descriptor name twice in one output block with the same `at` | **error** (`DUPLICATE_DESCRIPTOR_NAME`) |
| Deprecated class spelling (`descriptors.class_aliases`) | **error**, replacement named (`DESCRIPTOR_CLASS_ALIAS`) |
| Canonical class reported in a unit other than its canonical unit (`descriptors.class_units`) | **error** (`CLASS_UNIT_MISMATCH`) |
| Descriptor class outside the canonical lists | accepted; propose it if others will need it |
| Uncertainty basis outside its list, or an empty `uncertainty` object | accepted today; write `{"basis": "not_reported"}` when the source gives none |
| Product suffix of `faradaic_efficiency.*`, `partial_current_density.*`, `production_rate.*` is in the products list, or is a molecular formula | **error** for an alias (the canonical token is named), a word that is no formula, or a formula that differs from a listed name only in its capitals (`Co`); **info** `PRODUCT_NOT_IN_VOCABULARY` for a formula the list does not name (`CO2`, `H2O2`) |
| `faradaic_efficiency.*` or `total_faradaic_efficiency` value in **[0, 1.5]** (FE is a fraction; >1.5 reads as percent-encoded) | **error** |
| `at:` key outside the eleven allowed keys | **error** (schema) |
| `at:` read-out key on a record that is not a sweep | **error** (`AT_READOUT_WITHOUT_SWEEP`) |
| Unit is a known deprecated spelling (`units.aliases`) | **error**, canonical spelling named |
| Unit is neither canonical nor a known alias | info (`UNIT_NOT_IN_VOCABULARY`) |
| Potentiostatic record has `potential_setpoint_V`; galvanostatic record has `current_setpoint_mA_cm2` | **error** (schema) |
| Performance record states no `context.reaction` | **error** (`MISSING_REACTION`) |
| `context.reaction.name`, `drive`, `catalysis` outside their lists | **error** (vocabulary) |
| Measured electrochemical reaction without an electrochemistry block, or the reverse | **error** (`REACTION_DRIVE_INCONSISTENT`) |
| Deprecated `context.electrochemistry.reaction` disagrees with `context.reaction.name` | **error** (`REACTION_MISMATCH`) |
| Curator-written text contains a hypothesis label, a verdict, benchmark machinery or a case identifier | **error** (`REASONING_IN_RECORD`) |
| A tag names a use (benchmark case or item, hypothesis) rather than the data | **error** (`TAG_ENCODES_USE`) |
| Experimental potential whose definition says it was stated for a model or a calculation | **error** (`POTENTIAL_FROM_OTHER_CONTEXT`) |
| Galvanostatic performance record says nothing about its potential | **error** (`GALVANOSTATIC_NO_POTENTIAL`) |
| Electrochemical performance record names no `cell_type` | **error** (`CELL_TYPE_MISSING`) |
| `gde_cell`, `mea_cell` or `zero_gap_cell` without a stream in `context.transport.streams` (or an earlier `feed`) | **error** (`FEED_UNDECLARED`) |
| `mea_cell` or `zero_gap_cell` without the membrane or the active area | **error** (`FULL_CELL_DESCRIPTION_INCOMPLETE`) |
| Half-cell potential on an `mea_cell` or `zero_gap_cell` without a reference electrode | **error** (`HALF_CELL_POTENTIAL_IN_FULL_CELL`) |
| `cell_type: three_electrode` | warning (`DEPRECATED_CELL_TYPE`) |
| Evidence record without `system.domain` | **error** (`SYSTEM_DOMAIN_MISSING`) |
| Fields that say calculation and fields that say measurement disagree | **error** (`DOMAIN_INCONSISTENT`) |
| Calculation without `computation.method.family` | **error** (`COMPUTATION_METHOD_MISSING`) |
| DFT-type method without `functional_name` (`"not_reported"` accepted) | **error** (`COMPUTATION_METHOD_INCOMPLETE`) |
| Evidence record without `attribution.produced_by` (a group, or a real organization) | **error** (`PRODUCED_BY_MISSING`) |
| Literature record without a citation asset whose relation is `source` | **error** (`LITERATURE_CITATION_MISSING`) |
| Numbers taken from a publication on a record that is not `literature` | **error** (`LITERATURE_SOURCE_UNDECLARED`) |
| A publication mentioned (a DOI) without an asset citation stating its `relation` | **error** (`CITATION_RELATION_UNDECLARED`) |
| Database record without `database_entry {database, entry_id}` | **error** (`DATABASE_ENTRY_MISSING`) |
| Code of a calculation outside `computation.method.code` | **error** (`CODE_OUTSIDE_METHOD`) |

## Names for spectroscopy and diffraction

The curve itself lives in `measurement.series`. What was read from it is a descriptor:

| Technique | Canonical descriptors |
|---|---|
| XAS | `edge_position`, `white_line_energy`, `white_line_intensity`, `inflection_point_energy`, `edge_shift` (`differential`, with `relative_to`), `oxidation_state.{element}`, `coordination_number.{pair}`, `bond_length.{pair}` |
| XPS | `binding_energy.{level}`, `spin_orbit_splitting.{level}` |
| XRD | `phase_fraction.{phase}`, `lattice_parameter.{axis}`, `peak_position.{reflection}`, `peak_intensity.{reflection}` |

## Terms that are easily confused

*   **A reactor test is not gas chromatography.** `catalytic_reactor_test` is the technique of an activity measurement in a reactor; the chromatograph is how its products were counted. In the same way battery cycling is `galvanostatic_cycling`, not `chronopotentiometry`. DEMS and OLEMS are `mass_spectrometry`.
*   **A cell the source does not describe** is `cell_type: not_reported`, never a guess and never `three_electrode`, which names wiring.
*   **Urea made from CO2 and nitrate** is `urea_synthesis`, not `CO2RR`, so that a search for CO2 reduction does not return it.
*   **A fit is processing.** `exafs_fitting`, `linear_combination_fitting`, `peak_fitting` and `equivalent_circuit_fitting` are steps in `measurement.processing`. A measurement that declares `computation.method` draws the warning `COMPUTATION_ON_MEASUREMENT`; a computed result of its own is a separate calculation record.
*   **The code of a calculation** is free text in `computation.method.code` (any code is accepted), and that is its only home.

## Proposing a term

Descriptor names, units and the keys of `system.configuration` are open: when the vocabulary has no entry, write the source's own term. The validator accepts it, and for the unit of a descriptor it adds a note. Most other controlled fields take one term from a fixed list and reject any other; a few (the species of a supply, the driven variable of a modulation, the detection mode of a spectrum, the basis of an uncertainty) accept another term without a word, so check those yourself. `GET /portal/api/ontology` returns every list. Never write a nearby term. When an optional field has no right term, leave it out and name the gap in the notes. When a required field has none, the record waits for the term: propose it with `POST /portal/api/vocabulary/proposals` and a JSON body `{section, category, term, description}` (the description says what the term means and where it is used), or in the portal's Ontology Editor. An admin reviews it; `GET /portal/api/vocabulary/proposals` shows your proposals and their decisions. Store the record once the term is added. Report each waiting result with the records you deliver: its value, the field and the term it waits for. Never drop it silently. Every error for an unknown term says the same.

## Vocabulary expansion (2026-09-27)

**Techniques** gain `catalytic_reactor_test`, `galvanostatic_cycling`, `SECM`, `atom_probe_tomography`, `EPR`, `TGA`, `chemisorption` and `physisorption`. Curators of literature records could not name these measurements and filed them under wrong techniques (a reactor test under `GC`, battery cycling under `chronopotentiometry`). DEMS and OLEMS stay under `mass_spectrometry`.

**Cell type** gains `not_reported`, the value for a source that does not state its cell.

**Processing steps** gain `exafs_fitting`, `linear_combination_fitting`, `peak_fitting` and `equivalent_circuit_fitting`, the home for a method that analysed a measurement. A record whose fields say measurement and which declares `computation.method` draws the warning `COMPUTATION_ON_MEASUREMENT`: a fit belongs in `measurement.processing`, and a computed result of its own is a separate calculation record. (For one day, 2026-09-27, a declared method counted as a calculation signal and blocked such records; it was reverted because an experimental record may legitimately carry the method that analysed it.)

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`units.aliases`** — DEPRECATED unit spellings and their canonical replacements (Decision A, 2026-06-11: slash-form grammar). The validator REJECTS these aliases on new submissions with a message pointing to the canonical form. All 1,580 existing records were migrated 2026-06-11.
| rejected alias | canonical |
|---|---|
| `%` | `percent` |
| `1e-6 angstrom^-1⁻²` | `1e-6 angstrom^-2` |
| `1e-6 Å⁻²` | `1e-6 angstrom^-2` |
| `V_vs_RHE` | `V_RHE` |
| `V_vs_SHE` | `V_SHE` |
| `angstrom^-1⁻¹` | `angstrom^-1` |
| `arbitrary_units` | `arb` |
| `mA cm-2` | `mA/cm2` |
| `mA_cm-2` | `mA/cm2` |
| `mA_cm2` | `mA/cm2` |
| `mA_per_cm2` | `mA/cm2` |
| `mV dec-1` | `mV/dec` |
| `mV/decade` | `mV/dec` |
| `mV_per_dec` | `mV/dec` |
| `mmol_s-1_cm-2` | `mmol/s/cm2` |
| `mol_L-1` | `mol/L` |
| `none` | `dimensionless` |
| `per_s` | `1/s` |
| `per_site_per_s` | `1/s` |
| `s-1` | `1/s` |
| `umol_cm-2_h-1` | `umol/cm2/h` |
| `umol_h-1_cm-2` | `umol/cm2/h` |
| `unitless` | `dimensionless` |
| `Å` | `angstrom` |
| `Å⁻¹` | `angstrom^-1` |

**`units.definitions`** — What a unit means when its name alone does not say it: project- or code-specific units, and units whose meaning depends on what is counted. Every unit listed here is also in a units.* list above and is accepted by the validator.
| unit | meaning |
|---|---|
| `e` | Elementary charge, used to count electrons: an orbital occupation (e.g. the Hubbard-projector d occupation Tr[ns]) or a net atomic charge (e.g. Bader). The descriptor's definition says which. |
| `ocean_intensity_au` | OCEAN intensity in atomic units: the site- and polarization-averaged absspct (column 3, S = Im[-kpref/(E-H)], E in Hartree) multiplied by the cell volume in Bohr^3. A per-absorber normalization, comparable within a series of similar cells (to about 20-30% across very different cell sizes). Not an absorption coefficient or a cross-section. |

**`units.electrochemistry`** — Canonical unit strings for electrochemistry. Use these exact strings in measurement.series and descriptors to ensure cross-record consistency.
```
mA/cm2, A/cm2, A/mg, A/mg_Pt, mA/mg, V, V_RHE, V_SHE, mV/dec, mV, fraction, percent, Hz, ohm, ohm_cm2, mF/cm2, cm2, rpm, s, min, h, mol/s, mol/s/cm2, 1/s, sccm, mL/min, umol/cm2/h, mmol/s/cm2, mol/L, uM, mM, bar, ppm, V_ref, V_cell, mV/h, uV/h
```

**`units.general`** — Canonical general-purpose unit strings.
```
dimensionless, count, counts, ratio, arb, angstrom^-1, angstrom^2, angstrom^3, g/mol, ML, mu_B, eV/angstrom, J/m^2, m2/g, umol/g/h, kJ/mol, K, e
```

**`units.spectroscopy`** — Canonical unit strings for spectroscopy measurements.
```
eV, keV, nm, cm-1, angstrom, arb, mu_normalized, counts, counts/s, 1e-6 angstrom^-2, degree, ocean_intensity_au
```

<!-- END GENERATED:vocab -->
