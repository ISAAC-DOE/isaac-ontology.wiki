# Query API

How agents and programs find ISAAC records, read them and correct their own. All endpoints are under `https://isaac.slac.stanford.edu/portal/api` and take the key as `Authorization: Bearer <key>`.

| To do this | Call |
|---|---|
| Read one record | `GET /records/<record_id>` |
| Find records by a field | `GET /records?...` ([filters](#listing-with-server-side-filters)) |
| Find what belongs with a record | `GET /records/<record_id>/cluster`, `/neighbors` ([below](#records-that-belong-together)) |
| Ask anything else | `POST /records/query` ([SQL](#guarded-sql), [cookbook](#query-cookbook)) |
| Fetch many records at once | `POST /records/batch` |
| Check and submit a record | `POST /validate`, `POST /records` ([Write-Your-First-Record](Write-Your-First-Record)) |
| Correct a record of yours | `PUT /records/<record_id>` ([below](#correcting-a-record)) |
| See which records of yours need work | `GET /records/attention`, `GET /records/held` ([below](#quality--warnings-visibility)) |

Every call needs a key: ISAAC is open to approved users. The one exception is `/health`, which the cluster's probes call; without a valid key it says only that the API is up, and with one it also gives the build version. A call without a key is answered 401 with the address of the ISAAC Portal, where an approved user creates a key on the API Keys page. A **read key** can read, search and validate; submitting or correcting records and `POST /records/batch` need a **write key** (403 otherwise). An address with 120 refused calls in a minute is answered 429 until the minute passes; calls with a valid key never count toward that limit. With a key, `GET /portal/api` lists the documentation: the record contract (`/contract`), `/schema`, `/examples`, the discovery manifest and this wiki. `GET /ontology` returns every controlled term.

## Listing with server-side filters

```
GET /records?reaction=CO2RR&record_domain=performance&limit=50
GET /records?material_contains=Cu&created_after=2026-06-01
GET /records?reaction=OER&full=true            # full records, page capped at 50
```

- Supported params: `limit`, `offset`, `record_type`, `record_domain`, `reaction`, `material_contains`, `created_after`, `created_before`, `full`, and the keys `study`, `sample_id`, `lab`, `organization`, `setup`, `method` (see Records that belong together, below).
- `reaction` matches `context.reaction.name` (the one home of the reaction), and also the deprecated `context.electrochemistry.reaction` on records that still carry it.
- There is no filter for tags; use SQL ([Tags](#tags)).
- Unknown params are rejected with HTTP 400 (no silent pass-through). These filters are domain-agnostic: `material_contains`, `created_after`, `record_domain`, `record_type`, and `reaction` apply to characterization/spectroscopy records (e.g. an XAS or XRD scan with no electrochemistry block) just as well as to electrochemical ones.
- The `X-Total-Count` response header carries the total matching count for pagination.

## Records that belong together

Records connect in two ways, and the API serves both.

**Shared keys.** Every record belongs to a few shared things, derived from fields it already carries and normalized so that different spellings of the same thing match:

| Key | Derived from | Example value |
|---|---|---|
| `study` | the DOI of each cited source (`citation.doi`, or a `https://doi.org/...` asset link), relation `source` or `reports_this_work` (or none, on older records); a paper and its SI are one study. Without a DOI: the title and year. A database record: its database and collection | `doi:10.1038/s41929-023-01008-0`, `db:catalysis-hub:pasumarthidoublelayer2023` |
| `sample_id` | `sample.sample_id`. A local id (`S1`, `cu-foil 07`) is scoped by the organization, else the lab, since two institutions writing `S1` mean two objects; a UUID, a DOI, a URL or an IGSN written `igsn:...` keys as written | `sample:ror:05gzmn429/cu-foil 07` |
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

`/cluster` without `by` answers the first question an agent has about a record: how large is each group it belongs to. For each of `study`, `sample`, `lab`, `organization`, `setup` and `method` it returns the record's key(s) and the group size, the record itself included, or 0 when the record has no key there. With `by=` it pages through that group (`limit` default 100, max 1000; `offset`), returning `record_id`, `record_type`, `record_domain`, `material` and `created_at` for each; fetch the full records with `POST /records/batch` (write key) or one by one. `by=sample` gathers the records of one physical sample: a shared `sample_id`, plus `same_sample_as` links declared by either record, followed from record to record.

**Declared links.** A link is declared once, by the record that makes it (see [[Links]]). The API serves it from both ends:

```
GET /records/<record_id>/neighbors                           # links this record declares, and links to it
GET /records/<record_id>/neighbors?direction=in&rel=derived_from   # records derived from this one
```

Each neighbor carries `record_id`, `rel`, `basis`, `declared` (`out`: this record declared it; `in`: the neighbor did; `both`), `symmetric` (true only for `same_sample_as`, whose meaning does not depend on the declaring side; every other relation runs from the declaring record to its target) and `exists` (false when the target record is gone). Parameters: `direction` (`out`, `in` or `both`, the default), `rel`, `limit` (default 200, max 1000), `offset`.

The keys and links are also tables for guarded SQL: `record_keys(record_id, study TEXT[], sample_id, lab, organization, setup, method)` and `record_links(source_id, target_id, rel, basis)`.

## Bulk hydration

```
POST /records/batch        {"record_ids": ["01ABC...", ...]}     # max 200; needs a write key
```

## Guarded SQL

```
POST /records/query        {"sql": "SELECT data->'sample'->'material'->>'name' AS material,
                                            COUNT(*) FROM records
                                     WHERE COALESCE(data->'context'->'reaction'->>'name', data->'context'->'electrochemistry'->>'reaction') = 'CO2RR'
                                     GROUP BY 1 ORDER BY 2 DESC", "max_rows": 100}
```

Send one statement that begins with `SELECT` or `WITH`, without comments and without a second statement. There is a time limit and a hard cap of 500 rows. Tables: `records(record_id, record_type, record_domain, version, data JSONB, created_at)` with a GIN index on `data`; `record_keys` and `record_links` (see Records that belong together).

Note: `record_type` ∈ {evidence, intent, synthesis} (the nature of the claim); `record_domain` ∈ {characterization, performance, simulation, theory, derived} (the subject area). These are two distinct columns with distinct enums — filter on whichever you actually mean.

## Correcting a record

A record can be corrected by its owner (the account that submitted it), by the co-authors its owner named, and by an admin. Nobody else can change it.

1. `GET /records/<record_id>`: take the record as it is now.
2. Correct it, all fixes in one edit, and check it with `POST /validate`.
3. `PUT /records/<record_id>` with the **whole** corrected record. Say why in `change_note`, beside the record's own fields or as `?change_note=...`; it is kept in the history and never becomes part of the record.

```
PUT /records/01ABC...?change_note=Loading%20corrected%20from%20Table%20S1
If-Match: 3                       # optional: only if the record is still at version 3 (SQL: SELECT version FROM records WHERE record_id = '...')
```

| Answer | Meaning |
|---|---|
| 200 | Stored. `version` is the new version. `change_class` is `material` when the scientific content changed, and `metadata` when only times, tags, attribution, the `record_domain` or the address of a file did. |
| 201 | A held record of yours, now corrected and published. |
| 400 | The corrected record breaks a rule; nothing changed. |
| 403 | The record belongs to someone else; the message names the owner. Send them the correction. |
| 409 `edit_held` | The edit would bring in a hold warning the record does not have; nothing changed. |
| 409 `version_conflict`, 412 | Someone changed the record first. Fetch it again and repeat. |

The record keeps its `record_id` and its links. Every edit is a new version, and after a `material` one the discovery projects that cite the record are asked to check it again, so do not send an edit that changes nothing.

```
GET    /records/<record_id>/history                       # its earlier versions: who changed it, when, why ([] when it was never edited)
GET    /records/<record_id>/diff?from=2&to=current        # what changed between two versions
GET    /records/<record_id>/collaborators                 # the owner and the co-authors
POST   /records/<record_id>/collaborators                 # {"identity": "<user name>"}: the owner adds a co-author
DELETE /records/<record_id>/collaborators/<user name>     # and removes one
```

A published record is deleted only by an admin. A held record, which was never public, is corrected with `PUT` or discarded with `DELETE` by its owner.

## Quality & warnings visibility

Warnings are **deterministic functions of the record**, so they are recomputable on demand:

```
GET /records/<record_id>/quality    # current errors + warnings + info for one record
GET /records/held                   # YOUR held records: stored privately, not yet published
GET /records/attention              # YOUR records that fail the current rules, every error with its fix; warnings counted apart
```

`/records/attention` checks every record you submitted or co-author against the current validator. It returns `checked`, `needing_update`, `by_code` (records per failing rule) and `records` (`record_id`, `record_domain`, `errors` with `code`, `path` and `message`, and the record's `warnings` with their `tier`). Records that pass but carry warnings are counted apart: `warnings_by_code` (`records`, `tier` and up to three `examples` per code) and `stored_with_hold_warning`. Parameters: `limit` (default 50, max 500), `offset`, `code` (one error or warning code), `tier` (`error`, the default; `hold`; `warning`), and `owner` (admins only). Fix a listed record with `PUT /records/<id>`; see Validation-Rules, "Your stored records when the rules tighten", for when a warning is better left in place.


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
The same descriptor-array pattern works for *any* measurement of *any* sample — just swap the descriptor name and drop the electrochemistry filter. For example, `d->>'name' LIKE 'oxidation_state%'` (XAS, XPS) or `d->>'name' LIKE 'lattice_parameter%'` (XRD) returns spectroscopy descriptors from plain ex-situ records. Use `LIKE` with `%` for every class whose names carry a qualifier: `= 'oxidation_state'` misses `oxidation_state.Cu`.

**Spectroscopy records of any material by technique (no electrochemistry required):**
```sql
SELECT record_id, data->'sample'->'material'->>'name' AS material, d->>'name' AS quantity, d->>'value' AS value
FROM records, jsonb_array_elements(data->'descriptors'->'outputs') o,
     jsonb_array_elements(o->'descriptors') d
WHERE data->'system'->>'technique' = 'XAS'
  AND d->>'name' LIKE 'oxidation_state%'
ORDER BY material
```
This filters on `system.technique` and a spectroscopy descriptor, with no electrochemistry block in play.

**Count records per reaction:** `SELECT COALESCE(data->'context'->'reaction'->>'name', data->'context'->'electrochemistry'->>'reaction') AS rx, COUNT(*) FROM records GROUP BY 1 ORDER BY 2 DESC`

**All records of one physical sample:** `GET /records/<record_id>/cluster?by=sample` (a shared `sample_id` and `same_sample_as` links, from either side), or in SQL `SELECT record_id FROM records WHERE data->'sample'->>'sample_id' = '<your_sample_id>'`

**How many records each paper has, largest first:** `SELECT s AS study, COUNT(*) FROM record_keys, unnest(study) s GROUP BY 1 ORDER BY 2 DESC`

### Tags

Tags are an optional convenience ([Record-Overview](Record-Overview#tags-an-optional-convenience)). Look for the field that names what you want first; a tag finds only the records whose owner set it.

Which tags exist, and on how many records (look here before making a new one):
```sql
SELECT t AS tag, COUNT(*) FROM records, jsonb_array_elements_text(data->'tags') t GROUP BY 1 ORDER BY 2 DESC
```

Every record of one set:
```sql
SELECT record_id FROM records WHERE data->'tags' ? 'jcap-hte'
```

Records that carry both tags (`?|` in place of `?&` for either):
```sql
SELECT record_id FROM records WHERE data->'tags' ?& array['<tag 1>', '<tag 2>']
```
