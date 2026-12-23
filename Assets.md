# Assets Definition v1.05

## 1. Role and Scope

### 1.1 Definition
The **Assets Block** contains references to external, immutable objects that support the record. It is the bridge between the semantic graph (the JSON record) and the archival storage that holds the underlying files.

An agent never needs to open a file to understand the record. What an asset says about its file (the citation, the database entry, how a figure was read) is part of the record; the file itself exists to provide:
*   **Reproducibility**: The raw measurement files and processing scripts (or, for computation, the inputs and code).
*   **Auditability**: The full raw evidence backing the claims.
*   **Provenance**: The lineage of data transformation.

### 1.2 Separation of Concerns
Assets are distinct from all other blocks — they never hold data payloads, descriptors, or context. The full distinction is laid out in the Boundaries table in [Section 3](#3-boundaries-asset-vs-record). The one exception to "files stay outside" is the text of a small input file, in `content` (section 2.2).

**Normative Rule**: A record must remain syntactically valid and scientifically interpretable even if all referenced Assets are offline or unreachable. The record contains the *Meaning*; the Assets contain the *Evidence Files*.

## 2. Normative Object Structure

Each entry in the `assets` list must contain the following fields.

### 2.1 Mandatory Fields
The schema requires exactly four fields on every asset: `asset_id`, `content_role`, `uri`, and `sha256`.

*   **`asset_id`**: (String) A record-unique, stable identifier (e.g., `raw_scans`, `vis_structure`).
*   **`content_role`**: (Enum) The semantic role of the file (see the [Controlled Vocabulary](#controlled-vocabulary-generated-from-datavocabularyjson-schema-v105) section below).
*   **`uri`**: (String) Where the file lives. Only `https://` and DOIs are public: anyone can open them. Other schemes and paths (`repo://my-workflow/v1`, `nersc://scratch/job1`, `s3://bucket/data.h5`, `file://...`) name a location only some people can reach; ISAAC resolves none of them, so a file a reader needs also travels as `content` (below).
    *   *Examples*: `https://doi.org/10.1234/dataset`, `nersc://scratch/job1`
    *   Any DOI counts as a cited publication, your own dataset's included: give the asset a `citation` with its `relation`, for your own data `reports_this_work` (below).
*   **`sha256`**: (String) The SHA-256 of the bytes the asset's `uri` returns, or of `content` (as UTF-8 bytes) when the asset carries its text inline, ensuring strict fixity and integrity. A paper cited by its DOI takes `not_available_literature_source`, even when you hold a PDF or a text extract of it. Any other resource you do not hold, or cannot hash, takes `not_available`. A string of zeros reads as a real checksum; do not use it. A URI may need sign-in (a file server, object store or shared file system the record's readers can open); a path that exists only on the writing machine is no asset.

### 2.2 Recommended / Optional Fields
*   **`content`**: (String) The file's text, inline, so that a reader holds the file itself. **A calculation you ran
    carries what it takes to rerun it** (`source_type: computation`, `INPUT_NOT_REACHABLE`): the small text files the
    code read (the structure, `content_role: input_structure`; the input deck and k-points, `workflow_recipe`) travel
    in full, as `content` or at a public `uri`. A location only you can open is where the file came from, not a copy a
    reader can use.
    *   **Copy, never write:** copy a file you hold unchanged; never retype, complete or cut it. If you cannot include a
        file, leave `content` out and name the gap in `notes`.
    *   **Hash the copy:** `sha256` is required with `content` and is the SHA-256 of that text as UTF-8 bytes
        (`INLINE_CONTENT_CHECKSUM_MISMATCH`); `uri` keeps the original location.
    *   **Small text only:** up to 100 kB per file (`INLINE_CONTENT_TOO_LARGE`). Binary files and bulk outputs
        (wavefunctions, trajectories, raw detector data) stay at their `uri`.
    *   **What never goes inline:** a file whose license forbids copying it (a VASP POTCAR) and anything holding
        credentials. Attach a licensed input with `redistribution: restricted`, its `sha256` and its name (and name it
        in `computation.method.pseudopotential` by library, version and label): a reader obtains it under that
        license, so `INPUT_NOT_REACHABLE` does not ask for it, and `RESTRICTED_FILE_INLINED` flags a copy. Paths and
        account names in an input you inline are published with it.
    *   **The rest of the rerun:** the code and version, and each pseudopotential's library, version and label, are in
        `computation.method`; a calculation that reads another (a spectrum on a ground state) links to that record with
        `derived_from`, and that record carries its own inputs. A record from a database (`source_type: database`)
        points to the database entry, and a literature record cites its paper.

    ```json
    {"asset_id": "ocean_input", "content_role": "workflow_recipe", "media_type": "text/plain",
     "uri": "file:///global/cfs/cdirs/m0000/me/run/CuKedge.in",
     "sha256": "<SHA-256 of the content>",
     "content": "dft qe\npp_database ONCVPSP-PBE-PDv0.4-stringent\nedges { -1 1 0 }\nscreen.shells { 9.5 }\n<the rest of the file, unchanged>",
     "notes": "OCEAN input as run, inline."}
    ```
*   **`redistribution`**: (Enum) `restricted` when the file's license forbids copying it (a VASP POTCAR); `open`, the default when absent, otherwise. See `content` below.
*   **`media_type`**: (String) The IANA Media Type (MIME type) of the resource (e.g., `application/x-hdf5`, `text/plain`). Strongly recommended for every asset, but **not** schema-required.
*   **`notes`**: (String) Human-readable description. Not for machine interpretation.
*   **The source of a literature record (required, `LITERATURE_CITATION_MISSING`)**: a record with `source_type: literature` carries at least one asset that identifies the paper: `citation {authors, title, journal, year, doi, relation: "source"}` with `uri: "https://doi.org/<doi>"` and `content_role: documentation`. A source without a DOI gives `citation.title` and `citation.year`, and as `uri` the page where it can be found. `sha256` is `not_available_literature_source` in both cases when you do not hold the file. A paper cited only as a `reference` is not the record's source.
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
*   **Literature-asset fields**: an asset that is a figure or a table of a publication may say which one and what the publication writes about it. They serve *any* literature-sourced record.

    | Field | Meaning |
    |---|---|
    | `citation` | The publication: `authors`, `title`, `journal`, `year`, `volume`, `pages`, `doi`, and `relation` (above). |
    | `figure_label` | The figure or table as the publication numbers it, `"Fig. 3a"`. |
    | `page` | The page it is on. |
    | `caption_verbatim` | Its caption, word for word. |
    | `caption_highlights` | How the figure was read (below). |
    | `paper_conclusions_about_figure` | (Array) What the authors conclude from it, as quotes. They are the authors' words, never the curator's reading. |
    *   **`caption_highlights`** (open object) is the structured digitization context for a figure. Recurring sub-keys: `panel_scope`, `series`, `error_bars`, `axes` or `x_axis` and `y_axis`, `digitization_rule`, `source_panels`, plus technique-specific caveats (`potential_caveat`, `glyoxal_caveat`, …). Reuse these before inventing a synonym. Use it to record *how* a value was read off a plot (which panel, which trace, whether error bars were captured) so an agent can trust the digitized number.

### 2.3 Prohibitions
1.  **No embedded bulk, binary or restricted data**: Binary blobs (Base64), inline arrays, large files, licensed files (a VASP POTCAR) and credentials are not stored in the Asset block. The text of a small file you may publish, such as a structure or an input file, goes in `content` (above).
2.  **No Interpretation**: Fields like "quality", "pass_fail", or "measured_value" belong in Descriptors or Measurement QC, not Assets.
3.  **No Semantic Duplication** *(editorial guidance)*: Assets should not duplicate information already present in Sample, Context, Measurement, or Descriptors. This is a best practice for clean records, not a rule the validator enforces.

## 3. Boundaries: Asset vs. Record

| Feature | Queryable Record (Payload/Descriptor) | Asset |
| :--- | :--- | :--- |
| **Purpose** | Automated Reasoning & Filtering | Audit & Reproducibility |
| **Format** | Strictly Structured JSON | Any (Binary, Text, Proprietary) |
| **Size** | Low-latency structured JSON | High-latency bulk objects |
| **Access** | Instant (Value in Schema) | Fetch required |
| **Agent Visibility**| Visible | Its description is visible, its bytes are not |

**Rule**: If an agent needs to filter by a value (e.g., "Find records with T > 300K"), that value **must** be in Context or Descriptors. It cannot be buried in an Asset.

### 3.1 Cross-Block References
Another block may name an asset by its `asset_id`: `measurement.processing.recipe_link.target` names the script that processed the data. This creates a linkage trace but does not import the asset's content or semantics into the block.

## 4. Immutability and Versioning

*   **Immutable**: An Asset represents a static file. If the file changes, it is a *new* Asset with a new SHA256 (and potentially a new URI) — updating a referenced URI without updating its `sha256` invalidates the record's integrity.
*   **Versioning**: A new version of a file is a new asset. The record keeps its own versions, which the repository stores ([Query-API](Query-API#correcting-a-record)).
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
| A cited paper, or one of its figures or tables; method notes, README, protocol docs | `documentation` |
| Captured run/environment metadata | `metadata_snapshot` |
| DFT/MD input structure (`POSCAR`, `.cif`, `input.xyz`) | `input_structure` |
| Input decks + run scripts (`INCAR`, `KPOINTS`) | `workflow_recipe` |
| Standalone analysis/processing script | `processing_script` |

### 5.1 Simulation Note

For `in_silico` records, keep the **Sample** (Intent) distinct from the **Asset** (File): the Sample block describes the "Cu(111) slab" object semantically, while an `input_structure` asset carries the `POSCAR` with the specific coordinates, inline in `content` or at a public `uri`, together with the code's input files, so that anyone can rerun the calculation. Full DFT outputs (`OUTCAR`, `vasprun.xml`) and restart files (`WAVECAR`) map to `raw_data_pointer`.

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
    "sha256": "<SHA-256 of the content>",
    "content": "Cu(111) 3x3 slab, CO on top\n1.0\n<the rest of the file, unchanged>"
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
> *   **Leaking Provenance**: Putting how the sample was made only in an asset: the short account belongs in `sample.material.notes`, where agents read it; the full protocol may be an asset.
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

**`assets.redistribution`** — Whether an attached file may be copied. restricted: its license forbids copying it (a VASP POTCAR): named and checksummed, never copied into content. open: may be copied (the default when absent).
```
open, restricted
```

<!-- END GENERATED:vocab -->
