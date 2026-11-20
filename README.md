# Envisioning research data skill

This skill teaches your AI agent how Envisioning builds a research dataset: a set of items, each with a text and values that a reader has to trust. It works for a database of technologies, a list of policies, a country index, a set of graded forecasts, or anything else you score and publish.

It covers the job in the order we do it:

- scope the dataset and count its balance before you call it done
- design categories and tags that people can filter by
- split every value into one of two kinds and treat each kind by its own rules. A measured value comes from source data: keep the raw figure, never impute a gap, normalize against a fixed reference. A judged value comes from a rubric: write the scale first, score the whole set at once, and for values someone will act on, have two agents score blind and measure their agreement
- write titles, summaries, descriptions and the method text
- cite the sources the agent opened, and record what each one shows
- store it all as plain JSON, with a checklist the data must pass before anyone publishes it

The rules come from about 60 of our research hubs, the [National Capability Benchmark](https://ncb.envisioning.com), and [Hindsight](https://www.envisioning.com/hindsight), our record of published forecasts graded against what happened. Most of them are there because we once got that part wrong.

When the output is a radar, the skill adds a profile with the limits a radar needs: item count, number of slices, which value goes on which axis, title length.

The skill is free and sends us nothing. It pairs with our [foresight skill](https://github.com/envisioning/foresight-skill), which runs the scan that a radar dataset often starts from.

## What is in the repository

- `skills/research-data/SKILL.md`: the rules as steps an agent follows, ending with a checklist before publishing.
- `skills/research-data/references/format.md`: the JSON shape and the checks to run before publishing.
- `skills/research-data/references/scales.md`: our readiness, impact and investment scales, with a label and a description for every value.
- `skills/research-data/references/radar.md`: the extra rules for a radar.
- `.claude-plugin/`: the Claude Code plugin and marketplace manifests.

## Install

### Claude Code

In a Claude Code session, run:

```
/plugin marketplace add envisioning/research-data-skill
/plugin install envisioning-research-data@envisioning-research-data
```

Ask Claude to build a dataset, score items on a rubric, build an index from indicators, write the method text for a dataset, or check whether a dataset is ready to publish, and it uses the skill. Call it directly with `/envisioning-research-data:research-data`.

### Claude.ai and the Claude desktop app

1. Download this repository and zip the `skills/research-data` folder.
2. In Claude, open Settings, then Capabilities, and upload the zip under Skills.

### Other agents

The skill follows the Agent Skills format, so it works in any agent that supports that format. Copy `skills/research-data` to wherever your agent loads skills from.

## License

The skill text is CC BY 4.0. The configuration is MIT. See `NOTICE.md` and `LICENSE`.

Made by Envisioning, https://www.envisioning.com
