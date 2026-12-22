# The Ideation Skills: `bmad-brainstorming` and `bmad-forge-idea`

!!! note "This page is for v6 (6.12.x)"
    Both skills are still in v7.2.1, under `skills/core-tools/`, but this wiki has no v7 page for them yet. See [v7-overview.md](v7-overview.md) and [v7-flow.md](v7-flow.md).

!!! tip "TL;DR"
    Two core Clarify-stage skills that need no PRD, spec, or agent, and end in a record of thinking rather than code. `bmad-brainstorming` diverges — aim past 100 ideas, resist concluding. `bmad-forge-idea` converges, adversarially, one question at a time, and can say a half-formed idea is dead. Neither picks for the human: brainstorming won't choose ideas in its dialogue stances, forge won't steer toward "let's build it." Headless mode is real but narrow — a present human message means interactive, no flag or prepend overrides that, confirmed in the lab.

Both are **core** skills: they need no PRD, spec, or agent, and they end in a record of thinking rather than code. [V, P2, P25] They are the Clarify-stage tools for "a clear idea, or confidence the idea is good" ([flow.md](flow.md)). [V, P3]

## Side by side

| | `bmad-brainstorming` | `bmad-forge-idea` |
|---|---|---|
| Job | Generate far more and better ideas on a topic | Pressure-test one half-formed idea until it can be acted on or dropped |
| Direction | Divergent. "Aim past 100 ideas; resist concluding." | Convergent, adversarial. One question at a time |
| Who supplies ideas | Depends on the stance (below) | The user; the skill supplies objections |
| Ends in | `brainstorm.html`, optional `brainstorm-intent.md` | `forge-report.html` always; `forged-idea.md` only if the idea hardens |
| Memory | `.memlog.md` | `.memlog.md` |

All [V, P25].

## `bmad-brainstorming`

- **Three stances, chosen by the user and held for the whole run:** *Facilitator* (the skill never supplies ideas; "a forcing function for theirs"), *Creative Partner* (it facilitates and also trades ideas; each memlog line is tagged `by user` or `by coach`), *Ideate for me* (the skill runs the whole session itself and shows the result). Outside headless mode, it generates ideas itself only in the third stance. [V, P25]
- **Framing rules it must hold:** aim past 100 ideas, shift the creative domain every 5 to 10 turns, one prompt per message while in dialogue, and no multiple-choice menus for *what* to ideate. The only choices offered are process choices (stance, technique batch). [V, P25]
- **Technique library:** `assets/brain-methods.csv` has 108 techniques with columns for category, name, description, provenance, `good_for`, and `audience`. Categories include structured (15), deep (13), creative (10), speculative future, introspective delight, collaborative, wild, theatrical, cultural, constraint, quantum, and biomimetic. The skill loads only what it needs through `brain.py list --category`, never the whole library ("never pull the library whole into context"), except in headless mode. [V, P25]
- **A composer web page** (`assets/brain-selector.html`) sets the stance and technique batch in one step; the user copies a prompt and pastes it back. The skill cannot see the browser and is told never to claim the page opened. If the user prefers, this is done in chat, with 3 to 4 techniques as "the sweet spot". A paste can delegate back to the skill (`invent N`, `you choose N`). [V, P25]
- **Flow:** run each technique until it stops producing, announce the next lens, offer three paths when a batch is spent (another batch, **converge** to narrow and decide, or wrap up). Convergence is "a distinct phase: never fold it into a generating batch." [V, P25]
- **Resume:** activation globs for unfinished memlogs (`status` not `complete`) and offers to resume or start fresh. [V, P25]

### Headless brainstorming

- There is a headless mode, loaded from `references/headless.md` only when headless. Headless is defined by **absence of a human**: a `headless: true` flag, another skill or non-interactive runner (no TTY, no user message stream), or a prepend step that declares it. "If a human is sending messages in this session, you are interactive — no payload shape or phrasing overrides that." [V, P25]
- In headless the skill inverts: it becomes the brainstormer, using the whole catalog, logging every idea, synthesizing, and writing `brainstorm.html` and/or `brainstorm-intent.md` with no questions and no greeting. Assumptions go in `assumptions[]` of its JSON return. Required input: `topic`; optional: `goal`, `techniques`, `context`, `doc_workspace`, `artifacts`. Missing topic halts `blocked`. [V, P25]
- **Answered by Experiment 6:** a plain `claude -p` run does **not** count as headless; the skill stayed interactive and halted for a stance and technique choice. **Experiment 7 then showed the flag and the prepend step do not help either:** with `claude -p`, a payload flag was overruled by the skill's own human-presence rule (the model then chose the "Ideate for me" stance itself and ran to completion, 25 min, 108 ideas, both artifacts), and a prepend declaration was rejected on the same rule (halted). So headless here needs a caller with no user message stream, which `claude -p` is not. [V-lab, [lab-log.md](lab-log.md)]

### Through a persona: CIS's Carson (Experiment 14)

The Creative Intelligence Suite (CIS) add-on module has no brainstorming skill of its own. Its brainstorming entry, and the only menu item of its brainstorming coach "Carson", both run this same `bmad-brainstorming`. [V-lab, installed CIS v0.3.2] The same topic run directly and through Carson (Ideate for me, same context) gave the same checkpoints and artifact types, near-identical counts (102 vs 105 ideas, 121 vs 120 memlog entries), and overlapping techniques. Carson added his icon and a warmer voice. The visible difference was the close: the direct run left a 9-item shortlist unchosen; the Carson run returned a costed 7-item recommendation with a timing warning. Repeated twice more per arm (Experiment 14b, six runs in all): ideas (97 to 105), techniques (5 to 9) and times (5 to 9 minutes) showed no pattern by arm, and no run, persona or not, made the final choice for the human. All three Carson runs returned a fully costed shortlist where the direct runs were mixed (one full, one partial, one none), so the persona may nudge the close toward a costed recommendation, but three runs per arm is a lean, not a result. [V-lab, [lab-log.md](lab-log.md) Experiments 14 and 14b; I on the cause] Every run took 5 to 9 minutes, against 25 for Experiment 7's autonomous run on a different topic.

## `bmad-forge-idea`

- **Goal is better thinking, not an artifact.** "Do not steer the conversation toward 'shall we build it?'" Three valid exits: **Hardened** (writes an extremely short `forged-idea.md`: decisions, rejected options, and reasons only; "if it reads like a document, it is too long"), **Killed** (the idea does not hold up; recorded plainly, cause of death noted), **Clearer** (better understood, no handoff file). [V, P25]
- **Opening:** it asks what the idea is, what the session is for (clarify, test, improve), and whether it is new or a change to an existing project. It then tells the user they can say "attack this", "defend this", or "switch roles", or name a persona at any time. In attack mode the skill never agrees with the idea. [V, P25]
- **One question at a time, in dependency order,** with its own best answer or hypothesis offered where that helps. It hunts for fuzzy terms and forces a precise choice (do not let "user", "buyer", and "payer" collapse). For an idea about an existing project, "the project's files are the source of truth": it finds the material itself and checks the user's claim, and if the material contradicts the claim it stops and resolves that first. [V, P25]
- **No praise:** "Praise is noise. Continued engagement and ego-stroking are not objectives." Agreement is allowed only when it helps the user think. [V, P25]
- **Two voices per turn:** one from the available persona pool (installed BMad agents, user-defined personas, saved parties, resolved by `resolve_personas.py`, or a persona that was already active when the forge started) and one freshly generated outside voice (a competitor, buyer, finance reviewer, critic). Voiced by the skill itself by default; separate agents only when a branch needs independent reasoning. It must not "turn into a panel debate". [V, P25]
- **Memlog entry types:** decision, assumption, crack, kill, direction, lock, note. A **lock** is an idea the user hardens ("settled, not to be reopened"), and `forged-idea.md` is distilled from locks. [V, P25]
- **The report:** `forge-report.html` is always rendered, self-contained, with an inline-SVG wax seal or stamp: `HARDENED`, an `Idea Death Certificate` stamped `KILLED` with the cause, or `CLARIFIED`, and credits the personas by name, icon, and voice. [V, P25]
- **No headless mode is described.** The skill is written as a live questioning conversation. Observed (Experiment 6): an unattended run stopped at the intent questions and wrote nothing. [V for absence in the file read; V-lab for the behavior]
- If planning or dev skills are installed, the forged file is offered as input to `bmad-spec`, `bmad-prd`, `bmad-prfaq`, or `bmad-build`; a missing skill "is never an error". [V, P25]

## Shared pattern

Both use the append-only memlog and `memlog.py` (`init`, `append --type`, `set --key status --value complete`) as canonical memory and derive their artifacts from it, the same mechanism as [spec-skill.md](spec-skill.md), [prd-skill.md](prd-skill.md), [architecture-skill.md](architecture-skill.md), and [ux-skill.md](ux-skill.md). [V, P25] Both also greet by name and use the configured language, which the later unreleased clone dropped from activation (see [build-step-by-step.md](build-step-by-step.md), last section). [V, P25]

## Inference

- The skills split the work of Clarify the way a human process might: brainstorming widens, forge narrows, and brainstorming even has its own convergence phase, but forge is the tool that can say "kill". [I]
- Both are built so that the human's judgment, not the skill's, decides: brainstorming forbids picking ideas for the user in the two dialogue stances; forge forbids praise and forbids steering to "build it". [I]

## Not yet checked

`references/mode-facilitator.md`, `mode-partner.md`, `converge.md`, `finalize.md`, `resume.md`, `in-chat-techniques.md`, `brain.py`, `resolve_personas.py`, both `customize.toml` files, and how `bmad-party-mode` differs from forge's persona pool. [?]

---

??? info "About this page"

    > **What changed in v7** (from the 7.0.0 CHANGELOG; no v7 page covers these skills yet, so this summary hasn't been re-checked at 7.2.1, though both skills are still in `skills/core-tools/` there). This page describes 6.12.x. `bmad-forge-idea` and `bmad-brainstorming` survive in v7 but moved to `skills/core-tools/` and both changed (5 and 15 files). Brainstorming's log is now a skill-local `ideas.md`, not `.memlog.md`, and forge-idea keeps state in its working document. CIS is replaced by the Creative module (Clio, `bmad-creative-agent-director`) (CHANGELOG v7.0.0). Claims below are not rewritten; [V-lab] results stand as observations of 6.12.0.

    *Describes BMAD-METHOD v6.12.0, read from the release tag (source P25, see `../sources.md`): `src/core-skills/bmad-forge-idea/SKILL.md`, `src/core-skills/bmad-brainstorming/SKILL.md`, `references/headless.md`, the first lines of `references/mode-autonomous.md`, and the first rows and category counts of `assets/brain-methods.csv`. Tags: [V, P25] traced to those files, [I] inferred, [?] unclear. Run unattended in Experiment 6 (both halted on human input, as the files predict) and Experiment 7 (headless flag and prepend tests for brainstorming). Written unattended 2026-09-19; reviewed by Carl 2026-09-24.*
