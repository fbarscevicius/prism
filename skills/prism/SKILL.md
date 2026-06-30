---
name: prism
description: Retrieval-grounded multi-perspective research on a topic. Use when the user wants a deep, well-rounded, cited research briefing or article that covers a topic from multiple angles, maps where sources disagree, and grounds every claim in real web sources. Triggers include "research X properly", "prism this topic", "deep cited research on X", "multi-perspective briefing on X". Not for quick factual lookups (just answer those) or fiction/opinion writing.
---

# prism: retrieval-grounded multi-perspective research

prism convenes many topic-specific expert perspectives, grounds each in real web
sources, and converges on a verified, cited answer. The non-negotiable principle:
**every load-bearing claim in the output traces to a real source that was actually
fetched.** Multi-perspective questioning widens coverage and exposes
contradictions; retrieval is what makes it trustworthy. A persona role-play with no
sources is not research, it is confident guessing.

## The pipeline

```
0. Intake        (you, interactive)      → draft brief
1. Perspectives  (you)                    → draft perspectives
2. Sign-off      (you + the user)         → APPROVED plan        ← gate; do not pass without approval
3. Collect       (prism:researcher, parallel, breadth-first) → sources/ dumps
4. Digest        (prism:digester, per perspective)           → wiki/ pages
5. Assemble      (you)                    → wiki index + citation registry
6. Map           (you)                    → contradiction map
7. Outline       (you)
8. Write         (you, reads wiki)        → briefing / article
9. Verify        (prism:refuter)          → verification + folded-in fixes
```

Stages 0-2 are planning and cost no search budget. Collection (stage 3) is the
first expensive step and only starts after the user signs off on the plan.

Model tiering: collection is breadth-first recall (sonnet) run in parallel; every
reasoning step (digest, write, verify) uses opus. The worker agents fix their own
model in frontmatter, so do not pass a `model` override when spawning them. The
wiki built in stage 4 is the source of truth stages 6-9 read from.

Spawning workers: this plugin ships three subagents. Delegate to them by their
description-driven role; their installed type is plugin-namespaced, so pass the
subagent type as `prism:researcher`, `prism:digester`, `prism:refuter`. If a host
exposes them only by bare name, the description still identifies them.

## When to run vs not

Run the pipeline when the user wants genuine breadth and reliability on a
non-trivial topic. Do NOT spin up the full machine for a one-line factual question
or a topic the user just wants a quick take on. When unsure of scope, the intake
(stage 0) resolves it.

## Depth modes

All modes are retrieval-grounded with the collect→digest→write→verify spine; they
differ in scale.

| Mode | Perspectives | Collector budget | Verify | Output |
|---|---|---|---|---|
| `quick` | 3 | ~5-7 searches each | spot-check | briefing |
| `standard` (default) | 5 | ~8-12 each | refute contested claims | briefing + contradiction map |
| `deep` | 5-7 (discovered) | ~15+ each | refute load-bearing claims | full cited article |

Precedence: an explicit `--quick/--standard/--deep` flag sets the mode and the
intake skips that question. With no flag, intake proposes a default and the user
may override.

---

## Stage 0 — Intake (interactive)

Do not start searching from a one-line topic. Interview the user first with
`AskUserQuestion` and chat. A rich question produces rich research; this stage is
not optional. Establish:

- **Intent and decision.** What will this research decide or build? Audience and
  the user's role (drives the actionable insight).
- **Refined research question.** Rewrite the topic into a precise, answerable
  question.
- **Scope and out-of-bounds.** What is in scope and what to exclude.
- **Existing context.** Internal docs, repos, files, URLs, prior work, preferred or
  distrusted sources. Read what the user points to before discovering perspectives.
- **Constraints.** Recency window, geography, source-type preferences, framing.
- **Depth mode and deliverable.** quick/standard/deep; briefing vs full article;
  where to write artifacts (default `./prism-output/<topic-slug>/`).

Create the run directory and its `sources/` and `wiki/` subfolders, and write the
**draft** `brief.md` from the answers above.

## Stage 1 — Discover perspectives (do not hardcode personas)

Run 1-2 orienting searches and read any context the user supplied, to see how the
topic is actually framed and argued. From that, derive `N` topic-specific
perspectives (per the mode): each a short spec with a name, the lens, and the
questions it asks. Discover them; do not reuse a fixed cast. A generic five-persona
set (practitioner, academic, skeptic, economist, historian) is a fallback only for
a topic too thin to yield distinct angles. Write the **draft** `perspectives.md`.

## Stage 2 — Plan sign-off (gate; do not skip)

Planning is done; nothing has been searched yet. Now get the user's approval before
spending any budget. This is a collaborative step: you are the user's work pair, not
a form to rubber-stamp.

1. Present a **concise** plan in chat (not the full files): the refined research
   question, scope and out-of-bounds, depth mode and deliverable, and the list of
   perspectives with a one-line lens each. Keep it skimmable.
2. Invite refinement and engage substantively. Suggest perspectives the user may be
   missing, flag an angle that looks redundant or out of scope, and offer a sharper
   framing of the question. The user can add, drop, merge, or rename perspectives,
   re-scope, change mode, or point you to more context.
3. Iterate. When the user requests changes, update `brief.md` and `perspectives.md`
   and re-present the changed parts. Loop until they approve.
4. **Do not launch collectors until the user explicitly signs off** (for example
   "looks good", "go", "approved"). The user may approve immediately ("just go") to
   skip iteration; that is the only way past this gate.

Treat the approved `brief.md` and `perspectives.md` as locked inputs for the rest of
the run.

## Stage 3 — Collect (breadth-first, parallel)

For each approved perspective, delegate to the `prism:researcher` collector
subagent. **Launch them all in one message so they run in parallel.** Give each:
- the refined question plus scope and out-of-bounds from `brief.md`,
- its perspective spec,
- its output folder `sources/<perspective-slug>/`,
- the collector search budget for the mode,
- the current date (YYYY-MM).

Collectors cast a wide net, filter for relevance, retry broken sources, and dump
every relevant source as a file with an `_index.md`. They return a manifest only.
The goal is broad, relevant, captured material on disk.

## Stage 4 — Digest into the wiki

Default: as each collector returns, immediately delegate that perspective to a
`prism:digester` subagent (pipeline collection and digestion). If collectors finish
close together, you may instead wait and launch all digesters in one parallel
batch. Give each digester the perspective, the brief, the current date (YYYY-MM),
its `sources/<perspective-slug>/` folder, and its output path
`wiki/<perspective-slug>.md`.

Each digester reads the raw dumps and writes one structured, cited wiki page (key
claims with evidence/source/confidence, internal tensions, strong-vs-thin, the
distinctive contribution, gaps, and claims flagged for the refuter). The wiki is
now the knowledge base.

## Stage 5 — Assemble the wiki index and citation registry

Read the wiki pages. Write `wiki/index.md` (a map of perspectives and their
headline contributions) and build the global citation registry: assign each unique
source url an id `[n]`, deduplicating across perspectives. From here on, all
artifacts cite by `[n]`.

## Stage 6 — Map contradictions, agreement, blind spots

From the wiki, write `contradiction-map.md`: cross-perspective conflicts (both
claims with `[n]` and which source is more credible and why), consensus
(high-confidence agreement), blind spots (what no perspective covered, most
consequential first), and the one question that would resolve the biggest conflict.
Do not invent conflicts for symmetry.

## Stage 7 — Outline

From the wiki and contradiction map, write `outline.md`: a hierarchical outline
ordered by logical dependency, each node naming the `[n]` sources that feed it.

## Stage 8 — Write the deliverable (reads the wiki)

Write the deliverable from the wiki, section by section against the outline.

- **Inline citations**: every non-obvious claim ends with its `[n]`. No citation
  means common knowledge or it does not belong.
- **Briefing** (`briefing.md`): nuanced one-paragraph summary for the user's role;
  key findings ranked by reliability (tag supporting and challenging `[n]`); the
  strongest contradiction and how to weigh it; a specific actionable insight for
  the user's role and decision; the frontier/open question.
- **Full article** (`article.md`, deep mode): long structured piece with a lead
  section, body from the outline, and a Sources list resolving every `[n]`.
- Follow the user's writing preferences. Default: no em dashes, no contrast framing
  ("not X but Y"), no filler. State claims directly.

## Stage 9 — Verify (adversarial)

Replace self-grading with real adversarial checking.

1. List every load-bearing claim in the deliverable.
2. Delegate contested, surprising, or single-sourced claims (in deep mode, every
   load-bearing claim) to `prism:refuter` subagents. Each re-fetches the cited
   source, confirms it really supports the claim, and hunts for contradicting
   evidence. To keep your context bounded, **batch ~5 related claims per refuter**
   and cap concurrency (about 8 refuters at a time, in waves) rather than one
   subagent per claim. Treat "could not re-verify" as a failure, not a pass.
3. Fold verdicts back into the deliverable: soften, requalify, re-cite, or drop
   claims the sources do not support; fix wrong citations.
4. Write `verification.md` and append a short **Confidence and limits** section to
   the deliverable: what is solid, what rests on weak or single sources, which
   perspective may be overrepresented, what a missing angle would add. No letter
   grade.

---

## Output artifacts

```
brief.md                 the approved research brief from intake
perspectives.md          approved angles
sources/<persp>/         raw source dumps from collectors (+ _index.md)
wiki/<persp>.md          digested, sense-made, cited knowledge per perspective
wiki/index.md            map of the wiki + citation registry [n] → url
contradiction-map.md     conflicts / consensus / blind spots
outline.md               hierarchical outline
briefing.md              the briefing (all modes)
article.md               full cited article (deep mode only)
verification.md          refuter verdicts and what changed
```

End with a tight chat summary: the headline finding, the sharpest contradiction,
the actionable insight, the biggest open question. Point to the files; do not paste
everything.

prism adapts ideas from Stanford OVAL's STORM (perspective discovery, retrieval
grounding, citation tracking) and adds an adversarial verification stage. See the
repo README for credits.
