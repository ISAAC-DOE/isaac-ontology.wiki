

> Truth order: `schema/isaac_record_v1.json` > `data/vocabulary.json` > this page. Generated sections are provably synced; hand prose is not.

# Controlled Vocabulary (ISAAC v1.05+)

This document is the source of truth for descriptor naming conventions. Descriptors are how ANY interpreted result — an XAS edge position, an XRD phase fraction, a DFT band gap, or an electrocatalytic Faradaic efficiency — gets a canonical, queryable name. The general descriptor model comes first; the faradaic_efficiency / partial_current_density product apparatus is the electrocatalysis specialization layered on top. The validator checks descriptor names, units, and `at:` sub-field keys against the tables below (see the Schema enforcement table for the exact tier of each rule).

## Descriptor naming pattern

```
{descriptor_class}[.{species_or_target}]
```

The class is a controlled enum. The optional suffix names a species or target and is **required only for per-species reaction or spectroscopy descriptors** (e.g. `faradaic_efficiency.CO`, `binding_energy.Cu_2p3`, `oxidation_state.Cu`). Global metrics carry **no suffix** (e.g. `band_gap`, `cell_voltage`, `white_line_energy`, `work_function`). When a suffix is used, the species comes from the products enum. **Do not** put sample identity in the descriptor name — that goes in `sample.material.name`.

Operating conditions go in `context`. For electrochemistry, potential/current setpoints go in `context.electrochemistry`; for any record, temperature/pressure and other physical conditions go in `context` (or the descriptor's `at:` for an operating point within a series).

### Descriptor classes (enum)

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
| `mass_activity` | `mass_activity.C2H4` | `mA/mg` | |
| `specific_activity` | `specific_activity.C2H4` | `mA/cm2` | Normalized to ECSA |
| `ecsa` | `ecsa` | `cm2` | Electrochemically active surface area |
| `roughness_factor` | `roughness_factor` | `dimensionless` | |
| `electron_transfer_number` | `electron_transfer_number.HCOO` | `dimensionless` | n |
| `stability_retention_percent` | `stability_retention_percent.C2H4` | `percent` | Only place percent is canonical |
| `cell_voltage` | `cell_voltage` | `V` | Full cell |
| `energy_efficiency` | `energy_efficiency.HCOO` | `fraction` | |
| `adsorption_energy` | `adsorption_energy.CO` | `eV` | DFT |
| `activation_barrier` | `activation_barrier.OCCO` | `eV` | DFT |
| `pourbaix_stability` | `pourbaix_stability` | `eV` | DFT (per-atom convention noted in record) |
| `band_gap` | `band_gap` | `eV` | |
| `surface_energy` | `surface_energy` | `J/m^2` | DFT |
| `white_line_energy` | `white_line_energy` | `eV` | XANES |
| `edge_shift` | `edge_shift` | `eV` | XANES relative to reference |
| `d_band_center` | `d_band_center` | `eV` | DFT |
| `work_function` | `work_function` | `eV` | DFT |
| `oxidation_state` | `oxidation_state` | `dimensionless` | From XANES/XPS |

### Products enum (suffix after `.`)

The products enum applies only when a descriptor's suffix names a **reaction product or species** (per-species CO2RR/CORR/NRR descriptors). A general record — `band_gap`, `white_line_energy`, `oxidation_state`, `phase_fraction` of an arbitrary material — takes no product suffix at all (or, for spectroscopy, an element/level/phase suffix; see the spectroscopy table below).

**Canonical tokens are formula-style** (Decision B, 2026-06-11). Single species use molecular formulas; class tokens cover category-level measurements; two trivial names are pragmatic exceptions where no practical formula exists.

**Single species:** `H2`, `CO`, `CH4`, `C2H4`, `C2H6`, `C3H6`, `HCOO`, `CH3COO`, `C2H5OH`, `CH3OH`, `n_C3H7OH`, `i_C3H7OH`, `CH3CHO`, `C3H5OH`, `NH3`, `CH3NH2`

**Class tokens (sum-level measurements only):**
- `C1` — all single-carbon products
- `C1plus` — all carbon-containing products (i.e., total CO2RR/CORR-attributed current, excludes H2)
- `C2plus` — all products with two or more carbons
- `C3plus` — all products with three or more carbons
- `C2plus_alcohols` — C2+ alcohols subset

**Pragmatic exceptions (trivial names):** `urea`, `lactate`

**Deprecated aliases — REJECTED by the validator** (the error message names the replacement):

| Deprecated | Canonical |
|---|---|
| `HCOOH` | `HCOO` |
| `acetate`, `CH3COOH` | `CH3COO` |
| `n_propanol`, `1_propanol`, `C3H7OH` | `n_C3H7OH` |
| `allyl_alcohol` | `C3H5OH` |
| `acetaldehyde` | `CH3CHO` |
| `lactic_acid` | `lactate` |
| `total_C1` | `C1` |
| `total_C2plus` | `C2plus` |
| `C2plus_alcohol` | `C2plus_alcohols` |

The production records were migrated to canonical tokens on 2026-06-11, and the wiki→DB vocabulary sync keeps the corpus canonical on every subsequent ingest (run `tools/generate_wiki_vocab.py`).

**DFT intermediates** (free-form, NOT a closed enum — common examples): `CO`, `OH`, `O`, `OOH`, `H`, `H2O`, `OCCO`, `CHO`, `COH`, `CHOH`, `CH2O`, etc.

## Unit grammar (Decision A, 2026-06-11)

**Slash-form is canonical**: `mA/cm2`, `V_RHE`, `umol/cm2/h`, `mmol/s/cm2`, `mol/L`, `eV`, `fraction`, `percent`, `dimensionless`, `arb`, `angstrom^-1`. Every canonical unit is listed in the generated appendix at the end of this page (sections `units.electrochemistry`, `units.spectroscopy`, `units.general`, the deprecated spellings in `units.aliases`, and `units.definitions`, which says what a code- or project-specific unit means, for example `ocean_intensity_au` and `e`). `data/vocabulary.json` and `GET /portal/api/ontology` are the machine-readable source. A unit not in these lists is accepted with an information note; propose it so the next reader knows what it means.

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

The `at:` sub-field is allowed ONLY for describing the operating point of a descriptor within a series. Never for catalyst identity.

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

> This list is schema-enforced (`descriptors…at` is `additionalProperties:false`). These nine keys are the complete allowed set. The three read-out keys are accepted only when `context.electrochemistry.control_mode` is `potentiodynamic` (`AT_READOUT_WITHOUT_SWEEP`).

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
| Descriptor class outside the canonical lists | accepted; request a vocabulary addition if it generalizes |
| Product suffix of `faradaic_efficiency.*`, `partial_current_density.*`, `production_rate.*` is in the products list | **error** (deprecated aliases are rejected with the canonical token named) |
| `faradaic_efficiency.*` or `total_faradaic_efficiency` value in **[0, 1.5]** (FE is a fraction; >1.5 reads as percent-encoded) | **error** |
| `at:` key outside the nine allowed keys | **error** (schema) |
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

## Vocabulary Expansion v2 (2026-06-12)

**Reaction enum** gains `NO3RR` and `urea_synthesis` (co-electrosynthesis from CO2 + nitrate). The 34 urea records previously force-labeled `CO2RR` are migrated to `urea_synthesis` — CO2RR queries no longer return urea false-positives.

**Cell type enum** gains `scanning_droplet_cell` — the JCAP/HTE workhorse, previously inexpressible (records fell back to the uninformative `three_electrode`).

**Performance descriptor classes** gain `steady_state_potential` (V_RHE — the galvanostatic counterpart of steady_state_current_density), `production_rate` (umol/cm2/h), and `work_function` (eV).

**NEW spectroscopy descriptor namespace** — canonical names for knowledge claims derived from spectra (the spectra themselves live in `measurement.series`):

| Technique | Canonical descriptors |
|---|---|
| XAS | `edge_position`, `white_line_energy`, `white_line_intensity`, `inflection_point_energy`, `edge_shift` (kind=differential + relative_to), `oxidation_state.{element}` |
| XPS | `binding_energy.{level}`, `spin_orbit_splitting.{level}` |
| XRD | `phase_fraction.{phase}`, `lattice_parameter.{phase}`, `peak_position.{reflection}`, `peak_intensity.{reflection}` |

**HTE library membership** — `sample.library` block (`plate_id`, `sample_no`, `position_x_mm`, `position_y_mm`) locates a sample on a composition-spread plate, making plate coordinates queryable instead of buried in asset URIs.

**Computation** — `computation.method.code` + `code_version` are schema fields. Since 2026-09-27 the code is free text (any code is accepted) and its only home.

## Proposing a term

Descriptor names, units and the keys of `system.configuration` are open: when the vocabulary has no entry, write the source's own term, and the validator accepts it with an information note. Every other controlled field takes one term from a fixed list; `GET /portal/api/ontology` returns them all. Never write a nearby term. When an optional field has no right term, leave it out and name the gap in the notes. When a required field has none, the record waits for the term: propose it with `POST /portal/api/vocabulary/proposals` and a JSON body `{section, category, term, description}` (the description says what the term means and where it is used), or in the portal's Ontology Editor. An admin reviews it; `GET /portal/api/vocabulary/proposals` shows your proposals and their decisions. Store the record once the term is added. Report each waiting result with the records you deliver: its value, the field and the term it waits for. Never drop it silently. Every error for an unknown term says the same.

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
