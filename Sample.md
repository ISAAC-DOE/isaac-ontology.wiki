# Sample

## Purpose

The `sample` section describes **what is being measured**, independent of how, where, or why it is measured.  
It captures material identity, physical form, composition, and basic geometric characteristics that are intrinsic to the specimen.

The goal is to make the sample **unambiguously identifiable and comparable across records**, facilities, and measurement modalities.

---

## Scope

The `sample` object applies to:
- Ex situ standards and reference materials
- Operando and in situ systems
- Electrochemical electrodes and devices
- Literature-extracted materials
- Synthesized or commercially sourced materials

---

## Core components

### Material

Identifies the primary material being studied.

Typical fields:
- `formula` (e.g., `CuO2`, `Cu(OH)2`)
- `name` (optional, human-readable)
- `vendor` (for commercially sourced materials)
- `synthesis_reference` (for synthesized materials, optional)

Only the **minimum required information** should be included; detailed synthesis protocols belong elsewhere.

---

### Sample form

Describes the physical form of the specimen.

Examples:
- `pellet`
- `powder`
- `thin_film`
- `nanoparticles`
- `electrode`
- `gas_diffusion_electrode`

This field is intentionally descriptive rather than prescriptive.

---

### Composition

Used when the sample is a mixture, dilution, or composite.

Examples:
- Mass fractions for diluted standards
- Component ratios for composite electrodes
- Support–active material fractions

Composition should be expressed in a **quantitative and explicit** way whenever possible.

---

### Geometry

Captures simple geometric characteristics relevant to interpretation or reproducibility.

Examples:
- Pellet diameter
- Electrode geometric area
- Areal loading (e.g., mg/cm²)

Thickness is typically expressed via **areal density**, not absolute thickness, when relevant.

---

## What does NOT belong in `sample`

The following should **not** be included in the `sample` section:
- Beam angles or measurement geometry
- Instrument configuration
- Environmental conditions (temperature, atmosphere)
- Electrochemical operating conditions
- Data processing or analysis details

These belong in `measurement` or `context`.

---

## Design philosophy (v1.0)

- The `sample` object is intentionally **minimal**
- It should be sufficient to:
  - Identify the material
  - Distinguish it from similar records
  - Enable cross-record comparison
- Additional complexity can be introduced in later versions if needed

The guiding principle is:  
**describe the specimen, not the experiment.**
