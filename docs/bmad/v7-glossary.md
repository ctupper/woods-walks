# v7 Glossary

Terms for BMAD v7 (7.2.1, with the 7.3.0 build changes). The v6.12 terms stay in [glossary.md](glossary.md). Where a word means something different in v7, the entry says so. Most entries point to the v7 page where the term is sourced; the ticket-tree terms come from BMAD's ticket-tree reference (P60).

## Terms

**Activity.** One of the four kinds of help (Clarify, Plan, Build and verify, Learn and adjust). v7 calls them activities, not stages: they "describe the kind of help a skill provides rather than a mandatory pipeline". See [v7-flow.md](v7-flow.md).

**Altitude.** *Changed meaning.* In v7, the planning level of a container: 0 program, 1 initiative, 2 epic. Work starts at the lowest altitude that holds it. (In v6 it meant how high an architecture spine sat.) [P60]

**Amelia (`bmad-agent-dev`).** The developer agent. Since 7.3 she builds herself: spec, build, verify, review, result file. `auto` runs unattended, and `ORCHESTRATE` coordinates fresh workers across an epic. She replaces `bmad-build` and `bmad-build-auto`. See [v7-amelia.md](v7-amelia.md), [loops.md](loops.md).

**Amelia's unattended loop (7.2.1).** Amelia (`bmad-agent-dev`, menu item UNATTENDED) driving ready tickets one at a time through `bmad-build-auto`. She stops when nothing is ready, at a checkpoint, or at the user's limit, but not at an epic boundary. See [loops.md](loops.md) "On v7".

**`[ASSUMPTION: ...]`.** An inline tag for a guess `bmad-facilitate` made, kept until the user confirms it. "A blanket yes leaves individual tags open." See [v7-facilitate.md](v7-facilitate.md).

**`bmad` (the BMad Agent).** The front door, replacing v6's `bmad-help`. It answers from what's installed, routes to or runs skills, and handles setup, updates, modules and the active initiative. See [v7-agents.md](v7-agents.md), [v7-overview.md](v7-overview.md).

**`bmad-build`.** *Deprecated at 7.3 (use Amelia).* The interactive build skill: one story per fresh chat, with clarify, plan, implement, review and present. It stops at `built`. See [v7-build.md](v7-build.md).

**`bmad-build-auto`.** *Deprecated at 7.3 (use `bmad-agent-dev auto`); kept as an alias so bmad-loop setups still work.* The same worker with nobody watching. It blocks instead of asking, never picks its own ticket, and never marks done. See [v7-build.md](v7-build.md), [loops.md](loops.md).

**`bmad-facilitate`.** The shared engine that coaches documents (PRDs, architecture, UX, briefs) for Mary, John, Sally, Winston, Nadia and Clio. It replaces v6's `bmad-prd`, `bmad-architecture` and `bmad-ux`. See [v7-facilitate.md](v7-facilitate.md).

**bmad-loop.** The separate Python driver for unattended runs, offered as an experimental installer module. See [loops.md](loops.md).

**Blocked.** A plan status `bmad-build-auto` writes when it halts, with a `blocked_reason` (17 standard ones). A blocked plan stops every later run of that ticket until someone resets it with `tickets.py mark`. See [loops.md](loops.md).

**Board state.** How a status shows on a board: `planned`, `backlog`, `in-progress`, `review`, `done`, `dropped`. `blocked` shows as `in-progress`; `in-review` and `built` both show as `review`. [P60]

**`built`.** The last status any build writes. A person (through Sofia) or an automation they direct moves it to `done`. A `built` story already counts as a met prerequisite, and so does one still `in-review`. [P60; [v7-build.md](v7-build.md)]

**CAP-N.** *Changed meaning.* A durable capability on an initiative, mapped to its epics and OKRs in the Capabilities Matrix. (In v6, a capability in `SPEC.md`.) See [v7-facilitate.md](v7-facilitate.md), [P60].

**Capabilities Matrix.** A 7.2 section of the initiative PRD mapping each `CAP-N` to the epics that own it and the `OKR-N` it moves. See [v7-facilitate.md](v7-facilitate.md).

**Checkpoints (`plan_checkpoint`, `done_checkpoint`).** Entry fields telling a *driver* to pause for a person before a build or after it. At 7.2.1 the build skills ignore them. At 7.3 Amelia honors both herself: in `auto` mode `plan_checkpoint` stops an unrefined ticket at `ready-for-dev`, and `done_checkpoint` flags the `built` ticket for sign-off. The old `bmad-build-auto` still ignores them. (v6 had `spec_checkpoint`.) [P60, P70; [loops.md](loops.md)]

**Companions / sources.** Frontmatter lists on a ticket. `sources:` are the upstream documents Sofia distilled into it, and only she re-reads them. `companions:` are downstream documents (UX, architecture) read beside the ticket. [P60; [v7-sofia.md](v7-sofia.md)]

**Container.** A program, initiative or epic folder. It holds its own ticket file, `.memlog.md`, document run folders, its retrospective, and a `tickets/` folder with its breakdown. [P60]

**`covers`.** The verbatim requirement or capability ids a ticket delivers. `tickets.py trace` checks them. [P60; [v7-sofia.md](v7-sofia.md)]

**Deferred (`deferred:`).** Findings a build set aside: pre-existing issues, edits to `AGENTS.md` or `CLAUDE.md`, unverified medium or high findings. Written into the plan's frontmatter, "not a backlog". The driver or Sofia decides what to do with them. See [loops.md](loops.md).

**Done when.** Three to six observable checks on a ticket, judged at closure and in the retrospective. [P60]

**`dropped`.** Cancelled work, set by Sofia with a dated `Dropped:` note. It's never deleted, so ids are never reused. [P60; [v7-overview.md](v7-overview.md)]

**`bmad-distill`.** 7.3's replacement for `bmad-ingest`: combines sources, conclusions first, linked back to the original passages. [V, P61 CHANGELOG]

**EARS.** The requirement sentence patterns used since 7.2: `The <system> shall …`, `WHEN …`, `WHILE …`, `IF … THEN …`, `WHERE …`, or combined. See [v7-facilitate.md](v7-facilitate.md), [v7-sofia.md](v7-sofia.md).

**Epic.** One cohesive capability, holding its stories, spikes and bugs (altitude 2). It can stand alone without an initiative. [P60]

**Epic inception.** The just-in-time step where Sofia details the epic about to be built: she refines its requirements, offers an epic PRD, UX or architecture document, and writes Refined Stories. "Later epics stay thin." See [v7-flow.md](v7-flow.md).

**Extension.** A template that `extends:` a shipped one with only additions, so upstream updates still arrive. It's the recommended way to customize a document. See [v7-facilitate.md](v7-facilitate.md).

**Facilitation modes.** `freeform` (default), `step-by-step` and `fast`, switchable mid-run. See [v7-facilitate.md](v7-facilitate.md).

**Fidelity check.** The check before an HTML view is shown: nothing in it the document doesn't support, nothing settled that it drops. See [v7-facilitate.md](v7-facilitate.md).

**Frozen block / intent contract.** The locked part of a build plan. In `bmad-build` it is still `<frozen-after-approval>`, which only the human changes. In `bmad-build-auto` it is `<intent-contract>`, which review repairs may never touch; a defect rooted there halts as `intent gap`. [V, 7.2.1 plan templates; [loops.md](loops.md)]

**`hitl`.** "Human in the loop": an entry where a person does part of the work. Amelia's loop skips it and bmad-loop pauses on it; spikes default to `hitl: true`. [P60; [loops.md](loops.md)]

**Initiative.** A product effort grouping related epics (altitude 1), with its own PRD and architecture if wanted. [P60]

**Intent gap.** A missing product decision the build can't settle. Interactive builds ask; `bmad-build-auto` saves its attempt as a `.patch`, reverts, and blocks. See [loops.md](loops.md), [v7-build.md](v7-build.md).

**INV-N.** A pass-or-fail invariant on a ticket that all child work must obey (also `RULE-N`, legacy `C<n>`). [P60]

**Leaf file.** A story, bug or spike markdown file in an epic's `tickets/` folder, or in `backlog/` if it has no epic. Once it exists, it's the source of truth for builds. [P60]

**Memlog (`.memlog.md`).** *Narrower in v7.* An append-only log per container, from which Sofia re-derives Requirements. `bmad-facilitate` keeps none; its draft document is the only state. See [v7-sofia.md](v7-sofia.md), [v7-facilitate.md](v7-facilitate.md).

**OKR-N.** A measurable key result with Passable and Good bands, defined in the PRD and cited by requirements and architecture decisions. See [v7-facilitate.md](v7-facilitate.md), [P60].

**Oneshot / full.** *7.2.1 only; Amelia has no route.* The two build routes, picked by size: under about 100 estimated lines goes `oneshot` (no plan approval). `full` replaces v6's `dispatch`. See [v7-build.md](v7-build.md).

**ORCHESTRATE.** Amelia's mode for an epic or several stories: a thin parent session dispatches fresh workers on the ready frontier, runs independent stories in parallel worktrees, and reviews the integrated branch. See [loops.md](loops.md).

**Plan (`<type>-<slug>-plan.md`).** *Replaced by the result file at 7.3 (old plans still read).* The per-ticket build plan beside `tickets.toml`. It holds the live `status`, `baseline_revision`, route, risk and deferred findings, and it never goes to a tracker. It replaces v6's build spec. [P60]

**Program.** Altitude 0: a container grouping several initiatives under shared outcomes. Build commands refuse to run on one directly. [P60]

**Quick / thorough review.** *7.2.1; at 7.3 these mean `medium` and `high`.* Build review depths. `quick` (default) is one lens checking criteria, the repo's rules and bugs. `thorough` adds Blind Hunter, Edge Case Hunter, Verification Gap and Intent Alignment. See [v7-build.md](v7-build.md).

**Ready lists.** What `tickets.py next` or Sofia's "what's next?" returns: Blocked, In progress, Ready to refine, Ready to start. A ticket is ready to start once its prerequisites are `in-review`, `built` or `done`. [P60]

**Result file (`<slug>-result.md`).** Amelia's record of a build since 7.3, beside the ticket or spec: status, `baseline_revision`, proof per acceptance criterion, `## Review` and any `Ruling:` lines. See [v7-amelia.md](v7-amelia.md).

**Review levels (`none` / `low` / `medium` / `high`).** 7.3 review depths for Amelia and `bmad-code-review`. `medium` is the default: fresh reviewers, a spec-blind first pass. `high` is four role reviews plus a gap sweep. See [v7-amelia.md](v7-amelia.md).

**Refined Story.** A story leaf file Sofia writes at epic inception: EARS requirements, invariants and boundaries, a verification table, `context:` paths. It's marked `refined: true` once you approve it. [P60; [v7-sofia.md](v7-sofia.md)]

**Repo store / tracker store.** Where tickets live. The repo store is the default and the only one `tickets.py mark` and unattended runs accept. On a tracker store, status goes through Sofia and `tickets.py mirror`. [P60; [loops.md](loops.md)]

**REQ ids (`E0X-REQ-xx`, `REQ-NN`).** Atomic EARS requirements on an epic or story, cited from the PRD through the retrospective. (Legacy `R<n>`, `FR`.) [P60; [v7-sofia.md](v7-sofia.md)]

**Retrospective.** End-of-epic review against the epic's goals, from commits, diffs and plans. Verdict `accepted`, `accepted-with-open-items` or `rejected`. `built` counts as finished for it. See [v7-flow.md](v7-flow.md). *At 7.3 it improves the agents' environment from any scope (session to project) and no longer reviews code; epics still get a verdict.* [V, P69]

**Ruling.** A small, reversible judgment call Amelia made alone, recorded as `Ruling: <decision> - <why> - <cost if wrong>`. See [v7-amelia.md](v7-amelia.md).

**Risk.** `low`, `medium` or `high` business impact if the change is wrong, set per entry. `bmad-build-auto` never lowers it. bmad-loop uses it to pick review depth. [P60; [loops.md](loops.md)]

**Sofia (`bmad-agent-po`).** The Product Owner agent, new in v7. She sizes work, writes and slices tickets, keeps status, takes mid-flight changes, and marks work done or dropped when you say so. See [v7-sofia.md](v7-sofia.md).

**`spec_lint.py`.** *Removed at 7.3.* The 7.2 advisory linter for EARS and plain-language rules, run by seven document templates at Finalize. It nudges rather than blocks. See [v7-facilitate.md](v7-facilitate.md).

**Stakes.** How `bmad-facilitate` sizes its review: hobby, internal, pitch, publication, launch, regulated or contracted. See [v7-facilitate.md](v7-facilitate.md).

**Story.** "One complete capability a person can see working end to end", about 500 changed lines per build session. A story that grows stays one ticket. See [v7-flow.md](v7-flow.md), [v7-overview.md](v7-overview.md).

**Template / rubric.** A template is a document's definition in markdown: sections, coaching comments, `done when`, frontmatter. A rubric scores it at review. The Method module ships 35 templates. See [v7-facilitate.md](v7-facilitate.md).

**Ticket.** The spec at its level: a program, initiative or epic file, or a story, bug or spike. It's "the single source of truth at its level". See [v7-sofia.md](v7-sofia.md), [v7-overview.md](v7-overview.md).

**Ticket tree.** The whole structure of containers, `tickets.toml` files, leaf files and plans under the output folder. It replaces v6's `epics.md` and `sprint-status.yaml`. [P60]

**`tickets.py`.** The script every skill uses to read and write the tree. It prints one JSON object per call. Main commands: `next`, `status`, `trace`, `find`, `mark`, `note`, `add`, `move`. Exit 2 means the store forbids the operation. [P60]

**`tickets.py trace`.** Checks that declared requirements, OKRs and `context:` paths are covered, that every invariant a ticket cites exists, and that plans keep their ids. It doesn't check that each declared invariant is cited by some story. In the lab it caught missing coverage but passed two unordered stories on the same code, and it exits 0 either way. See [v7-sofia.md](v7-sofia.md), Experiment 27.

**`tickets.toml`.** A container's breakdown in build order: `[[entry]]` in an epic, `[[epic]]` in an initiative, `[[initiative]]` in a program, never mixed. [P60]

**Toolsmith.** v7's module for building your own skills, agents and modules, replacing v6's BMB. See [v7-overview.md](v7-overview.md).

**`unknown`.** An entry field holding an unresolved question; the entry stays blocked until it's answered and removed. [P60]

**View (HTML).** The reader-shaped HTML page `bmad-facilitate` can build at Close. In 7.2 it's "a creative, interactive projection"; the markdown is the record behind it. See [v7-facilitate.md](v7-facilitate.md).

## Gone in v7

v6 terms with no v7 counterpart, or renamed: `SPEC.md` and `bmad-spec` (now the ticket and Sofia; Spec Law lives on in Sofia's ticket rules), the five-field Kernel, `stories.yaml` and Story Breakdown (now `tickets.toml` and epic inception), `epics.md` and `sprint-status.yaml` (the ticket tree), the readiness gate and sprint change proposal (Sofia's validate and mid-flight change), `bmad-prd` / `bmad-architecture` / `bmad-ux` (`bmad-facilitate`), Coaching/Fast path (facilitation modes), `addendum.md`, `bmad-help` (`bmad`), BMB (Toolsmith), two-letter menu codes such as `BD` (full-word codes such as `BUILD` remain), `spec_checkpoint` (`plan_checkpoint`), `dispatch` (`full`), the Acceptance Auditor lens. See [v7-preview.md](v7-preview.md), [v7-flow.md](v7-flow.md), [v7-build.md](v7-build.md), [v7-agents.md](v7-agents.md). [I on the pairings where a page doesn't state them one to one]

---

??? info "About this page"

    > **Updated for 7.3.0 on 2026-12-24** (P61 to P64): new entries for Amelia, ORCHESTRATE, the result file, review levels, Ruling and `bmad-distill`, plus deprecation tags on `bmad-build`, `bmad-build-auto`, oneshot/full, Plan and quick/thorough. Frozen block / intent contract and Deferred still describe 7.2.1.

    *Describes BMAD-METHOD **v7.2.1**. Entries restate what the linked v7 pages already tag; [P60] marks terms taken directly from `docs/reference/ticket-tree.md` at tag `v7.2.1`, read in full for this page. Two plan-template greps (both `plan-template.md` files) settled the frozen-block entry. Written 2026-12-22 at Carl's go-ahead; corrected the same day from an Antigravity review (`trace`, Spec Law, menu codes).*
