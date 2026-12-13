# v7: Planning Documents with `bmad-facilitate`

The v7 replacement for [prd-skill.md](prd-skill.md), [architecture-skill.md](architecture-skill.md) and [ux-skill.md](ux-skill.md). The v6 pages stay as they are; this page describes 7.1.0.

!!! tip "TL;DR"
    In v7 there's no `bmad-prd`, `bmad-architecture` or `bmad-ux`. John (PM), Winston (architect), Sally (UX) and Mary (analyst) each coach their documents through one shared engine, `bmad-facilitate`. Founder's Nadia and Creative's Clio use it too. The engine knows how to coach; **templates** know what each document is: its sections, questions, pushback, and when it's done. The Method module ships 35 templates, plus rubrics. A team changes a document by extending its template, not by editing a skill. The draft document is the run's only state (no memlog), and a finished run can end in a reader-shaped HTML view. [V, P49]

## Engine and templates

**The engine** coaches "for a reader who will act on the output without this conversation. They hold the domain knowledge; you draw it out, pressure-test thin claims, and shape the result." [V, P49 `bmad-facilitate/SKILL.md`] A calling agent passes its persona, template libraries, intent, inputs, output path, and mode. [V, P49]

**A template is coaching instructions in markdown.** Headings give the document's shape. HTML comments the reader never sees tell the coach `purpose`, `stance`, `inputs` (facts only the user knows, "so the coach always asks rather than guessing"), `writing` rules, and `done when`, plus per-section guidance on what to ask and when to push back. [V, P49 `docs/customize/how-document-templates-work.md`] Frontmatter names the owning agent, the facilitation order, a rubric, and optional `mode`, `order: fixed`, `view`, and `forbid_id_prefixes`. [V, P49 `template-prd.md`, `template-arch-spine.md`]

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
- **Assumptions are tagged inline** as `[ASSUMPTION: ...]` until the user confirms them. "A blanket yes leaves individual tags open until confirmed." [V, P49 `SKILL.md` Writing and visuals]
- **No memlog.** "The document is the run's only persistent state." Open sections carry `<!-- open -->` markers, and resume picks up at the first open section. Merged templates and reviews go to a temp folder deleted at Close. [V, P49 `SKILL.md` Conventions, Create and resume]

## Finishing: review depth and the HTML view

Finalize runs nine steps, with review scaled to stakes [V, P49 `references/finalize.md`]:

- **Quick** (fast mode, lowest stakes): one inline pass.
- **Standard** (normal internal or product work): one combined review-and-polish pass covering the rubric, a fresh-reader check, and configured standards.
- **Thorough** (multi-part or high-blast-radius contracts, regulated or contracted stakes, or on request): one reconciliation subagent per source, parallel reviewers, then the editorial standards in order.

The **fresh reader** reads only the document and its companions and reports "what still blocks acting on it without this conversation". [V, P49] The user then sees the three lowest-confidence decisions or standing assumptions before Close, not every tag. [V, P49 step 7]

**Close** sets `status: final`, unless a blocking open question keeps it `draft`. It can build a self-contained HTML view "organized around how its reader uses it", followed by a **fidelity check**: nothing in the view a reader would take as fact that the document doesn't support, and nothing the document settled that the view drops. "The view is the deliverable … `{doc}` is the record behind it." [V, P49 `finalize.md` Close] Six templates default to `view: always`, among them `brief`, `prfaq` and `ux-audit`. [V, P49 frontmatter] **[?] re-check at 7.2.1:** now "shaped around how its reader uses it", and the visual guidance is looser on purpose.

**Headless** runs ask nothing, tag guesses, and end in one JSON payload with status `complete`, `partial` or `blocked`. Validate is strictly read-only. [V, P49 `references/headless.md`]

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
| Architecture spine, reviewer gate, `lint_spine.py` ([architecture-skill.md](architecture-skill.md)) | `arch-spine` template with `AD-n` rules, rubric review by stakes; no `lint:` hook declared in any Method template |
| PRD Validate wrote an HTML report (Experiment 15) | Validate is read-only review plus an offer to Update; the HTML *view* is a reader deliverable at Close |
| One PRD | `prd-program`, `prd`, `prd-epic` by level |
| Customize via `customize.toml` overrides | Template extensions plus `bmad-customize`; undeclared override keys halt rendering (CHANGELOG v7.0.0) |

[V on v7 cells, P44 and P49; I on the lint comparison, based on a grep of the Method templates' frontmatter]

**Brownfield ratification survives.** The `arch-spine` stance says "on brownfield, inspect the codebase first and ratify live conventions". That's the behavior Experiment 11 probed in v6. [V, P49 `template-arch-spine.md`] Whether v7 ratifies rules that live only in UI code, the gap Experiment 11 found, is untested. [?]

## What this means

All [I]:

- **The PRD now stays thin by design.** `prd`'s stance: "This document stays thin"; one-epic detail goes under that epic's "Saved for this epic" and no FR lists appear (`forbid_id_prefixes: [FR]`). Detailed requirements wait for `prd-epic` at epic inception. Planning moves later and closer to the build. [V, P49 `template-prd.md`; I on the effect]
- **The PRD and the architecture are linked by numbers.** `arch-spine` checks every `AD-n` against the PRD's numeric `OKR-N` Passable/Good bands and its pass-or-fail `INV-N` invariants. That's a sharper link than v6's prose handoff, and it's what Sofia's `companions:` carry to the build. [V, P49 `template-arch-spine.md` writing; I]
- **Review depth is the coach's call by stakes**, unless a team pins it in customization. A team wanting every PRD reviewed thoroughly should set that, not rely on the default.

## Not yet checked

- `customize.toml` in full (79 lines; only key names read), `assets/` and `progress.py`. [?]
- Each agent's own skill (John, Winston, Sally, Mary): how they pick a template and what they pass. Only the engine side was read. [?]
- The six rubrics and `guidance-method.md`. [?]
- Any of this run on 7.1.0. [?]

---

??? info "About this page"

    > **[?] re-check at 7.2.1 (re-pinned 2026-12-12).** The 35 templates and their owners are unchanged. 7.2.0 changed how optional sections are handled: the coach decides from context and quietly drops the ones that don't apply, where 7.1.0 raised each one aloud. At the end it lists only dropped sections that were a judgment call. The technical templates (PRD, epic, SRS, architecture and UX for an epic) adopt `WHEN ... shall` requirements, and the initiative PRD gains a Capabilities Matrix. The brief template was softened. Affected claims are marked, not rewritten.

    *Describes BMAD-METHOD **v7.1.0** (tag `v7.1.0`, worktree `labs\BMAD-METHOD-v7.1.0`). Source P49 in `../sources.md`:*

    - *`skills/core-tools/bmad-facilitate/SKILL.md` and `references/finalize.md`, `headless.md`, `update-validate.md` (full); `customize.toml` key names*
    - *`docs/customize/how-document-templates-work.md` (full)*
    - *`template-prd.md` and `template-arch-spine.md` (frontmatter and first sections); the `doc-templates/` file list and frontmatter `mode` / `order` / `view` (grepped)*

    *The template list by agent is from the CHANGELOG (P44). Tags: [V] traced to those files, [I] inferred, [?] unchecked. No lab has run 7.1.0. Third v7 page (Carl's 2026-12-01 decision: v6 pages kept, v7 pages beside them). Drafted 2026-12-03 with Carl present; not yet reviewed.*
