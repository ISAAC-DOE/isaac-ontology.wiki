# Links Definition v1.05

## 1. Definition and Scope

### 1.1 Definition
The **Links Block** is a list of typed, directional relationships from the current record to other ISAAC records. It answers the question: *How is this record related to other evidence in the graph?*

### 1.2 Scope
*   **Record-to-Record Only**: Links connect ISAAC Record IDs. They never point to files (Assets), external URLs, or raw data.
*   **Directional**: A link is an assertion from the Source (current record) to the Target.
*   **No Implied Correctness**: The existence of a link does not imply that the target is correct, valid, or superior, unless the relationship type explicitly states so.

**Normative Rule**: Links are optional. However, if present, they must adhere strictly to the controlled vocabulary defined below. Ad-hoc string relationships are invalid.

## 2. Normative Object Structure

Each entry in the `links` list must contain the following fields.

### 2.1 Mandatory Fields
*   **`rel`**: (Enum) The type of relationship (see Section 3). **Closed Vocabulary**.
*   **`target`**: (String) The valid `record_id` of the target record.
    *   *Constraint*: Must match the ISAAC Record ID pattern (e.g., ULID). DOIs, URLs, or Asset IDs are prohibited.
*   **`basis`**: (Enum) A short categorical justification (see Section 4). **Closed Vocabulary**.

### 2.2 Optional Fields
*   **`notes`**: (String) Human-readable clarification. Not for machine interpretation.

### 2.3 Rules and Prohibitions
1.  **Uniqueness**: The tuple `(rel, target, basis)` must be unique within a record.
2.  **No Free-Text Relations**: `rel` and `basis` must match the v1.05 vocabulary exactly.
3.  **No Embedded Values**: Do not duplicate descriptors or values inside the link object.
4.  **No Asset Linking**: Use the **Assets Block** for files. Links are strictly for Record IDs.

## 5. Agent Reasoning Contract

1.  **Traversal**: Agents may traverse links to assemble comparison sets (`intended_comparison_target`), trace lineage (`derived_from`), or group replicates (`replica_of`).
2.  **Inference**: Agents **must not** infer agreement or disagreement between records unless `rel` is explicitly `validates` or `invalidates`.
3.  **Neutrality**: A link of `intended_comparison_target` is a neutral assertion of relevance, not a judgment of similarity.
4.  **No Cycles Assumption**: Graph cycles are not prohibited, but agents should not assume the graph is a Directed Acyclic Graph (DAG).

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

1.  **Links Connect Evidence, Not Meaning**: Use Links to build the graph; use Descriptors to interpret the nodes.
2.  **Descriptors Make Claims; Links Build the Graph**: If you can query it (e.g., "value > 5"), it belongs in Descriptors, not Links.
3.  **Strict Typing**: Ambiguity is the enemy of automated reasoning. Every link must have a strictly typed `rel`.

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
