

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

**Slash-form is canonical**: `mA/cm2`, `V_RHE`, `umol/cm2/h`, `mmol/s/cm2`, `mol/L`, `eV`, `fraction`, `percent`, `dimensionless`, `arb`, `angstrom^-1`. The full canonical list lives in `data/vocabulary.json` (sections `units.electrochemistry`, `units.spectroscopy`, `units.computation`, `units.general`) — that file is the machine source of truth; this page is documentation.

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

> This list is schema-enforced (`descriptors…at` is `additionalProperties:false`). These six keys are the complete allowed set.

### Forbidden `at:` keys (validator error)

- `catalyst`, `sample`, `material`, `electrode` — these are sample identity. Different sample = different record.
- `potential_V`, `potential_V_vs_RHE`, `current_density_mA_cm-2` — these are operating conditions. Different condition = different record. Put in `context.electrochemistry.potential_setpoint_V` instead.
- `electrolyte`, `pH`, `concentration_M` — these are cell context. Different context = different record. Put in `context.electrochemistry`.

## Schema enforcement

These rules are enforced by the validator at the levels indicated:

| Rule | Tier |
|---|---|
| Descriptor name uses `class.product` pattern | warning |
| Descriptor class is in the enum above | warning |
| Product suffix is in the products enum | warning |
| Descriptor named `faradaic_efficiency.*` or `total_faradaic_efficiency` has value in **[0, 1.5]** (FE is a fraction; >1.5 reads as percent-encoded) | **error** |
| `at:` sub-field contains a forbidden key (catalyst, potential, etc.) | **error** |
| Unit string is in the canonical list | warning (suggest canonical) |
| Performance record has `potential_setpoint_V` or `current_setpoint_mA_cm2` | **error** |
| Sample composition specified | warning (recommend) |
| Sample geometry area specified | warning (recommend) |
| Links to related records | warning (recommend) |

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

**Computation** — `computation.method.code` + `code_version` (VASP, Quantum ESPRESSO, JDFTx, ...) are now schema fields with a vocabulary list.
