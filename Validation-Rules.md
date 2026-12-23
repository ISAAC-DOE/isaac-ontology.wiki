# Validation Rules (ISAAC v1.05+)

The ISAAC API validator (`POST /portal/api/validate` and `POST /portal/api/records`) enforces the JSON Schema at `schema/isaac_record_v1.json`. This page lists the validation rules most relevant when authoring records of any domain (spectra, performance, simulation, theory).

## Hard rejection rules (ingestion blocked on failure)

### Unknown top-level blocks are rejected

`additionalProperties: false` at the schema root means the validator rejects any record that introduces a top-level field outside the controlled set:

```
isaac_record_version, record_id, record_type, record_domain, source_type,
timestamps, sample, system, context, measurement, links, assets,
descriptors, computation, attribution, tags
```

Do not invent a top-level `literature`, `notes`, `paper`, or any other block. If you need to attach citation metadata to a literature record, place it inside an `assets[]` entry with `content_role: "documentation"`, the DOI as the `uri`, and a `citation` sub-object that states its `relation`, alongside the standard `asset_id`/`sha256`/`media_type` fields ([Assets](Assets)).

### Anti-pattern descriptor names

The validator rejects descriptor names matching any of these patterns:

| Anti-pattern | Why rejected | Use instead |
|---|---|---|
| `*_magnitude` suffix | Workaround to avoid negative currents; loses sign convention | The canonical name (e.g., `partial_current_density.C2H4`) with the negative value |
| `*_ratio.X_over_Y` | Derived quantity that should be computed downstream | Store both `X` and `Y` separately; compute the ratio at query time |
| `*_normalized*` | Derived; the normalization basis is implicit | Store the un-normalized canonical descriptor; compute the normalization at query time |
| `current_fraction.*` | Mechanism-attribution derivative | Compute from the canonical partial currents |
| `*.partial_sum_*` | Derived sum | Store the individual product FEs; sum at query time |

### A record is knowledge, never reasoning about it

Curator-written free text (sample name and notes, QC notes and evidence, descriptor definitions, context notes) is rejected when it contains a hypothesis label ("decisive against H4"), a reference to a competing hypothesis, benchmark machinery (frozen set, answer key, seats, waves), a benchmark case or item identifier, or the purpose the record serves (`REASONING_IN_RECORD`). Tags that name a use rather than the data are rejected (`TAG_ENCODES_USE`). Quotes of a source stored in assets are not scanned. See Record-Overview, section 1.

### Every performance record states its reaction

`context.reaction {name, drive, catalysis}` is required on performance records (`MISSING_REACTION`), for any chemistry: electrocatalysis, thermal, photo-, homogeneous or enzymatic catalysis. A measured electrochemical reaction needs the `context.electrochemistry` block (a calculation states its potential treatment in `computation.potential_method`), and an electrochemical control mode needs an electrochemical drive (`REACTION_DRIVE_INCONSISTENT`). The old `context.electrochemistry.reaction` is deprecated: stored records keep validating on it with a warning, and when both are present they must agree (`REACTION_MISMATCH`). See Context, section 3.1b.

### Descriptor names carry only the quantity

A descriptor name is a lowercase class plus optional dot-qualifiers. The validator rejects a name that begins with a reaction, technique or method token (`PREFIX_IN_DESCRIPTOR_NAME`: `orr_half_wave_potential`, `xanes.edge_position`, `dft_o2_adsorption_energy`), contains a condition (`CONDITION_IN_DESCRIPTOR_NAME`: `overpotential_at_10mA_cm2`, `mass_activity_0p9V`, `coke_content_600c`), has an uppercase class (`DESCRIPTOR_CLASS_NOT_LOWERCASE`: `Cu_thickness`), uses a deprecated spelling (`DESCRIPTOR_CLASS_ALIAS`), repeats a name with the same `at` within one output block (`DUPLICATE_DESCRIPTOR_NAME`), or reports a canonical class in a unit other than its canonical unit (`CLASS_UNIT_MISMATCH`). Each rejection names the fix. The rules, the forbidden tokens and the class-to-unit table are on the Descriptors page, section 8.

### The `at:` object on descriptors

`descriptors[].at` states the condition at which a value holds, with the unit in the key. It is closed: any other key is rejected.

**Coordinates inside a series**, allowed on any record:
- `time_s` (time within a stability or chronoamperometry series)
- `temperature_K` (when the value holds at a temperature different from `context.temperature_K`)
- `pressure_bar`, `feed_CO_partial_pressure_bar`, `CO_partial_pressure_bar`, `glyoxal_concentration_mM`
- `cycle_number` (the cycle the value was read in, counted from 1; an integer)

**Read-out points on a sweep**, allowed only when `context.electrochemistry.control_mode` is `potentiodynamic`, or `mixed` for a record that holds a sweep beside something else (`AT_READOUT_WITHOUT_SWEEP` otherwise):
- `current_density_mA_cm2` (geometric area) and `current_density_ECSA_mA_cm2` (per electrochemically active area): the current density at which the value was read, e.g. the overpotential needed to reach 10 mA/cm2. Signed by ADR-001: negative for cathodic reactions (`SIGN_CONVENTION`).
- `potential_V_RHE`: the potential at which the value was read, e.g. the mass activity at 0.9 V_RHE.
- `sweep_branch`: on a cyclic sweep, the branch the value was read on: `anodic`, `cathodic`, `branch_mean` or `not_reported` ([Context](Context), "Sweeps (CV, LSV)").

**Never in `at`** (each is a sign that the information belongs elsewhere, or that the record should be split into one record per condition):
- `catalyst`, `sample`, `material`, `electrode`: sample identity belongs in `sample`.
- The operating point of a record held at ONE potential or ONE current: it belongs in `context.electrochemistry.potential_setpoint_V` (+ `potential_vs_RHE`) or `current_setpoint_mA_cm2`.
- `electrolyte`, `pH`, `concentration_M`, `cell_type`: cell context belongs in `context.electrochemistry`.

### Electrochemical performance records must declare an operating condition

These rules apply to records with a `context.electrochemistry` block. `control_mode` is required on performance records only. Once a control mode is stated, its setpoint is required in every domain, also on an operando spectrum; when the source does not give it, the setpoint is `null` with `setpoint_basis: "not_reported"` ([Context](Context), "When the source does not give the setpoint"). Records without the block (a general spectrum, a non-electrochemical metric) are unaffected.

| `record_domain` | `context.electrochemistry` present? | `control_mode` | Required field |
|---|---|---|---|
| `performance` | yes | (any) | `context.electrochemistry.control_mode` |
| any | yes | `potentiostatic` | `context.electrochemistry.potential_setpoint_V` |
| any | yes | `galvanostatic` | `context.electrochemistry.current_setpoint_mA_cm2` |
| any | yes | `potentiodynamic` | none; the window, the scan rate and `sweep_type` are expected, and not checked when all are missing ([Context](Context), "Sweeps (CV, LSV)") |
| any | yes | `open_circuit`, `mixed` | none |
| `performance` | no | — | no operating-condition rule fires |

A `characterization` record — the canonical general-spectrum case (XRD/XPS/XAS of any material) — need not state a `control_mode`. The same goes for any `simulation` or `theory` record (a DFT slab, a microkinetic model, and so on).

### A potential belongs to this experiment, and the cell is described

- Only the potential measured in this experiment, or reported for it by the source, goes on the axis. A `steady_state_potential`, `onset_potential` or `half_wave_potential` on an experimental record whose definition says it was stated for a model or a calculation is rejected (`POTENTIAL_FROM_OTHER_CONTEXT`).
- A galvanostatic performance record states its potential, or states that the source reports only the current: `potential_vs_RHE {value_V: null, rhe_basis: "not_reported"}` for a half cell, `"not_applicable"` for a two-electrode device (`GALVANOSTATIC_NO_POTENTIAL`).
- An electrochemical performance record names its cell body in `cell_type` (`CELL_TYPE_MISSING`). `three_electrode` names wiring and draws a warning (`DEPRECATED_CELL_TYPE`).
- A `gde_cell`, `mea_cell` or `zero_gap_cell` declares what it is fed in `context.transport.streams` (`FEED_UNDECLARED`; the earlier `feed` still counts on stored records).
- An `mea_cell` or `zero_gap_cell` declares the membrane and the active area (`FULL_CELL_DESCRIPTION_INCOMPLETE`), and carries a half-cell potential only with a declared reference electrode (`HALF_CELL_POTENTIAL_IN_FULL_CELL`).

See Context, "The Potential Contract" and "Full-cell electrolyzers".

### What a record is, where it came from, and who produced it

- Every evidence record says whether it is a measurement or a calculation in `system.domain` (`SYSTEM_DOMAIN_MISSING`).
- The fields that say calculation (`system.domain: computational`, a computational `system.technique`, `source_type: computation`, `context.environment: in_silico`, a model `sample_form`, `provenance: theoretical`, `record_domain: simulation`) and the fields that say measurement never mix (`DOMAIN_INCONSISTENT`). A calculation reported in a paper is still a calculation.
- A calculation declares `computation.method.family`, the code, and the functional for DFT-type families; the last two take `"not_reported"` when the source omits them (`COMPUTATION_METHOD_MISSING`, `COMPUTATION_METHOD_INCOMPLETE`).
- Every evidence record names who produced the result in `attribution.produced_by` (`PRODUCED_BY_MISSING`); `uploaded_by` only records who deposited it.
- A literature record carries its source as a citation asset with `relation: source` (`LITERATURE_CITATION_MISSING`).
- A record whose numbers were taken from a publication is `source_type: literature` (`LITERATURE_SOURCE_UNDECLARED`), and every publication a record mentions is cited with its `relation`: `source`, `reports_this_work` or `reference` (`CITATION_RELATION_UNDECLARED`).
- A database record names its entry: `database_entry {database, entry_id}` on an asset (`DATABASE_ENTRY_MISSING`).
- A calculation states its code only in `computation.method.code` (`CODE_OUTSIDE_METHOD`). The method fields a calculation declares, and which field values say calculation or measurement, are vocabulary data (`computation.method_requirements`, `computation.method_requirements_by_family`, `system.domain_signals`), so the rules name no code or method.

See Record-Overview, "Measurement or calculation, where it came from, and who produced it".

### Descriptor object schema

Each descriptor must have:
- `name`, `value`, `kind`, `source`, `uncertainty` (required)
- `unit` (with every number; a canonical class is rejected without its unit, `CLASS_UNIT_MISMATCH`)
- `definition` (free-text scientific description)
- `relative_to` (for differential descriptors, either a string label like `"IrO2"` or an object `{operation, record_id, reference_label}`)
- `at` (only the controlled-vocabulary keys listed above)
- `aggregates` (on a sum, the descriptors it adds up; see Descriptors, section 2b)

No other fields are accepted. `additionalProperties: false` is enforced.

## Permissive rules (soft conventions)

The schema does not enforce a closed descriptor vocabulary. Multi-level dotted names like `adsorption_energy.CO.Cu111_4x4` (theory) and `white_line_energy` / `binding_energy.Cu_2p` (spectroscopy) are accepted, as long as they match the descriptor-name pattern. Prefer the canonical classes of the [[Controlled-Vocabulary]]. When none of them is the quantity, write a short lowercase name of your own and say in `definition` what it is: the validator accepts it, and a name that others need too can be proposed for the vocabulary.

## When in doubt

1. Start from an example: `GET /portal/api/examples` returns complete records that pass every rule, one per kind of science. A stored record is a good model only if its own check is clean (`GET /portal/api/records/<id>/quality`).
2. Run your draft through `POST /portal/api/validate`. It applies every rule and stores nothing.
3. When a rule rejects something you believe is right, read its message and the page it names first. If the vocabulary lacks the term, propose it ([Controlled-Vocabulary](Controlled-Vocabulary#proposing-a-term)); never write a nearby one.

Not every record is electrochemical. A plain ex-situ XAS record of an arbitrary material is first-class here: `record_domain: "characterization"`, an `edge_position` (or `white_line_energy`) descriptor, `context` with `environment: "ex_situ"` and its `temperature_K`, and no `context.electrochemistry` at all. No control mode, potential or pH is asked for: those rules apply only once an electrochemistry block is present.

## Your stored records when the rules tighten

The rules on this page tighten over time. A record stored under earlier rules is never rejected retroactively: it stays in the repository and readable. Its owner brings it up to date:

1. `GET /portal/api/records/attention` lists your records (submitted or co-authored) that do not meet the current rules, each with every error and the message that names its fix. `?code=<RULE>` narrows the list to one rule. The portal's Saved Records page shows the same list when you sign in.
2. `GET /portal/api/records/<id>`, correct the record, and `POST /portal/api/validate` until it passes.
3. `PUT /portal/api/records/<id>` with a `change_note`. The previous version is kept in the record's history ([Query-API](Query-API#correcting-a-record)).

An agent that maintains a lab's records runs these three steps after each change to the rules; no one needs to be told what to fix.

**Warnings on stored records.** A new warning also reaches records stored before it existed. The same response counts them apart from the errors: `warnings_by_code` gives each warning code its tier (`hold` or `warning`), the number of your records that pass every rule and carry it, and up to three example records; `stored_with_hold_warning` counts the records whose warning would hold a new upload. `?code=<WARNING>` or `?tier=hold` lists those records. These counts are not a work queue and may stay above zero. Send a new version only when the source, or your own data, states a value the record lacks or contradicts. When you cannot point to that statement, leave the record as it is; a warning that stays is an accepted outcome. A usual value written to remove a warning (a functional, a temperature, a unit) is an error in the record. Make all fixes to one record in one edit: every edit is a new version, and discovery projects that cite the record check it again when its scientific content changed.

## Errors, warnings, notes

A validation response sorts what it finds:

| Tier | Field | Effect |
|---|---|---|
| Errors | `schema_errors` / `vocabulary_errors` / `semantic_errors` | **Block ingestion** (400) |
| Hold warnings | `hold[]` | The record is stored privately and **not published** (409 `held`) until its author repairs it |
| Warnings | `warnings[]` | The record is published (201); each warning names the gap and the fix |
| Info | `info[]` | Suggestions (vocabulary growth signals, anti-pattern notes) |

The complete list of codes, with the tier of each, is generated from the validator in the table below; it is the authoritative list.

Each warning names a gap and its fix; resolve them so agents can use the record without caveats.

<!-- BEGIN GENERATED:validation-codes -->
## Validation codes (generated from `portal/validation.py`)

> Generated: do not hand-edit between the markers. CI fails if this drifts from the validator or if a new code is emitted without a registry entry. **Errors** block ingestion (HTTP 400). **Hold** stores the record privately (HTTP 409, reason `held`): it is not public, not searchable, and not read by the discovery engine. A corrected version without hold warnings is published when sent with POST or PUT. **Warnings** are accepted (201) and name what to fix; **info** suggests.

| Code | Tier | Meaning |
|---|---|---|
| `AT_READOUT_WITHOUT_SWEEP` | error | A read-out key (at.current_density_mA_cm2, at.current_density_ECSA_mA_cm2, at.potential_V_RHE, at.sweep_branch) is used on a record that is not a sweep. Read-out keys locate a value on a potentiodynamic sweep; a record held at one potential or current states it in context.electrochemistry. |
| `CELL_TYPE_MISSING` | error | An electrochemical performance record does not name its cell body in context.electrochemistry.cell_type. Performance is a property of a catalyst in a cell. |
| `CITATION_RELATION_UNDECLARED` | error | A record that is not source_type literature or database mentions a publication (a DOI anywhere outside sample.material.identifiers) without an asset citation {doi, relation} saying whether it is the source of the numbers, reports this same work, or is a related reference. |
| `CLASS_UNIT_MISMATCH` | error | A numeric descriptor of a canonical class is not in that class's canonical unit (descriptors.class_units). Convert the value; do not relabel the unit. |
| `CODE_OUTSIDE_METHOD` | error | A calculation states its code outside computation.method.code: in system.instrument (measurement hardware only) or in a system.configuration key named code or *_code. The code has one home; the computer goes in system.facility. |
| `COMPUTATION_METHOD_INCOMPLETE` | error | computation.method lacks a field that every calculation declares (computation.method_requirements: family and code) or that its family declares (computation.method_requirements_by_family). Write 'not_reported' for a value the source does not state. |
| `COMPUTATION_METHOD_MISSING` | error | A calculation (system.domain, system.technique or source_type says so) has no computation.method.family. Declare the fields in computation.method_requirements and those its family requires; for a calculation taken from a paper, copy the method the paper states. |
| `CONDITION_IN_DESCRIPTOR_NAME` | error | A descriptor name contains an operating condition (a current density, potential, temperature, time or an _at_ point). Conditions go in the descriptor's `at` or in context; the name is the quantity class, e.g. overpotential with at.current_density_mA_cm2 = 10. |
| `DATABASE_ENTRY_MISSING` | error | A database record names no entry: no asset with database_entry {database, entry_id}. entry_id is the database's own identifier for the entry; collection names the dataset or publication the database files it under. |
| `DESCRIPTOR_CLASS_ALIAS` | error | A descriptor uses a deprecated spelling listed in descriptors.class_aliases; the message names the canonical class. |
| `DESCRIPTOR_CLASS_NOT_LOWERCASE` | error | The class part of a descriptor name (before the first dot) is not lowercase. Element, species or layer labels are qualifiers after the dot: layer_thickness.Cu, oxidation_state.Cu. |
| `DOMAIN_INCONSISTENT` | error | The field values that say calculation and those that say measurement disagree. Which values say which is vocabulary data (system.domain_signals, on the System page); the message names every field on each side. A calculation reported in a paper is still a calculation. |
| `DUPLICATE_DESCRIPTOR_NAME` | error | The same descriptor name appears twice in one output block with the same `at`. One name, one value per condition: a second value is a different condition (state it in `at`) or a different record. |
| `FEED_UNDECLARED` | error | A gde_cell, mea_cell or zero_gap_cell record declares no context.transport.streams (and no earlier feed). What the cell is fed decides the reaction environment. |
| `FULL_CELL_DESCRIPTION_INCOMPLETE` | error | An mea_cell or zero_gap_cell record lacks the membrane or the active area. A two-electrode device is described by its catalysts and loadings on each side, the membrane, the active area, the feed and the temperature. |
| `GALVANOSTATIC_NO_POTENTIAL` | error | A galvanostatic performance record says nothing about its potential. Add the measured potential (steady_state_potential in V_RHE, or the series), or state openly that the source reports only the current: rhe_basis not_reported for a half cell, not_applicable for a two-electrode device (with cell_voltage in V_cell when given). |
| `HALF_CELL_POTENTIAL_IN_FULL_CELL` | error | An mea_cell or zero_gap_cell record carries a half-cell potential without a reference electrode. A two-electrode device reports cell_voltage (V_cell) and potential_vs_RHE rhe_basis not_applicable, unless a reference electrode was integrated and is declared. |
| `LITERATURE_CITATION_MISSING` | error | A literature record cites no source: no asset whose citation (doi, or title and year, or a doi.org uri) has relation 'source' or no relation. A paper cited only as a reference is not the record's source. |
| `LITERATURE_SOURCE_UNDECLARED` | error | A record that is not source_type literature or database shows that its numbers were taken from a publication: a processing step in measurement.processing.publication_extraction_steps, references to the source's figures, figure captions or pages on an asset, or a citation with relation 'source'. |
| `MISSING_REACTION` | error | A performance record does not state its reaction in context.reaction {name, drive, catalysis}. The message spells out the move for records that still use the deprecated context.electrochemistry.reaction. |
| `POTENTIAL_FROM_OTHER_CONTEXT` | error | A potential on an experimental record comes from another context: its definition says it was stated for a DFT model or a simulation. Only the potential measured in this experiment, or reported for it by the source, goes on the axis. If the source reports only the current, declare potential_vs_RHE {value_V: null, rhe_basis: not_reported} and describe the cell. |
| `PREFIX_IN_DESCRIPTOR_NAME` | error | A descriptor name begins with a reaction, technique or method token (orr_, oer_, dft_, xanes., ...; descriptors.name_prefix_tokens). The reaction lives in context, the technique in system.technique, experimental vs computational in system.domain; the name carries only the quantity. |
| `PRODUCED_BY_MISSING` | error | An evidence record does not name who produced the result in attribution.produced_by (a group or an organization). On a literature record a placeholder ('the authors', 'unknown', 'not_reported') names no one and is an error, since a paper always names its authors; elsewhere it draws PRODUCED_BY_UNNAMED. The server-stamped uploaded_by says who deposited the record, not who measured or computed it; source_type and produced_by together distinguish a published calculation, the uploader's own calculation and someone else's measurement. |
| `REACTION_DRIVE_INCONSISTENT` | error | context.reaction.drive contradicts the record: a measured electrochemical reaction without a context.electrochemistry block, or an electrochemical control_mode with a non-electrochemical drive. A calculation has no cell; its potential treatment is computation.potential_method. |
| `REACTION_MISMATCH` | error | context.reaction.name and the deprecated context.electrochemistry.reaction disagree. A record has one reaction. |
| `REASONING_IN_RECORD` | error | A curator-written field (sample name or notes, QC notes or evidence, a descriptor definition, context notes) contains a hypothesis label, a verdict, benchmark machinery, a case or item identifier, or the purpose the record serves. A record is knowledge; reasoning about it belongs to whatever uses it, outside the repository. Quotes of a source stored in assets are not scanned. |
| `SIGN_CONVENTION` | error | A cathodic-reaction current is positive; IUPAC convention requires reduction currents negative (ADR-001). |
| `SYSTEM_DOMAIN_MISSING` | error | An evidence record does not say whether it is a measurement or a calculation (system.domain experimental | computational). A result reported in a paper keeps the domain of the work the paper did. |
| `TAG_ENCODES_USE` | error | A tag names how the record is used (a benchmark case or item, a hypothesis) rather than what the data is. Tags group data: a dataset, a campaign, a material system, a facility, a publication. |
| `WRONG_BLOCK` | error | A field is in the wrong block (e.g. reference_electrode/membrane in system.configuration); see the Concept Home Matrix. |
| `COMPETING_HYPOTHESIS_LANGUAGE` | hold | A curator-written field names a competing hypothesis, such as 'Supports the INTERFACE rival' or 'Metal-interface rival.': a verdict verb aimed at a named rival, or a rival named like a label (an all-capitals word of six or more letters, or a hyphenated compound that is not a material description). Which explanation the data supports belongs to the discovery platform; a conclusion the source itself draws goes in a source excerpt. 'Rival' for a competing material or technology ('activity rivaling Pt', 'a Pt-free rival to IrO2') does not match. |
| `CONDITIONS_IN_SAMPLE_NAME` | hold | The sample name carries a measurement condition: a number with a temperature, pressure, potential or time unit ('300 C at 50 bar', 'at 1.2 V'). Conditions of the measurement go in context or in a descriptor's `at`; a condition of how the material was made is left alone when a verb of making governs it, through every step of the preparation ('annealed in argon at 800 C and then in H2 at 700 C', '2 h ball-milled'), until the name says something else ('reduced at 250 C, tested at 50 bar'). A preparation the rule does not recognise goes in sample.material.notes. |
| `MULTIPLE_SOURCES` | hold | More than one work is cited as the source (citation.relation 'source', or no relation). One result comes from one work; the same work published elsewhere is 'reports_this_work', a paper cited for context is 'reference'. |
| `PERFORMANCE_EX_SITU` | hold | A performance record says context.environment 'ex_situ' or 'not_reported'. Decide from what was measured: a rate, a current or a product analysis of the running reaction is operando by definition; a measurement on a catalyst outside the reaction, or one of which the source does not let you tell, is a characterization record. Never write an environment only to pass. |
| `PRODUCER_AS_AUTHOR_LIST` | hold | produced_by.group is a list of authors ('Huihuang Fang et al.', 'Smith and co-workers'). Name the group by its principal investigator as the byline prints it, '<PI name> group', and add produced_by.organization: the discovery engine matches this field exactly to judge whether two results are independent. |
| `QUALIFIER_NOT_A_PRODUCT` | hold | A catalytic-performance descriptor (descriptors.catalytic_performance) has a qualifier after the dot that is neither a chemical formula nor a vocabulary product token, e.g. a catalyst or a condition written into the name. A second catalyst is a second record; a condition goes in `at`. |
| `SAMPLE_NAME_CITES_A_PAPER` | hold | sample.material.name carries a citation (Author 2020, et al. 2020). A value the source quotes from another paper is that paper's result; its record is built from that paper. |
| `SAMPLE_NOT_ONE_MATERIAL` | hold | sample.material.name names a collection (a survey, a review, a compilation, several or varied samples, studies across conditions) instead of one material. One record holds one result on one sample or one model; many results are many records, each built from the paper that produced it. |
| `SECOND_HAND_SOURCE` | hold | A curator-written field labels a value as quoted from a review ('SECOND-HAND (review table)', 'quoted in a review article', 'taken from a review table'). A value a review quotes is the result of the paper that measured it: the record is built from that paper with relation 'source', and the review is cited with relation 'reference'. 'A second-hand potentiostat' is equipment and does not match. |
| `SENTENCE_AS_VALUE` | hold | A descriptor value is a sentence (six or more lowercase words). A value is a number with a unit or a short category label; a statement about results interprets them and is not stored as a value. |
| `VOCABULARY_SUBSTITUTION` | hold | A curator-written field says a vocabulary term was substituted ('vocabulary substitution', 'not in the controlled vocabulary', 'closest available term'). A substituted term is a wrong term; use the exact term or propose it, and a value with no measurement or calculation behind it is not a record. |
| `AGGREGATE_DISAGREES_WITH_ITS_MEMBERS` | warning | A descriptor declaring `aggregates` (or listed in descriptors.aggregate_descriptors) is present alongside its members, and their sum differs from its value by more than 0.02. One of the two was not read off the same data. |
| `BRANCH_CONTRADICTS_SWEEP` | warning | sweep_branch branch_mean on a linear sweep, or anodic/cathodic against the linear sweep's initial_sweep_direction. A linear sweep has one branch, its direction. |
| `CALIBRATION_INCOMPLETE` | warning | measurement.energy_axis.status is absolute_calibrated and the calibration does not say what the axis was aligned to: the standard, the feature definition or reference_value_eV (the energy the feature was set to), or, for a computed spectrum, shift_applied_eV. Two definitions of one peak can differ by more than 1 eV; groups set the same edge to different energies, and the value used is what makes the spectrum comparable. |
| `CHECKSUM_NOT_SHA256` | warning | An asset's sha256 is not 64 hexadecimal characters, or it is one character repeated, such as all zeros. The checksum is the SHA-256 of the bytes the asset's URI returns, or of its inline content. A paper cited by its DOI takes not_available_literature_source, even when you hold a PDF or a text extract of it. Any other resource you do not hold, or cannot hash, takes not_available. |
| `COMPONENT_SET_EXCEEDS_TOTAL` | warning | Leaf members of a component family (a product distribution, selectivity slate, phase or composition breakdown) sum to more than 110% of the expected total in one output block. Aggregate descriptors are excluded from the sum by design. Unlike under-closure this has no benign reading — check for percent encoding or a component counted twice. |
| `COMPONENT_SET_INCOMPLETE_UNDECLARED` | warning | Leaf members sum to less than 90% of the expected total and the block does not say why. Usually fine — minor and hard-to-detect species routinely go unquantified — but an undeclared gap is indistinguishable from a measurement that failed to balance. Declare descriptors.outputs[].completeness and this goes silent. Raised as info when less than 20% is missing and as a warning above that. |
| `COMPUTATION_ON_MEASUREMENT` | warning | A record whose fields say measurement declares computation.method. A method that analysed the measurement (an EXAFS fit, a Rietveld refinement) belongs in measurement.processing; a method that computed a result of its own makes that result a separate calculation record. |
| `CONDITION_ONLY_IN_PROSE` | warning | A descriptor's definition states the temperature, pressure or potential (vs RHE) its value was read at ('at 400 C'), and no structured field carries that quantity. Put it in the descriptor's `at` or in context. A reference value ('relative to the value at 0 V'), a fit range, a rate ('10 K/min'), a C-rate, a preparation step ('calcined at 500 C') and the descriptor's own quantity do not match. |
| `CONFIG_KEY_HAS_A_FIELD` | warning | A system.configuration key that has a schema field of its own (scan_rate_mV_s, whose home is context.electrochemistry.scan_rate_mV_s). Write it in its field. |
| `CYCLES_ON_A_LINEAR_SWEEP` | warning | n_cycles, or a cycle_number in a descriptor's at or a series' conditions, on a linear sweep (sweep_type linear, or system.technique linear_sweep_voltammetry, with a sweep control_mode; a series is a linear sweep when it says so, or when it has no sweep_type of its own and the record is a pure potentiodynamic linear sweep). A linear sweep runs once; repeated linear sweeps are separate records, and cycles run before it (a durability test) are the sample's history. |
| `CYCLE_NUMBER_EXCEEDS_CYCLES` | warning | cycle_number (in a descriptor's at or a series' conditions) above n_cycles. cycle_number is the index of a cycle; n_cycles the number of cycles run. |
| `DELIVERY_CONTRADICTS_ELECTRODE` | warning | A route through a porous electrode (supply path porous_electrode at the working electrode, or flow_mode gas_diffusion) on an electrode a gas cannot pass through: sample.electrode_type thin_film, patterned_film, foil, single_crystal, RDE, RRDE or pellet, whatever the cell. A catalyst on a gas-diffusion layer is electrode_type GDE. |
| `DEPRECATED_CELL_TYPE` | warning | cell_type three_electrode names the wiring, not the cell body. Name the body (beaker_cell, h_cell, flow_cell, ...) and put the electrode configuration in system.configuration. |
| `END_OF_SCAN_VALUE` | warning | A descriptor whose name says final or last (a token of the name: ewe_final, last_current) on a potentiodynamic record. The potential and current where a scan ended describe the acquisition and stay in the raw file; a value the source reports at a point of the sweep is a read-out located there. |
| `ENERGY_AXIS_NOT_STATED` | warning | A computed X-ray spectrum reports an absolute edge_position, white_line_energy, inflection_point_energy or peak_position (in eV) and has no measurement.energy_axis. A computed spectrum has no energy on the experimental scale of its own: state the axis (absolute_calibrated with its calibration, aligned with its gauge, or as_recorded with the gap in notes when the source does not say). |
| `FE_ROLE_VIOLATION` | warning | A faradaic_efficiency series channel claims role=measured_response; FE is a derived claim (role must be derived_signal). |
| `FE_SERIES_DUPLICATE` | warning | A single-point series channel duplicates an FE descriptor of the same name. |
| `FUNCTIONAL_NOT_REPORTED` | warning | A DFT, DFT+U, hybrid-DFT or AIMD result gives no exchange-correlation functional (missing or 'not_reported'), and the message also notes a missing code. A DFT value is comparable only at the same functional, and papers state it in their methods. |
| `GAUGE_INCOMPLETE` | warning | A BSE spectrum whose energy_axis.status is aligned or absolute_calibrated does not name its anchor_record_id, core_offset_eV or functional. Its axis is shared with a series through one anchor's core offset; without them a reader cannot tell which spectra share it. |
| `IMPLAUSIBLE_CURRENT_DENSITY` | warning | A current density exceeds ~10 A/cm2 — almost always a unit/area-normalization bug. |
| `INLINE_CONTENT_CHECKSUM_MISMATCH` | warning | An asset carries inline content and its sha256 is not the SHA-256 of that content as UTF-8 bytes (or is not a hash at all). Copy the file unchanged and hash that text. |
| `INLINE_CONTENT_TOO_LARGE` | warning | An asset's inline content is larger than 100 kB. Inline content is for small text files (a structure, an input file); a larger file goes to a public location. |
| `INPUT_NOT_REACHABLE` | warning | A calculation you ran (source_type computation) names an input structure or input file (content_role input_structure or workflow_recipe) at a location only its producer can open (file://, a cluster path, a private scheme such as repo:// or nersc://) with no inline copy, or names no input files at all. Carry the small text files the code read as content, copied unchanged, or point uri to a public copy (https, a DOI). |
| `LEGACY_FEED_IS_A_PRODUCT` | warning | A stored feed names a gas the declared reaction produces (context.reaction_product_gases: O2 for OER, H2 for HER), and no supply entry states that species. If the electrolyte was saturated with it, supply states it as role atmosphere; if not, the feed is removed. |
| `LINK_TARGET_NOT_FOUND` | warning | A link's target is no record the repository knows: not published, and not held by the uploader. Checked by the API at validate and upload time. Within a batch, upload the target first or link from the later record. |
| `MISSING_ELECTRODE_TYPE` | warning | sample.electrode_type is unset (GDE, thin_film, MEA, ...). |
| `MISSING_PH` | warning | Performance record has no pH/pH_basis — needed for RHE conversion and cross-record comparison. Not asked on a non-aqueous potential scale. |
| `MISSING_PROVENANCE` | warning | A measured sample does not say where its material came from: sample.material.provenance is missing, or it is literature, which says where the text is. Write commercial, synthesized, fabricated or natural, or not_reported when the source does not say. The material of a calculation is theoretical. |
| `MODULATED_DESCRIPTORS_UNSPECIFIED` | warning | context.modulation is declared but descriptors_represent is unset. A cycle-averaged quantity and a steady-state quantity of the same name are DIFFERENT QUANTITIES; without this a consumer cannot tell them apart. |
| `MODULATION_DRIVEN_VARIABLE_MISSING` | warning | context.modulation is present but driven_variable is unset, so a consumer cannot tell which condition was being driven. |
| `MODULATION_RATE_OVERSPECIFIED` | warning | Both frequency_Hz and period_s are given and they can disagree. Declare one. |
| `NEGATIVE_MAGNITUDE` | warning | A descriptor of a class stored as a non-negative magnitude (descriptors.magnitude_classes: overpotential, Tafel slope, ECSA, roughness factor, turnover frequency, exchange current density) has a negative value. The direction is carried by the reaction and by the sign of the current density at which the value is read. |
| `NON_AQUEOUS_SCALE_ON_RHE` | warning | A non-aqueous potential_scale (Ag/Ag+, Fc/Fc+, Li/Li+, Na/Na+) with an RHE trust tier other than not_applicable or not_reported, unless it is derived_calibrated with its calibration in conversion (rhe_conversion_offset_V, formula): a non-aqueous potential has no RHE value unless the source calibrates one. |
| `NOT_APPLICABLE_WITH_A_REFERENCE` | warning | rhe_basis not_applicable (no potential on RHE exists: a two-electrode device with no reference, or a non-aqueous cell) on a record that states an aqueous reference: a reference_electrode of type Ag/AgCl, SCE, Hg/HgO, Hg/HgSO4, RHE or SHE, or an aqueous potential_scale; a non-aqueous potential_scale (Ag/Ag+, Fc/Fc+, Li/Li+, Na/Na+) governs, whatever reference measured it. Use not_reported, a not_convertible_* value, or on a sweep the conversion's trust tier with value_V null. |
| `NO_DATA_OWNER` | warning | Evidence record declares no attribution.contributors with role data_owner. |
| `NUMBER_AS_TEXT` | warning | An absolute or differential descriptor holds text ('9.24', '4.06, 8.03', 'sixfold', 'n.d.'). A value is one number with its unit; several values are a series or separate records; a label is kind categorical. A value below a detection limit has no number form yet. |
| `POTENTIAL_WITHOUT_SCALE` | warning | potential_setpoint_V without potential_scale, in context or in a series' conditions: the number has no meaning without its scale. State the scale as the source writes it, with reference_electrode for a physical electrode. A two-electrode device with no reference (rhe_basis not_applicable, no reference_electrode) is not checked. |
| `PRODUCED_BY_UNNAMED` | warning | A record that is not from the literature names a placeholder producer group ('not_reported', 'unknown'). Accepted: some producers cannot be named (anonymized or industrial data), and the discovery engine reads the placeholder as absent. Name the group or organization when it is known. |
| `PRODUCER_NAME_FORMAT` | warning | produced_by.group reads like author names ('Smith, J.; Lee, K.', 'Smith and Jones') and names no group, lab or institute. Write '<PI name> group' (two PIs: 'A and B groups'), the same way in every record. |
| `PRODUCT_NAME_DOUBTFUL` | warning | The product in a descriptor name is a bare metal or the formula of the sample itself (faradaic_efficiency.Cu on a copper catalyst), and the definition does not say that it was deposited, dissolved or formed. `Co` without such a definition is rejected as a slip for CO. Or a turnover_frequency writes its product by a rejected name (turnover_frequency.acetate for CH3COO). A turnover frequency may name a site or a counting basis in words (per_edge_site); that is not questioned, a bare metal is. |
| `QC_BASIS_CONTRADICTS_STATUS` | warning | qc.basis names a check (producer_check, uploader_check, publication) while qc.status is not_assessed, or any basis on a pending intent record. not_assessed takes basis source_flag (the source marks the data unassessed) or none; pending takes none. |
| `QC_COMPROMISED_NO_EVIDENCE` | warning | qc.status='compromised' without a concrete evidence sentence. |
| `QC_VALID_BUT_NOT_ASSESSED` | warning | qc.status is 'valid' while the QC evidence, notes or assumptions say the data or the QC as a whole were not checked ('qc unassessed', 'QC was not performed', 'no QC', 'data not checked'). 'valid' means the measurement was judged usable; data nobody checked take 'not_assessed'. One aspect left unchecked ('not checked for leaks') or a check that found nothing ('no QC issues') is not matched. |
| `QUADRUPOLE_WITHOUT_WAVE_VECTOR` | warning | A dipole_quadrupole operator without an (e, k) pair for each listed vector, with e not perpendicular to k, or without energy_eV, which sets |k|. Directions come from the source, never invented. |
| `Q_CONVERSION_MISMATCH` | warning | q_as_written, converted to inverse angstrom, differs from q_inverse_angstrom by more than 1%: one of them carries a unit slip (1.85 inverse bohr is 3.496 inverse angstrom). |
| `REACTANT_DELIVERY_UNSTATED` | warning | A performance record that is not computational, of a reaction in context.reaction_delivered_reactants (CO2RR, CORR, ORR, HOR, N2RR), with no supply entry of role reactant or intermediate, at the working electrode, for one of the listed species (a control run is a reactant entry with source none). An entry with path or arrival_phase not_reported answers it with DELIVERY_NOT_REPORTED. The earlier fields (flow_mode, feed) never answer it: they say what flowed, not the route nor the phase at the catalyst. |
| `REACTION_FIELD_DEPRECATED` | warning | The record still carries context.electrochemistry.reaction. The reaction lives in context.reaction; move it there and remove the old field. |
| `READ_OUT_OUTSIDE_WINDOW` | warning | On a potentiodynamic record whose window on RHE is known (potential_vs_RHE.lower_V and/or upper_V) and whose RHE values are not iR-corrected, a read-out at.potential_V_RHE, a series located at conditions.potential_V_RHE, or an electrode_potential, onset_potential or half_wave_potential in V_RHE, more than 5 mV beyond a known limit. A point on a sweep lies inside its window; an iR-corrected point may not, so it is not compared. |
| `RESTRICTED_FILE_INLINED` | warning | An asset marked redistribution: restricted carries its text in content. A file whose license forbids copying it is named and checksummed, never copied. |
| `RHE_WINDOW_MISMATCH` | warning | potential_vs_RHE.lower_V or upper_V disagrees with the window on potential_scale: given without potential_lower_V/upper_V, given with a not_* rhe_basis, one of them missing while both measured limits are known, off by more than 5 mV from the recomputation with the block's own conversion (sign from conversion.formula; a warning, while a value_V mismatch is an error), different from the limit itself when potential_scale is RHE, or a derived tier on a record whose potential_scale is RHE, which would convert a window already on RHE (that is reported_as_RHE). |
| `SAME_SAMPLE_LINK_ON_SAMPLE_ID` | warning | A same_sample_as link uses basis same_sample_id. If both records state the same sample.sample_id, the repository already groups them: remove the link. If they differ or one is missing, the basis is false: write the identifier the source assigns in sample.sample_id on both and remove the link; or, when the source establishes one physical specimen and the records cannot share an identifier, keep the link with basis unspecified and the establishing passage in notes; otherwise remove the link. A material name, formula, cell line, strain, catalog number, batch code or paper slug is not a sample_id. |
| `SAME_SAMPLE_ON_A_SHARED_BASIS` | warning | A same_sample_as link gives as its basis something different specimens can share: a material batch, a replicate preparation, an analysis or computational method, a workflow version, a pipeline output, an absorber edge, operating conditions or a reference state, or, for a measured specimen, an identical geometry. same_sample_as asserts one physical specimen, or one identical model for a calculation. If the source gives the specimen an identifier both records can store, write it in sample_id and remove the link; if it establishes one specimen without an identifier, keep the link with basis unspecified and the establishing passage in notes; otherwise remove the link. |
| `SAME_SAMPLE_WITHOUT_PASSAGE` | warning | A same_sample_as link with basis unspecified has empty notes. Its notes carry the shortest passage or locator in the source that establishes one physical specimen (one identical model for a calculation). Add the passage, or remove the link if the source does not establish the identity. |
| `SCREENING_GRID_TOO_SMALL` | warning | measurement.energy_axis.gauge.screening_grid_rmax_bohr is not more than 2 Bohr beyond screening_radius_bohr. The radial grid of the screening calculation (OCEAN: screen.grid.rmax) must extend more than 2 Bohr beyond the screening shells. |
| `SIGMA_ZERO_PLACEHOLDER` | warning | uncertainty.sigma=0.0 with no uncertainty.basis. To a machine this asserts the value is EXACT, and downstream scoring that divides by a noise scale will treat it as infinitely precise. If the source reported no uncertainty write sigma: null with basis: 'not_reported'; if it is genuinely exact (a set point, an integer count) say basis: 'exact'. |
| `SOURCE_LOOKS_LIKE_A_REVIEW` | warning | The source citation looks like a review: the journal publishes reviews (Chem. Rev., Chem. Soc. Rev., Nature Reviews, Annual Review of, Current Opinion in, Acc. Chem. Res., Rev. Mod. Phys., Phys. Rep.), or the title names one ('review', 'recent advances', 'progress and perspectives', 'meta-analysis', 'a roadmap'). A value a review quotes belongs to the paper that measured it; keep the review as the source only when it first reported the value. |
| `STEADY_STATE_ON_A_SWEEP` | warning | A steady_state_* value on a potentiodynamic record. A sweep has no steady state: a value read at a point is current_density (at at.potential_V_RHE) or electrode_potential (at at.current_density_mA_cm2); a value of a hold belongs to the hold's own record or to a mixed protocol. |
| `STREAM_ROUTE_INCONSISTENT` | warning | A stream cannot deliver what supply says: a path the stream's entry point cannot feed (a gas side feeds porous_electrode; a liquid compartment feeds sparged_in_cell, presaturated_liquid, bulk_liquid, membrane_contactor or headspace; a reservoir feeds presaturated_liquid or bulk_liquid; a reactor feeds bulk_gas_flow), a supply gas the stream's composition does not name, a liquid stream into a compartment with mode none, or a liquid stream's flow rate in sccm or slm. |
| `SUPPLY_FEED_CONFLICT` | warning | A record with both supply and a stored feed whose feed names a gas no supply entry states. Supply is read first; every fed species is stated there, or the feed is removed. |
| `SUPPLY_PHASE_INCONSISTENT` | warning | A supply entry whose arrival_phase its path or its species cannot have: gas by sparged_in_cell, presaturated_liquid, membrane_contactor, bulk_liquid or from the electrolyte; dissolved or liquid by bulk_gas_flow or through a porous electrode; liquid by headspace, sparging, a membrane contactor or pre-saturation; liquid for a gas or an ion (liquid is for the liquid itself); gas from a headspace while a liquid covers the catalyst on that entry's side. |
| `SUPPLY_ROLE_NOT_IN_REACTION` | warning | A supply entry of role reactant, at the working electrode, whose species the declared reaction does not consume (context.reaction_allowed_reactants). A gas present but not consumed is atmosphere, a diluent is carrier, a species made elsewhere in the device is intermediate. |
| `SWEEP_BRANCH_UNSTATED` | warning | On a cyclic sweep (sweep_type cyclic, or system.technique cyclic_voltammetry, with control_mode potentiodynamic or mixed), without sweep_branch: a value with a read-out point in `at`, or of a class read off the curve (descriptors.sweep_curve_classes) not located in a hold of a mixed protocol by at.time_s; or a series located at conditions.potential_V_RHE (a series' own sweep_type decides for that series). n_cycles alone does not make a record cyclic, since it also counts charge-discharge cycles. not_reported is an answer. |
| `SWEEP_FIELDS_WITHOUT_SWEEP` | warning | Sweep fields (potential_lower_V, potential_upper_V, potential_start_V, scan_rate_mV_s, sweep_type, initial_sweep_direction, sweep_values_basis, potential_vs_RHE.lower_V or upper_V) on a record whose control_mode is not potentiodynamic or mixed. A sweep that was a protocol step with no result of its own goes in its own series, with these keys in series[].conditions. |
| `SWEEP_LIMITS_INCONSISTENT` | warning | A sweep window, in context or in a series' conditions, with one limit present and the other absent (write null when the source states no such limit), the lower limit not below the upper (also on RHE), or potential_start_V outside the window. |
| `SWEEP_LIMITS_WITHOUT_SCALE` | warning | Sweep limits or a start potential without potential_scale: they are stated on the scale they were set or read on, as potential_setpoint_V is. |
| `SWEEP_VALUE_INVALID` | warning | A sweep value that cannot be right: a potential that is not a finite number (in context, on RHE including value_V, or a read-out point in a descriptor's at), a scan rate that is not positive, or a sweep key in series[].conditions that does not hold what it means (only a limit may be null; n_cycles and cycle_number whole numbers from 1; sweep_branch, sweep_type, initial_sweep_direction and sweep_values_basis their vocabulary terms). |
| `SWEEP_WITH_SINGLE_POTENTIAL` | warning | A sweep (control_mode potentiodynamic) states a single potential in potential_setpoint_V or potential_vs_RHE.value_V. A sweep has no single potential: its limits go in potential_lower_V and potential_upper_V (and on RHE in potential_vs_RHE.lower_V and upper_V), value_V stays null with the conversion of the swept axis, and a value read at one potential states it in at.potential_V_RHE. |
| `TIE_WITHOUT_SCOPE` | warning | A tie in measurement.energy_axis.ties lacks the compound, edge or feature definition it was measured on. A tie between two gauges holds only in its scope; used elsewhere it adds the transfer residual. |
| `TOTAL_OFFSET_ADDED_TO_AXIS` | warning | measurement.energy_axis.gauge.total_offset_added_to_axis is true: the total_offset of OCEAN's core_shift.log was added to the energy axis. The spectrum already contains it, so every energy is shifted. Rebuild the axis without it. |
| `TRANSPORT_REFERENCE_INVALID` | warning | The transport lists do not agree: a stream_id used twice, a supply stream_id naming no stream, a supply species its stream's mole_fractions do not list (water in a humidified stream excepted), mole fractions summing above 1 (tolerance 0.001), a liquid_flow compartment listed twice, or one species with the same role, path and side twice. |
| `VALUE_POINT_UNSTATED` | warning | A value at a point that `at` does not locate: current_density without at.potential_V_RHE, or electrode_potential without at.current_density_mA_cm2 (or the ECSA key), on a potentiodynamic record; either without any coordinate (at.time_s, at.temperature_K, ...) on another record. The steady value of a hold is steady_state_current_density or steady_state_potential. Not checked on a two-electrode device with no aqueous reference (rhe_basis not_applicable, or an mea_cell, zero_gap_cell or coin_cell), whose curve is read against the cell voltage. |
| `XRS_TECHNIQUE_MISMATCH` | warning | system.technique contradicts the operator or the detection: XRS computed with a dipole or dipole-plus-quadrupole operator, any other technique computed with the full momentum-transfer operator, or a measured absorption technique with a momentum transfer or scattering angle in its detection. XRS is also called NIXS or NRIXS; the operator a code read decides a calculation's technique. |
| `XRS_WITHOUT_Q` | warning | An XRS spectrum, or a calculation with the momentum-transfer operator, without its momentum transfer |q| in inverse angstrom: computation.spectroscopy.transition.q_inverse_angstrom for a calculation, measurement.energy_axis.detection.q_inverse_angstrom for a measurement (computed from the scattering angle and energies when the source gives only those). |
| `DELIVERY_NOT_REPORTED` | info | The supply entry that answers REACTANT_DELIVERY_UNSTATED says the source does not state the route (path or arrival_phase not_reported). Honest; a reader cannot compare the value with one whose route is known. |
| `MODULATION_EVIDENT_BUT_UNDECLARED` | info | No context.modulation block is declared, and a word for periodic driving (modulat, pulsed, chopped, duty cycle, square wave) appears in an asset's URI, notes or figure text, in system.configuration, in sample.notes or in context.electrochemistry.notes. Titles of cited works are not searched. Declare context.modulation when this record's measurement was driven periodically: without it, every machine reading the record treats each setpoint as the condition of the whole run. If the word describes a preparation step (pulsed laser deposition), an instrument part (an optical chopper) or another work, keep the record as it is. |
| `PRODUCT_NOT_IN_VOCABULARY` | info | The product in a faradaic_efficiency, partial_current_density or production_rate name is not in descriptors.faradaic_efficiency_products. It was read as a molecular formula (production_rate.CO2) or as a group by carbon number (C5plus, C2_C4), and accepted; the note says which. It names a listed product with the same atoms (urea for CH4N2O), and asks for the ion when the formula can also be one (NO2 for NO2-). |
| `SOLID_PIECE_FILED_AS_LAYER` | info | The sample name describes one bare foil, wire, rod, plate or disk, and sample_form is film or powder. A bare piece is bulk_solid; film is right when the material studied is a layer on it. An information note, because the stored ones were filed before bulk_solid existed. |
| `SPECIES_NOT_IN_VOCABULARY` | info | A supply species or mole-fraction key that is not in context.transport.species, or that is written as an alias ('carbon dioxide', 'CO3--') rather than its token. Aliases, a typeset minus, a phase label and an isotope prefix are read as the token; the note asks for the token so a query finds the record. An isotope label (13CO2) draws no note. |
| `TRANSPORT_FIELD_DEPRECATED` | info | A record that writes liquid_flow, streams or supply and still carries an earlier transport field (flow_mode, rotation_speed_rpm, feed, flow_mode_notes). Keep the new fields and remove the earlier ones, so the record says one thing. |
| `UNCERTAINTY_BASIS_NOT_IN_VOCABULARY` | info | uncertainty.basis is outside the canonical set (reported, digitization_estimate, assumed, propagated, method, exact, not_reported). Free-text bases cannot be filtered or compared across records. |
| `UNIT_NOT_IN_VOCABULARY` | info | A unit is not in the canonical unit vocabulary and is not a known alias. |
<!-- END GENERATED:validation-codes -->
