# v7: The Flow, Idea to Done

The v7 counterpart of [flow.md](flow.md). The v6 page stays as it is; this page describes 7.1.0.

!!! tip "TL;DR"
    v7 keeps v6's four stages (Clarify, Plan, Build and verify, Learn and adjust) but runs each one through a named agent. The ticket replaces `SPEC.md` as the thing every session reads first. You don't memorize a sequence: ask Sofia "what's next?" and she reads the state of the ticket tree and names the next step. Work enters at the lowest level that fits (story, epic, initiative, program). Every size builds the same way, one story per build in a fresh chat, and a build stops at `built`. A person marks a story done; the retrospective and Sofia close the epic. [V, P48]

## The four stages

| Stage | Question | Ends with | Who |
|---|---|---|---|
| Clarify | Why build it, and is it worth it? | A clear intent: what should be true, what must not change, what's out | Mary (`bmad-agent-analyst`); `bmad-brainstorming`, `bmad-deep-recon`, `bmad-ingest`, `bmad-forge-idea` |
| Plan | What exactly, how, in what order? | Requirements in the ticket, shared UX or technical decisions, stories ready to build | John, Sofia, Sally, Winston |
| Build and verify | Does it work as intended? | Reviewed, tested, committed code "that a person has marked done" | Amelia (`bmad-agent-dev`); `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-walkthrough`, `bmad-qa-generate-e2e-tests` |
| Learn and adjust | What should we change? | Each finished epic reviewed with a verdict and closed; mid-flight changes routed back into the plan | Amelia (`bmad-retrospective`), then Sofia |

[V, P48 `docs/start/how-bmad-works.md` The Loop] As in v6, "the stages describe the kind of help a skill gives, rather than a mandatory checklist": a small fix enters at Build and verify. [V, P48] **[?] re-check at 7.2.1:** the docs now call them four **activities** and say "The activities are not a sequence." The sentence quoted here is gone; the point is the same.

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

*Drawn from P48; not a BMAD diagram.*

## Where you start

The docs' route table, condensed [V, P48 `how-bmad-works.md` Pick a Route]:

- **An obvious low-risk edit:** no BMAD skill.
- **One clear, self-contained change or small app:** `bmad-build` directly.
- **A clear idea with several connected parts:** Sofia sizes it and writes the initiative or epic.
- **A feature several people must agree on:** John's PRD first.
- **Code that works but has no written decisions:** the existing-codebase route.
- **Raw notes or doubts it's worth building:** Clarify.
- **A plan already written:** ask Sofia "what's next?"
- **A finished epic, or a change mid-flight:** Learn and adjust.

Running `bmad` and describing what you have "follows the same routes and recommends the smallest one that fits". [V, P48]

## Plan: follow the state, not a sequence

"The next step always follows from what is already written in your project folder." The states in order [V, P48 `docs/plan/plan-the-work.md` Follow the Plan's State]:

1. No plan yet → Sofia writes the spec (or John's PRD first, when several people must agree on the product).
2. Open questions or assumptions in the spec → Sofia walks them with you.
3. Not yet broken into epics → Sofia splits the initiative.
4. The interface matters, or epics share technical decisions → Sally and Winston, then Sofia attaches their files.
5. An epic is still an outline → **epic inception**: Sofia expands it just in time, offers an epic PRD, UX or architecture, and settles what its stories must agree on.
6. A refined epic has no stories → Sofia slices it and writes the Refined Story files.
7. Stories ready → build them, one session each.

**Epic inception is just in time.** Only the epic about to be built gets detailed; "later epics stay thin". [V, P48 `how-bmad-works.md` Key Terms] **Document order:** UX before architecture. Shared architecture usually runs after Sofia slices, because Winston reads the epic boundaries. On an existing codebase you plan to keep, run architecture *before* slicing so Winston records decisions already in the code. [V, P48 `plan-the-work.md` Choose How Much to Write] Most projects need only Sofia's spec and its epics. Add a PRD, UX or shared architecture only "when it answers a real question the work raises". [V, P48]

How Sofia writes and slices is on [v7-sofia.md](v7-sofia.md).

## Build and verify

- **Every size builds the same way:** "one build per story", in a fresh chat, with a clean working tree. A build session is about "500 changed lines, excluding tests, in a handful of files". Larger work "repeats the loop instead of switching to a different delivery process". [V, P48 `how-bmad-works.md` Size and Stakes; `build-and-verify.md`]
- **Plan statuses:** `draft` → `ready-for-dev` → `in-progress` → `in-review` → `built`. The build commits locally and never pushes without permission. [V, P48 `build-and-verify.md`]
- **Review depth:** a quick self-review by default. For production changes the docs say to ask for thorough review, run `bmad-code-review` in a fresh chat, or use PR automation. [V, P48]
- **Order isn't enforced when you name a story.** "When you name a story directly, `bmad-build` builds it even if an earlier story has not finished yet." And "a story at `built` already unblocks dependent stories so work keeps moving while you review." [V, P48 `build-and-verify.md`]
- **Unattended:** build the early, foundational stories interactively, then let Amelia run the rest with `bmad-build-auto`, one story per run. `hitl` stories are skipped; checkpoints pause the loop; an unresolvable ambiguity marks the story `blocked` and leaves the repo clean. [V, P48] Detail: [loops.md](loops.md).
- **Branching:** one branch per epic is "most common", with one PR after the retrospective. Branch-per-story and parallel epics in separate worktrees also work. [V, P48]

## Learn and adjust

- **Closing an epic:** mark stories done ("Stories left at `built` already count as finished for a retrospective"), run `bmad-retrospective` in a fresh chat, decide the action items, then ask Sofia to close the epic. She runs a closure check and waits for confirmation. Closing every child never closes the parent automatically. [V, P48 `docs/learn/learn-and-adjust.md`]
- **The retrospective** reads commits, diffs, build plans and epic criteria, not chat memory. It writes `epic-<slug>-retrospective.md` with a verdict (`accepted`, `accepted-with-open-items`, `rejected`) and doesn't change ticket statuses. [V, P48]
- **A mid-flight change:** fix the upstream document first with its owner (John, Sally, Winston), then tell Sofia "this changed, what now". "Finished stories are never silently rewritten; they stay as the historical record while a new story carries the change." [V, P48] Detail: [v7-sofia.md](v7-sofia.md), REPLAN.
- **Deferred findings:** interactive builds and reviews append to `deferred-work.md`, and unattended runs record them in each plan. "Nothing turns deferred items into tickets automatically." Review them with Sofia before the next epic. [V, P48]
- **Lessons become rules:** a pitfall seen twice goes into `AGENTS.md` via `bmad-project-context`, or into a custom review lens or planning check via `bmad-customize`. [V, P48]

## Inside an organization: five sign-offs

BMAD names five checkpoints where a human decision gates the next phase: the PRFAQ verdict, PRD validation, shared architecture review, story breakdown approval, and the retrospective verdict. "Each checkpoint produces a written artifact you can attach to a ticket, PR, or governance record." Reviewers' comments go to the source document, not the copy they happened to read. [V, P48 `docs/plan/plan-inside-an-organization.md` Where Sign-Off Happens]

## Compared with v6

| | v6.12 ([flow.md](flow.md)) | v7.1.0 |
|---|---|---|
| Stages | Clarify, Plan, Build and verify, Learn and adjust | Same four, each led by named agents |
| What every session reads first | `SPEC.md` (plus a compiled epic context for epic stories) | The ticket at its level, plus linked companions |
| Planning hub | `bmad-spec` | Sofia; documents through `bmad-facilitate` |
| Sequence | Phases and skills to pick | "What's next?" from the tree's state |
| Detailing stories | Story breakdown in the spec | Epic inception, just in time; later epics stay thin |
| Done | Spec frontmatter `done` at end of build; `sprint-status.yaml` moved by `bmad-code-review` | Build stops at `built`; a person marks done through Sofia |
| Mid-flight change | `bmad-correct-course` | Sofia REPLAN, upstream owners first |
| Sign-off points | Not named as a set | Five named checkpoints, each with a written artifact |

[V on v7 cells, P48 and [v7-sofia.md](v7-sofia.md) sources; v6 cells from [flow.md](flow.md) and [build-step-by-step.md](build-step-by-step.md)]

## What this means

All [I], not lab-tested on 7.1.0:

- **The "only cross-story check" is still the retrospective.** v6's [flow.md](flow.md) called Learn and adjust "the loop's only point" that looks across an epic. v7 says the same ("this is the check no single story review performs"). It adds planning-time ordering ([v7-sofia.md](v7-sofia.md)) but no mid-epic cross-story review by default.
- **Speed over gating at the story boundary.** `built` unblocks dependents, naming a story skips the order check, and the default review is quick. All three favor flow. A cross-story defect like B1 has more room to ride forward until the retrospective unless a team runs `bmad-code-review` or a thorough review per story.
- **The done step is a manual habit.** A team that never tells Sofia "mark done" still gets retrospectives (`built` counts), so v6's split-status trap is gone. But the board's view of acceptance is only as good as that habit.

## Not yet checked

- The Clarify pages (`docs/clarify/clarify-the-idea.md`), the scenarios pages, and `walk-through-three-routes.md` (307 lines). [?]
- `docs/learn/finish-an-epic.md` in full, and how "Stories left at `built` already count as finished" squares with the retrospective rejecting any unfinished ticket (P45). These may agree if `built` counts as finished in `pending_tickets`; not checked in `tickets.py`. [?]
- Any of this run end to end on 7.1.0. [?]

---

??? info "About this page"

    > **[?] re-check at 7.2.1 (re-pinned 2026-12-12).** `how-bmad-works.md` was rewritten around "four activities", and the other flow docs had small edits. Two to fold in: the test for planning first is now "more than one story", not "more than one coding session"; and a mid-flight change that breaks a document goes to John, Sally, then Winston before Sofia finishes the replan. The retrospective now runs `tickets.py trace` to find dropped requirements. Affected claims are marked, not rewritten.

    *Describes BMAD-METHOD **v7.1.0** (tag `v7.1.0`, worktree `labs\BMAD-METHOD-v7.1.0`). Source P48 in `../sources.md`:*

    - *`docs/start/how-bmad-works.md`*
    - *`docs/plan/plan-the-work.md`*
    - *`docs/build/build-and-verify.md`*
    - *`docs/learn/learn-and-adjust.md`*
    - *`docs/plan/plan-inside-an-organization.md` (Where Sign-Off Happens, and the mid-flight change steps)*

    *Cross-references to P45 and P46 via [v7-sofia.md](v7-sofia.md) and [v7-build.md](v7-build.md) (the P45 section moved there from [build-step-by-step.md](build-step-by-step.md) on 2026-12-03). Tags: [V] traced to those files, [I] inferred, [?] unchecked. No lab has run 7.1.0. Second v7 page (Carl's 2026-12-01 decision: v6 pages kept, v7 pages beside them). Drafted 2026-12-03 with Carl present; not yet reviewed.*
