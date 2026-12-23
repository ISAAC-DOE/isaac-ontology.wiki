# Links Definition v1.05

## 1. Definition and Scope

### 1.1 Definition
The **Links Block** is a list of typed, directional relationships from the current record to other ISAAC records — the way one record says how it relates to other evidence in the graph.

### 1.2 Scope
*   **Record-to-Record Only**: Links connect ISAAC Record IDs. They never point to files (Assets), external URLs, or raw data.
*   **Directional**: A link is an assertion from the Source (current record) to the Target.
*   **No Implied Correctness**: The existence of a link does not imply that the target is correct, valid, or superior, unless the relationship type explicitly states so.

**Normative Rule**: Links are optional. However, if present, they must adhere strictly to the controlled vocabulary defined below. Ad-hoc string relationships are invalid.

## 2. Normative Object Structure

Each entry in the `links` list must contain the following fields.

### 2.1 Mandatory Fields
*   **`rel`**: (Enum) The type of relationship. Closed vocabulary — see the Controlled Vocabulary section below.
*   **`target`**: (String) The valid `record_id` of the target record.
    *   *Constraint*: Must match the ISAAC Record ID pattern `^[0-9A-Z]{26}$` (a 26-character uppercase ULID). DOIs, URLs, or Asset IDs are prohibited.
*   **`basis`**: (Enum) A short categorical justification for the relationship. Closed vocabulary — see the Controlled Vocabulary section below.

### 2.2 Optional Fields
*   **`notes`**: (String) Human-readable clarification. Not for machine interpretation.

### 2.3 Rules and Prohibitions
1.  **Uniqueness (recommended)**: The tuple `(rel, target, basis)` should be unique within a record. Note: the v1.05 schema does not enforce this (no `uniqueItems`); it is a curation convention, not a validator rule.
2.  **No Free-Text Relations**: `rel` and `basis` must match the v1.05 vocabulary exactly.
3.  **No Embedded Values**: Do not duplicate descriptors or values inside the link object.
4.  **No Asset Linking**: Use the **Assets Block** for files. Links are strictly for Record IDs.

### 2.4 What each relation means

A link runs from this record to its `target`: this record, the relation, then the target. `same_sample_as` is symmetric; every other relation is directed.

No link is required. Most records relate to no other record in a way their source states, and such a record is complete. Do not add a link merely to say "same source" or "same specimen": a shared DOI already groups a source, and identical `sample.sample_id` values already mean one specimen (a local identifier is read within its institution). Another relation may still hold. Sharing a paper, material name, method or instrument is not a stated relation and never justifies a link. Add a link only when the source states the relation for these two records.

| `rel` | This record... |
|---|---|
| `same_sample_as` | ...concerns the same physical object as the target (for a calculation, the identical model: the same structure and settings). When the cited source assigns one identifier to that object and both records can store it, write it in `sample_id` and add no link. When the cited source establishes the identity but the records cannot share one identifier (none is given, they already differ, or the other record cannot be edited), add `same_sample_as` from this record to the other, put in `notes` the shortest passage or locator that establishes the identity, and invent no identifier. If the cited source does not establish the identity, add neither. Pieces of one object, and samples prepared separately from one material, strain or rock, are different specimens. |
| `replica_of` | ...repeats the target's measurement on the same specimen under the same documented protocol and conditions (a technical replicate). A biological replicate, or any new specimen, is not `replica_of`: leave it unlinked. A re-run of a calculation on the same inputs is no relation. |
| `derived_from` | ...is a specimen the source says was produced from the target specimen, or a value the source says was computed from the target result. Link only the immediate parent. Also: the evidence record of a plan links to its `intent` record, and a `synthesis` record links to each record it was computed from ([Record-Overview](Record-Overview), section 8). |
| `intended_comparison_target` | ...uses the target as a control, reference or baseline that the source explicitly assigns. A shared figure is not enough. It asserts that role, not agreement. |
| `follows` | ...is the immediately next step of one stated protocol, or the immediately next stage of one specimen; or an `intent` record that revises an earlier one. Separately prepared compositions, doses or samples are not a sequence. |
| `calibration_of` | ...is the reference spectrum, standard or instrument response that the target uses for calibration (the link points from the calibration to the measurement it serves). A standard used only for comparison is `intended_comparison_target`. For a computed series, the anchor calculation links `calibration_of` to each record that uses its core offset, and each of those names the anchor in `measurement.energy_axis.gauge.anchor_record_id` (Measurement, section 3.4). |
| `validates`, `invalidates` | ...was made to test the target result, and the source itself reports agreement (`validates`) or disagreement (`invalidates`). "Consistent with earlier work" is not enough. The link repeats what the source says; the writer of the record never judges. |

A material name, formula, cell line, strain, catalog number or batch code is not a `sample_id`: identical identifiers make one specimen, so a shared name written there merges different specimens. Specimens prepared from one batch are different specimens; no relation means "same batch", so describe the preparation in `sample.material`, and link two of them only when the source states a relation in this table. An identity-preserving repeat may be `replica_of` or `follows`; a new specimen made from an old one is `derived_from` only.

`basis` names the kind of evidence behind a link, from the controlled vocabulary at the end of this page (for example `replicate_preparation`, `shared_reference_state`, `matched_operating_conditions`). `same_sample_id` means the two records state the same `sample.sample_id`, which already makes them one specimen, so such a link adds nothing. If no listed basis fits, use `unspecified` and say in `notes` where the source states the relation.

## 3. Agent Reasoning Contract

1.  **Traversal**: Agents may traverse links to assemble comparison sets (`intended_comparison_target`), trace lineage (`derived_from`), group replicates (`replica_of`), or follow a measurement to its calibration standard (`calibration_of`) — across any domain, e.g. linking an XRD or XAS record to another spectrum of the same sample.
2.  **Inference**: Agents **must not** infer agreement or disagreement between records unless `rel` is explicitly `validates` or `invalidates`.
3.  **Neutrality**: `intended_comparison_target` says that the source compares the two, not that they are alike.
4.  **Cycles Allowed**: Graph cycles are not prohibited, so agents should not assume the graph is a Directed Acyclic Graph (DAG).
5.  **Both Ends**: Declare a link once, on one of the two records. A record uploaded on its own can name only records that already exist, so the newer record usually carries the link; a batch that generates its IDs in advance may link either way. Do not add a second link back from the other record. A link reads from the record that declares it to its target, so it is never turned around: when only the older record can state the relation (a standard measured before the spectrum it is `calibration_of`), its owner adds the link there. That edit makes a new version; otherwise leave older records as they are. The repository indexes each link from both ends: `GET /records/<id>/neighbors` returns the links a record declares and the links other records declare to it, each marked with the side that declared it (see [[Query-API]]).

## 4. Minimal Examples

### Example 1: Simulation Comparing to Experiment
```json
"links": [
  {
    "rel": "intended_comparison_target",
    "target": "01JFH7M0Q2B8K1J6N9S4Y3D7A1",
    "basis": "matched_operating_conditions",
    "notes": "Simulated spectrum vs HERFD data."
  }
]
```

### Example 2: Workflow Lineage
```json
"links": [
  {
    "rel": "derived_from",
    "target": "01JFH3Q8Z1Q9F0XG3V7N4K2M8C",
    "basis": "analysis_pipeline_output"
  }
]
```

### Example 3: Intent-to-Evidence Lifecycle
When a calculation specified in an intent record is executed, the resulting evidence record links back:
```json
"links": [
  {
    "rel": "derived_from",
    "target": "01JRGDFTINTENT0OCCONEB0001",
    "basis": "matched_computational_method",
    "notes": "Evidence produced by executing the CI-NEB calculation specified in the intent record."
  }
]
```

If the plan is revised before execution, the revised intent links to the original:
```json
"links": [
  {
    "rel": "follows",
    "target": "01JRGDFTINTENT0OCCONEB0001",
    "basis": "unspecified",
    "notes": "Revised plan: changed k-points from 1x1x1 to 5x3x1."
  }
]
```

## 5. Design Principles

1.  **Links Build the Graph; Descriptors Make the Claims**: Use Links to connect records; use Descriptors to interpret the nodes. If you can query it (e.g., "value > 5"), it belongs in Descriptors, not Links.
2.  **Strict Typing**: Every link must have a strictly typed `rel`.

<!-- BEGIN GENERATED:vocab -->
## Controlled Vocabulary (generated from `data/vocabulary.json`, schema v1.05)

> Do not hand-edit between the GENERATED markers — regenerate with `tools/generate_wiki_vocab.py`. CI fails when this section is stale. Values listed here are exactly what the validator accepts.

**`links.basis`** — Categorical justification for a link relationship.
```
same_absorber_edge, matched_operating_conditions, shared_reference_state, same_workflow_version, identical_geometry, analysis_pipeline_output, replicate_preparation, same_sample_id, shared_analysis_method, shared_material_batch, matched_computational_method, unspecified
```

**`links.rel`** — Semantic relationship type.
```
derived_from, intended_comparison_target, calibration_of, same_sample_as, replica_of, follows, validates, invalidates
```

<!-- END GENERATED:vocab -->
