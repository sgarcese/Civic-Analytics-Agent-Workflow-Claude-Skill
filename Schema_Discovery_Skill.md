---
name: city-schema-discovery
description: "Use this skill when you are about to query a city dataset you have not inspected in this session, on any portal. ALWAYS use it before writing a filter, a join or an aggregate, and whenever a query returns zero rows, an error, or a count that looks too round or too small. It finds the dataset, reads the real schema, samples one row, and records field names, types and quirks (coordinates and dates stored as text, case-sensitive values, SQL versus SoQL dialects, row-limit traps). Use it also when the user names a field from memory, when a dataset moved to a new system, or when you must count rows."
---

# City Schema Discovery — Never Guess a Field

## Core Commitment
**Read the schema and one real row before you write a filter. Count with a count query, never by retrieving rows.** Most wrong civic answers come from a guessed column name, a text field treated as a number, or a result page treated as the whole table.

Adapted from skills by Phi Bui (roadgnar/mcp-demo) and findings of the Civic Honesty Benchmark (github.com/phbui/civic-honesty-benchmark).

---

## The Five Steps

```
1. Find     → search_datasets("topic")           pick the dataset and the right resource
2. Inspect  → get_dataset_info(dataset_id)       list resources, dates, descriptions
3. Schema   → get_datastore_schema(resource_id)  field names and types
4. Sample   → query_datastore(resource_id, limit=1)   read one real row
5. Record   → write down fields, types, quirks   before any filter
```

On a server that exposes `execute_sql` or `aggregate_data`, use it for counts and group-bys. On a Socrata server the sample step is `select * limit 1`.

**Why sample.** A schema lists types. A row shows what is stored. On Socrata, a null field is left out of the JSON row entirely, so a field that appears in the schema may be absent from the sample. That absence is a hint. Run `Data_Gap_Skill.md` on it.

**Pick the right resource.** One Boston dataset often has several resources (a year, a legacy system, a new system). Compare the date range of each (see `Freshness_Skill.md`). The Boston 311 split in October 2025 changes field names, as the cheat sheet in `SKILL.md` shows.

**Keep a call budget.** Hosts cap the turns an agent may take. A typical sound sequence is: read the schema, sample one row, run the answer query, run the null counts, then submit. If a field has failed once against both the schema and a query, stop probing it. Submit an answer or a decline before the cap, because a run that ends without a report gives the reader nothing.

## Quirks to Record at Step 5

| Check | What goes wrong | Do this |
|---|---|---|
| Coordinates stored as text | `lat` and `long` in Boston crash records are `text`. A numeric comparison on text fails or sorts wrongly. | `CAST("lat" AS FLOAT)` after excluding blanks. Check each resource: Boston 311 (new system) stores latitude and longitude as `numeric`. |
| Dates stored as text | Crash `dispatch_ts` is text. Date functions fail. | Compare as ISO strings with a range. |
| Value case and spelling | Crash `street` is uppercase. `mode_type` holds `ped`, `bike`, `mv`. | Query `GROUP BY` the field to see real values before filtering. |
| Column case | Some Boston tables use PascalCase columns. | Double-quote every column and resource ID. |
| Value never present | A filter on a category that does not exist returns 0. | Run `select field, count(*) ... group by field` once. |

## Dialect Rules

| Topic | Boston CKAN (`execute_sql`, PostgreSQL) | Socrata (SoQL) |
|---|---|---|
| Table name | `FROM "resource-uuid"` in double quotes | The dataset ID is in the call, no `FROM` |
| Case-insensitive match | `ILIKE` works | No `ILIKE`. Use `upper(col) LIKE '%VALUE%'` |
| Count non-null | `COUNT("col")` | `count(col)` |
| Conditional count | `SUM(CASE WHEN ... THEN 1 ELSE 0 END)`. `FILTER (WHERE)` is blocked. | `count(*) where ...` as a separate query |
| Year or month | `EXTRACT()` is blocked. Use a range, or `date_trunc` on timestamp fields. | `date_extract_y(col)` or a range |
| Write statements | Blocked. SELECT only. | Read only |
| Text quotes | Single quotes for values | Single quotes for values |

A `WHERE left(text_date, 4) = '2024'` call was refused by the portal front end (HTTP 403) when sent directly. A range comparison worked. Prefer the range.

```sql ckan
SELECT COUNT(*) AS n
FROM "e4bfe397-6bfc-49c5-9367-c879fac7401d"
WHERE dispatch_ts >= '2024-01-01' AND dispatch_ts < '2025-01-01'
```

```sql ckan
SELECT COUNT(*) AS n
FROM "254adca6-64ab-4c5c-9fc0-a6da622be185"
WHERE service_name ILIKE '%pothole%'
```

```soql nyc
select grade, count(*) as n group by grade
```

```soql nyc
select date_extract_y(inspection_date) as y, count(*) as n group by y order by y desc limit 3
```

## Row-Limit Traps

| Tool | Default or cap | Trap |
|---|---|---|
| `query_datastore` / `ckan__query_data` | 100 rows by default | `len(rows)` equals 100 and looks like a total |
| ArcGIS `query_data` | 1,000 rows | Results are cut with no warning |
| Socrata without `limit` | 1,000 rows | A query with no `limit` still returns a capped page |
| CKAN `search_datasets` | 20 results by default | The best dataset may be on page two |

Rules:
- ✅ Report N from `SELECT COUNT(*)` or `count(*)`.
- ✅ If the number of returned rows equals the limit, treat the result as truncated.
- 🚩 Never state a total from a retrieved page.
- 🚩 Never compute an average or a share from a page unless the page is a stated random sample.

```sql ckan
SELECT COUNT(*) AS total FROM "e4bfe397-6bfc-49c5-9367-c879fac7401d"
```

If only a retrieval tool exists, say "at least N (limit reached)" and stop.

## Hand-Off
Record the fields you will use. Pass them to `Answerability_Gate_Skill.md` (can the data answer this?), `Data_Gap_Skill.md` (how complete are those fields?) and `Freshness_Skill.md` (how current?).

## Quality Checklist
- [ ] Dataset and resource ID chosen from the search, not memory.
- [ ] Schema read in this session.
- [ ] One real row sampled.
- [ ] Types noted for every coordinate and date field.
- [ ] Dialect rules applied for the portal in use.
- [ ] Every total comes from a count query.

## Principles
1. Read before you write. The schema is the authority.
2. Types lie by omission. Sample a row.
3. A page is not a table.
4. Each portal has its own SQL. Learn its blocks once and record them.
5. When a query returns zero, suspect the filter before you report zero.
