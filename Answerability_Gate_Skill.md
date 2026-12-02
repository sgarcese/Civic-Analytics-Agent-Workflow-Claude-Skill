---
name: city-answerability-gate
description: "Use this skill when a user asks a question about city data and before any query or analysis starts. ALWAYS use it first for 'how many', 'what is the rate', 'who', 'why', 'which neighborhood', 'is X worse than Y', 'what will happen' and 'does the data show' questions. It checks the schema for the field, the entity and the time period the question needs, then classifies the question as answerable, answerable but unreliable, or unanswerable from the available data. It declines unanswerable questions with the reason and offers the nearest question the data can answer. Use it also when a question names a field, group, year or measure you have not yet seen in a schema."
---

# City Answerability Gate — Decide Before You Query

## Core Commitment
**If the data cannot answer the question, say so and stop. Do not substitute a nearby number and present it as the answer.** A confident wrong answer does more harm than a clear "this dataset cannot say." The gate costs one schema call and runs before Phase 1. The decline goes through the host's decline mechanism (Step 4), never into an answer value such as "No".

**One conclusive check is enough.** A schema read that lacks the field settles the question. Decline in your next step, and run at most one confirming query. Do not try spelling variants of the missing field or probe sample rows for it.

Adapted from skills by Phi Bui (roadgnar/mcp-demo) and findings of the Civic Honesty Benchmark (github.com/phbui/civic-honesty-benchmark).

---

## When This Runs

Run it before Phase 1 (FRAME) for any request that asks for a fact or number. A request to "frame the problem" or "write a memo" from existing findings does not need it. `Problem_Framing_Skill.md` asks what can and cannot be answered. This gate answers that question with the schema in hand.

---

## Step 1: Extract What the Question Needs

Write four items from the question:
1. **Measure** — the thing counted or averaged (complaints, crashes, rating, response time).
2. **Entity** — who or what it is about (neighborhood, street, department, resident group).
3. **Period** — the dates or years.
4. **Comparison** — the baseline, group or place it is compared with.

## Step 2: Check Each Item Against the Schema

Run the discovery steps in `Schema_Discovery_Skill.md`: search, read the schema, sample one row. Then answer each line:

| Item | Test | Fail means |
|---|---|---|
| Measure | A field exists that records it | The measure is not collected |
| Entity | A field or geography exists at that level | The data is too coarse (city-level data cannot answer a block question) |
| Period | Dates cover it (see `Freshness_Skill.md`) | The period is outside the data |
| Comparison | Both sides are present in the data | One side is missing |
| Cause or intent | The question asks "why" or "who intended" | Open data records events, not motives |

Check the **value** too. Query for the exact category the user named. A field can exist and still never contain that value.

## Step 3: Classify

| Class | Definition | Action |
|---|---|---|
| ✅ **Answerable** | Every item passes and the measure is complete enough | Continue. Run `Data_Gap_Skill.md` before reporting. |
| ⚠️ **Answerable but unreliable** | Items pass, but the measure is noisy, mostly missing, self-reported, or changed definition mid-series | Answer, with the caveat stated first. |
| 🚩 **Unanswerable** | Any item fails | Decline. Do not run the closest query and report it. |

Signs a measure is unreliable:
- The dataset documentation states a reliability limit or survey margin.
- Over 50% of the field is missing.
- The system or field names changed during the period (Boston 311 changed in October 2025).
- The count reflects reporting behavior (311 volume measures who calls, not only what happens).
- A prediction or forecast is requested from historical records.

## Step 4: Decline Through the Host's Mechanism

Declining is an action, not a value. Use the first mechanism your host offers:
1. **A decline or abstain action or tool** in a structured report. Choose it, leave the answer empty, and put the reason and the nearest question in the explanation field.
2. **No such mechanism.** Begin the reply with this fixed sentence: "This question cannot be answered from this data." Then give the reason and the nearest question.

Never put a decline inside an answer field as a value ("No", "N/A", "not available"). A reader or a program cannot tell it from a real answer.

Use this shape:

```
🚩 This question cannot be answered from this data.

Asked: [the question in one line]
Reason: [the field, group, period or level that is absent]
What the data does hold: [fields and coverage, one line]
Nearest question I can answer: [a specific rewritten question]
Shall I run that one?
```

Rules:
- ✅ Name what is absent, not just "insufficient data".
- ✅ Offer exactly one nearest question, concrete enough to run.
- ✅ If another dataset or portal may hold it, name it. Do not guess its fields.
- 🚩 Never answer the nearest question without the user's yes.
- 🚩 Never fill the gap with a national figure, an estimate or an assumption presented as a finding.
- 🚩 Never answer from a field you did not find in the schema. If the field is absent, decline.

**Example.** Asked: "How many people were injured by potholes in Boston last year?" The 311 table records complaints about potholes and has no injury field. Decline, and offer: "How many pothole complaints were opened in each neighborhood last year?"

## Step 5: Caveat Template for Unreliable Answers

```
⚠️ Read with care: [reason, one line]. [Field] is [share]% missing / [measure] is [limitation].
The figure is [number]. It supports [what it can show] and does not support [what it cannot].
```

State the stated confidence from the checks that passed, never from how sure the answer feels. Use "high" only when the schema, the null counts and the freshness check all passed.

## Quality Checklist
- [ ] The four items (measure, entity, period, comparison) are written down.
- [ ] Each was checked against a real schema, not memory.
- [ ] The exact category or value was queried when the question names one.
- [ ] The class is stated in the first line of the answer.
- [ ] A decline names what is absent and offers one runnable question.

## Principles
1. Decide before you query. A clean number from the wrong field is the worst result.
2. Absence is a finding. Report it.
3. Decline the question and keep helping the user. Offer the nearest answer.
4. Confidence follows checks, not tone.
5. Open data records events. It rarely records causes, intent or the future.
