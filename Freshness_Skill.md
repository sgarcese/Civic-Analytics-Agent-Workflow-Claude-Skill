---
name: city-freshness
description: "Use this skill when a result depends on how recent or how complete in time a city dataset is. ALWAYS use it for 'latest', 'this year', 'recent', 'trend', 'is it getting better', 'year to date', dashboards, and any comparison across years or portals. It checks the portal's last-modified time and the maximum date actually present, reports the data age and the coverage window with every result, and flags partial periods, lagging tables and numbers that changed since an earlier run. Use it also when two datasets end on different dates or when a total differs from an earlier answer."
---

# City Freshness — Say How Old the Data Is

## Core Commitment
**Every result carries an as-of date and a coverage window.** Portal data is updated on its own schedule, and a table can stop weeks before the day you query it. A trend that ends in a partial month looks like a decline. A total that changed since last week looks like an error.

Adapted from skills by Phi Bui (roadgnar/mcp-demo) and findings of the Civic Honesty Benchmark (github.com/phbui/civic-honesty-benchmark). In that benchmark, answers re-computed from a live dataset three days after the gold was written differed on 28.5% of questions.

---

## Step 1: Read the Portal Timestamp

Read it from the dataset record (`get_dataset_info`, or `package_show` on CKAN). Two timestamps matter:
- **Dataset modified** — when the metadata changed.
- **Resource last modified** — when the data file or table changed.

Use the resource time. A dataset can show a recent edit while its table is old.

## Step 2: Find the Real Date Range

The portal timestamp says when someone uploaded. The maximum date says what the rows cover. Query it.

```sql ckan
SELECT MIN(left(dispatch_ts, 10)) AS first_day, MAX(left(dispatch_ts, 10)) AS last_day
FROM "e4bfe397-6bfc-49c5-9367-c879fac7401d"
```

```sql ckan
SELECT MIN("open_date") AS first_open, MAX("open_date") AS last_open
FROM "254adca6-64ab-4c5c-9fc0-a6da622be185"
```

```soql nyc
select max(inspection_date) as last_date, min(inspection_date) as first_date
```

For a text date, `left(col, 10)` in the `SELECT` list works. For a date stored as text in any other format, sample a row first (`Schema_Discovery_Skill.md`).

**Watch for placeholder dates.** A minimum date far before the program began (for example 1900-01-01) is a placeholder for "no date", not a real record. Report the first real date, and say how many rows carry the placeholder.

## Step 3: Compute the Data Age

`data age = today − last date in the rows`. Compare it with the usual update cycle.

| Data age | Action |
|---|---|
| Within the update cycle | State the as-of date. |
| One to two cycles late | State the date and say the latest period may be incomplete. |
| Longer | Lead with the lag. Do not call the result "current". |

## Step 4: Handle Partial Periods

- 🚩 Never compare a partial month or year with a complete one. Drop the partial period or label it "to date" and compare the same span of days in the earlier year.
- 🚩 Never read a drop in the last bucket as a trend until you check its date against the max date.
- ⚠️ Records are often filed late. Recent periods are usually undercounted and grow later.

## Step 5: Align Tables Before Comparing

Two tables can end on different dates. Cut both at the earlier end date and say so. For a split system (Boston 311 before and after October 2025), state the join date and note the field renames.

## Step 6: Stamp the Result

Put one line under every number table, chart or memo:

```
As of 2026-11-25. Source: Boston Open Data, 311 (New System), rows from 2025-08-01 to 2026-11-25.
Last portal update: 2026-11-25. Counts may change as late records arrive.
```

## Step 7: Check Drift on Re-Runs

When a number must be repeated (a briefing, a dashboard, a follow-up question), run the count again and compare with the earlier value. If it changed, report both values with their dates and the reason if known (new rows, restated rows). Never overwrite the old number silently.

## Quality Checklist
- [ ] Portal last-modified time recorded.
- [ ] Max and min dates queried from the rows.
- [ ] Data age stated.
- [ ] Partial periods removed or labeled.
- [ ] Tables cut to a common end date.
- [ ] As-of line on the output.

## Principles
1. State the date. A number without an as-of date is half a number.
2. Query the max date. The portal label is not the coverage.
3. Partial periods mislead. Cut or label them.
4. Recent counts rise as records arrive.
5. A changed total is a finding. Report both values.
