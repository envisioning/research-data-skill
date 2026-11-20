# Envisioning research data skill

This skill teaches your AI agent how Envisioning builds research data for a radar: data that draws a clear picture and holds up when someone checks it.

It covers the whole job, in the order we do it:

- scope the collection and keep it balanced across categories and maturity
- design categories and tags that people can filter by
- write each metric before scoring anything: scale, labels, direction, anchors, tie rules
- score the whole collection at once, check the spread, and for scores someone will act on, have two agents score blind and measure their agreement
- write titles, summaries, descriptions and the intro to the lengths a radar can show
- cite the sources the agent opened, and record what each one shows
- store it all as plain JSON, with a checklist the data must pass before anyone publishes it

The rules come from about 60 of our own research collections and from Hindsight, our record of published forecasts graded against what happened. Most of them exist because we got that part wrong once.

The skill is free and public. It pairs with our [foresight skill](https://github.com/envisioning/foresight-skill), which runs the scan this data comes from.

## What is in the repository

- `skills/research-data/SKILL.md`: the rules as steps an agent follows, ending with a publish checklist.
- `skills/research-data/references/scales.md`: our default readiness, impact and investment scales, with a label and a description for every value.
- `skills/research-data/references/format.md`: the JSON shape and the checks to run before publishing.
- `.claude-plugin/`: the Claude Code plugin and marketplace manifests.

## Install

### Claude Code

In a Claude Code session, run:

```
/plugin marketplace add envisioning/research-data-skill
/plugin install envisioning-research-data@envisioning-research-data
```

Ask Claude to build a technology database, score items for a radar, write the intro to a research collection, or check whether a dataset is ready to publish, and it uses the skill. Call it directly with `/envisioning-research-data:research-data`.

### Claude.ai and the Claude desktop app

1. Download this repository and zip the `skills/research-data` folder.
2. In Claude, open Settings, then Capabilities, and upload the zip under Skills.

### Other agents

The skill follows the Agent Skills format, so it works in any agent that supports that format. Copy `skills/research-data` to wherever your agent loads skills from.

## License

The skill text is CC BY 4.0. The configuration is MIT. See `NOTICE.md` and `LICENSE`.

Made by Envisioning, https://www.envisioning.com
