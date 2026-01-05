# Sample Definition

## 1. Purpose and Scope

The **Sample Block** defines the physical or theoretical entity that is the subject of the record. It establishes the *identity* of the material system being investigated, strictly separated from the methods used to probe it or the conditions under which it exists.

This definition applies universally to:
*   **Physical Specimens**: (e.g., powders, pellets, electrodes, thin films).
*   **Computational Models**: (e.g., periodic slabs, isolated clusters, crystal unit cells).
*   **Literature Entities**: (e.g., materials described in a cited paper).
*   **Operando Components**: The material component (e.g., catalyst layer) situated within a working device or system. The Sample block does not describe the full system or environment.

## 2. Core Concepts: Identity vs. Realization

To reconcile physical and theoretical entities, the Sample block distinguishes between **Identity** and **Realization**.

### 2.1 Sample Identity ("The What")
The intrinsic definition of the material, independent of how it is prepared, measured, or modeled.
*   **Constraint**: Identity must not encode oxidation state, adsorbate coverage, electrochemical bias, or dynamic state. These properties belong in the **Descriptors** (if measured/derived) or **Context** (if setpoints).
*   **Clarification**: `material.provenance` may be provided to disambiguate the origin of the identity definition but does not change the chemical identity.
*   **Phases**: Phase is allowed in identity only when it is an intended defining polymorph label (e.g., "Anatase"). If phase can evolve under conditions, it should be represented as a descriptor (measured/derived) or captured as an explicit nominal/as-prepared label in the realized form.
*   *Concept*: What is this chemical substance?
*   *Scope*: Composition, Intrinsic Formula, Defining Phase.
*   *Example*: "Copper(II) Oxide", "CuO", "Pt/C Catalyst".

### 2.2 Sample Realization ("The Manifestation")
The specific form in which the identity is manifested for the purpose of the measurement or calculation.
*   *Concept*: How is this material presented to the probe?
*   *Scope*: Morphology, Geometry, Support, Model Type.
*   *Example (Physical)*: "Pressed pellet", "Nanoparticles on Carbon Paper", "Single Crystal".
*   *Example (Theoretical)*: "4x4 Slab Supercell", "13-atom Icosahedral Cluster", "Bulk Unit Cell".

## 3. The Sample Block Structure (Normative)

A valid Sample block must provide sufficient information to identify the material and understand its realized form.

### 3.1 Sample Identity Fields
*   **`material.name`**: (Recommended) Human-readable name of the substance (e.g., "Anatase TiO2").
    *   *Note*: Automated ingestion and theoretical models may not always have a stable human-readable name.
*   **`material.formula`**: (Required) Chemical formula or standardized composition string (e.g., "TiO2", "Pt/C").
    *   *Exception*: When no conventional single formula exists (alloys, supported catalysts, doped compositions), use a standardized composition string (e.g., "Pt/C", "NiFeOx") and ensure the intent is captured in `material.name`.
*   **`material.classification`**: (Optional) High-level classes (e.g., "Oxide", "Perovskite").
*   **`material.provenance`**: (Optional) Hint describing the origin of the material definition.
    *   *Semantics*: Distinguishes the source of the object (e.g. bought vs synthesized), not the method of study. Do not conflate with `record_domain`.
    *   *Values*: `commercial`, `synthesized`, `theoretical` (purely hypothetical construct), `literature`, `natural` (naturally occurring geological/biological/environmental specimen).

### 3.2 Sample Realization Fields
*   **`sample_form`**: (Required) The physical or logical form of the specimen.
    *   *Controlled Vocabulary*: `powder`, `pellet`, `film`, `monolith`, `liquid`, `gas`, `single_crystal`, `slab_model`, `cluster_model`, `unit_cell`.
*   **`composition`**: (Optional) For composite realizations, describing loading or support ratios.
*   **`geometry`**: (Optional) First-order geometric descriptors required to set up the problem or interpret the data (e.g., "nominal_thickness_nm", "nominal_particle_size_nm", "vacuum_gap").
    *   *Constraint*: Must be first-order inputs. Optimized structures, relaxed coordinates, or state-dependent geometric changes are **Assets** or **Computation Results**, not Sample geometry.

## 4. Computational Samples (Abstraction Rule)

In the `simulation` domain, the "Sample" is the **Model System** itself—conventionally defined by the input structure file (e.g., the POSCAR or initial XYZ coordinates).

*   **Identity**: Represents the chemical intent (e.g., "Cu(111) Surface with CO").
*   **Realization**: Represents the approximation strategy (e.g., "slab_model").
*   **Geometry**: Defines model constraints (e.g., supercell size, vacuum gap).

*Note*: The *Electronic Structure* (charge density, wavefunction) is the **Result** (Computation), not the **Sample**. The Sample is the atomic arrangement defined *before* the SCF cycle begins.

## 5. Sample vs. Record

*   **One Sample, Many Records**: A single unique physical sample or theoretical model geometry may be the subject of dozens of records (XAS, XRD, DFT, MD).
*   **Reference Relationship**: Records *reference* a sample identity. The Sample definition does not "contain" the records; rather, records contain a snapshot description of the sample they investigated.
*   **Local Definition**: The Sample block is a record-local description. It is not a globally registered or versioned object in the ISAAC schema. Identity consistency across records is achieved by convention and external registries, not by schema enforcement.

## 6. Prohibitions (What Does Not Belong)

The Sample block is strictly structural and identifying. It must not leak:

1.  **Synthesis Protocols**: "Calcined at 400C" is metadata for a Synthesis Record, not the Sample block. (Use `material.provenance` or link to a synthesis record).
2.  **Measurement Conditions**: `Temperature`, `Pressure`, `Applied Bias` belong in the **Context** block.
3.  **Simulation Parameters**: Basis sets, functionals, and cutoffs belong in the **Computation Method** block.
4.  **Device Details**: The cell, electrolyzer, or beamline setup belongs in the **Device** or **System** block.
