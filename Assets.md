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

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`assets.content_role`** — Role of the external file.
```
raw_data, raw_data_pointer, reduction_product, input_structure, workflow_recipe, processing_script, calibration_reference, auxiliary_reference, documentation, metadata_snapshot, supplementary_image, other
```

<!-- END GENERATED:vocab -->
