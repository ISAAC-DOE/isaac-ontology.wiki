# Query API

How agents and pipelines retrieve and interrogate ISAAC records. All endpoints under `/portal/api`, Bearer-token authenticated. Live since 2026-06-12.

Every call needs a key: ISAAC is open to approved users. The one exception is `/health`, which the cluster's probes call; without a valid key it says only that the API is up, and with one it also gives the build version. A call without a key is answered 401 with the address of the ISAAC Portal, where an approved user creates a key on the API Keys page. An address with 120 refused calls in a minute is answered 429 until the minute passes; calls with a valid key never count toward that limit. With a key, `GET /portal/api` lists the documentation: the record contract (`/contract`), `/schema`, `/examples`, the discovery manifest and this wiki.

## Listing with server-side filters

```
GET /records?reaction=CO2RR&record_domain=performance&limit=50
GET /records?material_contains=Cu&created_after=2026-06-01
GET /records?reaction=OER&full=true            # full records, page capped at 50
```

- Supported params: `limit`, `offset`, `record_type`, `record_domain`, `reaction`, `material_contains`, `created_after`, `created_before`, `full`, and the keys `study`, `sample_id`, `lab`, `organization`, `setup`, `method` (see Records that belong together, below).
- `reaction` matches `context.reaction.name` (the one home of the reaction), and also the deprecated `context.electrochemistry.reaction` on records that still carry it.
- Unknown params are rejected with HTTP 400 (no silent pass-through). These filters are domain-agnostic: `material_contains`, `created_after`, `record_domain`, `record_type`, and `reaction` apply to characterization/spectroscopy records (e.g. an XAS or XRD scan with no electrochemistry block) just as well as to electrochemical ones.
- The `X-Total-Count` response header carries the total matching count for pagination.

## Records that belong together

Records connect in two ways, and the API serves both.

**Shared keys.** Every record belongs to a few shared things, derived from fields it already carries and normalized so that different spellings of the same thing match:

| Key | Derived from | Example value |
|---|---|---|
| `study` | the DOI of each cited source (`citation.doi`, or a `https://doi.org/...` asset link), relation `source`, `reports_this_work` or unstated; a paper and its SI are one study. Without a DOI: the title and year. A database record: its database and collection | `doi:10.1038/s41929-023-01008-0`, `db:catalysis-hub:pasumarthidoublelayer2023` |
| `sample_id` | `sample.sample_id`. A local id (`S1`, `cu-foil 07`) is scoped by the organization, else the lab, since two labs writing `S1` mean two objects; an IGSN, UUID, DOI or URL keys as written | `sample:ror:05gzmn429/cu-foil 07` |
| `lab` | `attribution.produced_by.group`, without a trailing "group", "lab" or "research group", so "Joel W. Ager" and "Joel W. Ager group" are one lab | `group:joel w. ager` |
| `organization` | `attribution.produced_by.organization` (else `system.facility.organization`), resolved through the vocabulary's aliases to a ROR id | `ror:05gzmn429` |
| `setup` | `system.facility` name, laboratory and beamline, with `system.instrument.instrument_name`. Measurements only; an instrument model with no facility names no setup | `setup:ssrl\|\|15-2\|bl15-2 herfd station` |
| `method` | `computation.method` family, functional and code; a DFT method only with its functional | `method:dft\|rpbe\|vasp` |

Placeholders (`not_specified_in_source`, `unknown`, "the authors") give no key. Keys are recomputed whenever a record changes.

```
GET /records?study=10.1038/s41929-023-01008-0          # every record from one paper, any DOI spelling
GET /records?study=https://doi.org/10.1038/S41929-023-01008-0&record_domain=performance
GET /records?lab=Joel W. Ager group
GET /records?organization=SLAC                          # an alias, a name, a ROR id or a ROR URL
GET /records/<record_id>/cluster                        # each key of this record and how many records share it
GET /records/<record_id>/cluster?by=study&limit=100     # the records of its study, ordered by record_id
```

`/cluster` without `by` answers the first question an agent has about a record: how large is each group it belongs to. For each of `study`, `sample`, `lab`, `organization`, `setup` and `method` it returns the record's key(s) and the group size, the record itself included, or 0 when the record has no key there. With `by=` it pages through that group (`limit` default 100, max 1000; `offset`), returning `record_id`, `record_type`, `record_domain`, `material` and `created_at` for each; fetch the full records with `POST /records/batch`. `by=sample` gathers the records of one physical sample: a shared `sample_id`, plus `same_sample_as` links declared by either record, followed from record to record.

**Declared links.** A link is declared once, by the record that makes it (see [[Links]]). The API serves it from both ends:

```
GET /records/<record_id>/neighbors                           # links this record declares, and links to it
GET /records/<record_id>/neighbors?direction=in&rel=derived_from   # records derived from this one
```

Each neighbor carries `record_id`, `rel`, `basis`, `declared` (`out`: this record declared it; `in`: the neighbor did; `both`), `symmetric` (true only for `same_sample_as`, whose meaning does not depend on the declaring side; every other relation runs from the declaring record to its target) and `exists` (false when the target record is gone). Parameters: `direction` (`out`, `in` or `both`, the default), `rel`, `limit` (default 200, max 1000), `offset`.

The keys and links are also tables for guarded SQL: `record_keys(record_id, study TEXT[], sample_id, lab, organization, setup, method)` and `record_links(source_id, target_id, rel, basis)`.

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

SELECT/WITH only, statement timeout, hard row cap 500. Tables: `records(record_id, record_type, record_domain, data JSONB, created_at)` with a GIN index on `data`; `record_keys` and `record_links` (see Records that belong together).

Note: `record_type` ∈ {evidence, intent, synthesis} (the nature of the claim); `record_domain` ∈ {characterization, performance, simulation, theory, derived} (the subject area). These are two distinct columns with distinct enums — filter on whichever you actually mean.

## Quality & warnings visibility

Warnings are **deterministic functions of the record**, so they are recomputable on demand:

```
GET /records/<record_id>/quality    # current errors + warnings + info for one record
GET /records/attention              # YOUR records that fail the current rules, every error with its fix; warnings counted apart
GET /quality/summary                # DB-wide counts by warning code (curation dashboard; expensive, not a hot path)
```

`/records/attention` checks every record you submitted or co-author against the current validator. It returns `checked`, `needing_update`, `by_code` (records per failing rule) and `records` (`record_id`, `record_domain`, `errors` with `code`, `path` and `message`, and the record's `warnings` with their `tier`). Records that pass but carry warnings are counted apart: `warnings_by_code` (`records`, `tier` and up to three `examples` per code) and `stored_with_hold_warning`. Parameters: `limit` (default 50, max 500), `offset`, `code` (one error or warning code), `tier` (`error`, the default; `hold`; `warning`), and `owner` (admins only). Fix a listed record with `PUT /records/<id>`; see Validation-Rules, "Your stored records when the rules tighten", for when a warning is better left in place.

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

**All records of one physical sample:** `GET /records/<record_id>/cluster?by=sample` (a shared `sample_id` and `same_sample_as` links, from either side), or in SQL `SELECT record_id FROM records WHERE data->'sample'->>'sample_id' = '<your_sample_id>'`

**Records from one paper per study, largest first:** `SELECT s AS study, COUNT(*) FROM record_keys, unnest(study) s GROUP BY 1 ORDER BY 2 DESC`

**All records in a tagged dataset/campaign:** `SELECT record_id FROM records WHERE data->'tags' ? '<your-tag>'` — `tags[]` is a free-form root-level array (e.g. `'jcap-hte'`, `'co2rr-flowcell'`); the `?` operator tests array membership. Combine tags with `data->'tags' ?& array['jcap-hte','co2rr-flowcell']` (has ALL) or `?| array[...]` (has ANY).
