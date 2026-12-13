# v7: Sofia and the Ticket Tree

The v7 replacement for [spec-skill.md](spec-skill.md), sprint planning, epics-and-stories, and correct-course. The v6 pages stay as they are; this page describes 7.1.0.

!!! tip "TL;DR"
    In v7, Sofia (`bmad-agent-po`, the Product Owner) owns planning and tracking. She turns any input into a **ticket**: a markdown file that acts as the spec at its level (program, initiative, epic, story). She splits it into the level below in a `tickets.toml`, writes each story as a Given/When/Then verification contract, and keeps status in one place. She doesn't write code, doesn't run the PM, UX or architect agents in her own chat, and never makes product or UX calls. Under the hood, the v6 `bmad-spec` model survives: an append-only `.memlog.md` per container, with Requirements re-derived from it. [V, P44, P46, P47]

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

Sofia reads the input plus any linked `sources:` and `companions:` in one pass, then writes a ticket with Outcome, `R<n>` Requirements, Constraints, `Done when`, Boundaries, typed References, and `Assumption:` / `Open question:` lines. [V, P46 `spec.md`] **[?] re-check at 7.2.1:** separate initiative, epic and story templates replace the single one. Requirements use a fixed `WHEN ... shall` form (EARS) and keep the PRD's own ids (`CAP-N`, `E0X-REQ-xx`, `INV-N`, `OKR-N`) instead of new `R<n>` numbers. "Constraints" became "Invariants". Old trees still work.

- **The memlog is the authority, as in v6.** `.memlog.md` is append-only. Each run re-derives the Requirements, Constraints, Assumption and Open question lines from it, and a change goes into the memlog, "never into them by hand". Title, outcome, boundaries and `Decision:` / `Parked:` / `Source conflict:` notes are left alone. [V, P46 `spec.md` Memory and derivation] Compare [spec-skill.md](spec-skill.md), "The memlog: the real source of truth". [I]
- **A PRD map is adopted verbatim.** If John's PRD has an Epic Map (`E01`..) or a story slice map, Sofia uses its names, boundaries and scope as given and flags only "real code, invariant, or scope conflicts". [V, P46 `slice.md`]
- **Sparse input gets one question first:** *"What proves this worked and how will we measure it?"* [V, P46 `spec.md` The Operation]
- **Contradictions are never settled silently.** Both positions go to the user, to fix or to ignore with a `Decision:` line. [V, P46 `spec.md` Contradiction arbiter]
- **The eight-line Spec Law** includes: "Every load-bearing source claim lands in the ticket or a companion", and every sentence must carry load-bearing content. [V, P46 `spec.md`]

## How work is split (TICKETS)

- **Initiative into epics:** with a PRD Epic Map, the split is settled. Without one, "1 capability = 1 epic", and rollout or pilot phases are never cut as epics. Decisions several epics share get one home: an architecture spine section, or a `hitl` story in the opening epic that the others wait on. [V, P46 `slice.md`, `validate-checks.md` Tree]
- **Epics start thin** (`refined: false`, no Requirements) and get refined before their stories are planned. Refining passes a "PRD judgment gate": at real stakes, open product questions send the user to John in a fresh chat. [V, P46 `slice.md` Refining an epic]
- **Epic into stories:** "cohesive end-to-end journeys", typically 1 to 3 per epic, never horizontal layers ("a migration, endpoint, screen, validation, or isolated config"). There are no standalone setup or go-live stories. "Stories touching the same code form one ordered lane." [V, P46 `slice.md`]
- **Every story is detailed at epic inception by default** into a **Refined Story**: Given/When/Then functional and measurement criteria citing the epic's `R<m>`. Sofia opens every referenced file to check that paths and anchors resolve, and the user approves each story. Leaving stories thin until pickup is opt-in. [V, P46 `slice.md`; P47 `ticket.md`] **[?] re-check at 7.2.1:** new stories use `WHEN ... shall` requirements plus a verification table. Given/When/Then stories still work.

## Writing one ticket (REFINE)

The rules from P47 `ticket.md`:

- **Each fact lives in one place.** A Refined Story is "a verification contract … rather than a second spec". Parent prose stays in the epic, and code paths and build tasks go in Amelia's plan. [V]
- **No source-code paths or snippets** unless the snippet is the decision. [V]
- **Every ticket gets a risk level** (`low` / `medium` / `high`) with a one-line reason; the user decides. A high-risk ticket names one extra check. [V]
- **Estimates are recorded only when the user gives one.** Sofia never proposes one. [V]
- **A bug carries reproduction steps and a cause hypothesis, "never a fix".** Sofia runs the steps when that's cheap, and if the behavior already holds, she creates nothing. [V] (Lab Experiment 20 saw this on the preview: she ran the reproduction first and found a second failing case. [V-lab, preview build])
- **`hitl: true` only when a person does part of the work.** [V]

## Status: who moves what

Builds write `draft` through `built`, and `bmad-build-auto` can write `blocked`. Sofia sets `done`, `dropped` or an assignee "only when the user says so". In the repo store that's `tickets.py mark`, which writes only the plan file. An orchestrator may also set `done`. [V, P47 `board.md` Status] A story at `built` already satisfies a later story's `after`. [V, P44 `ticket-tree.md`] See [v7-preview.md](v7-preview.md) for what that may mean for cross-story defects. [I]

Trackers (GitHub Issues, Jira, Linear, Notion, Trello, Shortcut) are remotes that Sofia pushes to and reads back from. "Nothing syncs automatically", and the markdown files stay the working copy. On the repo store, approving a change is the same as committing it, and Sofia never pushes. [V, P44; P47 `board.md`, `workflow.md` Conventions]

## Mid-flight changes (REPLAN)

This replaces `bmad-correct-course`. **"No proposal file."** Sofia maps the blast radius (the ticket, memlog, breakdown, children and all companions; parent and sibling epics when it can ripple). She names any build to pause ("never edit its plan") and any `done` code needing a follow-up story. If product, UX or architecture changed, she hands off to John, Sally or Winston in fresh chats and stops until they're done. Then she re-derives requirements with ids kept, re-slices unstarted work, drops obsolete entries, and records a dated `Decision:`. [V, P47 `replan.md`] The v6 skill's Approve/Edit/Skip per proposal and its Minor/Moderate/Major classification ([flow.md](flow.md)) have no named counterpart. [I]

## Compared with v6

| v6.12 | v7.1.0 (Sofia) |
|---|---|
| `bmad-spec` → `SPEC.md` in `specs/spec-<slug>/` | SPEC → `<type>-<slug>.md` container ticket, at any level |
| `stories.yaml` / `epics.md` + `sprint-status.yaml` | `tickets.toml` per container; status in plan files |
| Stories carried as spec sections or story files | Refined Story per story, Given/When/Then (changed in 7.2), written at epic inception |
| Readiness gate (PASS / CONCERNS / FAIL) | Ticket, Set, Tree and Dependencies checks (`validate-checks.md`); no named readiness verdict |
| `bmad-correct-course` with a change proposal | REPLAN, no proposal file, specialists in fresh chats |
| Memlog → `SPEC.md` | Memlog → container Requirements (same model) |
| Epic context compiled at build time | Ticket + companions read at build time ([v7-build.md](v7-build.md), "The context") |

[V on each v7 cell, P44 to P47; I on the readiness and correct-course mapping]

## What this means for the lab findings

All [I], untested on 7.1.0:

- **Freezing across epics (Experiment 9b):** v7 adds two planning-time mechanisms, one home for each shared decision and the `tickets.py status` order flags. Neither touches code-level freezing at build time.
- **Cross-story defects (B1):** the shared-code-lane rule should give overlapping stories an `after` chain. B1-type overlap, invisible until the code exists, slips past planning, and `built` unblocking the next story narrows the time to catch it.
- **Decisions dropped by distillation (Experiments 23 and 24):** the risk moved to whether Sofia keeps Spec Law 7 and links the right companion, not whether a compiler cuts a decision. This is what the planned v7 lab test checks (`STATE.md`).

## Not yet checked

- Anything run on 7.1.0 itself. Experiments 19 and 20 used the October preview (`bmad-ticket`), whose layout 7.1.0 rejects. [?]
- The `validate.md` agent assignment, `store-setup.md`, the tracker configs, `memlog.py`, and `tickets.py` itself. [?]
- How headless or autonomous runs behave beyond the two lines in `workflow.md` (no stopping to ask; open questions recorded, never answered). [?]
- Customization keys beyond the menu: `customize.toml` is 137 lines and only the menu and identity were read. [?]

---

??? info "About this page"

    > **[?] re-check at 7.2.1 (re-pinned 2026-12-12).** **The page most affected.** 7.2.0 changed how Sofia writes tickets: new templates, the `WHEN ... shall` format, ids kept from the PRD, an advisory wording check (`spec_lint.py`), and a coverage check (`tickets.py trace`). `slice.md`, `spec.md`, `ticket.md` and `validate-checks.md` all changed. The direct quotes checked on this page still appear at 7.2.1. Affected claims are marked, not rewritten.

    *Describes BMAD-METHOD **v7.1.0** (tag `v7.1.0`, worktree `labs\BMAD-METHOD-v7.1.0`). Sources:*

    - *P44: CHANGELOG, `docs/reference/ticket-tree.md`.*
    - *P46: `bmad-agent-po/references/spec.md`, `slice.md`, `validate-checks.md`.*
    - *P47: `workflow.md`, `references/ticket.md`, `board.md`, `replan.md`, and `customize.toml` (menu and identity only).*

    *Tags: [V] traced to those files, [V-lab] seen in a lab (marked when the lab ran the preview, not the release), [I] inferred, [?] unchecked. No lab has run 7.1.0 yet. First v7 page, per Carl's 2026-12-01 decision to keep the v6 pages and add v7 pages beside them. Drafted 2026-12-01 with Carl present; not yet reviewed.*
