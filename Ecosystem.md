# ISAAC Record Ecosystem

How records belong together, when two of them count as independent evidence, and an example of five records.

## How records belong together

| What the records share | Where a record states it | How to find the others |
|---|---|---|
| One physical specimen, or one identical model | the same `sample.sample_id`; a `same_sample_as` link when the two cannot carry one identifier | `GET /records/<id>/cluster?by=sample` |
| One paper, or one database collection | the DOI of the cited source, or the database entry, on an asset | `GET /records?study=<DOI>` |
| One group, one institution | `attribution.produced_by` | `GET /records?lab=...`, `GET /records?organization=...` |
| One facility and instrument | `system.facility`, `system.instrument` | `GET /records/<id>/cluster?by=setup` |
| One computational method | `computation.method` | `GET /records/<id>/cluster?by=method` |
| One sitting, under one calibration | `system.session.session_id` | SQL ([Query-API](Query-API)) |
| A relation the source states | `links` | `GET /records/<id>/neighbors` |
| A named set: a campaign, a dataset | `tags`, optional | SQL ([Query-API](Query-API)) |

All but the last two follow from fields a complete record carries anyway. Fill those fields the same way in every record, and nobody has to connect records by hand.

## When two records are independent evidence

Two results support a statement independently when they could be wrong for different reasons. Two records of one specimen, or two records taken in one session on one instrument under one calibration, are wrong together, so they count as one measurement however separately they are stored. Two calculations with the same code, functional and pseudopotentials share their errors in the same way. Results of one group share its methods and habits. A result from another group, on another specimen, with another technique, is worth much more, above all when it agrees.

The fields that let a reader judge this are `sample.sample_id` and the links `same_sample_as` and `replica_of`, `system.session`, `system.instrument`, `computation.method` and `attribution.produced_by`. A field left out does not make two results independent; it only hides that they may not be.

## An example of five records

This graph shows how five example records relate. Records of any domain (a plain ex-situ XRD/XPS spectrum, a characterization measurement, a performance run, or a simulation) are first-class nodes. A link is optional. Write one only when the source states that relation for these two records, and write it once, on the record the relation names ([Links](Links)). Every relation except `same_sample_as` has a direction. An isolated record is complete on its own.

The vocabulary defines five `record_domain` values in total: `characterization`, `performance`, and `simulation` appear below; `theory` and `derived` are equally first-class and simply do not happen to be in this example set.

### Example Knowledge Graph

```mermaid
graph TD
    %% Nodes: the two records of one electrode share its sample_id, which groups them without a link
    subgraph GDE["sample_id GDE-CuNP-2025-042: one electrode"]
        Operando["Operando XANES<br>(Char.)"]:::Char
        Co2rr["Flow Cell CO2RR<br>(Perf.)"]:::Perf
    end
    Sim["VASP Cu K-Edge<br>(Sim.)"]:::Sim
    ExSitu["Ex-Situ Cu2O<br>(Char.)"]:::Char
    Echem["RDE ORR Pt/C<br>(Perf.)"]:::Perf

    %% Links, each declared once
    Sim -->|intended_comparison_target:<br>same_absorber_edge| Operando
    Operando -->|intended_comparison_target:<br>shared_reference_state| ExSitu

    %% Styling
    classDef Char fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef Perf fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef Sim fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
```

### Record Identities

| Label | Domain | Record ID | Description |
| :--- | :--- | :--- | :--- |
| **Operando** | `characterization` | `01JFH7K2W6P1D9A3R4ZQ2M8T5V` | Cu Nanoparticles during CO2RR |
| **Flow Cell** | `performance` | `01JFH5Z0A3S9H2ZI5X9P6M4O0E` | Product distribution (FE) & Activity |
| **Simulation** | `simulation` | `01JFH8SIMXAS00000000000001` | Theoretical Cu K-edge Spectrum |
| **Ex-Situ** | `characterization` | `01JFH3Q8Z1Q9F0XG3V7N4K2M8C` | Cu2O Reference Standard |
| **RDE** | `performance` | `01JFH4X9Y2R8G1YH4W8O5L3N9D` | Pt/C reference benchmark — no links; a valid standalone record |

The operando XANES and the flow-cell run measured one electrode, so both records state its `sample_id` and need no `same_sample_as`. The link to the operando spectrum is on the simulation, because the simulation's source assigns that measured spectrum as its comparison baseline. The link to Cu2O is on the operando record, because its source assigns the Cu2O spectrum as its comparison reference. A standard used to calibrate a measurement would be `calibration_of`, written on the standard's record. The RDE record relates to none of them.
