# `bmad-spec`: How the Hub Skill Works

!!! note "This page is for v6 (6.12.x)"
    `bmad-spec` is removed in v7. For Sofia and the ticket tree (7.2.1), see [v7-sofia.md](v7-sofia.md).

[flow.md](flow.md) calls `bmad-spec` the hub of Plan. This page covers what it actually does.

!!! tip "TL;DR"
    `bmad-spec` turns any intent input (idea, brief, PRD, transcript, mixed notes) into `SPEC.md`, a short contract downstream skills build from. The spec isn't the source of truth — an append-only memlog is, and `SPEC.md` is re-derived from it on every run. It can also break an approved spec into `stories.yaml` for a multi-story epic.

## What it is

The one skill that turns any intent input (idea, brief, PRD, transcript, Slack thread, mixed notes) into `SPEC.md`, a short contract downstream skills build from. It also updates and validates specs and can break one into stories. [V, P19]

## Workspace: a folder, not a file

`{output_folder}/specs/spec-{slug}/` by default. [V, P19]

```
SPEC.md         the kernel; derived, never hand-edited
<companion>.md  optional, named for the content type (glossary.md, stack.md ...)
stories.yaml    optional; only written by Story Breakdown
.memlog.md      canonical append-only log SPEC.md is derived from
```

The same slug means the same folder: a second run updates in place. [V, P19]

## The memlog: the real source of truth

- `.memlog.md` is canonical: append-only, one line per decision, constraint, capability (with stable `CAP-N`), assumption, question, or direction. Written through `_bmad/scripts/memlog.py` (`init`, `append --type ...`). [V, P19]
- `SPEC.md` and spec-authored companions are **re-derived on every run** from the log plus cited sources. A later entry supersedes an earlier one while history stays. A hand-edit to `SPEC.md` "is overwritten on the next derive." [V, P19] **In the lab this held only for a true re-derive (`SPEC.md` missing); small updates edited in place and kept hand-edits, leaving memlog and spec silently out of sync.** See "Observed in a lab" below (Experiments 5b to 5e). [V-lab]
- Stated reason: this lets PRD, UX, architecture, and epics run in any order and feed the same spec without merge drift. [V, P19]

## The five-field kernel

Why, Capabilities (each with `intent` and `success`, ID'd `CAP-N`), Constraints, Non-goals, Success signal. Optional Assumptions and Open Questions sections. Frontmatter carries `id`, `companions:` (files downstream must read), and `sources:` (files fully absorbed, audit only). [V, P19]

## Spec Law (eight rules)

1. Each capability has both intent and success. 2. Intents say WHAT, not HOW. 3. Constraints must actually bend design. 4. At least one explicit non-goal. 5. Success signal concrete enough to test or demo. 6. Capability IDs stable, unique, never reused or renumbered. 7. Preservation: every load-bearing source claim lands in the spec or a companion. 8. Lean prose. [V, P19]

"Load-bearing" is defined as: a claim any consumer would change a decision without. [V, P19]

## Companions

Content that does not fit one kernel-shape line (catalogs, tables, long reference) goes into a companion; the kernel cites it. Two kinds: **spec-authored** (written and owned by `bmad-spec`) and **adopted** (written by another skill, such as `DESIGN.md` from UX; referenced, never edited). **Diagrams always go in a companion**; the kernel is prose only. [V, P19]

## Behavior worth knowing

- **Express vs guided** for sparse input: express drafts best-effort and turns every gap into an open question; guided walks the five fields with the user. Headless defaults to express. [V, P19]
- **Headless vs interactive** is detected (no TTY, programmatic caller, or all inputs pre-supplied). Headless with no input returns `error_code: "insufficient_intent"`; missing slug returns `missing_slug`. [V, P19]
- **Too thin** ("an app for hikers") is refused and redirected to `bmad-prd`: "This skill distills; it does not coach." [V, P19]
- **Domain gaps are flagged, not filled:** input silent on PHI/HIPAA, PCI, or fail-safe becomes an open question. [V, P19]
- **Two-pass self-validate** after every create or update: coherence (Spec Law 1 to 6, 8) and preservation (walk the source claim by claim; drops of wrapper ceremony are logged as "Wrapper-only content"). Verdicts are appended to the memlog as `event` entries. [V, P19]
- **Conflicting live sources** are surfaced to the user, not silently chosen between. [V, P19]

## Story Breakdown (optional)

- Interactive only. Headless runs never do it, "even when the invocation text asks for it." Requires `SPEC.md` on disk. Offered at most once per run. [V, P19]
- A conversation, not a silent render: for each story, the user is asked for `spec_checkpoint`, `done_checkpoint`, and any `invoke_dev_with` note. [V, P19]
- `stories.yaml` is a list in execution order. Fields: `id` (quoted string, unique, no zero-padding), `title`, `description` (two sentences, points into SPEC.md), `spec_checkpoint`, `done_checkpoint` (both caller-only: read by the dispatcher, never by the dev skill), `invoke_dev_with` (free text appended verbatim to the dispatch prompt). **No `status` field, ever.** [V, P19]
- An id is pinned once its story spec file exists (`stories/<id>-*.md`); retired ids are never reassigned. Ids must be prefix-free (`"3"` and `"3-2"` cannot coexist). [V, P19]
- An update to a spec never rewrites `stories.yaml`; it flags stale descriptions and offers to re-run breakdown. [V, P19]
- **`spec_checkpoint: true` has no completion condition, observed to pass through empty (Experiment 5i).** The field only means a human reviews the story spec before implementation happens; nothing requires that review to actually resolve anything, or checks afterward that it did. Observed: the one story in a four-story epic carrying `spec_checkpoint: true` was the story that happened to answer an open question about its own capability — and its `## Spec Change Log` (the section that exists precisely to record such answers) was left empty, same as the three stories with no checkpoint at all. [V-lab, [lab-log.md](lab-log.md)] A checkpoint satisfiable by doing nothing with it isn't a gate. [I]

This matches how `bmad-build` step 1 looks up a story: `{spec_folder}/stories.yaml` by `id`, then `stories/{id}-*.md` (see [build-step-by-step.md](build-step-by-step.md)). [V, P18, P19]

## Inference

- Because the spec is derived from a log, "edit the spec" is really "append to the memlog and re-run `bmad-spec`". This changes how a team would handle a requirement change: the human owner talks to the skill, not the file. [I]
- No status in `stories.yaml` fits [flow.md](flow.md)'s finding that status lives in `sprint-status.yaml`, not in the story list. [I]

## Observed in a lab (Experiments 5 to 5i, [lab-log.md](lab-log.md))

- Interactive spec run: asked a slug, then express or guided, then wrote `SPEC.md` (3 capabilities, 4 assumptions, 7 open questions), both self-validate passes PASS. [V-lab]
- Story Breakdown ran on request, asked for each story's `spec_checkpoint`, `done_checkpoint`, and `invoke_dev_with`, wrote `stories.yaml`, and then **refused to let a scope decision live in `invoke_dev_with`**, requiring it to land in `SPEC.md` (mint a new capability, or resolve the open question in place). Re-derivation kept ids stable. [V-lab]
- Story Breakdown was not offered unprompted after the express spec. [V-lab]

??? note "Hand-edits and re-derivation (Experiments 5b–5f)"
    A one-sentence editorial update kept all six hand-applied edits and did not flag that the memlog lacked them; only the requested line changed. The "overwritten on the next derive" rule was not borne out for a small change. The memlog and `SPEC.md` silently disagree afterward. [V-lab] **Experiment 5c** repeated it with a real decision (Carl's "normalize" answer): three surgical edits, every hand-edit kept, nine memlog entries, no mention of the drift; it did spot a stale clause in `stories.yaml` and asked before touching it. [V-lab] **Experiment 5d then removed `SPEC.md`:** the skill regenerated it wholesale from the memlog (345 s, 66 lines reworded), lost all content that existed only in the old file (the six two-tag edits), and flagged that `stories.yaml` no longer matched. So the "derived from the memlog" rule holds for a true re-derive; small updates edit in place. [V-lab] **Experiment 5e:** routing the same requirement change through `bmad-spec` found the approved change proposal in the folder, logged 15 memlog entries, produced the same spec content, and left `stories.yaml` alone (stale, flagged). [V-lab] **Experiment 5f:** Story Breakdown re-run after the change confirmed the same four stories with only the stale one changed, carried every checkpoint value forward on request, and verified the result by diff. [V-lab]

??? note "Answering an open question routinely opens a new one, so the list never fully empties"
    Across Experiments 5g and 5h, the open-question count on this one spec moved 7 → 8 (minting a capability) → 9 (a requirement change) → 8 → 7 → 5, as each answer settled one gap and often exposed an adjacent one the input hadn't covered (settling "lowercase" for adding a tag opened whether removing or filtering also lowercases; settling the API shape for a two-tag filter opened what happens with three entries that collapse to fewer after duplicates are removed). The skill never closed a gap by assuming an answer, and it would not fill an incomplete human answer either — "new codes" with no names, or "digits, hyphens" with spaces left unstated, both stayed open until asked again. [V-lab]

??? note "The whole epic was built out (Experiment 5h)"
    All four stories, in order, with Story Breakdown re-run twice as the spec changed underneath it, each re-run correctly proposing the same story list with only the stale description touched. Full detail in [build-step-by-step.md](build-step-by-step.md)'s lab-findings section and [lab-log.md](lab-log.md). [V-lab]

## The headless contract (P40, added unattended 2026-10-18)

*Read at tag `v6.12.1`; `bmad-spec` has no diff between 6.12.0 and 6.12.1.*

- **Two outcomes only.** Success is `{"status": "complete", "files": [...]}`: every file written or modified, and nothing else. Capabilities, companions, the validate verdict and the open questions are left for the caller to read from `SPEC.md` and `.memlog.md`. Blocked is `{"status": "blocked", "error_code", "reason"}` with two codes: `insufficient_intent` (too thin to distill) and `missing_slug`. [V, P40 `assets/headless-schemas.md`; `SKILL.md` lines 24, 37, 40, 126, 148]
- **So a headless run never stops on an open question.** There is no `needs_input` status. Sparse input goes the express route, every gap becomes an entry in `SPEC.md`'s open questions, and the run reports `complete`. A caller that checks only `status` would treat a spec with seven open questions as finished. [V on the schema; I on the caller risk]
- **Headless never runs Story Breakdown,** "even when the invocation text asks for it." [V, P19] A pipeline can get a spec headless but not `stories.yaml`. [I]
- **The skill contradicts itself on the default.** The schema file opens "The default invocation is headless"; `SKILL.md` step 4 says headless only when there is no TTY, a programmatic caller, or a first message that pre-supplies everything and asks for a path back, and "**Interactive** otherwise." [V, both files] **Lab:** every `bmad-spec` run here went through `claude -p` (no terminal attached), and every one behaved interactively, asking in prose and never returning JSON (Experiments 5 to 5h). [V-lab] Those prompts told the skill to ask rather than choose, so this shows that the model's own reading of the situation beats the "no TTY" rule, not which default would apply to a bare call. [I] Same pattern as brainstorming in Experiment 7 ([ideation-skills.md](ideation-skills.md)). [V-lab]
- **Observed headless (Experiment 21, 2026-10-19).** A `claude -p` prompt that called itself a pipeline (`headless: true`, no human, don't ask), supplied slug and input, and also asked for `stories.yaml`, got back exactly `{"status":"complete","files":[SPEC.md, .memlog.md]}` in 65 s, with no question to anyone. `SPEC.md` carried all three planted gaps as open questions and two assumptions; Story Breakdown was skipped, noted only in the memlog. [V-lab, [lab-log.md](lab-log.md) Experiment 21] So the caller-risk above is real: `complete` arrived with three open questions inside. [V-lab] **One assumption also became contract:** reusing `E_NOT_FOUND` for unknown ids was listed as an assumption *and* written into CAP-4's success condition, so a build downstream would treat an unapproved choice as required. [V-lab] With the earlier relay runs, this shows the mode follows how the request is framed: told to ask, the skill asks; told it's a pipeline, it doesn't. [V-lab]

## Not yet checked

- ~~`assets/headless-schemas.md` (JSON contract for headless runs).~~ Read 2026-10-18 (section above). ~~A real headless call has never been run.~~ Run 2026-10-19, Experiment 21 (section above).
- ~~Whether `spec_checkpoint` and `done_checkpoint` are honored by `bmad-build-auto` or only by `bmad-loop`~~: only by the caller, as noted above; the dev skill never reads them. [V, P19]

---

??? info "About this page"

    > **What changed in v7** (from the 7.0.0 CHANGELOG; [v7-sofia.md](v7-sofia.md) gives current behavior, checked at 7.2.1). This page describes 6.12.x. **`bmad-spec` is removed in v7**, replaced by Sofia (`bmad-agent-po`) and the ticket tree (programs, initiatives, epics, stories as markdown tickets with `tickets.toml`) (CHANGELOG v7.0.0, Breaking + Features). **v7 page: [v7-sofia.md](v7-sofia.md).** This page stays as the v6 description (Carl, 2026-12-01); [V-lab] results stand as observations of 6.12.0.

    *Describes BMAD-METHOD v6.12.0. Source: `skills/bmad-spec/` (P19, see `../sources.md`): `SKILL.md`, `assets/spec-template.md`, `assets/stories-schema.md`. Tags: [V, P19] traced to those files, [I] inferred, [?] unclear. [V-lab] marks claims observed in a lab run (Experiments 5 to 5i; see [lab-log.md](lab-log.md)). First written unattended 2026-09-19; lab findings added through 2026-09-24; reviewed by Carl 2026-09-24. "The headless contract" section (P40, read at 6.12.1) added unattended 2026-10-18, not yet reviewed.*

    *Release check: read from the clone's `skills/` path. The installed-vs-clone diff (2026-09-19) found this skill differs from the `v6.12.0` release only in `SKILL.md` activation lines (the release loads `user_name`/language and greets by name); spec assets and templates are identical. Substantive claims stand at the release. See [build-step-by-step.md](build-step-by-step.md), last section.*
