# ISAAC Record Ecosystem

This graph shows the typed links between five example records. Records of any domain — a plain ex-situ XRD/XPS spectrum, a characterization measurement, a performance run, or a simulation — are first-class nodes; links (`same_sample_as`, `intended_comparison_target`, `derived_from`) are a reciprocal enrichment layer, not a requirement. An isolated record is complete on its own.

The vocabulary defines five `record_domain` values in total: `characterization`, `performance`, and `simulation` appear below; `theory` and `derived` are equally first-class and simply do not happen to be in this example set.

## Example Knowledge Graph

```mermaid
graph TD
    %% Nodes
    Operando["Operando XANES<br>(Char.)"]:::Char
    Co2rr["Flow Cell CO2RR<br>(Perf.)"]:::Perf
    Sim["VASP Cu K-Edge<br>(Sim.)"]:::Sim
    ExSitu["Ex-Situ Cu2O<br>(Char.)"]:::Char
    Echem["RDE ORR Pt/C<br>(Perf.)"]:::Perf

    %% Links
    Operando -->|same_sample_as:<br>shared_material_batch| Co2rr
    Co2rr -->|same_sample_as:<br>shared_material_batch| Operando
    
    Operando -->|intended_comparison_target:<br>same_absorber_edge| Sim
    Sim -->|intended_comparison_target:<br>same_absorber_edge| Operando
    
    Operando -->|intended_comparison_target:<br>shared_reference_state| ExSitu

    %% Styling
    classDef Char fill:#e1f5fe,stroke:#01579b,stroke-width:2px;
    classDef Perf fill:#e8f5e9,stroke:#2e7d32,stroke-width:2px;
    classDef Sim fill:#f3e5f5,stroke:#4a148c,stroke-width:2px;
```

## Record Identities

| Label | Domain | Record ID | Description |
| :--- | :--- | :--- | :--- |
| **Operando** | `characterization` | `01JFH7K2W6P1D9A3R4ZQ2M8T5V` | Cu Nanoparticles during CO2RR |
| **Flow Cell** | `performance` | `01JFH5Z0A3S9H2ZI5X9P6M4O0E` | Product distribution (FE) & Activity |
| **Simulation** | `simulation` | `01JFH8SIMXAS00000000000001` | Theoretical Cu K-edge Spectrum |
| **Ex-Situ** | `characterization` | `01JFH3Q8Z1Q9F0XG3V7N4K2M8C` | Cu2O Reference Standard |
| **RDE** | `performance` | `01JFH4X9Y2R8G1YH4W8O5L3N9D` | Pt/C reference benchmark — no links; a valid standalone record |
