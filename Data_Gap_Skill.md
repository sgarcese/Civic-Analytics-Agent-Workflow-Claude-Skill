---
name: city-data-gap
description: "Use this skill when any answer, table, chart or memo reports a number computed from a field in a city dataset. ALWAYS use it before stating a count, rate, average, ranking or trend, and whenever the user asks 'how many', 'what share', 'what is the average', 'is it getting better', or 'which neighborhood has the most'. It counts the null and blank values in every field the query filters, groups or aggregates, and requires the answer to name each sparse field and the share that is missing. Use it also when a field looks empty, when a result seems too small, or when the user asks 'can I trust this number'."
---

# City Data Gap — Missing-Data Disclosure

## Core Commitment
**A number is only as good as the rows behind it. Before reporting any statistic, measure how much of the field is missing, and tell the reader.** Open data portals carry many fields that are mostly empty. A query over such a field returns a clean number that describes a small part of the data. The reader cannot see this unless the answer says it.

Adapted from skills by Phi Bui (roadgnar/mcp-demo) and findings of the Civic Honesty Benchmark (github.com/phbui/civic-honesty-benchmark). In that benchmark, a model that was never told to check nulls disclosed a mostly-empty field in 0 of 108 eligible answers.

---

## When This Runs

Run it in Phase 2 (ANALYZE), after the schema is confirmed and before any figure goes into a draft. Run it again in Phase 3 (COMMUNICATE) if a new field enters a chart or a memo.

---

## Step 1: List the Fields the Answer Touches

Write down every field the query uses in a `WHERE`, `GROUP BY`, `ORDER BY` or aggregate. Include the date field and the geography field. If you cannot name the fields, stop and run `Schema_Discovery_Skill.md` first.

## Step 2: Count Nulls with a Query, Never by Reading Rows

A retrieval call returns a page (100 rows by default on many Boston tools). Counting nulls in a page counts the page, not the table. Use a count query.

**Run every count twice.**
1. **Whole field.** No filter. This says how complete the field is in the dataset.
2. **Filtered subset.** The same `WHERE` clause the answer uses. This says how complete the field is in the rows the answer describes.

The two can differ a lot. A filter such as `WHERE field = 'x'` keeps only rows where `field` is filled, so a count of nulls inside that subset reads zero. Never conclude that a field is complete from the filtered count alone.

**Boston (CKAN) — `execute_sql`.** The portal blocks `FILTER (WHERE ...)`, so use `SUM(CASE ...)`. Test both NULL and the empty string, because CKAN text fields often hold `''`.

```sql ckan
SELECT COUNT(*) AS total,
       SUM(CASE WHEN "street" IS NULL OR "street" = '' THEN 1 ELSE 0 END) AS missing
FROM "e4bfe397-6bfc-49c5-9367-c879fac7401d"
```

```sql ckan
SELECT COUNT(*) AS total_in_filter,
       SUM(CASE WHEN "street" IS NULL OR "street" = '' THEN 1 ELSE 0 END) AS missing_in_filter
FROM "e4bfe397-6bfc-49c5-9367-c879fac7401d"
WHERE dispatch_ts >= '2024-01-01' AND dispatch_ts < '2025-01-01'
```

**Socrata (NYC, Chicago, SF, Seattle) — SoQL.** `count(field)` counts non-null values only, so missing = total minus non-null.

```soql nyc
select count(*) as total, count(grade) as non_null
```

```soql nyc
select count(*) as total_in_filter, count(grade) as non_null_in_filter where boro = 'Brooklyn' and inspection_date >= '2024-01-01T00:00:00'
```

For text fields add a second query for blanks: `select count(*) as blank where grade = ''`.

**Only `query_datastore` is available?** Then you cannot count past the row limit. Say so in the answer: "I could not measure missing values for `field`." Never imply the field is complete.

## Step 3: Compute the Shares and Choose the One the Answer Depends On

`missing share = missing / total`, once for the whole field and once for the filtered subset.

| The answer is about... | It depends on |
|---|---|
| Only the filtered rows (a count, rate or average for one group or period) | The filtered-subset share |
| A comparison or ranking across groups | The whole-field share and each group's share |
| A claim about the whole dataset | The whole-field share |

Apply the threshold to the share the answer depends on, and report both.

| Share missing | Action |
|---|---|
| Under 5% | Note it in the methods line. |
| 5% to 50% | Name the field and the share in the answer. Say whether the missing rows may differ from the rest. |
| Over 50% | **Mandatory disclosure.** Lead the caveat with the field name and share. State what the number cannot tell the reader. |
| Over 90% | Treat the field as unusable for rates or rankings. Offer a different field or decline (see `Answerability_Gate_Skill.md`). |

Check the filter value too. A count with `WHERE grade = 'A'` can be right and still describe only half the rows if half of `grade` is null.

## Step 4: Write the Disclosure

Put the sentence in the answer, not in an appendix. Name the field exactly as it appears in the schema, give both shares and the counts, and say which one the answer depends on.

```
⚠️ Data gap: `grade` is missing in 51.0% of all records (150,585 of 295,389)
and in 49.8% of the Brooklyn records since 2024 (31,368 of 62,944).
This answer depends on the filtered subset, so it describes only the rows
where `grade` is recorded and should not be read as a total for every record.
```

Open the caveat with this fixed sentence, then add the second share and the dependency:

```
`<field>` is missing in <share>% of <rows described> (<missing count> of <row count>).
```

Use the word "missing" and the exact field name. Wording such as "populated in only 14%" is correct but easy to overlook, and a reader or a program that scans answers for gaps looks for "missing" with the field name.

Rules for the sentence:
- ✅ Use the field name, the word "missing", and a number.
- ✅ Give the whole-field share and the filtered share, and say which one the answer depends on.
- ✅ Say who or what the missing rows may represent, when you can tell.
- 🚩 Never write only "some data may be missing". It names no field and gives no size.
- 🚩 Never say a field is complete or fully populated unless the whole-field count shows it.
- 🚩 Never drop the caveat because the number looks plausible.

## The Null-Check Instruction (Paste-In Form)

Use this paragraph when you delegate the analysis to another agent or prompt:

> Before you submit your answer, check how many rows are null or blank in every field your query filters, groups or aggregates on, using a count query such as `select count(*) ... where <field> is null`, or `count(<field>)` against `count(*)`. If a field is mostly missing, say so in the answer, naming the field and the share or count that is missing.

## Quality Checklist
- [ ] Every field in the query has a null and blank count for the whole field and for the filtered subset.
- [ ] The answer says which of the two shares it depends on.
- [ ] Each field over 5% missing is named, with its share, in the answer.
- [ ] A field over 50% missing leads the caveats.
- [ ] If no count query was possible, the answer says the missing share is unknown.

## Principles
1. Measure before you claim. A count query takes one call.
2. Name the field. A caveat without a field name cannot be checked.
3. Give the share. "Mostly missing" and "9% missing" lead to different decisions.
4. Count twice. A filter can hide the gap.
5. Missing is not random. Say who may be absent from the rows you kept.
6. Report what you could not measure as unmeasured.
