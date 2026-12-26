# v7: Sofia and the Ticket Tree

The v7 replacement for [spec-skill.md](spec-skill.md), sprint planning, epics-and-stories, and correct-course. The v6 pages stay as they are; this page describes 7.2.1.

!!! tip "TL;DR"
    In v7, Sofia (`bmad-agent-po`, the Product Owner) owns planning and tracking. She turns any input into a **ticket**: a markdown file that acts as the spec at its level (program, initiative, epic, story). She splits it into the level below in a `tickets.toml`, writes each story as a short, testable contract, and keeps status in one place. Since 7.2, requirements follow one sentence pattern ("WHEN … shall …") and keep the same id from the PRD to the retrospective. She doesn't write code, doesn't run the PM, UX or architect agents in her own chat, and never makes product or UX calls. Under the hood, the v6 `bmad-spec` model survives: an append-only `.memlog.md` per container, with Requirements re-derived from it. [V, P44, P46, P47, P54]

## What she does

Seven menu items: **SPEC** (requirements from an input into a ticket), **TICKETS** (start, author or slice a container; refine an epic; plan an epic's stories), **REFINE** (one ticket), **BOARD** (publish, start, move, assign, block, close, drop), **VALIDATE**, **REPLAN** (a mid-flight change) and **STORE** (connect a tracker). [V, P47 `customize.toml`]

She sizes new work by "blast radius", and a user override becomes a `Decision:` line. [V, P47 `workflow.md` Intake]

- **Story:** one story or bug; "a standalone single-story capability stays a story, not an epic".
- **Epic:** one cohesive capability needing several stories.
- **Initiative:** several capabilities "sharing outcomes, invariants, or nouns".
- **Program:** several bounded initiatives under one portfolio.

## The ticket tree

Each container has its own ticket file, its own `.memlog.md`, and its companion runs (UX, architecture) at the top of its folder. Its breakdown sits in a `tickets/` folder inside it. [V, P47 `workflow.md` The ticket tree]

```
_bmad-output/
  initiative-checkout/
    initiative-checkout.md        the initiative's ticket (its spec)
    .memlog.md                    the log its Requirements derive from
    ux-system-checkout/           a companion run, beside its ticket
    tickets/
      tickets.toml                the epics, in build order
      epic-cart-rules/
        epic-cart-rules.md
        .memlog.md
        tickets/
          tickets.toml            every planned story, pulled or not
          story-shoppers-build-a-cart.md        Refined Story (Sofia)
          story-shoppers-build-a-cart-plan.md   build plan + status (Amelia)
  backlog/
    bug-checkout-total-ignores-discount-codes.md
```

*(Example names from the skill's own file.)*

Rules worth knowing [V, P47 `workflow.md`]:

- **Order in `tickets.toml` is the build order**, not the id. Ids are never reused. Write `3` within an epic and `2.3` from another epic.
- **A story's status lives in its plan file, never the story file.** "A leaf file is truth once it exists" for its id, title, `after` and `hitl`.
- **A story can exist with no file.** Then it's just an entry in `tickets.toml`, in the `planned` state. `tickets.py pull` writes the file when it needs detailing.

## How a container ticket gets written (SPEC)

Sofia reads the input plus any linked `sources:` and `companions:` in one pass, then writes the container's ticket. Every ticket has an Outcome, OKRs, Invariants, `Done when`, Boundaries, typed References, and `Assumption:` / `Open question:` notes. A program or initiative lists **Capabilities**; an epic lists **Requirements** and a table of which story covers what. [V, P54 `spec.md`, `initiative-template.md`, `epic-template.md`]

**Requirements follow one pattern (new in 7.2).** The style is called EARS: one `shall` per line, a named subject, 25 words or fewer, no vague words.

- Normal case: `WHEN [trigger], [the system] shall [observable response].`
- Failure case: `IF [unwanted condition], THEN [the system] shall [response].`

**Ids carry through unchanged (new in 7.2).** Sofia keeps the ids John's PRD gave: `INIT-01` and `CAP-1` for scope, `E01-REQ-01` for requirements, `INV-1` for rules that must always hold, `OKR-1` for measures. Before 7.2 she wrapped them in her own `R<n>` numbers. Trees that use `R<n>` still work and aren't renumbered. [V, P54 `spec.md` Spec Law 6, `slice.md`]

- **The memlog is the authority, as in v6.** `.memlog.md` is append-only. Each run re-derives the Capabilities, Requirements, Invariants, Assumption and Open question lines from it, and a change goes into the memlog, "never into them by hand". Title, outcome, boundaries and `Decision:` / `Parked:` / `Source conflict:` notes are left alone. [V, P46, P54 `spec.md` Memory and derivation] Compare [spec-skill.md](spec-skill.md), "The memlog: the real source of truth". [I]
- **A PRD map is adopted verbatim.** If John's PRD has a Capabilities Matrix, an Epic Map or a story slice map, Sofia uses its names, ids, boundaries and scope as given and flags only "real code, invariant, or scope conflicts". [V, P46, P54 `slice.md`]
- **Sparse input gets one question first:** *"What proves this worked and how will we measure it?"* [V, P46 `spec.md` The Operation]
- **Contradictions are never settled silently.** Both positions go to the user, to fix or to ignore with a `Decision:` line. [V, P46 `spec.md` Contradiction arbiter]
- **The eight-line Spec Law** includes: "Every load-bearing source claim lands in the ticket or a companion", and every sentence must carry load-bearing content. [V, P46 `spec.md`]

## How work is split (TICKETS)

- **Initiative into epics:** with a PRD Epic Map, the split is settled. Without one, "1 capability = 1 epic", and rollout or pilot phases are never cut as epics. Decisions several epics share get one home: an architecture spine section, or a `hitl` story in the opening epic that the others wait on. [V, P46 `slice.md`, `validate-checks.md` Tree]
- **Epics start thin** (`refined: false`, no Requirements) and get refined before their stories are planned. Refining passes a "PRD judgment gate": at real stakes, open product questions send the user to John in a fresh chat. [V, P46 `slice.md` Refining an epic]
- **Epic into stories:** "cohesive end-to-end journeys", typically 1 to 3 per epic, never horizontal layers ("a migration, endpoint, screen, validation, or isolated config"). There are no standalone setup or go-live stories. "Stories touching the same code form one ordered lane." [V, P46 `slice.md`]
- **Every story is detailed at epic inception by default** into a **Refined Story**: `WHEN … shall` requirements citing the epic's ids, the invariants it must respect, and a small table of inputs, expected results and how each is checked. Sofia opens every referenced file to check that paths and anchors resolve, and the user approves each story. Leaving stories thin until pickup is opt-in. [V, P54 `slice.md`, `story-template.md`; P47 `ticket.md`] Older Given/When/Then stories still work. A team that wants the old format can set `ticket_template`, which then applies at every level. [V, P54 `ticket-tree.md`]

## The two automatic checks (new in 7.2)

Sofia runs both scripts while writing and slicing. The retrospective also runs the coverage check. [V, P54 `spec.md`, `slice.md`, `ticket.md`; retrospective `evidence-gathering.md`]

**Coverage: `tickets.py trace`.** It compares the ids in an epic with the ids its stories and build plans cite. Tested on a small planted epic ([Experiment 27](lab-log.md#experiment-27-what-the-coverage-check-catches-and-misses)):

| Planted in the epic | Result |
|---|---|
| A requirement no story covers | Caught |
| A story citing an id that doesn't exist | Caught |
| An OKR with no requirement that measures it | Caught |
| A linked context file that doesn't exist | Caught |
| A build plan that drops its story's ids | Caught |
| **An invariant that no story cites** | **Missed: reported as clean** |
| **Two stories that change the same code, with no order between them** | **Missed: reported as clean, and both are ready to start** |

[V-lab, 7.2.1]

**Wording: `spec_lint.py`.** It flags a missing `shall`, two `shall`s in one line, `IF` without `THEN`, vague words such as "fast", passive wording, and lines over 25 words. It's advisory: Sofia fixes real gaps and leaves wording you approved. It doesn't judge meaning; two requirements that contradicted each other passed. [V, P54; V-lab, Experiment 27]

**Both scripts exit 0 even when they find problems.** A CI job has to read `clean` in the `trace` output, or pass `--fail-on-findings` to `spec_lint.py`. [V-lab, Experiment 27; V, `spec_lint.py --help` for the flag]

**Neither reads the code.** They compare ids and sentences, so a clean result means every requirement has an owner, not that it was built. BMAD's own check list says "citing an id alone is not coverage" and gives that judgment to a reviewing agent. [V, P54 `validate-checks.md` Set, `validate.md`]

## Writing one ticket (REFINE)

The rules from P47 `ticket.md`, checked again at 7.2.1 (P54):

- **Each fact lives in one place.** A Refined Story is "a verification contract … rather than a second spec". Parent prose stays in the epic, and code paths and build tasks go in Amelia's plan. [V]
- **No source-code paths or snippets** unless the snippet is the decision. [V]
- **Every ticket gets a risk level** (`low` / `medium` / `high`) with a one-line reason; the user decides. A high-risk ticket names one extra check. [V]
- **Estimates are recorded only when the user gives one.** Sofia never proposes one. [V]
- **A bug carries reproduction steps and a cause hypothesis, "never a fix".** Sofia runs the steps when that's cheap, and if the behavior already holds, she creates nothing. [V] (Lab Experiment 20 saw this on the preview: she ran the reproduction first and found a second failing case. [V-lab, preview build])
- **`hitl: true` only when a person does part of the work.** [V]

## Status: who moves what

Builds write `draft` through `built`, and `bmad-build-auto` can write `blocked`. Sofia sets `done`, `dropped` or an assignee "only when the user says so". In the repo store that's `tickets.py mark`, which writes only the plan file. An orchestrator may also set `done`. [V, P47 `board.md` Status] A story at `built`, or still `in-review`, already satisfies a later story's `after`; only waiting on a whole epic needs `done`. [V, P44, P60 `ticket-tree.md`] See [v7-preview.md](v7-preview.md) for what that may mean for cross-story defects. [I]

Trackers (GitHub Issues, Jira, Linear, Notion, Trello, Shortcut) are remotes that Sofia pushes to and reads back from. "Nothing syncs automatically", and the markdown files stay the working copy. On the repo store, approving a change is the same as committing it, and Sofia never pushes. [V, P44; P47 `board.md`, `workflow.md` Conventions]

## Mid-flight changes (REPLAN)

This replaces `bmad-correct-course`. **"No proposal file."** Sofia maps the blast radius (the ticket, memlog, breakdown, children and all companions; parent and sibling epics when it can ripple). She names any build to pause ("never edit its plan") and any `done` code needing a follow-up story. If product, UX or architecture changed, she hands off to John, Sally or Winston in fresh chats and stops until they're done. Then she re-derives requirements with ids kept, re-slices unstarted work, drops obsolete entries, and records a dated `Decision:`. [V, P47 `replan.md`] The v6 skill's Approve/Edit/Skip per proposal and its Minor/Moderate/Major classification ([flow.md](flow.md)) have no named counterpart. [I]

## Compared with v6

| v6.12 | v7.2.1 (Sofia) |
|---|---|
| `bmad-spec` → `SPEC.md` in `specs/spec-<slug>/` | SPEC → `<type>-<slug>.md` container ticket, at any level |
| `stories.yaml` / `epics.md` + `sprint-status.yaml` | `tickets.toml` per container; status in plan files |
| Stories carried as spec sections or story files | Refined Story per story, `WHEN … shall` requirements, written at epic inception |
| Readiness gate (PASS / CONCERNS / FAIL) | Ticket, Set, Tree and Dependencies checks (`validate-checks.md`); plus `trace` and `spec_lint.py`; no named readiness verdict |
| `bmad-correct-course` with a change proposal | REPLAN, no proposal file, specialists in fresh chats |
| Memlog → `SPEC.md` | Memlog → container Capabilities or Requirements (same model) |
| Epic context compiled at build time | Ticket + companions read at build time ([v7-build.md](v7-build.md), "The context") |

[V on each v7 cell, P44 to P47 and P54; I on the readiness and correct-course mapping]

## What this means for the lab findings

All [I] unless marked:

- **Freezing across epics (Experiment 9b):** v7 adds two planning-time mechanisms, one home for each shared decision and the `tickets.py status` order flags. Neither touches code-level freezing at build time.
- **Cross-story defects (B1):** still exposed. Planning has two guards: stories touching the same code should form one ordered lane, and a reviewing agent checks that unordered items share no code. [V, P54 `slice.md`, `validate-checks.md` Dependencies] Both depend on someone seeing the overlap in advance. The coverage check doesn't help: it passed two stories that share code as clean. [V-lab, Experiment 27] And `in-review` and `built` unblocking the next story leaves less time to catch it.
- **Invariants are the natural place to write down a rule like the one B1 broke** ("the store owns its notes"). v7 carries them to the stories that cite them and into the build plan. But if no story cites one, `trace` stays silent, so check that list by eye.
- **Decisions dropped by distillation (Experiments 23 and 24):** the risk moved to whether Sofia keeps Spec Law 7 and links the right companion, not whether a compiler cuts a decision. This is what the planned v7 lab test checks (`STATE.md`).

## Not yet checked

- Sofia herself on any 7.x release. Experiment 27 ran her scripts on hand-written tickets, and Experiments 19 and 20 used the October preview. [?]
- `store-setup.md`, the tracker configs, `memlog.py`, and most of `tickets.py` (only the trace logic was read). [?]
- How headless or autonomous runs behave beyond the two lines in `workflow.md` (no stopping to ask; open questions recorded, never answered). [?]
- Customization keys beyond the menu, identity and templates. [?]

---

??? info "About this page"

    > **Checked at 7.3.0 on 2026-12-24 (P65), diff only.** Sofia's own files changed lightly (+57/−42). She now also reads `GLOSSARY.md` and ADRs when slicing, to spot existing helpers and duplicate work, and flags an ADR that contradicts a requirement as a `Source conflict:`. She hands stories to `bmad-agent-dev` instead of `bmad-build`, and no longer runs `spec_lint.py`, which 7.3 removed. `tickets.py` (+336) adds a store lock so concurrent sessions take turns, atomic writes, and `-result.md` naming. **One `trace` change:** for a 7.3 result file it no longer checks that the build carried the story's `context:` paths; legacy plans still get that check. The id-coverage check is unchanged, so Experiment 27's id findings should still hold; not re-run. [V, P65 `tickets.py` diff `_trace_scope_entries`; I on Experiment 27]

    *Describes BMAD-METHOD **v7.2.1** (tag `v7.2.1`, worktree `labs\BMAD-METHOD-v7.2.1`). First written at 7.1.0 and brought to 7.2.1 on 2026-12-13. `board.md`, `replan.md` and `validate.md` didn't change between the two. Sources:*

    - *P44: CHANGELOG, `docs/reference/ticket-tree.md`.*
    - *P46: `bmad-agent-po/references/spec.md`, `slice.md`, `validate-checks.md`.*
    - *P47: `workflow.md`, `references/ticket.md`, `board.md`, `replan.md`, and `customize.toml` (menu and identity only), at 7.1.0.*
    - *P54: the files that changed by 7.2.1, read in full, plus the two new scripts.*

    *Tags: [V] traced to those files, [V-lab] seen in a lab (marked when the lab ran the preview, not the release), [I] inferred, [?] unchecked. Experiment 27 ran the 7.2.1 scripts; no agent session has run on 7.x. First v7 page, per Carl's 2026-12-01 decision to keep the v6 pages and add v7 pages beside them. Drafted 2026-12-01 with Carl present; reviewed by Carl 2026-12-26.*
