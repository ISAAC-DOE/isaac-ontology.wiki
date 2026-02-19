# System Definition v1.0

## 1. Definition and Scope

### 1.1 Definition
The **System Block** describes the non-semantic infrastructure—experimental, computational, or facility-based—that enabled the creation of the record. It answers the question: *With what infrastructure was this record produced?*

### 1.2 Separation of Concerns
The System block captures the **infrastructure used to execute the record**, distinct from the scientific content:
*   **Not Sample**: Does not describe the material or specimen (Identity).
*   **Not Context**: Does not describe the thermodynamic or environmental conditions (State).
*   **Not Measurement**: Does not describe the observed signals (Response).
*   **Not Assets**: Does not contain the raw files or data objects (Evidence).

**Normative Rule**: If removing the System block does not change the scientific meaning or validity of the record's claims, then the information belongs in System. If removal would render the record scientifically ambiguous (e.g., removing temperature), it belongs in Context.

## 2. Normative Object Structure

The System block structure is strictly defined. Ad-hoc fields are prohibited.

**Validation Rule**: A valid System block must include `system.domain` and at least one of `system.facility` or `system.instrument`. `system.configuration` is optional.

### 2.1 `system.domain`
*   **Type**: Enum
*   **Values**:
    *   `experimental`: Physical data acquisition.
    *   `computational`: Simulated or theoretical calculation.
    *   `empirical`: Knowledge-based data acquisition from accumulated experience.
    *   `hybrid`: Combined logical entity.
        *   *Constraint*: Must only be used when both experimental acquisition and computational execution are essential to generating the record's primary payload.
*   **Role**: Used by agents for non-scientific infrastructure routing.

### 2.2 `system.facility`
Describes the physical or organizational location of the system.
*   **`facility_name`**: (String) e.g., "SSRL", "APS", "NERSC".
*   **`organization`**: (String) e.g., "SLAC National Accelerator Laboratory", "DOE".
*   **`location`**: (String, Optional) Physical site.
*   **`beamline`**: (String, Optional) Specific beamline identifier (e.g., "15-2").
*   **`cluster`**: (String, Optional) logical compute cluster name (e.g., "Perlmutter").

### 2.3 `system.instrument`
Describes the primary platform or engine.
*   **`instrument_type`**: (Enum) **Closed Vocabulary**.
    *   `beamline_endstation`
    *   `diffractometer`
    *   `spectrometer`
    *   `microscope`
    *   `supercomputer_partition`
    *   `simulation_engine`
    *   `potentiostat`
*   **`system.simulation.method`**: (Enum) **[In Silico]**.
    *   `DFT`
    *   `ab_initio_MD`
    *   `classical_MD`
    *   `kinetic_monte_carlo`
    *   `microkinetic_modeling`
    *   `machine_learning_potential`
*   **`instrument_name`**: (String) Local name or ID (e.g., "HiQ", "Station 1", "Titan").
*   **`vendor_or_project`**: (String, Optional) Manufacturer or Project (e.g., "VASP", "Thermo Fisher").

**Constraint**: Logical subsystems (detectors, monochromators, electrodes) must not be elevated to instrument; they belong in `system.configuration`.
**Prohibition**: No active settings (e.g., voltage, scan range) in this block.

### 2.4 `system.configuration`
Describes static or semi-static hardware/software configuration identifiers.
*   **Structure**: Flat object containing categorical keys.
*   **Validation Rule**: Numeric values that could reasonably be scanned, optimized, or swept are **prohibited**. Only identifiers and categorical labels are allowed.
*   **Stability Rule**: Configuration keys must be stable across repeated executions of the same setup; run-specific variations are prohibited.
*   **Allowed**:
    *   `detector_model`
    *   `monochromator_crystal` (e.g., "Si(311)")
    *   `spectrometer_geometry` (e.g., "Von Hamos")
    *   `compute_architecture` (e.g., "NVIDIA A100 GPU")
    *   `code_version` (for software)
    *   `container_image` (A pinned container or environment identifier, e.g., Docker/Singularity image tag or digest)
*   **Prohibited**:
    *   Slit sizes
    *   Voltages / Energies
    *   Temperatures
    *   Scan ranges / Time steps
    *   Convergence thresholds

## 3. Computational System Rules

For `domain = "computational"`:

*   **System Describes**:
    *   The code identity (`system.instrument.vendor_or_project` = "VASP").
    *   The specific version (`system.configuration.code_version` = "6.3.0").
    *   The hardware environment (`system.facility.cluster` = "Perlmutter").
*   **System Must NOT Describe**:
    *   Physical attributes (Functionals, Pseudopotentials) $\rightarrow$ **Computation.method**.
    *   Numerical parameters (Cutoffs, K-points) $\rightarrow$ **Computation.method**.

## 4. Updates and Versioning

**Rule**: Changes to System fields do not imply a new scientific record unless accompanied by changes in Measurement, Context, or Descriptors. A new detector model string is a metadata update, not a new scientific observation.

## 5. Prohibitions

To maintain semantic clarity, the System block **must not contain**:

1.  **Environmental Conditions**: Temperature, Pressure, pH, or Applied Potential belong in **Context**.
2.  **Sample Preparation**: Synthesis history or preparation steps belong in **Sample.provenance** or **Links** (lineage).
3.  **Method Parameters**: Active scan parameters, integration times, or simulation constraints belong in **Measurement** or **Computation**.
4.  **File References**: Paths to raw data or logs belong in **Assets**.
5.  **Scientific Claims**: Interpretation of the instrument's quality or performance belongs in **Descriptors**.

## 6. Agent Reasoning Contract

1.  **Routing**: Agents may use `system.facility` and `system.instrument` to route records to specialized parsers or validators.
2.  **Provenance**: Agents may use System to audit the lineage of infrastructure (e.g., "Find all records produced by VASP 5.4.4").
3.  **Checking**: Agents may check for known hardware issues (e.g., "Flag records from Detector X during outage Y").
4.  **No Scientific Inference**: Agents **must not** infer scientific equivalence based on System similarity (e.g., two records from the same beamline are not necessarily comparable).

## 7. Minimal Examples

### Example 1: Experimental Beamline Record
```json
"system": {
  "domain": "experimental",
  "facility": {
    "facility_name": "SSRL",
    "organization": "SLAC",
    "beamline": "15-2"
  },
  "instrument": {
    "instrument_type": "beamline_endstation",
    "instrument_name": "HiQ_Station",
    "vendor_or_project": "Custom"
  },
  "configuration": {
    "monochromator_crystal": "Si(311)",
    "spectrometer_geometry": "Von Hamos",
    "detector_model": "Pilatus 100K"
  }
}
```

### Example 2: DFT Simulation
```json
"system": {
  "domain": "computational",
  "facility": {
    "facility_name": "NERSC",
    "organization": "LBNL",
    "cluster": "Perlmutter"
  },
  "instrument": {
    "instrument_type": "simulation_engine",
    "instrument_name": "VASP_Standard",
    "vendor_or_project": "VASP"
  },
  "configuration": {
    "code_version": "6.4.1",
    "compute_architecture": "CPU_Milan",
    "container_image": "vasp:6.4.1-cuda"
  }
}
```

## Controlled Vocabulary

```yaml
system.domain:
  description: "Physical vs Computational system."
  values: [experimental, computational, empirical ]
system.instrument.instrument_type:
  description: "Primary platform type."
  values: [beamline_endstation, diffractometer, spectrometer, microscope, supercomputer_partition, simulation_engine, potentiostat]
system.simulation.method:
  description: "[In Silico] Computational methodology."
  values: [DFT, ab_initio_MD, classical_MD, kinetic_monte_carlo, microkinetic_modeling, machine_learning_potential]
```
