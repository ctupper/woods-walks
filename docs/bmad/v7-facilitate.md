# v7: Planning Documents with `bmad-facilitate`

The v7 replacement for [prd-skill.md](prd-skill.md), [architecture-skill.md](architecture-skill.md) and [ux-skill.md](ux-skill.md). The v6 pages stay as they are; this page describes 7.1.0, checked against 7.2.1 (changes marked "7.2").

!!! tip "TL;DR"
    In v7 there's no `bmad-prd`, `bmad-architecture` or `bmad-ux`. John (PM), Winston (architect), Sally (UX) and Mary (analyst) each coach their documents through one shared engine, `bmad-facilitate`. Founder's Nadia and Creative's Clio use it too. The engine knows how to coach; **templates** know what each document is: its sections, questions, pushback, and when it's done. The Method module ships 35 templates, plus rubrics. A team changes a document by extending its template, not by editing a skill. The draft document is the run's only state (no memlog), and a finished run can end in a reader-shaped HTML view. [V, P49]

## Engine and templates

**The engine** coaches "for a reader who will act on the output without this conversation. They hold the domain knowledge; you draw it out, pressure-test thin claims, and shape the result." [V, P49 `bmad-facilitate/SKILL.md`] A calling agent passes its persona, template libraries, intent, inputs, output path, and mode. [V, P49]

**A template is coaching instructions in markdown.** Headings give the document's shape. HTML comments the reader never sees tell the coach `purpose`, `stance`, `inputs` (facts only the user knows, "so the coach always asks rather than guessing"), `writing` rules, and `done when`, plus per-section guidance on what to ask and when to push back. [V, P49 `docs/customize/how-document-templates-work.md`] Frontmatter names the owning agent, the facilitation order, a rubric, and optional `mode`, `order: fixed`, `view`, and `forbid_id_prefixes`. [V, P49 `template-prd.md`, `template-arch-spine.md`] At 7.2, seven templates also declare a `lint:` hook (below). [V, P57]

**Where templates come from**, first match per id wins [V, P49]:

1. The project's `_bmad/custom/facilitate-templates/`.
2. Extra libraries in `workflow.template_libraries`, team or personal.
3. Libraries the calling agent passes.
4. Each installed module's `doc-templates/`.

## The templates (Method module)

35 templates in `skills/method/bmod-method/doc-templates/`, with six rubrics and one guidance file. [V, P49 file list] By owner [V, P44 CHANGELOG v7.0.0; P49 frontmatter for prd and arch-spine]:

- **Mary and John (product):** `brief`, `prfaq`, `brd`, `business-case`, `opportunity`, `narrative`, `trigger-map`, `charter`, `experiment`, `prd-program`, `prd`, `prd-epic`, `prototype-plan`, `srs`, `launch`, `pitch`.
- **Winston (architecture, 12):** `arch-enterprise`, `arch-spine`, `arch-epic`, `solution-design`, `api-design`, `migration-plan`, `tech-evaluation`, `production-readiness`, `agent-readiness`, `decision-record`, `postmortem`, `security-review`.
- **Sally (UX, 8):** `ux-system`, `ux-epic`, `ux-quick`, `ux-audit`, `brand-identity`, `design-direction`, `website-design`, and the shared `trigger-map`.

**Documents come in levels, like the ticket tree.** The PRD alone is three templates: `prd-program`, `prd` for an initiative, and `prd-epic`. Architecture likewise splits into `arch-enterprise`, `arch-spine` and `arch-epic`. Each template's `not_for` line points to its neighbors. [V, P49 `template-prd.md` `not_for`; `template-arch-spine.md` `not_for`]

## How a run goes

- **Modes:** `freeform` (the default), `step-by-step`, and `fast`. The user can switch mid-run or say "finish". A template with `order: fixed` refuses freeform; six do (`experiment`, `opportunity`, `postmortem`, `prfaq`, `tech-evaluation`, `ux-audit`). Urgency cues ("keep it quick") shift to fast. [V, P49 `SKILL.md` Mode; doc-templates frontmatter]
- **The opening:** one line naming the mode, then an uninterrupted brain dump. The coach places its facts into sections, asks "anything else?", reads back purpose, reader and stakes, and only then asks cross-cutting questions, one group per message. [V, P49 `SKILL.md` Facilitation]
- **Coaching posture:** "Never invent or default required `inputs` or resolve contradictions silently." Judgment sections (goals, scope, rules, measures) are "workouts rather than full drafts up front". When the user is stuck, the coach offers options, "at least one of them unexpected", and "an offered idea is not an input until the user takes it". [V, P49]
- **Optional sections (7.2):** the coach now decides `optional` and `include when` sections "from context", includes what serves the document and "silently" settles out the rest, asking only "when an unclear condition would materially change the work". At 7.1.0 it verified each condition aloud. [V, P57 `SKILL.md` diff]
- **Assumptions are tagged inline** as `[ASSUMPTION: ...]` until the user confirms them. "A blanket yes leaves individual tags open until confirmed." [V, P49 `SKILL.md` Writing and visuals]
- **No memlog.** "The document is the run's only persistent state." Open sections carry `<!-- open -->` markers, and resume picks up at the first open section. Merged templates and reviews go to a temp folder deleted at Close. [V, P49 `SKILL.md` Conventions, Create and resume]

## Finishing: review depth and the HTML view

Finalize runs nine steps, with review scaled to stakes [V, P49 `references/finalize.md`]:

- **Quick** (fast mode, lowest stakes): one inline pass.
- **Standard** (normal internal or product work): one combined review-and-polish pass covering the rubric, a fresh-reader check, and configured standards.
- **Thorough** (multi-part or high-blast-radius contracts, regulated or contracted stakes, or on request): one reconciliation subagent per source, parallel reviewers, then the editorial standards in order.

The **fresh reader** reads only the document and its companions and reports "what still blocks acting on it without this conversation". [V, P49] The user then sees the three lowest-confidence decisions or standing assumptions before Close, not every tag. At 7.2 that read also lists only the "judgment-call omitted sections worth confirming", where 7.1.0 reported every settled-out section with its reason. [V, P49 step 7; P57 `finalize.md` diff]

**Close** sets `status: final`, unless a blocking open question keeps it `draft`. It can build a self-contained HTML view "shaped around how its reader uses it" (7.1.0: "organized around"), followed by a **fidelity check**: nothing in the view a reader would take as fact that the document doesn't support, and nothing the document settled that the view drops. [V, P49, P57 `finalize.md` Close] 7.2 reframes the view as "a creative, interactive projection built for its reader; `{doc}` is the canonical markdown record behind it". `{design_system}` and brand standards are now the visual foundation, and a template's `layout` is read as a reading-flow goal, not a widget list; `agent-readiness` dropped its `layout` line. [V, P57 `finalize.md`, `template-document-template.md`, `template-agent-readiness.md` diffs] Six templates still default to `view: always`: `agent-readiness`, `brand-identity`, `brief`, `pitch`, `prfaq`, `ux-audit`. [V, P57 frontmatter grep]

**Headless** runs ask nothing, tag guesses, and end in one JSON payload with status `complete`, `partial` or `blocked`. Validate is strictly read-only. [V, P49 `references/headless.md`]

## Requirement wording and the spec linter (7.2)

!!! warning "The linter is gone at 7.3.0"
    `spec_lint.py` is not in the 7.3.0 tree, and no template declares a `lint:` hook any more (0 of 35). It went in the Amelia commits ([#3447](https://github.com/bmad-code-org/BMAD-METHOD/pull/3447), [#3457](https://github.com/bmad-code-org/BMAD-METHOD/pull/3457)), and the 7.3 CHANGELOG doesn't mention it. The EARS and ASD-STE100 writing rules in `guidance-method.md` stay. The 7.2 description below is kept as the record. [V, P65 `git ls-tree`, `git log` on the file, template grep; I on "not mentioned", from reading the v7.3.0 CHANGELOG section]

`guidance-method.md` gained an "EARS and ASD-STE100" section. Requirements and invariants in `prd-program`, `prd`, `prd-epic`, `srs` and UX functional specs are written in one of six EARS patterns (`The <system> shall …`, `WHEN …`, `WHILE …`, `IF … THEN …`, `WHERE …`, or a combination). Architecture specs, decision records and `brd` get the plain-language rules without forced `shall`: one meaning per word, an explicit actor, one requirement per sentence, a 25-word cap, no vague qualifiers such as "robust" or "seamlessly". `prfaq`, `pitch`, `narrative`, `brief` and `brand-identity` "keep a natural human voice". [V, P57 `guidance-method.md`]

Seven templates run `spec_lint.py` at Finalize step 1 through a `lint:` hook: `prd-program`, `prd`, `prd-epic`, `srs`, `arch-epic`, `decision-record`, `ux-epic`. `arch-spine` has none. The script calls itself an "Advisory linter", and the guidance says to "fix genuine EARS or clarity gaps" while keeping "intentional user-approved wording". [V, P57 template frontmatter grep, `spec_lint.py` docstring, `finalize.md` step 1]

The initiative `prd` now forbids `REQ` as well as `FR` ids, adds `CAP-N` capabilities and a **Capabilities Matrix** mapping each capability to its owning epics and the OKRs it moves, and writes invariants in EARS. [V, P57 `template-prd.md` diff]

## Customizing for a team

Three ways to change a document [V, P49 `how-document-templates-work.md`]:

| Want | Approach | Upstream updates still arrive? |
|---|---|---|
| Keep the shipped document, add rules | **Extension:** `extends: prd` with only the additions | Yes |
| Rebuild the same document for everyone | **Replacement:** a copy keeping the id | No |
| A separate document beside it | **New template** with its own id | No |

"Start with an extension." `bmad-customize` picks the approach from a plain request ("every PRD needs a support readiness section"), writes the file, and shows the merged result. Cross-document settings (editorial standards, reviewers, output folder, default mode, visuals, HTML view, voice guide) live in `bmad-facilitate`'s customization, not in templates. [V, P49; `customize.toml` keys]

## Compared with v6

| v6.12 | v7.1.0 |
|---|---|
| Three skills: `bmad-prd`, `bmad-architecture`, `bmad-ux` | One engine plus 35 templates; agents own templates |
| Memlog per PRD, document re-derived from it ([prd-skill.md](prd-skill.md)) | No memlog; the draft holds state (Sofia's tickets keep theirs, [v7-sofia.md](v7-sofia.md)) |
| Architecture spine, reviewer gate, `lint_spine.py` ([architecture-skill.md](architecture-skill.md)) | `arch-spine` template with `AD-n` rules, rubric review by stakes; no `lint:` hook at 7.1.0; at 7.2 an advisory EARS linter on seven requirement-bearing templates, still none on `arch-spine`; removed again at 7.3 |
| PRD Validate wrote an HTML report (Experiment 15) | Validate is read-only review plus an offer to Update; the HTML *view* is a reader deliverable at Close |
| One PRD | `prd-program`, `prd`, `prd-epic` by level |
| Customize via `customize.toml` overrides | Template extensions plus `bmad-customize`; undeclared override keys halt rendering (CHANGELOG v7.0.0) |

[V on v7 cells, P44, P49 and P57; the lint cell from greps of the Method templates' frontmatter at both tags]

**Brownfield ratification survives.** The `arch-spine` stance says "on brownfield, inspect the codebase first and ratify live conventions". That's the behavior Experiment 11 probed in v6. [V, P49 `template-arch-spine.md`] Whether v7 ratifies rules that live only in UI code, the gap Experiment 11 found, is untested. [?]

## What this means

All [I]:

- **The PRD now stays thin by design.** `prd`'s stance: "This document stays thin"; one-epic detail goes under that epic's "Saved for this epic" and no FR lists appear (`forbid_id_prefixes: [FR]`, `[FR, REQ]` at 7.2). Detailed requirements wait for `prd-epic` at epic inception. Planning moves later and closer to the build. [V, P49 `template-prd.md`; I on the effect]
- **The PRD and the architecture are linked by numbers.** `arch-spine` checks every `AD-n` against the PRD's numeric `OKR-N` Passable/Good bands and its pass-or-fail `INV-N` invariants. That's a sharper link than v6's prose handoff, and it's what Sofia's `companions:` carry to the build. [V, P49 `template-arch-spine.md` writing; I]
- **Review depth is the coach's call by stakes**, unless a team pins it in customization. A team wanting every PRD reviewed thoroughly should set that, not rely on the default.
- **7.2 gives the coach more silent judgment.** Optional sections are dropped without asking, and the user hears only about the judgment calls. That's less chatter, but a reviewer of the finished document no longer gets a list of what was left out and why.
- **The linter is a nudge, not a gate** (7.2; removed at 7.3, so only the writing rules remain). It is advisory by design and skips narrative templates. A team that wants EARS enforced would have to make it blocking itself. Whether it catches the wording that actually trips a coding agent is untested.

## Not yet checked

- `customize.toml` in full (79 lines; only key names read), `assets/` and `progress.py`. [?]
- Each agent's own skill (John, Winston, Sally, Mary): how they pick a template and what they pass. Only the engine side was read. [?]
- The six rubrics. [?] (`guidance-method.md` has been read; its EARS section is quoted above.)
- ~~`spec_lint.py` beyond its header~~: what it flags and how it exits is on [v7-sofia.md](v7-sofia.md), which ran it in Experiment 27.
- The 7.2 diffs of `template-brief.md`, `prd-epic`, `arch-epic`, `ux-epic`, `srs`, `decision-record` and the rubrics, beyond their `lint:` lines. [?]
- Any of this run in a lab, at 7.1.0 or 7.2.1. [?]

---

??? info "About this page"

    > **Checked at 7.3.0 on 2026-12-24 (P65).** `spec_lint.py` and every template `lint:` hook were removed (box in the linter section); the two gone quotes were its docstring and its guidance line. `bmad-facilitate` gained a chat icon (`📝`) and a frontmatter safety check that refuses a field-by-field rewrite when one YAML entry holds several keys. Unchanged: 35 templates, 6 `view: always`, 6 `order: fixed`, the initiative PRD's `[FR, REQ]` and Capabilities Matrix, the EARS guidance.

    > **Checked at 7.2.1 on 2026-12-22 (P57), unattended.** Re-check marks cleared. The 35 templates, their owners, the six `view: always` and six `order: fixed` templates, and `arch-spine` are unchanged. Changed and now on the page: silent handling of optional sections, the Close view wording, the EARS guidance and advisory `spec_lint.py` hook on seven templates, and the initiative PRD's Capabilities Matrix. `headless.md`, `update-validate.md` and `how-document-templates-work.md` have no diff.

    *Describes BMAD-METHOD **v7.1.0** (tag `v7.1.0`, worktree `labs\BMAD-METHOD-v7.1.0`), checked at **v7.2.1** (worktree `labs\BMAD-METHOD-v7.2.1`, source P57). Source P49 in `../sources.md`:*

    - *`skills/core-tools/bmad-facilitate/SKILL.md` and `references/finalize.md`, `headless.md`, `update-validate.md` (full); `customize.toml` key names*
    - *`docs/customize/how-document-templates-work.md` (full)*
    - *`template-prd.md` and `template-arch-spine.md` (frontmatter and first sections); the `doc-templates/` file list and frontmatter `mode` / `order` / `view` (grepped)*

    *The template list by agent is from the CHANGELOG (P44). Tags: [V] traced to those files, [I] inferred, [?] unchecked. No lab has run 7.1.0. Third v7 page (Carl's 2026-12-01 decision: v6 pages kept, v7 pages beside them). Drafted 2026-12-03 with Carl present; reviewed by Carl 2026-12-26.*
