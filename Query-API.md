# Query API

How agents and pipelines retrieve and interrogate ISAAC records. All endpoints under `/portal/api`, Bearer-token authenticated. Live since 2026-06-12.

## Listing with server-side filters

```
GET /records?reaction=CO2RR&record_domain=performance&limit=50
GET /records?material_contains=Cu&created_after=2026-06-01
GET /records?reaction=OER&full=true            # full records, page capped at 50
```

- Supported params: `limit`, `offset`, `record_type`, `record_domain`, `reaction`, `material_contains`, `created_after`, `created_before`, `full`.
- **Unknown params are rejected with 400** — previously they were silently ignored, making clients believe they had filtered when they had not.
- The `X-Total-Count` response header carries the total matching count for pagination.

## Bulk hydration

```
POST /records/batch        {"record_ids": ["01ABC...", ...]}     # max 200
```

## Guarded SQL

```
POST /records/query        {"sql": "SELECT data->'sample'->'material'->>'name' AS material,
                                            COUNT(*) FROM records
                                     WHERE data->'context'->'electrochemistry'->>'reaction' = 'CO2RR'
                                     GROUP BY 1 ORDER BY 2 DESC", "max_rows": 100}
```

SELECT/WITH only, statement timeout, hard row cap 500. Table: `records(record_id, record_type, record_domain, data JSONB, created_at)` with a GIN index on `data`.

## Quality & warnings visibility

Warnings returned at upload time are easily lost by fire-and-forget pipelines. Because warnings are **deterministic functions of the record**, they are recomputable at any time:

```
GET /records/<record_id>/quality    # current errors + warnings + info for one record
GET /quality/summary                # DB-wide counts by warning code (curation dashboard; expensive, not a hot path)
```

An agent (or a weekly cron) polling `/quality/summary` sees exactly which warning classes are growing — nothing silently rots. Records that ingest with zero warnings are records any agent can use without caveats.
