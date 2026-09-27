# System Definition v1.05

## 1. Definition and Scope

### 1.1 Definition
The **System Block** describes the non-semantic infrastructure—experimental, computational, or facility-based—that enabled the creation of the record: with what infrastructure the record was produced.

The System block is domain-neutral. A plain ex-situ XRD or XPS measurement of an arbitrary material has a first-class System block, exactly like an electrochemical experiment or a DFT calculation; the electrochemistry/catalysis vocabulary is a tailored layer on top of this general substrate.

### 1.2 Separation of Concerns
The System block captures the **infrastructure used to execute the record**, distinct from the scientific content:
*   **Not Sample**: Does not describe the material or specimen (Identity).
*   **Not Context**: Does not describe the thermodynamic or environmental conditions (State).
*   **Not Measurement**: Does not describe the observed signals (Response).
*   **Not Assets**: Does not contain the raw files or data objects (Evidence).

**Normative Rule**: Information belongs in System only if removing it does not change the scientific meaning or validity of the record's claims. If removal would render the record scientifically ambiguous (e.g., removing temperature), it belongs in Context.

## 2. Normative Object Structure

The System block structure is strictly defined. Ad-hoc fields are prohibited.

**Validation Rule**: A valid System block must include `system.domain` and `system.technique`. At least one of `system.facility` or `system.instrument` should also be present. `system.configuration` is optional.

### 2.1 `system.domain`
*   **Type**: Enum (Required)
*   **Values**:
    *   `experimental`: Physical data acquisition.
    *   `computational`: Simulated or theoretical calculation.
*   **Role**: Used by agents for non-scientific infrastructure routing. Note: `system.domain` (experimental vs computational) is distinct from the record's scientific `record_domain` (characterization/performance/...); do not conflate them.
*   **Enforced (2026-09-27)**: every evidence record carries `system.domain` (`SYSTEM_DOMAIN_MISSING`), and it agrees with the other fields that say calculation or measurement (`DOMAIN_INCONSISTENT`; the full list is in Record-Overview, "Measurement or calculation, where it came from, and who produced it"). A computational technique (`DFT`, `ab_initio_MD`, `classical_MD`, `kinetic_monte_carlo`, `microkinetic_modeling`, `machine_learning_potential`) makes the record a calculation. A simulated spectrum may name the spectroscopy it simulates (`XAS`) under `system.domain: computational`. A result reported in a paper keeps the domain of the work the paper did.

### 2.2 `system.technique`
*   **Type**: Enum (Required)
*   **Description**: The primary technique or computational method used to produce this record. This is a unified vocabulary covering experimental techniques of any sample (spectroscopy, scattering, diffraction, microscopy, electrochemistry, analytical chemistry) and computational methods. A plain ex-situ XRD or XPS measurement of an arbitrary material is a first-class System block; the electrochemistry/catalysis entries are a tailored layer on top of this general substrate.

#### X-ray Spectroscopy
```yaml
- XAS:           Conventional X-ray absorption spectroscopy (transmission or total fluorescence yield)
- HERFD-XAS:     High energy resolution fluorescence detected XAS (using crystal analyzer spectrometer)
- XES:           X-ray emission spectroscopy (non-resonant)
- RIXS:          Resonant inelastic X-ray scattering
- XPS:           X-ray photoelectron spectroscopy
- XRF:           X-ray fluorescence (elemental analysis)
```

#### X-ray Scattering / Diffraction
```yaml
- XRD:           X-ray diffraction
- SAXS:          Small-angle X-ray scattering
- WAXS:          Wide-angle X-ray scattering
- PDF:           Pair distribution function (from total scattering)
```

#### Neutron Techniques
```yaml
- neutron_reflectometry:   Neutron reflectometry
- neutron_diffraction:     Neutron diffraction
- SANS:                    Small-angle neutron scattering
```

#### Electrochemistry
```yaml
- cyclic_voltammetry:        Cyclic voltammetry (CV)
- chronoamperometry:         Potentiostatic hold, current vs. time
- chronopotentiometry:       Galvanostatic hold, potential vs. time
- EIS:                       Electrochemical impedance spectroscopy
- linear_sweep_voltammetry:  Linear sweep voltammetry (LSV)
```

#### Microscopy / Surface
```yaml
- TEM:           Transmission electron microscopy
- SEM:           Scanning electron microscopy
- AFM:           Atomic force microscopy
- STM:           Scanning tunneling microscopy
```

#### Computational Methods
```yaml
- DFT:                        Density functional theory
- ab_initio_MD:               Ab initio molecular dynamics
- classical_MD:               Classical molecular dynamics
- kinetic_monte_carlo:        Kinetic Monte Carlo
- microkinetic_modeling:      Microkinetic modeling
- machine_learning_potential: Machine learning interatomic potential
```

#### Analytical Chemistry
```yaml
- GC:                 Gas chromatography (gas-phase species/product quantification)
- HPLC:               High-performance liquid chromatography (liquid product quantification)
- ICP_MS:             Inductively coupled plasma mass spectrometry (elemental/isotopic analysis)
- ICP_OES:            Inductively coupled plasma optical emission spectroscopy (elemental analysis)
- NMR:                Nuclear magnetic resonance spectroscopy (molecular identification/quantification)
- mass_spectrometry:  Mass spectrometry (general, including DEMS, RGA, etc.)
```

#### Vibrational and Optical Spectroscopy
```yaml
- FTIR:               Fourier-transform infrared spectroscopy (molecular bonding, surface species; usable ex situ, in situ, or operando)
- Raman:              Raman spectroscopy (molecular vibrations, crystal structure, phase identification)
- UV_Vis:             UV-Visible spectroscopy (electronic transitions, band gap, optical properties)
```

**Note**: This vocabulary replaces the former `system.simulation.method` enum. All computational methods are now unified under `system.technique` alongside experimental techniques, enabling the cross-domain queries described in Section 6.2.

### 2.3 `system.facility`
Describes the physical or organizational location of the system.
*   **`facility_name`**: (String) Named facility or center, e.g., "Stanford Synchrotron Radiation Lightsource", "NERSC".
*   **`organization`**: (String) e.g., "SLAC National Accelerator Laboratory", "DOE".
*   **`site`**: (String, Optional) Synchrotron/lab site, e.g., "SSRL", "ESRF".
*   **`endstation`**: (String, Optional) Endstation identifier.
*   **`laboratory`**: (String, Optional) Laboratory name.
*   **`beamline`**: (String, Optional) Specific beamline identifier (e.g., "15-2").
*   **`cluster`**: (String, Optional) Logical compute cluster name (e.g., "Perlmutter").

### 2.4 `system.instrument`
Describes the primary platform or engine.
*   **`instrument_type`**: (String) Controlled vocabulary, validated against `vocabulary.json` (not a JSON-schema enum).
    *   `beamline_endstation`
    *   `diffractometer`
    *   `spectrometer`
    *   `microscope`
    *   `supercomputer_partition`
    *   `simulation_engine`
    *   `potentiostat`
    *   `chromatograph`
    *   `mass_spectrometer`
    *   `nmr_spectrometer`
*   **`instrument_name`**: (String) Local name or ID (e.g., "HiQ", "Station 1", "Titan").
*   **`vendor_or_project`**: (String, Optional) Manufacturer or Project (e.g., "VASP", "Thermo Fisher").

**Constraint**: Logical subsystems (detectors, monochromators, electrodes) must not be elevated to instrument; they belong in `system.configuration`.
**Prohibition**: No active settings (e.g., voltage, scan range) in this block.

### 2.5 `system.configuration`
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
    *   `channel_id`
    *   `electrode_configuration` (e.g., "RDE", "three_electrode")
    *   ~~`reference_electrode`~~ — MOVED (2026-06-13): the structured home is `context.electrochemistry.reference_electrode`; the validator rejects it here
    *   `counter_electrode` (e.g., "CFP", "Pt_wire")
    *   ~~`membrane`~~ — MOVED: structured home is `context.electrochemistry.membrane`; the validator rejects it here.
    *   `gc_column_type` (e.g., "PLOT_Q", "Hayesep D")
    *   `gc_model`
    *   `cell_geometry` (e.g., "1cm2_exposed")
    *   ~~`anolyte`~~ — MOVED: structured home is `context.electrochemistry.anolyte`; the validator rejects it here (and it carries a numeric concentration, which configuration forbids).
    *   `product_detection_gas` (e.g., "online_GC")
    *   `product_detection_liquid` (e.g., "HPLC", "NMR")
    *   `scan_rate_mV_s` (categorical/identifier use only; see note on the scan-range prohibition below)
    *   `beam_attenuator`
*   **Prohibited**:
    *   Slit sizes
    *   Voltages / Energies
    *   Temperatures
    *   Scan ranges / Time steps
    *   Convergence thresholds
*   **Documented exception**: `scan_rate_mV_s` is an allowed key (see the generated vocab block) when it identifies a fixed, setup-stable acquisition rate rather than a swept parameter. A swept or optimized scan rate belongs in **Measurement**.

#### Observed configuration keys by domain (corpus snapshot 2026-06-24)

`system.configuration` is an **open namespace** — the validator accepts any categorical/identifier key here (subject to the numeric-scan prohibition above). It is **not** an electrochemistry field: the same namespace carries each technique's station specifics. Reuse an existing key before inventing a synonym. Counts are out of 678 records and indicate convention strength, not a requirement.

*   **X-ray photoelectron / absorption spectroscopy:** `analyzer`, `analyzer_slit_um`, `pass_energy_eV`, `pass_energy_basis`, `photon_energy_eV`, `excitation_energy_eV`, `entrance_slit`, `exit_slit`, `sample_position_xyz` (~95 each).
*   **Electrochemistry station:** `counter_electrode` (221), `product_detection_gas` (229), `product_detection_liquid` (224), `electrode_configuration` (101), `instrument_id`/`channel_id`/`booster_amps` (100).

The XPS cluster and the EC cluster sharing one open namespace is the schema working as intended: a fixed spine, domain-specific leaves.


### 2.6 `system.session`
The measurement **sitting** a record came from: one continuous period under one calibration, on
one instrument. Optional.
*   **`session_id`**: (String) Stable identifier for the sitting. Any scheme, consistent within
    a lab.
*   **`started_utc`**: (ISO 8601).
*   **`calibration_ref`**: (String) Identifier of the calibration in force.
*   **`notes`**: (String).
*   *Why it exists*: two records from one session share calibration, drift and setup, so they
    are **not independent confirmations of each other** however separately they are stored. The
    discovery engine reads this when deciding what corroborates what — see
    [[Ecosystem]].
*   *Constraint*: for a COMPUTED record there is no session to declare. The equivalent shared
    cause is the calculational setup, which lives in `computation.method` (`code`,
    `code_version`, `functional_name`, `pseudopotential`) — see [[Computation]]. Do not
    duplicate it here.

## 3. Computational System Rules

For `domain = "computational"`:

*   **System Describes**:
    *   The technique (`system.technique` = "DFT").
    *   The code identity (`system.instrument.vendor_or_project` = "VASP").
    *   The specific version (`system.configuration.code_version` = "6.3.0").
    *   The hardware environment (`system.facility.cluster` = "Perlmutter").
*   **System Must NOT Describe**:
    *   Physical attributes (Functionals, Pseudopotentials) → **Computation.method**.
    *   Numerical parameters (Cutoffs, K-points) → **Computation.method**.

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

1.  **Infrastructure-based filtering**: Agents may use `system.technique` and `system.facility` to route records to specialized parsers or validators and to flag known hardware issues (e.g., "Flag records from Detector X during outage Y").
2.  **Cross-domain discovery**: Agents may query `system.technique` to find both experimental and computational records for the same physical observable (e.g., XAS measurements and DFT simulations of the same edge).
3.  **Provenance**: Agents may use System to audit the lineage of infrastructure (e.g., "Find all records produced by VASP 5.4.4").
4.  **No Scientific Inference**: Agents **must not** infer scientific equivalence based on System similarity (e.g., two records from the same beamline are not necessarily comparable).

## 7. Minimal Examples

### Example 1: Experimental HERFD-XAS Record
```json
"system": {
  "domain": "experimental",
  "technique": "HERFD-XAS",
  "facility": {
    "facility_name": "Stanford Synchrotron Radiation Lightsource",
    "site": "SSRL",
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
  "technique": "DFT",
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

### Example 3: Electrochemistry Performance
```json
"system": {
  "domain": "experimental",
  "technique": "chronoamperometry",
  "instrument": {
    "instrument_type": "potentiostat",
    "instrument_name": "BioLogic_VMP3",
    "vendor_or_project": "BioLogic"
  },
  "configuration": {
    "channel_id": "1",
    "electrode_configuration": "RDE"
  }
}
```

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`system.configuration`** — Allowed flat keys for system configuration. Values must be string, number, or boolean (no nesting).
```
detector_model, monochromator_crystal, spectrometer_geometry, compute_architecture, code_version, container_image, channel_id, electrode_configuration, counter_electrode, gc_column_type, gc_model, cell_geometry, product_detection_gas, product_detection_liquid, scan_rate_mV_s, beam_attenuator
```

**`system.domain`** — Physical vs Computational system.
```
experimental, computational
```

**`system.instrument.instrument_type`** — Primary platform type.
```
beamline_endstation, diffractometer, spectrometer, microscope, supercomputer_partition, simulation_engine, potentiostat, chromatograph, mass_spectrometer, nmr_spectrometer
```

**`system.organization_aliases`** — Deprecated or abbreviated organization spellings mapped to their canonical name in system.organizations. Same accept-and-teach pattern as unit aliases: a record using an alias is ACCEPTED and the validator says which canonical form to prefer. Built from the strings actually present in the repository.
| rejected alias | canonical |
|---|---|
| `ANL` | `Argonne National Laboratory` |
| `APS` | `Argonne National Laboratory` |
| `Advanced Photon Source, Argonne National Laboratory` | `Argonne National Laboratory` |
| `Berkeley Lab` | `Lawrence Berkeley National Laboratory` |
| `Caltech` | `California Institute of Technology` |
| `ESRF` | `European Synchrotron Radiation Facility` |
| `LBL` | `Lawrence Berkeley National Laboratory` |
| `LBNL` | `Lawrence Berkeley National Laboratory` |
| `Lawrence Berkeley National Laboratory / UC Berkeley` | `Lawrence Berkeley National Laboratory` |
| `NERSC` | `National Energy Research Scientific Computing Center` |
| `SLAC` | `SLAC National Accelerator Laboratory` |
| `TU Eindhoven` | `Eindhoven University of Technology` |
| `TU/e` | `Eindhoven University of Technology` |
| `UC Berkeley` | `University of California, Berkeley` |
| `UToronto` | `University of Toronto` |
| `XJTU` | `Xi'an Jiaotong University` |

**`system.organization_placeholders`** — Strings that appear in the organization slot but name NO institution. These must never be treated as an organization key: two records both saying 'not_specified_in_source' are not thereby the same lab, and scoring them as one would invent a correlation the records do not assert. The discovery engine treats these as ABSENT provenance, which leaves the evidence independent rather than correlated.
```
not_specified_in_source, not_specified_in_main_text, unknown, none, TBD, literature, N/A, na, not_reported
```

**`system.organizations`** — Canonical research organizations, identified by ROR (Research Organization Registry, ror.org) — the same registry funders and publishers use. An organization string is only usable for reasoning if two records naming the same institution produce the same key: the discovery engine treats results from one organization as sharing method culture and systematic practice, so 'SLAC' and 'SLAC National Accelerator Laboratory' scoring as two different labs silently inflates how independent the evidence looks. Every ROR id below was resolved against the live registry, not recalled. Add entries by looking the institution up at ror.org; do not invent an id.
```
SLAC National Accelerator Laboratory, Lawrence Berkeley National Laboratory, Argonne National Laboratory, National Energy Research Scientific Computing Center, University of California, Berkeley, California Institute of Technology, University of Toronto, Utrecht University, Eindhoven University of Technology, Xi'an Jiaotong University, European Synchrotron Radiation Facility
```

**`system.technique`** — Primary technique or computational method used to produce this record.
```
XAS, HERFD-XAS, XES, RIXS, XPS, XRF, XRD, SAXS, WAXS, PDF, neutron_reflectometry, neutron_diffraction, SANS, cyclic_voltammetry, chronoamperometry, chronopotentiometry, EIS, linear_sweep_voltammetry, TEM, SEM, AFM, STM, DFT, ab_initio_MD, classical_MD, kinetic_monte_carlo, microkinetic_modeling, machine_learning_potential, GC, HPLC, ICP_MS, ICP_OES, NMR, mass_spectrometry, FTIR, Raman, UV_Vis
```

<!-- END GENERATED:vocab -->
