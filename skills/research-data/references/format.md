# Format

One JSON document per collection. Top-level keys are fixed; the keys inside
`metrics` and `tags` are yours. Keep this document as the source and convert
it to the shape your visualization tool reads when you load it. Do not edit
the converted copy.

```json
{
  "collection": {
    "id": "construction-2026",
    "title": "Construction technologies",
    "question": "Which technologies will change how mid-size builders work by 2030?",
    "scope": { "domain": "construction", "region": "europe" },
    "date": "2026-11-20",
    "intro": "markdown",
    "about": "markdown",
    "method": { "version": "scores-v1", "run_id": "construction-r1" }
  },
  "categories": [
    { "id": "hardware", "label": "Hardware", "description": "…", "color": "#4f7cff", "position": 1 }
  ],
  "tags": {
    "evidence": {
      "label": "Evidence type",
      "question": "What kind of evidence supports the item?",
      "values": [{ "id": "deployment", "label": "Deployment", "description": "…" }]
    }
  },
  "metrics": {
    "trl":        { "label": "Readiness",              "position": 1, "domain": [1, 9], "summary": "…", "values": [{ "value": 1, "label": "Speculative", "description": "…" }] },
    "impact":     { "label": "Impact on construction", "position": 2, "domain": [1, 5], "summary": "…", "values": [] },
    "investment": { "label": "Investment",             "position": 3, "domain": [1, 5], "summary": "…", "values": [] }
  },
  "items": [
    {
      "id": "modular-timber-frames",
      "title": "Modular Timber Frames",
      "summary": "Factory-built timber wall and floor units assembled on site",
      "description": "markdown, 150 to 250 words",
      "category": "hardware",
      "tags": { "evidence": ["deployment"] },
      "scores": {
        "trl":        { "value": 7, "confidence": "medium", "rationale": "≤ 400 characters" },
        "impact":     { "value": 4, "confidence": "high",   "rationale": "…" },
        "investment": { "value": 3, "confidence": "low",    "rationale": "…" }
      },
      "sources": [
        {
          "url": "https://…",
          "title": "…",
          "publisher": "…",
          "published": "2026-03-01",
          "retrieved": "2026-11-20",
          "type": "report",
          "shows": "One sentence on what this source shows for this item."
        }
      ],
      "image": { "url": "https://…", "model": "…", "prompt": "…" }
    }
  ],
  "rejected": [{ "title": "…", "reason": "…" }],
  "gaps": [{ "description": "…" }]
}
```

Rules for the shape:
- Ids are strings, kebab-case, stable. Never reuse an id for a different item.
- `metrics.*.position` sets the visual: 1 distance, 2 bubble, 3 bar.
- `metrics.*.values` lists every value on the scale, with a label. A score whose value is not in the list is an error.
- A missing score is `null`, never 0 and never the lowest value.
- `confidence` is `high`, `medium` or `low`, or `unknown`.
- Text fields hold Markdown. Keep links out of `intro`; some renderers show only headings, lists and bold there.
- Labels may be an object of locales, for example `{ "en": "Hardware", "pt": "Hardware" }`. The first locale is the default.

Integrity checks before you publish (most visualization tools check none of these):
- every `category`, tag value and score value exists in its list;
- tag values are arrays, never strings;
- no empty string standing in for null;
- no duplicate ids, and no two titles that produce the same slug;
- every metric has `domain` set;
- the item count before and after every bulk edit is the same.

Run logs, raw scores from each scorer, agreement figures and the audit go in
separate JSON Lines files next to the collection, one record per line, each
with `run_id`.
