# BMAD — The Flow: How an Idea Moves

!!! note "This page is for v6 (6.12.x)"
    For v7 (7.2.1), see [v7-flow.md](v7-flow.md).

!!! tip "TL;DR"
    The delivery diagram frames every path as one loop: **Clarify → Plan → Build and verify → Learn and adjust**, entered at three points (vague notion, big clear idea, small change). [V, P10 labels at the v6.12.0 tag] That bigger work "enters the loop earlier and goes round it more often" and "does not become a different way of delivering" is prose from the unreleased clone's `docs/index.md` (P1) and is not in the released docs. [clone-only; not [V] for 6.12.0] The released sizing table (`bmad-build` for one session, `bmad-spec` plus stories for an epic, planning documents for a project, below) supports the same idea. [V, P3]

## Entry points

```mermaid
flowchart LR
  A["Vague notion"] --> C[Clarify]
  B["Big, clear idea"] --> P[Plan]
  S["Small change"] --> BV["Build and verify"]
  C --> P --> BV --> L["Learn and adjust"]
  L --> P
```

- A **vague notion** enters at Clarify. A **big, clear idea** enters at Plan. A **small change** enters at Build and verify. "Learn and adjust" loops back to Plan. [I] The labels are in the release diagram; the loop-back arrow was not read and its prose source (P1) is clone-only.
- The diagram file's labels were read; its arrows were not, so the edge structure above is inferred. [I]

## Clarify: get a defined intent

Tools, not stages. Pick what the gap calls for, in any order. None of them build anything. [V, P3]

| The intent is missing | Use |
|---|---|
| A clear idea, or confidence the idea is good | `bmad-brainstorming`, `bmad-forge-idea` |
| Evidence for a decision | `bmad-deep-recon` |
| A written account of the product | `bmad-product-brief` or `bmad-prfaq` |
| Shared decisions several epics/agents must follow | `bmad-architecture`, `bmad-ux` |
| Agreement and sign-off among people | `bmad-prd` |

[V, P3]

A well-defined intent says what should be true when done, what must not change, and what is out of scope, complete enough that someone else could build it without guessing. [V, P3] Where it came from doesn't matter. [V, P3] Idea work ends in a brainstorm intent, a `forged-idea.md`, a session log, or a clearer decision. [V, P4]

A Forge Idea session ends **hardened**, **killed**, or **clearer**, and each is a valid result. [V, P4] "Finding out cheaply that an idea doesn't hold is the win." [V, P4]

## Plan: write the contract

**`bmad-spec` is the hub.** Every epic ends up as a `SPEC.md` that Build reads. [V, P5] Its five fields: Why, Capabilities (each with an intent and a success condition), Constraints, Non-goals, Success signal. [V, P5] It is the only writer of `SPEC.md`; don't hand-edit. [V, P5] In the lab, hand-edits (including ones a `bmad-correct-course` proposal prescribed) survived small updates and were lost only on a full re-derive; see [spec-skill.md](spec-skill.md). [V-lab]

- Input ceiling is roughly a few tens of thousands of tokens (about a 40-page doc). Bigger piles get silently lossy, so condense first. [V, P3, P5]
- Too-thin input ("an app for hikers") is sent to `bmad-prd`. [V, P5]
- The spec "does not help you figure out what you want." [V, P3, P5]

**Size decides the path:** [V, P3]

| Size | Path |
|---|---|
| Trivial edit | Skip BMad; edit directly [V, P3, P8] |
| One session (~500 lines, small handful of files) | `bmad-build` directly [V, P8] |
| Epic (one outcome, several sessions) | `bmad-spec` → Story Breakdown → `stories.yaml` → Build per story → `bmad-retrospective` [V, P3] |
| Project (multi-epic, ~20+ sessions) | Needed planning docs (brief/PRFAQ, PRD, UX, architecture) → `bmad-spec` per epic → epics/stories + sprint planning → Build per story → retrospective per epic [V, P3] |

Extra signals for more planning: high risk, unclear requirements, broad architectural reach, cross-system effects, coordination between people or teams. [V, P3]

**Worked example in the docs (Getting Deeper, P33, added unattended 2026-10-07).** The official tutorial runs both middle rows on a pinned Django checkout (5.2.4): one `bmad-build` for a bounded change (JSON output for `diffsettings`), then one `bmad-spec` broken into exactly three ordered stories (filters, redaction, CI exit status), one `bmad-build` per story run in order, then `bmad-retrospective` against the spec folder. [V, P33] It tells the reader to run these first stories attended "because they establish how filtering, redaction, and exit behavior fit together", leaving automation for later epics with stable, repeated patterns. [V, P33] It closes on "the final result still does what you asked for at the start" and offers `bmad-party-mode` as optional. [V, P33] This is the same shape as the lab's tags epic (Experiments 5 to 5i), where the per-story builds each passed and the cross-story defect B1 surfaced only at the retrospective; the tutorial's end-to-end check is a manual command, not a review. [I] Not run in the lab (it assumes a macOS/Linux shell). [?]

**Architecture spine test:** does a decision go in? Only if two units built independently could choose incompatibly, the call is non-obvious, and it's a real trade-off. [V, P6] It exists to prevent things like REST in one epic and GraphQL in another. [V, P6]

**Readiness gate** (`bmad-sprint-planning`): "could a developer implement these epics without inventing decisions nothing records?" Verdict PASS / CONCERNS / FAIL. [V, P7]

**Working modes** on brief, PRD, and UX: a **Fast path** drafts everything with `[ASSUMPTION]` tags; a **Coaching path** draws the thinking out section by section. [V, P5, P6]

**Planning outside the IDE: web bundles (P37, read at tag `v6.12.1`, added unattended 2026-10-18).** "Plan in the web, build in the IDE": six bundles (Brainstorming, Product Brief, PRFAQ, PRD, UX, Market & Industry Research) package a planning capability as a Gemini Gem or ChatGPT Custom GPT, so the planning conversation runs on a flat-rate subscription instead of metered IDE tokens; you carry the Canvas document back into the repo. [V, P37] Each bundle is a `SKILL.md` protocol uploaded as knowledge, an `INSTRUCTIONS.md` block (the persona) you paste in, and data files; customize only the pasted block so an update is just re-uploading the knowledge files. [V, P37] Install is through bmadcode.com only (free signup for the ZIP). [V, P37]
- **A bundle is not the IDE skill in a different wrapper.** The repo's `web-bundles/` is versioned on its own (`web-bundles-v1.0.0`, released 2026-05-25) and the PRD Coach's `SKILL.md` is a separate 101-line, Canvas-centred protocol last changed 2026-05-25. It has no memlog (0 mentions vs 6 in `bmad-prd`) and its Validate is one inline pass against a checklist, not `bmad-prd`'s reviewer subagents. [V, `web-bundles/` at tag `v6.12.1`, grep] So a PRD planned in a Gem arrives without the memlog that `bmad-spec`/`bmad-prd` updates rely on (Experiments 5d, 12). [I] The timing explains it: bundles shipped in 6.8.0 (2026-05-25) claiming "Full schema parity with IDE skills so Gem ↔ IDE handoffs do not break", and the shared memlog became the standard in 6.9.0 (2026-06-21), after the bundles were frozen. [V, P42 CHANGELOG v6.8.0, v6.9.0] The parity claim was true for the artifact's shape at the time, not for the working memory the IDE skills now keep. [I] Whether `bmad-prd` Update mode would then bootstrap one cleanly, as it did for a hand-written PRD in Experiment 12, is likely but untested. [?]
- **v7 removes web bundles** in favor of skills ([v7-preview.md](v7-preview.md)). [V, P34] A team adopting them on 6.12.x is adopting a path the next major version drops. [I]

## Build and verify: one session per unit

`bmad-build` takes any expression of intent (a sentence, issue, spec, or planned story), investigates the codebase and upstream context, plans, implements, reviews, fixes, and commits locally. [V, P8]

1. Start a **fresh chat** each run. [V, P8]
2. Give it intent, however rough. [V, P8]
3. It resolves intent from evidence; only what the repo can't settle becomes a question. [V, P8]
4. It routes to the smallest safe path using three checks: intent gaps, irreversible actions, footprint. Clean on all three takes the **light path** (minimal spec, implement, review afterward). Anything flagged gets a **full written plan** you approve first. [V, P8]
5. Implement, review with independent reviewers, fix what belongs to this change, defer unrelated pre-existing issues. If the plan or goal was wrong, it regenerates from that layer instead of patching the diff. [V, P8]
6. Summary, then offers PR, walkthrough, or another change. [V, P8]

Each run stays on one goal; extra goals and unrelated findings go to `deferred-work.md`. [V, P8] `bmad-build` handles one unit and does not own the backlog or pick the next story. [V, P8]

**Human attention is called "the most expensive resource," which is the stated reason for the extra review passes.** [V, P8] `bmad-build-auto` runs one unit unattended and is meant for after important decisions are stable. [V, P3, P8]

### After the build: generating more tests

A separate, optional decision once a change is implemented: does it need more automated coverage? Two "generate" skills produce tests from code that already exists. [V, P29]

| | `bmad-qa-generate-e2e-tests` | `bmad-testarch-automate` |
|---|---|---|
| Comes with | BMM (built in; the Developer's `QA` menu item) | The TEA add-on module |
| Covers | API and E2E: happy path plus one or two errors | API, E2E, fixtures, more patterns; optional component tests |
| Docs' advice | Start here | Use when you want the heavier version of the same job |

[V, P29; the Developer's `QA` menu item is from P2, see [agents.md](agents.md)]

- The built-in skill detects the test framework (or suggests one), asks what to test or discovers features itself, generates API tests when there are endpoints and E2E tests when there is a UI, runs them and fixes failures, and writes `tests/test-summary.md` listing what is still uncovered. [V, P29]
- It generates tests only. The docs say plainly that it is not code review and not a walkthrough; happy path plus a few critical errors is its ceiling. [V, P29]
- It can run after a single change; there is no need to wait for an epic to finish. The docs set it apart from `bmad-retrospective`, which judges the epic against its spec, not the test suite. [V, P29]
- TEA's other skills (test design, trace, ATDD, test review, NFRs, gates) are described as available but "not the default generate path." Test design optionally improves an Automate run; trace optionally checks coverage afterward; ATDD is for features that don't exist yet. [V, P29]
- **Lab note (Experiment 8):** reading TEA's test-review criteria and trace gate found both operate on test quality and named-requirement coverage, not production-code correctness, so neither would have caught the tags epic's live-object aliasing defect (B1). The docs' own framing ("not code review") agrees. [V-lab; V, P29] Whether either generate skill would have *written* a test exposing B1 is untested; given the happy-path ceiling on the built-in skill, it seems unlikely without a requirement naming it. [I] Neither generate skill has been run in the lab.

### After the build: walking a human through the change

`bmad-walkthrough` is the human-review step: it presents a finished change in the order that suits understanding (why, then core logic, then details, then side effects) instead of a diff's file order. The docs say it is not the review skill: it doesn't replace `bmad-build`'s review or `bmad-code-review`, runs no linters or tests, and gives no severity scores or pass/fail verdict. [V, P31]

When: after one or more `bmad-build` runs ("take the wheel back"), on a PR with many files, when onboarding to a branch you didn't write, or at sprint review (picks up stories marked `review`). Start it by saying "walkthrough" in the same chat after a build, or `/bmad-walkthrough` in a fresh chat with a PR, branch, spec path, or the current git state. [V, P31]

Five steps, each a single front-loaded message (no questions mid-step): [V, P31; skill files at the tag]

1. **Orientation.** One-line intent plus surface stats (files, modules, lines of logic, boundary crossings, new public interfaces).
2. **Walkthrough.** Grouped by concern (for example "input validation"), not by file; each concern gets a short why and clickable `path:line` stops, ordered top-down so nothing is referenced before it's shown.
3. **Detail pass.** 2 to 5 risk spots tagged `[auth]`, `[public API]`, `[schema]`, `[billing]`, `[infra]`, `[security]`, `[config]`, or `[other]`, ordered by blast radius. Explicitly not a bug hunt; "dig into [area]" switches to a correctness re-review of that area. If the spec has a `## Spec Change Log`, decisions the build's review loop flagged are surfaced here.
4. **Testing.** 2 to 5 manual observations with expected results; says so if nothing is user-visible.
5. **Wrap-up.** The human chooses approve, rework, or discuss, and the skill halts until they do. Rework asks whether the problem was the approach, the spec, or the implementation. A PR approval via `gh pr review --approve` needs the human's confirmation first.

- **The review trail is almost always generated.** Step 1 looks for a `## Suggested Review Order` section in the spec; at the tag, no other skill writes one (grep of `src/`, including `bmad-build`'s spec template), so the skill builds its own trail from the diff and labels it lower quality than an author-written one. [V, P31 skill files; the "no other skill writes it" part is a grep at the tag]
- **`## Spec Change Log` does come from `bmad-build`:** its spec template and review step write it, so the detail pass's "machine hardening" section has a real source after a build. [V, `bmad-build` spec-template.md + step-04-review.md at the tag]
- **Unreleased change:** the clone at `f033e70` rewrites this doc to three steps (orientation, a review-narrative file with an append-only review log, then a block-by-block walkthrough with "moves" such as Second opinion and Formal review). Not in 6.12.0. [V, clone diff; release status from the tag]
- **Lab note:** `bmad-build` offered a walkthrough at the end of every run (Experiment 2, every story of Experiment 5h); it was never taken, and the skill has not been run. [V-lab] → Later: run in Experiment 17 (below). Whether its detail pass would have pointed a human at the tags epic's live-object aliasing defect (B1: the getters return store objects, a `[public API]` concern) is untested; it is framed as risk awareness, not detection, so it would at best point there, not find it. [I]
- **Observed in the lab (Experiment 17, through Amelia, on the B2 fix commit):** [V-lab, [lab-log.md](lab-log.md)]
  - **Routing:** the walkthrough is on no agent's menu (its `WT` code is a help-catalog code, not a menu item), but Amelia invoked it anyway when asked to "walk me through" a change. The persona added only her icon.
  - **Orientation** confirmed HEAD before going on. It found the right spec by `baseline_commit` without mentioning a second, older qualifying spec. It generated its own trail and ran straight into the walkthrough in the same message.
  - **The walkthrough** gave four concerns, including one the diff can't show: edits under the untracked `_bmad-output/`. The detail pass gave three risk spots: two `[public API]` identity changes and one `[security]` depth limit on the copy.
  - **The detail pass reported "Spec Change Log is empty", so the documented hardening source was empty after a real `bmad-build`.** The review findings lived in the spec's Review Triage Log instead, and the walkthrough cited them informally (P1, P3, BH4). So the Spec Change Log is not a reliable source after a build. [V-lab]
  - **"Dig into" went past correctness review.** Asked for "a better pattern and design", it prototyped `structuredClone` in its scratchpad (76/76 tests), proposed two designs, flagged that both override the frozen spec, and wrote nothing to the repo.
  - **Testing:** it ran its own suggested check on HEAD before suggesting it to the human.
  - **Wrap-up:** on "approve" it confirmed and ended. No file records the approval or the earlier "neither, no doc" decision; they exist only in the conversation. [V-lab]

## Learn and adjust

Named as the loop's fourth stage, but it is not a wrap-up step after the real work — it is the stage where a defect spanning several stories gets a chance to surface at all. A single story's review only ever sees that story's diff; nothing in Build and verify looks across an epic. Learn and adjust is the loop's only point that does. [I, from the lab observation below]

- **`bmad-retrospective`** reads the epic's evidence (specs, story records, full diff, commits, tracking) and produces a review, action items, and a verdict: `accepted`, `accepted-with-open-items`, or `rejected`. Unfinished stories make it `rejected`. Every finding needs a source reference. It proposes; nothing touches code or specs automatically. [V, P9]
  - **Lab note (Experiment 5i):** run on a finished four-story epic, its own `bmad-review` pass over the *combined* diff found the epic's most serious defect — a live-object aliasing bug reachable through the public API, silent, defeating validation rules the code otherwise enforced. No individual story's review had found it, because each story's mutation was locally consistent with what came before; only stacking all four diffs together showed the compound effect. The retrospective also traced a `nextId` bug to a `false` triage verdict from story 1 that story 2 re-cited without re-deriving, later falsified by story 4 — a finding about how a correct decision goes stale, not about the code. 16 action items came out of it, six of them about gaps in BMAD's own process (a checkpoint with no completion condition, a `false` verdict with no expiry, no backfill mechanism when a later story finds a better test, and others) rather than about the software. [V-lab, [lab-log.md](lab-log.md)]
- **`bmad-correct-course`** handles a change too big for one story (a wrong requirement, a changed architecture decision, a changed dependency). It reads the PRD, epics, architecture, and UX documents, assesses impact, and produces a sprint change proposal: what changes, what stays, in what order. Finished work stays finished. [V, P7 at the tag] Afterwards apply the proposal, then re-run Story Breakdown or `bmad-sprint-planning`. [V, P7 at the tag]
  - **What the skill does that the tag's doc does not say (read from `SKILL.md` and `checklist.md` at the tag):** proposals are approved one at a time (Approve / Edit / Skip), then the whole proposal needs an explicit yes, then the change is classified **Minor** (direct implementation by the Developer agent), **Moderate** (backlog reorganization, "Product Owner / Developer"), or **Major** ("Product Manager / Solution Architect", with an escalation notice) and handed off accordingly, and checklist item 6.4 updates `sprint-status.yaml` for added, removed, or renumbered epics and stories. [V, skill files at v6.12.0] The Product Owner and Solution Architect roles named there are not among the five agents. [V, P2 roster; I on the mismatch]
  - **Lab note (Experiment 5, 5b to 5d):** the proposal told the Developer agent to hand-edit `SPEC.md` and `stories.yaml`. Those hand-edits survived small updates but were lost when `SPEC.md` was regenerated from the memlog, because the memlog never recorded them. Routing the change through `bmad-spec` (which logs it) is the durable route. [V-lab; I] **Experiment 5e confirmed it:** with the approved proposal in the planning-artifacts folder, `bmad-spec` picked it up unprompted, logged it, and produced the same spec edits; `stories.yaml` stayed untouched and was flagged stale. [V-lab]
- Story lists are "an execution plan, not a promise that nothing will change." Update the spec and re-run Story Breakdown when earlier work reveals something. [V, P3]
- Dividing work can lose information (a requirement weakens, a constraint disappears, two correct stories fail together). The PRD, architecture, and specs exist so later sessions can still see the whole. [V, P3]

## Inside an organization

When several people must agree, several engineers build in parallel, or someone signs off, planning documents become contracts between people first. [V, P16]

- **The PRD is what the organization owns.** Everything after it is derived; nothing downstream reinterprets it. If a spec needs an answer the PRD doesn't give, the answer goes into the PRD and the spec is re-run. [V, P16]
- **Bring what you have.** An existing PRD (Confluence/Notion), backlog (Jira/Linear), design system, or architecture doc stays. `bmad-prd` can *validate* it (findings report, nothing changed) or *create* from it. Review copies are edited at the source; never hand-edit `prd.md` to catch up. [V, P16]
- **Your tracker stays your tracker.** The skills read and write only `sprint-status.yaml` (story status and action items). **There is no automatic sync with Jira or Linear** in either direction. [V, P16]
- **One owner per document, because each has exactly one writing skill.** Roles: PM (PRD), designer (UX docs), tech lead (architecture spine), one engineer per epic (spec, build, retrospective), whoever tracks the whole (sprint status). [V, P16]
- **Five sign-off moments**, each blocking something specific: PRFAQ verdict (blocks the PRD), PRD validate (blocks design/architecture), architecture spine review (blocks specs), readiness gate (blocks sprint tracking), retrospective verdict (blocks the next epic). [V, P16]
- **Requirement change path:** `bmad-prd` in Update mode (surfaces conflicts first) → update the spine if a cross-epic decision changed → re-run `bmad-spec` for affected epics → re-run Story Breakdown or sprint planning. For a change large enough to threaten the plan, `bmad-correct-course` first. [V, P16]

## Automation and orchestration

`bmad-build-auto` (unattended one-unit worker) plus an orchestrator: `bmad-loop` (a separate optional tool that walks `stories.yaml` in list order as a linear scheduler with no dependency inference) or an AI coding session dispatching one worker per story. Project-level parallel epic streams need a higher coordination layer or separate owners. [V, P15] Guidance: use `bmad-build` yourself for foundational or risky stories first, and hand repetitions to `bmad-build-auto` once the patterns are stable. [V, P3, P8]

??? info "Preview: v7 ticketing (not in v6.12.0, not part of the current flow)"
    **Not in v6.12.0 (unreleased main; kept for reference).** `bmad-preview-ticketing` and its doc page (P17) exist only in the clone at `f033e70`; neither is at the release tag, and the lab install has no such skill. This section describes unreleased main.

    `bmad-preview-ticketing` is a prerelease alternative to `bmad-create-epics-and-stories` plus `bmad-sprint-planning`, organized as initiatives → epics → stories/spikes/bugs in an "initiative store" folder, with optional publishing to GitHub Issues, Jira, Linear, Notion, or Trello (repo markdown is the default and most tested). Its stories are **not read by `bmad-sprint-planning`**, don't appear in `sprint-status.yaml`, and `bmad-build` doesn't update their status yet. Stories start thin and are refined just before building. Trackers only sync when you run the skill; hooks aren't integrated. [V, P17] So this changes the story-tracking stage only if it ships, and only as an alternative. [I]

## Flow diagram: rough idea to shipped story, with what each hand-off leaves

Boxes are skills; labels on arrows are the artifact handed on. Thick arrows mark the paths run in a lab (Experiments 1 to 5i). Everything else is from the docs and skill files, not run. [V, P3, P5, P6, P7, P8, P9, P16, P19 to P25; V-lab for the marked paths]

```mermaid
flowchart TD
  N["Vague notion"] --> BS["bmad-brainstorming"]
  N --> FG["bmad-forge-idea"]
  BS -- "brainstorm.html, brainstorm-intent.md" --> BR
  FG -- "forge-report.html, forged-idea.md (if hardened)" --> BR
  DR["bmad-deep-recon"] -- "research.md" --> BR
  BR["bmad-product-brief or bmad-prfaq"] -- "brief.md + addendum.md / prfaq-project.md" --> PRD
  PRD["bmad-prd"] -- "prd.md, addendum.md, .memlog.md" --> UX
  PRD --> SPEC
  UX["bmad-ux"] -- "DESIGN.md, EXPERIENCE.md" --> SPEC
  BIG["Big, clear idea"] --> SPEC
  SPEC["bmad-spec"] -- "SPEC.md + companions, .memlog.md" --> ARCH
  ARCH["bmad-architecture"] -- "ARCHITECTURE-SPINE.md" --> SB
  SPEC ==> SB["Story Breakdown (in bmad-spec)"]
  SB == "stories.yaml" ==> BUILD
  ARCH --> EP["bmad-create-epics-and-stories + bmad-sprint-planning"]
  EP -- "epic files, sprint-status.yaml (readiness gate PASS/CONCERNS/FAIL)" --> BUILD
  SMALL["Small change, one session"] ==> BUILD
  BUILD["bmad-build (oneshot or dispatch)"] == "code + tests, spec-slug.md, deferred-work.md" ==> REV
  REV["Review layers (inside build) / bmad-code-review"] == "triage log, patches" ==> DONE["Shipped story"]
  DONE == "all stories done" ==> RETRO["bmad-retrospective"]
  RETRO == "RETROSPECTIVE.md, verdict" ==> NEXT["Next epic or stop"]
  CHG["Requirement change mid-way"] ==> CC["bmad-correct-course"]
  CC == "sprint change proposal" ==> SPEC
  RETRO -- "proposed action items (human applies)" --> SPEC
```

**Sizing shortcuts drawn from the docs:** a trivial edit skips BMAD; one session goes straight to `bmad-build`; an epic uses `bmad-spec`, Story Breakdown, then `bmad-build` per story; a project adds brief/PRD/UX/architecture and sprint planning first. [V, P3]

**Paths run in a lab:** small idea to spec to build (Experiment 2); an existing codebase straight to build (Experiment 4, oneshot route); spec to stories to correct-course to spec update to Story Breakdown re-run (Experiments 5 to 5f); all four stories of that epic built, reviewed, and committed (Experiment 5h); retrospective on the finished epic (Experiment 5i: verdict `accepted-with-open-items`, 16 action items proposed, none applied automatically). Later labs ran architecture (Experiment 11) and the PRD (Experiments 12 and 15). Not run: brief, PRFAQ, UX, sprint planning, epic files. [V-lab]

## Artifact trail: what each hand-off leaves behind

| Stage | Artifact |
|---|---|
| Brainstorm | `brainstorm.html`, `brainstorm-intent.md` |
| Forge | `forge-report.html`, `forged-idea.md` |
| Research | `research.md` |
| Brief / PRFAQ | `brief.md` + `addendum.md` / `prfaq-<project>.md` |
| PRD | `prd.md`, `addendum.md`, `.memlog.md` |
| UX | `DESIGN.md`, `EXPERIENCE.md` |
| Spec | `SPEC.md` (+ `stories.yaml` on request) under `specs/spec-<slug>/` |
| Architecture | `ARCHITECTURE-SPINE.md` |
| Epics/stories, tracking | epic files, `sprint-status.yaml` |
| Build | code + implementation record, `deferred-work.md` |
| Close-out | `RETROSPECTIVE.md` or dated retro doc |

All [V, P2, P3, P5, P7, P8, P9]. Exact paths belong to each skill. [V, P5]

## Open questions for the lab

All three original questions are answered:

- ~~Does the "light path" vs "full plan" routing behave as described?~~ Yes: Experiment 2 took the full plan (`route: dispatch`), Experiment 4 took the light path (`oneshot`) on a small change to an existing repo, and the installed skill routes on the docs' three checks. [V-lab]
- ~~What does a real `SPEC.md` and `stories.yaml` look like?~~ Experiments 5 to 5h produced and evolved both through a full epic; see [spec-skill.md](spec-skill.md). (Story 4's spec went over the 1600-token flag; Carl accepted.) [V-lab]
- ~~Where does a human actually get pulled in during a `bmad-build` run?~~ At the checkpoints the step files name (dirty tree, subagent permission, Open Questions, approval, token count), every one of which fired as documented across Experiment 5h; see [build-step-by-step.md](build-step-by-step.md). [V-lab]

One lab observation so far: `bmad-help` on a tiny idea recommended skipping the planning pipeline and going straight to `bmad-spec` then `bmad-build`, consistent with the sizing rule above. [V-lab, see [lab-log.md](lab-log.md)]

---

??? info "About this page"

    > **v7 page: [v7-flow.md](v7-flow.md)** (2026-12-03). This page stays as the v6 description (Carl, 2026-12-01).
    >
    > **What changed in v7** (from the 7.0.0 and 7.1.0 CHANGELOGs; [v7-flow.md](v7-flow.md) gives current behavior, checked at 7.2.1). This page describes 6.12.x. v7 reorganizes the flow around four altitudes (story, epic, initiative, program) and a ticket tree run by Sofia and built by Amelia. Several cited docs are removed at 7.1.0: `choose-a-planning-path`, `explore-and-validate-an-idea`, `define-requirements-and-a-specification`, `break-work-into-stories-and-track-it`, `research-a-decision`, `finish-an-epic` (now `docs/learn/`) and `use-web-bundles` (web bundles removed). Every other cited doc changed. `bmad-correct-course`, `bmad-sprint-planning` and `bmad-create-epics-and-stories` are removed (CHANGELOG v7.0.0). Claims below are not rewritten; [V-lab] results stand as observations of 6.12.0.

    *Describes BMAD-METHOD v6.12.0. Tags: [V] traced to primary doc (source IDs in `../sources.md`), [I] inferred, [?] unclear, [V-lab] observed in a lab run (Experiments 1 to 5i; see [lab-log.md](lab-log.md)). First written 2026-09-19; lab notes added through 2026-09-24; reviewed by Carl 2026-09-24. "After the build: generating more tests" added unattended 2026-09-26 (P29), "walking a human through the change" 2026-10-03 (P31), the Getting Deeper worked example 2026-10-07 (P33), the walkthrough lab note 2026-10-09 (Experiment 17), and the web-bundles note 2026-10-18 (P37, read at 6.12.1), all not yet reviewed.*
