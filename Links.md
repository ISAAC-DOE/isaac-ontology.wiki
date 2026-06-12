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
