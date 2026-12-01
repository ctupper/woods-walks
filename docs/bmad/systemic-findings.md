# Systemic Findings

!!! tip "TL;DR — eleven patterns, in order below"
    1. A story-scoped review can't see an epic-scoped defect.
    2. A `false` verdict has no expiry date.
    3. Ownership rules that protect a story can also protect a defect.
    4. Freezing stops at the epic boundary.
    5. The record for the next reader drifts, while the record nobody reads stays accurate.
    6. Available context changes what gets escalated, not what gets found.
    7. A model can notice it keeps rejecting the same claim.
    8. The open-question list moves both ways, not just down.
    9. Triage verdicts are one sample, not a repeatable measurement.
    10. The memlog's audit trail credits the configured user, whoever actually spoke.
    11. What this project's own retrospective on BMAD does *not* close.

## A story-level review cannot see an epic-level defect
The most serious bug found anywhere in this research ([build-step-by-step.md](build-step-by-step.md)'s B1: live-object aliasing that lets a caller bypass every validation rule silently) was not found by any of the four stories' own reviews. Each story's review was scoped to that story's diff, and each triage decision that touched the issue was locally correct — story 1 and story 2 both checked the aliasing against the existing convention and correctly matched it. What changed was invisible from inside any single story: story 1 added a mutable field to a record that an old convention already handed out by reference, and story 3 handed that same mutable field out from a fourth entry point. Only `bmad-retrospective`'s own review pass over the *combined* four-commit diff caught the compound effect. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, finding B1]

This is a structural gap, not a one-off miss: nothing in `bmad-build`'s own review step ever sees more than one story's diff ([build-step-by-step.md](build-step-by-step.md)), so a defect that only exists in the combination of two stories has exactly one place in the whole loop where it can be caught — the retrospective, which is optional and comes after the code already shipped. [I]

**Widening the diff alone doesn't close the gap (Experiment 10).** `bmad-code-review` pointed at the whole epic's commit range, with the spec, before any retrospective: a reviewer raised B1 directly ("`listNotesByTag` returns the stored note objects rather than copies"), and triage rejected it as `false` because "Story 3 requires this, and it matches `listNotes`". Those are the same spec-and-convention grounds every story-level review used. The same run did catch B1's companion gap: no test would notice `addTag`/`removeTag` changing a note in place (a reviewer made that change and all 61 tests passed), and it named the inconsistency between story 1 declining that test and story 4 adding it. [V-lab, [lab-log.md](lab-log.md) Experiment 10] So seeing the combined diff is necessary but not enough. Triage judges each finding against the spec and existing conventions, and when the spec itself allows the behaviour, the finding loses. The retrospective's pass differed in weighing the combined effect (a new mutable field, handed out live from a new entry point) instead of each piece's local justification. [I] A mid-epic range review is still worth running for gaps like the missing mutation test. It is not a substitute for a pass that asks what the stories do together.

The same blind spot produces smaller inconsistencies, not just bugs. `removeTag` on a tag the note lacks is a silent no-op (an explicit spec constraint), while `removeNote` on an unknown id throws (matching `getNote`). Each was correct in its own story; the two decisions were two stories apart, and nothing reconciled them until the retrospective. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, finding B4]

## A `false` verdict has no expiry date
Review triage renders `false` on a finding by checking whether the claimed problem is reachable *right now*. Nothing records the condition that verdict depends on, so when a later story changes that condition, the earlier `false` doesn't get re-examined — it gets cited. Story 1 verdicted a duplicate-id concern `false` on "no path creates duplicates" (true at the time, since nothing could delete a note yet). Story 2 hit the same concern and re-cited story 1's verdict *by reference* instead of re-deriving it. Story 4 added the first path that deletes, and the original premise had already been false for one story before anyone reproduced it. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, finding A1; [spec-skill.md](spec-skill.md)]

The lesson isn't that the verdicts were wrong — each was correct when written. It's that "verified false" and "verified false, and here is what would have to change for that to stop being true" are different claims, and BMAD's triage format only records the first one. [I]

## Ownership rules that protect a story can also protect a defect
Each story's frozen block bars touching a previous story's code, so a later story cannot "fix" an earlier one even when it should. Three separate stories in the tags epic independently found the same three-way code duplication and rejected fixing it, each time for the identical reason: the smallest fix touches a prior story's frozen code. Every rejection was individually correct. The result was duplication visible to every reviewer and fixable by none, in a 103-line file. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, finding A4]

This is the same mechanism working as designed (frozen intent doesn't drift under a later story's hands) producing a cost the design doesn't have an answer for (a cross-story cleanup nobody is allowed to schedule). BMAD's own process has no escape hatch for "this needs touching something frozen, and the frozen owner would agree." [I]

## Freezing stops at the epic boundary
The previous pattern is the freeze working too well inside an epic. Across epics it doesn't apply at all. The same requirement change (allow underscores in tags, which the tags epic's story 1 had frozen as illegal) was run twice. Inside the tags spec, `bmad-spec` found story 1's frozen lines, called them false, and would not edit them until the human said so. As a second epic in its own spec folder, the new spec stated that it overrides the old rule, but only in its own files, and never mentioned story 1's frozen block. `bmad-build` then changed the frozen validation rule and flipped two of the first epic's shipped tests, and its review didn't mention the freeze either. The first epic's `SPEC.md` and story file still say underscore is rejected. [V-lab, [lab-log.md](lab-log.md) Experiment 9/9b; [build-step-by-step.md](build-step-by-step.md)]

Put next to the previous pattern, the same mechanism is too strong inside an epic (a cleanup nobody may do) and absent between epics (a change nobody is asked about). It is also another case of "the record for the next reader drifts" below: after the second epic ships, the first epic's contract is wrong, and nothing on its side says so. Anyone reading only that spec gets the old rule. [I] For work built as many epics over shared code, a frozen story is protection against drift inside its own workflow, not a lock on the code. Changes to shared foundations from a later epic need a human to go back and reconcile the earlier epic's documents. [I]

## The record for the next reader drifts; the record nobody reads stays accurate
This shape repeats across three different kinds of artifact observed in the lab, plus a fourth read from the skill files:

- **`SPEC.md`**, the document that calls itself "the complete, preservation-validated contract," was five answered questions and two contradicted constraints out of date by the time all four stories were done — every one of those seven decisions was made correctly, inside a story, and never written back. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, findings A2/A3/B2/B5]
- **Story `Implementation Notes`**, meant for the next story's Code Map to read, quoted test counts that were already wrong once review patched in more tests — twice, off by 1 and by 2. [V-lab, [lab-log.md](lab-log.md) Experiment 5i, finding A6]
- **Hand-edits to `SPEC.md`** made outside `bmad-spec` survive small updates (the file looks current) but vanish the moment the file is truly re-derived from the memlog, because the memlog never recorded them — and nothing flags the mismatch while it's sitting there silently wrong. [V-lab, [lab-log.md](lab-log.md) Experiments 5b through 5e; [spec-skill.md](spec-skill.md)]

- **A fourth case, from the skill files rather than a lab (added 2026-10-18):** `bmad-build`'s cached `epic-<N>-context.md` is a summary of the planning docs that the build reads *instead of* them, and its header invites "Edit freely." Any hand edit lasts only until a planning file has a newer timestamp; then the cache is silently recompiled from the docs, and the edit is gone. [V, P39, [build-step-by-step.md](build-step-by-step.md) "Epic context and sprint status"; I on the loss, not observed] Unlike the three cases above, here the summary is the thing the next reader actually loads, so drift in it reaches the build directly. [I] *(Connection pointed out by an outside review of the 2026-10-18 additions that Carl pasted in; checked against the source before adding.)*

In the three observed cases, a different artifact stayed accurate the whole time: commit messages had the correct test counts every time ([build-step-by-step.md](build-step-by-step.md)'s A6), and the memlog itself never lies about what it does and doesn't contain — the drift is always between a summary artifact and the ground truth underneath it, not inside the ground truth. [I]

## Available context changes what gets escalated, not what gets found
Running the identical small change twice — once with no project context file, once with `AGENTS.md` present and pinning the exact shape of a data contract — produced the same code, the same tests, and the same defect found by review both times (an id gets silently reissued after deletion). What differed was the triage outcome: without `AGENTS.md`, the finding was a quiet note in `deferred-work.md`; with it, the same finding routed to a HALT, because the triage rule needs something concrete to weigh a fix's cost against, and only one of the two runs had it. [V-lab, [lab-log.md](lab-log.md) Experiment 4b; [build-step-by-step.md](build-step-by-step.md)]

Project context, in other words, doesn't make review find more. It makes review escalate more of what it already finds. [I]

**[?] re-check (Experiment 18, 2026-10-09):** the same change in the same repo with **no** `AGENTS.md` escalated this bug to a human decision in both of two runs (direct and through Amelia). So the 4b difference may be model drift since 2026-09-19 or run-to-run variance rather than the context file. The claim above stands as observed on 2026-09-23 but is unconfirmed as a cause. [V-lab, [lab-log.md](lab-log.md) Experiment 18]

## A model can notice that it keeps rejecting the same claim
Three independent review passes across three different stories raised the same finding (a note record with a non-array `tags` field would substring-match a filter) and rejected it each time on the same structural grounds. On the third occurrence, the build told Carl, unprompted, that being raised three times independently made this "the most likely place my reasoning is wrong" — not defending the rejection a fourth time, naming the pattern in its own verdicts as a signal worth surfacing. [V-lab, [lab-log.md](lab-log.md) Experiment 5h]

This is a different thing than the review layers themselves, which are deliberately kept blind to each other and to prior verdicts ([build-step-by-step.md](build-step-by-step.md)'s "information withheld on purpose"). This was the main session, which does see every prior triage row, drawing a conclusion about its own history of dismissals that none of the individual dismissals could have contained. [I]

## The open-question list is a moving target, not a shrinking one
Answering a spec's open question routinely opens a new, narrower one, because the answer settles the general case and exposes a case the input never addressed. Across the tags epic the open-question count moved 7 → 8 → 9 → 8 → 7 → 5, never monotonically down, as settling "lowercase" for adding a tag opened whether removing also lowercases, and settling a two-tag filter's shape opened what three duplicate entries should do. [V-lab, [spec-skill.md](spec-skill.md); [lab-log.md](lab-log.md) Experiments 5g/5h]

BMAD never closed a gap by assuming an answer to get the count down, and it never accepted an incomplete human answer either — "new codes" with no names stayed open until named. The count is a proxy for "how much of this has been decided," not "how much work is left," and it can go up on a correct step. [I]

## Triage verdicts are one sample, not a repeatable measurement
The same review skill, run twice on the same flawed commit at the same time, reached opposite calls on the same findings. A per-item rounding bug was high-and-patch in one run and medium-and-defer in the other. An ambiguous-unit finding was kept in one and rejected as `false` in the other. When the patches were applied, one run left an unvalidated export in place and deferred it to the human, while the other removed the export. Both runs caught all six main planted flaws; they differed in the judgment calls around them. [V-lab, [lab-log.md](lab-log.md) Experiment 3 and its 2026-09-21 follow-up]

This matters most alongside "a `false` verdict has no expiry date" above. A verdict that later stories re-cite by reference is not only frozen in time; it is also one draw from a process that could have gone the other way on the same evidence. Two runs is a small sample, and the variance sat in the borderline findings, not the clear defects. For anything that rests on a single `false` or `defer`, a second independent review is cheap evidence. [I]

## The memlog's audit trail credits the configured user, whoever actually spoke
`bmad-spec` logs each instruction as coming from the configured `user_name`. In Experiment 5b the memlog credited an editorial trim to "Carl" when Claude had issued it through the relay, and in 5e it credited a requirement-change update to "Carl" (Carl had approved the underlying proposal, but the update signal was Claude's). In 5c, where Carl really did answer, the attribution was correct, which is indistinguishable in the log from the two wrong cases. [V-lab, [lab-log.md](lab-log.md) Experiments 5b, 5c, 5e]

The memlog is the artifact this wiki keeps calling the ground truth ("the memlog itself never lies about what it does and doesn't contain", above). That holds for *what* was decided. It does not hold for *who* decided it. In any setup where an agent, a script, or an orchestrator passes instructions to a BMAD skill on a person's behalf, which is exactly the `bmad-build-auto` and orchestration story in [flow.md](flow.md), the log will name the person, not the agent. An audit that relies on memlog authorship needs a separate record of who actually spoke. [I]

## What this project's own retrospective on BMAD does *not* close
Folding in a reader's suggestion: `bmad-retrospective`'s Phase 4 produces action items, and six of the sixteen from Experiment 5i are about gaps in BMAD's process itself, not about the code ([build-step-by-step.md](build-step-by-step.md), [spec-skill.md](spec-skill.md)). It is tempting to read this as BMAD closing a loop on itself — the method learning from being run.

That is not what was observed, and it's worth stating exactly what the gap is. `bmad-retrospective`'s own Phase 5 finalizes a document and, in stories mode, stops — "no edits to `SPEC.md`, `stories.yaml`, or any story artifact" ([spec-skill.md](spec-skill.md); `RETROSPECTIVE.md`'s own text). Nothing reads P1 through P6 back into a skill definition, a `customize.toml`, or any file BMAD itself consults on a later run. The six process-lesson action items sit in a markdown file with `Carl (proposed)` as owner, same as every other action item, waiting on a human to decide whether and how to act on them — by hand-editing a skill override, by changing how this project runs BMAD next time, or by doing nothing. [V-lab, [lab-log.md](lab-log.md) Experiment 5i]

So the loop that closes is: an epic ships, `bmad-build`'s Learn-and-adjust stage retrospects on *that epic*, and produces proposals a human routes back into Plan for the *next* epic ([flow.md](flow.md)). The loop that does not exist is: BMAD's own process definitions absorbing what a retrospective learned about BMAD's own process definitions. If that second loop is ever going to close, this research project is the only thing positioned to close it — by feeding P1 through P6 somewhere BMAD itself will be run from next, which nothing does automatically today. [I]

## Not yet checked

Whether any of these patterns hold on a larger epic (more than four stories), on a team with more than one human in the loop, or on a codebase where `AGENTS.md` names the specific risk a later review escalates (rather than only the data contract shape, as in the one case tested). [?]

---

??? info "About this page"

    > **[?] re-check at 7.1.0 (re-pinned 2026-12-01).** These findings come from 6.12.0 labs and stand as observations of that version. Whether they still hold in v7 is untested. The cross-story and frozen-code findings depended on `bmad-spec` (removed) and `bmad-build` / `bmad-code-review` (both changed; review now diffs from the branch merge base). The retrospective findings depended on `bmad-retrospective`, which was rebuilt: 14 files, −3,344 lines, and it now takes an epic from the ticket tree and drops sprint mode (CHANGELOG v7.0.0; `sources.md` Pin block).

    *Patterns that only show up by looking across several experiments or several stories at once — not new claims about BMAD, but connections between claims already tagged and sourced elsewhere in this wiki. Same discipline as every other page: [V-lab] traced to a specific lab observation (source pointed to below), [I] inferred, [?] unclear. Nothing here is evidence on its own; each pattern links back to the pages and experiments that are. Written 2026-09-24, unattended, folding in a reader suggestion Carl asked for by name. Triage-variance and memlog-attribution sections, and the B4 note, added the same day from Carl's review pass of [lab-log.md](lab-log.md). "Freezing stops at the epic boundary" added 2026-09-29 from Experiment 9/9b. Experiment 10 paragraph added to the first section 2026-09-30. Epic-context cache added as a fourth (source-read, not lab) case of "the record for the next reader drifts" 2026-10-18, not yet reviewed. Patterns changed from callout boxes to headings 2026-11-07 so the page's table of contents lists them (formatting only, no wording changed).*
