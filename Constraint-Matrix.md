# Constraint Matrix

One legible, generated view of every validation rule, its enforcement tier, and its scope. ISAAC is a generic scientific-record schema; the Scope column shows how few rules are domain-specific.

<!-- BEGIN GENERATED:constraint-matrix -->
## Constraint matrix (generated from `schema/isaac_record_v1.json` + `portal/validation.py`)

> Generated — do not hand-edit between the markers; CI fails on drift. **Tier:** `error` blocks the upload (HTTP 400); `warning` is accepted (201) and teaches; `info` suggests. **Scope:** `all records` is the domain-agnostic spine that a synthesis run, an XRD/XPS/UV-Vis spectrum and a DFT record all obey; `electrochemistry` / `computation` rules fire ONLY when that optional context is present and are invisible to records that don't use it.

| Rule | Scope | Tier | Meaning |
|---|---|---|---|
| Descriptor `at:` uses only {`CO_partial_pressure_bar`, `feed_CO_partial_pressure_bar`, `glyoxal_concentration_mM`, `pressure_bar`, `temperature_K`, `time_s`} | all records | error | The per-point condition map is closed. `temperature_K`/`time_s`/`pressure_bar` are generic; the CO/glyoxal keys are electrochemistry extras. Sample identity and operating conditions do NOT go here — a different condition is a different record. |
| Descriptor `name` matches the naming grammar | all records | error | `^[A-Za-z][A-Za-z0-9_]*(\.[A-Za-z0-9_]+)*$`; no `_magnitude`/`_ratio.`/`_normalized`/`current_fraction.`/`.partial_sum_`. Applies to every descriptor name, electrochemical or not. |
| No unknown top-level blocks | all records | error | The root is closed: only the 16 named blocks are allowed (sample, system, context, measurement, descriptors, computation, assets, links, attribution, tags, …). A typo or invented block is rejected. |
| Record carries `isaac_record_version, record_id, record_type, record_domain, source_type, timestamps` | all records | error | The six always-required fields. None are domain-specific — a spectrum, a synthesis run and a DFT slab all need exactly these. |
| `attribution.contributors[].orcid` is a valid ORCID | all records | error | `^\d{4}-\d{4}-\d{4}-\d{3}[0-9X]$` when an ORCID is given. |
| `record_id` and `links[].target` are 26-char ULIDs | all records | error | `^[0-9A-Z]{26}$` — the record graph is domain-agnostic. |
| `record_type=evidence` ⇒ `descriptors` present | all records | error | An evidence record must assert at least one non-null scientific claim (any domain: a peak position, an edge energy, a yield, an FE). |
| `tags[]` entries are non-empty, ≤64 chars, unique | all records | error | Free-form grouping labels; the only constraint is the string shape. |
| Faradaic-efficiency descriptor value ∈ `[0, 1.5]` | electrochemistry | error | FE is a fraction; a value like 91 (percent-encoded) is rejected. Never touches a non-FE descriptor. |
| `SIGN_CONVENTION` | electrochemistry | error | A cathodic-reaction current is positive; IUPAC convention requires reduction currents negative (ADR-001). |
| `WRONG_BLOCK` | electrochemistry | error | A field is in the wrong block (e.g. reference_electrode/membrane in system.configuration); see the Concept Home Matrix. |
| `context.electrochemistry.potential_vs_RHE` with a derived `rhe_basis` ⇒ `value_V` + `conversion` present | electrochemistry | error | The Potential Contract: a derived potential must carry its provenance. Only relevant when an electrochemistry context exists. |
| `NO_DATA_OWNER` | all records | warning | Evidence record declares no attribution.contributors with role data_owner. |
| `NO_LINKS` | all records | warning | Record has no links[] and no tags[]; group it via a typed link (same_sample_as / derived_from / intended_comparison_target) or a tag. |
| `QC_COMPROMISED_NO_EVIDENCE` | all records | warning | qc.status='compromised' without a concrete evidence sentence. |
| `FE_ROLE_VIOLATION` | electrochemistry | warning | A faradaic_efficiency series channel claims role=measured_response; FE is a derived claim (role must be derived_signal). |
| `FE_SERIES_DUPLICATE` | electrochemistry | warning | A single-point series channel duplicates an FE descriptor of the same name. |
| `FE_SUM_EXCEEDS_UNITY` | electrochemistry | warning | Product faradaic efficiencies in one output block sum to > 1.05. |
| `GALVANOSTATIC_NO_POTENTIAL` | electrochemistry | warning | Galvanostatic record carries no measured voltage; add steady_state_potential / cell_voltage, or declare potential_vs_RHE rhe_basis not_reported / not_applicable. |
| `IMPLAUSIBLE_CURRENT_DENSITY` | electrochemistry | warning | A current density exceeds ~10 A/cm2 — almost always a unit/area-normalization bug. |
| `MISSING_ELECTRODE_TYPE` | electrochemistry | warning | sample.electrode_type is unset (GDE, thin_film, MEA, ...). |
| `MISSING_PH` | electrochemistry | warning | Performance record has no pH/pH_basis — needed for RHE conversion and cross-record comparison. |
| `COMPUTATION_METHOD_INCOMPLETE` | computation | warning | computation.method is missing family or functional_name — the comparability keys for a computed energy/barrier. |
| `COMPUTATION_METHOD_MISSING` | computation | warning | A computation record (source_type=computation / domain=simulation) has no computation.method block; declare family + functional_name (PBE/RPBE/BEEF-vdW/...) + code so the result is comparable across functionals. |
| `SIGMA_ZERO_PLACEHOLDER` | all records | info | uncertainty.sigma=0.0 with a 'not reported' note reads as zero uncertainty to a machine. |
| `UNIT_NOT_IN_VOCABULARY` | all records | info | A unit is not in the canonical unit vocabulary and is not a known alias. |

### Open extension points (any domain may add its own keys here)

These object namespaces are **not** closed — put domain-specific fields here and the validator will not reject them. This is how the schema stays generic: the spine is fixed, the leaves are yours. (Recurring keys in the current corpus are documented on the relevant block page; reuse an existing key before inventing one.)

- `sample.composition`
- `sample.geometry`
- `sample.library`
- `system.configuration`
- `context.electrochemistry.electrolyte.co_reactant`
- `context.electrochemistry.anolyte`
- `context.transport.feed.partial_pressures`
- `context.thermodynamics`
- `context.simulation_assumptions`
- `measurement.processing`
- `measurement.processing.recipe_link`
- `measurement.series[].conditions`
- `assets[].citation`
- `assets[].caption_highlights`
- `computation.method.convergence`
- `computation.method.smearing`
- `computation.corrections_applied`
<!-- END GENERATED:constraint-matrix -->
