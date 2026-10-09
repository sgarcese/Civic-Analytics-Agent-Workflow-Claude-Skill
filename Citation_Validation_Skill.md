---
name: city-citation-validation
description: "Use this skill when the user needs to validate, footnote, or audit data claims in any AI-generated civic analysis output. ALWAYS trigger before finalizing a fact pack, memo, brief, or deck containing numeric claims. Layers on top of the J-PAL Claim Strength Framework by adding a verification dimension. Triggers include: 'validate this fact pack', 'check my citations', 'audit the data claims', 'are these numbers verified', 'produce a methodology appendix', 'add reproducible footnotes', 'verify before publishing', 'audit for hallucinations', or any situation where the user is finalizing an output that contains data claims and has not yet performed citation validation. Also use when reviewing an existing artifact for hallucinations or when a stakeholder challenges a number."
---

# City Citation Validation — Reproducibility & Hallucination Audit

A reproducible citation is the difference between a finding and a hallucination. This skill validates every data claim in an AI-generated civic analysis output and produces a Citation Audit Appendix that lets any reader re-execute the work in under five minutes.

## Core Commitment

Every numeric or factual claim that appears in a final artifact must be traceable to a re-executable query, an external citation, or a flagged hypothesis. **No claim may be presented as fact unless its source can be verified by the reader.**

This skill operates on the J-PAL Claim Strength Framework already in `Analytical_Skill.md` and adds a **verification axis** on top of the existing claim-type axis. A claim is described by both *what kind of claim it is* (descriptive, correlational, etc.) and *whether it has been verified*.

| | Verified | Cited (Unverifiable) | Unverifiable |
|---|---|---|---|
| **Strong causal** | RCT result, reproducible | Cited from peer-reviewed paper | LLM-asserted causation — **downgrade** |
| **Suggestive causal** | DiD result, reproducible | Cited from study | LLM-asserted — **downgrade** |
| **Correlational** | Re-run query confirms | External source quoted | LLM-asserted — **downgrade** |
| **Descriptive** | Re-run query confirms | Non-public data, flagged | No source — **remove or downgrade to Hypothetical** |
| **Hypothetical** | N/A — by definition not verified | Cited as hypothesis | Acceptable iff explicitly flagged |

This skill operates primarily on **descriptive and correlational claims** by re-executing queries against accessible data sources. Causal claims require methodology review and are out of scope. Hypothetical claims pass through if explicitly flagged.

## Step 1: Identify Data Claims

Read the artifact end-to-end. For each unit of content, ask:

- Does this assert a number?
- Does this assert a comparison, trend, or ratio?
- Does this assert a categorical fact ("the dominant category is X")?
- Does this assert a named timeframe paired with a value?
- Does this assert a stakeholder, policy, or program reference?

Build a **Claim Inventory** before doing any other work. Each entry includes:

- Claim ID (`C1`, `C2`, ...)
- Verbatim claim as it appears in the artifact
- Location (slide, section, paragraph)
- Apparent source as cited in the artifact (or `no source cited` if absent)

Do not skip claims that "feel right." A plausible-looking number is precisely the kind of hallucination this skill is designed to catch.

### Anti-pattern to catch

If a slide footer cites a dataset but no query, the footer is not a citation — it is a gesture toward one. Treat unsourced numbers and dataset-only footers identically: as claims requiring validation.

## Step 2: Classify Each Claim

For each claim in the inventory, assign two axes.

**J-PAL Claim Type** (from `Analytical_Skill.md`):

- Strong causal — "X caused Y"
- Suggestive causal — "Evidence suggests X contributed to Y"
- Correlational — "X is associated with Y"
- Descriptive — "The data shows X"
- Hypothetical — "One possible explanation is..."

**Verification Pathway** (decide which validation route to follow):

- **Direct query** — the claim is a count, sum, average, or filter result that maps to a single dataset query
- **Derived from query** — the claim is computed from one or more query results (percent change, ratio, share)
- **External citation** — the claim is sourced from a paper, news article, or external publication
- **LLM synthesis** — the claim has no clear source in the artifact and is not directly executable
- **Non-public data** — the claim references data that is not openly accessible (e.g. DPH, dispatch, internal logs)

Record both for each claim. The pathway determines the next step.

## Step 3: Re-Execute Where Possible

For **Direct query** and **Derived from query** claims, attempt re-execution.

### Direct query claims

1. Identify the dataset (Socrata ID, CKAN dataset, ArcGIS service)
2. Reconstruct the filter: which fields, which values, which date range, which geography
3. Use the appropriate MCP tool to execute the query
4. Compare the returned value to the claim:
   - **Exact match** → mark as Verified
   - **Within ±1% drift** → mark as Verified with freshness note
   - **>1% drift** → mark as Drifted; investigate before resolving
   - **Different by an order of magnitude** → mark as Failed; the claim may be hallucinated

### Derived query claims

1. Identify the inputs — each input is itself a Direct query, re-execute each
2. Document the formula
3. Apply the formula to the re-executed inputs
4. Compare the result to the claim using the same drift bands as above

Always validate **both layers**: the inputs *and* the formula. A correct formula applied to fabricated inputs is still a hallucination.

### Boundary normalization checks

Many civic datasets have geography fields with case-sensitivity issues, alternate spellings, or boundary updates. Specifically check:

- Case-sensitivity (`'Hayes Valley'` vs `'hayes valley'`)
- Multiple geographic taxonomies (police district vs analysis neighborhood vs supervisor district)
- Boundary changes over time, especially after redistricting
- Whether duplicate rows from join issues are being correctly aggregated

**Always document the normalization applied** as part of the citation, even when the answer is "none." A claim that doesn't disclose normalization is harder to reproduce than one that does — even when the value is correct.

### Schema verification

Field names change. Confirm via the schema tool before assuming any field name. Per `Analytical_Skill.md`: *"Have I confirmed field names via schema tool — not guessed?"*

## Step 4: Capture Reproducibility Metadata

For every claim that completes Step 3 successfully, capture the following block. **Use this exact structure** so downstream tools and human reviewers can parse it consistently.

```
CLAIM
[Verbatim claim text]

CLAIM ID
[C1, C2, ...]

LOCATION
[Slide N / Section X / Paragraph Y]

SOURCE
[Source name] — Dataset [ID] — [portal URL]

FILTER
[Filter expression — SoQL $where or equivalent, with line breaks for legibility]

BOUNDARY NORMALIZATION
[Any case-folding, geocoding, or duplicate-row handling applied — or "none"]

DATE RANGE
[ISO start, ISO end, with inclusive/exclusive flags]

QUERY URL
[Shareable URL produced by the data portal]

QUERIED AT
[ISO timestamp of query execution]

DERIVATION
[Formula — or "direct count, no aggregation"]

J-PAL CLAIM TYPE
[Strong causal | Suggestive causal | Correlational | Descriptive | Hypothetical]

VERIFICATION TIER
[Verified | Cited (unverifiable) | Unverifiable — flagged]

DRIFT
[None | <1% | >1% with note | Failed]

NOTES
[Schema caveats, data quirks, version of schema queried, anything else a reproducer needs]
```

For derived claims, also include:

```
INPUTS
- [Sub-claim 1 with its own SOURCE / FILTER / QUERIED AT]
- [Sub-claim 2 with its own SOURCE / FILTER / QUERIED AT]

FORMULA
[Math expression — e.g. "(141 − 235) / 235 = −0.40"]
```

## Step 5: Flag Unverifiable Claims

For claims that cannot be re-executed, follow these resolution rules.

### External citation claims

Require all of:

- URL or DOI
- Access date (ISO)
- Quoted passage that supports the specific claim
- Human-language source name

If any is missing, mark **Cited (unverifiable)** and request the missing element from the user. **Do not fabricate citations.**

### Non-public data claims

These cannot be re-executed by definition. Action:

- Keep the claim
- Mark **Cited (unverifiable) — non-public source**
- Document what data sharing agreement or interagency request would be needed to verify
- Be explicit: a non-public source is not a verified source — readers should treat the claim accordingly

### LLM synthesis claims

A claim with no apparent source in the artifact and no path to re-execution is a hallucination risk. Resolution depends on claim type:

- **Descriptive or Correlational** without source → downgrade language to Hypothetical (J-PAL); rephrase as "One possible explanation is..." or remove
- **Causal** without source → remove or rewrite as a hypothesis with an explicit "requires field validation" flag
- **Subjective rating** (HIGH/MEDIUM/LOW alignments, severity scores, "core/medium/low" labels) → require a written reasoning trail; otherwise mark **Unverifiable** and flag

**Never present an LLM-synthesized claim as Verified.** This is the single most important rule in this skill.

## Step 6: Emit Citation Output

Two output artifacts.

### Inline citation footer

Each slide, page, or section that contains a Verified or Cited claim carries a terse footer:

```
[Source name] ([dataset ID]) | [scope] | n=[count] | queried [ISO date] | see Appendix §[ref]
```

Filled example:

```
SF Open Data — Police Incidents (wg3w-h783) | Hayes Valley, Jan–May 2026 YTD | n=732 | queried 2026-05-07 | see Appendix §A.3
```

Multiple claims on a slide get a multi-line footer or a single "see Appendix" link with consolidated references.

### Citation Audit Appendix

Attach to the artifact (final pages of a deck, methodology section of a memo, separate file for a brief). Structure:

```
# Citation Audit Appendix

## Summary

- Total claims: [N]
- Verified: [n]
- Cited (unverifiable): [n]
- Unverifiable (downgraded or removed): [n]
- Drift detected: [n]

## Table of Contents

Group TOC entries by verification tier in the same order as the per-claim section — Unverifiable first, then Cited (unverifiable), then Verified. The tier heading replaces the tier column, so each table is just two columns: Ref and Claim. If a tier has no claims, keep the heading and write `(none)`. Short claim titles are 4–10 words — enough to identify the claim, not a full sentence.

**Use the navigation labels below in the TOC, distinct from the descriptive labels used in the per-claim section.** Distinct heading text avoids screen-reader ambiguity and prevents Markdown anchor collisions.

### Unverifiable findings

| Ref | Claim |
|---|---|
| [§A.1](#appendix-A1) | [Short claim title] |
| ... | ... |

### Cited findings

| Ref | Claim |
|---|---|
| [§A.2](#appendix-A2) | [Short claim title] |
| ... | ... |

### Verified findings

| Ref | Claim |
|---|---|
| [§A.3](#appendix-A3) | [Short claim title] |
| ... | ... |

## Per-claim reproducibility

**Group claims by verification tier so unvalidated items are visually prominent.** Order tiers by the user action they require:

1. **Unverifiable claims — downgraded or removed** first (the user must decide what to do about each)
2. **Cited claims — unverifiable in this audit** second (acceptable, but not re-executed)
3. **Verified claims — re-executed against source** last (the bulk of items, requiring no action)

If a tier has no claims, keep the heading and write `(none)` so the user can see the tier was checked.

The descriptive headings below differ from the shorter "Unverifiable findings / Cited findings / Verified findings" labels used in the Table of Contents, so screen readers and document outlines see distinct landmarks. The visual color and class hooks are still shared between TOC and per-claim sections.

### Unverifiable claims — downgraded or removed

[Per-claim blocks for any claim flagged Unverifiable, in claim-ID order]

### Cited claims — unverifiable in this audit

[Per-claim blocks for any claim with valid external citation but no re-execution path, in claim-ID order]

### Verified claims — re-executed against source

[Per-claim blocks for Verified claims, in claim-ID order]

## Audit metadata

- Audited at: [ISO timestamp]
- Skill version: [version of this skill]
- MCP tools used: [list]
- Datasets accessed: [list]
```

The summary is what most readers will look at; the per-claim blocks are what skeptical readers and reproducers will dig into.

## Output Format Adapters

The reproducibility metadata in Step 4 is format-agnostic. The inline footer and Citation Audit Appendix in Step 6 must adapt to the consuming artifact's format so citation links are clickable.

**Determine the consuming format first.** If unsure, ask: "Will this be rendered as Markdown, HTML, PDF, or a slide deck?" The default is Markdown.

### Markdown output (default)

Inline footer:

```
[Source name]([portal URL]) | [scope] | n=[count] | queried [ISO date] | [see Appendix §[ref]](#appendix-[ref])
```

Filled example:

```
[SF Open Data — Police Incidents (wg3w-h783)](https://data.sfgov.org/d/wg3w-h783) | Hayes Valley, Jan–May 2026 YTD | n=732 | queried 2026-05-07 | [see Appendix §A.3](#appendix-A3)
```

Appendix entries use the structure from Step 4 inside a fenced code block or as a `<details>` block if the renderer supports it.

### HTML output (for dashboards, web artifacts, fact-pack pages)

When the consuming artifact is HTML, emit semantic HTML so links are followable from the rendered output. Do not emit Markdown that the dashboard would need to convert at runtime.

Inline footer (HTML):

```html
<footer class="citation-footer" data-claim-id="C3">
  <a href="https://data.sfgov.org/d/wg3w-h783">SF Open Data — Police Incidents (wg3w-h783)</a>
  &middot; Hayes Valley, Jan–May 2026 YTD
  &middot; n=732
  &middot; queried <time datetime="2026-05-07">2026-05-07</time>
  &middot; <a href="#appendix-A3">see Appendix §A.3</a>
</footer>
```

Appendix entry (HTML), per claim:

```html
<section id="appendix-A3" class="citation-block">
  <h3>A.3 Larceny theft, Hayes Valley, 2025–2026 YTD</h3>
  <dl>
    <dt>Claim</dt>
    <dd>732 larceny theft incidents</dd>

    <dt>Location</dt>
    <dd>Slide 5</dd>

    <dt>Source</dt>
    <dd><a href="https://data.sfgov.org/d/wg3w-h783">SF Open Data — Police Incidents (wg3w-h783)</a></dd>

    <dt>Filter</dt>
    <dd><pre><code>incident_category = 'Larceny Theft'
AND analysis_neighborhood = 'Hayes Valley'
AND incident_datetime &gt;= '2025-01-01'
AND incident_datetime &lt; '2026-05-08'</code></pre></dd>

    <dt>Boundary normalization</dt>
    <dd>None</dd>

    <dt>Date range</dt>
    <dd>2025-01-01 (inclusive) → 2026-05-08 (exclusive)</dd>

    <dt>Query URL</dt>
    <dd><a href="https://data.sfgov.org/resource/wg3w-h783.json?$select=count(*)&amp;$where=incident_category%3D%27Larceny%20Theft%27%20AND%20analysis_neighborhood%3D%27Hayes%20Valley%27%20AND%20incident_datetime%3E%3D%272025-01-01%27%20AND%20incident_datetime%3C%272026-05-08%27">Run query</a></dd>

    <dt>Queried at</dt>
    <dd><time datetime="2026-05-07T14:32:11-07:00">2026-05-07 14:32:11 PT</time></dd>

    <dt>Derivation</dt>
    <dd>Direct count, no aggregation</dd>

    <dt>J-PAL claim type</dt>
    <dd>Descriptive</dd>

    <dt>Verification tier</dt>
    <dd><span class="verified">Verified</span></dd>

    <dt>Drift</dt>
    <dd>None</dd>
  </dl>
</section>
```

Appendix summary block (HTML):

```html
<section id="citation-audit-summary" class="citation-summary">
  <h2>Citation Audit Summary</h2>
  <table>
    <tbody>
      <tr><th>Total claims</th><td>[N]</td></tr>
      <tr><th>Verified</th><td>[n]</td></tr>
      <tr><th>Cited (unverifiable)</th><td>[n]</td></tr>
      <tr><th>Unverifiable (downgraded or removed)</th><td>[n]</td></tr>
      <tr><th>Drift detected</th><td>[n]</td></tr>
    </tbody>
  </table>
  <p class="audit-meta">
    Audited <time datetime="[ISO timestamp]">[ISO timestamp]</time>
    &middot; skill version [v]
    &middot; MCP tools: [list]
  </p>
</section>
```

Table of Contents block (HTML), placed immediately after the summary. The TOC mirrors the per-claim section's tier-grouped structure so users see the same order in both places. The tier-group headings carry the tier color via the same class hooks as the per-claim grouping wrapper, so styling stays consistent. The tier column is dropped since the heading carries it.

**TOC and per-claim section headings use distinct text** ("Unverifiable findings" vs "Unverifiable claims — downgraded or removed", etc.) so screen readers and document outlines don't surface duplicate landmarks. The visual color and class hooks are still shared.

```html
<section id="citation-audit-toc" class="citation-toc" aria-labelledby="toc-heading">
  <h2 id="toc-heading">Table of Contents</h2>

  <section class="tier-group tier-unverifiable">
    <h3 class="tier-heading">Unverifiable findings</h3>
    <table>
      <thead>
        <tr>
          <th scope="col">Ref</th>
          <th scope="col">Claim</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><a href="#appendix-A1">§A.1</a></td>
          <td>[Short claim title]</td>
        </tr>
        <!-- one row per Unverifiable claim, in claim-ID order -->
      </tbody>
    </table>
    <!-- if none: <p class="tier-empty">(none)</p> -->
  </section>

  <section class="tier-group tier-cited-unverifiable">
    <h3 class="tier-heading">Cited findings</h3>
    <table>
      <thead>
        <tr>
          <th scope="col">Ref</th>
          <th scope="col">Claim</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><a href="#appendix-A2">§A.2</a></td>
          <td>[Short claim title]</td>
        </tr>
      </tbody>
    </table>
  </section>

  <section class="tier-group tier-verified">
    <h3 class="tier-heading">Verified findings</h3>
    <table>
      <thead>
        <tr>
          <th scope="col">Ref</th>
          <th scope="col">Claim</th>
        </tr>
      </thead>
      <tbody>
        <tr>
          <td><a href="#appendix-A3">§A.3</a></td>
          <td>[Short claim title]</td>
        </tr>
      </tbody>
    </table>
  </section>
</section>
```

The nested `tier-group` sections use `<h3>` (one level below the TOC's `<h2>`) but reuse the same `tier-heading` and `tier-{tier}` class hooks as the per-claim grouping wrapper, so dashboard CSS for tier colors applies consistently across summary counts, TOC headings, per-claim section headings, and per-claim badges.

Per-claim grouping wrapper (HTML), placed after the TOC and wrapping the per-claim entries. Use the descriptive heading text below — distinct from the shorter "Unverifiable findings / Cited findings / Verified findings" labels in the TOC — so screen readers and document outlines see unique landmarks.

```html
<section id="appendix-unverifiable" class="tier-group tier-unverifiable">
  <h2 class="tier-heading">Unverifiable claims — downgraded or removed</h2>
  <!-- per-claim <section class="citation-block"> entries for Unverifiable claims, in claim-ID order -->
  <!-- if none, render: <p class="tier-empty">(none)</p> -->
</section>

<section id="appendix-cited-unverifiable" class="tier-group tier-cited-unverifiable">
  <h2 class="tier-heading">Cited claims — unverifiable in this audit</h2>
  <!-- per-claim entries for Cited (unverifiable) claims -->
</section>

<section id="appendix-verified" class="tier-group tier-verified">
  <h2 class="tier-heading">Verified claims — re-executed against source</h2>
  <!-- per-claim entries for Verified claims -->
</section>
```

Always emit tier groups in the order **Unverifiable → Cited (unverifiable) → Verified**. This puts user-actionable items at the top of the appendix where they cannot be missed.

### Tier color guidance

The `tier-heading` element inside each `tier-group` should pick up the same color as the corresponding `class="tier ..."` badge on individual claims. The skill emits the class hooks; the dashboard's stylesheet defines the actual colors. Recommended semantic mapping for dashboards that don't already have a palette:

- `tier-unverifiable` — high-attention color (red / dark red)
- `tier-cited-unverifiable` — moderate-attention color (yellow / amber)
- `tier-verified` — low-attention color (green / muted green)

Headers, badges, and TOC tier columns should use the same color per tier so a user scanning the appendix sees a consistent visual language. Counts in the Summary block can also be linked to their respective tier-group sections (`<a href="#appendix-unverifiable">[n]</a>`) for one-click navigation to anything flagged.

### HTML emission rules

1. **URL-encode all query strings.** Socrata SoQL `$where` clauses contain spaces, equals signs, and quotes — they must be percent-encoded in `href` attributes. A "Run query" link that 404s is worse than no link.
2. **Use `<time>` for all timestamps.** Machine-readable in `datetime`, human-readable in the element body.
3. **Use `<dl>`/`<dt>`/`<dd>` for the per-claim block.** It's the semantic match for label-value pairs and renders cleanly in default browser styles.
4. **Use `id="appendix-[ref]"`** consistently so footer links anchor correctly.
5. **Add CSS hooks** (`class="citation-footer"`, `class="citation-block"`, `class="verified"` etc.) so the dashboard can style without modifying skill output.
6. **Escape user-supplied content** in HTML — especially `<` and `>` inside SoQL filter blocks, which would otherwise be interpreted as tags.

### Other formats

- **PDF**: produce HTML or Markdown and let the PDF generator handle linkification. Do not embed format-specific PDF anchors in the skill output.
- **Slide deck (PPTX/Google Slides/Keynote)**: emit Markdown with full URLs (not just anchor text), since most slide tools auto-linkify URLs but won't follow Markdown anchor syntax.
- **Plain text**: full URLs inline, no Markdown link syntax.

When in doubt, ask the user which format the artifact will be rendered in.

## Common Validation Patterns

### Pattern 1: Filtered count claim

A claim like *"732 larceny theft incidents in [neighborhood], 2025–2026 YTD"* reduces to a single Socrata query:

```
GET https://data.[city].gov/resource/[dataset-id].json
  ?$select=count(*)
  &$where=incident_category='Larceny Theft'
    AND analysis_neighborhood='[neighborhood]'
    AND incident_datetime>='2025-01-01'
    AND incident_datetime<'2026-05-08'
```

Verify: returned count matches the claim. Capture URL, timestamp, normalization if applicable.

### Pattern 2: Percent change claim

A claim like *"−40% decline, Jun 2024 → Apr 2026"* reduces to two filtered counts plus a formula:

```
Input A (Jun 2024 monthly count):
  GET ... &$where=... AND date_trunc_ym(incident_datetime)='2024-06'

Input B (Apr 2026 monthly count):
  GET ... &$where=... AND date_trunc_ym(incident_datetime)='2026-04'

Formula: (B − A) / A
```

Verify: each input matches the underlying numbers cited in the artifact; formula produces the claimed percentage. **Both layers must verify**, not just one.

### Pattern 3: Top-N hotspot claim

A claim like *"5 of top 10 hot spots are on [street]"* reduces to a group-by query plus a string match:

```
$select=intersection, count(*)
$where=...
$group=intersection
$order=count(*) desc
$limit=10
```

Verify: re-execution returns the same top-10 list; count which intersections contain the named street. Document tie-breaking if multiple intersections share a count at the boundary.

### Pattern 4: Cross-source comparison

A claim like *"311 cleaning is the #1 category"* reduces to a category-share query on the 311 dataset, separate from any incident dataset. **Do not conflate datasets.** Each gets its own SOURCE block in the Citation Audit Appendix.

### Pattern 5: Per-capita / per-100k normalization

A claim like *"violent crime per 100,000 residents"* or *"311 calls per capita"* is a **derived claim with two inputs**, not a single Descriptive claim:

- **Numerator** — count or sum from a queried dataset (validates like Pattern 1)
- **Denominator** — population figure that frequently comes from **outside the source dataset**

The critical risk: the denominator is often provided by the model from training-data background knowledge, not from a queried source. This failure is invisible in the rendered output — readers see a single rate value and reasonably assume the whole thing is data-derived.

Validate:

1. **Source the denominator.** Where did the population value come from — US Census Bureau (which dataset, which vintage), state demographic estimates (CA DOF, etc.), or the artifact's own context? If the answer is "I used a number I knew," mark the rate as **Unverifiable** even when the numerator verifies.
2. **Verify the denominator.** Re-query the cited population source. Capture the same metadata as any other claim — dataset, vintage, query URL, queried_at, geography.
3. **Check temporal alignment.** A trend chart spanning multiple years cannot use a constant denominator silently. If population varied across the chart's timeframe, the denominator must vary too — or the chart must explicitly disclose *"rates computed using [year] population held constant across all years."* A constant denominator across a shifting population absorbs population change into the rate, distorting the trend shape.
4. **Check geographic alignment.** Population must match the same geographic boundary as the numerator (city vs county vs neighborhood vs district). Mismatched geographies are a common silent error.

If any of (1)–(4) fail, mark the rate as **Unverifiable** even when the numerator is Verified. **The rate is contaminated by an unverified input.**

### Pattern 6: Estimated / projected value

A claim like *"District level est., −54%"* with the word *estimated* attached requires a methodology block explaining the projection:

- What baseline was used?
- What model/method produced the estimate (linear extrapolation, time-series forecast, ratio scaling)?
- What is the confidence interval, if any?

If no methodology can be reconstructed, the estimate is LLM synthesis — mark **Unverifiable** and downgrade to Hypothetical.

## Validation Pitfalls to Avoid

| Pitfall | Why it matters | What to do instead |
|---|---|---|
| Citing only the dataset name | Dataset alone doesn't reproduce a stat | Capture filter, date range, query URL |
| Re-using a number from the prompt without re-execution | The prompted number may be the hallucination | Re-execute every claim, even ones the user supplied |
| Trusting a "live data" claim because it has a date | A date alone isn't reproducibility | Require query URL + queried_at timestamp |
| Treating a non-public-data claim as verified because it cites a department | Department names aren't sources | Mark as Cited (unverifiable) — non-public |
| Letting drift slip silently | Live data shifts; readers may run a different number | Document drift bands; flag >1% explicitly |
| Skipping boundary normalization disclosure | Reproducers will get different numbers | Always document normalization, even when it's "none" |
| Verifying inputs but not the formula | Inputs verified ≠ derived stat verified | Re-apply the formula and show both layers |
| Accepting LLM synthesis because it sounds plausible | Plausible-sounding claims are precisely the hallucination surface | Downgrade to Hypothetical or remove |
| Confusing "in the dataset" with "in the artifact" | A query that returns *a* number is not the same as a query that returns *the cited* number | Compare returned value to artifact value, not just confirm the query runs |
| Copying a prior citation block to a new claim | Citation blocks are claim-specific | Build a fresh block for every claim |
| Treating per-capita rates as single Descriptive claims | Rates are derived; the denominator is its own claim that frequently comes from training-data background knowledge, not a queried source | Validate numerator AND denominator separately; check temporal and geographic alignment of the denominator (Pattern 5) |
| Using a constant denominator across a multi-year trend | Population shifts get absorbed into the rate, silently distorting the trend shape | Either vary the denominator by year, or explicitly disclose the constant assumption in the rate's footer |

## Handoff Back to Invoking Phase

When invoked from another skill (Analytical, Communication, or directly), return:

- **Validated artifact** — the original artifact with inline citation footers added and the Citation Audit Appendix attached
- **Claim Inventory** — the full table of claims with verification tiers, in claim-ID order
- **Audit log** — every query executed during validation, with timestamps and URLs
- **Open issues** — any claim that could not be cleanly resolved, with the recommended action (request more info, downgrade language, remove)

The invoking phase is responsible for accepting the open issues or escalating them to the user. Do not silently drop unresolved claims.

## Citation Validation Core Values

- **Reproducibility over rhetoric** — a claim that cannot be reproduced does not belong in a final artifact, no matter how compelling the framing
- **Transparency over reassurance** — flag what cannot be verified rather than smoothing it over
- **Honesty about scope** — say "non-public" when it is non-public; say "Hypothetical" when it is hypothetical; never present a downgrade as a verification
- **Standard formatting** — every Citation Audit Appendix uses the same structure, so reviewers across cities and projects know where to look
- **Trust by inspection** — a reader should be able to inspect any claim and either accept it, re-execute it, or reject it on the spot
