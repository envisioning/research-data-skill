---
name: research-data
description: Envisioning's rules for producing research data that a radar or other visualization can show and a reader can check. Covers scoping a corpus, categories and tags, designing and scoring metrics (readiness, impact, investment or your own), checking scores with blind double scoring, writing entry texts and intro texts, sources and provenance, and a plain JSON format. Use when someone builds a technology or trend database, scores items for a radar, writes metric explainers or the intro to a research collection, prepares data for a chart or radar, or asks whether a dataset is ready to publish.
license: CC-BY-4.0
metadata:
  author: Envisioning
  version: "0.1.0"
  homepage: https://www.envisioning.com/agents
---

# Research data, the Envisioning rules

A radar makes every weakness in its data visible. A metric where every item
has the same score draws a ring of dots. An item with no category falls out of
the picture. A vague description sits next to a precise number and makes the
number look invented.

These rules come from building about 60 research collections and from
grading published forecasts against what happened. Follow them in order.
Stop at the gate in step 10 and report the numbers.

Read when you need them:
- `references/format.md`: the JSON shape and the integrity checks.
- `references/scales.md`: the default readiness, impact and investment scales, with labels.

## 1. Scope the corpus

Write the boundary before you collect a single item. One paragraph:
- the question the collection answers, and who reads it;
- the item type: technology, signal, trend, organization. One type per collection;
- the domain and the region. Every score is a score in this scope;
- the date the data describes.

Size and balance:
- 30 to 190 items. Under 30, a radar looks empty. Over about 150, labels collide.
- No category under 10% or over 40% of the items.
- Count the readiness distribution. Collections drift towards early research and away from deployed, regional and cross-industry items. If the collection is speculative on purpose, say so in the intro.
- Merge near-duplicates: two items a reader cannot tell apart from title and summary.
- Collect in passes: list per category, add what is missing, remove what is redundant, look for gaps. Keep a Rejected list and a Coverage gaps list, each with reasons.

## 2. Categories

Every item has exactly one category. The radar slices by category.
- 4 to 8 categories. For technology collections a good default is hardware, software, applications, ethics and security.
- Mutually exclusive. For each pair that people confuse, write a one-line tie rule.
- Each category has a stable id, a label, a one- or two-sentence description, a color and a position (the order of the slices).
- Never publish an "uncategorized" bucket. Assign the item or drop it.

## 3. Tags

Tags are filters. A tag type that nobody assigned is worse than none.
- Add a tag type only if you assign it to every item it applies to, in the same pass.
- At most 3 tag types.
- Each tag value is used by at least 2 items. A tag on one item is a description.
- All values of one tag type answer one question, for example "what kind of evidence?". Write the question in the tag type's description.

## 4. Metrics

### 4.1 Position sets the visual

On a radar, the metric's position decides how it is drawn:

| Position | Visual | Good fit |
|---|---|---|
| 1st | distance from the center | the metric with the most spread and a clear direction: readiness, time to effect |
| 2nd | bubble size | magnitude: impact, severity |
| 3rd | bar or secondary mark | an amount: investment, intensity, confidence |

The default set is readiness (TRL 1 to 9), impact 1 to 5 and investment 1 to 5.
See `references/scales.md`. Investment means resources committed today, not
investment needed. Say which in the definition if you change it.

### 4.2 Write the metric before you score

Each metric needs, before the first value:
- a name and a one-sentence summary that a reader outside the team understands;
- an integer scale with a label and a description for every value. 1 to 5 unless a standard scale exists. 1 to 3 or 1 to 4 only when there really are only that many states;
- a direction: higher means more of what the name says. Never let 1 mean "most mature" on one metric and "least mature" on another;
- anchors: one concrete example for each value;
- tie rules between adjacent values and between metrics that overlap (for example: "too expensive" is cost, "no buyer with budget" is market);
- the evidence a high value needs. Default: 3 or more on a 1 to 5 scale needs at least one source that shows it;
- an `unknown` value that is not the lowest value. "No evidence found" and "none" are different answers.

### 4.3 Score

- Score comparatively across the whole collection, not one item at a time. A scan where everything is High scored nothing.
- Spread check after scoring: no metric has more than 50% of items on one value, and the first metric uses at least 4 distinct values. If the check fails, the scale or the anchors are wrong. Fix the definition and rescore every item.
- Every value is an integer inside the scale.
- Missing is missing. Store null and do not publish the item until it has a value. Many visualization tools draw a missing value as the lowest value without a warning.
- Never rescale on import. Store the value as scored, with a label for every value.
- Keep the value, the confidence and the rationale in separate fields. Confidence sits beside the score, never inside it.

### 4.4 Check the scores

For scores someone will act on:
1. Two scorer agents work blind: same model, same instructions, same search budget, separate output folders. Neither sees the other's work.
2. Gate: Cohen's kappa of 0.6 or more on categorical values, quadratic weighted kappa of 0.6 or more on each ordinal metric. A metric that fails does not ship. Revise its definition and rerun.
3. An adjudicator settles every disagreement of 2 or more steps from the evidence, not by averaging.
4. An auditor rechecks a fixed-seed sample of at least 30 agreed values. Above 15% errors, nothing ships.
5. Record the method version, a run id and the run date. Keep the raw scores, the agreement figures and the audit.

For descriptive scores in a public catalog, one scorer is acceptable. Run the spread check and have a second agent rescore a 10% sample. Report the agreement.

Agreement shows that people or agents apply the definition the same way. It does not show that a score is right. Say so in the method text.

## 5. Entry texts

| Field | Target | Why |
|---|---|---|
| title | 1 to 4 words, under 30 characters | Radars draw titles in full; long titles crowd them. Use a name, not a sentence. |
| summary | 60 to 100 characters, a fragment, no full stop | Fits a card and a tooltip. Say what it is. Do not start with "A technology that". |
| description | 150 to 250 words, 2 or 3 paragraphs | What it is and how it works; why it matters in this domain; where adoption stands and what limits it. |

Rules:
- Ground every claim in a source you opened or in the collection's own data. Other items give vocabulary, not facts.
- Never invent company names, numbers, dates, amounts, papers or patents. If you cannot check a claim, leave it out. Do not hide it behind "research suggests".
- Name actors and places. If the text still reads the same with the title removed, it says nothing.
- No hype words: cutting-edge, game-changing, revolutionary, transformative potential, rapidly evolving landscape.
- The text agrees with the scores. An item at readiness 3 is not "widely deployed".
- Review a sample by reading. Do not approve generated text in bulk; generated descriptions overshoot length and repeat each other.

## 6. Intro and explainer texts

The intro is the front door: what the collection is, how to read it, what it does not claim.
- Name exactly the metrics the collection has, in position order. Count them. An intro that says "four dimensions" and lists three loses the reader at once.
- Each metric explainer says how to read the visual ("distance from the center shows…", "bubble size shows…"), then what the scale means from low to high.
- State the boundary, the date of the data, the method in one paragraph, and the limits.
- If you copied the intro from another collection, search the text for that collection's name, industry and region before you publish.
- Cut any sentence that would fit every collection.
- Keep one copy of each text, in the place the tool reads it from.

## 7. Sources

- Every item has at least one source. Every high score has a source that shows it.
- Use only URLs you opened or that a search returned in this run. A citation from model memory is not a source; a large share of them do not resolve.
- For each source: url, title, publisher, publication date, retrieval date, type (article, paper, patent, report, standard, dataset, news), and one sentence on what it shows for this item.
- Prefer primary sources: dataset or API, then the organization's own page, then press release, then news.
- Check every URL before you publish: it opens, it is not a paywall stub, it says what you claim.
- A signal is an external, observable change tied to a named actor or place. A use case or an "X for Y" idea is not a signal.

## 8. Images

- One image per item, or none for all. A radar with images for half the items looks broken.
- No text, logos or interface screenshots in images. No placeholders stored as images.
- Abstract items (ethics, governance) need an image too. They are the ones most often missing.
- For generated images, store the model and the prompt with the file.

## 9. Format

Data at rest is plain JSON, or JSON Lines for evidence and run logs, checked by
one schema. Never define the same shape in two places. The shape and the
checks are in `references/format.md`.

- Every id is a string, kebab-case, stable, never reused. Numeric ids break many tools.
- Titles produce unique slugs.
- Scope-specific items carry the scope in the id, for example `usa__small-modular-reactors`.
- Set each metric's domain explicitly. A domain derived from the data moves when the data moves.
- Corrections append; do not overwrite in place. If a tool overwrites scores, keep a snapshot before each rerun.

## 10. Gate

Do not publish or hand over until every line is true:
- [ ] Boundary paragraph written: item type, scope, date.
- [ ] 30 to 190 items; each category 10% to 40%; readiness distribution checked.
- [ ] 4 to 8 categories, each with id, label, description, color, position; no "uncategorized".
- [ ] Every tag type assigned in full; every tag value used at least twice.
- [ ] Every metric has a written scale, direction, anchors and tie rules.
- [ ] No null, out-of-scale or rescaled values on published items.
- [ ] Spread check passed on every metric.
- [ ] Agreement check run where step 4.4 requires it, with the figures recorded.
- [ ] Every item has a source; every high score has evidence; every URL checked.
- [ ] Titles, summaries and descriptions inside the targets.
- [ ] Intro names exactly the metrics present, in order, with no text left from another collection.
- [ ] Images complete, or none.
- [ ] Ids unique strings; slugs unique; references resolve; schema check passes.

Report to the person who asked: item count, count per category, distribution
per metric, agreement figures, and the gaps left open.
