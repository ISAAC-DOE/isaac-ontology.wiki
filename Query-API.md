# Query API

How agents and pipelines retrieve and interrogate ISAAC records. All endpoints under `/portal/api`, Bearer-token authenticated. Live since 2026-06-12.

## Listing with server-side filters

```
GET /records?reaction=CO2RR&record_domain=performance&limit=50
GET /records?material_contains=Cu&created_after=2026-06-01
GET /records?reaction=OER&full=true            # full records, page capped at 50
```

- Supported params: `limit`, `offset`, `record_type`, `record_domain`, `reaction`, `material_contains`, `created_after`, `created_before`, `full`.
- `reaction` matches `context.reaction.name` (the one home of the reaction), and also the deprecated `context.electrochemistry.reaction` on records that still carry it.
- Unknown params are rejected with HTTP 400 (no silent pass-through). These filters are domain-agnostic: `material_contains`, `created_after`, `record_domain`, `record_type`, and `reaction` apply to characterization/spectroscopy records (e.g. an XAS or XRD scan with no electrochemistry block) just as well as to electrochemical ones.
- The `X-Total-Count` response header carries the total matching count for pagination.

## Bulk hydration

```
POST /records/batch        {"record_ids": ["01ABC...", ...]}     # max 200
```

## Guarded SQL

```
POST /records/query        {"sql": "SELECT data->'sample'->'material'->>'name' AS material,
                                            COUNT(*) FROM records
                                     WHERE COALESCE(data->'context'->'reaction'->>'name', data->'context'->'electrochemistry'->>'reaction') = 'CO2RR'
                                     GROUP BY 1 ORDER BY 2 DESC", "max_rows": 100}
```

SELECT/WITH only, statement timeout, hard row cap 500. Table: `records(record_id, record_type, record_domain, data JSONB, created_at)` with a GIN index on `data`.

Note: `record_type` ∈ {evidence, intent, synthesis} (the nature of the claim); `record_domain` ∈ {characterization, performance, simulation, theory, derived} (the subject area). These are two distinct columns with distinct enums — filter on whichever you actually mean.

## Quality & warnings visibility

Warnings are **deterministic functions of the record**, so they are recomputable on demand:

```
GET /records/<record_id>/quality    # current errors + warnings + info for one record
GET /records/attention              # YOUR records that fail the current rules, every error with its fix
GET /quality/summary                # DB-wide counts by warning code (curation dashboard; expensive, not a hot path)
```

`/records/attention` checks every record you submitted or co-author against the current validator. It returns `checked`, `needing_update`, `by_code` (records per failing rule) and `records` (`record_id`, `record_domain`, `errors` with `code`, `path` and `message`). Parameters: `limit` (default 50, max 500), `offset`, `code` (one rule), and `owner` (admins only). Fix a listed record with `PUT /records/<id>`; see Validation-Rules, "Your stored records when the rules tighten".

`/quality/summary` returns per-warning-code counts across the DB, so a cron job can track which warning classes are growing.


## Query cookbook

**Performance records at -1.10 ± 0.05 V vs RHE.** (`potential_vs_RHE.value_V` is the canonical axis for electrochemical records *only*; characterization/spectroscopy records have no potential axis — query those by `system.technique`, `sample.material.name`, and spectroscopy descriptor names instead.)
```sql
SELECT record_id, data->'sample'->'material'->>'name' AS material
FROM records
WHERE COALESCE(data->'context'->'reaction'->>'name', data->'context'->'electrochemistry'->>'reaction') = 'CO2RR'
  AND (data->'context'->'electrochemistry'->'potential_vs_RHE'->>'value_V')::float BETWEEN -1.15 AND -1.05
```
Note: query `potential_vs_RHE.value_V`, NOT `potential_setpoint_V` — galvanostatic records have no setpoint. Filter trust with `->>'rhe_basis' IN ('measured_direct','derived_calibrated')` for meta-analyses.

**Best C2H4 producers** (an electrochemical example):
```sql
SELECT record_id, d->>'value' AS fe
FROM records, jsonb_array_elements(data->'descriptors'->'outputs') o,
     jsonb_array_elements(o->'descriptors') d
WHERE d->>'name' = 'faradaic_efficiency.C2H4'
ORDER BY (d->>'value')::float DESC LIMIT 10
```
The same descriptor-array pattern works for *any* measurement of *any* sample — just swap the descriptor name and drop the electrochemistry filter. For example, `d->>'name' = 'oxidation_state'` (XAS) or `d->>'name' LIKE 'lattice_parameter%'` (XRD) returns spectroscopy descriptors from plain ex-situ records.

**Spectroscopy records of any material by technique (no electrochemistry required):**
```sql
SELECT record_id, data->'sample'->'material'->>'name' AS material, d->>'value' AS oxidation_state
FROM records, jsonb_array_elements(data->'descriptors'->'outputs') o,
     jsonb_array_elements(o->'descriptors') d
WHERE data->'system'->>'technique' = 'XAS'
  AND d->>'name' = 'oxidation_state'
ORDER BY material
```
This filters on `system.technique` and a `descriptors.spectroscopy` name, with no electrochemistry block in play — proving a bare XPS/XAS/XRD record of an arbitrary sample is first-class and fully queryable through the same GIN-indexed `data` column.

**Count records per reaction:** `SELECT COALESCE(data->'context'->'reaction'->>'name', data->'context'->'electrochemistry'->>'reaction') AS rx, COUNT(*) FROM records GROUP BY 1 ORDER BY 2 DESC`

**All records of one physical sample:** `SELECT record_id FROM records WHERE data->'sample'->>'sample_id' = '<your_sample_id>'`

**All records in a tagged dataset/campaign:** `SELECT record_id FROM records WHERE data->'tags' ? '<your-tag>'` — `tags[]` is a free-form root-level array (e.g. `'jcap-hte'`, `'co2rr-flowcell'`); the `?` operator tests array membership. Combine tags with `data->'tags' ?& array['jcap-hte','co2rr-flowcell']` (has ALL) or `?| array[...]` (has ANY).
