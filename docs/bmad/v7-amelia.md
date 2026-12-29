# v7: Building with Amelia (7.3)

From 7.3, Amelia (`bmad-agent-dev`) is how BMAD builds. [v7-build.md](v7-build.md) stays as the record of `bmad-build` and `bmad-build-auto` at 7.2.1, which 7.3 deprecates. Unattended and epic-wide runs are in [loops.md](loops.md) "On v7".

!!! tip "TL;DR"
    In 7.3 one agent does the building. Amelia takes a ticket, a spec or a plain request. With no spec she drafts a short one with you first. She builds straight from the spec with behavior tests, with no separate code plan and no oneshot/full route. Then she verifies at the real boundary (the running app, API or CLI where possible) and reviews at `low`, `medium` (default) or `high`. She fixes confirmed findings in one pass and writes a `<slug>-result.md` with proof for each acceptance criterion. Like before, she stops at `built`, commits locally and never pushes. The same agent also debugs, refactors, simplifies, writes end-to-end tests, and can orchestrate a whole epic. [V, P63]

## What she does

Her menu at 7.3.0 [V, P63 `customize.toml`]:

| Code | What it's for |
|---|---|
| BUILD | "Implement, verify, and review a known change, ticket, spec, feature, clear fix, or external review patch directly in this session" |
| ORCHESTRATE | A large build, several stories or an epic, through fresh workers (see [loops.md](loops.md)) |
| REFACTOR, SIMPLIFY | Restructure against a green test baseline; clean up a recent diff |
| DEBUG | Reproduce, isolate the root cause, then fix |
| TEST | "Write black-box E2E, API, or browser regression tests without altering product code" (replaces the retired `bmad-qa-generate-e2e-tests`) |
| REVIEW, WALKTHROUGH, RETRO, CUSTOMIZE | Route to `bmad-code-review`, `bmad-walkthrough`, `bmad-retrospective`, `bmad-customize` |

Five settings change how she runs: `interactive` (on by default; off means `auto`), `orchestrator`, `review`, `review_model` and `commit` (`local` or `none`). Each can be set per request ("auto", "orchestrate", "review=high") or saved through `bmad-customize`. [V, P63 `SKILL.md`, `customize.toml`]

## One build, start to finish

[V, P63 `references/build.md`, `verify-review.md`, `finalize.md`, unless tagged]

1. **Read and check readiness.** She reads the input in full, plus its linked `context:`, references, companions and repo guides (`TESTING.md`, `ARCHITECTURE.md`, ADRs). She traces callers and sibling code. With no ticket or spec, she drafts a short `spec-<slug>.md` with you before touching code. If recon shows the work needs slicing, UX or architecture first, she says so and offers a specialist instead. [V, P63 `spec.md`] Unattended, an unclear request with no spec stops as `blocked`.
2. **Implement and test.** She records `baseline_revision`, marks the ticket `in-progress`, and won't edit `main`/`master` or files with someone else's uncommitted changes without asking (unattended: blocks). For a bug, she reproduces "the exact reported failure at the real symptom seam" before editing production code. Tests use "independent expected values (never mirroring the implementation formula)", and she confirms they "catch a real failure rather than passing vacuously".
3. **The spec stays fixed.** Ticket files, specs and intent files are "immutable". If the code proves the spec wrong, she stops and flags it (unattended: blocks) rather than editing it. Small reversible calls she makes herself and records as `Ruling: <decision> - <why> - <cost if wrong>`.
4. **Verify.** She runs your `verify_commands`, or the whole relevant suite ("task scope bounds what you edit, not what you verify"). When the change touches UI, an API, a CLI or stored data and the app runs locally, she drives the real running boundary with demo data. Anything she couldn't run is marked `NOT VERIFIED`, not passed off as proven.
5. **Review, then one fix pass.** At the chosen level (below). Confirmed findings are fixed in one pass, with a failing test first for subtle defects, then everything is re-verified. If a root cause won't resolve, she stops rather than "thrashing or silencing checks".
6. **Finalize.** She writes `<slug>-result.md` beside the ticket or spec, with proof per acceptance criterion and a `## Review` section. She marks the ticket `built`, commits only this task's files locally, and never pushes.

## Review levels

[V, P63 `customize.toml`, `review-two-pass.md`, `review-medium.md`, `review-high.md`, `review-gate.md`]

| Level | What runs |
|---|---|
| `none` | "Skip built-in review (run repo checks only)" |
| `low` | Two passes inline: a cold pass over every diff hunk before opening the spec, then a contract and standards pass. Follows direct consumers and providers only. |
| `medium` (default) | The same two passes by fresh reviewers. Several reviewers for independent areas, with one assigned "the contracts crossing groups". The reviewers never see an author summary, and the spec isn't pasted in, which keeps the first pass "spec-blind". |
| `high` | Four independent reviews: two cold (control flow; removed behavior and cross-file dependencies) and two informed (test gaps; contracts and standards). Each claim is classed `CONFIRMED`, `PLAUSIBLE` or `REFUTED`, then fixed, then one fresh "gap sweep" over the final change. |

Rules that apply at every level:

- **No quota.** "Prefer zero findings over noise." A reviewer reports only defects verified in the code, with `file:line`, a realistic trigger and a minimal fix. A reviewer must end with a `Checked:` list, and Amelia matches it against the assignment before acting. Missing work gets one retry with a fresh reviewer. "Never substitute self-review."
- **She can fix pre-existing bugs.** She fixes "confirmed defects caused or exposed by this change and unmet requirements, even if the bug predates the diff". Product decisions and spec conflicts go back to you. Unrelated issues are reported at the end, and go to `deferred-work.md` only if you ask. [V, P63; P62 loop doc]
- **A different reviewer model.** `review_model` (or a level's own `model`) sends `medium` and `high` reviewers to another model or CLI. If the host can't, she falls back to the session model "and note[s] the fallback".
- **Unattended, a missing review blocks.** If required review coverage is incomplete, she stops before commit, keeps the edits and `baseline_revision`, and records the gap.

**What no reviewer is told to check.** None of the 7.3 review roles, hers or `bmad-code-review`'s, asks whether a caller can change stored data through an object a function returned. That's the B1 leak in [systemic-findings.md](systemic-findings.md). [V, P72] The nearest instructions, at `high`, trace "return shapes" and "shared state" out to callers, but alongside races, retries and stale state. Both skills' two-pass and `high` protocols also tell reviewers to skip "contrived" caller states and match the codebase's own rigor. That keeps noise down, and may also discourage raising a leak that no current caller triggers. [V on the wording, P72; I on the effect]

**Adding a check of your own.** `extra_review_lenses` takes literal rules or `file:` paths, and is empty by default. Amelia and `bmad-code-review` each have their own copy, so a team rule has to be set in both. At `high` it skips the spec-blind reviewers and goes only to the contract and standards reviewer and the gap sweep. `bmad-code-review` also honors `Always check` rules in `REVIEW.md`, and gives a focus you ask for to every reviewer, including the cold ones. [V, P72] For example: "Can a caller change stored data by editing what this function returns?" Whether that catches B1 is untested. [?]

## Standalone review: `bmad-code-review` (7.3)

Amelia reviews her own builds. `bmad-code-review`, rewritten in 7.3, is the separate review for anything else: a PR, a branch, a diff, a result file, or existing code with no diff at all. [V, P67 `SKILL.md`] It uses the same level names: `low`, `medium` (default) and `high`. [V, P67 `customize.toml`]

- **Three target modes, one playbook each.** *Pull request*, *code change* (a ticket or result file, a branch, a commit range, staged or uncommitted changes, or a patch), and *existing code audit* (a slice, a service, or a whole repo). [V, P67 `workflow.md`]
- **A deterministic stager.** A script, `stage_review.py`, stages the exact code under review. For a PR it fetches the base and head commits without switching your branch (it avoids `gh pr checkout`). A committed target can get a detached worktree, so your local edits aren't touched. [V, P67 `mode-pr.md`, `mode-change.md`]
- **The intent comes from a ticket ladder.** Use an explicit link first (result-file `ticket:`, a ticket you name, `Closes`/`Fixes` in the PR), then an issue key in the branch name confirmed through `tickets.py`, then a guessed match. An unattended run labels a guess *inferred* and "never fail[s] contract checks on an unconfirmed guess". [V, P67 `workflow.md`]
- **PR threads are untrusted data.** It saves them verbatim as an input to check, not instructions. On a cross-repository fork it warns before running builds or tests, because that "executes untrusted code". [V, P67 `mode-pr.md`, `present-act.md`]
- **Nothing is posted without a yes.** On a PR it previews the summary and inline comments, and waits for "explicit approval before posting a comment, requesting changes or submitting a review". [V, P67 `present-act.md`]
- **Fixes or handoff.** `fixes = "apply"` by default, or `handoff` (aliases `no-code`, `read-only`, `report`, `report-only`), which writes the review records and changes no code. Deferred findings go to `deferred-work.md`. [V, P67 `workflow.md`, `customize.toml`, `present-act.md`]
- **Re-review and audits.** "Re-review", "incremental" or "since <sha>" reviews only the new changes and rechecks open findings. A whole-repo audit runs as a resumable campaign in waves, ranked by 90-day churn times size. [V, P67 `mode-pr.md`, `mode-audit.md`]
- **Old level names still work here.** It maps `quick` to `medium` and `thorough` to `high`; Amelia doesn't (Experiment 26c). [V, P67 `workflow.md`; V-lab, Experiment 26c]
- **Its default got lighter.** "The 7.2.1 standalone skill defaulted to `thorough`. With no override, the new default is `medium`." A team that never pinned a level now gets the lighter review after upgrading, with no warning. [V, P68 `review-a-change.md`; I on the consequence]
- **Findings come in three kinds.** `decision-needed` means you choose; a `[Spec conflict]` means following the requirement would itself cause a problem. `patch` is a clear fix. `defer` covers out-of-scope issues and unconfirmed risks. Reviewers read test assertions "to see whether a test would catch a regression", and they judge against the earlier version of any rules file the change edits, so a change "cannot relax its own" rules. [V, P68 `review-a-change.md`]
- **Its `high` isn't Amelia's `high`.** It has six default reviewers against her four: enclosing flow, cross-file and history, test gaps, intent alignment, standards and context, and security and concurrency, plus the gap sweep. Three run only when they apply: test gaps, intent alignment, and security and concurrency. The two skills keep separate protocol files with the same name. [V, P72]
- **How a finding is kept or rejected.** The session running the review treats every reviewer report as an unverified claim, ignores the reviewer's severity, and gives each finding one of three states [V, P71 `triage-route.md`]:

    | State | Meaning | Where it goes |
    |---|---|---|
    | `CONFIRMED` | The live code proves it | In scope: `patch`, or `decision-needed` if the fix needs a human choice. Outside the change: `defer` |
    | `PLAUSIBLE` | Reachability is "genuinely open", with the check that would settle it named | `defer` at `medium` or `high` impact; rejected at `low` |
    | `REFUTED` | The live code disproves it, with the exact `file:line` that prevents it quoted | Rejected |

    Besides `REFUTED` and low-impact `PLAUSIBLE`, it rejects `CONFIRMED` `low` findings in files the change didn't touch, style preferences with no guide or concrete harm behind them, scope expansion nobody asked for, and repeats of findings an earlier review settled, if their "lines and contract did not change". [V, P71 `triage-route.md`]
- **"The spec says so" is not a reason to reject.** The rule is "never reject a verified defect, security flaw, broken user-facing behavior, or ADR conflict prescribed by the spec or ticket". It stays as `decision-needed`, labeled `[Spec conflict]`. 6.12.0 leaned the other way: "Reject any finding whose fix is to edit the spec under review." [V, P71] What that means for the cross-story gap is in [systemic-findings.md](systemic-findings.md).
- **What it leaves behind.** Rejected findings are listed with their reasons, in chat or in the result file's `## Code Review` section when there is one. Deferred findings are always appended to `deferred-work.md`, without asking, which explains the files Experiment 28's reviews wrote. Unattended with `fixes = "apply"`, it applies every `patch` without asking (except on an untrusted fork, a detached worktree or a diff-only target, where it writes a handoff) and leaves `decision-needed` items open. [V, P71 `present-act.md`; V-lab, Experiment 28]
- **Custom reviewers can be other tools.** `medium_lenses` and `high_lenses` can add a reviewer by `id`, "including an external CLI". [V, P68 `review-a-change.md`]
- **It knows what it's not.** It says it isn't Amelia's built-in review, a walkthrough, doc review, a retrospective, or an agentic-readiness check. An audit that's really about why agents drift gets pointed to Winston's `agent-readiness`. [V, P67 `SKILL.md`, `mode-audit.md`]

For this project [I]: the audit mode and "since <sha>" re-review make it the natural tool for a mid-epic, cross-story check. It isn't a safety net for one, though. In Experiment 10, the 6.12 version raised B1 over a whole epic and then rejected it. The 7.3 rewrite didn't raise it at all, at `medium` or `high`. [V-lab, [Experiment 28](lab-log.md#experiment-28-does-73-catch-b1)]

## Compared with 7.2.1

| | `bmad-build` / `bmad-build-auto` (7.2.1, [v7-build.md](v7-build.md)) | Amelia (7.3.0) |
|---|---|---|
| Entry | Two skills | One agent; `auto` for unattended |
| Route | `oneshot` under about 100 lines, else `full` with a plan | No route; builds from the spec, drafting one first if needed |
| Record | `*-plan.md` with a locked `<frozen-after-approval>` / `<intent-contract>` block | `<slug>-result.md`; the spec itself is immutable (old plans still read) |
| Default review | `quick`, one lens | `medium`, fresh spec-blind reviewers |
| Deep review | `thorough`: Blind Hunter, Edge Case Hunter, Verification Gap, Intent Alignment | `high`: four role reviews plus a gap sweep |
| Verification | Tests and checks | Plus the real running boundary where possible; `NOT VERIFIED` marking |
| Small judgment calls | Not recorded separately | `Ruling:` lines |
| Done | Stops at `built` | Stops at `built` (unchanged) |

[V on 7.3 cells, P63; 7.2.1 cells from [v7-build.md](v7-build.md)]

Old settings don't carry over. "Amelia doesn't inherit them automatically"; `bmad-customize` migrates compatible Build settings. Old `quick_lenses`/`thorough_lenses` tables "block startup". [V, P61 CHANGELOG v7.3.0] In the lab, `review = "thorough"` also halts Amelia, though `bmad-code-review` still accepts it as `high`, and an old `bmad-build.toml` is ignored without a warning. [V-lab, [Experiment 26c](lab-log.md#experiment-26c-v7-overrides-at-730)]

## What this means

All [I]:

- **The default build reviews harder.** v7.2's default was one self-review lens. v7.3's default is fresh reviewers that read the diff before the spec, and a cross-boundary reviewer when the change spans areas. That's closer to v6's three-layer review, at lower cost when the diff is small.
- **"Read the code before the spec" is now the rule.** Both lower levels start with a spec-blind pass, the same idea as v6's Blind Hunter, now built into every review.
- **Running-app checks raise the bar for "built".** A story that changes UI or an API is meant to be exercised for real, or carry an explicit `NOT VERIFIED`. Whether that holds in practice is untested here.
- **The cross-story gap is unchanged for single stories.** One BUILD still reviews one story's diff. Only ORCHESTRATE reviews a whole epic together ([loops.md](loops.md)), and in the lab that review found nothing while B1 was in the code. [V-lab, Experiment 28]
- **For projects still on 6.12, nothing changes.** This is v7 only.

## Not yet checked

- `debug.md`, `refactor.md`, `simplify.md`, `test-e2e.md`, `follow-ups.md` and `machine-summary.md` in full. The 7.3 docs summarize DEBUG, REFACTOR and SIMPLIFY (P68). [?]
- `bmad-code-review`'s `stage_review.py` (1,145 lines; only grepped). [?]
- Whether a custom check (`extra_review_lenses`, or `REVIEW.md`) gets B1 raised. Amelia's own `high` review also hasn't run in a lab; Experiment 28's `high` runs were `bmad-code-review`. [?]
- Whether triage follows its written rules in practice. No lab has yet raised a finding that a spec prescribes and watched where 7.3 routes it. [?]
- An interactive BUILD in a lab. Settings were checked by script (Experiment 26c), and one two-story epic was built with `auto orchestrate` (Experiment 28). [?]

---

??? info "About this page"

    *Describes BMAD-METHOD **v7.3.0** (tag `v7.3.0`, worktree `labs\BMAD-METHOD-v7.3.0`). Source P63 in `../sources.md`: `skills/method/bmad-agent-dev/` `SKILL.md`, `workflow.md` and `references/` `build.md`, `verify-review.md`, `review-gate.md`, `review-two-pass.md`, `review-medium.md`, `review-high.md` (full); `customize.toml` (menu, workflow keys, review levels); `spec.md` (Section 1) and `finalize.md` (headings and result file). Plus P61 (CHANGELOG) and P62 (loop doc). Added 2026-12-24: the standalone-review section (P67, `bmad-code-review` skill files) and doc facts from `build-a-change.md`, `review-a-change.md` and `amelia-dev.md` (P68). Added 2026-12-29, unattended, not yet reviewed: how findings are kept, rejected and recorded (P71, `triage-route.md` and `present-act.md` in full); and what the reviewers are told to look for (P72, both skills' review protocols in full). Tags: [V] traced to those files, [I] inferred, [?] unchecked. Labs at 7.3.0: Experiment 26c (scripts) and Experiment 28 (one orchestrated epic, four reviews). Written 2026-12-24 at Carl's go-ahead; corrected 2026-12-26 for Experiment 28; reviewed by Carl 2026-12-26.*
