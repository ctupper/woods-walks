# `bmad-architecture`: The Architecture Spine

!!! note "This page is for v6 (6.12.x)"
    `bmad-architecture` is removed in v7. For architecture under Winston and `bmad-facilitate` (7.2.1), see [v7-facilitate.md](v7-facilitate.md).

!!! tip "TL;DR"
    `bmad-architecture` produces a "consistency contract," `ARCHITECTURE-SPINE.md`, fixing only the invariants that would let two independently built units diverge incompatibly — not the stack, source tree, or full data shape, which stay owned by the code once it exists. The inclusion test is narrow on purpose: fix it here only if two units built separately could choose incompatibly, the call is non-obvious, and it's a real trade-off; everything else goes to Deferred. Same memlog-then-derive pattern as `bmad-spec` and `bmad-prd`, plus a deterministic linter ahead of the reviewer gate.

## What it produces

An **architecture spine** (`ARCHITECTURE-SPINE.md`): a "consistency contract" fixing only the **invariants** that keep independently built units from diverging: design paradigm, boundary and dependency rules, how state is mutated, who owns shared data. Stack, source tree, and full data shape are **seed**: true at cold start, owned by the code once it exists. [V, P21] It leads with a named paradigm (hexagonal, layered, actor...) because "a known one loads a whole model for free." [V, P21]

## The inclusion test

> If two units one level down built this independently, could they choose incompatibly? Fix it here only when the answer is yes, and the call is non-obvious, and it's a real trade-off. Otherwise name it under Deferred.

[V, P21] (Same test as [flow.md](flow.md)'s architecture-spine test, [V, P6].) Decisions are recorded, rationale is not: rationale lives in the memlog. Shape goes in diagrams, not prose. Named technologies must be verified current on the web before being bound. [V, P21]

## Purposes and altitudes

- **Purpose** (frontmatter): `build-substrate` (default, terse, for agents), `discussion` (keeps open questions up front, for aligning people), `report`, or `deck`. [V, P21]
- **Altitude**: `initiative` (keeps features coherent), `feature` (keeps epics), `epic` (keeps stories). An epic spine can inherit a parent spine: parent `AD`s are binding and read-only, listed under Inherited Invariants with original IDs; a new `AD` that contradicts one is "a conflict to surface, not a local override." [V, P21]
- Before drafting, the skill must ask whether the spine is the only deliverable, and draw out purpose and audience instead of a document type, to prevent "an architecture doc" from ballooning. [V, P21]

## How it works

- **Coaching path is the default.** The skill's own words: the elicitation "cuts against the instinct to just produce an architecture, so hold the line." Fast path drafts everything with `[ASSUMPTION]` tags. The load-bearing calls (paradigm, stack or starter, major boundaries) are "shown, not silently made": alternatives laid out, then the user chooses. [V, P21]
- **Greenfield:** recommend a well-known current starter, checked on the web. **Brownfield:** read the real code first and ratify existing conventions rather than invent new ones. [V, P21]
- **Memlog again.** Working memory is the append-only `.memlog.md` (types: decision, constraint, version, assumption, question, direction, event). The spine is distilled from it at the end, not written as you go. Each surviving decision becomes an `AD-n` with **Binds / Prevents / Rule**, tagged `[ADOPTED]` if already settled. Same pattern as [spec-skill.md](spec-skill.md) and [prd-skill.md](prd-skill.md). [V, P21]
- **Template sections:** Design Paradigm, Inherited Invariants (epic only), Invariants and Rules (the `AD` blocks, plus a dependency-direction mermaid diagram that "IS a rule"), Consistency Conventions (naming, data formats, state and cross-cutting), Stack (name plus pinned version), Structural Seed (diagrams, tree), Capability to Architecture Map. Empty sections are cut. [V, P21]
- **Altitude sweep:** every structural dimension must be decided, deferred, or an open question. A whole dimension left silent, such as deployment, infra, or operations, "is the failure, not a clean spine." [V, P21]

## Finalize and reviewer gate

- Finalize: distill, reconcile inputs (subagent per input catches "quiet requirements" the `AD` structure dropped), reviewer gate, triage open items, optional human-facing renderings (interactive HTML and SVG deck, C4 set, team-split view), handoffs, close with `status: final`. [V, P21]
- Next step guidance: **lead with `bmad-spec`** to adopt the spine as a spec companion (keeping `AD` IDs stable), then `bmad-create-epics-and-stories`, or `bmad-build` at epic altitude. [V, P21]
- **Gate** runs a deterministic linter first, `scripts/lint_spine.py`, which checks placeholders, duplicate or non-monotonic `AD` IDs, `AD` blocks missing Binds/Prevents/Rule, and Stack rows without versions ("LLMs miscount IDs and miss literal placeholders; a grep does not"). It always exits 0; findings go out as JSON. Then a rubric walker plus configured reviewers run as parallel subagents. [V, P21]
- Good-spine checklist highlights: every `AD` Rule is enforceable and actually prevents its stated divergence; nothing under Deferred could let two units diverge; it ratifies rather than contradicts a brownfield codebase. [V, P21]
- Under Validate the gate delivers an HTML report and changes nothing; at Finalize the skill applies clear fixes itself. [V, P21]

## Update rule

Resume from the memlog, not the rendered spine. Keep `AD` IDs stable: amend a Rule in place, add the next `AD-n` for a new decision, never renumber or reuse retired IDs. [V, P21]

## Observed in the lab: brownfield on a legacy app (Experiment 11)

Run on a small generic legacy toy: an order-entry app whose business rules live only in screen event handlers, with a database the README declares off-limits because other systems read it. Coaching path, seven rounds of questions, then a drafted spine checked by three reviewer subagents. [V-lab, [lab-log.md](lab-log.md) Experiment 11]

- **It read the code first and opened with the real risk:** "every business rule lives in the form event handlers," the database enforces almost none of them, and the one database check is looser than the form's own limit. The questions that followed were about behavior, not structure: keep today's quirks or fix them, and where rules should run once an API exists alongside the screen. [V-lab]
- **"Ratify existing conventions" meant ratifying behavior.** The spine did not list the rules as invariants. It made the legacy code itself the authority: AD-1 requires the rewrite to produce exactly what `src/` produces for the same data and edit sequence, "quirks included", and AD-2 freezes `src/` as an oracle with side-by-side parity tests gating every port story. AD-1 names eight behaviors as "examples, not a complete list"; six of the ten planted rules appear there, and the parity gate binds the rest. [V-lab]
- **The off-limits data layer was decided, not silent.** AD-7 "The database file is never changed" covers DDL, persistent settings, and a driver default (foreign keys on) that the reviewers caught. The altitude sweep worked as documented on this dimension. [V-lab; V, P21]
- **It found the gap a legacy port actually has:** the desktop form definitions (which fields are editable, which event fires which handler, what type each control passes) are not in the repository, so the oracle is incomplete. Rules that live in a UI include its wiring, and wiring often isn't code. Logged as its top open question. [V-lab]
- The reviewer gate changed two decisions the human had already approved and said so explicitly; the spine stays `status: draft` until the open questions and six derived decisions are signed off. [V-lab]
- Not tested: finalize to `status: final`, the optional renderings, or the hand-off to `bmad-spec`. [?]

## Inference

- The spine's `AD` IDs play the same role for architecture that `CAP-N` plays for the spec and FR/UJ/SM IDs play for the PRD: stable handles for downstream citation. [I]
- The linter is the first deterministic *checker* seen in the planning skills; the others read so far rely on prompts and subagents for validation (`memlog.py` is deterministic too, but it writes, it does not check). [I, from the skills read so far] Whether `lint_spine.py` is architecture-only is unclear: the installed-vs-clone diff table in [build-step-by-step.md](build-step-by-step.md) lists it on the row covering spec, prd, architecture, and ux together. [?]

## Not yet checked

- The rest of `spine-template.md`, the remaining reviewer-gate text, the linter's checks beyond its header, `references/headless.md`, and `customize.toml`'s default `finalize_reviewers`. [?]

---

??? info "About this page"

    > **v7 page: [v7-facilitate.md](v7-facilitate.md)** (2026-12-03). This page stays as the v6 description (Carl, 2026-12-01).
    >
    > **What changed in v7** (from the 7.0.0 CHANGELOG; [v7-facilitate.md](v7-facilitate.md) gives current behavior, checked at 7.2.1). This page describes 6.12.x. **Standalone `bmad-architecture` is removed in v7**, absorbed into Winston (`bmad-agent-architect`) on `bmad-facilitate` with 12 templates, including `arch-spine`, `arch-epic` and `migration-plan` (CHANGELOG v7.0.0, Breaking + Features). How the spine, coaching, review and lint work inside those templates is on [v7-facilitate.md](v7-facilitate.md). Claims below are not rewritten; [V-lab] results stand as observations of 6.12.0.

    *Describes BMAD-METHOD v6.12.0. Source: `skills/bmad-architecture/` (P21, see `../sources.md`): `SKILL.md`, first ~70 lines of `assets/spine-template.md`, first ~25 lines of `references/reviewer-gate.md` and of `scripts/lint_spine.py`. Tags: [V, P21] traced to those files, [I] inferred, [?] unclear, [V-lab] observed in a lab run. Run in the lab once (Experiment 11, brownfield, see [lab-log.md](lab-log.md)). Written unattended 2026-09-19; reviewed by Carl 2026-09-24; lab section added 2026-10-02.*

    *Release check: read from the clone's `skills/` path. The installed-vs-clone diff (2026-09-19) found this skill differs from the `v6.12.0` release only in `SKILL.md` activation lines (the release loads `user_name`/language and greets by name) and `lint_spine.py` formatting plus Python floor (3.10 release, 3.11 clone); substantive claims stand at the release. See [build-step-by-step.md](build-step-by-step.md), last section.*
