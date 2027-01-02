# Loops: How BMAD Builds Unattended

!!! tip "TL;DR"
    A loop is a batch job for stories. A plain program (not an AI) picks the next story, starts a fresh AI coding session to build it, checks the result itself (files, git, your tests), sends it to a second, separate AI session for review, checks again, and commits. Then it moves to the next story. The AI never decides whether its own work is done. When a story won't converge, the loop sets it aside and carries on. When something needs a person, it pauses and waits. It works one story at a time, in list order, and its idea of "done" is only as good as the checks you give it. On v7 the worker stops at `built` and a person marks work done, and since 7.3 BMAD's developer agent, Amelia, can drive a whole epic herself, reviewing the integrated result once at the end (see "On v7: BMAD's own side").

## Two pieces: a worker and a driver

| Piece | What it is | What it owns |
|---|---|---|
| **Worker:** `bmad-build-auto` (a BMAD skill; called `bmad-dev-auto` before 6.11) | One AI session that clarifies, plans, builds and reviews **one** story, then writes a status into the story's file: `done`, `blocked`, and so on. [V, P15] | Only its own run. It "does not choose the next story, repeat across a backlog, coordinate epics, or run a retrospective." [V, P15] |
| **Driver:** `bmad-loop` (a separate tool, opt-in in the installer since 6.10) | A Python program that reads the plan, starts one worker per story, checks the result, and commits. [V, P43; CHANGELOG v6.10.0] | Which story is next, retries, pauses, commits. "No LLM in the control loop." [V, P43] |

BMAD's docs allow other drivers too: a person, or an ordinary AI coding session acting as the orchestrator. [V, P15] bmad-loop is the one BMAD ships.

The general idea is often called a **"Ralph loop"**: run an agent on the same goal again and again until the work is done. bmad-loop calls itself "a deterministic ralph-loop orchestrator". [V, P43] What it adds is that ordinary code, not the model, decides when to go again and when to stop. [I]

## One story, start to finish

```text
pick the next story          (in plan order; skips done ones)
  │
  ├─ BUILD    fresh AI session runs bmad-build-auto on the story
  │           it plans, codes, self-reviews, marks its file done
  ├─ CHECK    the driver looks for itself: story file status, a real code change,
  │           the plan updated, then YOUR test/lint commands
  │           fail → a fix session gets the error output and tries again
  ├─ REVIEW   a SEPARATE fresh session reviews the finished story
  │           (only when the build asked for one, unless set to always)
  ├─ CHECK    the same checks again
  └─ COMMIT   the driver commits the story itself, then moves on
```

[V, P43 README "How a story flows"]

Four rules make this trustworthy rather than hopeful:

- **The AI's word doesn't count.** A session is finished only when the coding tool's own "stopped" hook fires or its window closes, "never because of what the model writes in its reply". [V, P43]
- **Fresh context for review.** The reviewer never inherits the builder's conversation, and can run on a different tool or model. [V, P43] This is the same idea as BMAD's own review subagents. [I]
- **Your checks decide.** The driver runs the test and lint commands you list (`[verify] commands`) before every commit. [V, P43] If you list none, "done" rests on the AI's file status plus a non-empty diff. [I]
- **Everything has a budget.** Two build attempts and three review rounds per story by default, a 90-minute cap per session, and a nudge then a "stalled" verdict after 10 silent minutes. [V, P43]

## When it can't finish a story on its own

| Situation | What the loop does |
|---|---|
| A story uses up its attempts | **Sets it aside** ("plateau-defer"), notes where the attempt's work was saved, and moves to the next story. [V, P43] **Except in the default setup:** building in place with work left in the tree, the run *pauses* for you to roll back by hand, because `rollback_on_failure` defaults to off. It only moves on by itself with that setting on, a clean tree, or worktree isolation. [V, P43 escalations-guide "Plateau-defer"] |
| The AI reports a **CRITICAL** problem (for example, the plan contradicts itself) | **Pauses the whole run** and notifies you. `bmad-loop resolve` opens an interactive session to fix the spec, then re-runs the story. [V, P43] |
| The AI reports a **PREFERENCE** | Logs it and keeps going. [V, P43] |
| The environment is broken (database down, tool missing, provider outage) | Pauses **without** charging the story an attempt. `resume` rechecks first. [V, P43] |
| The AI tool hits its usage limit | Waits for the reset (up to 5 hours by default) or pauses; can be set to relaunch. [V, P43] |
| The story needs something only a person can do (buy a domain, say) | Commits the AI's part, parks the story at `awaiting-operator`, and continues with other stories. `bmad-loop confirm` finishes it. [V, P43] |
| An epic finishes | By default, pauses so a person can look before the next epic (`per-epic` gate). Other settings: never pause, or also pause after every story's build. [V, P43] |

Before any attempt is thrown away, its commits and uncommitted work are saved on git refs you can restore from. [V, P43]

## Getting a paused run going again

A pause tells you in two places: a desktop notice and a line in the run's `ATTENTION` file. `bmad-loop status` names the stage and the reason. [V, P43 escalations-guide] Which command clears it depends on why it stopped:

| Why it stopped | What you do |
|---|---|
| A gate or checkpoint you configured (epic boundary, spec approval) | `bmad-loop resume` [V, P43] |
| The environment was broken before a session started | Fix it, then `resume`. The checks re-run first. [V, P43] |
| A story escalated (a real problem in the spec) | `bmad-loop resolve`, below. A plain `resume` skips the stuck story, runs the rest of the list, then pauses again. The run is never marked finished while a story is escalated. [V, P43] |

**`resolve` has five ways out**, one per kind of problem: [V, P43 escalations-guide]

- **Fix the spec with an AI's help** (the default). An interactive "resolve agent" opens with the escalation and the frozen spec. You fix the spec together, exit, and confirm the re-arm. The story starts over with fresh budgets.
- **Fix the spec yourself**, then `resolve --no-interactive`. Same re-arm, no agent.
- **Re-apply saved work** (`--restore-patch`). When the build stopped on an intent gap, it saves its patch, and the re-run starts at review rather than rebuilding. In-place runs only.
- **Re-check kept work** (`--reverify`). For an environment fault where the code itself was fine: your test commands re-run on the existing work, with no new build session. A failure is never retried.
- **Take the kept branch as it is** (`--adopt-branch`, worktree runs only). Merges it and marks the story done. The tool warns that review and your test commands are **not** re-run. It's meant for false alarms. [V, P43] It's also the one exit that skips every check the loop exists for. [I]

Two cases worth knowing:

- **A review that overrules the build** doesn't get extra rounds. When review sends a story back after the build marked it done, the loop treats that as a contradiction and escalates. Setting the status back to done by hand doesn't clear it; you resolve it. [V, P43] This is the loop declining to referee two AI sessions that disagree. [I]
- **A parked story isn't reviewed until you confirm it.** Parking at `awaiting-operator` skips the review loop. If the build asked for a follow-up review, that review is still owed after `confirm`, and you run it yourself. [V, P43] So parked work sits unreviewed in the meantime. [I]

Usage limits have their own exit: `resolve --at-reset` waits until the coding tool's limit resets, then re-arms and resumes. Running out of credits never resets by itself, so that one needs a person. [V, P43]

## Where a run keeps its memory

Every session is a fresh AI conversation, so the loop's memory is files on disk, one folder per run: `.bmad-loop/runs/<run-id>/`, gitignored. [V, P43 run-state] This is the "state kept outside the chat" that Lewis lists as one of a loop's five needs (S4, below). [I] The pieces that matter for reading a run: [V, P43 run-state, unless tagged]

- **`state.json`** is the resumable state: stories, phases, tokens, and whether the run is finished, stopped, crashed, or paused (with the reason). `bmad-loop status` reads it.
- **`journal.jsonl`** is an append-only decision log, one JSON line per event, starting with `run-start`. It's the audit trail: every launch, decision, pause and retry. Commands that act on the run (`stop`, `resume`, `resolve`) write to it too.
- **`ATTENTION`** collects plain-text alerts from gates. **`feedback/<story>-<n>.md`** is how a failed check talks to the next attempt: the failure is written down and handed to the next session. A dropped unit's diff is kept in **`failed/<unit>/changes.patch`**, a deferred story's spec in **`deferred/<story>/`**.
- **One folder per AI session** (`tasks/<story>-dev-1`, `-review-2` and so on) holds the prompt it got, its `result.json` verdict, and a heartbeat rewritten about every 30 seconds while it runs. The old result is deleted before a relaunch, so a retry never inherits the last session's verdict.

**Status is derived, first match wins:** finished, paused, stopped, crashed, running (engine alive), interrupted (engine dead), unknown. [V, P43 run-state] So "interrupted" means the engine died without recording why, which is different from a crash it caught. [I]

**Stopping.** `bmad-loop stop` is a hard stop: the engine is signalled and the current session aborted. `stop --graceful` lets the current story finish through its commit, then stops. Both leave the run resumable. On native Windows the engine ignores Ctrl+C, so use `bmad-loop stop`. [V, P43 run-state]

**Cleanup never touches a paused run.** `clean` archives or deletes only finished or stopped runs past retention; paused, crashed and interrupted runs are left alone, and a sweep run holding ledger closes whose code hasn't landed is never removed. [V, P43 run-state] A forgotten paused run therefore sits on disk until someone looks at it. [I]

**Cost and models in the record.** Each session's end row records tokens, split per model, read from the coding tool's own usage file. The model logged at session start is the one *configured*; the models that actually ran come from the transcript at session end, and some tools (Antigravity) report none. The per-model split "never feeds any token total or budget". [V, P43 run-state] *Later, from the CLI reference: `bmad-loop status` does report tokens per story (see "The commands" below).* [V, P43 cli]

Two side notes: out-of-tree state is keyed to the project's path, so moving the project orphans it; and the docs say to finish or abandon a run before downgrading bmad-loop, because an older version refuses to resume a run it doesn't understand. [V, P43 run-state]

## Deferred work

Builds and reviews find things that aren't the current story's job: a pre-existing bug, a split-off goal, an open question. BMAD's worker reports these as a `deferred` list, "intentionally not a backlog"; the driver decides what to do with them. [V, P15] bmad-loop writes them to a ledger (`deferred-work.md`, entries `DW-1`, `DW-2`...). A **sweep** then triages each entry against the code: already fixed, buildable, blocked, skipped, or a question for you. Buildable entries go through the same build-check-review-commit pipeline. [V, P43] A ledger entry can also block named stories until it's resolved (a `gate:` line). [V, P43]

**How a sweep behaves** (from the sweep guide): [V, P43 sweep-guide]

- It won't start on uncommitted changes. Commit or stash first.
- `--dry-run` lists the open entries without starting any sessions. Use it first.
- **Decisions stay with you.** Run attended, it asks you about each judgment call (build it, close it, or keep it open), with a recommendation, and Enter takes the recommendation. Run unattended (`--no-prompt`), it builds only the bundles that need no decision and leaves the questions open for `bmad-loop decisions` later. It never answers them itself.
- A bundle can't pass review until every ledger entry in it reads `done`.
- `--repeat` re-triages after each cycle to pick up newly deferred work, five cycles by default. An automatic sweep can run per epic or at the end of a run; the default is off.
- A story can close ledger entries itself when it commits (`closes_deferred: [DW-5]` in its spec). A story that fails closes nothing.
- A gate is released only by an explicit `status: done`. A missing or misspelled status still blocks.

**One v6/v7 difference matters for cross-story defects.** On v6, a sweep can pull a retrospective's action items into the ledger as entries. On v7 it can't, because v7 retrospective action items are prose, not records: the sweep files none and logs that ingest was unavailable. [V, P43 sweep-guide "Sweeps on BMAD v7"] So on v7 a retrospective finding reaches the build pipeline only when a person turns it into a ticket or a ledger entry. [I]

## On v7: the ticket tree

bmad-loop has a third mode for BMAD v7, where the plan is a tree of tickets (initiative, epics, tickets) instead of a story list. It is marked **experimental**, built against an unreleased BMAD main that calls itself `6.13.0-next`, and it needs `bmad` and `bmad-build-auto` at 6.13.0 or newer. [V, P43 tickets-guide] Nothing here has been run in this project's lab.

What changes from the v6 modes: [V, P43 tickets-guide, unless tagged]

- **A different planner.** Sofia, the Product Owner agent (`bmad-agent-po`), creates the initiative, slices it into epics and tickets, readies them, replans mid-flight, and runs each epic's closure check. On v7 she replaces `bmad-spec`, `bmad-ticket` and `bmad-correct-course`.
- **Dependencies, not just order.** The driver doesn't read the tree itself. It asks the project's own `tickets.py` what's ready next, and marking a ticket done "unblocks the ticket's dependents". Picks still follow build order among the ready ones. (That's bmad-loop's wording. At 7.2.1, `tickets.py` unblocks a dependent earlier, once its prerequisite reaches `in-review` or `built`; see the next section. [V, P60 `ticket-tree.md`])
- **More places to stop before building.** Before each ticket it checks, in order: does an earlier open epic have a `rejected` retrospective (pause), does the ticket need refining (pause), is it a human-in-the-loop ticket (pause), does it carry a plan checkpoint whose story file isn't approved yet (pause). Only then does it dispatch. A `done_checkpoint` ticket pauses after its commit.
- **The epic boundary always stops.** Every finished epic pauses the run at `epic-boundary`, and in a multi-initiative chain "no policy key skips that pause". The retrospective itself only runs with `gates.retrospective = "auto"`; otherwise the verdict is recorded as `unknown` and the run still pauses. A `rejected` verdict holds every later pick until the epic is closed, though fix-up tickets added to that epic still run.
- **Risk sets review depth.** Each ticket carries a risk level; by default (`thorough_review = "high-risk"`) a high-risk ticket gets the thorough review pass.
- **Your repo only.** The tickets must live in a repo store. A tracker store (Jira, Linear and the like) is refused by the preflight and by `tickets.py` itself. A tree spread across several code repositories is refused too.
- **Who marks done.** By default the driver marks a ticket done once it passes verify and review. `mark_done = "never"` leaves it at `built` for a person to mark.

The epic-boundary rule matters most for this project's main finding. In v6 sprint mode the retrospective, the check that caught the cross-story defect in the lab, is optional and never gates the run. [V, P43; V-lab, Experiments 5i, 10] In v7 tickets mode the run can't move into the next epic without stopping, and a rejected retrospective blocks it until someone acts. [V, P43 tickets-guide] That is a real gate at the epic level. It still sees nothing between stories inside an epic, and an auto retrospective only gates if it actually returns `rejected`. [I] The risk field partly fills the "no risk list" gap noted under "What a good goal needs" below, but it changes how hard the review looks, not what the agent may touch. [I]

## On v7: BMAD's own side (7.2.1, then 7.3.0)

The sections above describe the worker at 6.12 and bmad-loop's repo. This one is BMAD's own v7 docs for the worker and its drivers, read at 7.2.1 (P58). The 7.3.0 changes are in the box below, and the "What it means" list at the end is updated for them (P62). bmad-loop's repo wasn't re-read for either.

!!! note "At 7.3.0: Amelia is the worker and can be the driver"
    7.3 folds `bmad-build-auto` into Amelia. One unattended story is `/bmad-agent-dev auto ticket 2.3`. A whole epic is `/bmad-agent-dev auto orchestrate <epic>`. `bmad-build-auto` still works as a "deprecated compatibility alias", so existing bmad-loop setups keep running. [V, P62 `autonomous-development-loops.md`]

    - **Still true:** a run stops at `ready-for-dev`, `built` or `blocked`. "Amelia never marks work `done`; she stops at `built`." She never pushes. [V, P62 loop doc]
    - **The record moved.** Status and proof go in a `<slug>-result.md` beside the story, with a `## Verification & AC Proof` table, a `## Review` section and any `Ruling:` lines for minor judgment calls she made alone. Legacy `*-plan.md` files are still read. [V, P62 loop doc, `factory-contract.md`]
    - **Orchestrate covers one large story, several stories or an epic.** (Corrected 2027-01-02: this said "scoped to one epic". You name the scope; nothing enforces it. See "Inside an orchestrated run" below.) Amelia stays a thin "depth-1 conductor" and dispatches fresh workers on the ready frontier from `tickets.py next`. Independent stories run at once in separate git worktrees, merged by a merger subagent; coupled stories run one after another on an integration branch. Before a parallel wave she checks "that concurrent items will not edit the same files or invent conflicting types or interfaces" and serializes any that would. [V, P62 `build-orchestrated.md`]
    - **Review happens once over the whole epic.** At `low` and `medium`, workers run with `review=none` and the review runs once on the integrated branch. At `high`, each story is reviewed before merge and the whole branch again at the end. [V, P62 loop doc, `build-orchestrated.md`]
    - **Stops for a person.** `hitl` tickets are marked `blocked` ("never grant write authority to a `hitl` ticket"). Spec contradictions, security-sensitive decisions and irreversible actions are never ruled on alone: that story blocks, only its dependents park, and independent work continues. Without consent, she won't work on `main` or `master`. [V, P62 `build-orchestrated.md`, loop doc]
    - **She honors checkpoints herself.** `plan_checkpoint` stops an unrefined ticket at `ready-for-dev`; a ticket already marked `refined: true` goes straight to building. `done_checkpoint` flags the ticket for sign-off at `built`. `bmad-build-auto` still ignores both. [V, P70 `ticket-tree.md`, `factory-contract.md`]
    - **The retrospective is still separate, and it changed job.** The epic's result file is kept on disk ("`bmad-retrospective` reads it" with the story result files), but orchestrate doesn't run it. [V, P62 `build-orchestrated.md`] The 7.3 retrospective also no longer reviews code: its whole-diff `bmad-review` and its "aggregate views" are gone, and it improves checks and agent rules instead ([v7-flow.md](v7-flow.md)). The integration review is now the only built-in check across stories. [V, P69]

**Driving Amelia from your own loop (7.3.0).** The contract page now holds two contracts. The `bmad-build-auto` one is carried over unchanged, so the 7.2.1 facts below still describe that alias. New orchestrators are told to call Amelia instead, one story per call, and her contract differs where a driver would notice [V, P73 `autonomous-loop-contract.md`]:

| | `bmad-build-auto` (deprecated alias) | Amelia, `auto` |
|---|---|---|
| How a driver reads the outcome | Plan frontmatter and `## Auto Run Result` | One JSON block ending every run, with five keys: `result`, `status`, `changed_files`, `blocked_reason`, `unverified_risks`. The same status is in the result file |
| No subagents available | Halts `blocked` | Runs if you pass `review=low` (inline) or `review=none` (you review outside) |
| Stopped after code was edited | On an `intent gap`, saves a `.patch` and reverts the code | Leaves "attempted edits on disk without rolling them back" |
| Findings outside the story | A structured `deferred` list in the plan | In the reply and any result file; added to `deferred-work.md` "only on request" |
| Ticket already `done` | Runs a fresh review and keeps `done` | Reports `blocked`, unless told to reopen it or run a follow-up review |
| Tickets in a tracker | Can't record its status there | Records status in the local result file instead |

What that means for anyone writing a driver: [I]

- **`built` can still carry open risks.** Material risks the review couldn't settle, and checks that weren't run, go in `unverified_risks` and don't block. [V, P73] A driver that reads only `status` will miss them.
- **A blocked story can leave a dirty tree.** The driver has to decide what to do with those edits before it starts the next story in the same checkout.
- **One story per call means no cross-story review.** The review over the whole epic branch belongs to `orchestrate`. A driver that calls Amelia story by story gets each story reviewed alone, so it has to add its own pass over the range, for example `bmad-code-review`.

**Inside an orchestrated run (7.3.0).** From `build-orchestrated.md` read in full, the `tickets.py` code behind it, and a second look at Experiment 28's transcript. [V, P74, unless tagged]

- **Nothing keeps her inside the epic except your request.** The file tells her to run `tickets.py next` and never says to pass the epic's folder. With no folder, `next` lists ready tickets from the whole active initiative, so stories from the next epic can show up as ready. Experiment 28 ran it that way, but had only one epic. [V-lab] Whether she would pick up the next epic's stories is untested. [?]
- **An epic-level `after` is the real stop.** If epic 2's own file says it comes after epic 1, its stories stay blocked until epic 1 is `done`. Amelia stops at `built`, so that takes a person. If epic 2's stories only name single stories they wait on, `built` is enough to open them.
- **At `low` and `medium`, later stories build on unreviewed code.** Workers skip review, and the only review comes after the last story. Between stories she relies on tests: for parallel work, a merger must "confirm the merged integration state passes checks before unlocking the next frontier wave". In Experiment 28 the order was story 1 built, tests checked, story 2 dispatched, review last. [V-lab]
- **`high` adds a review per story, at a price.** That's four reviewers plus a sweep for every story, then the same again on the whole branch, and she must state the cost first. `medium` per story with `high` at the end is allowed "only when explicitly requested".
- **Workers hear about earlier stories as interfaces, not history.** She passes file paths and "exact interfaces from earlier completed items", and must "never paste accumulated prior-item history into later dispatches". In Experiment 28, story 2's worker got story 1's function names and signatures, plus the path to its code. [V-lab] A signature doesn't say that a function hands back a live object, so a leak like B1 wouldn't show in the handoff. That didn't cause B1 there, since both halves were in story 1. [I]
- **The live result file may lag.** It's meant to record each story's status and commit as the run goes, so a run can resume. In Experiment 28 she wrote it once before story 1 and once at the end. Partway through, it still said story 1 was in progress. [V-lab, one run] On resume she is told to check recorded commits against git and "reconcile missing `built` items", so git and the ticket statuses matter more than that file. [V; I on the weight]
- **Ways it stops or falls back.** A blocked worker is never retried unchanged. Fixes get two attempts per root cause. In `auto`, one blocked story makes the whole run `blocked`, though independent stories still get built. Without workers that can write files, she says so in one line and switches to a direct build in her own session.
- **There is an attended version.** Without `auto`, she asks before starting a `hitl` ticket, and on spec contradictions or irreversible actions, instead of marking them `blocked`.

**The worker stops short of done.** `bmad-build-auto` still runs one ticket per invocation: clarify and route, plan, implement, review, then commit locally. It "never picks the next ticket, iterates over a backlog, coordinates across epics, or runs retrospectives." It ends in `built` or `blocked` (or `ready-for-dev` when told `Halt after planning.`), and it "never marks work done", so acceptance stays a person's call. [V, P58 `autonomous-loop-contract.md`, `autonomous-development-loops.md`] At 6.12 the worker wrote `done` itself (top of this page). [V, P15]

**There are now two drivers in the box.** [V, P58 `modules.toml`, `bmad-agent-dev/references/unattended.md`]

| | Amelia (`bmad-agent-dev`, menu item UNATTENDED) | bmad-loop |
|---|---|---|
| What it is | An AI agent in a chat session, following a written loop | A Python program; installer module marked `tier = "experimental"` |
| Picks work by | `tickets.py next`, first `ready_to_start` row; skips `hitl` tickets and says so | `tickets.py`, as in "On v7: the ticket tree" |
| Runs the worker | One separate session at a time that can launch its own subagents, or `bmad-build-auto` in the same session if the host has none | A fresh coding-tool session per ticket |
| Stops when | Nothing is ready, a checkpoint waits for a person, or "the user's limit is reached" | The pauses described above, including every epic boundary |
| Hands back | Per ticket: status, commit range, what was deferred, why it's blocked and what clears it | `status`, the journal, the dashboard |

BMAD's loop doc calls Amelia the recommended option. [V, P58 `autonomous-development-loops.md`] She's an AI deciding when to go again. That is the thing bmad-loop was built to avoid ("No LLM in the control loop", above). [I]

**What the worker refuses to do.** [V, P58 `autonomous-loop-contract.md`, unless tagged]

- **No subagents, no run.** Review lenses need them, and they must be blocking calls, because "unattended invocations have no event loop to resume a yielded turn". Without them it halts `blocked` with `no subagents`.
- **A clean tree on the right branch.** The branch must fit the ticket's epic. A dirty tree, a branch mismatch or unwritable git metadata halts it before any code changes. It commits locally and never pushes. Git itself is optional (`NO_VCS`).
- **Tickets in the repo.** On a tracker store `tickets.py mark` refuses, so a run couldn't record its status. [V, P58 `unattended.md`]
- **Checkpoints are the driver's job (7.2.1; at 7.3 Amelia honors them, see the box above).** `bmad-build-auto` ignores `plan_checkpoint` and `done_checkpoint`; whoever drives it must enforce them.
- **The settled intent is locked.** Each plan wraps its intent, traced ids and (on the full route) its Always/Never rules in an `<intent-contract>` block. Review repairs may change the code map, tasks and design notes, logged in a Plan Change Log, but never that block. A defect rooted there halts as `intent gap`.
- **Bounded repair.** More than five review-repair loopbacks halt as non-convergence.

**When it halts.** The contract lists 17 blocking reasons, from `unclear intent` to `finalization left repository dirty`. Each goes to the plan's frontmatter (`blocked_reason`) and an `## Auto Run Result` section. A driver should read those, "rather than parsing chat prose". A blocked plan halts every later run of that ticket until someone resets it with `tickets.py mark <ref> <status>`. [V, P58 contract] On an **intent gap**, the worker saves its attempt as a `.patch` beside the plan and reverts the code. If the attempted reading was right, apply the patch, mark the ticket `in-review`, and the rerun starts at review. If it was wrong, fix the ticket and plan again. [V, P58 contract] That's the same recovery as bmad-loop's `--restore-patch` above, now written into BMAD itself. [I]

**Review in a loop is light by default.** Each run does a `quick` self-review. It sets `followup_review_recommended` when it patched one high finding or two medium ones on the first pass (on a follow-up pass, only a high one). Re-running a `built` ticket gives a fresh review pass. [V, P58 contract, loop doc] Deferred findings keep their v6 role, "a machine-readable output, not a backlog". They now have a fixed shape (summary, evidence, optional location and severity), and edits to `AGENTS.md` or `CLAUDE.md` are always deferred, never made. [V, P58 contract]

**Where BMAD says a loop fits.** Unattended suits follow-on stories "after foundational patterns are already in the repository" and stories written in EARS. "The opening story of a new epic" stays interactive with `bmad-build`, as do high-risk architecture changes, UI work, and any story that needs a person. Before a batch, Sofia reviews the epic's stories. [V, P58 loop doc] That's the S3h contributor's habit (watch story 1, loop the rest) made official. [I; secondary, S3h]

What it means for this project's findings: [I]

- **Amelia's loop has no epic-boundary stop.** Her stop list has no epic boundary, and the retrospective is a separate step: "Run `bmad-retrospective` once all epic tickets finish." [V, P58 `unattended-builds.md`] bmad-loop's ticket mode always pauses there. With Amelia, the check that caught B1 in the lab runs only if someone remembers it. The worker's branch-fits-the-epic rule may halt a run that wanders into the next epic, but that's untested. [?] **At 7.3.0 it's still partly open.** You name one epic for `orchestrate`, but her ticket query covers the whole initiative, and only an epic-level `after` holds the next epic back. [V, P74] Whether she would cross over is untested. [?] Starting the retrospective is still up to a person. [V, P62] *Corrected 2027-01-02: this said she "can't wander into the next one".*
- **`built` unblocks dependents before anyone accepts it.** Amelia's own guidance says "`built` already unblocks the tickets that wait on it". [V, P58 `bmad-agent-dev/workflow.md`] So does `in-review`. [V, P60 `ticket-tree.md`] So in one unattended batch, later tickets build on earlier ones nobody has looked at. That's the conditions under which B1 crossed stories. [I; V-lab, Experiments 5i, 10] Still true at 7.3.0 (`ticket-tree.md` unchanged on this), and under `orchestrate` at `low` or `medium` those earlier stories haven't been reviewed by an agent either. [V, P74] With parallel worktrees, two stories can now also be built at the same time. Amelia's same-files check is meant to keep overlapping ones apart, but B1's overlap couldn't be seen from the plan. [V, P61, P62; I]
- **The worker's own review is per ticket and `quick`.** Nothing in the v7 worker looks across tickets. That's left to `bmad-code-review` on a range, the retrospective, or `tickets.py trace`. `trace` checks coverage, not overlap ([v7-sofia.md](v7-sofia.md), Experiment 27). [I; V-lab, Experiment 27] **7.3.0 changes this most.** Under `orchestrate` at `low` or `medium`, the only review is one pass over the whole integrated epic branch, so review now sees every story's code together, as Experiment 10's whole-epic review did. In that lab, a reviewer raised B1, triage rejected it, and only the retrospective caught it. **Experiment 28 ran 7.3's integration review: it reported no findings, with B1 in the code.** Both halves of B1 were in one story there, so a defect that really spans two stories is still untested. [V, P62; V-lab, Experiments 10, [28](lab-log.md#experiment-28-does-73-catch-b1)]

## What a loop can't see

- **Order, not dependencies.** It runs stories in list order and "does not infer a dependency graph", so put prerequisites first. [V, P15] *v7 tickets mode is different: `tickets.py` tracks which tickets wait on which (see "On v7: the ticket tree").* [V, P43 tickets-guide]
- **One story at a time.** Running several in parallel is planned; today the setting is clamped to 1. [V, P43] Parallel work across a project means separate epic owners or a coordination layer above the loop. [V, P15]
- **Defects that span stories.** Each story is checked on its own. In this project's lab, a defect that crossed stories passed every story-level review and a whole-epic review, and only the retrospective caught it. [V-lab, Experiments 5i, 10; [systemic-findings.md](systemic-findings.md)] In bmad-loop's default sprint mode a retrospective is only *suggested*, and even an automatic one "never gates the run". [V, P43] So the check most likely to catch cross-story problems is the one a loop treats as optional. [I] v7 tickets mode always pauses at the epic boundary and lets a `rejected` retrospective hold later work. [V, P43 tickets-guide]
- **Whether the tests are any good.** The loop trusts your commands. Weak tests mean confident commits of wrong code. [I] An optional TEA plugin adds test checks before each commit, but it's off and advisory by default (see "Adding the Test Architect (TEA)"). [V, P43 tea-plugin-guide]
- **Safety.** By default sessions run with the coding tool's permission prompts bypassed. A sandboxed mode exists for Claude Code and Codex on Linux and macOS. bmad-loop's own docs warn that "a worktree is not a security boundary". [V, P43]

## When a loop is worth it

BMAD's author offers four questions before building a heavy loop (secondary: [practitioner-views.md](practitioner-views.md) S3c). Each one maps to a bmad-loop feature: [I]

| Question | Where bmad-loop answers it |
|---|---|
| Does the task recur often enough to justify the setup? | Not a feature. It's your call. |
| Can the system reject bad output automatically? | Your `[verify]` commands. With none, it can't. [V, P43] |
| Can the agent finish the job end to end? | If not, the story parks at `awaiting-operator`. [V, P43] |
| Can "done" be defined beyond taste? | The spec's acceptance criteria, which the driver doesn't check itself. [I] |

The more "no" answers, the more a person should drive, with a good prompt and context instead of a loop. [secondary, S3c] He also frames "loop" as five different things, from an agent's own try-and-test cycle up to the people who decide what the loops work on; bmad-loop is the middle of that range. [secondary, S3c; [I]]

A core contributor describes how he loops in practice (secondary: [practitioner-views.md](practitioner-views.md) S3h). He watches story 1 of an epic closely, because it makes the real design choices, then lets stories 2 to 10 run unattended and reviews the result. About one epic in five gets thrown away at that review, which he accepts because it cost only machine time. He won't loop past one epic, because a bigger diff can't be reviewed. [secondary, S3h] That habit lines up with bmad-loop's default pause at each epic boundary. [V, P43] It also suggests writing epics so their first story carries the design decisions. [I]

## Compared with a loop outside BMAD

Owain Lewis's "Loop Engineering" tutorial is a non-BMAD baseline (secondary: S4, `tutorials/loop-engineering/LESSON.md`, undated). He defines loop engineering as "designing the system around a recurring agent job", and says every loop needs five things: a job, permissions, a schedule, state kept outside the chat, and evaluation. His example is two loops that only talk through GitHub Issues. A *manager* triages tickets, labels risk, and marks only clear low-risk work `agent:ready`. A *worker* takes one ready ticket, works in a fresh worktree, runs tests, has a second agent review the diff, opens a PR, and waits for a person to merge. [secondary, S4]

| | Lewis's baseline | bmad-loop |
|---|---|---|
| Who picks the work | A manager loop labels risk; the worker only takes `risk:low` + `agent:ready` | A person writes the stories; the driver runs them in list order [V, P15] |
| Stuck or unclear | Label `needs:human` with a specific question | The story parks at `awaiting-operator` [V, P43] |
| Found something out of scope | Report it, don't fix it | Deferred work (above) |
| Isolation | Fresh worktree per ticket | Optional worktree per story [V, P43] |
| Where the result lands | A PR; a person approves every merge | Committed (or merged back from the worktree) locally; no PRs opened. By default the run pauses for a person at each epic boundary; `per-story-spec-approval` pauses every story after its verified dev pass, before review and commit [V, P43] |
| First run | Dry run that changes nothing | `bmad-loop run --dry-run` prints the per-story plan and spawns nothing [V, P43] |
| Security caveat | Labels are "routing metadata, not a security boundary" | "A worktree is not a security boundary" [V, P43] |

The two agree on the shape: one job per run, state on disk, a person on anything ambiguous. [I] The real difference is where the human gate sits by default. Lewis puts a person on every change. bmad-loop's default puts one at each epic boundary, so the stories inside an epic land without a person seeing them, and the closest check is the epic retrospective, which bmad-loop treats as optional (see "What a loop can't see"). [I] A per-story gate exists (`[gates] mode = "per-story-spec-approval"`), but it pauses before review rather than before the merge, and it's off by default. [V, P43] *Corrected 2026-11-15: an earlier version of this section said bmad-loop's merge doesn't stop at a person, which contradicted this page's own escalation table above.* Lewis's risk triage step also has no bmad-loop counterpart. Anything in the story list gets run, so the "is this safe to hand off?" judgment happens when a person writes the plan. [I]

### What a good goal needs

Lewis's companion tutorial, "Agent Goals and Loops" (secondary: S4, `tutorials/agent-goals-and-loops/LESSON.md`, undated), separates a prompt (one action), a goal (keep working until an outcome is true), an interval loop (repeat a check), and a schedule (start at a set time). He notes "loop" is mostly a Claude Code feature name for the interval idea. His test for a goal: could a reviewer tell whether it succeeded? If not, rewrite it. He lists six parts, and most map onto a BMAD story: [secondary, S4; mapping [I]]

| Goal part (S4) | In a bmad-loop run |
|---|---|
| Outcome: what should be true | The story's acceptance criteria |
| Evidence: how it's checked | Your `[verify]` commands [V, P43] |
| Boundary: what it may touch | The spec's scope and its Never clause; optional worktree [V, P43] |
| Risk: what's forbidden (auth, billing, secrets, deletes) | No separate risk list. Permission prompts are bypassed by default; `[adapter] permission_mode = "sandboxed"` turns a denied action into an error for the agent instead (Claude Code and Codex on Linux/macOS only) [V, P43] |
| Retry rule | `[limits] max_dev_attempts = 2`, `max_review_cycles = 3` [V, P43] |
| Stop rule: when to ask a person | `awaiting-operator`, the `[gates]` pauses, and CRITICAL escalations, which always pause [V, P43] |

He also bounds every goal with an attempt limit and a time limit (for example three failed deploys, or 60 minutes), and calls out "Merge when done" as an instruction that removes the review gate. [secondary, S4] bmad-loop has both kinds of limit: the attempt caps above and a 90-minute wall clock per session (`session_timeout_min`). [V, P43] Its spend cap is softer. `max_tokens_per_story` (2M weighted tokens) only raises a notice and "the story runs on"; a per-session cap (4M) can end a session only with `session_budget_mode = "enforce"`, and the default is `warn`. [V, P43] The risk row is the clearest gap: a BMAD story says what to build, not what the agent must never touch outside the code, and the sandbox that would enforce it doesn't run on Windows. [I]

All of these live in `.bmad-loop/policy.toml`, which `bmad-loop init` writes and gitignores, so policy is per machine, not shared with the team through the repo. [V, P43, `docs/reference/configuration.md` at `5721f1e`] Two other defaults worth knowing: `[scm] isolation = "none"` (work in place on your checked-out branch), and `rollback_on_failure = false`, so a failed attempt pauses with recovery steps instead of reverting your tree. [V, P43]

## Practical notes

- **Status:** "Early open beta", with breaking changes possible in any pre-1.0 release. [V, P43]
- **Needs:** Python 3.11+, git 2.34+, and a terminal multiplexer (tmux 3.2+); on Windows that means WSL, or an experimental native backend. [V, P43] Works with Claude Code, Codex, Gemini CLI, Copilot CLI and OpenCode, plus Antigravity (experimental). [V, P43]
- **Plans it can read:** v6's `sprint-status.yaml` (default), v6.12's `stories.yaml`, or v7's ticket tree (experimental). [V, P43]
- **Isolation:** optional git worktree per story, merged back locally; no pull requests are opened. [V, P43]

### Setting it up

From the setup guide (`docs/setup-guide.md` at `8224d53`). All [V, P43 setup-guide], unless tagged.

- **Two parts, both required.** Three small bundled skills, plus the `bmad-loop` Python program that actually drives the loop. The skills do nothing alone. The driver is not an npm package: it installs from git with `uv tool install`, and the guide recommends pinning a release tag for day-to-day use. Without a tag the install tracks `main`.
- **Three ways in.** `uv tool install` then `bmad-loop init` (simplest); the BMAD installer on v6 (copies the skills only, not the driver); or `npx skills add` plus `bmad setup` on v7. In every route, `/bmad-loop-setup` installs the driver, asks which coding tools to drive, runs `init`, then `validate`.
- **Version floor.** Sprint mode needs BMAD 6.10.0 or newer, so the 6.12.x line this project uses qualifies. Tickets mode needs 6.13.0 or newer.
- **Windows.** WSL is the supported route. The native Windows backend (psmux 3.4.0+ and `pwsh` on the PATH) is experimental. Inside WSL, install with the Linux Python; a Windows-installed copy is reachable from bash but "silently behaves as Windows".
- **One interactive launch first.** Spawned sessions can't answer first-run dialogs, so you run `claude` once in the project and accept the workspace-trust and hooks prompts. A dialog left pending shows up as a session timeout. Other tools have their own one-time steps.
- **A first `validate` failure is normal.** On a fresh project it exits non-zero until sprint planning has run. Read it as a readiness checklist, not an install failure.
- **Upgrading is two steps:** the driver (`uv tool upgrade bmad-loop --reinstall`), then the per-project skill copies (`init --force-skills`). `/bmad-loop-setup upgrade` does both. `policy.toml` is left as it is.
- **No uninstall command.** The guide gives seven manual steps. Clean up runs and worktrees first, while the tool is still installed, or they're orphaned.

Two settings bear on this project's findings:

- **A different model can review.** The coding tool for each stage is set separately, so dev can run on Claude Code and review on Codex. That needs hooks registered for both tools (`init --cli claude --cli codex`) and `[adapter.review] name = "codex"` in `policy.toml`. [V, P43 setup-guide] The S3h contributor uses same-model reviewers ([practitioner-views.md](practitioner-views.md)), so cross-model review is available but not what he does. Whether it catches more is untested. [I]
- **By default the retrospective can't see the loop's records.** `bmad-retrospective` reads session logs as evidence, but it doesn't know where bmad-loop keeps them, so on an epic bmad-loop drove "it finds none and skips that analysis". bmad-loop ships no fix. The guide gives a `_bmad/custom/bmad-retrospective.toml` with four `persistent_facts` lines that point it at `.bmad-loop/runs/` and the journal format, and warns against a `file:` glob that would load every journal into context. Records last only as long as the run folder or its archive. [V, P43 setup-guide] The retrospective is the one check that caught the cross-story defect in the lab, so this override is worth adding before relying on it in a loop. [I; V-lab, Experiments 5i, 10]

### The commands, in the order you'd meet them

From the CLI reference (`docs/reference/cli.md` at `8224d53`). All [V, P43 cli], unless tagged.

| Stage | Command | What it does |
|---|---|---|
| Set up | `init` | Registers the hook relay with your coding tool, copies three helper skills (`bmad-loop-resolve`, `-sweep`, `-setup`), writes `policy.toml` if missing, and adds the gitignore lines. |
| Check | `validate` | Preflight checks; exits 1 on any problem. Runs no project commands and launches no AI unless you add `--probes` (also runs your environment probes). A check missing from the output didn't run; it didn't pass. |
| Rehearse | `run --dry-run` | Prints the per-story plan, spawns nothing. |
| Run | `run` | dev → review → verify → commit over the actionable stories. `--epic`, `--story` and `--max-stories` narrow it. **Refuses a dirty worktree.** |
| Watch | `status`, `attach`, `tui` | `status` shows each story's phase, dev and review counts, **tokens per story**, and the commit or defer reason. `attach` drops you into the live session. |
| Stop | `stop` / `stop --graceful` | Hard stop now, or after the current story commits. |
| Restart | `resume` | Continues a paused or interrupted run. Doesn't need a clean worktree. Warns about, then skips, any story still escalated. |
| Unstick | `resolve` | The five exits under "Getting a paused run going again", plus `--at-reset` for usage limits. |
| Finish parked work | `confirm` | For a story parked at `awaiting-operator`: you acknowledge each owed action, and it marks the story done and commits. `--reverify` re-runs your tests first; without it nothing is re-checked. |
| Side work | `sweep`, `decisions` | Deferred-work triage, and answers to the questions sweeps left open. |
| Tidy | `cleanup`, `clean`, `archive`, `delete` | Leftover terminal sessions, then disk. |
| Report a bug | `diagnose` | A sanitized dump for the maintainers; it refuses to write if its leak check fires. |

Every read command can emit `--json` with a versioned schema, so a run can be watched by a script rather than a person. [V, P43 cli] For this project's question about cost, `status --json` gives per-story raw and weighted tokens, plus a per-model split when one was recorded. [V, P43 cli] `confirm` is worth noting: it closes a story without review, and its test re-run is opt-in. [V, P43 cli; I]

### Watching it: the dashboard

From the TUI guide (`docs/tui-guide.md` at `8224d53`). All [V, P43 tui-guide], unless tagged.

- **It watches; it doesn't run anything.** `bmad-loop tui` reads only the run folder's files (see "Where a run keeps its memory"), polling the selected run every second. Its launch keys start ordinary `bmad-loop` commands in a separate terminal session. Quitting or crashing the dashboard doesn't touch a running loop, and a run started from a plain shell looks the same, since the dashboard has "no privileged channel". It needs the optional `[tui]` extra.
- **One screen:** runs on the left (the pane title counts runs that need you, `⚑ N need attention`), then the sprint plan as a tree, then the deferred-work ledger. On the right: the run header with tokens and which agent and model is driving, a row per story, and three tabs: **Journal** (every engine event), **Log** (the live AI session's terminal output) and **Attention**. Picking a journal entry jumps the log to that moment.
- **A story's phases:** `pending` → `dev-running` → `dev-verify` → `review-running` → `review-verify` → `committing` → `done`, or it ends at `deferred`, `escalated` or `awaiting-operator`. Each row also shows dev and review counts, tokens, and the commit or defer reason.
- **Reviewing a pause (`p`).** A viewer opens for that kind of stop. At a plan checkpoint you see the planned spec and choose **Approve & resume** or **Request replan**. At a story checkpoint you get a summary of the committed story. The dashboard never edits a spec; you do that in your own editor.
- **Permission prompts.** When a session stops at a permission prompt, `Y` or `N` answers it without attaching, after the dashboard re-checks that the prompt is still showing. Any key cancels Claude Code's auto-deny countdown, and a denial can end the session's turn, which pauses the run.
- **Two safety checks.** Resuming warns when the old engine may still be alive, because two engines on one run "corrupt each other's state". Launching while another run may be live asks first, and the advice is to go ahead only if the runs "won't touch the same stories". [V, P43 tui-guide] That's the closest thing to parallel work the tool offers today, and the person is the one keeping them apart. [I]
- **Settings (`g`)** edits `policy.toml` and keeps its comments. Changes apply to new runs and resumes only. A running engine keeps the settings it started with.

### Adding the Test Architect (TEA)

From the TEA plugin guide (`docs/tea-plugin-guide.md` at `8224d53`; the file was last changed 2026-07-03). All [V, P43 tea-plugin-guide], unless tagged.

- **Bundled, off until you turn it on.** bmad-loop ships a `tea` plugin, but a project that doesn't list it under `[plugins] enabled` in `policy.toml` runs exactly as before. The plugin drives TEA; it doesn't include it. You install TEA yourself with `npx bmad-method install` (the "Test Architect" module), and by default (`require_tea = true`) the run refuses to start if `_bmad/tea/config.yaml` is missing.
- **Six extra sessions per story.** Three run after the dev pass: test design (risk-based coverage plan), ATDD (failing acceptance tests plus a checklist), and automate (API/E2E tests and a definition-of-done summary). Three run just before the commit: trace (requirements mapped to tests, with a gate decision), NFR (non-functional requirements, with a gate decision) and test review (the tests checked against TEA's knowledge base). Each can be switched off (`<step>_enabled = false`). Sweep bundles get the same six with no extra setup.
- **Advisory unless you say otherwise.** Only the three pre-commit gates can block (`trace_blocking`, `nfr_blocking`, `review_blocking`, all `false` by default). A blocking gate that returns FAIL or CONCERNS pauses the story for a person instead of committing; PASS and WAIVED never block. The pre-commit gates run on every path to a commit, including stories where the review loop was skipped.
- **Fail-open.** If a blocking gate's report is missing or can't be parsed, the commit goes ahead, because "an unknown format must never wrongly stop a commit". Only a clearly read FAIL or CONCERNS stops it.
- **Worktrees.** With `[scm] isolation = "worktree"`, the plugin copies TEA's files into each story's checkout. In the default in-place mode that step does nothing.

What it means for this project's findings: [I]

- It's the nearest thing bmad-loop has to an answer for "Whether the tests are any good" under "What a loop can't see". But it's off by default, advisory by default, and fail-open, so a loop with it turned on can still commit when every gate says CONCERNS. [I]
- It wouldn't have caught the cross-story defect. Experiment 8 read TEA's test-review registry, the trace gate and test design, and found none that would flag B1. The trace gate only checks requirements someone wrote down, and "returned notes must not be changeable" was never written down. [V-lab, Experiment 8, partial: a static read, no TEA workflow was run] The plugin runs those same workflows one story at a time, so it adds nothing across stories. [I]
- ATDD normally means writing failing acceptance tests *before* the code ([flow.md](flow.md), P29). Here it runs after the dev pass, so the tests are written against code that already exists. [V, P43 tea-plugin-guide; reading I]
- Six more agent sessions on every story is a real cost, and the guide gives no figure for it. [I]

### What's coming: the roadmap

From bmad-loop's `docs/ROADMAP.md` at `8224d53` (file last changed 2026-10-30). It gives status words, not dates. All [V, P43 roadmap], unless tagged.

| Item | Status | What it says |
|---|---|---|
| Parallel stories (`[scm] max_parallel`) | planned | The setting is parsed but clamped to 1 because the scheduler that fans out isn't built. The plan: N stories at once, each in its own worktree and terminal session, with only the merge-back serialized. Open questions: how to cap concurrent sessions against token budgets, merge order and conflicts when several finish together, and how the dashboard shows them. |
| Driving retrospective action items | planned, blocked | `epic-N-retro-item-M-*` keys in `sprint-status.yaml` are parsed but not run. A `bmad-loop retro` run type is designed, mirroring sweep, but blocked because retrospective detail is scattered across the retro doc, `deferred-work.md` and ad-hoc spec files. The prerequisite is "a future BMAD update" that standardizes where that detail is written. |
| TEA as first-class runs | exploring | Today's plugin (above) injects TEA steps into sessions. The goal is orchestrated test-design and test-automation runs. Open: a new run type or a phase in the story pipeline, and whether a test plan or coverage should gate a story. |
| Native Windows | in progress | The psmux backend ships experimental; a `tmux-windows` backend and herdr's Windows path are still open. "WSL is Linux and needs none of this." |
| Game-dev tests (BMAD GDS module) | exploring | Depends on the TEA work landing first. |
| Cursor CLI profile | blocked | Cursor exposes no token usage, so budgets can't count it. |

What it means for this project's findings: [I]

- **Parallel stories would widen the cross-story gap.** The lab's defect (B1) crossed stories run one after another and still got past every story-level check. Running stories at once, each in its own worktree, gives each one even less view of the others, and the roadmap's open questions are about merge conflicts, not about defects that merge cleanly. The author's claim that stories in one epic can run in parallel (S3d) is roadmap, not shipped. [I; V-lab, Experiments 5i, 10]
- **The retrospective-to-pipeline path is still a person.** The planned retro run type would route retrospective findings back into dev → review → commit, which is the route the cross-story finding needs. It's blocked on BMAD itself, and on v7 the sweep already can't ingest action items (see "Deferred work"). Until both move, a retrospective finding reaches the code only when someone writes it up. [I]
- **For a Windows machine, WSL remains the route.** Nothing on the roadmap promotes native Windows past experimental yet. [I]

## Not yet checked

- bmad-loop's user docs are all read: escalations and sweep 2026-11-11, the configuration reference 2026-11-15, the tickets guide 2026-11-17, the run-state reference 2026-11-21, the CLI reference, setup guide and TUI guide 2026-11-22, the TEA plugin guide 2026-11-24, the roadmap 2026-11-28. Not read: the other contributor docs (adapters, plugin authoring, the game-engine plugin, multiplexer backends, porting, testing, ADRs).
- Whether the TEA plugin's gates flag anything on the tags epic, and what six extra sessions per story cost. Needs a lab run with TEA installed (Experiment 8's `lab8-tea` has it).
- Whether the retrospective override in "Setting it up" changes what the retrospective finds on a loop-driven epic. Needs a lab run.
- ~~Whether BMAD 7.0 ships as 6.13.0.~~ Answered 2026-12-01: it shipped as 7.0.0, with 7.1.0 the same day; no 6.13.0 was published. Not checked: whether bmad-loop's "6.13.0 or newer" floor accepts 7.x, and whether its tickets mode matches the 7.1.0 `tickets/` layout (which rejects the preview layout). [V, P44; ?]
- Tickets mode end to end: Sofia's planning, the per-ticket pauses, and whether an auto retrospective returns `rejected` on the tags epic's B1 defect. Needs v7 installed.
- v7 (P58): ~~whether `tickets.py next` hands Amelia tickets from the next epic once one finishes~~ (it can: with no folder named it covers the whole initiative, and only an epic-level `after` blocks the next epic until the first is `done` [V, P74]). Still open: whether she would build them, and whether the branch rule then halts the worker. `bmad-build-auto`'s step files (only the workflow, contract and help were read). Whether bmad-loop's current repo matches the `bmad-build-auto` contract (`built`, not `done`; checkpoints left to the driver; the text is the same at 7.2.1 and 7.3.0), and whether it can drive Amelia directly. [?]
- Any lab run of bmad-loop or `bmad-build-auto`. The natural test is the tags epic from Experiments 5 to 10, which has the cross-story defect (B1): would a loop commit it?
- ~~Whether bmad-loop reports tokens or cost per story (the author's "cost per accepted change" measure, S3c).~~ *Answered 2026-11-22: `bmad-loop status` shows tokens per story, and `--json` gives raw and weighted counts [V, P43 cli]. Tokens, not dollars; nothing converts them to cost.* *Partly answered 2026-11-15: it tracks each story's weighted token spend for its budget checks [V, P43]; whether that shows up as a per-story report isn't checked.*
- The author says stories within one epic can run in parallel (S3d); bmad-loop clamps parallel runs to 1 today, so that's untested. *2026-11-28: the roadmap lists parallel stories as planned, not started (see "What's coming: the roadmap").*
- ~~Whether bmad-loop has a dry-run mode, a human gate before merge, and retry or time limits.~~ Answered 2026-11-15 from the configuration reference: `run --dry-run`, `[gates]` and story checkpoints, `[limits]` (see "What a good goal needs"). Still open: no setting pauses *after* review and *before* commit, which is where S4 puts its gate. `done_checkpoint` pauses only after the commit.

---

??? info "About this page"

    > **Added 2027-01-02 (P74, BMAD 7.3.0), unattended, not yet reviewed:** "Inside an orchestrated run", from `build-orchestrated.md` read in full, the scope and gating code in `tickets.py`, and Experiment 28's saved transcript. It corrects two lines that said `orchestrate` is limited to one epic. No new lab run.

    > **Added 2026-12-29 (P73, BMAD 7.3.0), reviewed by Carl 2026-12-31:** "Driving Amelia from your own loop", from `autonomous-loop-contract.md` read in full and diffed against 7.2.1. No lab: nobody here has driven Amelia from an outside script using this contract.

    > **"On v7" updated for 7.3.0 on 2026-12-24 (P62), at Carl's go-ahead.** The 7.3 box and the 7.3 additions to "What it means" come from the 7.3.0 loop doc and Amelia's `factory-contract.md`, `build-orchestrated.md` and `workflow.md`. The 7.2.1 text is kept as the record of that release. Checkpoints (P70) and Experiment 28's result added 2026-12-26. Three of its quotes no longer appear in the 7.3.0 tree: "never marks work done", "the user's limit is reached", and the "`built` already unblocks" line.

    > **v7 section added 2026-12-22 (P58, BMAD 7.2.1, with Carl's go-ahead).** "On v7: BMAD's own side" covers the rewritten loop doc, the new `autonomous-loop-contract.md`, `bmad-build-auto`'s workflow and help, Amelia's unattended reference, and the `bmad-loop` installer entry. Everything else on the page still describes 6.12.x (P15) and the bmad-loop repo (P43), and is left as written per the 2026-12-01 decision. One correction to the 2026-12-01 note: checkpoints and `hitl` are honored by the *driver* (Amelia or bmad-loop), not by `bmad-build-auto`, which ignores both. The bmad-loop repo wasn't re-read.

    *How an autonomous development loop works in BMAD: what runs, what it checks, where it stops for a person, and what it can't see. Sources: BMAD's own loop doc (P15, `docs/build/autonomous-development-loops.md` at v6.12.1) and the bmad-loop repo at commit `795a55a` (2026-11-06; latest tag v0.13.2, 2026-10-09) (P43): `README.md`, `docs/FEATURES.md`, and since 2026-11-11 `docs/escalations-guide.md` and `docs/sweep-guide.md`. Tags: [V, Pxx] traced to those files, [V-lab] seen in this project's lab, [I] inferred, [?] unclear. **No bmad-loop or `bmad-build-auto` run has been done in this project's lab;** Amelia's `auto orchestrate` ran once, on a two-story epic (Experiment 28, 2026-12-25). Written 2026-11-10 on demand (Carl asked to understand loops), extended 2026-11-11 with the escalation and sweep guides, and unattended 2026-11-14 with "When a loop is worth it" from the author's 2026-07-11 video (S3c, secondary), plus one open item from S3d; and on demand 2026-11-15 with "Compared with a loop outside BMAD" from Owain Lewis's Loop Engineering tutorial (S4, secondary), then "What a good goal needs" from his Agent Goals and Loops tutorial (S4, secondary); then the same day bmad-loop's `docs/reference/configuration.md` at commit `5721f1e` (2026-11-15), which filled in the goal table and corrected the merge-gate claim; and unattended 2026-11-17 with "On v7: the ticket tree" from `docs/tickets-guide.md` at `5721f1e`; and on demand 2026-11-20 with a contributor's epic-at-a-time habit (S3h, secondary) in "When a loop is worth it"; and unattended 2026-11-21 with "Where a run keeps its memory" from `docs/reference/run-state.md` at `origin/HEAD` `8224d53` (2026-11-16); and on demand 2026-11-22 with "The commands, in the order you'd meet them" from `docs/reference/cli.md` at `8224d53`, then "Setting it up" from `docs/setup-guide.md` and "Watching it: the dashboard" from `docs/tui-guide.md`, both at `8224d53`; and unattended 2026-11-24 with "Adding the Test Architect (TEA)" from `docs/tea-plugin-guide.md` at `8224d53`; and unattended 2026-11-28 with "What's coming: the roadmap" from `docs/ROADMAP.md` at `8224d53`; reviewed by Carl 2026-12-26.*
