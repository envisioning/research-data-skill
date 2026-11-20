# Format

One JSON document per dataset. Top-level keys are fixed; the keys inside
`fields` and `tags` are yours. Keep this document as the source and convert it
to the shape your output reads when you load it. Do not edit the converted
copy.

```json
{
  "dataset": {
    "id": "construction-2026",
    "title": "Construction technologies",
    "question": "Which technologies will change how mid-size builders work by 2030?",
    "unit": "technology",
    "scope": { "domain": "construction", "region": "europe" },
    "date": "2026-11-20",
    "output": "radar",
    "intro": "markdown",
    "method": "markdown",
    "limits": "markdown",
    "run": { "method_version": "scores-v1", "run_id": "construction-r1" }
  },
  "categories": [
    { "id": "hardware", "label": "Hardware", "description": "…", "position": 1 }
  ],
  "tags": {
    "evidence": {
      "label": "Evidence type",
      "question": "What kind of evidence supports the item?",
      "values": [{ "id": "deployment", "label": "Deployment", "description": "…" }]
    }
  },
  "fields": {
    "trl": {
      "label": "Readiness",
      "kind": "judged",
      "summary": "…",
      "domain": [1, 9],
      "scale": [{ "value": 1, "label": "Speculative", "description": "…", "anchor": "…" }],
      "tie_rules": ["…"]
    },
    "rd_spend": {
      "label": "R&D spend",
      "kind": "measured",
      "summary": "…",
      "unit": "% of revenue",
      "source": "…",
      "source_note": "Why this source measures what the name says, and what it misses. Written before looking at values.",
      "recency_limit_years": 5,
      "normalization": { "method": "min-max 0-100", "reference_frame": "EU-27, 2024", "outliers": "Tukey k=3" }
    }
  },
  "items": [
    {
      "id": "modular-timber-frames",
      "title": "Modular Timber Frames",
      "summary": "Factory-built timber wall and floor units assembled on site",
      "description": "markdown, 150 to 250 words",
      "category": "hardware",
      "tags": { "evidence": ["deployment"] },
      "values": {
        "trl": { "value": 7, "confidence": "medium", "rationale": "≤ 400 characters", "scored_at": "2026-11-20" },
        "rd_spend": {
          "raw": 2.4,
          "normalized": 61,
          "clipped": false,
          "source_date": "2025-12-31",
          "retrieved": "2026-11-20",
          "confidence": "high"
        }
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
      ]
    }
  ],
  "rejected": [{ "title": "…", "reason": "…" }],
  "gaps": [{ "description": "…" }]
}
```

Rules for the shape:
- Ids are strings, kebab-case, stable. Never reuse an id for a different item.
- Every field has `kind`: `measured` or `judged`.
- A judged field lists every value of its scale. A value not in the list is an error.
- A measured value keeps `raw` beside any `normalized` value.
- A missing value is `null`, never 0 and never the lowest value.
- `confidence` is `high`, `medium`, `low` or `unknown`.
- Text fields hold Markdown.
- Labels may be an object of locales, for example `{ "en": "Hardware", "pt": "Hardware" }`. The first locale is the default.
- Output-specific keys (a category color, an image, a field's position on a radar) sit beside the general keys. See the output's profile.

Integrity checks before you publish (most tools check none of these):
- every `category`, tag value and judged value exists in its list;
- tag values are arrays, never strings;
- no empty string standing in for null;
- no duplicate ids, and no two titles that produce the same slug;
- the item count before and after every bulk edit is the same.

Raw scores from each scorer, agreement figures, the audit and the revision
log go in separate JSON Lines files next to the dataset, one record per line,
each with `run_id`.
