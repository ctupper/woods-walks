# BMAD in One Page

!!! note "This page is for v6 (6.12.x)"
    For v7 (7.2.1), see [v7-overview.md](v7-overview.md).

!!! tip "TL;DR"
    BMAD adds named commands ("skills") to an AI coding tool. A few turn a written-down intent into a one-page spec, then implement and independently review the change against it. Small work can skip straight to building; bigger work starts with planning skills instead. It halts and asks rather than guessing when your intent is unclear, and it doesn't sync with your tracker or decide what you want. The rest of this page is the detail, with a citation for every claim.

## What it is

BMAD is a set of named commands ("skills") you add to an AI coding tool such as Claude Code. Some help you think (explore an idea, research a decision, write down what you settled on). Others help you build (turn a described change into reviewed, tested code). You can use either group alone. [V, [agents.md](agents.md)]

Its central bet: the AI writes better code when the human intent is written down first, briefly and precisely, and when the AI's work is checked by reviewers who don't share the author's assumptions. [I, from [flow.md](flow.md), [build-step-by-step.md](build-step-by-step.md)]

## The loop

The released docs' delivery diagram shows one loop of four steps: **Clarify, Plan, Build and verify, Learn and adjust.** Bigger work enters earlier (the sizing table in [flow.md](flow.md) supports this), rather than using a different method. [V for the diagram labels, I for the rest; see [flow.md](flow.md)]

| Your starting point | Enter at |
|---|---|
| A vague notion | Clarify |
| A big, clear idea | Plan |
| A small change | Build and verify |

## The shortest path

For a change that fits in one session, you can skip planning documents entirely: write down the intent, let `bmad-spec` turn it into a one-page contract, and let `bmad-build` implement and review it. In a lab run, a small command-line tool went from idea to passing tests this way. [V, [flow.md](flow.md); V-lab, [lab-log.md](lab-log.md)] The official Getting Started tutorial goes shorter still: one request straight to `bmad-build` (the Mars Rover kata), which asks what it needs, shows a plan for approval, then writes and checks the code. No spec step. [V, P38 `docs/start/build-your-first-change.md`] That matches Experiment 4, where `bmad-build` took a small change in an existing repo with no spec and no questions. [V-lab]

??? question "Isn't BMAD too heavy?"
    It's the most common complaint, and BMAD's author says it comes from older versions: the "brief, then PRD, then architecture, then UX, then every story written up front" sequence is how v4 and early v6 were taught. [secondary, [practitioner-views.md](practitioner-views.md) S3e] What this project found:

    - **One skill is enough for small work.** `bmad-build` takes a plain request, asks what it needs, and reviews and tests its own work before calling it done. [V, P38; V-lab, Experiment 4]
    - **You can start from a conversation.** `bmad-spec` condenses any input into a one-page spec, so a meeting transcript or a rough prototype can feed it directly, and `bmad-build` builds from the result. [V, [spec-skill.md](spec-skill.md)] (The author suggests exactly this route; it hasn't been run with a real transcript in the lab.)
    - **The planning skills are optional.** `bmad-prd` and `bmad-architecture` are for when several people must agree. [V, [prd-skill.md](prd-skill.md), [architecture-skill.md](architecture-skill.md)]
    - **One caveat on v7.** The author says v7's `bmad` agent will suggest other people's skills and steer trivial work away from the method. In the v7 draft read here, it recommends "only installed skills", taken from each module's own help, so an outside skill shows up only once it's installed as a module with help. Steering small work away wasn't found in that draft, but the 7.2.1 release has it: its route table sends an obvious low-risk edit to no BMAD skill at all ([v7-flow.md](v7-flow.md)). [V, P34 `skills/bmad/references/help.md`; V, P56 `how-bmad-works.md`]

    Whether the planning pays for itself in tokens, as the author argues, hasn't been measured here. [?]

## What the parts do

- **Five agents** (named personas that route you to skills): Mary the analyst (research, briefs), John the product manager (requirements, epics), Winston the architect, Sally the UX designer, Amelia the developer (build, review). An agent is mostly a personality plus a menu; the real work lives in the skills. [V, [agents.md](agents.md)]
- **`bmad-spec`** condenses any input into `SPEC.md`: why, capabilities each with a testable success condition, constraints, non-goals, success signal. It keeps a running log and re-derives the spec from it, so the spec is never hand-edited. [V, [spec-skill.md](spec-skill.md)]
- **`bmad-prd`** and **`bmad-architecture`** are the heavier planning tools, for when several people must agree. The PRD is a requirements document; the architecture "spine" records only the decisions that would make separately built parts clash. [V, [prd-skill.md](prd-skill.md), [architecture-skill.md](architecture-skill.md)]
- **`bmad-build`** takes a described change, plans it, (for bigger changes) has a subagent implement it, has independent reviewers check it (one reviewer for a small change, three for a larger one), and fixes what they find. Human-owned intent is locked in the spec once approved. [V, [build-step-by-step.md](build-step-by-step.md)]
- **Retrospective and course-correction skills** close an epic or handle a change too big for one story. [V, [flow.md](flow.md)]

## What it does not do

- It does not sync with Jira or Linear. The tracker stays yours; BMAD only updates its own status file. [V, [flow.md](flow.md)]
- It does not decide what you want. The spec skill "does not help you figure out what you want"; the thinking tools do. [V, [flow.md](flow.md)]
- It halts and asks when intent is unclear rather than guessing. In a lab run it stopped with three open questions even though the input was labeled complete. [V-lab, [lab-log.md](lab-log.md)]

## Practical facts from the lab

Six things observed running BMAD for real, each collapsed by default — expand the ones you care about.

??? note "Install requirements"
    Install works on Windows with Node, git, and `uv` (a Python tool the installer requires). [V-lab, [lab-log.md](lab-log.md)] Correction from the install docs (P38, read 2026-10-18 at 6.12.1): the installer only *warns* when `uv` is missing and finishes anyway; `bmad-build` and `bmad-build-auto` are what fail without it. Node 20.12+ is required; git only for external or custom modules. [V, P38] The official tutorial asks for a macOS or Linux shell, but every lab run here was on Windows. [V, P38; V-lab]

??? note "How long a build actually takes"
    A larger build with three independent reviewers took about 32 minutes; a small change in an existing codebase, with one reviewer, took about 6.5. [V-lab, [lab-log.md](lab-log.md)]

??? note "Review catches real flaws, but stops for human decisions"
    In a code-review test, both review modes caught all six planted flaws in a small flawed commit, but the review workflow stopped three times for human decisions until they were answered in advance. [V-lab, [lab-log.md](lab-log.md)]

??? note "A requirement change, routed the right way"
    A requirement change went through the whole loop (spec, stories, change proposal, spec update, stories re-run) with a person answering each question. Routing the change through `bmad-spec`, not by hand-editing `SPEC.md`, kept it in the spec's log; hand-edits were lost when the spec was regenerated. [V-lab, [lab-log.md](lab-log.md)]

??? note "A four-story epic, built end to end"
    That epic was then built end to end: four stories, each gated by real checkpoints (dirty tree, approval, token count), each reviewed independently, 61 tests passing at the end. Review caught one real bug (an id gets reissued after its note is deleted) and correctly left it deferred rather than smuggling a fix into an unrelated story. A different finding was raised and rejected three separate times across three stories — and BMAD flagged that pattern to the human itself, unprompted, as the likely place its own reasoning was wrong. [V-lab, [lab-log.md](lab-log.md)]

??? note "Your own rules still apply"
    A personal "confirm before committing" rule overrode BMAD's default commit step, on every single story, not just once. [V-lab, [lab-log.md](lab-log.md)]

## Where to go next

- [Flow](flow.md): the loop, the flow diagram, and the artifact each step leaves
- [Agents](agents.md): the five agents, their inputs and outputs, and the skills
- [Building](build-step-by-step.md): how `bmad-build` runs, step by step
- Skills: [spec](spec-skill.md), [PRD](prd-skill.md), [architecture](architecture-skill.md), [UX](ux-skill.md), [ideation](ideation-skills.md)
- [Glossary](glossary.md)
- [Lab log](lab-log.md): what actually happened in each experiment
- [Systemic findings](systemic-findings.md): patterns that only show up across several experiments at once
- [Updating BMAD](updating-bmad.md): what survives an update, where customizations belong, and how to check what's installed
- [Practitioner views](practitioner-views.md): outside write-ups about BMAD, checked claim by claim against the release and the lab
- [v7 in one page](v7-overview.md): the same overview for BMAD v7 (7.2.1)
- [v7 preview](v7-preview.md): what the unreleased v7 draft on BMAD's main branch changes (install, initiatives, the ticket tree, migration, review defaults); read only, not run

## Known gaps

**Not yet covered or run:**

- Customization for teams beyond what an update keeps (see [updating-bmad.md](updating-bmad.md)).
- The UX and sprint-planning skills in a lab run (read, not run).

**Lab experiments run so far** (see [lab-log.md](lab-log.md), Experiments 1 to 18): [I]

- Install.
- One small idea through the loop.
- Code review on a flawed commit and on a whole epic.
- A change in an existing codebase.
- The ideation skills, including a persona comparison.
- A spec-backed epic taken through a requirement change and built out story by story.
- A retrospective on that epic that found a defect no single story's review could have (Experiment 5i).
- Add-on modules (test architect, builder).
- A second epic changing the first's code.
- Architecture on a legacy-shaped app.
- PRD Update, Create and Validate.
- What survives an update, including a real 6.12.0 → 6.12.1 update.
- The walkthrough run through an agent persona.
- The same build run directly and through the Developer persona.

---

??? info "About this page"

    > **v7: see [v7-overview.md](v7-overview.md)** (written 2026-12-22 at 7.2.1). This overview describes 6.12.x and stays as written. The v6.12 line is still maintained on the `V6.12` branch (`npx bmad-method@6 install`) (CHANGELOG v7.0.0).

    *Known gaps list refreshed 2026-10-09 (it had gone stale since 2026-09-24); turned into lists 2026-11-11.*

    *For someone who has never seen BMAD. Describes BMAD-METHOD v6.12.0. Tags: [V] traced to the project's own docs or skill files (detail and source IDs on the linked pages), [V-lab] seen in a lab run, [I] inferred. Drafted unattended 2026-09-19 and read by the project owner on 2026-09-20, who found it good. The owner had followed the research closely, so a read by someone who has never seen BMAD would still be stronger evidence. Install note corrected and shortest-path line added unattended 2026-10-18 from the Getting Started docs (P38, 6.12.1), not yet reviewed. "Isn't BMAD too heavy?" box added 2026-11-14 on request, from S3e (secondary) checked against the docs, the lab and the v7 draft (P34); reviewed by Carl 2026-12-26.*
