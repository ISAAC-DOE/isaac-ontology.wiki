
# What an ISAAC record is

One result, one record. Read this page before writing any record, by hand or with an agent; every other page assumes it.

## One record is one result

A record holds one sample (or one model), one measurement or one calculation, one set of conditions, the values that measurement or calculation produced, and the source they come from. It is one of three kinds:

| Kind | `record_domain` | Example |
|---|---|---|
| A catalytic activity, measured | `performance` | Faradaic efficiencies of a Cu electrode at -1.0 V vs RHE in a flow cell; the NH3 formation rate of a Ru catalyst at 673 K and 1 MPa |
| A structure or state, measured | `characterization` | The Cu K-edge XANES of the as-prepared catalyst; its XRD lattice parameter |
| A calculation | `simulation` | The CO adsorption energy on Cu(100) with PBE; a simulated XANES spectrum |

## What is never a record

Each of these has reached the repository, and each loses what a reader needs to use the number. An error blocks the upload; a warning is accepted and names the fix. Most of these checks read words and strings, so they warn: a legitimate record can look like one of these patterns (a particle size range, a facet label, a paper cited with its SI).

| Stored as | Why it fails | The ISAAC form | Flagged by the validator as |
|---|---|---|---|
| A whole paper in one record | Three catalysts at five potentials in one record cannot be queried (worked example below) | One record per sample, measurement and condition | `DUPLICATE_DESCRIPTOR_NAME` (error), `QUALIFIER_NOT_A_PRODUCT` (warning) |
| A survey, review or benchmark across studies ("Ru catalysts for NH3 synthesis, 100 studies") | No sample, no condition and no single measurement stand behind the number | One record per primary result, built from the primary paper | `SAMPLE_NOT_ONE_MATERIAL` (warning), `MULTIPLE_SOURCES` (warning) |
| A value the source quotes from another paper (sample "Pt/C (Author 2020)") | The measurement belongs to the other paper | A record of the other paper, built from that paper | `SAMPLE_NAME_CITES_A_PAPER` (warning) |
| A conclusion or a mechanism ("CO activation creates oxygen vacancies") | A claim is an interpretation of results | No record. Store the measurements behind the claim; the discovery platform reasons over them | `SENTENCE_AS_VALUE` (warning) |
| A series, a range or a factor written as text ("4.06, 8.03, 9.24"; "30-34"; "sixfold") | A string cannot be compared, filtered or plotted | `measurement.series`, or one value per condition with `at`; a factor is each sample's own value | `NUMBER_AS_TEXT` (warning) |
| A comparison with another sample ("rate 2.3 times that of catalyst B", `rate_enhancement_vs_catalyst_b`) | The number means nothing without catalyst B's own value | One record per sample with its absolute value, linked with `intended_comparison_target` | not checked yet |
| An activity, an XRD spacing and a DFT energy in one record | Three kinds of result share one set of fields | Three records, linked with `same_sample_as` or `derived_from` | not checked yet |
| A reactor or cell test stored as `ex_situ` | Performance is measured while the reaction runs | `context.environment` `in_situ` or `operando`; a measurement outside the reaction is a characterization record | `PERFORMANCE_EX_SITU` (warning) |
| A calculation filed as a measurement | A computed number would be compared as if it were measured | `system.domain` `computational`, a model sample, `computation.method` | `DOMAIN_INCONSISTENT` (error), `COMPUTATION_ON_MEASUREMENT` (warning) |
| "The authors" or "unknown" as the producer of a paper's result | It names no one, and the independence of two results is judged by who produced them | The group as printed in the paper: the PI's name plus "group". Outside the literature, a producer that truly cannot be named (anonymized or industrial data) is `not_reported` | `PRODUCED_BY_MISSING` (error) for literature, `PRODUCED_BY_UNNAMED` (warning) otherwise |
| A term known to be wrong ("literature_survey" submitted as technique "EIS") | Every query on that field returns a false match | Propose the right term (portal, Ontology Editor, "Propose a Change") and store the record once the term exists. Where the vocabulary offers `not_reported`, it is the honest value for what the source does not state | `VOCABULARY_SUBSTITUTION` (warning) |

## Records from the literature

Agents that build records from papers follow the same rule. A search tool that answers questions returns claims, comparisons and summaries, and a record built from an answer inherits them. So:

1. Find papers with any tool. The question you are working on chooses the papers; it never shapes the records.
2. Work one paper at a time, from the paper's own text: the article, its tables and its supplementary information. A tool's summary of a passage is not the passage.
3. List the paper's samples, the measurements or calculations it reports on each, and their conditions. Each combination is one record.
4. Copy each value with its unit from the passage that states it. A value the paper cites from elsewhere is not this paper's result.
5. When the vocabulary lacks the right term, stop and propose it. Never substitute a nearby term and never guess a value.
6. Validate every record before submitting it (`POST /portal/api/validate`) and fix the warnings as well as the errors; each names what to change.

## Record granularity: one measurement, one record


## The rule

**Every ISAAC evidence record describes exactly one sample, in one context (one set of conditions), with one set of measured outcomes.** For an electrochemical measurement the context is a specific cell, potential, and electrolyte; for an ex-situ spectrum (XRD, XPS, XAS) the context may be as simple as `environment: ex_situ` with no cell at all.

If two measurements differ in any of these, they are two records.

| Different... | Same record? |
|---|---|
| Sample / material (Cu vs Cu-Au, BiOBr vs BiOCl) | No → two records |
| Technique (XRD vs XAS on the same powder) | No → two records |
| Environment (ex_situ vs operando) | No → two records |
| (Electrochemistry) Potential (-0.8 V vs -1.0 V) | No → two records |
| (Electrochemistry) Cell architecture (flow cell vs H-cell) | No → two records |
| (Electrochemistry) Electrolyte (KHCO3 vs KOH) | No → two records |
| Time point within a stability test | Yes → one record with `measurement.series` array |
| Product (FE_H2 vs FE_C2H4 at the same condition) | Yes → multiple descriptors in one record |
| Replicate measurement (same sample, same condition) | Yes → average and put uncertainty, OR two records linked with `replica_of` |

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

Each record is one node in a graph. The `links` block connects them:

- BOB at -0.8V is `same_sample_as` BOB at -0.9V (same electrode, different potential)
- BOB performance records are `derived_from` the BOB characterization record (same starting material)
- BOB vs BOI vs BOC at the same potential are `intended_comparison_target` of each other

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

## When `at:` sub-fields are allowed

Only for genuinely orthogonal conditions within a series, and only with controlled-vocabulary keys (see [Controlled-Vocabulary](Controlled-Vocabulary.md)). Forbidden uses:

- `at.catalyst` — use separate records
- `at.potential_V` — use separate records (or use the IV array in `measurement.series`)
- `at.electrolyte` — use separate records

## Heuristic test

If you cannot give your record a one-sentence title naming exactly one sample, one technique/context, and one outcome set, it is not granular enough. Split it. For electrochemistry the title is usually **"{Material} at {potential} V vs RHE in {electrolyte} ({cell})"**; for a spectrum it is **"{Material}, {technique} ({environment})"**.

Good titles:
- "BiOBr at -1.05 V vs RHE in 1 M KHCO3 (flow cell)"
- "BiOBr nanoplatelets, Cu K-edge XANES (ex situ, as-prepared)"
- "Cu(100) hollow-site OH adsorption energy (BEEF-vdW, 8-layer slab)"
- "2nm Cu nanoislands on Au at -1.1 V vs RHE in 0.1 M KHCO3 (flow cell)"

Bad titles:
- "BiOX nanoplatelets — full performance suite from Yang et al. 2023"
- "Cu(100) adsorption energies for OH and H at low/medium/high coverage"
