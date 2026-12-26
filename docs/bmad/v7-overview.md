# v7: BMAD in One Page

The v7 twin of [overview.md](overview.md), which stays as the v6.12 version. This page describes 7.2.1, updated for 7.3.0 where building changed.

!!! tip "TL;DR"
    BMAD still adds named skills to an AI coding tool, some for thinking and some for building, usable together or alone. v7 rebuilds the parts around that. One guide agent, `bmad`, is the front door: ask it what to run next. Sofia, a new Product Owner agent, turns any input into **tickets**, and each ticket is the spec at its level. Documents such as PRDs and architecture come from one shared coaching engine instead of separate skills. Every build stops at `built`, and only a person marks work done. Small work goes straight to Amelia (`bmad-agent-dev`; `bmad-build` before 7.3). This project's lab has run only one small epic on v7. [V, P56, P59; detail on the linked pages]

## What it is

BMAD "adds a set of named commands, called skills, to AI coding tools such as Claude Code, Codex, and Cursor". Thinking skills help you explore, research and challenge an idea. Building skills plan, write, review and commit code. [V, P59 `docs/index.md`] That description is unchanged from v6.

The central bet is the same too: write the intent down briefly and precisely, then check the AI's work with reviewers that don't share the author's assumptions. [I, as in [overview.md](overview.md)] v7 adds a second bet. Specs and tickets kept in separate files drift apart, so in v7 "the initiative, epic, or story ticket is the single source of truth at its level". [V, P59 `why-bmad-works-this-way.md`]

## The loop

Same four parts as v6: **Clarify, Plan, Build and verify, Learn and adjust**. They're now called activities that "describe the kind of help a skill provides rather than a mandatory pipeline". [V, P59 `why-bmad-works-this-way.md`; [v7-flow.md](v7-flow.md)] "Every path runs the same loop." Bigger work enters earlier; "a single self-contained change enters straight at Build and verify". [V, P59 `docs/index.md`]

| Your starting point | Where v7's docs send you |
|---|---|
| Not sure | Ask the `bmad` agent |
| One clear, self-contained change | Amelia (`bmad-agent-dev`; `bmad-build` before 7.3) |
| A clear idea with several connected parts | Sofia, who sizes it and writes the initiative or epic |
| A feature several people must agree on | A PRD from John, the product manager |
| Raw notes or doubts it's worth building | Clarify (Mary, the analyst) |
| Working code with no written decisions | The existing-codebase guide |

[V, P59 `docs/index.md` "Find Your Starting Point", abridged]

## What changed from v6

| | v6.12 | v7 |
|---|---|---|
| Front door | `bmad-help`; you pick skills | The `bmad` agent answers from what's installed, runs skills, handles updates and modules ([v7-agents.md](v7-agents.md)) |
| Install | `npx bmad-method install` | Skills into the coding tool, then `/bmad setup` builds `_bmad/` ([v7-updating.md](v7-updating.md)) |
| The spec | `SPEC.md` from `bmad-spec` | The ticket, written by Sofia, at four levels: program, initiative, epic, story ([v7-sofia.md](v7-sofia.md)) |
| Planning documents | `bmad-prd`, `bmad-architecture`, `bmad-ux` | One engine, `bmad-facilitate`, plus 35 templates ([v7-facilitate.md](v7-facilitate.md)) |
| Requirements | Prose, Given/When/Then | One sentence pattern (`WHEN … shall …`) with ids kept from PRD to retrospective (since 7.2) ([v7-sofia.md](v7-sofia.md)) |
| Story size | Often small, layer by layer | "one complete capability a person can see working end to end", about 500 changed lines per build session |
| Build review | Risk picks the route; three lenses on bigger work | 7.2: size picks the route, one `quick` lens by default ([v7-build.md](v7-build.md)). 7.3: Amelia, no route, `medium` review by default with fresh spec-blind reviewers ([v7-amelia.md](v7-amelia.md)) |
| Done | The build can mark done | Builds stop at `built`; "Only you, or an automation you explicitly direct" marks done |
| Unattended runs | bmad-loop over a story list | Amelia (`auto`, or `auto orchestrate <epic>` since 7.3) or bmad-loop over the ticket tree ([loops.md](loops.md)) |

[V, P59 `why-bmad-works-this-way.md` for the story-size and done quotes; the rest on the linked pages]

## What the parts do

- **The `bmad` agent** is the "Chief of Staff": it reads the help of every installed module and your active work, tells you the next step, runs or customizes skills, and keeps the install current. It "never deletes files, changes your setup, or runs a migration" without your approval. [V, P59 `the-bmad-agent.md`]
- **Six specialist agents:** Mary (analyst), John (product), **Sofia (product owner, new)**, Sally (UX), Winston (architect), Amelia (developer). You talk to them in plain English; the two-letter menu codes are gone, though full-word menu items such as `BUILD` remain. [V, [v7-agents.md](v7-agents.md)]
- **Sofia** sizes work "from the blast radius of the work itself rather than from team size or calendar estimates", slices it into tickets, keeps status, and takes mid-flight changes: "you bring the change to Sofia instead of patching future stories by hand." [V, P59 `why-bmad-works-this-way.md`; [v7-sofia.md](v7-sofia.md)]
- **`bmad-facilitate`** coaches the documents for Mary, John, Sally and Winston. Templates define each document; a team extends a template rather than editing a skill. "Every document stays optional." [V, P59; [v7-facilitate.md](v7-facilitate.md)]
- **Amelia (`bmad-agent-dev`)** builds since 7.3: she specs, builds, verifies at the running app where she can, reviews, and writes a result file. `auto` is the same with nobody watching; it blocks instead of asking. She also debugs, refactors, writes end-to-end tests and can orchestrate an epic. At 7.2.1 this was `bmad-build` and `bmad-build-auto`, now deprecated. [V, [v7-amelia.md](v7-amelia.md), [v7-build.md](v7-build.md)]
- **`bmad-retrospective`** reviews a finished epic's changes against its goals. [V, P59 `why-bmad-works-this-way.md`] At 7.3 it improves the agents' checks and rules instead, and still gives an epic a verdict. [V, P69]
- **Optional modules:** Toolsmith (build your own skills, v6's BMB), Founder, Creative, Test Architect, bmad-loop, and Game Dev Studio, which is still v6.12. [V, P59 `docs/index.md`]

## What it does not do

- **Mark your work done.** "Automated builds always stop at `built` and never mark a ticket `done`." [V, P59]
- **Choose its own work when unattended.** Unattended runs "refuse to invent or choose their own work"; missing decisions stop the run with a reason. [V, P59]
- **Recommend from goal-blind research.** `bmad-deep-recon` reports how existing code works, citing file, line or commit, "without offering recommendations". Its sub-researchers never see the feature goal. [V, P59 `why-bmad-works-this-way.md`]
- **Rewrite history.** Done and dropped tickets are never reshaped to newer templates, and dropped ones are marked with a reason, not deleted. [V, P59]
- **Sync with a tracker in a loop.** Tickets can live in a tracker, but unattended runs need the repo store, because the worker can't record status in a tracker. [V, [loops.md](loops.md) "On v7"]

## What this project has found so far

From reading, three script-only labs (Experiments 26, 26c, 27) and one planned and built epic (Experiment 28): [I unless tagged]

- **The cross-story gap is still the main risk.** Builds review one story at a time, `built` (or even `in-review`) unblocks the next story before anyone accepts the last, and the check that caught the lab's cross-story defect (B1) is the epic retrospective. bmad-loop pauses at every epic boundary; Amelia's unattended loop doesn't. [V, [loops.md](loops.md); V-lab, Experiments 5i, 10] **At 7.3.0 the retrospective no longer reviews code** (it now improves checks and agent rules), so the only cross-story checks left are Amelia's single review of an orchestrated epic's integrated branch, or a standalone `bmad-code-review` over the epic's range. [V, P62, P69; [v7-flow.md](v7-flow.md)] In the lab, neither raised B1. [V-lab, [Experiment 28](lab-log.md#experiment-28-does-73-catch-b1)]
- **`tickets.py trace` checks coverage, not overlap.** It catches missing requirements and plans that drop ids. It passes two stories on the same code with no order between them, which is B1's shape. It exits 0 either way. [V-lab, Experiment 27]
- **Old v6 overrides can break v7.** A leftover review setting halts `bmad-build`; overrides for removed skills don't carry over. [V-lab, Experiment 26; [v7-updating.md](v7-updating.md)]
- **The "too heavy" complaint is answered more directly.** 7.2.1's docs said a solo builder "can skip straight to Sofia or `bmad-build`". 7.3's say a single clear change "goes straight to `bmad-agent-dev` with no planning documents at all" [V, P70 `docs/index.md`]. The `bmad` agent coaches combining BMAD with non-BMAD skills you already use. [V, P59] Whether the method pays for itself in tokens is still unmeasured. [?]

## Where to go next

- [Flow](v7-flow.md): the four activities, ticket levels, how work moves
- [Agents](v7-agents.md): the `bmad` agent and the six specialists
- [Sofia and the ticket tree](v7-sofia.md): tickets, slicing, tracing requirements
- [Planning documents](v7-facilitate.md): `bmad-facilitate` and its templates
- [Building with Amelia](v7-amelia.md): how a build runs at 7.3
- [Building at 7.2.1](v7-build.md): the deprecated `bmad-build` and `bmad-build-auto`
- [Loops](loops.md): unattended builds, including the v7 section
- [Updating](v7-updating.md): install, setup, and moving a v6 project to v7
- [Glossary](v7-glossary.md): v7 terms, and the v6 terms that are gone
- [Lab log](lab-log.md): Experiments 26, 26c, 27 and 28 are the v7 ones (19 and 20 ran a preview)

## Known gaps

- **Only one v7 epic has been run in the lab:** two stories, planned by Sofia and built by Amelia at 7.3.0 (Experiment 28). Still untested: a decision planted only in a brief, a loop over two epics, and a defect that really spans two stories.
- Toolsmith, Founder, Creative and the v7 Test Architect, which haven't been read.

---

??? info "About this page"

    > **Updated for 7.3.0 on 2026-12-24** (P61 to P64): the starting-point row, the build-review and unattended rows, the parts list and the links now cover Amelia. The rest still describes 7.2.1. The "too heavy" quote ("can skip straight to Sofia or `bmad-build`") is the 7.2.1 wording and is gone from the 7.3.0 docs. **Corrected 2026-12-26** for Experiment 28 and Amelia's routing.

    *For someone new to BMAD v7. Describes BMAD-METHOD **v7.2.1** (tag `v7.2.1`, worktree `labs\BMAD-METHOD-v7.2.1`). New source P59 in `../sources.md`: `docs/index.md`, `docs/start/why-bmad-works-this-way.md`, `docs/start/the-bmad-agent.md` (all full). Everything else is summarized from the linked v7 pages and their sources (P44 to P58). Tags: [V] traced to those files or pages, [V-lab] seen in a lab run, [I] inferred, [?] unchecked. Written 2026-12-22 at Carl's go-ahead; corrected the same day from an Antigravity review (menu codes, `in-review`).*
