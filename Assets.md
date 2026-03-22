# Assets Definition v1.05

## 1. Role and Scope

### 1.1 Definition
The **Assets Block** contains references to external, immutable objects that support the record. It serves as the bridge between the semantic graph (the JSON record) and the archival storage (files, databases, repositories).

Assets are **never** interpreted directly by agents during semantic reasoning. They exist to provide:
*   **Reproducibility**: The exact inputs and code used.
*   **Auditability**: The full raw evidence backing the claims.
*   **Provenance**: The lineage of data transformation.

### 1.2 Separation of Concerns
Assets are distinct from all other blocks:
*   **Not Data Payloads**: They do not contain values for plotting or comparison.
*   **Not Descriptors**: They do not contain queryable claims or conclusions.
*   **Not Context**: They do not describe environmental conditions.

**Normative Rule**: A record must remain syntactically valid and scientifically interpretable even if all referenced Assets are offline or unreachable. The record contains the *Meaning*; the Assets contain the *Evidence Files*.

## 2. Normative Object Structure

Each entry in the `assets` list must contain the following fields.

### 2.1 Mandatory Fields
*   **`asset_id`**: (String) A record-unique, stable identifier (e.g., `raw_scans`, `vis_structure`).
*   **`content_role`**: (Enum) The semantic role of the file (see Section 3).
*   **`uri`**: (String) An opaque, scheme-agnostic locator string. No specific protocol is assumed; resolution is handled by external ISAAC resolvers.
    *   *Examples*: `repo://my-workflow/v1`, `nersc://scratch/job1`, `s3://bucket/data.h5`, `https://doi.org/10.1234/dataset`, `doi://10.1234`
*   **`media_type`**: (String) The IANA Media Type (MIME type) of the resource (e.g., `application/x-hdf5`, `text/plain`).
*   **`sha256`**: (String) The SHA-256 checksum of the resource.
    *   *Constraint*: **Mandatory** for all assets that are content-addressable or mutable by storage systems. Ensures strict fixity and integrity.

### 2.2 Optional Fields
*   **`notes`**: (String) Human-readable description. Not for machine interpretation.

### 2.3 Prohibitions
1.  **No Embedded Data**: Binary blobs (Base64), inline arrays, or file contents must not be stored in the Asset block.
2.  **No Interpretation**: Fields like "quality", "pass_fail", or "measured_value" belong in Descriptors or Measurement QC, not Assets.
3.  **No Semantic Duplication**: Assets must not duplicate information already present in Sample, Context, Measurement, or Descriptors, even if stored in machine-readable form.

## 3. Controlled Vocabulary: `content_role`

The `content_role` defines *why* an asset is attached. Ad-hoc or overloaded roles are prohibited.
**Rule**: Each asset has exactly one content_role. This vocabulary is closed and non-extensible.

### 3.1 Primary Data
*   **Boundary Rule**: `raw_data` MUST reference a single logical file; `raw_data_pointer` MUST reference a container, directory, archive, or dataset bundle.
*   **`raw_data`**: A single logical output artifact from the instrument or simulation engine (e.g., a specific image or spectrum file).
*   **`raw_data_pointer`**: A reference to a container, directory, archive (zip/tar), or HDF5 group holding multiple raw files or a dataset bundle.
*   **`reduction_product`**: An intermediate or final data product derived from raw data (e.g., a background-subtracted spectrum, a merged polarization curve).

### 3.2 Inputs and Definitions
*   **`input_structure`**: A file defining the atomic geometry or system configuration (e.g., POSCAR, .cif, .xyz, .pdb) used as a starting point.
*   **`workflow_recipe`**: A pinned configuration, input deck, run script, or tagged repository state defining *how* the work was executed.
    *   *Definition*: `workflow_recipe` defines how the work was run (inputs, configs, pinned repos).
*   **`processing_script`**: Executable code or notebooks used specifically to transform raw data into the record's Payload or extract Descriptors.
    *   *Definition*: `processing_script` defines how raw outputs were transformed into record payloads or descriptors.

### 3.3 Reference Materials
*   **`calibration_reference`**: Data used to calibrate the primary measurement (e.g., a foil scan, a standard curve).
*   **`auxiliary_reference`**: Related data included for comparison or context (e.g., a literature standard).
*   **`documentation`**: Human-readable manuals, logs, or reports associated with the record.

## 4. Boundaries: Asset vs. Record

| Feature | Queryable Record (Payload/Descriptor) | Asset |
| :--- | :--- | :--- |
| **Purpose** | Automated Reasoning & Filtering | Audit & Reproducibility |
| **Format** | Strictly Structured JSON | Any (Binary, Text, Proprietary) |
| **Size** | Low-latency structured JSON | High-latency bulk objects |
| **Access** | Instant (Value in Schema) | Fetch required |
| **Agent Visibility**| Visible | Opaque |

**Rule**: If an agent needs to filter by a value (e.g., "Find records with T > 300K"), that value **must** be in Context or Descriptors. It cannot be buried in an Asset.

### 4.1 Cross-Block References
Other blocks (Measurement, Computation) may reference assets by their `asset_id` (e.g., `measurement.processing_recipe` pointing to an asset). This creates a linkage trace but does not import the asset's content or semantics into the block.

## 5. Immutability and Versioning

*   **Immutable**: An Asset typically represents a static file. If the file changes, it is a *new* Asset with a new SHA256 and potentially a new URI.
*   **Versioning**: Version control happens at the Asset level, not the Record level.
    *   *Example*: A record may point to `processing_script_v1.py` and `processing_script_v2.py` as two distinct assets if both are relevant.
*   **No Silent Replacements**: Updating the content of a referenced URI without changing the `sha256` or `asset_id` in the record invalidates the record's integrity.

## 6. Simulation-Specific Guidance

For `in_silico` records, the distinction between the **Sample** (Intent) and **Asset** (File) is critical.

*   **Sample Block**: Describes the "Cu(111) slab" object semantically.
*   **Asset (`input_structure`)**: Points to the `POSCAR` file containing the specific coordinates.

**Mapping Table**:
*   `POSCAR` / `input.xyz` / `.cif` $\rightarrow$ `input_structure`
*   Full DFT outputs (`OUTCAR`, `vasprun.xml`) $\rightarrow$ `raw_data_pointer`
*   Wavefunctions (`WAVECAR`), Restart files $\rightarrow$ `raw_data_pointer`
*   Parsed/Reduced Spectra (XDI, CSV) $\rightarrow$ `reduction_product`
*   Input Decks (`INCAR`, `KPOINTS`), Run Scripts $\rightarrow$ `workflow_recipe`

## 7. Minimal Example

```json
"assets": [
  {
    "asset_id": "structure_initial",
    "content_role": "input_structure",
    "uri": "repo://materials/cu_slab/poscar_v1",
    "media_type": "chemical/x-vasp",
    "sha256": "TBD"
  },
  {
    "asset_id": "vasp_output_full",
    "content_role": "raw_data_pointer",
    "uri": "s3://bucket/runs/2025/job_123/outputs.tar.gz",
    "media_type": "application/gzip",
    "sha256": "TBD"
  },
  {
    "asset_id": "dos_data",
    "content_role": "reduction_product",
    "uri": "s3://bucket/runs/2025/job_123/dos_processed.json",
    "media_type": "application/json",
    "sha256": "TBD"
  }
]
```

## 8. Common Anti-Patterns

> [!WARNING] Common Mistakes
> *   **Hiding Data**: Putting processed spectra or key results *only* in assets (confuses agents).
> *   **Leaking Provenance**: Putting synthesis notes, history, or preparation details in assets (belongs in **Sample Provenance**).
> *   **Hiding QC**: Putting "pass/fail" decisions or quality assessment logs in assets (belongs in **Measurement QC**).

## Controlled Vocabulary

```yaml
assets.content_role:
  description: "Role of the external file."
  values: [raw_data, raw_data_pointer, reduction_product, input_structure, workflow_recipe, processing_script, calibration_reference, auxiliary_reference, documentation, metadata_snapshot, supplementary_image, other]
```
