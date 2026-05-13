
# Record Granularity — One Measurement, One Record

## The rule

**Every ISAAC evidence record describes exactly one sample, in one cell configuration, at one operating condition, with one set of measured outcomes.**

If two measurements differ in any of these, they are two records. Not one record with both inside.

| Different... | Same record? |
|---|---|
| Material (Cu vs Cu-Au, BiOBr vs BiOCl) | No → two records |
| Potential (-0.8 V vs -1.0 V) | No → two records |
| Cell architecture (flow cell vs H-cell) | No → two records |
| Electrolyte (KHCO3 vs KOH) | No → two records |
| Time point within a stability test | Yes → one record with `measurement.series` array |
| Product (FE_H2 vs FE_C2H4 at the same condition) | Yes → multiple descriptors in one record |
| Replicate measurement (same sample, same condition) | Yes → average and put uncertainty, OR two records linked with `replica_of` |

## Why

The whole point of ISAAC is that records are atomic, queryable, comparable units. The AI agent and analysis pipelines all query in this form:

```
GET records WHERE
    sample.material.formula == "Cu-Ag" AND
    context.electrochemistry.reaction == "CO2RR" AND
    context.electrochemistry.cell_type == "flow_cell" AND
    context.electrochemistry.potential_setpoint_V BETWEEN -1.15 AND -1.05
```

If you pack three catalysts × five potentials into one record with descriptor names like `peak_FE_C2H4_BOB_at_-1.0V`, that query returns nothing. The data is in the database but is invisible.

## Worked example — the BiOBr/BiOI/BiOCl paper

The paper (Yang et al., Nat. Catal. 2023, DOI 10.1038/s41929-023-01008-0) reports CO2RR on three catalysts (BOB, BOI, BOC) at five potentials each in a flow cell, plus XANES characterization of the as-prepared materials.

### Wrong: one record per paper

```
sample.material.name: "BiOX nanoplatelets (X = Br/Cl/I)"
descriptors.outputs[0].descriptors:
  - name: peak_FE_HCOOH_BOB, value: 90, unit: percent, at: {potential: -1.0}
  - name: peak_FE_HCOOH_BOI, value: 82, unit: percent, at: {potential: -1.0}
  - name: peak_FE_HCOOH_BOC, value: 79, unit: percent, at: {potential: -1.0}
  - ... 12 more
```

This record packs 3 samples × 5 potentials + XANES into one entity. It cannot be queried.

### Right: 15 performance records + 5 characterization records

```
Record 1: 01...A
  sample.material.name: "BiOBr nanoplatelets (BOB)"
  context.electrochemistry.potential_setpoint_V: -0.8
  descriptors:
    faradaic_efficiency.HCOOH: 0.62 fraction
    partial_current_density.HCOOH: -40 mA_cm-2

Record 2: 01...B
  sample.material.name: "BiOBr nanoplatelets (BOB)"
  context.electrochemistry.potential_setpoint_V: -0.9
  descriptors:
    faradaic_efficiency.HCOOH: 0.78 fraction
    ...

... 13 more records (BOB at -1.0, -1.1, -1.2; BOI at -0.8 through -1.2; BOC at -0.8 through -1.2)

Record 16: XANES on BOB (record_domain: characterization, no potential)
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

- A chronoamperometry time series: `independent_variables: [{name: "time", values: [0, 60, 120, ...]}]`
- A polarization curve at fast sweep (single sample, single electrolyte, voltage swept continuously)
- An EIS Nyquist plot (single sample, single condition, frequency swept)
- A spectrum (single sample, single condition, photon energy swept)

Do NOT use a series for:
- Multiple discrete potentials with separate measurements at each (those are separate records)
- Different catalysts (those are separate records)
- Different cells or electrolytes (those are separate records)

## When `at:` sub-fields are allowed

Only for genuinely orthogonal conditions within a series, and only with controlled-vocabulary keys (see `controlled_vocabulary_v2.md`). Forbidden uses:

- `at.catalyst` — use separate records
- `at.potential_V` — use separate records (or use the IV array in `measurement.series`)
- `at.electrolyte` — use separate records

## Heuristic test

If you cannot give your record a one-sentence title in the form **"{Material} at {potential} V vs RHE in {electrolyte} ({cell})"**, it is not granular enough. Split it.

Good titles:
- "BiOBr at -1.05 V vs RHE in 1 M KHCO3 (flow cell)"
- "Cu(100) hollow-site OH adsorption energy (BEEF-vdW, 8-layer slab)"
- "2nm Cu nanoislands on Au at -1.1 V vs RHE in 0.1 M KHCO3 (flow cell)"

Bad titles:
- "BiOX nanoplatelets — full performance suite from Yang et al. 2023"
- "Cu(100) adsorption energies for OH and H at low/medium/high coverage"
