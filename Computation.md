# Computation Block Definition

## 1. Purpose and Scope

The **Computation block** declares *HOW* a theory, simulation, or modeling result was produced — the method, not the numbers. It applies to any computed sample: a DFT energy, the reduced statistics of an MD trajectory, or a simulated XAS/XPS/IR spectrum of an arbitrary material. Scalar results are Descriptors; simulated spectra and curves live in `measurement.series` with `role=simulated_observable`; structures, inputs and outputs are Assets.

It is strictly distinct from:
1.  **Raw Assets**: The massive binary/text outputs of the calculation code (checkpoints, wavefunctions, full grid files).
2.  **Descriptors**: The scientific claims or properties *derived* from the calculation (e.g., "The band gap is 1.4 eV").

## 2. The Computation Block (What It Is)

The Computation block declares HOW the result was produced — it is a method-declaration block, not a container for the numbers themselves. It contains:
*   **Declared Methods**: Structured declarations of the theory level. Declared methods must minimally specify: method family (e.g., DFT, classical MD, simulated spectroscopy), model or functional class (where applicable), and code name, with its version when known. This defines method identity, not execution parameters.
*   **What the energies mean**: which quantity they are, which corrections they contain, and what they are measured from (section 7.4).

Where the actual numbers go:
*   **Scalar results** (e.g., a band gap, an adsorption energy) → **Descriptors**.
*   **Simulated spectra and reduced curves** (e.g., a simulated XAS spectrum, an RDF curve) → **`measurement.series` with `role=simulated_observable`**, on the same axes as experimental data so overlays are a trivial query.
*   **Structures, input files and full outputs** → **Assets**.

**What Does Not Belong in the Computation block:**
*   **Total energies**: A total energy is a descriptor, `total_energy`. It can be compared only with one from the same code, functional and pseudopotentials; everything else in the output file stays an Asset.
*   **Trajectories**: Full MD coordinate sets (too large; these are Assets).
*   **Grids**: Volumetric charge density or potential grids (Assets).
*   **Binary Outputs**: Wavefunctions/Checkpoint files (Assets).

## 3. Decision Table: Where Does Each Quantity Live?

This table defines the routing logic for common computational outputs. The Computation block declares the method only; vectors and curves go to `measurement.series` and scalars go to Descriptors.

*Note: Any integrated, thresholded, fitted, or summarized quantity derived from a simulated series must be expressed as a Descriptor.*

| Category | Quantity | Computation Block | Descriptor | Note |
| :--- | :--- | :---: | :---: | :--- |
| **Electronic Structure** | Adsorption Energy ($E_{ads}$) | ❌ | ✔️ | A primary scalar claim for reasoning. |
| | Free Energy ($\Delta G$) | ❌ | ✔️ | Thermodynamic descriptor. |
| | Reaction Energy | ❌ | ✔️ | Scalar property. |
| | Activation Barrier ($\Delta G^{\ddagger}$) | ❌ | ✔️ | Critical kinetic descriptor. |
| | Band Gap | ❌ | ✔️ | Intrinsic material property. |
| | Bader Charge | ❌ | ✔️ | Site-specific scalar property. |
| **Pourbaix & Phase** | Full Pourbaix Diagram | ❌ | ❌ | **Asset**. Complex mapping; not a single unit. |
| | Stable Phase at ($pH, V$) | ❌ | ✔️ | Categorical descriptor (Claim). |
| | Stability Window | ❌ | ✔️ | Two descriptors, its lower and its upper limit. `uncertainty.bounds` is an error interval, never a window. |
| | Phase Boundary Slope | ❌ | ✔️ | Quantitative descriptor. |
| **Molecular Dynamics** | Trajectories | ❌ | ❌ | **Asset**. Raw evolution data. |
| | RDF Curves ($g(r)$) | ❌ | ❌ | **`measurement.series` (`role=simulated_observable`)** — a simulated curve, not a Computation payload. |
| | Coordination Number | ❌ | ✔️ | Scalar derived from RDF integration. |
| | Diffusion Coefficient | ❌ | ✔️ | Scalar kinetic property. |
| | Residence Time | ❌ | ✔️ | Scalar dynamic property. |
| **Simulated Spectroscopy** | Simulated Spectra (XAS, XPS, IR) | ❌ | ❌ | **`measurement.series` (`role=simulated_observable`)** — same axes as experiment, so overlays are a trivial query. |
| | Edge Position | ❌ | ✔️ | Scalar feature extracted from spectrum. |
| | Energy Shifts | ❌ | ✔️ | Differential descriptor vs reference. |
| | Similarity to Exp. | ❌ | ✔️ | Similarity descriptor (metric required). |
| **Structure & Geometry** | Atomic Coordinates | ❌ | ❌ | **Asset**. Defines the Entity (Sample), not the Result. |
| | Bond Lengths | ❌ | ✔️ | Local geometric descriptor. |
| | Coordination Environment | ❌ | ✔️ | Categorical/Motif descriptor. |
| | Structural Similarity | ❌ | ✔️ | Similarity descriptor. |

## 4. Rules of Separation (Normative)

1.  **Diagrams are Assets**: Visual or complex data structures like phase diagrams, band structure plots, or trajectories are **Assets**, referenced by URI. They are not embedded in the record.
2.  **Claims are Descriptors**: Statements of scientific fact ("Stable at -1.0 V", "Gap is indirect") are **Descriptors**, never hidden in the Computation payload.
3.  **Y-Axis Rule**: Anything you would plot as the primary result on a paper's Y-axis is typically a **Descriptor** (if scalar) or a simulated series in **`measurement.series`** (if vector/functional, e.g. a simulated spectrum).
4.  **No Uncertainty = Invalid**: Every computational descriptor carries its `uncertainty`: an estimate (error bars from method benchmarking, ensemble variance), or `basis: "not_reported"` when the source gives none (Descriptors, section 4).
5.  **Uncertainty Location**: Uncertainty is never encoded in the Computation block itself; all uncertainty is asserted exclusively at the Descriptor level.

## 5. Treatment of Pourbaix Diagrams (Explicit)

Full Pourbaix diagrams are **never embedded** in the record.

**Handling:**
1.  **The Diagram**: Stored as an Asset (JSON/image/binary) generated by tools like Pymatgen/ASE.
2.  **The Claims**: What reasoning needs is extracted as descriptors, one record per point of the diagram that matters. The point is a condition, so it stands in the record's `context`, never in the descriptor's name or `at`.
    *   *Context*: `context.electrochemistry` with `pH` 7, `potential_setpoint_V` -1.2 and `potential_scale` `SHE`
    *   *Descriptor*: `{"name": "pourbaix_stability.stable_phase", "kind": "categorical", "source": "auto", "value": "Cu", "uncertainty": {"confidence": 0.9, "basis": "method"}}`, its `definition` saying that the confidence comes from the distance to the hull.

This lets agents reason about stability ("Is Cu stable at pH 7?") by querying a descriptor rather than parsing a graphical polygon map.

## 6. Relationship to Measurement and Simulation

The Computation block mirrors the **Measurement** block structure:
*   **Measurement**: Reports *Observed* Evidence (Payloads) + Interpretation (Descriptors).
*   **Computation**: Reports *Simulated* Evidence (Payloads) + Prediction (Descriptors).
*   **Simulation Domain**: When `record_domain="simulation"`, the *Simulated Observables* (e.g., the calculated spectrum) live in **`measurement.series` with `role: "simulated_observable"`** — the same axes as experimental data, so overlays are a trivial query. The Computation block declares only HOW they were produced.
*   **Comparison**: Comparing a computed with a measured result gives a **Similarity Descriptor** (e.g., `cosine_similarity`) that names the other record in `relative_to.record_id`.

## 7. Method Declaration Fields

The JSON schema defines structured properties within the `computation` block. **In schema v1.05 the block is LOCKED (`additionalProperties: false`)**: it is a METHOD DECLARATION block — it declares HOW a result was produced, never the numerical results themselves, and unknown keys are rejected with a message listing the allowed fields.

The fields split into a **universal method substrate** (`computation.method`, §7.1 — applies to ANY simulation, from a DFT energy to a simulated XAS spectrum) and **electrocatalysis-specific subblocks** (`slab_model`, `potential_method`, `transition_state`, §7.2–7.4) that are present only for surface/electrochemical workflows. A computed spectrum adds `computation.spectroscopy` (§7.7).

### 7.1 `computation.method` (universal)

Declares the core method settings for any simulation — DFT, MD, machine-learning potentials, or simulated spectroscopy of any material. Must specify the method family, the code and, for DFT, the functional; the code version whenever it is known.

**Required on every calculation (enforced 2026-09-27).** A record that is a calculation (`system.domain: computational`, a computational `system.technique`, or `source_type: computation`) declares the method fields listed in the vocabulary, below: `computation.method_requirements` (`family` and `code`, for every calculation) and `computation.method_requirements_by_family` (what a given family adds, such as `functional_name` for the density-functional families). A missing family is `COMPUTATION_METHOD_MISSING`, any other missing field `COMPUTATION_METHOD_INCOMPLETE`. `family` always takes a listed term. For the functional, the code and the core-hole treatment write `"not_reported"` when the source does not state them; every consumer reads it as unknown. Leave out any other setting the source does not state, and never fill in a usual value. The requirements are data, so a family gains a requirement through a vocabulary proposal, with no change to the validator. A calculation reported in a paper copies the method the paper states and keeps `source_type: literature`, with the authors' group in `attribution.produced_by` (Record-Overview).

**A calculation you ran can be rerun from its record.** Its structure and its code input files travel with it, as inline `content` on their assets or at a public `uri` (Assets, `INPUT_NOT_REACHABLE`); the method fields here say what the inputs mean.

**The code has one home: `computation.method.code` (with `code_version`).** It is free text, not a closed list, so any code is accepted: use its usual name, join chained codes in order with `" + "` (`"VASP + OCEAN"`), and write `"not_reported"` when the source does not say. `system.instrument` describes measurement hardware and stays empty for a calculation; a `system.configuration` key named `code`, `*_code` or `code_version` is rejected too (`CODE_OUTSIDE_METHOD`). The computer a calculation ran on is `system.facility` (`facility_name`, `organization`, `cluster`).

| Property | Type | Description |
| :--- | :--- | :--- |
| `family` | enum | `DFT`, `DFT_U`, `hybrid_DFT`, `AIMD`, `classical_MD`, `CHE`, `microkinetic`, `machine_learning`, `semi_empirical`, `BSE` (Bethe-Salpeter spectra, e.g. OCEAN), `multiple_scattering` (e.g. FEFF), `multiplet` (e.g. CTM4XAS, Quanty) |
| `functional_class` | enum | `LDA`, `GGA`, `meta_GGA`, `hybrid`, `double_hybrid`, `RPA` |
| `functional_name` | string | Specific functional (e.g., `PBE`, `RPBE`, `BEEF-vdW`, `HSE06`). With a Hubbard U: `PBE+U`, `family` `DFT_U`, and the U of each element and shell in `notes` (`U: Cu 3d 3 eV`) |
| `basis_type` | enum | `planewave`, `LCAO`, `real_space`, `mixed` |
| `pseudopotential` | string | The library, version and label of each, when known (`VASP PBE.54 PAW: Cu_pv, O`); otherwise the type: `PAW`, `ultrasoft`, `norm_conserving`, `GBRV`, `SG15` |
| `cutoff_eV` | number | Planewave kinetic energy cutoff |
| `spin_treatment` | enum | `none`, `collinear`, `noncollinear`, `SOC` |
| `dispersion` | enum | `none`, `D2`, `D3`, `D3BJ`, `TS`, `MBD`, `dDsC`, `vdW_DF`, `vdW_DF2`, `rVV10` |
| `relativistic` | enum | `none`, `scalar`, `full` |
| `kpoints` | string | Brillouin zone sampling (e.g., `"3x3x1 Monkhorst-Pack"`, `"Gamma-only"`) |
| `smearing` | object | `method` (enum: `Gaussian`, `Methfessel-Paxton`, `Fermi-Dirac`, `tetrahedron`, `cold`) + `width_eV` |
| `convergence` | object | `energy_eV`, `force_eV_per_A`, `stress_kbar` |
| `code` | string | Simulation code name (e.g., `VASP`, `Quantum ESPRESSO`, `JDFTx`, `CP2K`, `GPAW`) |
| `code_version` | string | Code version string (e.g., `6.5.1`) |
| `core_hole_treatment` | string | Core-hole treatment for simulated spectroscopy, e.g. `FCH`, `XCH`, `ICORELEVEL=1`, `none` — the hook that makes a simulated XAS/XPS spectrum of an arbitrary material a first-class record |
| `notes` | string | A setting no field above holds |

**Boundary with Context**: If changing a parameter would change the physical system (solvation, temperature, potential), it belongs in Context. If it is a numerical choice for the same physical system (functional, cutoff, k-points), it belongs in `computation.method`. See the Context page, Section 3.5 for the full boundary definition.

### 7.2 `computation.slab_model` (electrocatalysis)

Parameters specific to periodic surface slab calculations. Only relevant when `sample.sample_form = "slab_model"`.

| Property | Type | Description |
| :--- | :--- | :--- |
| `surface_facet` | string | e.g., `"111"`, `"100"`, `"211"` |
| `supercell` | string | e.g., `"4x4"`, `"4x3"` |
| `layers` | number \| string | Number of atomic layers |
| `fixed_layers` | string | e.g., `"bottom 2"` |
| `vacuum_A` | number | Vacuum thickness in Angstroms |
| `lattice_constant_A` | number | In-plane lattice parameter |
| `dipole_correction` | boolean \| string | Whether dipole correction is applied |
| `adsorbate_coverage` | string | What covers the surface and how much, e.g. `"1/9 ML CO*"`, `"clean"`. Another coverage is another model, so another record |
| `notes` | string | What else defines the slab: the termination, the strain, which atoms were substituted |

### 7.3 `computation.potential_method` (electrocatalysis)

How the electrochemical potential is treated. This is the single most important field for valid comparison between electrochemical DFT studies.

| Property | Type | Description |
| :--- | :--- | :--- |
| `type` | enum | See vocabulary below |
| `target_potential_V_SHE` | number | The potential the method was run at, vs SHE. The potential the result stands for is also stated in `context.electrochemistry` (`potential_setpoint_V`, `potential_scale`), where a search looks for it |
| `SHE_work_function_eV` | number | Assumed SHE work function (typically 4.4–4.8 eV) |
| `solvent_model` | string | e.g., `VASPsol`, `GLSSA13`, `CANDLE` |
| `dielectric_constant` | number | Solvent dielectric constant |
| `notes` | string | How the potential was set or corrected, when the fields above do not say it |

**Potential method vocabulary**:

| Value | Description | Electron count |
| :--- | :--- | :--- |
| `vacuum` | No solvent, no potential | Fixed |
| `CHE` | Computational Hydrogen Electrode (post-processing only) | Fixed |
| `implicit_solvent_PZC` | Implicit solvent at potential of zero charge | Fixed |
| `fixed_NELECT` | Fixed electron count approximation to target potential | Fixed (user-chosen) |
| `grand_canonical` | Duan method: NELECT optimized at target potential | Variable (optimized) |
| `constant_potential` | Self-consistent constant-potential method (e.g., SJM) | Variable (self-consistent) |
| `joint_DFT` | Joint density functional theory (e.g., JDFTx) | Variable |

### 7.4 What the energies are: `output_quantity`, `corrections_applied`, `energy_reference`

| Field | Type | Content |
|---|---|---|
| `output_quantity` | string | What kind of quantity the descriptors report. For an energy, one of the listed terms: `E_DFT`, `E_DFT_plus_ZPE`, `delta_E`, `delta_G_CHE`, `delta_G_grand_canonical`, `activation_energy_raw`, `activation_energy_ZPE`, `activation_free_energy`. For another output, a short term of the same kind: `simulated_spectrum`, `relaxed_geometry`. (`adsorption_energy` is a *descriptor* name, not an `output_quantity`.) |
| `corrections_applied` | object | `true` or `false` for each correction: `dispersion`, `zero_point_energy`, `entropy`, `thermal`, `solvation`, `PCET`, `grand_canonical`. Leave out one the source does not mention. |
| `energy_reference` | string | What the energies are measured from, in one line: `"CO(g) and the clean slab"`, `"RHE via CHE"`, `"gas-phase H2 and H2O"`. An adsorption or formation energy means nothing without it. For a computed spectrum it repeats in one line what `measurement.energy_axis` states. |
| `notes` | string | A detail of the declaration that no field holds. Never the purpose of the calculation. |

**Agent reasoning contract**: two activation-barrier descriptors from different records can only be compared if their `computation.output_quantity` values match AND their `corrections_applied` flags and `energy_reference` agree. A raw DFT barrier is **not** equivalent to a grand-canonical free-energy barrier — differences of 0.3–0.7 eV have been observed.


### 7.5 `computation.transition_state` (electrocatalysis)

Parameters for transition state search calculations. Only relevant for barrier calculations.

| Property | Type | Description |
| :--- | :--- | :--- |
| `method` | enum | `NEB`, `CI-NEB`, `dimer`, `string`, `IRC`, `growing_string` |
| `images` | number | Number of NEB images |
| `reaction` | string | e.g., `"CO* + CO* → OCCO*"` |
| `n_electrons_transferred` | number | 0 for chemical steps, 1+ for PCET steps |
| `notes` | string | What else defines the path, e.g. how the end points were chosen |

### 7.6 Intent Records and the Computation Block

For `record_type = "intent"`, the computation block declares the **planned** method and output quantity. No payload vectors or descriptors are expected. When the calculation is executed, the resulting `record_type = "evidence"` record should replicate the computation block from the intent and add descriptors. An agent can compare the two computation blocks to detect methodology drift between plan and execution.

### 7.7 `computation.spectroscopy` (computed spectra)

A computed spectrum declares its method family: `BSE` for a Bethe-Salpeter calculation (OCEAN, for example),
`multiple_scattering` for a real-space multiple-scattering code (FEFF), `multiplet` for a multiplet code (CTM4XAS,
Quanty). A `BSE` calculation also declares `functional_name` and `core_hole_treatment`
(`computation.method_requirements_by_family`; `"not_reported"` when the source does not say). The ground-state
DFT run behind it is part of the same calculation: its base functional is `functional_name` (`PBE`; a Hubbard U
is written with it in `measurement.energy_axis.gauge.functional`, `PBE+U (Cu 3 eV)`), its code is joined in
`code` (`"Quantum ESPRESSO + OCEAN"`).

`computation.spectroscopy` says what was computed and how it was broadened:

| Field | Meaning |
| :--- | :--- |
| `edge` | `element`, `shell` and `label` of the absorption edge, e.g. `Cu`, `1s`, `Cu K`. |
| `broadening` | `mode` (`conventional`: the core-hole lifetime sets the Lorentzian; `HERFD`: the final-state width of the selected emission line sets it), `lorentzian_hwhm_eV` (a half width: core-hole width tables list full widths) and `gaussian_fwhm_eV` with a source for each width (`lorentzian_source`, `gaussian_source`), and the `sweep` of {`lorentzian_hwhm_eV`, `gaussian_fwhm_eV`} pairs the feature positions were also computed at. |
| `transition` | The transition operator, which sets what the spectrum is (below). |
| `site_average` | `absorber_sites` (how many sites were averaged). `polarization` is superseded by `transition.average`; records written before it keep it. |
| `notes` | What else defines the spectrum |

**`transition`: the operator constrains the technique.** A computed spectrum states the operator the code read:

| Field | Meaning |
| :--- | :--- |
| `operator` | `dipole` (e.r, E1); `dipole_quadrupole` (e.r plus the quadrupole term (i/2)(e.r)(k.r), added coherently: E1+E2 only); `momentum_transfer` (the full exp(iq.r), every multipole, for X-ray Raman scattering). |
| `q_inverse_angstrom` | X-ray Raman scattering: the momentum transfer \|q\| = \|k_in - k_out\|, always in inverse angstrom (not the crystallographic s = \|q\|/2pi). |
| `q_as_written` | `value` and `unit` (`inverse_angstrom`, `inverse_bohr`, `inverse_nm`) as the input writes it, when it does, with the unit in ISAAC's spelling. A code may read a bare number in its own unit (OCEAN reads `length 1.85 inversebohr` as 3.496 inverse angstrom); both statements together make a slip visible (`Q_CONVERSION_MISMATCH`, at more than 1%). |
| `vectors` | The directions used, as unit vectors `[x, y, z]` in the frame `vectors_frame` names (`cartesian`, the default, or `crystal`, which differs in a non-orthogonal cell): for XAS the polarization and, for the quadrupole term, the wave-vector, `{"e": [1, 0, 0], "k": [0, 1, 0]}` (`e` the polarization, `k` the propagation direction of the photon, perpendicular to `e`); for XRS the direction of q, `{"q": [0, 0, 1]}`. Optional `weight`. List only the directions the source states; never invent one. |
| `vectors_frame` | `cartesian` or `crystal` (above). |
| `average` | How the spectra for the listed vectors were combined, in words, e.g. "mean over x, y, z". |
| `energy_eV` | XAS: the photon energy that sets \|k\| for the quadrupole term. XRS: the incident energy, which sets the scattering kinematics; the operator itself depends only on q. |
| `notes` | The code's own keyword for the operator (OCEAN: `dipole`, `quad`, `qRaman`) and anything the fields do not say. |

`momentum_transfer` is X-ray Raman scattering (`system.technique: XRS`, also called NIXS or NRIXS), under any other technique a mismatch; `dipole` and `dipole_quadrupole` are
absorption, and keep the absorption technique the work names (XAS, XANES, EXAFS, HERFD-XAS). For a calculation the
operator the code read decides, whatever its run label says (`XRS_TECHNIQUE_MISMATCH`). An XRS spectrum without its
\|q\| is `XRS_WITHOUT_Q`; a quadrupole term without an (e, k) pair for each vector, with e
not perpendicular to k, or without `energy_eV` is `QUADRUPOLE_WITHOUT_WAVE_VECTOR`. At low q an XRS spectrum takes the dipole shape with an intensity that grows as
q^2; at higher q the monopole (s to s at a K edge) and higher multipoles contribute. Intensities computed with different operators, or at different q, are
not comparable.

How the spectrum's energy axis was aligned and calibrated (the anchor, the core offset, the standard and the
shift) is `measurement.energy_axis` (Measurement, section 3.4); `computation.energy_reference` keeps a one-line
summary of it. Settings a record kept in `system.configuration` before these fields existed (for example
`system.configuration.ocean.alignment` and `.broadening`) are promoted here and to `measurement.energy_axis`;
settings these blocks do not hold stay in `system.configuration`.

## 8. Versioning and Status

As of schema **v1.05**, the Computation block is locked (`additionalProperties: false`) and is **method-declaration-only**: it declares HOW a result was produced and carries no numerical results. Scalar results are Descriptors, simulated spectra/curves are `measurement.series` with `role=simulated_observable`, and raw structures/totals are Assets. It provides the structured method specification documented above (universal `computation.method` plus the electrocatalysis-specific `slab_model`, `potential_method`, and `transition_state` subblocks).

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`computation.method.basis_type`** — Basis set type.
```
planewave, LCAO, real_space, mixed
```

**`computation.method.code`** — Free text, not a closed list: any code is accepted. Use the code's usual name (for example VASP, Quantum ESPRESSO, GPAW, CP2K, ORCA, LAMMPS, COMSOL Multiphysics); a workflow that chains codes joins them in order with ' + '; 'not_reported' when the source does not state it. This is the only place a record states its code (CODE_OUTSIDE_METHOD).

**`computation.method.dispersion`** — Van der Waals dispersion correction.
```
none, D2, D3, D3BJ, TS, MBD, dDsC, vdW_DF, vdW_DF2, rVV10
```

**`computation.method.family`** — Method family for computational records.
```
DFT, DFT_U, hybrid_DFT, AIMD, classical_MD, CHE, microkinetic, machine_learning, semi_empirical, BSE, multiple_scattering, multiplet
```

**`computation.method.functional_class`** — Density functional class.
```
LDA, GGA, meta_GGA, hybrid, double_hybrid, RPA
```

**`computation.method.spin_treatment`** — Spin polarization treatment.
```
none, collinear, noncollinear, SOC
```

**`computation.method_requirements`** — Fields of computation.method that every calculation declares, whatever its method family (COMPUTATION_METHOD_MISSING, COMPUTATION_METHOD_INCOMPLETE). Write 'not_reported' for a value the source does not state; the family is always known.
```
family, code
```

**`computation.method_requirements_by_family`** — Further fields of computation.method that a calculation of the given family declares (COMPUTATION_METHOD_INCOMPLETE); 'not_reported' is accepted. A family missing from this table has only the requirements above. Extend it through a vocabulary proposal.
| family | also required |
|---|---|
| `AIMD` | `functional_name` |
| `BSE` | `functional_name`, `core_hole_treatment` |
| `CHE` | `functional_name` |
| `DFT` | `functional_name` |
| `DFT_U` | `functional_name` |
| `hybrid_DFT` | `functional_name` |

**`computation.output_quantity.quantity`** — The thermodynamic quantity reported in descriptors. Records with different output quantities MUST NOT be compared without correction.
```
E_DFT, E_DFT_plus_ZPE, delta_E, delta_G_CHE, delta_G_grand_canonical, activation_energy_raw, activation_energy_ZPE, activation_free_energy
```

**`computation.potential_method.type`** — Electrochemical potential treatment in the simulation. Critical for valid comparison between records.
```
vacuum, CHE, implicit_solvent_PZC, fixed_NELECT, grand_canonical, constant_potential, joint_DFT
```

**`computation.spectroscopy.broadening.mode`** — How a computed spectrum is broadened. conventional: the core-hole lifetime sets the Lorentzian. HERFD: the final-state width of the selected emission line sets it.
```
conventional, HERFD
```

**`computation.spectroscopy.transition.operator`** — The transition operator of a computed spectrum. dipole: e.r (E1). dipole_quadrupole: e.r plus the quadrupole term, added coherently (E1+E2). momentum_transfer: the full exp(iq.r), for X-ray Raman scattering (XRS).
```
dipole, dipole_quadrupole, momentum_transfer
```

**`computation.spectroscopy.transition.q_as_written.unit`** — Unit of a momentum transfer as the input states it.
```
inverse_angstrom, inverse_bohr, inverse_nm
```

**`computation.spectroscopy.transition.vectors_frame`** — The frame of a computed spectrum's transition vectors.
```
cartesian, crystal
```

**`computation.transition_state.method`** — Transition state search method.
```
NEB, CI-NEB, dimer, string, IRC, growing_string
```

<!-- END GENERATED:vocab -->
