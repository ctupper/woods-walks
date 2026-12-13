# v7: Building a Story

The v7 counterpart of [build-step-by-step.md](build-step-by-step.md). The v6 page stays as it is; this page describes `bmad-build` and `bmad-build-auto` at 7.1.0.

!!! tip "TL;DR"
    `bmad-build` still runs clarify, plan, implement, review, present, and still judges review findings one by one. Three things changed. **The route is picked by size, not by risk:** under 100 estimated lines goes `oneshot` (no plan approval), and v6's "anything irreversible" test is gone. **Review defaults to `quick`**, one subagent that checks the acceptance criteria, the repo's rules and bugs, on both routes. **A build stops at `built`**, which already unblocks dependent stories; a person marks done. The ticket and its companions are the context, with no compiled epic context. `bmad-build-auto` is the same worker without the human: it blocks instead of asking. [V, P50, P45]

## How it starts

- `SKILL.md` is a launcher, as in v6. It runs `render_skill.py` with `--require-version 2`, and an invocation can name a route (`oneshot`, `full`) or a review (`none`, `quick`, `thorough`; "skip review" means `none`). [V, P50 `SKILL.md`]
- The skill's description says when *not* to use it: "obvious, low-risk mechanical maintenance" such as typo-only or formatting-only edits, and "version-control operations that only record existing work". [V, P50]
- **What it builds, in order of precedence:** a file or ticket the user names; the conversation or a ticket ref in the branch name; otherwise `tickets.py next`, the first `ready_to_start` story in the tree. If plans are already started, it lists them and asks. [V, P50 `step-01-clarify-and-route.md` Intent check]
- Step 1 does no intent interview: "Do not conduct an intent interview here." Gaps wait until step 2 has investigated. It halts on a dirty tree or a branch that doesn't fit, and offers to split a multi-goal request, with the deferred goals appended to `deferred-work.md`. [V, P50] (The docs describe a "60-second micro-preamble" for free-text requests; that is Amelia's, the agent, not this skill's step 1. [V, P50 `implementation-skills.md`; I on the attribution])

## The context: the ticket is the context

*Moved here from [build-step-by-step.md](build-step-by-step.md) on 2026-12-03 (first written 2026-12-01 as P45).*

**The compiled `epic-<N>-context.md` is gone.** `bmad-build` at 7.1.0 has no `compile-epic-context.md` or `sync-sprint-status.md`, and no 800 to 1,500 token target. [V, P45 `skills/method/bmad-build/` file list] For a ticket from the tree, step 1 resolves it with `tickets.py find`, reads the story file (or the entry's fields) **and the epic file in full**, and treats them as the intent. "Do not re-read `sources:` (the ticket already distills them)." It then reads "the `References` and `companions:` relevant to this change (such as UX `DESIGN.md`, `EXPERIENCE.md`, mockups, and architecture contracts)", and follows `parent:` only when the epic defers something upward. [V, P45 `step-01-clarify-and-route.md` lines 49–51]

**The distilling moved to planning time, into the ticket.** Sofia's template says an epic file holds "only the reconciled contract": Outcome, concise `R<n>`, `C<n>`, `Done when`, Boundaries, typed References and Notes. "Full PRD prose, journeys, seed lots, ADs, and UX mockups stay backlinked in `companions:` or `sources:`, never copied in." [V, P45 `bmad-agent-po/assets/ticket-template.md` line 19] By default, Refined Story files with Given/When/Then criteria citing epic `R<m>` are written at epic inception. [V, P45 same file, line 20] **[?] re-check at 7.2.1:** the `R<n>` and `C<n>` lines became `REQ` and `INV` ids carried over from the PRD.

**Run documents tied to the ticket are loaded too.** Step 1 lists the `<type>-*/` run folders in the initiative and epic folders and loads each main document whose `ticket` names this story and whose `container` matches. When such a document lists test files, the plan must include the work that turns them green and a command that runs each one; "a failure blocks completion." [V, P50 step-01 INSTRUCTIONS 1]

**Continuity follows declared dependencies, not story order.** At 6.12.x, the build read the most recent `done` lower-numbered spec. At 7.1.0, it reads the plans of the story's `after` ids that are plain numbers, meaning entries in the same epic. A ref like `1.5` points to another epic and isn't loaded. [V, P45 step-01 line 61] What it takes from those plans differs by skill [V, P50]:

| Skill | Carried forward from each earlier plan |
|---|---|
| `bmad-build` | Code Map, Design Notes, Plan Change Log, task list |
| `bmad-build-auto` | Code Map, Design Notes, **Implementation Notes**, Plan Change Log, **Tasks & Acceptance** |

So the unattended worker sees more of the earlier story's surprises (Implementation Notes) than the interactive one does. [I]

There's a second, explicit channel: when a build "leaves something a later ticket of the same epic must act on", it adds one line with `tickets.py note`. That's the only ticket write a build may make: "Never write to a ticket file, and never run `pull` or `mark`." [V, P45 step-01 line 53] (`bmad-build-auto` may run `mark`, but only inside its HALT to record `blocked`. [V, P50 auto `workflow.md` HALT])

**Sofia's side** (P46, her `spec.md`, `slice.md`, `validate-checks.md`). Several written rules aim at what reaches the build:

- **Which list a document goes in is fixed by its role.** Upstream intent inputs go in `sources:`. "Downstream build or verification contracts (`prd-*`, `DESIGN.md`, `EXPERIENCE.md`, `arch-*`, `contract.yaml`, test docs) go in `companions:`". [V, P46 `spec.md` Companions] So an architecture document is a companion by rule, and the build reads the relevant companions. [I]
- **Spec Law 7: "Every load-bearing source claim lands in the ticket or a companion."** "Load-bearing" means a downstream consumer "would change a decision without it". [V, P46 `spec.md`] Whether Sofia keeps to it on a large input is open. [?]
- **Stories must cite the contracts.** "Every UI-bearing entry cites every UX artifact that exists for the epic … plus any relevant `arch-epic` / `contract.yaml` / `AD-n` anchors". The UX half is a mandatory check; the architecture half is "relevant" only. [V, P46 `slice.md`, `validate-checks.md`; I on the asymmetry]
- **Stories that share code are ordered.** "Stories touching the same code form one ordered lane"; items with no dependency path must share "no code, config, schema, or setup; else add an `after` or merge them". [V, P46] Those stories get an `after` chain, so the build loads the earlier plans. [I]
- **Specialists are offered at real stakes only.** At hobby stakes Sofia skips the offer of Sally or Winston. [V, P46 `slice.md`]

What this changes, inferred and not lab-tested:

- **The compiled-context risk is replaced by a linking risk**, narrowed by Sofia's rules to two cases: a decision that lives only in an intent input (a brief, notes, a transcript) and never reached the ticket, and code overlap Sofia couldn't see at planning time (the B1 shape: an aliasing bug that only shows up across stories). [I]
- **Continuity can skip stories.** A story with no `after` on its predecessor gets no earlier plan at all, even within the epic. Combined with `built` unblocking dependents, the cross-story window depends on how carefully `after` is declared. [I]
- **Experiments 23 and 24 are 6.12.x-only.** They tested the compiler v7 removed. [I]

## Plan

- **Investigate first, ask later.** Step 2 sends deep searches to subagents ("return short summaries only") and writes what the work needs into the Code Map. It may not ask the human during investigation; it keeps looking in the ticket, companions, repo and history "until those sources have nothing more to say". [V, P50 `step-02-plan.md` 2]
- **A codebase research document is evidence, not truth.** Its claims are re-checked against the current code when the plan rests on them or the cited file changed since the document's commit (`git diff --stat <commit> -- <path>`). [V, P50]
- **`risk`** (`low`, `medium`, `high`: "the business impact if this change is wrong") is scored and written to the plan. A ticket's own `risk` is the floor: the interactive build goes below it "only when the user says so", the unattended one "never". [V, P50 step-02 both skills] It is shown at Checkpoint 1. **Nothing in the skill reads it to change the route or the review.** The template says "a CI process can read it to decide how much review the change gets". [V, P50 `plan-template.md`; grep of `bmad-build/` for `risk`]
- **Design rules for the plan:** the simplest design that does the job, "no speculative structure"; say in Design Notes whether to keep repeating code or consolidate; name later tickets of the epic that this change could reach into under **Never**. Every acceptance criterion of a Refined Story, measurement checks included, must stay covered. [V, P50 step-02 4]
- **Intent gaps become Open Questions**, never assumptions in the frozen block. Each is asked as a numbered question with options; answers go into `<frozen-after-approval>` as decisions. [V, P50 step-02 4, 6]
- **Checkpoint 1** (full route only): summary, `risk` and why, token count if over 1600. Choices: approve and continue, **approve and stop** (leave it `ready-for-dev` for a fresh session), or review the plan first. On approval the frozen block is locked: "only the human can change it." [V, P50 step-02]

**Three size numbers, measuring different things** [V, P50]:

| Number | What it sizes | Where |
|---|---|---|
| 900–1,600 tokens (template targets 900–1,300; 1,600 is the flag) | The plan file | `workflow.md` Scope Standard; `plan-template.md` |
| ~500 changed lines, excluding tests | One build session | `implementation-skills.md` help doc |
| 100 estimated lines | The oneshot/full route cut | `customize.toml` `route_selection` |

**A story's slices are the plan's tasks, never tickets.** "On a large story the first tasks are usually a tracer bullet, the thinnest path through every layer the story touches, working end to end." A story too big for one session is worked across sessions "from the same plan, ticking each one off". [V, P50 `workflow.md` Scope Standard]

## The route: by size, not by risk

The default `route = "auto"` decides after planning, from the evidence already gathered, "with no further reading and minimal extra reasoning": [V, P50 `customize.toml`]

> estimate the lines of code to add or modify. 100 lines or fewer: oneshot. Otherwise: full. If the change touches more than five files and is not simple or mechanical, consider upgrading to full.

- **`oneshot`**: implement in this session, no subagent, a minimal plan (Intent, Implementation Notes), **no Checkpoint 1**, review, commit. [V, P50 `step-oneshot.md`, step-02 3]
- **`full`**: the full plan, Checkpoint 1, a context-free implementation subagent, review, present. [V, P50]
- A team can pin either route, or rewrite `route_selection` ("Replace the whole instruction to change the rule"). [V, P50]

**Compared with v6.12.0.** The release chose from three written facts: intent gaps, irreversibles (migrations, data mutation, external side effects, deploy triggers) and footprint ([build-step-by-step.md](build-step-by-step.md), "Route choice"). At 7.1.0 the word "irreversible" appears nowhere in `bmad-build`. [V, P50 grep] The oneshot "stop and replan" trigger also shrank to one case: "the request left out something the user would notice in the result". v6's other two triggers (needs something irreversible, growing beyond the plan) are gone. [V, P50 `step-oneshot.md`] Skipping Checkpoint 1 on oneshot isn't new; what changed is who qualifies. [I]

**So by default a 20-line migration goes oneshot**: no plan approval, implemented in the main session, quick review. Unless the team pins `full`, or the person asks for it, the only brake is the line estimate. [I]

## Implement

- `baseline_revision` (the full commit id) is captured before any change and never overwritten on resume. [V, P50 `step-03-implement.md`]
- The full route hands the plan to a context-free subagent: "the plan is the sole source of truth". The dispatch must not add goal restatements, file lists, acceptance criteria or house rules, because those already live in the plan. The subagent loads the plan's `context:` files itself and may not call `bmad-build`, `bmad-build-auto` or `bmad-agent-dev`. [V, P50 `customize.toml` `implementation_handoff`; step-03]
- Then the main session writes the diff to a temp file and reads it: "Judge against the diff, not just the implementation subagent's report." It runs the plan's Verification commands; "a failing command is unfinished work". [V, P50 step-03]
- **Matrix test audit**: every row of the I/O & Edge-Case Matrix needs a test that ran and passed. A test that exists but was skipped, filtered or disabled "counts as missing". Never edit the expectation to match the code. [V, P50 step-03]
- "Acceptance criteria are judged at review, not here." [V, P50 step-03] At 6.12.0 step 3 itself verified each criterion. [V, P18r via [build-step-by-step.md](build-step-by-step.md)]

## Review

**Defaults:** `review = "quick"` in both skills. `auto` would pick quick for oneshot and thorough for full, but **`auto` is not the default**, so a full-route build gets the quick review too unless someone asks. [V, P50 `customize.toml`, step-04, `step-oneshot.md`]

| Depth | Lenses | What each reads |
|---|---|---|
| `none` | none | "throwaway prototypes only" (help doc) |
| `quick` (default) | **Quick**, one context-free subagent | The plan, its `context:` files, the repo's agent instruction files (`AGENTS.md`, `CLAUDE.md`), the diff. Reports "unmet acceptance criteria, broken rules, and bugs." (At 7.2.1 it also gets the traced requirements, and the wording changed.) |
| `thorough` | **Blind Hunter** | The diff only. A finding floor, `min(floor(sqrt(kB)+1), 10)`; "If you have zero findings, re-check". |
| | **Edge Case Hunter** | The diff; then the plan's Intent and Tasks & Acceptance, read last, as "testimony, not evidence", to falsify each claim (`claims-check.md`). Also a deletion check. |
| | **Verification Gap** | The diff. Behavior that "could break later without any test failing"; each gap names a specific regression. |
| | **Intent Alignment Auditor** | The verbatim Intent and the diff. Descriptive only: readings of the intent, which one the diff implements, where they diverge. |

[V, P50 `customize.toml`, `review-prompts/verification-gap.md`, `references/claims-check.md`; `review-choices.md`]

- **The Acceptance Auditor is gone.** At thorough depth no lens is told to check each acceptance criterion as such. Edge Case Hunter tries to falsify the plan's claims, and Intent Alignment compares readings. The quick lens is the one that explicitly checks unmet criteria. [V, P50; I that thorough is not a strict superset of quick on criteria] **[?] re-check at 7.2.1:** the Verification Gap lens is now told to report any traced requirement or invariant whose changed behavior has no test. So thorough review does check requirement ids now, for test coverage.
- (The docs call quick review a "self-review" ([v7-flow.md](v7-flow.md)). In the skill it is a separate context-free subagent. [V, P50; P48])

**Triage is v6's, with the spec renamed the plan.** Reviewers' severities are discarded. The main session verifies each finding at the cited code and gives one verdict (`high`, `medium`, `low`, `false`, `maybe-false`); every finding gets a row in `## Review Triage Log`. A finding that matches an earlier logged row (a loopback or resumed review) is marked `carried` and keeps its verdict. Survivors are grouped by root cause and routed: **intent_gap** (revert, ask the human, replan), **bad_plan** (revert, amend outside the frozen block, log it in `## Plan Change Log` with KEEP instructions, re-implement), **patch** (sent back to the same implementer subagent), **defer** (to `deferred-work.md`). Loopbacks stop after 5. [V, P50 step-04] Two v7 additions: a finding is out of scope only when "the intent itself excludes it", not the plan's scope section; and a gap finding from the Verification Gap lens "arrives pre-verified" and skips re-checking. [V, P50 step-04 Classify]

**Another pass.** Hand a `built` plan back to `bmad-build` to review it again; once it's `done`, use `bmad-code-review` (defaults to thorough). "Real findings on a third pass point to a weak spec or inconsistent repo rules — fix those upstream instead of looping review." [V, P50 `review-choices.md`]

## Present: stop at `built`

Step 5 ticks the finished tasks, sets the plan to `built`, makes a local commit if the tree is dirty, and prints a one- or two-sentence summary. It never pushes. It offers a PR, `bmad-walkthrough`, or another change. [V, P50 `step-05-present.md`] Done is a person's call, through Sofia's `tickets.py mark`; no sprint-status file exists to drift, and `bmad-code-review` never changes a plan's status. [V, P45] A story at `built` already unblocks the stories that depend on it ([v7-flow.md](v7-flow.md)). [V, P48]

## `bmad-build-auto`: the same worker, unattended

An "internal single-ticket worker for teams building their own custom factory or unattended loop harness", "not recommended for direct interactive invocation". [V, P50 `help/unattended-builds.md`] It is what `bmad-loop` dispatches ([loops.md](loops.md)).

- **Every place `bmad-build` would ask, it halts as `blocked`** with a named condition: `ticket not resolved`, `unclear intent`, a dirty tree, `version-control metadata not writable`, `no subagents`, `intent gap`, `review repair loop exceeded 5 iterations (non-convergence)`, `patch verification failed`. For a ticket, the halt runs `tickets.py mark … blocked`; every halt writes `## Auto Run Result` with a `Status:` line that must match the frontmatter. [V, P50 auto `workflow.md`, step-01, step-04]
- **One ticket per run:** "never advance to a different ticket regardless of outcome." [V, P50 auto step-01]
- **Subagents are mandatory and blocking.** Never backgrounded: "there is no event loop to resume a yielded turn, so a backgrounded subagent never hands control back and the run stalls." [V, P50 auto `workflow.md`]
- **An intent gap keeps the work.** The attempted change is saved as a `.patch` beside the plan before the code is reverted, so a human can apply it if the intent matches. [V, P50 auto step-04; help doc]
- **A stricter readiness bar:** "Surface-anchored: ACs observe the outermost surface the intent references — never a more internal proxy for it." [V, P50 auto `workflow.md`] The interactive skill doesn't list it. [V, P50]
- **Multi-goal is a warning, not a stop:** `multiple-goals` or `oversized` go into frontmatter `warnings`. `Halt after planning.` in the prompt stops at `ready-for-dev`. [V, P50 auto step-01, step-02]
- **Deferred findings stay in the plan** (a `deferred:` frontmatter list), not `deferred-work.md`. [V, P50 auto step-04]
- **Follow-up review is computed.** On a first pass `followup_review_recommended` is `true` if any patched finding was `high`, or two or more `medium`. On a follow-up pass (a `built` or `done` plan handed back), only a patched `high` counts: "patch volume is never grounds." A `true` must name the specific unverified risk. [V, P50 auto step-04 Finalize]

## Compared with v6

| | v6.12.0 ([build-step-by-step.md](build-step-by-step.md)) | v7.1.0 |
|---|---|---|
| Working file | Spec file | Plan file `<type>-<slug>-plan.md` |
| Context for an epic story | Compiled `epic-<N>-context.md` (800–1,500 tokens) | Ticket + epic in full + relevant companions |
| Continuity | Most recent `done` lower-numbered spec | Plans of same-epic `after` ids, plus `tickets.py note` |
| Route gate | Intent gaps, irreversibles, footprint | Line estimate (≤100 → oneshot), >5 files as a nudge |
| Oneshot replan triggers | Missed gap, irreversible, growing | Missed gap only |
| Default review | Dispatch: 3 layers; oneshot: Blind Hunter | Both routes: Quick (1 lens) |
| Acceptance check | Step 3 verifies each AC; Acceptance Auditor in code review | Quick lens at review; no Acceptance Auditor |
| Risk | Not scored | `risk` scored and shown, not acted on |
| End state | `done` | `built`; a person marks done |
| Change log | Spec Change Log | Plan Change Log |

[V on v7 cells, P50 and P45; v6 cells from [build-step-by-step.md](build-step-by-step.md)]

## What this means

All [I], not lab-tested on 7.1.0:

- **v7 moved the safety decision from the skill to the team.** v6 refused oneshot for anything irreversible. v7 offers `risk`, `route`, `review` and lenses as levers, and defaults every one of them toward speed. A team that installs and runs gets oneshot plus quick review on small risky changes. For a regulated or legacy setting, pinning `route = "full"` and `review = "thorough"` (or wiring `risk` into the review choice) looks like the first customization to make.
- **The per-story review got thinner, and the cross-story one didn't change.** Combined with [v7-flow.md](v7-flow.md)'s finding (`built` unblocks dependents), the retrospective is still the only place a two-story defect like B1 is looked for.
- **Two v6 gaps from Experiment 5i look unchanged:** a `false` verdict still has no expiry, and a `bad_plan` amendment is logged with KEEP instructions but nothing records a frozen bullet whose *mechanism* changed without changing output. Not re-tested.
- **The unattended worker remembers more than the interactive one** (Implementation Notes carried forward), and is held to a stricter acceptance-criteria rule (surface-anchored). That fits builds nobody is watching.

## Not yet checked

- `bmad-build-auto` steps 02 and 03 in full, and step 04 before line 100. [?]
- `edge-case-hunter.md` and `deletion-check.md` beyond the claims-check hook. [?]
- What `tickets.py find` returns as `risk` when a ticket sets none. [?]
- Whether the "Surface-anchored" rule is truly absent from the interactive build or implied elsewhere. Grepped `workflow.md` only. [?]
- Any of this run on 7.1.0. A lab could pin nothing and build a small migration-shaped story to see whether it goes oneshot. [?]

---

??? info "About this page"

    > **[?] re-check at 7.2.1 (re-pinned 2026-12-12).** The route settings, review defaults, lens names and end state look unchanged in the diff. 7.2.0 changed what the plan carries: requirement, invariant and OKR ids are copied from the story into the plan (`Traces`), the edge-case table gains an ID column, and acceptance criteria use `WHEN ... shall`. Reviewers now receive those ids. `bmad-build` also no longer asks whether loose work belongs to an initiative. Affected claims are marked, not rewritten.

    *Describes BMAD-METHOD **v7.1.0** (tag `v7.1.0`, worktree `labs\BMAD-METHOD-v7.1.0`). Source P50 in `../sources.md`: `skills/method/bmad-build/` (`SKILL.md`, `workflow.md`, all five step files, `step-oneshot.md`, `plan-template.md`, `customize.toml`, `review-prompts/verification-gap.md`, `references/claims-check.md`), `skills/method/bmad-build-auto/` (`workflow.md`, `step-01-clarify-and-route.md`, `step-04-review.md` lines 100–174, `help/unattended-builds.md`, `customize.toml` keys, step-02 grepped), and `skills/method/bmod-method/help/review-choices.md` and `implementation-skills.md`. The context section moved from [build-step-by-step.md](build-step-by-step.md) (P45, P46, 2026-12-01). Tags: [V] traced to those files, [I] inferred, [?] unchecked. No lab has run 7.1.0. Fourth v7 page (Carl's 2026-12-01 decision: v6 pages kept, v7 pages beside them). Drafted 2026-12-03 with Carl present; not yet reviewed.*
