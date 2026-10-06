# Assets Definition v1.05

## 1. Role and Scope

### 1.1 Definition
The **Assets Block** contains references to external, immutable objects that support the record. It is the bridge between the semantic graph (the JSON record) and the archival storage that holds the underlying files.

Assets are **never** interpreted directly by agents during semantic reasoning. They exist to provide:
*   **Reproducibility**: The raw measurement files and processing scripts (or, for computation, the inputs and code).
*   **Auditability**: The full raw evidence backing the claims.
*   **Provenance**: The lineage of data transformation.

### 1.2 Separation of Concerns
Assets are distinct from all other blocks — they never hold data payloads, descriptors, or context. The full distinction is laid out in the Boundaries table in [Section 3](#3-boundaries-asset-vs-record).

**Normative Rule**: A record must remain syntactically valid and scientifically interpretable even if all referenced Assets are offline or unreachable. The record contains the *Meaning*; the Assets contain the *Evidence Files*.

## 2. Normative Object Structure

Each entry in the `assets` list must contain the following fields.

### 2.1 Mandatory Fields
The schema requires exactly four fields on every asset: `asset_id`, `content_role`, `uri`, and `sha256`.

*   **`asset_id`**: (String) A record-unique, stable identifier (e.g., `raw_scans`, `vis_structure`).
*   **`content_role`**: (Enum) The semantic role of the file (see the [Controlled Vocabulary](#controlled-vocabulary-generated-from-datavocabularyjson-schema-v105) section below).
*   **`uri`**: (String) An opaque, scheme-agnostic locator string. No specific protocol is assumed; resolution is handled by external ISAAC resolvers.
    *   *Examples*: `repo://my-workflow/v1`, `nersc://scratch/job1`, `s3://bucket/data.h5`, `https://doi.org/10.1234/dataset`, `doi://10.1234`
*   **`sha256`**: (String) The SHA-256 of the bytes the asset's `uri` returns, ensuring strict fixity and integrity. A paper cited by its DOI takes `not_available_literature_source`, even when you hold a PDF or a text extract of it. Any other resource you do not hold, or cannot hash, takes `not_available`. A string of zeros reads as a real checksum; do not use it. A URI may need sign-in (a file server, object store or shared file system the record's readers can open); a path that exists only on the writing machine is no asset.

### 2.2 Recommended / Optional Fields
*   **`media_type`**: (String) The IANA Media Type (MIME type) of the resource (e.g., `application/x-hdf5`, `text/plain`). Strongly recommended for every asset, but **not** schema-required.
*   **`notes`**: (String) Human-readable description. Not for machine interpretation.
*   **The source of a literature record (required, `LITERATURE_CITATION_MISSING`)**: a record with `source_type: literature` carries at least one asset that identifies the paper: `citation {authors, title, journal, year, doi, relation: "source"}` with `uri: "https://doi.org/<doi>"` and `content_role: documentation`. A source without a DOI gives `citation.title` and `citation.year`. A paper cited only as a `reference` is not the record's source.
*   **How a cited publication relates to the record (`citation.relation`, enforced 2026-09-27)**. Every publication a record mentions, by a DOI anywhere in the record, is cited by an asset whose `citation` says how it relates:

    | `relation` | Meaning | Then |
    |---|---|---|
    | `source` | the record's numbers were taken from this publication, its figures, tables, supplementary information or data repository | the record is `source_type: literature` |
    | `reports_this_work` | the publication reports the same measurement or calculation, and the numbers come from the producer's own data | any source type |
    | `reference` | related work: a method paper, the experiment a calculation models, a comparison | any source type |

    A record that is not `source_type: literature` or `database` is rejected when it mentions a publication without this relation (`CITATION_RELATION_UNDECLARED`), and when it shows that its numbers came from a publication (`LITERATURE_SOURCE_UNDECLARED`): a relation `source`, a processing step in `measurement.processing.publication_extraction_steps`, references to the source's figures (`source_figure_ref(s)`), or figure captions and page numbers on an asset. A DOI that identifies the material in `sample.material.identifiers` needs no citation.
*   **The entry of a database record (`database_entry`, required, `DATABASE_ENTRY_MISSING`)**: a record with `source_type: database` carries an asset with `database_entry {database, entry_id, collection, version}`: `database` names the database, `entry_id` is the database's own identifier for the entry, `collection` the dataset or publication the database files it under, `version` the database release when entries are versioned. The asset `uri` opens the entry, or its collection when the database has no page per entry:

    ```json
    {"asset_id": "database_entry", "content_role": "raw_data_pointer",
     "uri": "https://www.catalysis-hub.org/publications/PasumarthiDoubleLayer2023",
     "sha256": "not_available",
     "database_entry": {"database": "Catalysis-Hub", "entry_id": "452799",
                        "collection": "PasumarthiDoubleLayer2023"}}
    ```
*   **Literature-asset fields**: Assets ingested from a publication may also carry `citation`, `caption_verbatim`, `caption_highlights`, `figure_label`, `page`, and `paper_conclusions_about_figure` to preserve the bibliographic and figure context of the source. These are generic to *any* literature-sourced record (a spectrum digitized from a paper, a reported synthesis yield), not catalysis-specific.
    *   **`caption_highlights`** (open object) is the structured digitization context for a figure. Recurring sub-keys in the corpus (counts of 678): `panel_scope` (335), `series` (323), `error_bars` (243), `axes`/`x_axis`/`y_axis` (~160), `digitization_rule` (44), `source_panels`, `figure_label`, plus technique-specific caveats (`potential_caveat`, `glyoxal_caveat`, …). Reuse these before inventing a synonym. Use it to record *how* a value was read off a plot (which panel, which trace, whether error bars were captured) so an agent can trust the digitized number.

### 2.3 Prohibitions
1.  **No Embedded Data**: Binary blobs (Base64), inline arrays, or file contents must not be stored in the Asset block.
2.  **No Interpretation**: Fields like "quality", "pass_fail", or "measured_value" belong in Descriptors or Measurement QC, not Assets.
3.  **No Semantic Duplication** *(editorial guidance)*: Assets should not duplicate information already present in Sample, Context, Measurement, or Descriptors. This is a best practice for clean records, not a rule the validator enforces.

## 3. Boundaries: Asset vs. Record

| Feature | Queryable Record (Payload/Descriptor) | Asset |
| :--- | :--- | :--- |
| **Purpose** | Automated Reasoning & Filtering | Audit & Reproducibility |
| **Format** | Strictly Structured JSON | Any (Binary, Text, Proprietary) |
| **Size** | Low-latency structured JSON | High-latency bulk objects |
| **Access** | Instant (Value in Schema) | Fetch required |
| **Agent Visibility**| Visible | Opaque |

**Rule**: If an agent needs to filter by a value (e.g., "Find records with T > 300K"), that value **must** be in Context or Descriptors. It cannot be buried in an Asset.

### 3.1 Cross-Block References
Other blocks (Measurement, Computation) may reference assets by their `asset_id` (e.g., `measurement.processing_recipe` pointing to an asset). This creates a linkage trace but does not import the asset's content or semantics into the block.

## 4. Immutability and Versioning

*   **Immutable**: An Asset represents a static file. If the file changes, it is a *new* Asset with a new SHA256 (and potentially a new URI) — updating a referenced URI without updating its `sha256` invalidates the record's integrity.
*   **Versioning**: Version control happens at the Asset level, not the Record level.
    *   *Example*: A record may point to `processing_script_v1.py` and `processing_script_v2.py` as two distinct assets if both are relevant.

## 5. Content-Role Mapping by File Type

Assets are general: the canonical case is a raw measured spectrum of any sample — an XRD pattern, an XPS survey, an XAS scan — and computation files are simply one specialization. The table below maps common file types to the `content_role` enum so the right role is easy to pick.

| Example file | `content_role` |
| :--- | :--- |
| Raw beamline/instrument spectrum (HDF5, `.dat`) | `raw_data` |
| Pointer to a large raw archive (tar, remote run directory) | `raw_data_pointer` |
| Reduced/parsed spectrum (XDI, CSV, JSON) | `reduction_product` |
| Detector image or micrograph | `supplementary_image` |
| Calibration or reference scan | `calibration_reference` |
| Auxiliary lookup or reference file | `auxiliary_reference` |
| Method notes, README, protocol docs | `documentation` |
| Captured run/environment metadata | `metadata_snapshot` |
| DFT/MD input structure (`POSCAR`, `.cif`, `input.xyz`) | `input_structure` |
| Input decks + run scripts (`INCAR`, `KPOINTS`) | `workflow_recipe` |
| Standalone analysis/processing script | `processing_script` |

### 5.1 Simulation Note

For `in_silico` records, keep the **Sample** (Intent) distinct from the **Asset** (File): the Sample block describes the "Cu(111) slab" object semantically, while an `input_structure` asset points to the `POSCAR` file with the specific coordinates. Full DFT outputs (`OUTCAR`, `vasprun.xml`) and restart files (`WAVECAR`) map to `raw_data_pointer`.

## 6. Minimal Examples

A plain ex-situ spectrum of an arbitrary material — the most common Asset case — needs only the raw scan and, optionally, its reduced form:

This page does not include those files, so each `sha256` is `not_available`. For a file you hold, write the SHA-256 of its bytes (`shasum -a 256 <file>`).

```json
"assets": [
  {
    "asset_id": "raw_xas_scan",
    "content_role": "raw_data",
    "uri": "s3://beamline/2026/xas/sample_A_run01.h5",
    "media_type": "application/x-hdf5",
    "sha256": "not_available"
  },
  {
    "asset_id": "reduced_spectrum",
    "content_role": "reduction_product",
    "uri": "s3://beamline/2026/xas/sample_A_run01.xdi",
    "media_type": "text/plain",
    "sha256": "not_available"
  }
]
```

A computation record points at its inputs, bulk outputs, and reduced results:

```json
"assets": [
  {
    "asset_id": "structure_initial",
    "content_role": "input_structure",
    "uri": "repo://materials/cu_slab/poscar_v1",
    "media_type": "text/plain",
    "sha256": "not_available"
  },
  {
    "asset_id": "vasp_output_full",
    "content_role": "raw_data_pointer",
    "uri": "s3://bucket/runs/2025/job_123/outputs.tar.gz",
    "media_type": "application/gzip",
    "sha256": "not_available"
  },
  {
    "asset_id": "dos_data",
    "content_role": "reduction_product",
    "uri": "s3://bucket/runs/2025/job_123/dos_processed.json",
    "media_type": "application/json",
    "sha256": "not_available"
  }
]
```

## 7. Common Anti-Patterns

> [!WARNING] Common Mistakes
> *   **Leaking Provenance**: Putting synthesis notes, history, or preparation details in assets (belongs in **Sample Provenance**).
> *   **Hiding Data or QC**: Putting processed results or "pass/fail" decisions *only* in assets, where agents can't see them — see Prohibitions 1 and 2 in Section 2.3. Results belong in Descriptors/Measurement; QC logs belong in Measurement QC.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`assets.citation.relation`** — How a cited publication relates to the record. source: the record's numbers were taken from this publication, its figures, tables, supplementary information or data repository (the record is then source_type literature). reports_this_work: the publication reports the same measurement or calculation, and the record's numbers come from the producer's own data. reference: related work, such as a method paper or the experiment a calculation models. Required on every cited publication of a record that is not source_type literature or database (CITATION_RELATION_UNDECLARED).
```
source, reports_this_work, reference
```

**`assets.content_role`** — Role of the external file.
```
raw_data, raw_data_pointer, reduction_product, input_structure, workflow_recipe, processing_script, calibration_reference, auxiliary_reference, documentation, metadata_snapshot, supplementary_image, other
```

<!-- END GENERATED:vocab -->
