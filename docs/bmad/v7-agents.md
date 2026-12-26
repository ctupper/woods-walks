# v7: The Agents

The v7 counterpart of [agents.md](agents.md). The v6 page stays as it is; this page was read at 7.1.0 and checked against 7.2.1.

!!! tip "TL;DR"
    v7 has one guide and six specialists. The **BMad Agent** (`bmad`) answers "where do I start?" and looks after the installation. **Mary, John, Sofia, Sally, Winston and Amelia** each own one part of the work, and Sofia is new. You talk to them in plain English; the two-letter menu codes are gone. Four of them coach documents through one shared engine, Sofia runs the tickets, and Amelia runs the build skills. You can still skip the agents and call a skill directly. [V, P51] One change is easy to miss: v6's Amelia carried a "red, green, refactor" principle, and v7's doesn't. [V, P12, P51]

## The roster

| Agent | Skill ID | Call when you want to | Takes in | Leaves behind |
|---|---|---|---|---|
| **The BMad Agent** | `bmad` | Find the next step; set up, update or migrate BMAD; add or remove modules; switch the active initiative | A question or a management request | Advice from the installed modules' own help; a skill run for you; an updated setup |
| **Mary**, Business Analyst | `bmad-agent-analyst` | Brainstorm, research a market or codebase, pressure-test an idea, make a business case, maintain `AGENTS.md` | A hunch, messy notes, a strategic question, the repo | Cited research, briefs, PRFAQs, business cases, experiment plans, `AGENTS.md` |
| **John**, Product Manager | `bmad-agent-pm` | Shape what to build at any size, scope a prototype, write or review a PRD, plan a launch | An idea, a brief, an existing product document | PRDs (program, initiative, epic), pitches, prototype and launch plans |
| **Sofia**, Product Owner | `bmad-agent-po` | Turn inputs into ordered work, ask what's ready, replan, sync a tracker | Notes, a brief, a PRD, a transcript, designs | The ticket tree in `_bmad-output/`, stories with acceptance criteria |
| **Sally**, UX Designer | `bmad-agent-ux-designer` | Find a visual direction, design flows or a website, build a brand kit, audit a UI | Sites you like, screenshots, requirements, Figma or Stitch exports, a live app | `DESIGN.md`, `EXPERIENCE.md`, `BRAND.md`, HTML mockups |
| **Winston**, System Architect | `bmad-agent-architect` | Pick a stack, settle shared technical decisions, plan a migration, review security or repo readiness | Requirements, the live codebase, options to compare | Architecture documents, decision records, API contracts, migration plans |
| **Amelia**, Developer | `bmad-agent-dev` | Build, run ready stories unattended, review, walk through code, add tests, close out an epic | A plain-language change, an issue link, a ticket, a diff | Committed code and tests, build plans, review findings, retrospectives |

[V, P51 `docs/agents/*.md`, `docs/start/the-bmad-agent.md`, `docs/reference/skills-and-agents.md`]

**Optional modules add three more:** Nadia (Founder, startup advisor), Clio (Creative, creative director) and Smithy (Toolsmith, builds skills and modules). [V, P51 `docs/agents/agents.md`]

**You don't need all of them.** "A small, clear code change can go straight to Amelia." An obvious one-line edit needs no skill at all. [V, P51 `agents.md`, `amelia-dev.md`]

## Talking to an agent

- **Call it** with a slash command (`/bmad-agent-pm`) or by name ("Hey John, ..."). [V, P51]
- **A clear request runs straight away.** With no request, the agent describes its scope in two or three sentences and asks one starter question. It shows the full list only when asked. [V, P51 each coaching agent's `SKILL.md` step 8; Amelia's `workflow.md` Dispatch]
- **A persona lasts until you dismiss it, inside the skills it calls too.** [V, P51: the four coaching agents' step 3, Amelia's and Sofia's `workflow.md`]
- **Use a direct skill when you know which one you want.** Load an agent for coaching or to move across related tasks. [V, P51 `skills-and-agents.md`]

### Menus after the two-letter codes

The old codes (`BD`, `CR`, `PRD` and so on) are gone, and team overrides that replaced items by those codes no longer match. [V, P51 CHANGELOG v7.0.0] What's left:

| Agent | Menu codes shipped |
|---|---|
| Mary | `BRAINSTORM`, `RESEARCH`, `CONTEXT` |
| John, Sally, Winston | None (`menu = []`); their range comes from the document templates that name them |
| Sofia | `SPEC`, `TICKETS`, `REFINE`, `BOARD`, `VALIDATE`, `REPLAN`, `STORE` |
| Amelia | 7.2.1: `BUILD`, `UNATTENDED`, `REVIEW`, `WALKTHROUGH`, `TESTS`, `RETRO`. 7.3.0: `BUILD`, `ORCHESTRATE`, `REFACTOR`, `SIMPLIFY`, `DEBUG`, `TEST`, `REVIEW`, `WALKTHROUGH`, `RETRO`, `CUSTOMIZE` [V, P63] |

[V, P51 each `customize.toml`]

## Three kinds of agent

**Coaches: Mary, John, Sally, Winston.** Each passes its persona and the fitting templates to `bmad-facilitate`, which runs the session ([v7-facilitate.md](v7-facilitate.md)). An agent owns a template when the template's `agents:` line names it. [V, P51] The 35 Method templates split this way [V, P51 template frontmatter]:

- **Winston, 12:** `arch-enterprise`, `arch-spine`, `arch-epic`, `solution-design`, `api-design`, `migration-plan`, `tech-evaluation`, `production-readiness`, `agent-readiness`, `decision-record`, `postmortem`, `security-review`.
- **John, 7:** `prd-program`, `prd`, `prd-epic`, `prototype-plan`, `srs`, `launch`, `pitch`.
- **Sally, 7:** `ux-system`, `ux-epic`, `ux-quick`, `ux-audit`, `brand-identity`, `design-direction`, `website-design`.
- **Mary, 6:** `brief`, `prfaq`, `brd`, `business-case`, `opportunity`, `narrative`.
- **Shared, 3:** `charter` and `experiment` (Mary and John), `trigger-map` (Sally and Mary).

Lanes are soft for Mary, John and Winston: "a document another agent usually writes is yours when the user asks you for it." Sally's file doesn't say this. [V, P51 `SKILL.md` step 8]

**The organizer: Sofia.** She owns what each ticket requires, how work is split and ordered, and what counts as done. Open product or UX questions go to John or Sally in a fresh chat. [V, P51 `customize.toml`] Detail: [v7-sofia.md](v7-sofia.md).

!!! note "At 7.3.0 Amelia builds herself"
    The paragraphs below describe Amelia at 7.1.0 to 7.2.1, when she routed to `bmad-build` and `bmad-build-auto`. In 7.3 she does the work in her own skill: spec, build, verify, review, result file, plus debugging, refactoring, end-to-end tests and epic orchestration. See [v7-amelia.md](v7-amelia.md). Her persona is now one line ("Pragmatic senior engineer: smallest clean change that holds up under scrutiny"), and her `principles` list ships empty. [V, P63 `workflow.md`, `customize.toml`]

**The builder: Amelia (7.2.1).** She picks the development skill, hands it your words, reads what it left, and says what comes next. Her rules of thumb [V, P51 `workflow.md`, `references/`]:

- An obvious low-risk edit she makes herself. Anything else with one goal is one `bmad-build` run.
- Several independent goals go to Sofia first.
- A build or review "does worse work in a session that already holds another run", so she often hands you a line to run in a fresh chat. (Gone at 7.3.0, where she builds in her own session.) [V, P51; P61]
- `quick` review is one reviewer. `thorough` is four independent ones, costs several times more, and can take half an hour or longer.
- Stop reviewing when findings are mostly unlikely corner cases. Real findings on a third pass point at a weak ticket, a weak design or unclear rules, not at the change.

### When setup is broken, they behave differently

Amelia and Sofia are **rendered**: a script builds their instructions each time. If it's missing or out of date, they offer setup. On any other failure, including `uv` being unavailable, they report it and stop. The four coaches are plain skill files. If the customization script is missing they also offer setup, but on any other failure they carry on with the shipped defaults and say your overrides weren't applied. [V, P51 `SKILL.md` files]

## What changed in the personas

| | v6.12 | v7.1.0 |
|---|---|---|
| Named agents in the Method module | Five | Six (Sofia added) |
| Front door | `bmad-help`, a skill | `bmad`, an agent that also manages the install |
| Identity | Cites real practitioners (Porter, Minto, Cagan, Fowler, Norman, Beck and others) | Plain descriptions of how the agent works; none of those names appear |
| Amelia's title | Senior Software Engineer | "Builder" in her files, "Developer" in the docs |
| Amelia's principles | Passing tests, red-green-refactor, tasks in written order, clean comments | Least process that's safe, read the ticket first, trust the plan over chat, only the user says "done", clean comments |
| Retired by name | n/a | `bmad-agent-sm`, `-qa`, `-quick-flow-solo-dev`, `-tech-writer` |

[V on v7 cells, P51, the missing names by grep of the six agent folders; v6 cells from [agents.md](agents.md) (P12, P22) and the 6.12.0 `customize.toml` files. The 6.12.0 roster already lacked the four retired agents; v7 lists their names so setup can clean up leftover copies.]

### Test-first is no longer built in

In [Experiment 18](lab-log.md) (6.12.0), a build through Amelia wrote failing tests first, while the same build called directly didn't. The likely cause was her principle "Red, green, refactor — in that order". [V-lab; I on the cause]

At 7.1.0:

- That principle is gone, and so is "No task complete without passing tests". [V, P51 `customize.toml`]
- No development skill in the Method module tells the agent to write tests first. The phrase "test-first" appears only in Winston's `agent-readiness` material. [V, P51, grep of `skills/method`]
- Testing is still checked in other ways: a failing command in the plan's Verification section is unfinished work, and each row of an edge-case matrix needs a passing test. [V, P51 `step-03-implement.md`]

**Adding it back isn't as simple as editing Amelia.** Her file says `persistent_facts` "holds inside every skill Amelia invokes, so this is where a rule for all development work goes". [V, P51] But on the full route, `bmad-build` hands the work to a subagent "with no prior conversation context", with the plan as its "sole source of truth", and tells the caller not to add house-style rules to the dispatch. [V, P51 `customize.toml` `implementation_handoff`, `step-03-implement.md`] So a rule given only to Amelia probably reaches a oneshot build, which runs in her session, but reaches a full-route build only if it gets into the plan. [I]

**The documented route is to change the handoff itself.** For failing acceptance tests before code, the docs say to customize `bmad-build`'s implementation handoff with `bmad-customize`, using the TEA module's red mode. That applies to the full route only. [V, P52 `docs/build/test-completed-work.md`] For every build on any route, `AGENTS.md` looks like the safer home. [I] None of this has been run. [?]

## Party mode

`bmad-party-mode` still puts the installed agents in one conversation. v7 removes `auto` mode, leaving `session` (the default), `subagent` and `agent-team` (Claude Code only). [V, P51 CHANGELOG v7.0.0, `run-multi-agent-discussions.md`]

**The advice flipped.** The 6.12 docs warned that "one model voicing five personas tends to make them agree." The 7.1.0 page drops that line and says one model "produces the liveliest discussion", with subagents slower, about three times the tokens, and prone to prepared statements. It saves `subagent` for personas that each need their own research. [V, P36, P51] That matches [Experiment 22](lab-log.md), run on 6.12.1 before v7 shipped: `session` showed more disagreement, and `subagent` cost 2.8 times as much but found evidence in the code. [V-lab, one run per arm; I on the match]

## What this means

All [I], not lab-tested on 7.1.0:

- **Agents matter more than they did.** In v6 an agent was mostly a menu over skills you could call yourself. In v7 the PRD, UX and architecture skills are gone as separate commands, so the agent is the natural way in, though `bmad-facilitate` can still be called directly.
- **v7 traded persona color for working rules.** The practitioner names went and concrete instructions took their place. That fits the maintainers' own report that personality framing made no difference to a reviewer's results ([agents.md](agents.md), Open).
- **A team that relied on Amelia's test-first habit should check after upgrading.** The v7 changelog doesn't list the change; it mentions only opt-in test-first support through `implementation_handoff`. [V, P52 CHANGELOG v7.0.0]

## Not yet checked

- The module agents' own files (Nadia, Clio, Smithy). Docs summaries only. [?]
- Sally's and Winston's `SKILL.md` in full, and `bmad/SKILL.md` past its first 80 lines. [?]
- Whether Amelia still changes a build at 7.1.0. Rerunning Experiment 18's pair would answer it. [?]
- Whether a rule in Amelia's `persistent_facts` reaches a full-route build. [?]

---

??? info "About this page"

    > **Updated for 7.3.0 on 2026-12-24 (P63).** Amelia's menu row, a 7.3 box at "The builder", and a note on the one quote gone from the tree. The rest describes 7.1.0 to 7.2.1 and is kept as written. Not re-checked at 7.3.0: chat icons and Advanced Elicitation (`AE`, CHANGELOG), and the other agents' files. On Experiment 18's question, 7.3 has no test-first principle either, but her build writes a failing test before fixing a bug or a subtle defect. [V, P63 `build.md`, `verify-review.md`]

    *Describes BMAD-METHOD **v7.1.0** (tag `v7.1.0`, worktree `labs\BMAD-METHOD-v7.1.0`). Source P51 in `../sources.md`, which says what was read in full and what was only searched or compared. v6 comparisons come from P12, P22 and P36. **Checked against 7.2.1** (re-pinned 2026-12-12): the top-level settings in the agents' `customize.toml` files are the same except for three new template settings in Sofia's, template ownership is the same, the direct quotes checked still match, and no test-first instruction was added. Agents now offer a missing skill through whichever install route you used. Tags: [V] traced to those files, [V-lab] seen in a lab run on 6.12.x, [I] inferred, [?] unchecked. No agent session or build has been run on 7.1.0. Fifth v7 page (Carl's 2026-12-01 decision: v6 pages kept, v7 pages beside them). Drafted unattended 2026-12-12; the test-first section was corrected later that day, when a second read found the docs' opt-in route (P52). Reviewed by Carl 2026-12-26.*
