---
name: research-data
description: Envisioning's rules for building a research dataset that a reader can trust and a chart, table, map or radar can show. Covers scoping the dataset, items and categories, the two kinds of values (measured from source data, or judged against a rubric), scoring with blind double scoring and agreement checks, normalizing without imputing, entry and intro texts, sources and provenance, and a plain JSON format, ending with a gate to pass before publishing. Use when someone builds a database of technologies, trends, signals, organizations, countries, policies or forecasts; scores items on a rubric; builds an index or benchmark from indicators; writes the method or intro text for a dataset; prepares data for a visualization; or asks whether a dataset is ready to publish.
license: CC-BY-4.0
metadata:
  author: Envisioning
  version: "0.2.0"
  homepage: https://www.envisioning.com/agents
---

# Research data, the Envisioning rules

A research dataset is a set of items, each described in text and given values
that a reader has to trust. A visualization shows every weakness in it: a
score where every item has the same value draws nothing, a missing value drawn
as zero tells a false story, a vague text next to a precise number makes the
number look invented.

These rules come from about 60 research hubs, a benchmark of national
capability built from public indicators, and a record of published forecasts
graded against what happened. Follow them in order. Stop at the gate in step
9 and report the numbers.

References, read when you need them:
- `references/format.md`: the JSON shape and the integrity checks.
- `references/scales.md`: ready-made judged scales (readiness, impact, investment) with labels.
- `references/radar.md`: extra rules when the output is a radar.

## 0. Know the output

Ask, or decide and say, where the data will be shown: a radar, a table, a
chart, a map, a report, or an API other people build on. The output sets the
size of the dataset, the length of texts and how many categories a reader can
tell apart. When the output is a radar, read `references/radar.md` now.

## 1. Scope the dataset

Write the boundary before you collect a single item. One paragraph:
- the question the dataset answers, and who reads it;
- the unit: one item is one technology, signal, organization, country, policy, claim. One unit per dataset;
- the scope: domain, region, population. Every value is a value in this scope;
- the date the data describes.

## 2. Items

- Every item has a stable string id, kebab-case, never reused for a different item.
- Merge near-duplicates: two items a reader cannot tell apart from title and summary.
- Collect in passes: list, add what is missing, remove what is redundant, look for gaps. Keep a Rejected list and a Coverage gaps list, each with reasons. Publish both with the data.
- Check the balance before you call the dataset done. Count items per category, per region, per stage. Datasets drift toward what is easy to find: early research over deployed work, US and EU over other regions, large organizations over small ones. If the imbalance is deliberate, say so in the intro.

## 3. Categories and tags

Categories split the dataset; every item has exactly one. Tags are filters; an item can have several.
- Categories are mutually exclusive. For each pair that people confuse, write a one-line tie rule.
- Each category and each tag value has an id, a label and a one- or two-sentence description.
- Never publish an "uncategorized" bucket. Assign the item or drop it.
- Add a tag type only if you assign it to every item it applies to, in the same pass. A tag type nobody assigned is worse than none.
- Each tag value is used by at least 2 items. A tag on one item is a description.
- All values of one tag type answer one question, for example "what kind of evidence?". Write the question in the tag type's description.

## 4. Values

Every numeric or ordinal field is one of two kinds. Decide which before you
fill it, and record the kind in the field's definition.

- **Measured**: taken from source data. A share of GDP, a count of patents, a date, a price.
- **Judged**: assigned by a person or an agent against a rubric. A readiness level, an impact score, a verdict on a forecast, a main barrier.

Never mix the two in one field. A measured value with a judged correction is two fields.

### 4.1 Write the field before you fill it

For every field, before the first value:
- a name and a one-sentence summary that a reader outside the team understands;
- the unit, or the scale with a label and a description for every value;
- the direction: higher means more of what the name says. Never let 1 mean "best" on one field and "worst" on another;
- for measured fields: the source, why this source measures what the name says, and what it misses. Write this before you look at the values, so the values cannot steer the choice;
- for judged fields: anchors (one concrete example for each value), tie rules between adjacent values and between fields that overlap, and the evidence a high value needs.

### 4.2 Measured values

- Store the raw value, its unit, the source, the source's date for the value and the date you retrieved it. Normalized values are a second field, never a replacement.
- Missing is missing. Store null. Do not impute, interpolate or carry a value forward. Report coverage instead.
- Set a recency limit and apply it: a value older than the limit does not count.
- Normalize against a fixed reference frame (a stated set of items and a stated year), not against whatever the dataset holds this week. Otherwise every update moves every score.
- Clip outliers by a stated rule (for example, Tukey fences at k = 3) and record which values were clipped.
- A composite needs a minimum number of observed inputs. Below it, publish no composite for that item.
- Confidence is coverage, recency and source quality together. Show it beside the value, never folded into it.
- Every ingest appends to a revision log: item, field, old value, new value, source, date.

### 4.3 Judged values

Design:
- Use an integer scale, 1 to 5 unless a standard scale exists. 1 to 3 or 1 to 4 only when there really are only that many states.
- Include an `unknown` value that is not the lowest value. "No evidence found" and "none" are different answers.
- Default evidence rule: a value of 3 or more on a 1 to 5 scale needs at least one source that shows it.

Score:
- Score comparatively across the whole dataset, not one item at a time. A scan where everything is High scored nothing.
- Spread check after scoring: no field has more than 50% of items on one value. If it fails, the scale or the anchors are wrong. Fix the definition and rescore every item.
- Store the value, the confidence and a rationale of at most 400 characters as separate fields.

Check, for values someone will act on:
1. Two scorer agents work blind: same model, same instructions, same search budget, separate output folders. Neither sees the other's work.
2. Gate: Cohen's kappa of 0.6 or more on categorical fields, quadratic weighted kappa of 0.6 or more on each ordinal field. A field that fails does not ship. Revise its definition and rerun.
3. An adjudicator settles every disagreement of 2 or more steps from the evidence, not by averaging.
4. An auditor rechecks a fixed-seed sample of at least 30 agreed values. Above 15% errors, nothing ships.
5. Record the method version, a run id and the run date. Keep the raw scores, the agreement figures and the audit.

For descriptive values in a public catalog, one scorer is acceptable. Run the spread check and have a second agent rescore a 10% sample. Report the agreement.

Agreement shows that scorers apply the definition the same way. It does not show that a value is right. Say so in the method text.

### 4.4 Rules for both kinds

- Every value is inside the declared unit or scale.
- Never rescale on import. If a tool needs another scale, convert in the tool and keep the stored value as it was measured or scored.
- Publish components with any composite or ranking. A single headline number with no parts invites a reading the data cannot support.
- A value describes one date. Store the date with it. Rerun, do not edit, when the world moves.

## 5. Entry texts

Every item has a title, a summary and a description. The output may set
tighter limits; `references/radar.md` does for radars.

| Field | Default target |
|---|---|
| title | a name, not a sentence; 1 to 6 words |
| summary | 60 to 100 characters, a fragment, no full stop; says what it is |
| description | 150 to 250 words in 2 or 3 paragraphs: what it is; why it matters in this scope; where it stands now and what limits it |

Rules:
- Ground every claim in a source you opened or in the dataset's own values. Other items give vocabulary, not facts.
- Never invent company names, numbers, dates, amounts, papers or patents. If you cannot check a claim, leave it out. Do not hide it behind "research suggests".
- Name actors and places. If the text still reads the same with the title removed, it says nothing.
- No hype words: cutting-edge, game-changing, revolutionary, transformative potential, rapidly evolving landscape.
- The text agrees with the values. An item at readiness 3 is not "widely deployed"; a country with thin coverage is not "a leader".
- Review a sample by reading. Do not approve generated text in bulk; generated descriptions overshoot length and repeat each other.

## 6. Intro and method text

The intro says what the dataset is, how to read it and what it does not claim.
- Name exactly the fields the dataset has. Count them. An intro that says "four dimensions" and lists three loses the reader at once.
- For each field: what it measures, its kind (measured or judged), the scale from low to high, and how the output shows it.
- State the boundary, the date of the data, the method in one paragraph, the coverage, and the limits. Write the limits as a hostile reviewer would.
- If you copied the intro from another dataset, search the text for that dataset's name, domain and region before you publish.
- Cut any sentence that would fit every dataset.
- Keep one copy of each text, in the place the output reads it from.

## 7. Sources

- Every item has at least one source. Every high judged value and every measured value has a source that shows it.
- Use only URLs you opened or that a search returned in this run. A citation from model memory is not a source; a large share of them do not resolve.
- For each source: url, title, publisher, publication date, retrieval date, type (dataset, article, paper, patent, report, standard, news), and one sentence on what it shows for this item.
- Prefer primary sources: dataset or API, then the organization's own page, then press release, then news.
- Prefer sources a reader can inspect. A value from a paywalled or unpublished source needs a note on how to check it.
- Check every URL before you publish: it opens, it is not a paywall stub, it says what you claim.

## 8. Format

Data at rest is plain JSON, or JSON Lines for evidence, revisions and run
logs, checked by one schema. Never define the same shape in two places. The
shape and the checks are in `references/format.md`.

- Ids are unique strings. Titles produce unique slugs.
- Scope-specific items carry the scope in the id, for example `usa__small-modular-reactors`.
- Corrections append; do not overwrite in place. If a tool overwrites values, keep a snapshot before each rerun.
- Publish a CSV next to the JSON when people outside your team will use the data.

## 9. Gate

Do not publish or hand over until every line is true:
- [ ] Boundary paragraph written: unit, scope, date, output.
- [ ] Balance counted per category and per the dimensions that matter; gaps listed.
- [ ] Categories exclusive, each with id, label, description; no "uncategorized".
- [ ] Every tag type assigned in full; every tag value used at least twice.
- [ ] Every field defined before filling: kind, unit or scale, direction, and source note or anchors.
- [ ] Measured: raw value, source and dates stored; no imputed values; recency limit applied; reference frame fixed.
- [ ] Judged: spread check passed; agreement check run where step 4.3 requires it, with the figures recorded.
- [ ] No out-of-scale or rescaled values; missing stored as null.
- [ ] Every item has a source; every URL checked.
- [ ] Texts inside the targets and in agreement with the values.
- [ ] Intro names exactly the fields present, with the method, coverage and limits.
- [ ] Ids unique strings; references resolve; schema check passes.
- [ ] The output's own rules passed (for a radar, `references/radar.md`).

Report to the person who asked: item count, count per category, distribution
or coverage per field, agreement figures, and the gaps left open.
