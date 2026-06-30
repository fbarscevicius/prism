---
description: Retrieval-grounded multi-perspective research (prism). Rich intake and a sign-off gate on the research plan, then breadth-first source collection, opus digestion into a cited wiki, a briefing or full article, and an adversarial verification pass.
argument-hint: <topic> [--quick|--standard|--deep] [--article]
allowed-tools: WebSearch, WebFetch, Read, Write, Edit, Bash, Agent, AskUserQuestion
---

Run the `prism` skill on: **$ARGUMENTS**

The skill owns the full pipeline; follow it as written. It plans first and gets
your approval before spending any search budget:

1. Interactive intake (do not begin searching from the one-line topic).
2. Discover the research perspectives.
3. **Present the brief and perspectives for sign-off and iterate with the user as a
   work pair.** Do not launch collection until the user approves the plan.
4. Then collect → digest → wiki → contradiction map → outline → write → verify.

Argument flags: `--quick` (3 perspectives), `--standard` (default, 5 perspectives),
`--deep` (discovered perspectives, full article, refuter pass over load-bearing
claims), `--article` (force a full article in any mode). An explicit mode flag skips
the intake's depth question. If `$ARGUMENTS` is empty, go straight to intake.

End with a tight chat summary and pointers to the files; do not paste the full
artifacts.
