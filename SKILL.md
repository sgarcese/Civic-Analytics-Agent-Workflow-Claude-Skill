---
name: city-analysis-workflow
description: "Master workflow skill for City of Boston policy analysis and civic innovation. ALWAYS use this skill for any request involving Boston city data, city services, neighborhood equity, public policy, government performance, 311 analysis, housing, safety, transportation, or any civic issue — even if the user hasn't explicitly asked for a 'full analysis'. This skill orchestrates five sub-skills: city-problem-framing (Bloomberg-inspired), city-policy-analysis (J-PAL-inspired), city-communication (GovLab/InnovateUS-inspired), city-benchmarking (cross-city comparison using San Francisco, Seattle, and DC data), and city-performance-management (Results for America / PerformanceStat). Four data-honesty sub-skills run alongside them: city-answerability-gate (decide whether the data can answer before querying), city-schema-discovery (read the real schema and count with queries, not rows), city-data-gap (count and disclose missing values) and city-freshness (state data age and coverage). Use this skill for: 'full analysis', 'policy brief', 'data-driven recommendation', 'city improvement project', 'investigate [issue]', 'compare Boston to other cities', 'what does the data show', 'help me write a memo about', or any request that combines problem definition, data analysis, and communication for government or civic purposes."
---

# City Policy Analysis — Master Orchestrator

## Four-Phase Integrated Framework

| Phase | Source Methodology | When to Use | Reference File |
|-------|-------------------|-------------|----------------|
| **1. FRAME** | Bloomberg Center for Public Innovation (JHU) | Problem is undefined or needs scoping | `Problem_Framing_Skill.md` |
| **2. ANALYZE** | J-PAL, MIT — Evidence-to-Policy | Running numbers, finding patterns, equity analysis | `Analytical_Skill.md` |
| **3. COMMUNICATE** | The GovLab (NYU) / InnovateUS | Writing memos, briefs, dashboards, community reports | `Communication_Skill.md` |
| **4. BENCHMARK** | Cross-city comparison using Boston + San Francisco + Seattle + DC data | Comparing Boston to peer cities, learning from elsewhere | `Benchmarking_Skill.md` |
| **5. PERFORM** | Results for America / PerformanceStat (CitiStat) | Budget × staffing × service outcomes: cost-per-outcome, workload-per-FTE, efficiency trends | `Performance_Management_Skill.md` |
| **0. GATE** | Data-honesty check (Civic Honesty Benchmark) | Before Phase 1 on any fact or number question: can this data answer it? | `Answerability_Gate_Skill.md` |
| **0. DISCOVER** | Schema-first querying | Before the first query on any dataset: fields, types, dialect, row limits | `Schema_Discovery_Skill.md` |
| **2b. VERIFY** | Missing-data disclosure | Before reporting any statistic: null and blank counts per field | `Data_Gap_Skill.md` |
| **2c. DATE** | Data age and coverage | Trends, "latest", comparisons across years or portals | `Freshness_Skill.md` |

> **Always read the relevant sub-skill file before beginning each phase.**

> **Before any number goes into an answer:** read `Data_Gap_Skill.md`. Count the empty values of each field the answer uses (whole field and covered rows) first, then answer, and state the field name and the empty share. If the data cannot answer the question, read `Answerability_Gate_Skill.md` and decline.

---

## Quick Decision Router

```
User Request
│
├─ ANY question that asks for a fact or number about city data (run first)
│   → Read Answerability_Gate_Skill.md → classify: answerable / unreliable / unanswerable
│   → Read Schema_Discovery_Skill.md before the first query on a dataset
│
├─ "What data does Boston have on..." / "Help me define the problem"
│   → Read Problem_Framing_Skill.md → Run Phase 1
│
├─ "Analyze / run the numbers / what does the data show / is there an equity issue"
│   → Read Analytical_Skill.md → Run Phase 2
│
├─ "Write a memo / create a brief / make a dashboard / present these findings"
│   → Read Communication_Skill.md → Run Phase 3
│
├─ "Compare Boston to other cities / how does Boston rank / what works elsewhere"
│   → Read Benchmarking_Skill.md → Run Phase 4
│
├─ "Budget vs. performance / cost per outcome / workload per FTE / are we getting results / staffing efficiency / how much does it cost to / is the department understaffed / overtime analysis"
│   → Read Performance_Management_Skill.md → Run Phase 5
│
├─ "How many / what share / average / trend / latest / can I trust this number" (before reporting a figure)
│   → Read Data_Gap_Skill.md (null counts) and Freshness_Skill.md (data age) → Run Phase 2b / 2c
│
└─ "Full analysis / investigate / give me a recommendation / policy project"
    → Run all relevant phases in sequence
```

---

## MCP Tool Reference — All Three Cities

### Boston Open Data (Primary)
```
search_datasets(query)           → Discover datasets by topic
get_dataset_info(dataset_id)     → Find resource IDs and metadata
get_datastore_schema(resource_id)→ Get exact field names before querying
query_datastore(resource_id, filters={}, sort="", limit=100, date_range={})
```

### San Francisco Open Data (Benchmarking — Socrata)
```
San Francisco Open Data:socrata__search_datasets(query)
San Francisco Open Data:socrata__get_dataset(dataset_id)
San Francisco Open Data:socrata__get_schema(resource_id)
San Francisco Open Data:socrata__query_dataset(resource_id, ...)
San Francisco Open Data:socrata__execute_sql(soql_query)
```

### Seattle Open Data (Benchmarking — Socrata)
```
Seattle Open Data:socrata__search_datasets(query)
Seattle Open Data:socrata__get_dataset(dataset_id)
Seattle Open Data:socrata__get_schema(resource_id)
Seattle Open Data:socrata__query_dataset(resource_id, ...)
Seattle Open Data:socrata__execute_sql(soql_query)
```

### DC Open Data (Benchmarking — ArcGIS)
```
DC Open Data:arcgis__search_datasets(query)
DC Open Data:arcgis__get_dataset(dataset_id)
DC Open Data:arcgis__query_data(dataset_id, ...)
DC Open Data:arcgis__get_aggregations(dataset_id, ...)
```

**⚠️ ALWAYS confirm field names via schema before querying any dataset in any city.**

---

## Standard MCP Sequence (All Cities)
```
1. search_datasets("topic")         → find dataset IDs
2. get_dataset_info("dataset-id")   → find queryable resource IDs
3. get_datastore_schema(resource_id)→ confirm EXACT field names
4. query_datastore(resource_id, ...) → retrieve records
```

---

## Boston 311 Schema Cheat Sheet (Critical)

The 311 system changed in October 2025. Field names differ:

| Concept | Legacy (2011–Oct 2025) | New System (Oct 2025+) |
|---------|----------------------|----------------------|
| Open date | `open_dt` | `open_date` |
| Close date | `closed_dt` | `close_date` |
| Service type | `type` | `service_name` |
| Department | `department` | `assigned_department` |
| Neighborhood | `neighborhood` | `neighborhood` (same) |
| On-time | `on_time` | `on_time` (same) |

Key resource IDs: `dff4d804-...` (2024), `9d7c2214-...` (Jan–Oct 2025), `254adca6-...` (New System, Oct 2025+)

---

## Cross-Phase Quality Standards

### Rigor (J-PAL): Every claim is grounded in data or clearly labeled as interpretation. Confidence level stated. Limitations named, not buried.

### Human-Centeredness (Bloomberg): Problem framed around people's lived experience. Recommendations are implementable by real city staff.

### Inclusivity (GovLab): Equity lens applied. Plain-language versions exist. Feedback mechanisms included.

### Transparency: Data sources cited with IDs. Methodology reproducible. Findings shareable as open knowledge.

---

## Supporting Files in This Skill Set

| File | Purpose |
|------|---------|
| `Problem_Framing_Skill.md` | Bloomberg methodology: scope, stakeholders, assumptions |
| `Analytical_Skill.md` | J-PAL methodology: descriptive → diagnostic → equity |
| `Communication_Skill.md` | GovLab/InnovateUS: memos, briefs, dashboards, engagement |
| `Benchmarking_Skill.md` | Cross-city comparison using San Francisco, Seattle, and DC data; includes Performance Management Benchmarking module |
| `TEMPLATES.md` | Fill-in-the-blank templates for 6 output types |
| `CHECKLISTS.md` | Pre-flight and review checklists for all phases |
| `PROMPTS.md` | Example prompts organized by phase and complexity |
| `REFERENCE.md` | Boston dataset directory, field names, cross-referencing |
| `Performance_Management_Skill.md` | Results for America / PerformanceStat: budget × staffing × outcomes efficiency analysis |
| `EXAMPLE-311-equity.md` | Complete worked example: 311 response equity analysis |
| `Answerability_Gate_Skill.md` | Decide answerable, unreliable or unanswerable before querying; decline with the nearest answerable question |
| `Schema_Discovery_Skill.md` | Find, read the schema, sample a row; dialect rules and row-limit traps for CKAN and Socrata |
| `Data_Gap_Skill.md` | Count null and blank values per field before reporting a statistic; name the field and share |
| `Freshness_Skill.md` | Portal last-modified, max date in the rows, data age, partial periods, as-of stamp |

---

## When Creating Documents
- Word docs (.docx): Also read `/mnt/skills/public/docx/SKILL.md`
- Presentations (.pptx): Also read `/mnt/skills/public/pptx/SKILL.md`
- Spreadsheets (.xlsx): Also read `/mnt/skills/public/xlsx/SKILL.md`
- Dashboards (React/HTML): Also read `/mnt/skills/public/frontend-design/SKILL.md`
