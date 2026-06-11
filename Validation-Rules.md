# Validation Rules (ISAAC v1.05+)

The ISAAC API validator (`POST /portal/api/validate` and `POST /portal/api/records`) enforces the JSON Schema at `schema/isaac_record_v1.json`. This page lists the rules that are most often relevant when authoring records, especially literature-mined ones.

## Hard rejection rules — your record will not be ingested if any of these fail

### Unknown top-level blocks are rejected

`additionalProperties: false` at the schema root means the validator rejects any record that introduces a top-level field outside the controlled set:

```
isaac_record_version, record_id, record_type, record_domain, source_type,
timestamps, sample, context, system, measurement, descriptors,
computation, assets, links
```

Do not invent a top-level `literature`, `notes`, `paper`, or any other block. If you need to attach citation metadata to a literature record, place it inside an `assets[]` entry with `content_role: "auxiliary_reference"`, the DOI as the `uri`, and a `citation` sub-object alongside the standard `asset_id`/`sha256`/`media_type` fields.

### Anti-pattern descriptor names

The validator rejects descriptor names matching any of these patterns:

| Anti-pattern | Why rejected | Use instead |
|---|---|---|
| `*_magnitude` suffix | Workaround to avoid negative currents; loses sign convention | The canonical name (e.g., `partial_current_density.C2H4`) with the negative value |
| `*_ratio.X_over_Y` | Derived quantity that should be computed downstream | Store both `X` and `Y` separately; compute the ratio at query time |
| `*_normalized*` | Derived; the normalization basis is implicit | Store the un-normalized canonical descriptor; compute the normalization at query time |
| `current_fraction.*` | Mechanism-attribution derivative | Compute from the canonical partial currents |
| `*.partial_sum_*` | Derived sum | Store the individual product FEs; sum at query time |

### Forbidden `at:` sub-field keys on descriptors

The `descriptors[].at` object is constrained to a controlled vocabulary. It exists to label the operating point of a descriptor within a series — never to encode sample identity or canonical operating conditions.

Allowed:
- `temperature_K` (when descriptor is at a temperature different from `context.temperature_K`)
- `time_s` (time within a stability or chronoamperometry series)
- `pressure_bar`
- `feed_CO_partial_pressure_bar`, `CO_partial_pressure_bar`
- `glyoxal_concentration_mM`

Forbidden (every one of these is a sign that the record should have been split into multiple records, one per condition):
- `catalyst`, `sample`, `material`, `electrode` — sample identity belongs in `sample.material.name`
- `potential_V`, `potential_V_vs_RHE`, `current_density_mA_cm-2`, `current_setpoint_mA_cm2` — operating condition belongs in `context.electrochemistry.potential_setpoint_V` or `current_setpoint_mA_cm2`
- `electrolyte`, `pH`, `concentration_M`, `cell_type` — cell context belongs in `context.electrochemistry`

### Performance records must declare an operating condition

| `record_domain` | `control_mode` | Required field |
|---|---|---|
| `performance` | (any) | `context.electrochemistry.control_mode` |
| `performance` | `potentiostatic` | `context.electrochemistry.potential_setpoint_V` |
| `performance` | `galvanostatic` | `context.electrochemistry.current_setpoint_mA_cm2` |

If your record describes a DFT slab, a microkinetic model, or any other simulation output, set `record_domain: "simulation"` — the control_mode requirement does not apply.

### Descriptor object schema

Each descriptor must have:
- `name`, `value`, `kind`, `source`, `uncertainty` (required)
- `unit` (optional but recommended)
- `definition` (free-text scientific description)
- `relative_to` (for differential descriptors, either a string label like `"IrO2"` or an object `{operation, record_id, reference_label}`)
- `at` (only the controlled-vocabulary keys listed above)

No other fields are accepted. `additionalProperties: false` is enforced.

## Permissive rules (soft conventions)

The schema does not enforce a totalitarian descriptor vocabulary. Multi-level dotted names like `adsorption_energy.CO.Cu111_4x4` and namespace prefixes like `herfd_xanes.white_line_energy` are accepted. Use the [[Controlled-Vocabulary]] page as the source-of-truth list of canonical classes when authoring new records, and prefer canonical names — but the validator will not block a name like `endpoint_energy.CHO_IS.xu_bilayer` if a paper genuinely requires it.

## When in doubt

1. Find an existing record in the database that's structurally similar to what you're authoring (`GET /portal/api/records?limit=N`).
2. Use that record as a template — copy its block structure, field names, and units.
3. Run your draft through `POST /portal/api/validate` before `POST /records`. The validator returns the same errors either way, but `validate` does not persist.
4. If a legitimate descriptor name fails the pattern, ask before resorting to `custom.*` — the canonical vocabulary might just be missing it, and that's an oversight worth fixing.


## The Warnings Tier (live 2026-06-12)

Validation responses now carry three severities:

| Tier | Field | Effect |
|---|---|---|
| Errors | `schema_errors` / `vocabulary_errors` / `semantic_errors` | **Block ingestion** (400) |
| Warnings | `warnings[]` | Record IS accepted (201) — each warning names the gap and the fix |
| Info | `info[]` | Suggestions (vocabulary growth signals, anti-pattern notes) |

Current warning codes: `MISSING_PH`, `MISSING_ELECTRODE_TYPE`, `GALVANOSTATIC_NO_POTENTIAL` (add the measured potential or declare `potential_vs_RHE {value_V: null, rhe_basis: "not_reported"}`), `NO_LINKS`, `QC_COMPROMISED_NO_EVIDENCE`, `FE_SUM_EXCEEDS_UNITY`. Info codes: `SIGMA_ZERO_PLACEHOLDER`, `UNIT_NOT_IN_VOCABULARY`.

Treat warnings as a to-do list, not noise: a record that ingests with zero warnings is a record any agent can use without caveats.
