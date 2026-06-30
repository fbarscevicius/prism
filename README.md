# prism

**Retrieval-grounded, multi-perspective research for Claude Code.** Ask one
question; prism refracts it into the expert angles that matter for that topic,
grounds each in real sources it fetches and reads, and recombines them into one
cited answer it has adversarially fact-checked.

Inspired by [Stanford OVAL's STORM](https://github.com/stanford-oval/storm) (Shao
et al., NAACL 2024). MIT licensed.

---

## What it does

Asking a model to "research a topic" gives you fluent prose. You rarely know which
claims trace to a real source, which angles it quietly skipped, or whether the
citations say what the text implies. prism closes those gaps with a pipeline built
around three commitments:

- **Every load-bearing claim traces to a source that was actually fetched.** The
  collectors save each source to disk before anything is written. A claim with no
  captured source behind it does not make it into the output.
- **Perspectives are discovered per topic.** An orienting search shows prism how
  the topic is really framed, and it derives the expert angles from that. Ask about
  nuclear energy and a database migration and you get different casts of experts,
  each chosen for the topic at hand.
- **Claims are verified by trying to break them.** A final stage hands load-bearing
  claims to adversarial agents that re-fetch the cited source, confirm it says what
  was claimed, and search for contradicting evidence. The model does not grade its
  own homework.

The result is a briefing or full article where every `[n]` traces back to its
source, you can see where the sources disagree, and you get an honest account of
what is solid and what is thin.

## How it works

prism plans first and spends no search budget until you approve the plan.

```
Intake        You frame the decision and point prism at any docs, repos, or URLs.
Perspectives  An orienting search derives the expert angles for THIS topic.
Sign-off      prism shows you the brief and perspectives and waits for approval.   ← gate
Collect       One researcher per perspective, in parallel, dumps real sources to disk.
Digest        Each source set becomes a structured, cited wiki page.
Map           Contradictions, consensus, and blind spots across perspectives.
Write         A briefing or full article, every non-obvious claim cited [n].
Verify        Adversarial agents re-fetch sources and try to refute each claim.
```

The wiki built during digestion is the source of truth the deliverable is written
from, so the writing stage reasons over captured evidence rather than the open web.

## Installation

This repo is both the plugin and its own marketplace. Install it in Claude Code:

```
/plugin marketplace add fbarscevicius/prism
/plugin install prism@prism
```

The first command registers the marketplace; the second installs the plugin, which
adds the `prism` skill, the `/prism` command, and three namespaced agents
(`prism:researcher`, `prism:digester`, `prism:refuter`). Verify with `/plugin list`.

Local install, without GitHub:

```
/plugin marketplace add /absolute/path/to/prism
/plugin install prism@prism
```

Update later with `/plugin marketplace update prism` and re-run the install. Remove
with `/plugin uninstall prism@prism`.

## Usage

Run the command:

```
/prism <topic> [--quick | --standard | --deep] [--article]
```

Or just ask in natural language ("research X properly, multiple perspectives, with
sources") and the skill triggers on its own. Either way prism runs a short intake
interview first, so come ready to say what decision the research feeds and what is
out of bounds.

Depth modes, all retrieval-grounded:

| Mode | Perspectives | Searches per perspective | Verification | Output |
|---|---|---|---|---|
| `--quick` | 3 | ~5-7 | spot-check | briefing |
| `--standard` (default) | 5 | ~8-12 | refute contested claims | briefing + contradiction map |
| `--deep` | 5-7 (discovered) | ~15+ | refute every load-bearing claim | full cited article |

Add `--article` to force a full article in any mode. An explicit mode flag skips the
intake's depth question.

## Feeding it your own context

prism does its best work when it knows your specific situation. During intake you
can point it at material it should read before it discovers perspectives:

- **Local documentation and files.** A `./docs/architecture.md`, an RFC, a spec, a
  meeting note, a CSV of results.
- **A codebase or repo path,** so the angles reflect the stack you run.
- **URLs.** An internal wiki page, a vendor doc, a paper you already trust.
- **Source preferences:** outlets or authors to favor, and ones to distrust.

prism reads what you supply, then shapes the research plan around it. Pointing it at
your migration guide and the repo means the perspectives reason about *your*
services and constraints; the public web fills in the rest. Mention the paths in
your opening message or when intake asks for existing context:

```
/prism should we move our ingestion pipeline from Kafka to Redpanda?
  Read ./docs/streaming-architecture.md and the ./ingestion service first.
```

Intake folds those documents into the brief, and the perspectives that follow argue
about your design, not a generic Kafka-versus-Redpanda blog post.

## Use cases

- **Technical decisions.** "Postgres or a dedicated vector DB for our RAG stack?"
  Point prism at your schema and load assumptions; get angles for cost, operational
  burden, recall quality, and lock-in, each cited.
- **Competitive and market landscapes.** Map how a space is framed by vendors,
  analysts, practitioners, and critics, with the contradiction map showing exactly
  where the marketing and the field reports diverge.
- **Literature and evidence synthesis.** Pull the state of a research question
  across primary sources, with confidence ratings and a refuter pass that catches
  single-study claims dressed up as consensus.
- **Due diligence and risk reviews.** Surface the skeptic's case alongside the
  bull case, sourced, so the blind-spots section names what no one is talking about.

## A run, start to finish

```
You:    /prism --deep is semaglutide effective and safe for long-term weight
        management in adults without diabetes?

prism:  [intake] A few questions: what decision does this feed, who is the
        audience, any sources you trust or want excluded, recency window?
You:    Briefing for a non-specialist clinician. Last 3 years. Favor RCTs and
        regulator pages over news.

prism:  [sign-off] Here is the plan before I spend any search budget:
          Question: long-term efficacy and safety of semaglutide for weight
            management in non-diabetic adults.
          Perspectives: trial efficacy · cardiovascular outcomes · adverse
            events and discontinuation · regulatory and label · cost and access
            · weight-regain-after-stopping
          Mode: deep → full cited article. Good to go, or adjust?
You:    Add a perspective on muscle-mass loss. Then go.

prism:  [collect] 7 researchers running in parallel, dumping sources to disk...
        [digest]  7 wiki pages built, claims rated by confidence...
        [map]     strongest contradiction: trial adherence vs real-world
                  discontinuation rates...
        [write]   article.md drafted, every claim cited...
        [verify]  18 load-bearing claims sent to refuters; 2 softened, 1
                  re-cited, 1 dropped as unverifiable...

        Done. Headline finding, sharpest contradiction, and the open question
        are below; full output is in ./prism-output/semaglutide-weight/.
```

## What you get

Artifacts are written to `./prism-output/<topic-slug>/`:

```
brief.md                 the approved research brief from intake
perspectives.md          the approved angles
sources/<persp>/         raw source dumps from the collectors (+ _index.md)
wiki/<persp>.md          digested, cited knowledge per perspective
wiki/index.md            map of the wiki + citation registry [n] → url
contradiction-map.md     conflicts, consensus, blind spots
outline.md               hierarchical outline
briefing.md              the briefing (all modes)
article.md               full cited article (deep mode)
verification.md          refuter verdicts and what changed
```

Every `[n]` in the deliverable resolves to a url in the registry, and the deliverable
ends with a Confidence and limits section: what is solid, what rests on weak or
single sources, and which angle is overrepresented.

## Inside the repo

```
.claude-plugin/plugin.json      plugin manifest
.claude-plugin/marketplace.json marketplace catalog
skills/prism/SKILL.md           the orchestration pipeline
agents/researcher.md            breadth-first source collector
agents/digester.md              sense-maker, builds the wiki
agents/refuter.md               adversarial claim verifier
commands/prism.md               the /prism command
```

prism tiers its models for cost and quality: source collection is breadth-first
recall run in parallel on the faster tier, while every reasoning step (digest, write,
verify) runs on the stronger tier. The agents pin their own tier, so they track
Claude Code's current model aliases without per-version edits.

## Credit

prism adapts core ideas from Stanford OVAL's STORM (perspective discovery,
perspective-guided question asking, retrieval grounding, citation tracking) onto
Claude Code, and adds an adversarial verification stage.

- **STORM**, Shao et al., "Assisting in Writing Wikipedia-like Articles From
  Scratch with Large Language Models," NAACL 2024.
  [Paper](https://arxiv.org/abs/2402.14207) · [Code](https://github.com/stanford-oval/storm)
- **Co-STORM**, Jiang et al., "Into the Unknown Unknowns: Engaged Human Learning
  through Participation in Language Model Agent Conversations," EMNLP 2024.
  [Paper](https://arxiv.org/abs/2408.15232)

## License

MIT.
