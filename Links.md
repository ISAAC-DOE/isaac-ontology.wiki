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

## 5. Agent Reasoning Contract

1.  **Traversal**: Agents may traverse links to assemble comparison sets (`intended_comparison_target`), trace lineage (`derived_from`), group replicates (`replica_of`), or follow a measurement to its calibration standard (`calibration_of`) — across any domain, e.g. linking an XRD or XAS record to another spectrum of the same sample.
2.  **Inference**: Agents **must not** infer agreement or disagreement between records unless `rel` is explicitly `validates` or `invalidates`.
3.  **Neutrality**: A link of `intended_comparison_target` is a neutral assertion of relevance, not a judgment of similarity.
4.  **Cycles Allowed**: Graph cycles are not prohibited, so agents should not assume the graph is a Directed Acyclic Graph (DAG).
5.  **Both Ends**: Declare a link once, on one of the two records. A record uploaded on its own can name only records that already exist, so the newer record usually carries the link; a batch that generates its IDs in advance may link either way. A link back from the other record adds nothing. Leave older records as they are: links are part of a record's scientific content, so editing one to add a link flags every project that cited it for review. The platform indexes each link from both ends: `GET /records/<id>/neighbors` returns the links a record declares and the links other records declare to it, each marked with the side that declared it (see [[Query-API]]).

## 6. Minimal Examples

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

## 7. Design Principles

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

## Links as independence signals

Beyond navigation, two link types tell a consumer that evidence is **not independent**:

*   **`same_sample_as`** — the two records measure the same specimen. One preparation, one
    history: they can be wrong together.
*   **`replica_of`** — this record is a deliberate repeat of its target.

The discovery engine groups cited evidence by shared cause of error, and these links are the
strongest signal it reads. For projects created under policy 66 or later, a record's specimen
is its sample group: every record joined to it by `same_sample_as` links, whichever record
declared each link and through any number of other records, plus every record with the same
`sample.sample_id` (see [[Sample]]). Records in one group corroborate a hypothesis like **one**
measurement and do not raise `n_decisive`. A `replica_of` link ties its two records, whichever
declared it; two replicates of one record stay independent of each other, because each is a
new draw of the specimen's error. The groups are frozen into each verdict when it is
evaluated, so a score is reproducible; when a later record changes a group, the project
briefing flags the verdict for re-evaluation. A group is unresolved when it states two
different `sample_id` values from one issuer (two globally unique ids, or two local ids of one
organization), or when it holds more than 5,000 records; a verdict citing an unresolved group
moves belief but cannot add to `n_decisive` until it is re-evaluated. Records sharing only an instrument-and-session, or only an organization, are
weaker cases of the same idea: see [[System]] and [[Attribution]].

**Silence is not correlation.** A record declaring no such link and no session is treated as
independent: the platform will not infer overlap from a missing field. The practical
consequence runs the other way — un-recorded provenance is scored as independence that may not
have been earned.
