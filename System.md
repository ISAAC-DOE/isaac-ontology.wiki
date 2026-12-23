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

**Normative Rule**: System says how the sample was looked at: by which technique, where, with what. What the sample itself was under (temperature, potential, gas) belongs in Context.

## 2. Normative Object Structure

The fields below are fixed, and an unknown one is rejected. The one open place is `system.configuration` (section 2.5).

**Validation Rule**: A valid System block must include `system.domain` and `system.technique`. A record should also say where the work was done (`system.facility`) and, for a measurement, on what (`system.instrument`), as far as the source says; without them nobody finds it by facility or instrument. `system.configuration` and `system.session` are optional.

### 2.1 `system.domain`
*   **Type**: Enum (Required)
*   **Values**:
    *   `experimental`: Physical data acquisition.
    *   `computational`: Simulated or theoretical calculation.
*   **Role**: Used by agents for non-scientific infrastructure routing. Note: `system.domain` (experimental vs computational) is distinct from the record's scientific `record_domain` (characterization/performance/...); do not conflate them.
*   **Enforced (2026-09-27)**: every evidence record carries `system.domain` (`SYSTEM_DOMAIN_MISSING`), and it agrees with the other fields that say calculation or measurement (`DOMAIN_INCONSISTENT`). Which field values say which is the vocabulary table `system.domain_signals` at the end of this page; a new technique, sample form or environment is classified there, with no change to the validator. A computational technique (`DFT`, `ab_initio_MD`, `classical_MD`, `kinetic_monte_carlo`, `microkinetic_modeling`, `machine_learning_potential`) makes the record a calculation. A simulated spectrum may name the spectroscopy it simulates (`XAS`) under `system.domain: computational`. A result reported in a paper keeps the domain of the work the paper did.

### 2.2 `system.technique`
*   **Type**: Enum (Required)
*   **Description**: The primary technique or computational method used to produce this record. This is a unified vocabulary covering experimental techniques of any sample (spectroscopy, scattering, diffraction, microscopy, electrochemistry, analytical chemistry) and computational methods. A plain ex-situ XRD or XPS measurement of an arbitrary material is a first-class System block; the electrochemistry/catalysis entries are a tailored layer on top of this general substrate.

#### X-ray Spectroscopy
```yaml
- XAS:           Conventional X-ray absorption spectroscopy (transmission or total fluorescence yield)
- HERFD-XAS:     High energy resolution fluorescence detected XAS (using crystal analyzer spectrometer)
- XES:           X-ray emission spectroscopy (non-resonant)
- RIXS:          Resonant inelastic X-ray scattering
- XRS:           X-ray Raman scattering (also NIXS, NRIXS): non-resonant inelastic scattering at a core edge, measured at a momentum transfer q (a computed XRS spectrum uses the full momentum-transfer operator; Computation, section 7.7)
- XPS:           X-ray photoelectron spectroscopy
- UPS:           Ultraviolet photoelectron spectroscopy (valence band, work function, d-band centre)
- XRF:           X-ray fluorescence (elemental analysis)
```

#### X-ray Scattering / Diffraction
```yaml
- XRD:           X-ray diffraction
- SAXS:          Small-angle X-ray scattering
- WAXS:          Wide-angle X-ray scattering
- PDF:           Pair distribution function (from total scattering)
- surface_X_ray_scattering: Surface X-ray scattering (SXS, SXRD): crystal truncation rods, superstructure rods, reflectivity (XRR)
- X_ray_tomography: X-ray computed tomography (three-dimensional imaging, micro-CT, nano-CT)
```

#### Neutron Techniques
```yaml
- neutron_reflectometry:   Neutron reflectometry
- neutron_diffraction:     Neutron diffraction
- SANS:                    Small-angle neutron scattering
```

#### Nuclear Methods
```yaml
- PGAA:                    Prompt gamma activation analysis (element content from neutron capture)
- Mossbauer_spectroscopy:  Moessbauer spectroscopy (57Fe, 119Sn, ...: oxidation state, spin state, site)
```

#### Electrochemistry
```yaml
- cyclic_voltammetry:        Cyclic voltammetry (CV)
- chronoamperometry:         Potentiostatic hold, current vs. time
- chronopotentiometry:       Galvanostatic hold, potential vs. time
- EIS:                       Electrochemical impedance spectroscopy
- linear_sweep_voltammetry:  Linear sweep voltammetry (LSV)
- galvanostatic_cycling:     Repeated galvanostatic charge and discharge (battery cycling)
- pulse_voltammetry:         Potential pulses, the current or charge of each pulse read (normal and differential pulse)
- square_wave_voltammetry:   Square-wave voltammetry (SWV), a square wave on a staircase ramp
- laser_induced_temperature_jump: Potential or current transient after a laser pulse heats the interface
```

**Pulse and square-wave methods need no control mode or sweep type of their own.** Both are `control_mode: potentiodynamic`, with the window in `potential_lower_V` and `potential_upper_V`. A square-wave or differential-pulse voltammogram has a base ramp in one direction, so its `sweep_type` is `linear`, and the technique term is what tells it from a linear sweep; the superposed wave goes in `context.modulation`, or in `system.configuration` when only its amplitude and frequency are known (`amplitude_mV`, `frequency_Hz`). A series of separate pulses to different potentials has no `sweep_type`. One pulse potential repeated, whose value the record reports, is `potentiostatic` at that potential, with the pulse and the rest potential in `context.modulation`. Say how the amplitude is counted (half of peak to peak is usual in square-wave voltammetry).

#### Microscopy / Surface
```yaml
- TEM:           Transmission electron microscopy
- SEM:           Scanning electron microscopy
- AFM:           Atomic force microscopy
- STM:           Scanning tunneling microscopy
- SECM:          Scanning electrochemical microscopy
- atom_probe_tomography: Atom probe tomography (APT)
- Auger_electron_spectroscopy: Auger electron spectroscopy (surface composition; an Auger line in a photoelectron spectrum is XPS)
- LEIS:          Low-energy ion scattering, also ISS (composition of the outermost layer)
- LEED:          Low-energy electron diffraction (symmetry and structure of an ordered surface)
- HREELS:        High-resolution electron energy loss spectroscopy (vibrations at surfaces; not energy loss in a microscope)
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
- ICP:                Inductively coupled plasma analysis, when the source does not name the detection (draws a warning)
- atomic_absorption_spectroscopy: Atomic absorption spectroscopy (AAS, elemental analysis)
- CHNS_elemental_analysis: Elemental analysis by combustion (C, H, N, S, and O by pyrolysis)
- NMR:                Nuclear magnetic resonance spectroscopy (molecular identification/quantification)
- EPR:                Electron paramagnetic resonance spectroscopy (unpaired electrons: radicals, paramagnetic sites, defects)
- mass_spectrometry:  Mass spectrometry (general, including DEMS, RGA, etc.)
```

#### Vibrational and Optical Spectroscopy
```yaml
- FTIR:               Fourier-transform infrared spectroscopy (molecular bonding, surface species; usable ex situ, in situ, or operando)
- Raman:              Raman spectroscopy (molecular vibrations, crystal structure, phase identification)
- UV_Vis:             UV-Visible spectroscopy (electronic transitions, band gap, optical properties)
```

#### Thermal Analysis, Sorption and Reactor Testing
```yaml
- TGA:                    Thermogravimetric analysis (mass change against temperature)
- temperature_programmed_reduction:  TPR, the sample heated at a set rate in a reducing gas
- temperature_programmed_desorption: TPD, also TDS, an adsorbed gas leaving the sample on heating
- temperature_programmed_oxidation:  TPO, the sample heated at a set rate in an oxidizing gas
- chemisorption:          Chemisorption and titration of surface sites at a fixed temperature (H2, CO or N2O pulses;
                          dispersion, site density)
- physisorption:          Physisorption isotherms (N2, Ar; BET surface area, pore size)
- catalytic_reactor_test: Activity and selectivity measured in a catalytic reactor (fixed bed, flow or batch) under a
                          thermal, photochemical or plasma drive; the product analysis (GC, MS) belongs to the test
```

#### Magnetic Measurements
```yaml
- SQUID_magnetometry:     Magnetization against field or temperature (magnetic moment, spin state)
```

#### Method not stated
```yaml
- not_reported:           The source gives a result and not the method behind it (a surface area without its method)
```
`not_reported` is accepted with a warning (Sample, "When nobody says"). Never write the usual method for such a result: a surface area is not `physisorption` because most are. And `not_reported` never stands for a method the source names and this list lacks: propose the term.

Abbreviations with two meanings are written out: AES is `Auger_electron_spectroscopy` or, for a plasma, `ICP_OES`; TPR is `temperature_programmed_reduction` or, for a reaction followed while heating, `catalytic_reactor_test`. The table `system.technique_definitions` at the end of this page defines each term that leaves room for doubt.

**Note**: This vocabulary replaces the former `system.simulation.method` enum. All computational methods are now unified under `system.technique` alongside experimental techniques, enabling the cross-domain queries described in Section 6.2.

### 2.3 `system.facility`
Describes the physical or organizational location of the system.
*   **`facility_name`**: (String) Named facility or center, e.g., "Stanford Synchrotron Radiation Lightsource", "NERSC".
*   **`organization`**: (String) The institution that runs it, e.g., "SLAC National Accelerator Laboratory", in the spelling of `system.organizations` ([[Controlled-Vocabulary]]).
*   **`site`**: (String, Optional) Synchrotron/lab site, e.g., "SSRL", "ESRF".
*   **`endstation`**: (String, Optional) Endstation identifier.
*   **`laboratory`**: (String, Optional) Laboratory name.
*   **`beamline`**: (String, Optional) Specific beamline identifier (e.g., "15-2").
*   **`cluster`**: (String, Optional) Logical compute cluster name (e.g., "Perlmutter").
*   **`notes`**: (String, Optional) What the fields above do not say.

### 2.4 `system.instrument`
Describes the hardware that made a measurement. **A calculation has no instrument** (`CODE_OUTSIDE_METHOD`): its code is `computation.method.code` and the computer it ran on is `system.facility` (section 3).
*   **`instrument_type`**: (String) Controlled vocabulary, validated against `vocabulary.json` (not a JSON-schema enum).
    *   `beamline_endstation`
    *   `diffractometer`
    *   `spectrometer`
    *   `microscope`
    *   `potentiostat`
    *   `chromatograph`
    *   `mass_spectrometer`
    *   `nmr_spectrometer`
*   **`instrument_name`**: (String) Local name or ID (e.g., "HiQ", "Station 1", "Titan").
*   **`vendor_or_project`**: (String, Optional) Manufacturer (e.g., "Thermo Fisher", "BioLogic").
*   **`notes`**: (String, Optional) What the fields above do not say.

**Constraint**: Logical subsystems (detectors, monochromators, electrodes) must not be elevated to instrument; they belong in `system.configuration`.
**Prohibition**: No active settings (e.g., voltage, scan range) in this block.

### 2.5 `system.configuration`
The settings of the station that have no field of their own. It is the open place of the System block: the validator accepts any key, so every technique can write its specifics here. It is not an electrochemistry field.
*   **Structure**: one key, one value: a string, a number, or true or false. Keep it flat; a setting inside a nested object is hard to find.
*   **Unit in the key**: a number carries its unit in its name: `pass_energy_eV`, `entrance_slit_um`.
*   **What goes here**: the fixed set-up of the instrument during this record: detector, monochromator crystal, slits, pass energy, photon energy of a fixed-energy measurement, GC column, channel, counter electrode, compute architecture.
*   **Canonical keys**, used for these things and no others:
    *   `detector_model`
    *   `monochromator_crystal` (e.g., "Si(311)")
    *   `spectrometer_geometry` (e.g., "Von Hamos")
    *   `beam_attenuator`
    *   `channel_id`
    *   `electrode_configuration` (the wiring, e.g., "three_electrode"; the cell body is `context.electrochemistry.cell_type`)
    *   `counter_electrode` (e.g., "CFP", "Pt_wire")
    *   `cell_geometry` (a feature of the cell that `cell_type` does not say; the exposed area is `sample.geometry.geometric_area_cm2`)
    *   `gc_column_type` (e.g., "PLOT_Q", "Hayesep D"), `gc_model`
    *   `product_detection_gas` (e.g., "online_GC"), `product_detection_liquid` (e.g., "HPLC", "NMR")
    *   `compute_architecture` (e.g., "NVIDIA A100 GPU")
    *   `container_image` (a pinned container, e.g., a Docker image tag or digest)
    *   `code_version`: the version of the acquisition software of a measurement. On a calculation it is rejected (`CODE_OUTSIDE_METHOD`): write `computation.method.code_version`.
*   **What has a field of its own goes there, not here**:

    | Setting | Its home |
    |---|---|
    | temperature, pressure, atmosphere | `context.temperature_K`, `context.thermodynamics` |
    | applied potential or current, scan rate, sweep limits | `context.electrochemistry` (`CONFIG_KEY_HAS_A_FIELD` for the scan rate) |
    | cell body, reference electrode, membrane or separator, anolyte, a potential conversion | `context.electrochemistry` (`cell_type`, `reference_electrode`, `membrane`, `anolyte`, `potential_vs_RHE.conversion`; each is rejected here, `WRONG_BLOCK`) |
    | gas and liquid flows | `context.transport` |
    | how a spectrum was detected and its energy axis calibrated, also the C 1s or Fermi edge reference of a photoelectron spectrum | `measurement.energy_axis` |
    | the choice behind a number: the average of a size, an adsorption stoichiometry, S0^2, the site of a turnover frequency, a shift reference | `conventions` of the [descriptor](Descriptors.md#2c-what-a-number-refers-to) |
    | what was scanned | the axis of the series, `measurement.series[].independent_variables` |
    | code, functional, cutoffs, k-points | `computation.method` |

*   **Keys in use (6,412 records, 2026-12-22; reuse before inventing):** X-ray photoelectron spectroscopy: `analyzer`, `analyzer_slit_um`, `pass_energy_eV`, `pass_energy_basis`, `photon_energy_eV`, `excitation_energy_eV`, `entrance_slit`, `exit_slit`, `sample_position_xyz` (about 95 records each). Electrochemistry: `electrode_configuration`, `channel_id`, `instrument_id`, `booster_amps` (1,101 each), `product_detection_gas` (343), `product_detection_liquid` (338), `counter_electrode` (334). X-ray absorption: `monochromator_crystal` (52). Diffraction: `wavelength_angstrom`.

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
    discovery engine reads this when deciding what corroborates what; see
    [Ecosystem](Ecosystem#when-two-records-are-independent-evidence).
*   *Constraint*: for a COMPUTED record there is no session to declare. The equivalent shared
    cause is the calculational setup, which lives in `computation.method` (`code`,
    `code_version`, `functional_name`, `pseudopotential`) — see [[Computation]]. Do not
    duplicate it here.

## 3. Computational System Rules

For `domain = "computational"`:

*   **System Describes**:
    *   The technique (`system.technique` = "DFT").
    *   The computer (`system.facility` = {`facility_name`: "NERSC", `organization`, `cluster`: "Perlmutter"}).
*   **System Must NOT Describe** (enforced, `CODE_OUTSIDE_METHOD`):
    *   The code and its version → `computation.method.code` and `code_version`, their only home. No `system.instrument`, and no `system.configuration` key named `code`, `*_code` or `code_version`.
    *   Physical attributes (Functionals, Pseudopotentials) → **Computation.method**.
    *   Numerical parameters (Cutoffs, K-points) → **Computation.method**.

## 4. Updates and Versioning

**Rule**: Correcting how an instrument was described is an edit of the same record. A measurement with another technique or on another instrument is another record.

## 5. Prohibitions

To maintain semantic clarity, the System block **must not contain**:

1.  **Environmental Conditions**: Temperature, Pressure, pH, or Applied Potential belong in **Context**.
2.  **Sample Preparation**: How the sample was made belongs in `sample.material.notes`.
3.  **Method Parameters**: The scanned range and the settings of one series belong in **Measurement** (`series[].independent_variables`, `series[].conditions`), those of a calculation in **Computation**.
4.  **File References**: Paths to raw data or logs belong in **Assets**.
5.  **Scientific Claims**: Interpretation of the instrument's quality or performance belongs in **Descriptors**.

## 6. Agent Reasoning Contract

1.  **Infrastructure-based filtering**: Agents may use `system.technique` and `system.facility` to route records to specialized parsers or validators and to flag known hardware issues (e.g., "Flag records from Detector X during outage Y").
2.  **Cross-domain discovery**: Agents may query `system.technique` to find both experimental and computational records for the same physical observable (e.g., XAS measurements and DFT simulations of the same edge).
3.  **Provenance**: Agents may use System to audit the lineage of infrastructure (e.g., "Find all records from beamline 15-2"). For a calculation the code and its version are in `computation.method`.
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
    "organization": "SLAC National Accelerator Laboratory",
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
    "organization": "Lawrence Berkeley National Laboratory",
    "cluster": "Perlmutter"
  },
  "configuration": {
    "compute_architecture": "CPU_Milan",
    "container_image": "vasp:6.4.1-cuda"
  }
},
"computation": {
  "method": {"family": "DFT", "functional_name": "RPBE", "code": "VASP", "code_version": "6.4.1"}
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
    "electrode_configuration": "three_electrode"
  }
}
```

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`system.configuration`** — Allowed flat keys for system configuration. Values must be string, number, or boolean (no nesting).
```
detector_model, monochromator_crystal, spectrometer_geometry, compute_architecture, code_version, container_image, channel_id, electrode_configuration, counter_electrode, gc_column_type, gc_model, cell_geometry, product_detection_gas, product_detection_liquid, beam_attenuator
```

**`system.domain`** — Physical vs Computational system.
```
experimental, computational
```

**`system.domain_signals`** — Field values that say whether a record is a calculation or a measurement. Every one present in a record must say the same (DOMAIN_INCONSISTENT); a value missing from this table says neither, so a spectroscopy technique can name a measured or a simulated spectrum. A calculation reported in a paper is still a calculation. 'not_reported' as environment, material source or sample form says measurement: a calculation is always in_silico, its material is theoretical and its form is the kind of model.
| field = value | says |
|---|---|
| `context.environment=ex_situ` | `measurement` |
| `context.environment=in_silico` | `calculation` |
| `context.environment=in_situ` | `measurement` |
| `context.environment=not_reported` | `measurement` |
| `context.environment=operando` | `measurement` |
| `record_domain=simulation` | `calculation` |
| `sample.material.provenance=commercial` | `measurement` |
| `sample.material.provenance=fabricated` | `measurement` |
| `sample.material.provenance=natural` | `measurement` |
| `sample.material.provenance=not_reported` | `measurement` |
| `sample.material.provenance=synthesized` | `measurement` |
| `sample.material.provenance=theoretical` | `calculation` |
| `sample.sample_form=bulk_solid` | `measurement` |
| `sample.sample_form=cluster_model` | `calculation` |
| `sample.sample_form=continuum_model` | `calculation` |
| `sample.sample_form=film` | `measurement` |
| `sample.sample_form=fluids` | `measurement` |
| `sample.sample_form=gas` | `measurement` |
| `sample.sample_form=liquid` | `measurement` |
| `sample.sample_form=membrane` | `measurement` |
| `sample.sample_form=membrane_electrode_assembly` | `measurement` |
| `sample.sample_form=molecule_model` | `calculation` |
| `sample.sample_form=monolith` | `measurement` |
| `sample.sample_form=nanoparticle` | `measurement` |
| `sample.sample_form=not_reported` | `measurement` |
| `sample.sample_form=pellet` | `measurement` |
| `sample.sample_form=powder` | `measurement` |
| `sample.sample_form=single_crystal` | `measurement` |
| `sample.sample_form=slab_model` | `calculation` |
| `sample.sample_form=unit_cell` | `calculation` |
| `source_type=computation` | `calculation` |
| `system.domain=computational` | `calculation` |
| `system.domain=experimental` | `measurement` |
| `system.technique=DFT` | `calculation` |
| `system.technique=ab_initio_MD` | `calculation` |
| `system.technique=classical_MD` | `calculation` |
| `system.technique=kinetic_monte_carlo` | `calculation` |
| `system.technique=machine_learning_potential` | `calculation` |
| `system.technique=microkinetic_modeling` | `calculation` |

**`system.instrument.instrument_type`** — Kind of measurement hardware. A calculation has no instrument: its code is computation.method.code and its computer system.facility (CODE_OUTSIDE_METHOD).
```
beamline_endstation, diffractometer, spectrometer, microscope, potentiostat, chromatograph, mass_spectrometer, nmr_spectrometer
```

**`system.organization_aliases`** — Deprecated or abbreviated organization spellings mapped to their canonical name in system.organizations. Same accept-and-teach pattern as unit aliases: a record using an alias is ACCEPTED and the validator says which canonical form to prefer. Built from the strings actually present in the repository.
| rejected alias | canonical |
|---|---|
| `ALS` | `Lawrence Berkeley National Laboratory` |
| `ANL` | `Argonne National Laboratory` |
| `APS` | `Argonne National Laboratory` |
| `Advanced Light Source` | `Lawrence Berkeley National Laboratory` |
| `Advanced Photon Source, Argonne National Laboratory` | `Argonne National Laboratory` |
| `BUCT` | `Beijing University of Chemical Technology` |
| `Berkeley Lab` | `Lawrence Berkeley National Laboratory` |
| `Caltech` | `California Institute of Technology` |
| `CityU` | `City University of Hong Kong` |
| `ESRF` | `European Synchrotron Radiation Facility` |
| `HFIR` | `Oak Ridge National Laboratory` |
| `LBL` | `Lawrence Berkeley National Laboratory` |
| `LBNL` | `Lawrence Berkeley National Laboratory` |
| `Lawrence Berkeley National Laboratory / UC Berkeley` | `Lawrence Berkeley National Laboratory` |
| `NERSC` | `National Energy Research Scientific Computing Center` |
| `ORNL` | `Oak Ridge National Laboratory` |
| `Oak Ridge National Lab` | `Oak Ridge National Laboratory` |
| `SLAC` | `SLAC National Accelerator Laboratory` |
| `SNS` | `Oak Ridge National Laboratory` |
| `Spallation Neutron Source` | `Oak Ridge National Laboratory` |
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
SLAC National Accelerator Laboratory, Lawrence Berkeley National Laboratory, Argonne National Laboratory, National Energy Research Scientific Computing Center, University of California, Berkeley, California Institute of Technology, University of Toronto, Utrecht University, Eindhoven University of Technology, Xi'an Jiaotong University, European Synchrotron Radiation Facility, Oak Ridge National Laboratory, Beijing University of Chemical Technology, City University of Hong Kong
```

**`system.technique`** — Primary technique or computational method used to produce this record. Terms whose name leaves room for doubt are defined in system.technique_definitions. 'not_reported' when the source gives a result and not the method that produced it; never a guessed method.
```
XAS, HERFD-XAS, XES, RIXS, XRS, XPS, UPS, Auger_electron_spectroscopy, LEIS, HREELS, XRF, XRD, SAXS, WAXS, PDF, surface_X_ray_scattering, LEED, X_ray_tomography, PGAA, Mossbauer_spectroscopy, neutron_reflectometry, neutron_diffraction, SANS, cyclic_voltammetry, chronoamperometry, chronopotentiometry, EIS, linear_sweep_voltammetry, pulse_voltammetry, square_wave_voltammetry, laser_induced_temperature_jump, galvanostatic_cycling, TEM, SEM, AFM, STM, SECM, atom_probe_tomography, DFT, ab_initio_MD, classical_MD, kinetic_monte_carlo, microkinetic_modeling, machine_learning_potential, GC, HPLC, ICP_MS, ICP_OES, ICP, atomic_absorption_spectroscopy, CHNS_elemental_analysis, NMR, EPR, mass_spectrometry, FTIR, Raman, UV_Vis, TGA, temperature_programmed_reduction, temperature_programmed_desorption, temperature_programmed_oxidation, chemisorption, physisorption, SQUID_magnetometry, catalytic_reactor_test, not_reported
```

**`system.technique_definitions`** — What a technique term covers, for the terms whose name leaves room for doubt, and the term to use for its neighbours. A term not listed here means what its name says.
| technique | meaning |
|---|---|
| `Auger_electron_spectroscopy` | Surface composition from Auger electrons excited by an electron beam. Written out because AES also stands for atomic emission spectroscopy, which is ICP_OES when the source is a plasma. An Auger line in a photoelectron spectrum is XPS. |
| `CHNS_elemental_analysis` | Elemental analysis by combustion: C, H, N, S (and O by pyrolysis) from the gases a weighed sample gives. |
| `HREELS` | High-resolution electron energy loss spectroscopy: vibrations of adsorbates and surfaces from the energy lost by low-energy electrons reflected from a surface. Not energy loss measured in an electron microscope, which is TEM. |
| `ICP` | Inductively coupled plasma analysis whose detection the source does not name. ICP_OES (optical emission, also written ICP-AES) or ICP_MS (mass spectrometry) when it does. |
| `LEED` | Low-energy electron diffraction: symmetry and structure of an ordered surface, including intensity-voltage analysis. |
| `LEIS` | Low-energy ion scattering, also ion scattering spectroscopy (ISS): composition of the outermost atomic layer from ions of about 0.5 to 10 keV. |
| `Mossbauer_spectroscopy` | Resonant nuclear gamma absorption or emission (57Fe, 119Sn, 197Au), also written Moessbauer: oxidation state, spin state and site of the probe nucleus. |
| `PGAA` | Prompt gamma activation analysis: element content from the gamma rays emitted at neutron capture. |
| `SQUID_magnetometry` | Magnetization against field or temperature with a superconducting quantum interference device: magnetic moment, spin state. |
| `UPS` | Ultraviolet photoelectron spectroscopy: valence band, work function, d-band centre, with ultraviolet excitation from a lamp or a beamline. |
| `X_ray_tomography` | Three-dimensional imaging from X-ray projections (XCT, micro-CT, nano-CT). |
| `atomic_absorption_spectroscopy` | AAS: element content from the light absorbed by free atoms in a flame or a furnace. |
| `catalytic_reactor_test` | Activity or selectivity measured on a catalyst in a reactor by analysing what leaves it. The analyser (GC, mass spectrometer) goes in system.configuration. |
| `chemisorption` | Uptake of a gas that binds to surface sites, measured at a fixed temperature (pulses or an isotherm: CO, H2 or N2O uptake, active-site counts). A measurement made while the temperature rises is temperature-programmed. |
| `laser_induced_temperature_jump` | A laser pulse heats the interface and the potential or current transient that follows is read (potential of maximum entropy, orientation of interfacial water). |
| `not_reported` | The source gives a result and not the method that produced it (a surface area without its method). |
| `physisorption` | Uptake of a gas that condenses in pores or on the surface without binding to sites (N2 or Ar isotherms: BET area, pore size). |
| `pulse_voltammetry` | The potential is stepped in pulses and the current or charge of each pulse is read (normal pulse and differential pulse voltammetry included). control_mode potentiodynamic; one pulse potential repeated is potentiostatic. A differential-pulse base ramp has sweep_type linear. |
| `square_wave_voltammetry` | SWV: a square wave added to a staircase ramp. This term is what tells it from a linear sweep: control_mode is potentiodynamic and sweep_type linear for both (the base ramp); the wave goes in context.modulation or, when only its amplitude and frequency are known, in system.configuration. |
| `surface_X_ray_scattering` | X-ray scattering from a surface, an interface or a thin film: crystal truncation rods, superstructure rods (SXS, SXRD) and reflectivity (XRR). Grazing-incidence diffraction of a thin film's own peaks is XRD. |
| `temperature_programmed_desorption` | TPD, also thermal desorption spectroscopy (TDS): a gas adsorbed beforehand leaves the sample while it is heated at a set rate. |
| `temperature_programmed_oxidation` | TPO: the sample is heated at a set rate in an oxidizing gas and the O2 consumed or the CO2 formed is followed (coke burning, reoxidation). |
| `temperature_programmed_reduction` | TPR: the sample is heated at a set rate in a reducing gas (H2, CO) and its consumption or the products are followed. A catalytic reaction followed while heating (temperature-programmed reaction, also written TPR) is catalytic_reactor_test. |

<!-- END GENERATED:vocab -->
