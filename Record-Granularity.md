
# What an ISAAC record is

One result, one record. Read this page before writing any record, by hand or with an agent; every other page assumes it.

<!-- BEGIN GENERATED:record-contract -->
*Generated from `data/record_contract.json` (version 2026-12-23.1). Agents receive the same contract from `GET /portal/api/contract`.*

## One record is one result

One record holds one result: one sample or one model, one measurement or one calculation, one set of conditions, the values that measurement or calculation produced, and the one work they come from. Several values from the same measurement stay together: three Faradaic efficiencies from one GC injection are one record, and a spectrum or a time series is a measurement.series inside one record.

| Kind | `record_domain` | Example |
|---|---|---|
| A catalytic activity, measured | `performance` | Faradaic efficiencies of a Cu electrode at -1.0 V vs RHE in a flow cell; the NH3 formation rate of a Ru catalyst at 673 K and 1 MPa |
| A structure or state, measured | `characterization` | The Cu K-edge XANES of the as-prepared catalyst; its XRD lattice parameter |
| A calculation | `simulation` | The CO adsorption energy on Cu(100) with PBE; a simulated XANES spectrum |

## Deciding what goes in one record

1. For each value you want to store, answer four questions: which work measured or computed it; on which sample or model; by which technique; under which conditions. For a computed value, the technique is the method this result's methods write-up names: the code, and the functional or other level of theory (a wavefunction method, a force field), with a dispersion or solvation correction when the write-up applies one to this result. Never take them from another calculation, a citation or a software default. For an experiment, the conditions include the temperature, pressure, feed or electrolyte, potential or current, and the cell or reactor that the source states.
2. The work that measured or computed a value is its source. If the text in front of you reports a value from other work (a review, a benchmark table, an introduction, or the answer of a search or question-answering tool), open that work and build the record from it. Cite the document you started from with relation 'reference'. A tool's answer is never a source, and a value you cannot read in the work itself is not recorded. An asset's sha256 is the SHA-256 of the bytes its URI returns. A paper cited by its DOI takes 'not_available_literature_source', even when you hold a PDF or a text extract of it. Any other resource you do not hold, or cannot hash, takes 'not_available'. Never zeros. A URI may need sign-in (a file server, object store or shared file system the record's readers can open); a path that exists only on the writing machine is no asset.
3. Values with the same four answers go in one record. A different answer to any of the four starts a new record. For a calculation, the model is the whole computed system: a different adsorbate, site or coverage is a different model and a new record (CO, H and O adsorbed on Pd(111) are three records). A step is a result, and its own record, when the work reports its output (a number, a trace or a spectrum, in the text, a figure, a table or the supporting information) or, for lab data, when a value is derived from it as an outcome; a value used only to correct another result is not an outcome. Any other step run on the same specimen in the same setup (an unreported pre-conditioning or activation hold, a post-test hold) is part of a measurement's protocol: store its trace once, as a series in the record of the next measurement on that specimen, or of the one before when none follows, never in both; in measurement.series[].conditions give its role (pre_test or post_test), its technique and every condition in which it differs from the record's context (control mode, setpoints with their scale, duration; for a sweep its limits, scan rate and cycle count); list the series in the order they were run. system.technique and context stay those of the result; a protocol step never changes them. A step that recorded no trace is described in context.electrochemistry.notes when it is electrochemical and otherwise, like a treatment that prepares the sample (annealing, a reduction in H2, a purge), in sample.material.notes; a value a step gives only to correct the result goes where the schema holds it (a resistance used for iR correction in context.electrochemistry.ir_compensation.cell_resistance_ohm).
4. A measured value and a computed value are two records, even when one source reports both. Link them only with a relation the source states (Links). When the source explicitly assigns one as the other's control, reference or baseline, the record that uses it carries intended_comparison_target to it. A value the source says was computed from the other result carries derived_from. A calculation made to test the measurement carries validates when the source reports agreement and invalidates when it reports disagreement. "Consistent with" is not agreement. A calculation that only explains a measurement takes no link.
5. A comparison between samples is one record per sample, each with its own absolute value. Samples shown side by side take no link. When the source explicitly assigns one sample as the control, reference or baseline of another, the record that uses it carries intended_comparison_target to it, with that passage in notes. A baseline this work measured is its own record, and the link to it stays. A baseline value this work quotes from other work is never this work's result: build that record from the work that measured it (step 2) and link to it; if you cannot build it, omit that link. Either way, the samples this work measured keep their records. A factor, a ratio against another sample, or a sentence is never the value.
6. A statement without a value of its own (a trend, a mechanism, a conclusion) is not an evidence record. Store the values it rests on.
7. State each condition as the source states it, and never fill one with a default. A temperature the source does not give is temperature_K null with temperature_basis 'not_reported'; 'room temperature' in the source is 298.15 K with temperature_basis 'room_temperature'. Other conditions the source does not give are not_reported where the vocabulary offers it, the form of the sample, the source of its material, the environment and the technique among them. A hold whose potential or current the source does not give keeps that setpoint null with setpoint_basis 'not_reported', and a range or a list the source gives goes in the notes. not_reported means this work never states the value: search the whole work (text, methods, tables, figure captions, footnotes and supporting information) before writing it. It is for a source you cannot ask: for your own data, ask whoever made the sample or the measurement. Each such gap draws a warning that stays with the record; keep it, and never replace it with a likely value. A calculation's temperature belongs to its method. Only an electronic energy with no thermal correction, or a 0 K enthalpy that adds only the zero-point energy, takes temperature_K 0, and only when the source states no other temperature. Molecular dynamics, Monte Carlo and microkinetic results, and free energies, take the temperature the source states; if it states none, temperature_K is null with temperature_basis 'not_reported', never an assumed 298.15 K. This rule is for calculations only.
8. Descriptor names, units and the keys of system.configuration are open: when the vocabulary has no entry, write the source's own term, and the validator accepts it with an information note. Every other controlled field takes one term from a fixed list (GET /portal/api/ontology lists them all). Never write a nearby term. When an optional field has no right term, leave it out and name the gap in the notes. When a required field has none, the record waits for the term: propose it with POST /portal/api/vocabulary/proposals (section, category, term, and what it means) or in the portal's Ontology Editor, and store the record once it is added; GET /portal/api/vocabulary/proposals shows the decision. Report each waiting result with the records you deliver: its value, the field and the term it waits for. Never drop it silently.
9. Every X-ray absorption, emission and photoelectron spectrum states how its energy axis was aligned and calibrated in measurement.energy_axis, whatever it is used for: its status (as_recorded, aligned, absolute_calibrated or not_reported); for a measured spectrum, how it was detected; and, when calibrated, what the axis was aligned to: the standard, the feature with the definition that locates it, the energy that feature was set to (the convention the work used; ISAAC privileges none, and the value is never replaced with another convention's), where that value comes from when the work states it, and the shift applied. For a measured spectrum this is the instrument's calibration, with how the standard was measured. For a computed series it is a choice, and the record still states the feature with its definition, the set value and the shift ("the first inflection of computed Cu metal, the maximum of the first derivative of its normalized spectrum, set to 8979.0 eV, with a shift of +8811.7 eV"), and why when the work says; nothing about measuring a standard applies. A computed spectrum has no energy on the experimental scale of its own, so an edge or peak energy in eV means something only with the calibration that placed it: write that calibration as the source states it. When the whole source does not state it, store the value as the source gives it, with status not_reported. The same holds for a measured spectrum. A photoelectron spectrum's standard is the line or edge its binding energies were finally set to (adventitious carbon, C 1s, at the energy the work used; the Fermi edge at 0); how the spectrometer itself was calibrated goes in calibration.notes. A shift against a reference compound (edge_shift, kind differential, with relative_to) needs no calibration: store it too when the source gives one. A computed spectrum states its transition operator in computation.spectroscopy.transition (dipole, dipole_quadrupole, or momentum_transfer for X-ray Raman scattering); momentum_transfer means system.technique XRS, whatever the code's run label says, and the other two keep the absorption technique the work names. An XRS spectrum, computed or measured, states its momentum transfer in inverse angstrom, with the value as written beside it when the source writes one. A Bethe-Salpeter (BSE) series also states its gauge: the anchor record and its core offset, and this run's functional with its U, magnetic state, and screening and core-hole settings; other method families omit the gauge.
10. A number says what it refers to. Beside many values stands a choice that moves them by tens of percent or by a factor, and the name and the unit do not show it: which average a particle size is, the adsorption stoichiometry behind a dispersion, the amplitude factor behind a coordination number, the site a turnover frequency counts, the constant behind an active area, the compound a chemical shift is relative to. Write it in the descriptor's conventions, in the source's words. The table descriptors.conventions of the vocabulary lists the keys and the quantities that need them. No convention is preferred, and a value is never converted from one to another. When the whole source does not state it, write 'not_reported'; never the usual choice. A source that prints only 'mean size' does not say which mean.
11. A calculation you ran carries what it takes to run it again. The small text files the code read (the structure, the input deck, the k-points) travel in full: as the asset's content, copied unchanged from a file you hold (up to 100 kB, sha256 the hash of that text), or at a public uri (https, or a DOI). Never retype, complete or cut a file; when you cannot include one, name the gap in the asset's notes. computation.method states the code and its version and each pseudopotential's library, version and label; a licensed file (a VASP POTCAR) is attached with redistribution: restricted, named and checksummed, never copied, and nothing holding credentials is copied. A calculation that reads another (a spectrum on a ground state, a step after a relaxation) links to that calculation's record with derived_from, and that record carries its own inputs. A value that is not a raw output names its post-processing in measurement.processing. Large outputs stay at their uri. A calculation taken from a paper cites the paper instead.
12. A sweep (CV, LSV) has no single potential. Declare control_mode 'potentiodynamic' and the sweep in context.electrochemistry: sweep_type (cyclic or linear, whatever technique recorded the data), the window potential_lower_V and potential_upper_V on potential_scale (null for a limit the source does not state), potential_start_V and initial_sweep_direction when the source gives them, scan_rate_mV_s, n_cycles for a cyclic sweep (the number of cycles this protocol ran, never the cycle a file holds; cycles run before it, such as a durability test, are the sample's history), and sweep_values_basis. Leave potential_setpoint_V out. Keep potential_vs_RHE with value_V null, its rhe_basis the trust tier of the potentials on RHE, the window on RHE in lower_V and upper_V, and, when this record converted the potentials (a derived tier), the conversion with input_path naming the swept potential. State each value read off the sweep at its point in the descriptor's at (a current_density at potential_V_RHE, an electrode_potential or an overpotential at current_density_mA_cm2), on a cyclic sweep with its branch (sweep_branch: anodic, cathodic, branch_mean for the current-averaged curve, or not_reported) and, when cycles differ, with cycle_number. A spectrum taken during a sweep carries the same keys in its series' conditions. The potential and current where the scan ended describe the acquisition and stay in the raw file; a value the source reports as a result at that point is a read-out located there like any other. A sweep has no steady state: a total current density at a point is current_density and a potential at a point is electrode_potential, located by at on a sweep or by at.time_s in a hold; the steady value of a hold is steady_state_current_density or steady_state_potential.
13. How each reactant reached the catalyst is a condition: state it in context.transport. Give how each liquid moved (liquid_flow; mode none for a compartment with no liquid), what entered from outside (streams, with stream_id, where it entered and the composition as the source writes it), and, for each species that matters, one supply entry per route: its role (reactant, intermediate, atmosphere or carrier), its source (with stream_id for an inlet), its path and its arrival_phase at the catalyst (gas; dissolved for any solute; liquid only for the liquid itself, such as water as the solvent), its side when the device has two electrodes, and a measured or stated concentration apart from any estimate. Write not_reported where the source is silent, and source none, with no path, for a control run without the reactant. A stored record is not sent again only to add not_reported: write it in a record you are creating, or in an edit you send because the source states something the record lacks. A gas bubbled through the liquid in the cell during the measurement is sparged_in_cell; one bubbled only before it, or 'X-saturated' with no more detail, is presaturated_liquid. A gas-saturated electrolyte that is circulated through the cell is a closed loop: the gas is bubbled into a reservoir and the liquid is pumped through the cell and back, so the stream enters the reservoir, liquid_flow is recirculating and the path is presaturated_liquid. A gas present but not consumed, such as O2 saturating the electrolyte of an OER, is atmosphere, never a reactant. A route through a porous electrode needs a porous electrode: a catalyst on a gas-diffusion layer is electrode_type GDE. Do not write flow_mode, rotation_speed_rpm, feed or flow_mode_notes on a new record; they never state a route.

## What is never a record

Each of these has reached the repository, and each loses what a reader needs to use the number. An error rejects the upload. A hold warning keeps the record private until a corrected version passes without hold warnings. Any other warning is accepted: follow its text, which may tell you to keep a value as not_reported. Most of these checks read words and strings, so many of them only warn: a legitimate record can look like one of these patterns (a particle size range, a facet label, a paper cited with its SI).

| Stored as | Why it fails | The ISAAC form | Flagged by the validator as |
|---|---|---|---|
| A whole paper in one record | Several catalysts at several conditions in one record cannot be queried | One record per sample, measurement and condition | `DUPLICATE_DESCRIPTOR_NAME` (error), `QUALIFIER_NOT_A_PRODUCT` (hold) |
| A survey, review or benchmark across studies | No sample, no condition and no single measurement stand behind the number | One record per original result, built from the original paper | `SAMPLE_NOT_ONE_MATERIAL` (hold), `MULTIPLE_SOURCES` (hold) |
| A value the source quotes from another paper | The measurement belongs to the other paper | A record of the other paper, built from that paper | `SAMPLE_NAME_CITES_A_PAPER` (hold) |
| A conclusion or a mechanism | A claim interprets results | No record; store the measurements it rests on | `SENTENCE_AS_VALUE` (hold) |
| A series, a range or a factor written as text ('4.06, 8.03, 9.24'; 'sixfold') | A string cannot be compared, filtered or plotted | measurement.series, separate records, or each sample's own value | `NUMBER_AS_TEXT` (warning) |
| A comparison with another sample stored as a value | The number means nothing without the other sample's own value | One record per sample, each with its own absolute value; a link only where the source explicitly assigns one sample as the other's control, reference or baseline | not checked yet |
| An activity, a characterization and a calculation in one record | Three kinds of result share one set of fields | Three records; a link only where the source states a relation between two of them | not checked yet |
| A reactor or cell test stored as ex_situ | Performance is measured while the reaction runs | context.environment operando when a rate, a current or the products of the running reaction were measured; a measurement outside the reaction, or one of which the source does not let you tell, is a characterization record | `PERFORMANCE_EX_SITU` (hold) |
| A calculation filed as a measurement | A computed number would be compared as if it were measured | system.domain computational, a model sample, computation.method | `DOMAIN_INCONSISTENT` (error), `COMPUTATION_ON_MEASUREMENT` (warning) |
| 'The authors' or 'unknown' as the producer | It names no one, and the independence of two results is judged by who produced them | The group as printed in the source: the PI's name plus 'group'. Outside the literature, a producer that truly cannot be named (anonymized or industrial data) is not_reported | `PRODUCED_BY_MISSING` (error), `PRODUCED_BY_UNNAMED` (warning) |
| A vocabulary term known to be wrong | Every query on that field returns a false match | Use the exact term. If none fits, leave an optional field out and name the gap in the notes; for a required field, propose the term and store the record once it exists | `VOCABULARY_SUBSTITUTION` (hold) |

## Submitting records

1. Validate every record with POST /portal/api/validate before submitting it. Its outcome says what a submission would do: publish, hold or reject.
2. Fix every error. Errors reject the upload (HTTP 400), and each one names its fix.
3. Fix every hold warning. A record that carries one is stored privately and not published (HTTP 409, reason held). It is not visible to anyone else, in search results, or to discovery agents. Send a corrected version without hold warnings with POST or PUT, and it is published. Stop a batch at the first held record, fix the cause in your pipeline, then continue.
4. Read every other warning. Records with other warnings are accepted; each warning flags a pattern on this page: fix the record, or keep it as it is only when you have checked that the warning does not apply.
5. Submit with POST /portal/api/records and read the whole response: 201 published, 409 held or held_backlog, 400 rejected.
6. Check GET /portal/api/records/held and GET /portal/api/records/attention from time to time. They list your held records, your stored records that no longer meet the current rules, and the warnings your stored records carry. Send a new version only when the source states a value the record lacks or contradicts; a warning that stays is an accepted outcome, and a usual value written to remove one is an error in the record.

## Worked examples

Each example is a complete record that passes the validator; CI checks every one on every change.

- **A laboratory measurement of catalytic activity**: [co2rr_performance_record.json](https://isaac.slac.stanford.edu/portal/api/examples/co2rr_performance_record.json)
- **A cyclic voltammogram: the window on its reference scale and on RHE, the cycles, and values read at a point on a named branch and cycle, with no single potential**: [oer_cyclic_voltammetry_record.json](https://isaac.slac.stanford.edu/portal/api/examples/oer_cyclic_voltammetry_record.json)
- **A foil in a non-aqueous cell, with a silver wire calibrated to the scale its potentials are given on**: [nonaqueous_foil_calibrated_wire_record.json](https://isaac.slac.stanford.edu/portal/api/examples/nonaqueous_foil_calibrated_wire_record.json)
- **An ex situ spectrum of a material**: [ex_situ_xanes_cuo2_record.json](https://isaac.slac.stanford.edu/portal/api/examples/ex_situ_xanes_cuo2_record.json)
- **A calculation**: [dft_neb_evidence_record.json](https://isaac.slac.stanford.edu/portal/api/examples/dft_neb_evidence_record.json)
- **A value first read in a review, recorded from the original paper that measured it**: [literature_original_paper_rate_record.json](https://isaac.slac.stanford.edu/portal/api/examples/literature_original_paper_rate_record.json)
- **One paper, two catalysts: one record each, and a link only because the source names one as the reference**: [literature_paper_catalyst_a_record.json](https://isaac.slac.stanford.edu/portal/api/examples/literature_paper_catalyst_a_record.json), [literature_paper_catalyst_b_record.json](https://isaac.slac.stanford.edu/portal/api/examples/literature_paper_catalyst_b_record.json)
- **One paper, a measurement and a calculation: two records**: [literature_paper_catalyst_a_record.json](https://isaac.slac.stanford.edu/portal/api/examples/literature_paper_catalyst_a_record.json), [literature_paper_calculation_record.json](https://isaac.slac.stanford.edu/portal/api/examples/literature_paper_calculation_record.json)
- **A computed spectrum placed on the experimental energy scale through its series' anchor and a standard**: [ocean_xas_calibrated_record.json](https://isaac.slac.stanford.edu/portal/api/examples/ocean_xas_calibrated_record.json)
- **A computed X-ray Raman (XRS) spectrum: the momentum-transfer operator, |q| in inverse angstrom and as written, the inputs inline**: [ocean_xrs_record.json](https://isaac.slac.stanford.edu/portal/api/examples/ocean_xrs_record.json)
<!-- END GENERATED:record-contract -->

## Record granularity: one measurement, one record


## The rule

**Every ISAAC evidence record describes exactly one sample, in one context (one set of conditions), with one set of measured outcomes.** For an electrochemical measurement the context is a specific cell, potential, and electrolyte; for an ex-situ spectrum (XRD, XPS, XAS) the context may be as simple as `environment: ex_situ` with no cell at all.

If two measurements whose results the work reports differ in any of these, they are two records. A step with no result of its own belongs to a measurement's record ([Multi-step protocols](#multi-step-protocols)).

| Different... | Same record? |
|---|---|
| Sample / material (Cu vs Cu-Au, BiOBr vs BiOCl) | No → two records |
| Technique of a reported result (XRD vs XAS on the same powder) | No → two records |
| Environment (ex_situ vs operando) | No → two records |
| (Electrochemistry) Potential of a reported result (-0.8 V vs -1.0 V) | No → two records |
| (Electrochemistry) Cell architecture (flow cell vs H-cell) | No → two records |
| (Electrochemistry) Electrolyte (KHCO3 vs KOH) | No → two records |
| Time point within a stability test | Yes → one record with `measurement.series` array |
| A step with no result of its own (an unreported pre-conditioning or activation hold, a post-test hold) | Yes → one series in the next measurement's record (the one before when none follows; never both), its role and conditions in `measurement.series[].conditions` |
| Product (FE_H2 vs FE_C2H4 at the same condition) | Yes → multiple descriptors in one record |
| Replicate measurement (same sample, same condition) | Yes → average and put uncertainty, OR two records linked with `replica_of` |

## Multi-step protocols

A measurement is often one step of a sequence run on the same specimen in the same setup: a pre-conditioning hold,
then a voltammogram; a constant-current test, then a short hold at a lower potential. A step is a result, and its own
record, when the work reports its output (a number, a trace or a spectrum, in the text, a figure, a table or the
supporting information) or, for lab data, when a value is derived from it as an outcome. A value used only to
correct another result is not an outcome. Any other step is part of the protocol of a measurement:

- Store its trace once, as a series in the record of the next measurement on that specimen. When no measurement
  follows, store it in the record of the one before. Never copy it into both.
- In the series' `conditions`, give `role` (`pre_test` or `post_test`, relative to that record's measurement),
  `technique`, and every condition in which the step differs from the record's `context`, with the spellings of
  [Measurement](Measurement.md): `control_mode`, the setpoint as the source states it (`potential_setpoint_V` with
  `potential_scale`, or `current_setpoint_mA_cm2`), `duration_s`, and for a sweep its limits, scan rate and cycle
  count.
- List the series in the order they were run. `system.technique` and `context` stay those of the result; a protocol
  step never changes them.
- A step that recorded no trace is described in `context.electrochemistry.notes` when it is electrochemical, and
  otherwise, like a treatment that prepares the sample (annealing, a reduction in H2, a purge), in
  `sample.material.notes`. A value a step gives only to correct the result goes where the schema holds it: a
  resistance from impedance used for iR correction is `context.electrochemistry.ir_compensation.cell_resistance_ohm`.

Fifty activation cycles before a linear sweep, none of them reported: a `pre_test` series in the sweep's record. A
stability test and a CV whose ECSA is reported: two records. A spectrum taken between two potential steps and shown:
its own record. A constant-current OER test followed by a one-second hold at 0.15 V vs Ag/AgCl, with nothing after
it on that spot: one record with `system.technique: chronopotentiometry` and two series.

```text
"measurement": {"series": [
  {"series_id": "cp_trace",
   "independent_variables": [{"name": "time", "unit": "s", "values": [0.15, 0.50, 1.00]}],
   "channels": [{"name": "potential", "role": "measured_response", "unit": "V_ref", "values": [0.565, 0.569, 0.586]}]},
  {"series_id": "post_test_hold",
   "conditions": {"role": "post_test", "technique": "chronoamperometry", "control_mode": "potentiostatic",
                  "potential_setpoint_V": 0.15, "potential_scale": "Ag/AgCl", "duration_s": 1.0},
   "independent_variables": [{"name": "time", "unit": "s", "values": [0.1, 0.2, 0.3]}],
   "channels": [{"name": "current", "role": "measured_response", "unit": "A", "values": [-7.5e-5, -6.0e-5, -5.1e-5]}]}
]}
```

## Why

ISAAC records are atomic, queryable, comparable units. The AI agent and analysis pipelines all query in this form. An electrochemistry query:

```
GET records WHERE
    sample.material.formula == "Cu-Ag" AND
    context.reaction.name == "CO2RR" AND
    context.electrochemistry.cell_type == "flow_cell" AND
    context.electrochemistry.potential_setpoint_V BETWEEN -1.15 AND -1.05
```

A plain-spectrum query of an arbitrary material works the same way:

```
GET records WHERE
    system.technique == "XRD" AND
    sample.material.formula == "TiO2" AND
    context.environment == "ex_situ"
```

If you pack three catalysts × five potentials into one record with descriptor names like `peak_FE_C2H4_BOB_at_-1.0V`, that query returns nothing. The data is in the database but is invisible.

## Worked example — the BiOBr/BiOI/BiOCl paper

The paper (Yang et al., Nat. Catal. 2023, DOI 10.1038/s41929-023-01008-0) reports CO2RR on three catalysts (BOB, BOI, BOC) at five potentials each in a flow cell, plus XANES characterization of the as-prepared materials.

### Wrong: one record per paper

```
sample.material.name: "BiOX nanoplatelets (X = Br/Cl/I)"
descriptors.outputs[0].descriptors:
  - name: peak_FE_HCOO_BOB, value: 90, unit: percent, at: {potential: -1.0}
  - name: peak_FE_HCOO_BOI, value: 82, unit: percent, at: {potential: -1.0}
  - name: peak_FE_HCOO_BOC, value: 79, unit: percent, at: {potential: -1.0}
  - ... 12 more
```

This record packs 3 samples × 5 potentials + XANES into one entity. It cannot be queried.

### Right: 15 performance records + 5 characterization records

```
Record 1: 01...A
  sample.material.name: "BiOBr nanoplatelets (BOB)"
  context.electrochemistry.potential_setpoint_V: -0.8
  descriptors:
    faradaic_efficiency.HCOO: 0.62 fraction
    partial_current_density.HCOO: -40 mA/cm2

Record 2: 01...B
  sample.material.name: "BiOBr nanoplatelets (BOB)"
  context.electrochemistry.potential_setpoint_V: -0.9
  descriptors:
    faradaic_efficiency.HCOO: 0.78 fraction
    ...

... 13 more records (BOB at -1.0, -1.1, -1.2; BOI at -0.8 through -1.2; BOC at -0.8 through -1.2)

Record 16: XANES on BOB (record_type: evidence, record_domain: characterization, no potential)
Record 17: XANES on BOI
Record 18: XANES on BOC
Record 19: XANES on Bi metal reference
Record 20: XANES on Bi2O3 reference
```

Each record is one node in a graph. What joins them is what the source states ([Links](Links)):

- BOB at -0.8 V and BOB at -0.9 V: one electrode measured at both potentials is one specimen, so both records carry its `sample_id` and need no `same_sample_as`. When the records cannot share one identifier (the source gives none, the identifiers already differ, or the other record cannot be edited), one record carries `same_sample_as` to the other, with the passage that establishes the identity in `notes`. A fresh electrode for each potential is a different specimen: no `same_sample_as`, and a link only for a relation the source states.
- The BOB XANES record and the BOB performance records share a material and a batch, which is not a relation. If the source measured the XANES on one of those electrodes, the records share that electrode's `sample_id`. If the source made one specimen from another, only the record of the produced specimen is `derived_from`, pointing to its immediate parent.
- The XANES records of BOB, BOI and BOC link to the Bi metal and Bi2O3 records with `intended_comparison_target` only where the source assigns those spectra as their comparison references. A standard used to calibrate a measurement is `calibration_of`, written on the standard's record. BOB, BOI and BOC shown side by side in one figure are not linked: a shared figure is not a stated relation.

## When `measurement.series` is the right answer

Use a series **inside one record** only when the data points share sample identity AND condition identity AND differ only in an independent variable that is normally swept within one experimental run:

- A spectrum (single sample, single condition, photon energy swept) — e.g. an XAS scan across an absorption edge
- A diffraction pattern (single sample, single condition, scattering angle swept)
- A chronoamperometry time series: `independent_variables: [{name: "time", values: [0, 60, 120, ...]}]`
- A polarization curve at fast sweep (single sample, single electrolyte, voltage swept continuously)
- An EIS Nyquist plot (single sample, single condition, frequency swept)

Do NOT use a series for:
- Multiple discrete potentials with separate measurements at each (those are separate records)
- Different catalysts (those are separate records)
- Different cells or electrolytes (those are separate records)

The one exception to condition and technique identity is a protocol step with no result of its own: its trace is a series of the measurement's record with its own `conditions` ([Multi-step protocols](#multi-step-protocols)).

## When `at:` sub-fields are allowed

For genuinely orthogonal conditions within a series, and for the point on a sweep at which a value was read (the read-out keys), only with controlled-vocabulary keys (see [Controlled-Vocabulary](Controlled-Vocabulary.md)). Forbidden uses:

- `at.catalyst`: use separate records
- `at.potential_V`: a record held at one potential states it in context; separate holds are separate records (or use the IV array in `measurement.series`). A value read off a sweep is different: it states its point in `at.potential_V_RHE` (see [Descriptors](Descriptors.md)).
- `at.electrolyte`: use separate records

## Heuristic test

If you cannot give your record a one-sentence title naming exactly one sample, one technique/context, and one outcome set, it is not granular enough. Split it. For electrochemistry the title is usually **"{Material} at {potential} V vs RHE in {electrolyte} ({cell})"**; for a spectrum it is **"{Material}, {technique} ({environment})"**.

Good titles:
- "BiOBr at -1.05 V vs RHE in 1 M KHCO3 (flow cell)"
- "BiOBr nanoplatelets, Bi L3-edge XANES (ex situ, as-prepared)"
- "Cu(100) hollow-site OH adsorption energy (BEEF-vdW, 8-layer slab)"
- "2nm Cu nanoislands on Au at -1.1 V vs RHE in 0.1 M KHCO3 (flow cell)"

Bad titles:
- "BiOX nanoplatelets — full performance suite from Yang et al. 2023"
- "Cu(100) adsorption energies for OH and H at low/medium/high coverage"
