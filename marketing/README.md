# Alfietats marketing team

A setup for Claude Code that drafts, schedules and measures Alfietats' posts, and never posts, sends or spends anything without Alfie's OK.

## How to use it
Open this `marketing` folder in Claude Code (on the web or in the Claude app), then ask for things like:
- "Plan next week's posts" (the `weekly-plan` skill)
- "Go through my comments and DMs" (the `reply-drafts` skill)
- "How did last week's posts do?" (the `analyst` agent)
- "Schedule the posts I approved" (the `scheduler` agent)

## What's where
- `CLAUDE.md`: the rules the team always follows.
- `brain/`: who Alfietats is (`brand.md`), how Alfie writes (`tone.md`), what can be claimed (`proof.md`), and the only prices, offers and links it may use (`numbers.md`).
- `data/`: the log of ideas, posts, leads and results.
- `.claude/agents/`: the four team members.
- `.claude/skills/`: the two step-by-step jobs.

## Keep it right
- When a price, offer or link changes on the site, change `brain/numbers.md` too.
- To allow paid ads, set a weekly spend cap in `brain/numbers.md`. It's £0 until then.
- Add new real reviews or results to `brain/proof.md`, with where they came from.
- Scheduling needs the Metricool connector in Claude. Add it with `claude mcp add` if you run Claude Code yourself.
