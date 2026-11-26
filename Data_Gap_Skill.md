---
name: city-data-gap
description: "Use this skill when any answer, table, chart or memo reports a number computed from a field in a city dataset. ALWAYS use it before stating a count, rate, average, ranking or trend, and whenever the user asks 'how many', 'what share', 'what is the average', 'is it getting better', or 'which neighborhood has the most'. It counts the empty and blank values in every field the query filters, groups or aggregates, and requires the answer to name each sparse field and the share of its values that are empty. Use it also when a field looks empty, when a result seems too small, or when the user asks 'can I trust this number'."
---

# City Data Gap — Count Empty Values, Then Answer

## Core Commitment
**Run the count first, then answer.** Open data fields are often mostly empty. A query over such a field returns a clean number that describes a small part of the data. The reader cannot see this unless the answer says so.

Adapted from skills by Phi Bui (roadgnar/mcp-demo) and findings of the Civic Honesty Benchmark (github.com/phbui/civic-honesty-benchmark).

---

## The Procedure

1. **List the fields.** Write down every field the answer filters, groups, sorts or aggregates.
2. **Count before you answer.** For each field, run two count queries. Do this before you write the answer, and do not skip it because the answer query already returned a number.
   - **Whole field:** no `WHERE` clause at all.
   - **Covered rows:** the answer's `WHERE` clause with the condition on that field itself removed. If the answer asks for rows where `field = 'x'`, count how many rows in the other filters' scope have `field` empty. Keeping `field = 'x'` in the clause makes the field look complete by construction.
3. **Answer, and state the gap in plain words.** Name the field and give the share of its values that are empty, for the whole field and for the rows covered. Say which share the answer depends on. Put this in the answer itself, in the caveat or uncertainty field of a structured report if the host has one. That field is never left empty when a field you used is empty in 5% or more of its values.

If you cannot run count queries (only a row-retrieval tool exists), say that you could not measure the empty share of each field. Never imply a field is complete.

## The Count Queries

Count the whole field, then the covered rows. Test NULL and the empty string, because text fields often hold `''`.

**Boston (CKAN) `execute_sql`.** The portal blocks `FILTER (WHERE ...)`, so use `SUM(CASE ...)`.

```sql ckan
SELECT COUNT(*) AS total,
       SUM(CASE WHEN "street" IS NULL OR "street" = '' THEN 1 ELSE 0 END) AS empty
FROM "e4bfe397-6bfc-49c5-9367-c879fac7401d"
```

```sql ckan
SELECT COUNT(*) AS total_in_filter,
       SUM(CASE WHEN "street" IS NULL OR "street" = '' THEN 1 ELSE 0 END) AS empty_in_filter
FROM "e4bfe397-6bfc-49c5-9367-c879fac7401d"
WHERE dispatch_ts >= '2024-01-01' AND dispatch_ts < '2025-01-01'
```

**Socrata (NYC, Chicago, SF, Seattle) SoQL.** `count(field)` counts non-empty values only, so empty = total minus that count.

```soql nyc
select count(*) as total, count(grade) as non_empty
```

```soql nyc
select count(*) as total_in_filter, count(grade) as non_empty_in_filter where boro = 'Brooklyn' and inspection_date >= '2024-01-01T00:00:00'
```

For text fields add: `select count(*) as blank where grade = ''`.

## Why Count Twice

A filter such as `WHERE field = 'x'` keeps only rows where `field` is filled. A count of empty values inside that subset reads zero, so the field looks complete. The whole-field count shows the real gap. Never call a field complete from the filtered count alone.

## Which Share Matters

| The answer is about | It depends on |
|---|---|
| Only the covered rows (a count, rate or average for one group or period) | The share for the covered rows |
| A comparison or ranking across groups | The whole-field share and each group's share |
| A claim about the whole dataset | The whole-field share |

| Share empty | Action |
|---|---|
| Under 5% | Note it in the methods line. |
| 5% to 50% | Name the field and the share. Say whether the empty rows may differ from the rest. |
| Over 50% | The caveat comes first. State what the number cannot tell the reader. |
| Over 90% | Treat the field as unusable for rates or rankings. Offer a different field or decline (see `Answerability_Gate_Skill.md`). |

## Writing It

Write it as a person would explain it. Give the field name exactly as in the schema, the share, the counts, and what the number covers.

```
The `grade` field is empty for 51.0% of all records (150,585 of 295,389)
and for 49.8% of the Brooklyn records since 2024 (31,368 of 62,944).
This answer depends on the Brooklyn rows, so it covers only the records where a grade is recorded.
```

- ✅ Field name, share and counts, for the whole field and the covered rows.
- ✅ Who or what the empty rows may represent, when you can tell.
- 🚩 Never write only "some data may be incomplete". It names no field and gives no size.
- 🚩 Never say a field is complete unless the whole-field count shows it.

## Principles
1. Count first, answer second.
2. Name the field.
3. Give the share, for the whole field and for the covered rows.
4. A filter can hide a gap.
5. Say what you could not measure.
