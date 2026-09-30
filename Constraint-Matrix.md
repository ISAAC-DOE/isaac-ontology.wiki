# Constraint Matrix

One legible, generated view of every validation rule, its enforcement tier, and its scope. ISAAC is a generic scientific-record schema; the Scope column shows how few rules are domain-specific.

<!-- BEGIN GENERATED:constraint-matrix -->
## Constraint matrix (generated from `schema/isaac_record_v1.json` + `portal/validation.py`)

> Generated — do not hand-edit between the markers; CI fails on drift. **Tier:** `error` blocks the upload (HTTP 400); `warning` is accepted (201) and teaches; `info` suggests. **Scope:** `all records` is the domain-agnostic spine that a synthesis run, an XRD/XPS/UV-Vis spectrum and a DFT record all obey; `electrochemistry` / `computation` rules fire ONLY when that optional context is present and are invisible to records that don't use it.

| Rule | Scope | Tier | Meaning |
|---|---|---|---|
| Descriptor `at:` uses only {`CO_partial_pressure_bar`, `current_density_ECSA_mA_cm2`, `current_density_mA_cm2`, `feed_CO_partial_pressure_bar`, `glyoxal_concentration_mM`, `potential_V_RHE`, `pressure_bar`, `temperature_K`, `time_s`} | all records | error | The per-point condition map is closed. `temperature_K`/`time_s`/`pressure_bar` are generic; the CO/glyoxal keys are electrochemistry extras. Sample identity and operating conditions do NOT go here — a different condition is a different record. |
| Descriptor `name` matches the naming grammar | all records | error | `^[A-Za-z][A-Za-z0-9_]*(\.[A-Za-z0-9_]+)*$`; no `_magnitude`/`_ratio.`/`_normalized`/`current_fraction.`/`.partial_sum_`. Applies to every descriptor name, electrochemical or not. |
| No unknown top-level blocks | all records | error | The root is closed: only the 16 named blocks are allowed (sample, system, context, measurement, descriptors, computation, assets, links, attribution, tags, …). A typo or invented block is rejected. |
| Record carries `isaac_record_version, record_id, record_type, record_domain, source_type, timestamps` | all records | error | The six always-required fields. None are domain-specific — a spectrum, a synthesis run and a DFT slab all need exactly these. |
| `CITATION_RELATION_UNDECLARED` | all records | error | A record that is not source_type literature or database mentions a publication (a DOI anywhere outside sample.material.identifiers) without an asset citation {doi, relation} saying whether it is the source of the numbers, reports this same work, or is a related reference. |
| `CLASS_UNIT_MISMATCH` | all records | error | A numeric descriptor of a canonical class is not in that class's canonical unit (descriptors.class_units). Convert the value; do not relabel the unit. |
| `CONDITION_IN_DESCRIPTOR_NAME` | all records | error | A descriptor name contains an operating condition (a current density, potential, temperature, time or an _at_ point). Conditions go in the descriptor's `at` or in context; the name is the quantity class, e.g. overpotential with at.current_density_mA_cm2 = 10. |
| `DATABASE_ENTRY_MISSING` | all records | error | A database record names no entry: no asset with database_entry {database, entry_id}. entry_id is the database's own identifier for the entry; collection names the dataset or publication the database files it under. |
| `DESCRIPTOR_CLASS_ALIAS` | all records | error | A descriptor uses a deprecated spelling listed in descriptors.class_aliases; the message names the canonical class. |
| `DESCRIPTOR_CLASS_NOT_LOWERCASE` | all records | error | The class part of a descriptor name (before the first dot) is not lowercase. Element, species or layer labels are qualifiers after the dot: layer_thickness.Cu, oxidation_state.Cu. |
| `DOMAIN_INCONSISTENT` | all records | error | The field values that say calculation and those that say measurement disagree. Which values say which is vocabulary data (system.domain_signals, on the System page); the message names every field on each side. A calculation reported in a paper is still a calculation. |
| `DUPLICATE_DESCRIPTOR_NAME` | all records | error | The same descriptor name appears twice in one output block with the same `at`. One name, one value per condition: a second value is a different condition (state it in `at`) or a different record. |
| `LITERATURE_CITATION_MISSING` | all records | error | A literature record cites no source: no asset whose citation (doi, or title and year, or a doi.org uri) has relation 'source' or no relation. A paper cited only as a reference is not the record's source. |
| `LITERATURE_SOURCE_UNDECLARED` | all records | error | A record that is not source_type literature or database shows that its numbers were taken from a publication: a processing step in measurement.processing.publication_extraction_steps, references to the source's figures, figure captions or pages on an asset, or a citation with relation 'source'. |
| `PREFIX_IN_DESCRIPTOR_NAME` | all records | error | A descriptor name begins with a reaction, technique or method token (orr_, oer_, dft_, xanes., ...; descriptors.name_prefix_tokens). The reaction lives in context, the technique in system.technique, experimental vs computational in system.domain; the name carries only the quantity. |
| `PRODUCED_BY_MISSING` | all records | error | An evidence record does not name who produced the result in attribution.produced_by (a group or an organization). On a literature record a placeholder ('the authors', 'unknown', 'not_reported') names no one and is an error, since a paper always names its authors; elsewhere it draws PRODUCED_BY_UNNAMED. The server-stamped uploaded_by says who deposited the record, not who measured or computed it; source_type and produced_by together distinguish a published calculation, the uploader's own calculation and someone else's measurement. |
| `REACTION_DRIVE_INCONSISTENT` | all records | error | context.reaction.drive contradicts the record: a measured electrochemical reaction without a context.electrochemistry block, or an electrochemical control_mode with a non-electrochemical drive. A calculation has no cell; its potential treatment is computation.potential_method. |
| `REACTION_MISMATCH` | all records | error | context.reaction.name and the deprecated context.electrochemistry.reaction disagree. A record has one reaction. |
| `REASONING_IN_RECORD` | all records | error | A curator-written field (sample name or notes, QC notes or evidence, a descriptor definition, context notes) contains a hypothesis label, a verdict, benchmark machinery, a case or item identifier, or the purpose the record serves. A record is knowledge; reasoning about it belongs to whatever uses it, outside the repository. Quotes of a source stored in assets are not scanned. |
| `SYSTEM_DOMAIN_MISSING` | all records | error | An evidence record does not say whether it is a measurement or a calculation (system.domain experimental | computational). A result reported in a paper keeps the domain of the work the paper did. |
| `TAG_ENCODES_USE` | all records | error | A tag names how the record is used (a benchmark case or item, a hypothesis) rather than what the data is. Tags group data: a dataset, a campaign, a material system, a facility, a publication. |
| `attribution.contributors[].orcid` is a valid ORCID | all records | error | `^\d{4}-\d{4}-\d{4}-\d{3}[0-9X]$` when an ORCID is given. |
| `record_id` and `links[].target` are 26-char ULIDs | all records | error | `^[0-9A-Z]{26}$` — the record graph is domain-agnostic. |
| `record_type=evidence` ⇒ `descriptors` present | all records | error | An evidence record must assert at least one non-null scientific claim (any domain: a peak position, an edge energy, a yield, an FE). |
| `tags[]` entries are non-empty, ≤64 chars, unique | all records | error | Free-form grouping labels; the only constraint is the string shape. |
| Faradaic-efficiency descriptor value ∈ `[0, 1.5]` | electrochemistry | error | FE is a fraction; a value like 91 (percent-encoded) is rejected. Never touches a non-FE descriptor. |
| `AT_READOUT_WITHOUT_SWEEP` | electrochemistry | error | A read-out key (at.current_density_mA_cm2, at.current_density_ECSA_mA_cm2, at.potential_V_RHE) is used on a record that is not a sweep. Read-out keys locate a value on a potentiodynamic sweep; a record held at one potential or current states it in context.electrochemistry. |
| `CELL_TYPE_MISSING` | electrochemistry | error | An electrochemical performance record does not name its cell body in context.electrochemistry.cell_type. Performance is a property of a catalyst in a cell. |
| `FEED_UNDECLARED` | electrochemistry | error | A gde_cell, mea_cell or zero_gap_cell record does not declare context.transport.feed {phase, composition, ...}. What the cell is fed decides the reaction environment. |
| `FULL_CELL_DESCRIPTION_INCOMPLETE` | electrochemistry | error | An mea_cell or zero_gap_cell record lacks the membrane or the active area. A two-electrode device is described by its catalysts and loadings on each side, the membrane, the active area, the feed and the temperature. |
| `GALVANOSTATIC_NO_POTENTIAL` | electrochemistry | error | A galvanostatic performance record says nothing about its potential. Add the measured potential (steady_state_potential in V_RHE, or the series), or state openly that the source reports only the current: rhe_basis not_reported for a half cell, not_applicable for a two-electrode device (with cell_voltage in V_cell when given). |
| `HALF_CELL_POTENTIAL_IN_FULL_CELL` | electrochemistry | error | An mea_cell or zero_gap_cell record carries a half-cell potential without a reference electrode. A two-electrode device reports cell_voltage (V_cell) and potential_vs_RHE rhe_basis not_applicable, unless a reference electrode was integrated and is declared. |
| `POTENTIAL_FROM_OTHER_CONTEXT` | electrochemistry | error | A potential on an experimental record comes from another context: its definition says it was stated for a DFT model or a simulation. Only the potential measured in this experiment, or reported for it by the source, goes on the axis. If the source reports only the current, declare potential_vs_RHE {value_V: null, rhe_basis: not_reported} and describe the cell. |
| `SIGN_CONVENTION` | electrochemistry | error | A cathodic-reaction current is positive; IUPAC convention requires reduction currents negative (ADR-001). |
| `WRONG_BLOCK` | electrochemistry | error | A field is in the wrong block (e.g. reference_electrode/membrane in system.configuration); see the Concept Home Matrix. |
| `context.electrochemistry.potential_vs_RHE` with a derived `rhe_basis` ⇒ `value_V` + `conversion` present | electrochemistry | error | The Potential Contract: a derived potential must carry its provenance. Only relevant when an electrochemistry context exists. |
| `CODE_OUTSIDE_METHOD` | computation | error | A calculation states its code outside computation.method.code: in system.instrument (measurement hardware only) or in a system.configuration key named code or *_code. The code has one home; the computer goes in system.facility. |
| `COMPUTATION_METHOD_INCOMPLETE` | computation | error | computation.method lacks a field that every calculation declares (computation.method_requirements: family and code) or that its family declares (computation.method_requirements_by_family). Write 'not_reported' for a value the source does not state. |
| `COMPUTATION_METHOD_MISSING` | computation | error | A calculation (system.domain, system.technique or source_type says so) has no computation.method.family. Declare the fields in computation.method_requirements and those its family requires; for a calculation taken from a paper, copy the method the paper states. |
| `MISSING_REACTION` | performance records | error | A performance record does not state its reaction in context.reaction {name, drive, catalysis}. The message spells out the move for records that still use the deprecated context.electrochemistry.reaction. |
| `AGGREGATE_DISAGREES_WITH_ITS_MEMBERS` | all records | warning | A descriptor declaring `aggregates` (or listed in descriptors.aggregate_descriptors) is present alongside its members, and their sum differs from its value by more than 0.02. One of the two was not read off the same data. |
| `COMPONENT_SET_EXCEEDS_TOTAL` | all records | warning | Leaf members of a component family (a product distribution, selectivity slate, phase or composition breakdown) sum to more than 110% of the expected total in one output block. Aggregate descriptors are excluded from the sum by design. Unlike under-closure this has no benign reading — check for percent encoding or a component counted twice. |
| `COMPONENT_SET_INCOMPLETE_UNDECLARED` | all records | warning | Leaf members sum to less than 90% of the expected total and the block does not say why. Usually fine — minor and hard-to-detect species routinely go unquantified — but an undeclared gap is indistinguishable from a measurement that failed to balance. Declare descriptors.outputs[].completeness and this goes silent. Raised as info when less than 20% is missing and as a warning above that. |
| `COMPUTATION_ON_MEASUREMENT` | all records | warning | A record whose fields say measurement declares computation.method. A method that analysed the measurement (an EXAFS fit, a Rietveld refinement) belongs in measurement.processing; a method that computed a result of its own makes that result a separate calculation record. |
| `MODULATED_DESCRIPTORS_UNSPECIFIED` | all records | warning | context.modulation is declared but descriptors_represent is unset. A cycle-averaged quantity and a steady-state quantity of the same name are DIFFERENT QUANTITIES; without this a consumer cannot tell them apart. |
| `MODULATION_DRIVEN_VARIABLE_MISSING` | all records | warning | context.modulation is present but driven_variable is unset, so a consumer cannot tell which condition was being driven. |
| `MODULATION_RATE_OVERSPECIFIED` | all records | warning | Both frequency_Hz and period_s are given and they can disagree. Declare one. |
| `MULTIPLE_SOURCES` | all records | warning | More than one work is cited as the source (citation.relation 'source', or no relation). One result comes from one work; the same work published elsewhere is 'reports_this_work', a paper cited for context is 'reference'. |
| `NEGATIVE_MAGNITUDE` | all records | warning | A descriptor of a class stored as a non-negative magnitude (descriptors.magnitude_classes: overpotential, Tafel slope, ECSA, roughness factor, turnover frequency, exchange current density) has a negative value. The direction is carried by the reaction and by the sign of the current density at which the value is read. |
| `NO_DATA_OWNER` | all records | warning | Evidence record declares no attribution.contributors with role data_owner. |
| `NO_LINKS` | all records | warning | Record has no links[] and no tags[]; group it via a typed link (same_sample_as / derived_from / intended_comparison_target) or a tag. |
| `NUMBER_AS_TEXT` | all records | warning | An absolute or differential descriptor holds text ('9.24', '4.06, 8.03', 'sixfold', 'n.d.'). A value is one number with its unit; several values are a series or separate records; a label is kind categorical. A value below a detection limit has no number form yet. |
| `PERFORMANCE_EX_SITU` | all records | warning | A performance record says context.environment 'ex_situ'. Performance is measured while the reaction runs (in_situ or operando); a measurement on a catalyst outside the reaction is a characterization record. |
| `PRODUCED_BY_UNNAMED` | all records | warning | A record that is not from the literature names a placeholder producer group ('not_reported', 'unknown'). Accepted: some producers cannot be named (anonymized or industrial data), and the discovery engine reads the placeholder as absent. Name the group or organization when it is known. |
| `QC_COMPROMISED_NO_EVIDENCE` | all records | warning | qc.status='compromised' without a concrete evidence sentence. |
| `QUALIFIER_NOT_A_PRODUCT` | all records | warning | A catalytic-performance descriptor (descriptors.catalytic_performance) has a qualifier after the dot that is neither a chemical formula nor a vocabulary product token, e.g. a catalyst or a condition written into the name. A second catalyst is a second record; a condition goes in `at`. |
| `SAMPLE_NAME_CITES_A_PAPER` | all records | warning | sample.material.name carries a citation (Author 2020, et al. 2020). A value the source quotes from another paper is that paper's result; its record is built from that paper. |
| `SAMPLE_NOT_ONE_MATERIAL` | all records | warning | sample.material.name names a collection (a survey, a review, a compilation, several or varied samples, studies across conditions) instead of one material. One record holds one result on one sample or one model; many results are many records, each built from the paper that produced it. |
| `SENTENCE_AS_VALUE` | all records | warning | A descriptor value is a sentence (six or more lowercase words). A value is a number with a unit or a short category label; a statement about results interprets them and is not stored as a value. |
| `SIGMA_ZERO_PLACEHOLDER` | all records | warning | uncertainty.sigma=0.0 with no uncertainty.basis. To a machine this asserts the value is EXACT, and downstream scoring that divides by a noise scale will treat it as infinitely precise. If the source reported no uncertainty write sigma: null with basis: 'not_reported'; if it is genuinely exact (a set point, an integer count) say basis: 'exact'. |
| `VOCABULARY_SUBSTITUTION` | all records | warning | A curator-written field says a vocabulary term was substituted ('vocabulary substitution', 'not in the controlled vocabulary', 'closest available term'). A substituted term is a wrong term; use the exact term or propose it, and a value with no measurement or calculation behind it is not a record. |
| `DEPRECATED_CELL_TYPE` | electrochemistry | warning | cell_type three_electrode names the wiring, not the cell body. Name the body (beaker_cell, h_cell, flow_cell, ...) and put the electrode configuration in system.configuration. |
| `FE_ROLE_VIOLATION` | electrochemistry | warning | A faradaic_efficiency series channel claims role=measured_response; FE is a derived claim (role must be derived_signal). |
| `FE_SERIES_DUPLICATE` | electrochemistry | warning | A single-point series channel duplicates an FE descriptor of the same name. |
| `IMPLAUSIBLE_CURRENT_DENSITY` | electrochemistry | warning | A current density exceeds ~10 A/cm2 — almost always a unit/area-normalization bug. |
| `MISSING_ELECTRODE_TYPE` | electrochemistry | warning | sample.electrode_type is unset (GDE, thin_film, MEA, ...). |
| `MISSING_PH` | electrochemistry | warning | Performance record has no pH/pH_basis — needed for RHE conversion and cross-record comparison. |
| `REACTION_FIELD_DEPRECATED` | electrochemistry | warning | The record still carries context.electrochemistry.reaction. The reaction lives in context.reaction; move it there and remove the old field. |
| `MODULATION_EVIDENT_BUT_UNDECLARED` | all records | info | Assets or notes mention a modulated, pulsed, chopped or square-wave experiment but no context.modulation block is declared, so every machine reading the record treats the measurement as static and its setpoints as the condition of the whole run. |
| `UNCERTAINTY_BASIS_NOT_IN_VOCABULARY` | all records | info | uncertainty.basis is outside the canonical set (reported, digitization_estimate, assumed, propagated, method, exact, not_reported). Free-text bases cannot be filtered or compared across records. |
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
