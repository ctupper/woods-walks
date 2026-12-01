# `bmad-build` Step by Step

This page is the mechanism behind the "Build and verify" stage in [flow.md](flow.md). That page says what `bmad-build` does. This one says how the skill is put together.

!!! tip "TL;DR"
    `bmad-build` runs as a step-file workflow: clarify and route, plan, implement, review, present. It picks `oneshot` (small, no intent gaps, nothing irreversible) or `dispatch` (a full spec, subagent implementation, three independent reviewers) based on three facts it writes down about the request, not a guess. Every review finding gets a human-assignable verdict and a fixed routing (fix now, ask the human, or defer) — nothing is silently dropped or silently applied. It halts for a human at specific, named points (dirty tree, open questions, approval, an ambiguous edge case, a loop past 5 tries) and never pushes code on its own.

## How it starts

- `SKILL.md` is only a launcher. It runs `uv run ... _bmad/scripts/render_skill.py` once, which renders the skill's templates with the `customize.toml` values and prints the path of a rendered `workflow.md`. If `uv` is missing it halts. [V, P18]
- **The release `SKILL.md` takes no route or review arguments.** It runs the launcher and follows the rendered workflow. (The clone added `--set workflow.route` / `workflow.review`.) [V, P18r]
- `workflow.md` is a step-file workflow: read one step file at a time, in order, and halt at checkpoints for the human. Steps carry state in the spec's frontmatter. [V, P18]
- Goal stated there: "Turn user intent into a hardened, reviewable artifact." [V, P18]

## Two standards the whole run is judged against

- **Ready for Development:** every task has a file path and action, ordered by dependency, acceptance criteria in Given/When/Then, no placeholders or TBDs, no unresolved gaps or contradictions. [V, P18]
- **Scope:** one user-facing goal, 900 to 1600 tokens. "Neither limit is a gate"; both are proposals the user can override. Multi-goal means two or more independently shippable deliverables. [V, P18] [?] re-check: the template section below gives a 900 to 1300 target with 1600 as the flag point; whether "900 to 1600" here is the workflow's own wording or a merge of the two is unverified against the tag.

## The steps

| Step | What it does | Human checkpoint |
|---|---|---|
| 1 Clarify and route | Resolves state: explicit spec path, else recent conversation, else scans for active specs and asks. Loads planning artifacts (an epic-story gets a cached `epic-<N>-context.md`, compiled by a subagent if stale). Halts if the git tree is dirty. Multi-goal check; splits go to `deferred-work.md`. Picks the spec filename. | Dirty tree; multiple goals; which spec to resume |
| 2 Plan | Investigates the codebase, writing findings into the spec's Code Map. Chooses route. Fills the spec template, self-reviews against Ready for Development. Open Questions must be answered by the human. | Open Questions; token-count split; **Checkpoint 1: approve** |
| 3 Implement | Records `baseline_commit`, sets status `in-progress`, dispatches implementation to a subagent (or does it directly if none). Stages the diff to a temp file and reads it ("judge against the diff, not against the implementation subagent's report"). Verifies every task in the spec is done and every acceptance criterion is satisfied, ticking tasks `[x]`. Audits the I/O & Edge-Case Matrix: every row needs a test that actually ran and passed. [V, P18r] | Only if a matrix row is ambiguous |
| 4 Review | Sets status `in-review`. Runs review lenses as parallel subagents against the diff file. Triage, then route findings. | Loopbacks, or after 5 loops |
| 5 Present | Sets status `done`, makes a **local commit** if the tree is dirty, prints a one or two sentence summary, offers PR or walkthrough. Never pushes. | None |

All [V, P18]. Step 1 and 2 check `status` frontmatter (`draft`, `ready-for-dev`, `in-progress`, `in-review`, `done`) so a run can resume mid-way. [V, P18]

## Route choice: oneshot vs dispatch

At the release, step 2 investigates the codebase, then "writes down three facts about the plan, as it is now, not as a guess": [V, P18r]

- **Intent gaps:** things the request does not say, the code cannot settle, and the user would notice in the result. Only the human can answer these. Choices the user would not notice are the skill's to decide and record.
- **Irreversibles:** migrations, data deletion or mutation, external side effects, deploy or config triggers.
- **Footprint:** files to change, and anything new that other code will call or depend on.

**No intent gaps, nothing irreversible, and a small change: `route: oneshot`.** The skill writes a minimal spec (frontmatter, Intent inside the frozen block, Implementation Notes; every other section deleted), sets status `in-progress`, and goes straight to `step-oneshot.md`: implement in the same session, review, classify, present. **Otherwise the full spec is written and `route: dispatch`**: Code Map, Open Questions, tasks, and the step 3 subagent handoff. [V, P18r]

- This is exactly the docs' "three checks: intent gaps, irreversible actions, footprint" ([flow.md](flow.md)). Experiment 2 took the dispatch path and left `route: dispatch` in its spec. [V, P18r; V-lab]
- A oneshot run that discovers something step 2 missed stops and replans: the request left out something the user would notice, it needs something irreversible, or the change is growing beyond the plan. It records the trigger in Implementation Notes, restores Code Map and Open Questions, sets `route: dispatch` and `status: draft`, and returns to step 2 step 6. [V, P18r]
- The clone replaced this gate with `route` and `review` settings and a line-count estimate ("100 lines or fewer: oneshot"); that is not in the release. [V, clone `customize.toml`]

## Review: the part with the most machinery

- Review layers run as subagents at the same model level as the session, launched together and awaited in the same turn. At the release there is no quick/thorough choice: the **dispatch** route runs `workflow.review_layers` (three layers), and the **oneshot** route runs `workflow.oneshot_review_layers` (**Blind Hunter only**). [V, P18r]
- Reviewers' own severity ratings are discarded. The main session verifies each finding at the cited location and gives exactly one verdict: `high`, `medium`, `low`, `false`, or `maybe-false`. Every finding gets a row in a `## Review Triage Log` in the spec; none may be dropped. [V, P18]
- Survivors are grouped by shared root cause and routed to one of four categories: **intent_gap** (frozen intent incomplete; revert code, ask the human, re-plan), **bad_spec** (the spec should have prevented it; revert, amend the non-frozen sections, log it in `## Spec Change Log`, re-implement), **patch** (trivial fix; send back to the same implementer subagent), **defer** (pre-existing; append to `deferred-work.md`). [V, P18]
- Loopbacks are capped: `review_loop_iteration` above 5 halts and escalates to the human. [V, P18]
- Two guard rules: a finding whose fix would edit this build's spec is rejected, and a finding whose fix edits agent-context files (CLAUDE.md, AGENTS.md) is deferred. [V, P18]
- Without subagents, the workflow writes each lens's full prompt to a file and halts, asking the human to run it in a separate session (ideally a different LLM) and paste the findings back. [V, P18]
- **Two gaps in this mechanism, found by running a real epic through it and then retrospecting on the result (Experiment 5i):**
  - A `false` verdict has no expiry. Triage renders `false` from what is true *right now*; nothing records the condition a "no path does X" refutation depends on, so a later story that introduces path X has no prompt to revisit an earlier story's `false`. Observed: story 1 verdicted a duplicate-id finding `false` on "no path creates duplicates" (true then); story 2 re-cited that verdict by reference rather than re-deriving it; story 4 introduced the first path that deletes, and the original premise was already false by the time anyone re-checked. [V-lab, [lab-log.md](lab-log.md)]
  - `bad_spec` routing logs to `## Spec Change Log` only when observable behavior changes — a triage decision that changes a frozen bullet's *stated mechanism* while producing the same output (the exact case is documented, not what actually runs) leaves no record at all, because "changes no matrix row" reads as nothing to log. Observed: a triage row changed a frozen boundary from checking a tag after lowercasing to checking it on raw input (correctly, to reject Unicode confusables); the frozen text, the spec, and the eventual commit message all still describe the old order, three artifacts out of sync with the one comment that's right. [V-lab, [lab-log.md](lab-log.md)]

## The review layers (what each subagent is told)

Definitions live in `customize.toml` and `review-prompts/`. [V, P18r]

| Route | Layers |
|---|---|
| oneshot | **Blind Hunter** only. |
| dispatch | **Blind Hunter**, **Edge Case Hunter**, **Verification Gap Reviewer**, run together. |

- **Blind Hunter:** sees only the diff, no spec. Told to look for what is missing, with a finding floor N = min(floor(sqrt(kB)+1), 10) from diff size, and not to stop at zero findings. [V, P18r; the first-pass text came from the clone and matches]
- **Edge Case Hunter:** a "pure path tracer" that lists only unhandled branches; reads the spec's claims only after tracing, then tests each claim ("exactly as X does") against the code. Adds a deletion check when code was removed. [V, P18r]
- **Verification Gap Reviewer:** asks whether the changed behavior could break without any test failing (regression gap, missing-adoption gap, broken-verification gap); must read a test before claiming what it covers. Its gap findings arrive pre-verified. [V, P18r]
- There is no Intent Alignment or Quick layer at the release. Those are clone-only. `bmad-code-review` (a separate skill) adds an Acceptance Auditor when a spec exists. [V, P18r; V-lab]
- Every layer is told it is the reviewer: no skills, no sub-subagents, return findings as text. Layers report no severity; the main session assigns verdicts (see above). [V, P18r]
- Information is withheld on purpose: Blind Hunter never sees the spec, the Edge Case Hunter sees the claims last, and the spec is "the change's own account of itself," testimony not evidence. [V, P18r] Intent: prevent reviewers from inheriting the author's assumptions. [I]
- Layers are overridable: `instruction` can run anything (an external reviewer via bash), an empty `instruction` disables a layer, a new `id` appends. [V, P18r]

## The spec file (template)

`spec-template.md` sets the artifact `bmad-build` writes and updates. [V, P18]

- **Frontmatter (release):** title, `type` (feature, bugfix, refactor, chore), date, `status`, `route` (`oneshot` or `dispatch`), `review_loop_iteration`, optional `context:` list of project docs the implementer loads itself. (The clone added `route_source`, `review`, `review_source`, `lenses_ran`.) [V, P18r]
- **Human-owned (frozen after approval):** Intent (Problem, Approach), Boundaries and Constraints (Always / Never), an I/O and Edge-Case Matrix.
- **Agent-owned:** Code Map, Tasks and Acceptance (file, action, rationale; Given/When/Then), Implementation Notes (append-only), Spec Change Log (append-only, filled on bad_spec loopbacks), Review Triage Log (append-only, every pass), Design Notes, Verification (commands with expected results).
- Target size 900 to 1300 tokens; over 1600 is flagged as context-rot risk. Oneshot specs drop Boundaries, Matrix, Code Map, Tasks, and Design Notes. "Never over-specify how" (boundaries and examples instead). [V, P18]
- **Implementation Notes can go stale the moment review patches land, with nothing to catch it (Experiment 5i).** The template says Implementation Notes is agent-owned and append-only, but nothing requires a second write after the review loop finishes. Observed across a four-story epic: two stories' Implementation Notes quoted test counts that were already wrong by the time review patched in more tests (off by 2 and by 1), while the corresponding commit *messages*, written after review, had the correct counts the whole time. The artifact meant for the next story's Code Map to read is the one surface that doesn't get a second pass. [V-lab, [lab-log.md](lab-log.md)]
- **A review pass that discovers a better test shape has no mechanism to propose it for stories already closed.** Observed: a reviewer on the fourth story of an epic invented a mutation-guard assertion (capture the pre-call array, assert it untouched after) that would have caught the same class of bug in the first two stories, neither of which had it. Verified by mutation testing during a later retrospective: rewriting an earlier story's function to mutate in place still passed its full test suite. The gap is structural, not a one-off miss — nothing in the review loop generates a backfill task across already-`done` stories when a later one finds a stronger check. [V-lab, [lab-log.md](lab-log.md)]
- **A deferred defect can end up pinned by a test as if it were intended.** In the tags epic, the `nextId` id-reuse bug was deferred and also covered by a test asserting the reissue happens, with no marker saying "this documents a known defect, not the contract." Whoever fixes the bug must first find and invert that test. The deferral mechanism (`deferred-work.md`) and the test suite do not reference each other. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, finding A7]
- **A testable spec line can be asserted nowhere, and no review layer notices across stories.** `SPEC.md` said the epic introduces "three distinct new error codes." The codes appear 25 times in the tests, always as an individual expected value, never compared to each other; a refactor collapsing two of them would pass all 61 tests. The Verification Gap Reviewer runs per story, and each story introduced one code, so no single review saw the spec line as unverified. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, finding B7]

## The frozen block

Everything inside `<frozen-after-approval>` in the spec is locked after approval. Only the human changes it. Implementation, review, and patching must not edit it. [V, P18] This is how BMAD keeps intent from drifting as code is re-derived. [I]

- **The frozen-Never rule has no escape hatch for cross-story cleanup, observed to cost real findings (Experiment 5i).** A story's Never clause bars touching any earlier story's code; three consecutive stories in one epic independently found the same duplication and rejected fixing it for that exact reason. Each rejection was locally correct — extracting a shared helper really would have edited a prior story's frozen code — and the aggregate result was duplication every reviewer saw and none could act on. Nothing in the workflow schedules a cross-story refactor slice at the end of a spec to absorb exactly this kind of finding. [V-lab, [lab-log.md](lab-log.md)]
- **The freeze covers a story's own spec, not the code it shipped (Experiment 9/9b).** When a later change was made inside the same spec, `bmad-spec` flagged the earlier story's now-false frozen lines and edited them only when the human said to, leaving that story's review log untouched as history. When the same change came from a *second* epic with its own spec folder, nothing consulted the first epic's frozen story at all: the new spec recorded the override only on its own side, and `bmad-build` (oneshot route, review included) widened the frozen validation rule and flipped two tests the first epic had shipped, with no mention of the frozen block. The first epic's `SPEC.md` and story file were left stating the old rule. [V-lab, [lab-log.md](lab-log.md)] So a frozen block keeps a story's intent from drifting during its own spec's workflow; it does not stop another epic from changing that story's code. [I]

## Where a human is pulled in

Partial answer to the STATE.md open question "where does a human get pulled in" (from the files, not a run). From the step files: dirty git tree, choosing among multiple goals, choosing among active specs, Open Questions, token count over 1600, Checkpoint 1 approval, an ambiguous matrix row, an intent_gap finding, a loopback past 5, missing subagents for review. [V, P18] Everything else runs without asking. [I]

## Overlap with lab findings

Seven things a real build run showed that the step files alone don't say, each collapsed by default.

??? note "A user rule can override BMAD's default commit step, every time, not just once"
    Experiment 2 ran this workflow and logged that the commit step did not happen because of Carl's global confirm-before-committing rule. Step 5 says to commit locally when the tree is dirty, so that is a real conflict between a user rule and BMAD's default. [V-lab, [lab-log.md](lab-log.md); V, P18] **Confirmed again on every story of a four-story epic (Experiment 5h):** the presentation step said each time it would normally commit, and correctly attributed skipping it to the standing rule rather than silently doing nothing. Commits happened afterward as a separate human action, never as part of the workflow. [V-lab]

??? note "The dirty-tree checkpoint fires with an unscripted question, not boilerplate"
    Story 2 of Experiment 5h halted at step 1 because story 1's work was uncommitted, and rather than a fixed message it reasoned through the options itself (commit first, build on the mixed diff, or branch/stash) and asked which the human wanted. The workflow gives step 1 no set wording for this case; the question was the model's own judgment, not a template. [V-lab]

??? note "A review finding raised and rejected three separate times was self-flagged"
    Across Experiment 5h's stories 1 to 3, three independent review passes each raised the same finding (a note with a non-array `tags` field would substring-match a filter) and it was rejected each time on the same grounds. On the third occurrence the build told the human, unprompted, that being raised three times independently made this "the most likely place my reasoning is wrong" — noticing its own repeated dismissal and surfacing that as a signal, rather than just repeating the dismissal a fourth time. Not seen in Experiments 2 or 3, where review variance existed but nothing flagged a pattern in its own verdicts. [V-lab]

??? note "A deferred finding was verified empirically before being filed, with a runnable repro"
    Story 4's `deferred-work.md` entry (the `nextId` id-reuse issue predicted as early as story 1's Design Notes) states the reproduction steps directly: create three notes, remove the highest-numbered one, add a new note, and the new note's id resolves an old lookup to the wrong record. It was correctly left deferred rather than fixed, because the frozen spec's Never clause barred changing `nextId` inside that story. [V-lab]

??? note "Whether a finding gets routed to patch or HALT depends on what documented context exists to weigh it against"
    The same id-reuse bug, found by the same reviewer type, was a quiet `deferred-work.md` note with no `AGENTS.md` present and a routed `HALT` once one existed pinning the store's exact shape — the triage log named the pinned contract as the reason the fix was non-trivial. Context that exists to be checked against is what turns "deferrable" into "ask the human." (Experiment 4b) [V-lab]

??? note "An interrupted build resumes cleanly from its status field"
    In Experiment 5h, a run killed by a too-short timeout during story 3's review step left implementation and tests done and the spec at `status: in-review`. Re-invoking `bmad-build` picked up at review with no rework, as the step files' status checks promise ("so a run can resume mid-way", above). [V-lab]

??? note "Headless claude -p does spawn both implementation and review subagents, when given explicit permission"
    Step 1's "ask once for the whole workflow run" subagent gate fired mid-build in Experiment 5h (dispatch route); once answered yes, review ran three parallel layers and the presentation step's findings distinguish reviewer-found issues from the main session's own triage, consistent with independent subagents rather than one session role-playing several. [V-lab; answers the STATE.md open question "which skills actually spawn subagents" for `bmad-build`, other skills untested]

## Epic context and sprint status (P39, added unattended 2026-10-18)

*Read at tag `v6.12.1`; `bmad-build` has no diff between 6.12.0 and 6.12.1, so this holds for both.*

**When step 1 decides the work is an epic story** (by reasoning over the intent, the artifact listing, and the epics file: "Do not rely on filename patterns or regex"), it loads a cached `epic-<N>-context.md` from the implementation-artifacts folder instead of the planning docs. The cache counts as valid if it exists, is non-empty, starts with `# Epic <N> Context:`, and no file in the planning-artifacts folder is newer. If it's valid, **the raw PRD, architecture, and UX docs are not loaded at all.** Otherwise a subagent compiles a new one (inline if the runtime can't spawn subagents, naming Copilot, Codex, local Ollama, older Claude), and the build halts if the result fails the header check. [V, P39 `step-01-clarify-and-route.md`]

The compiler's rules: Goal and story titles always; requirements, technical decisions, UX patterns, cross-story dependencies only if relevant, otherwise omitted. "Scope aggressively ... When in doubt, leave it out." Describe constraints by purpose, never by source section; no verbatim quotes; nothing derivable from the code; 800 to 1500 tokens; never invent. A missing epic writes nothing and reports; missing planning docs still produce Goal and Stories with the gap noted. [V, P39 `compile-epic-context.md`]

**Continuity between stories** comes from one place: the most recent `done` spec in the same epic with a lower story number. Its Code Map, Design Notes, Spec Change Log, and task list feed step 2's planning. An `in-review` predecessor is offered, not loaded silently. [V, P39]

**`sync-sprint-status.md`** is five lines: set the story's status in `sprint-status.yaml` (to `in-progress` at implement, `review` at present), never move it backwards, bump the parent epic from `backlog` to `in-progress`, update `last_updated`, keep comments. It runs only when a story key is set and the file exists. [V, P39] **The two status records end in different places:** `bmad-build` sets the story *spec's* frontmatter to `done` at the end (step 5, and the oneshot route), but it moves the story in `sprint-status.yaml` only as far as `review`. [V, `step-05-present.md` line 15, `step-oneshot.md` line 76, and the four `sync-sprint-status` call sites] Moving `sprint-status.yaml` to `done` is left to something else; which skill does that was not traced. [?] *(Corrected 2026-10-18 by a claim-check pass: the first version said `bmad-build` never sets `done`.)* → Later, same day (traced from an Antigravity review, checked against the tag): **standalone `bmad-code-review` is what sets it.** When every `decision-needed` and `patch` finding is resolved and no high/medium finding remains, it sets the story's status and `development_status[{story_key}]` to `done`; otherwise to `in-progress`. [V, `bmad-code-review/steps/step-04-present.md` §6] That fits the official Phase 4 chain since 6.11.0, `bmad-sprint-planning → bmad-build → bmad-code-review`. [V, P42 CHANGELOG v6.11.0] **The consequence if a team skips the separate review because `bmad-build` already reviewed:** the story spec says `done`, `sprint-status.yaml` says `review`, and `bmad-retrospective` reads the latter. Its `sprint_status.py` lists every story not at `done` as pending; interactively it asks whether to retro an unfinished epic, headless it proceeds and records the list, and either way the machine verdict is **rejected** when any story is unfinished (a human may override interactively). [V, `bmad-retrospective/SKILL.md` line 57, `scripts/sprint_status.py` `pending_stories`] So in sprint mode, `bmad-build`'s own review does not close a story as far as the tracker and the retrospective are concerned; the second review pass does. [I] Not lab-tested: the lab epics never had a `sprint-status.yaml`.

What this means, inferred and not lab-tested (no lab build has gone through this path: the tags epic was a `bmad-spec` stories-mode epic with no `epics.md` or `sprint-status.yaml`, and no `epic-*-context.md` exists in any lab folder) [V-lab on absence]:

- **A build on an epic story sees a ≤1500-token summary of the planning docs, not the docs.** Anything the compiler judged irrelevant, such as an architecture decision it didn't connect to this epic, doesn't reach the build. The architecture spine's decisions (for example, Experiment 11's parity-oracle ADs) would arrive distilled. [I]
- **The cache's header says "Edit freely", but a hand edit survives only until any planning file gets a newer timestamp,** at which point the file is silently recompiled. The validity check is timestamps, so a checkout or sync that touches a planning file triggers recompilation even with no real change. This is the same kind of drift as `SPEC.md` vs the memlog (Experiment 5d). [I]
- **Continuity reaches back one story.** Story 4 inherits story 3's Spec Change Log, not story 1's. That fits the cross-story findings in [systemic-findings.md](systemic-findings.md): a story-1 decision (like the A1 `nextId` verdict) arrives later only if each story in between carried it forward. [I]

→ **Later, Experiment 23 (2026-11-08) ran this path on a toy, four stories across two epics** [V-lab, [lab log](lab-log.md#experiment-23-does-the-compiled-epic-context-keep-a-late-decision)]:

- A subagent compiled each epic's context, at about 900 to 1,150 tokens. A decision planted only in the architecture doc came through concrete, with its reasons, in the epic that needed it, and was correctly left out of the other. Later-release decisions shrank to one line. Caveat: that decision had its own epic and was also in the acceptance criteria, so this was the easy case. Experiment 24 took up the harder case.
- On cache hits the main agent read neither the PRD nor the architecture doc. The run that compiled Epic 2 read both anyway after compiling, and a review subagent read the architecture doc on a cache-hit story. "Not loaded" holds for the main agent's planning on a cache hit, and no further.
- A build that changed `epics.md` also edited the cached context, so its timestamp stayed newer and the next stories reused it instead of recompiling.

→ **Later, Experiment 24 (2026-11-08) compiled one broad epic six times** [V-lab, [lab log](lab-log.md#experiment-24-does-a-late-decision-survive-in-a-broad-epic)]: the export format, needed only by the last stories, came through concrete in 6 of 6, including 3 of 3 where the architecture doc was its only source. On this toy the compiler goes to the source, so the decision doesn't depend on `epics.md` repeating it. Caveat: the planning docs are small enough that the token target never forced a choice, so behavior on a large planning set is still untested.

## Epic context at 7.1.0: no compiler, the ticket is the context (P45, added 2026-12-01)

*Read at tag `v7.1.0`. Everything in the section above is 6.12.x.*

**The compiled `epic-<N>-context.md` is gone.** `bmad-build` at 7.1.0 has no `compile-epic-context.md` or `sync-sprint-status.md`, and no 800 to 1,500 token target. [V, P45 `skills/method/bmad-build/` file list] For a ticket from the tree, step 1 resolves it with `tickets.py find`, reads the story file (or the entry's fields) **and the epic file in full**, and treats them as the intent. "Do not re-read `sources:` (the ticket already distills them)." It then reads "the `References` and `companions:` relevant to this change (such as UX `DESIGN.md`, `EXPERIENCE.md`, mockups, and architecture contracts)", and follows `parent:` only when the epic defers something upward. [V, P45 `step-01-clarify-and-route.md` lines 49–51]

**The distilling moved to planning time, into the ticket.** Sofia's template says an epic file holds "only the reconciled contract": Outcome, concise `R<n>`, `C<n>`, `Done when`, Boundaries, typed References and Notes. "Full PRD prose, journeys, seed lots, ADs, and UX mockups stay backlinked in `companions:` or `sources:`, never copied in." [V, P45 `bmad-agent-po/assets/ticket-template.md` line 19] By default, Refined Story files with Given/When/Then criteria citing epic `R<m>` are written at epic inception. [V, P45 same file, line 20]

**Continuity now follows declared dependencies, not story order.** At 6.12.x, the build read the most recent `done` lower-numbered spec. At 7.1.0, it reads the plans of the story's `after` ids that are plain numbers, meaning entries in the same epic, and takes their Code Map, Design Notes, Plan Change Log and task list. A ref like `1.5` points to another epic and isn't loaded. [V, P45 step-01 line 61] There's a second, explicit channel: when a build "leaves something a later ticket of the same epic must act on", it adds one line with `tickets.py note` and tells the user. That's the only ticket write a build may make: "Never write to a ticket file, and never run `pull` or `mark`." [V, P45 step-01 line 53]

**Status has one owner.** No sprint-status file exists to drift. The build leaves the plan at `built`. `bmad-code-review` will "never change a plan's `status` … only the user marks a ticket done", and in the repo store that's done through Sofia with `tickets.py mark`. [V, P45 `bmad-code-review/step-05-present.md` line 10; `bmad-agent-po` `board.md` line 54] The retrospective still rejects an epic with any unfinished ticket. [V, P45 `bmad-retrospective/references/acceptance-verdict.md` lines 40–42] So the 6.12.x split, where the spec said `done` but `sprint-status.yaml` said `review`, can't happen. The cost is a manual "mark done" step per story. [I]

What this changes, inferred and not lab-tested:

- **The compiled-context risk is replaced by a linking risk.** At 6.12.x, an architecture decision could be dropped by the compiler's relevance cut, and Experiments 23 and 24 found it wasn't on small toys. At 7.1.0, a decision (AD) reaches the build only if Sofia linked its document in the epic's `companions:` or References, and the build then judges it "relevant to this change". An AD in a `sources:` document that never made it into the ticket's contract isn't re-read. [I]
- **The planned "large planning-set test" needs a new shape.** It was built to force the 800 to 1,500 token target to drop material, and v7 has no target. The equivalent v7 test is a planted decision living only in a source document, checked twice: does Sofia carry it into the epic contract or link it, and does the build load it? [I]
- **Continuity can skip stories.** A story with no `after` on its predecessor gets no earlier plan at all, even within the epic. A story-1 decision reaches story 4 only if `after` chains or `tickets.py note` lines carry it. That's narrower than 6.12.x's "one story back" when dependencies aren't declared, and wider when they are. Combined with `built` unblocking downstream stories ([v7-preview.md](v7-preview.md), "How the preview held up"), the cross-story B1 window depends on how carefully `after` is declared. [I]
- **Experiments 23 and 24 are 6.12.x-only.** They tested a mechanism v7 removed. [I]

→ **Later, same day: Sofia's side** (P46, her `spec.md`, `slice.md`, `validate-checks.md` at 7.1.0). Several written rules aim at the linking risk and the cross-story inference above:

- **Which list a document goes in is fixed by its role.** Upstream intent inputs go in `sources:`. "Downstream build or verification contracts (`prd-*`, `DESIGN.md`, `EXPERIENCE.md`, `arch-*`, `contract.yaml`, test docs) go in `companions:`". A PRD used both ways sits in both lists. [V, P46 `spec.md` Companions] So an architecture document is a companion by rule, and the build reads the relevant companions. The risk narrows to a decision that lives only in an intent input (a brief, notes, a transcript). [I]
- **Spec Law 7: "Every load-bearing source claim lands in the ticket or a companion."** "Load-bearing" means a downstream consumer "would change a decision without it". Rules and invariants become Constraints lines. [V, P46 `spec.md` Spec Law, Load-bearing, The Operation] That's the rule the planned v7 test would check. Whether Sofia keeps to it on a large input is the open question. [?]
- **Stories must cite the contracts.** "Every UI-bearing entry cites every UX artifact that exists for the epic … plus any relevant `arch-epic` / `contract.yaml` / `AD-n` anchors, even when the epic's `References` already links the companion folder." At epic inception, Sofia opens "every referenced file to confirm paths and `#section` anchors resolve". [V, P46 `slice.md` Epic into stories] The UX half is a mandatory check, the architecture half is "relevant" only. [V, P46 `validate-checks.md` Set; I on the asymmetry]
- **Stories that share code are ordered.** "Stories touching the same code form one ordered lane." The Dependencies check: "items with no dependency path share no code, config, schema, or setup; else add an `after` or merge them". Before slicing an existing codebase, Sofia reads "enough code to see which stories would touch the same code". [V, P46 `slice.md`, `validate-checks.md` Dependencies] **This answers part of the "continuity can skip stories" inference above.** Stories that touch the same code should already have an `after` chain, so the build loads the earlier plans. The gap left is stories whose code overlap Sofia didn't see at planning time, which is exactly the B1 case (an aliasing bug that only shows up across stories). [I]
- **Decisions several epics share get one home**: an architecture spine section, or a `hitl` story in the opening epic that the others wait on. [V, P46 `validate-checks.md` Tree; `slice.md` Initiative into epics]
- **No size limit on the ticket.** A container ticket holds only the reconciled contract, plus a rule that "every sentence … carries load-bearing content". No token figure appears. [V, P46 `spec.md`; `ticket-template.md` line 19]
- **Specialists are offered, at stakes.** At "real stakes" (internal, launch, regulated), a UI-bearing epic without `ux-*` or a shared-contract epic without `arch-*` triggers an unprompted offer of Sally or Winston in a fresh chat. At "hobby or personal stakes", Sofia skips those offers. [V, P46 `slice.md` Refining an epic] **Lab note:** a toy described as a hobby gets the lighter path, so the v7 test should state internal stakes. [I]

## Not yet checked

- v7.1.0: `step-02-plan.md` in full, and whether `bmad-build-auto` loads context the same way. [?] ~~Sofia's slicing steps~~ read 2026-12-01 (P46).
- Whether Sofia honors Spec Law 7 on a large input, and whether the build actually opens a story's `AD-n` references. Lab only. [?]
- ~~`compile-epic-context.md` and `sync-sprint-status.md`~~ read 2026-10-18 (section above, P39). ~~The epic-story path itself never run in a lab.~~ Run in Experiment 23 (2026-11-08). [?] The second half of the Edge Case Hunter and Verification Gap prompts (output formats). [?]

??? info "What the clone changed (superseded — kept for the record, not needed to understand the release)"
    Method: `diff -r --strip-trailing-cr` of a fresh `npx bmad-method install` (`labs\lab3-review\.claude\skills`) against `labs\BMAD-METHOD\skills` at `f033e70`. The installer writes CRLF, so a plain diff shows every file as changed; normalizing that leaves the real differences. [V-lab]

    | Skill | Real differences | Effect on the wiki |
    |---|---|---|
    | `bmad-build` | 16 files. Installed: `route` is `oneshot` or `dispatch`, chosen by a route gate in step 2 on three facts (intent gaps, irreversibles, footprint); review is a single `review_layers` list of three layers; no route/review invocation arguments. Clone: `oneshot`/`full`, `route` and `review` settings, a line-count route rule, quick/thorough lens sets plus an Intent Alignment lens, `lenses_ran` and `review_source` frontmatter. | Route and review claims on this page are clone-only, marked above. Explains Experiment 2's unexplained `route: dispatch`. |
    | `bmad-code-review` | Installed: `steps/` folder, four `review_layers` (Blind Hunter, Edge Case Hunter, Verification Gap, Acceptance Auditor gated on a spec), no quick/thorough. Clone: step files at top level, `review = "thorough"`, quick/thorough lens sets. | [agents.md](agents.md) code-review bullet and the docs page it cites (P14) describe the clone. Marked. |
    | `bmad-spec`, `bmad-prd`, `bmad-architecture`, `bmad-ux` | `SKILL.md` activation lines only: installed loads `user_name` / `communication_language` config and greets by name; the clone dropped those. `lint_spine.py` differs in formatting and a Python floor (3.10 installed, 3.11 clone). One example file and one comment line differ. Spec assets and templates are identical. | Substantive claims stand. |
    | Five agents | `SKILL.md` config-loading lines only (same language-config change); `customize.toml` identical. | Persona claims stand. |

    Reading: the clone is a later snapshot of main. It removed the language config from activation and reworked build/review (route setting, quick/thorough). The npm release is what a user gets today. [I]

    **Superseded by the re-pin below:** the installed skills were then shown identical to the `v6.12.0` tag, and docs P1 to P17 were diffed against the tag (material differences in P1, P7, P14, P17; see `../sources.md`).

    **Re-pin result (2026-09-19):** the installed 29 skills are **byte-identical (CRLF-normalized) to the `v6.12.0` git tag** (commit `05bfbd4`, which is also the npm package's `gitHead`). Skills at the tag live under `src/bmm-skills/...`, not the top-level `skills/` of the clone. A worktree of the tag is at `C:\Users\ctupp\labs\BMAD-METHOD-v6.12.0`. So the installed behavior *is* the release; the clone at `f033e70` is a later main snapshot. [V-lab] The marks that were on this page have been resolved against the tag; see the top note. [I]

---

??? info "About this page"

    > **[?] re-check at 7.1.0 (re-pinned 2026-12-01).** This page describes 6.12.x. `bmad-build` survives in v7 at `skills/method/bmad-build` but changed in 17 files (CHANGELOG v7.0.0):
    >
    > - The route is picked after planning (`workflow.route`: oneshot/full/auto).
    > - `workflow.review` (none/quick/thorough/auto, default quick) replaces `review_layers`, and the Acceptance Auditor is removed.
    > - The plan file `<type>-<slug>-plan.md` replaces the spec file.
    > - Builds stop at `built`, never `done`.
    > - The ticket tree replaces `epics.md` and `sprint-status.yaml`, so the "Epic context and sprint status" section (P39) is v6-only. The 7.1.0 mechanism is in "Epic context at 7.1.0" (P45, plus "Later: Sofia's side" from P46; both added 2026-12-01 with Carl present, not yet reviewed).
    >
    > Claims below are not rewritten; [V-lab] results stand as observations of 6.12.0.

    > **Re-verified against the v6.12.0 release (2026-09-19).** This page was first written from a later, unreleased clone (`f033e70`). The route, review, and step-3 sections below were re-read from the release tag (`labs\BMAD-METHOD-v6.12.0\src\bmm-skills\ship\bmad-build`, identical to the installed skill) and rewritten. The clone-only differences are kept in the last section. Tags [V, P18r] mean the release-tag files.

    *Describes BMAD-METHOD v6.12.0. Source: `skills/bmad-build/` (source ID P18, see `../sources.md`). Tags: [V, P18] traced to the skill's own files, [I] inferred, [?] unclear. [V-lab] marks claims observed in a lab run (Experiments 2, 3, 4b, 5h, 5i, 9/9b; see [lab-log.md](lab-log.md)). First written unattended 2026-09-19; lab findings added through 2026-09-24; reviewed by Carl 2026-09-24. Experiment 9/9b note under The frozen block added 2026-09-29. "Epic context and sprint status" section (P39, read at 6.12.1) added unattended 2026-10-18, not yet reviewed.*
