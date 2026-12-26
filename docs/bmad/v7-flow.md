# v7: The Flow, Idea to Done

The v7 counterpart of [flow.md](flow.md). The v6 page stays as it is; this page describes 7.2.1.

!!! tip "TL;DR"
    v7 keeps v6's four parts (Clarify, Plan, Build and verify, Learn and adjust), now called activities rather than stages, and runs each one through named agents. The ticket replaces `SPEC.md` as the thing every session reads first. You don't memorize a sequence: ask Sofia "what's next?" and she reads the state of the ticket tree and names the next step. Work enters at the lowest level that fits (story, epic, initiative, program). Every size builds the same way, one story per build in a fresh chat, and a build stops at `built`. A person marks a story done; the retrospective and Sofia close the epic. [V, P48, P56]

## The four activities

| Activity | Question | Ends with | Who |
|---|---|---|---|
| Clarify | Why build it, and is it worth it? | A clear intent: what should be true, what must not change, what's out | Mary (`bmad-agent-analyst`); `bmad-brainstorming`, `bmad-deep-recon`, `bmad-ingest` (`bmad-distill` at 7.3), `bmad-forge-idea` |
| Plan | What exactly, how, in what order? | Requirements in the ticket, shared UX or technical decisions, stories ready to build | John, Sofia, Sally, Winston |
| Build and verify | Does it work as intended? | Reviewed, tested, committed code "that a person has marked done" | Amelia (`bmad-agent-dev`); `bmad-code-review`, `bmad-walkthrough`. At 7.2.1 also `bmad-build`, `bmad-build-auto` (deprecated at 7.3) and `bmad-qa-generate-e2e-tests` (retired at 7.3; now Amelia's TEST) |
| Learn and adjust | What should we change? | Each finished epic reviewed with a verdict and closed; mid-flight changes routed back into the plan | Amelia (`bmad-retrospective`), then Sofia |

[V, P56, P70 `docs/start/how-bmad-works.md` The Four Activities]

"The activities are not a sequence." A small fix starts at Build and verify, a rough idea at Clarify, a mid-flight change at Learn and adjust, and you can return to any of them at any level. [V, P56] (7.1.0 called them stages and said they weren't "a mandatory checklist". The wording is stronger now; the point is the same.)

A few skills sit outside the four and help in any of them: `bmad` ("What's next?"), `bmad-advanced-elicitation` (challenge a draft), `bmad-party-mode` (several viewpoints on one decision), `bmad-project-context`, `bmad-customize`, and Smithy in the Toolsmith module. [V, P56]

```mermaid
flowchart LR
  I[Intent] --> C[Clarify<br/>Mary]
  C --> P[Plan<br/>John · Sofia · Sally · Winston]
  I -. small change .-> B
  P --> B[Build and verify<br/>Amelia · one story per chat]
  B -->|built| H{Person marks done}
  H --> L[Learn and adjust<br/>retrospective · Sofia closes]
  L -. replan .-> P
```

*Drawn from P48 and P56; not a BMAD diagram. It shows the usual path for new work, not a required order.*

## Where you start

The docs' route table, condensed [V, P48 `how-bmad-works.md` Pick a Route]:

- **An obvious low-risk edit:** no BMAD skill.
- **One clear, self-contained change or small app:** `bmad-build` directly (Amelia, `bmad-agent-dev`, at 7.3).
- **A clear idea with several connected parts:** Sofia sizes it and writes the initiative or epic.
- **A feature several people must agree on:** John's PRD first.
- **Code that works but has no written decisions:** the existing-codebase route.
- **Raw notes or doubts it's worth building:** Clarify.
- **A plan already written:** ask Sofia "what's next?"
- **An epic whose stories are all built, or a change mid-flight:** Learn and adjust.

Running `bmad` and describing what you have "follows the same routes and recommends the smallest one that fits". [V, P48]

## Plan: follow the state, not a sequence

**When to plan at all:** when the project is "bigger than one story, a single behavior a person can check in one sitting". One story or bug fix skips Plan and goes to `bmad-build`. At 7.1.0 the test was one coding session, so the measure moved from session length to what a person can verify. [V, P56 `docs/plan/plan-the-work.md`]

"The next step always follows from what is already written in your project folder." The states in order [V, P48 `docs/plan/plan-the-work.md` Follow the Plan's State]:

1. No plan yet → Sofia writes the spec (or John's PRD first, when several people must agree on the product).
2. Open questions or assumptions in the spec → Sofia walks them with you.
3. Not yet broken into epics → Sofia splits the initiative.
4. The interface matters, or epics share technical decisions → Sally and Winston, then Sofia attaches their files.
5. An epic is still an outline → **epic inception**: Sofia expands it just in time, offers an epic PRD, UX or architecture, and settles what its stories must agree on.
6. A refined epic has no stories → Sofia slices it and writes the Refined Story files.
7. Stories ready → build them, one session each.

**Epic inception is just in time.** Only the epic about to be built gets detailed; "later epics stay thin". [V, P48 `how-bmad-works.md` Key Terms] **Document order:** UX before architecture. Shared architecture usually runs after Sofia slices, because Winston reads the epic boundaries. On an existing codebase you plan to keep, run architecture *before* slicing so Winston records decisions already in the code. [V, P48 `plan-the-work.md` Choose How Much to Write] Most projects need only Sofia's spec and its epics. Add a PRD, UX or shared architecture only "when it answers a real question the work raises". [V, P48] For a planning decision with real trade-offs, the docs now suggest `bmad-party-mode` before anyone writes code. [V, P56]

How Sofia writes and slices is on [v7-sofia.md](v7-sofia.md).

## Build and verify

- **Every size builds the same way:** "one build per story, over as many coding sessions as its plan needs" (7.3: "one build per story (or `ORCHESTRATE` coordinating fresh depth-1 workers across an epic's stories), over as many coding sessions as the work needs"), each started in a fresh chat with a clean working tree. A build session is about "500 changed lines, excluding tests, in a handful of files". Larger work "repeats the loop instead of switching to a different delivery process". [V, P48 `how-bmad-works.md` Size and Stakes; `build-and-verify.md`]
- **A story that grows stays one ticket.** `bmad-build` "keeps it as one ticket and works through its plan's tasks over several sessions". At 7.3, `bmad-agent-dev` "keeps it as one ticket and completes it across sessions using the same story spec and result file". [V, P64 `how-bmad-works.md`] At 7.1.0 it offered to split the story. A request that mixes two independent goals still gets a split offer. [V, P56 `how-bmad-works.md` How Big Each Piece Is]
- **Plan statuses:** `draft` → `ready-for-dev` → `in-progress` → `in-review` → `built`. The build commits locally and never pushes without permission. [V, P48 `build-and-verify.md`]
- **Review depth:** a quick self-review by default. For production changes the docs say to ask for thorough review, run `bmad-code-review` in a fresh chat, or use PR automation. [V, P48]
- **Order isn't enforced when you name a story.** "When you name a story directly, `bmad-build` builds it even if an earlier story has not finished yet." (7.3: "Amelia builds it".) And "a story at `built` already unblocks dependent stories so work keeps moving while you review." [V, P48 `build-and-verify.md`]
- **Unattended:** build the early, foundational stories interactively, then let Amelia run the rest with `bmad-build-auto`, one story per run. `hitl` stories are skipped; checkpoints pause the loop; an unresolvable ambiguity marks the story `blocked` and leaves the repo clean. [V, P48] Detail: [loops.md](loops.md).
- **Branching:** one branch per epic is "most common", with one PR after the retrospective. Branch-per-story and parallel epics in separate worktrees also work. [V, P48]

## Learn and adjust

- **Closing an epic:** mark stories done ("Stories left at `built` already count as finished for a retrospective"), run `bmad-retrospective` in a fresh chat, decide the action items, then ask Sofia to close the epic. She runs a closure check and waits for confirmation. Closing every child never closes the parent automatically. [V, P48 `docs/learn/learn-and-adjust.md`]
!!! warning "At 7.3.0 the retrospective stops reviewing code"
    The 7.3 retrospective "Improves the coding agent environment" from any scope: a session, story, branch, PR, epic or project. Its five lenses look for automated checks to add, `REVIEW.md`/`AGENTS.md` rules to add or prune, navigation pointers, and tool friction. It says "Do not refactor production code mid-retro, write ADRs, or run a code review". [V, P69 `bmad-retrospective/SKILL.md`, `workflow.md`]

    At 7.2.1 it did two things that 7.3 deletes. It ran "aggregate views", built for "the defects that matter are the ones no single session — and no single diff hunk — could see". And it invoked `bmad-review` on the epic's whole diff, "weighting the boundaries between tickets". `aggregate-views.md`, `evidence-gathering.md`, `acceptance-verdict.md` and `git_evidence.py` are gone (−561 lines). [V, P69 `git diff v7.2.1 v7.3.0`]

    Still there: for a ticket-tree epic it writes `epic-<slug>-retrospective.md` with a verdict (`accepted`, `accepted-with-open-items`, `rejected`), judged against the declared requirements and `Done when`. Unfinished tickets force `rejected`, and it changes no ticket status. [V, P69 `workflow.md`]

    **The 7.3 docs disagree with each other on this.** `learn-and-adjust.md` still says not to skip the retrospective at an epic boundary, "since this is the check no single story review performs". `finish-an-epic.md` says retrospectives "never re-run code review". The skill matches the second. [V, P70]

- **The retrospective (7.2.1)** reads commits, diffs, build plans and epic criteria, not chat memory. It writes `epic-<slug>-retrospective.md` with a verdict (`accepted`, `accepted-with-open-items`, `rejected`) and doesn't change ticket statuses. [V, P48] It also runs `tickets.py trace` and checks shipped code and tests against every traced requirement, invariant and measurement, to spot dropped ones. [V, P56 `docs/learn/finish-an-epic.md`]
- **What counts as finished:** `built`, `done` or `dropped`. Any other ticket is listed in `pending_tickets` and makes the machine verdict `rejected`. So an epic left entirely at `built` can still be accepted, and the report notes which stories nobody marked done. [V, P56 `finish-an-epic.md`; `bmad-retrospective/references/acceptance-verdict.md`]
- **A mid-flight change** has two entry points [V, P56 `learn-and-adjust.md` A Change Mid-Flight]:
    - *It started in an upstream document:* update that document with its owner first (John, Sally or Winston), then tell Sofia "this changed, what now".
    - *It started anywhere else:* go to Sofia. She names the builds to pause and the documents that no longer hold. If any do not hold, she stops, lists the fresh chats needed in order (John, then Sally, then Winston) with a brief for each, and finishes the replan once their updates land. She never edits their files.

    Either way you choose among her options: adjust remaining stories, add a follow-up, roll back built code, or cut scope. "Finished stories are never silently rewritten; they stay as the historical record while a new story carries the change." [V, P48] In an organization the PRD always comes first. [V, P56 `plan-inside-an-organization.md`] Detail: [v7-sofia.md](v7-sofia.md), REPLAN.
- **Deferred findings:** interactive builds and reviews append to `deferred-work.md`, and unattended runs record them in each plan. "Nothing turns deferred items into tickets automatically." Review them with Sofia before the next epic. [V, P48] At 7.3 the record is the story's `<slug>-result.md`, and the line reads "Nothing turns a follow-up into a ticket automatically": ask Sofia to file one in `backlog/` or the next epic. Amelia writes to `deferred-work.md` only when you ask. [V, P64 `learn-and-adjust.md`; P62]
- **Lessons become rules:** a pitfall seen twice goes into `AGENTS.md` via `bmad-project-context`, or into a custom review lens or planning check via `bmad-customize`. [V, P48]

## Inside an organization: five sign-offs

BMAD names five checkpoints where a human decision gates the next phase: the PRFAQ verdict, PRD validation, shared architecture review, story breakdown approval, and the retrospective verdict. "Each checkpoint produces a written artifact you can attach to a ticket, PR, or governance record." Reviewers' comments go to the source document, not the copy they happened to read. [V, P48 `docs/plan/plan-inside-an-organization.md` Where Sign-Off Happens]

## Compared with v6

| | v6.12 ([flow.md](flow.md)) | v7.2.1 |
|---|---|---|
| Stages | Clarify, Plan, Build and verify, Learn and adjust | Same four, called activities and "not a sequence", each led by named agents |
| What every session reads first | `SPEC.md` (plus a compiled epic context for epic stories) | The ticket at its level, plus linked companions |
| Planning hub | `bmad-spec` | Sofia; documents through `bmad-facilitate` |
| Sequence | Phases and skills to pick | "What's next?" from the tree's state |
| Detailing stories | Story breakdown in the spec | Epic inception, just in time; later epics stay thin |
| Done | Spec frontmatter `done` at end of build; `sprint-status.yaml` moved by `bmad-code-review` | Build stops at `built`; a person marks done through Sofia |
| Mid-flight change | `bmad-correct-course` | Sofia REPLAN; broken documents go back to their owners before she finishes |
| Sign-off points | Not named as a set | Five named checkpoints, each with a written artifact |

[V on v7 cells, P48, P56 and [v7-sofia.md](v7-sofia.md) sources; v6 cells from [flow.md](flow.md) and [build-step-by-step.md](build-step-by-step.md)]

## What this means

All [I]. One small epic has run at 7.3.0 ([Experiment 28](lab-log.md#experiment-28-does-73-catch-b1)); the rest isn't lab-tested on 7.x:

- **At 7.2.1 the "only cross-story check" was still the retrospective. At 7.3 it isn't one** (see the box above). v6's [flow.md](flow.md) called Learn and adjust "the loop's only point" that looks across an epic. v7's docs say the same ("this is the check no single story review performs"). v7 adds planning-time ordering ([v7-sofia.md](v7-sofia.md)) but no mid-epic cross-story review by default. The 7.2 trace step checks requirement coverage, and Experiment 27 found it passes two unordered stories on the same code, so it doesn't fill this gap. At 7.3 what's left is Amelia's review of an orchestrated epic, or a `bmad-code-review` over the range, and neither raised B1 in the lab. [V-lab, Experiment 28]
- **Speed over gating at the story boundary.** `built` (and `in-review`) unblocks dependents, naming a story skips the order check, and the default review is quick (`medium` at 7.3). All three favor flow. A cross-story defect like B1 has more room to ride forward, and at 7.3 no retrospective code review waits at the end.
- **The done step is a manual habit.** A team that never tells Sofia "mark done" still gets retrospectives (`built` counts), so v6's split-status trap is gone. But the board's view of acceptance is only as good as that habit.

## Not yet checked

- The Clarify pages (`docs/clarify/clarify-the-idea.md`), the scenarios pages, and `walk-through-three-routes.md` (reworked in 7.2; its Part 3 follows every activity once). [?]
- Any of this run end to end on 7.x. [?]

---

??? info "About this page"

    > **Updated for 7.3.0 on 2026-12-24 (P64).** The four quotes that changed at 7.3 now carry their 7.3 wording beside the 7.2.1 text: build size, a growing story, naming a story, deferred follow-ups. The build activity runs through Amelia ([v7-amelia.md](v7-amelia.md)). The 7.3 retrospective was read the same day (P69; the box under "Learn and adjust"). **Corrected 2026-12-26 (P70):** the skills in the activities table, the docs' disagreement about the retrospective, and Experiment 28's result.

    *Describes BMAD-METHOD **v7.2.1** (tag `v7.2.1`, worktree `labs\BMAD-METHOD-v7.2.1`). First written at 7.1.0 on 2026-12-03 and brought to 7.2.1 on 2026-12-20. Sources, listed in `../sources.md`:*

    - *P48 (7.1.0) and P56 (7.2.1): `docs/start/how-bmad-works.md`, `docs/plan/plan-the-work.md`, `docs/build/build-and-verify.md`, `docs/learn/learn-and-adjust.md`, `docs/plan/plan-inside-an-organization.md`*
    - *P56 only: `docs/learn/finish-an-epic.md`, and the finished-ticket rule in `bmad-retrospective`'s `acceptance-verdict.md`*

    *At 7.2.1 all six docs were read in full and diffed against 7.1.0. A claim citing only P48 was checked against that diff and still holds. Every quote was looked up again at 7.2.1 by script.*

    *Cross-references to P45 and P46 via [v7-sofia.md](v7-sofia.md) and [v7-build.md](v7-build.md). The trace result is Experiment 27 in [lab-log.md](lab-log.md), scripts only. Tags: [V] traced to those files, [I] inferred, [?] unchecked. No lab has run the 7.x flow end to end. Second v7 page (Carl's 2026-12-01 decision: v6 pages kept, v7 pages beside them). Reviewed by Carl 2026-12-26.*
