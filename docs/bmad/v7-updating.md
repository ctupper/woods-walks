# v7: Installing, Updating and Customizing

The v7 counterpart of [updating-bmad.md](updating-bmad.md). The v6 page stays as it is; this page was read at 7.1.0 and updated for 7.2.1.

!!! tip "TL;DR"
    v7 splits the job in two: one command puts the **skills** in your coding tool, then `/bmad setup` builds the project's **`_bmad/` folder**. Run setup again after every update. The old rule still holds: put customizations in `_bmad/custom/` and never edit installed files. Going from v6 to v7 is different from a normal update. Overrides for skills that v7 removed (PRD, UX, architecture, spec and others) have nowhere to go, and an old review setting will stop `bmad-build` until you remove it. Back up first, and list your override files before you start. [V, P52; the override claims also checked by running BMAD's scripts, [Experiment 26](lab-log.md#experiment-26-what-v7-does-with-old-and-broken-overrides)]

## Install

1. **Get the skills.** `npx bmad-method` (recommended) picks modules and coding tools in one step. `npx skills add` and plugin marketplaces also work. You need `uv`, Git and Node 22+; the marketplace route doesn't need Node. [V, P52 `install-bmad.md`]
2. **Set up the project.** Ask for `/bmad setup` in your coding tool. It writes `_bmad/`, asks each module's questions in one summary, and waits for your answer. [V, P52 `install-bmad.md`, `references/setup.md`]

`_bmad/` belongs to one project, so run setup in each project that uses BMAD. 7.0.0 briefly listed a machine-wide `~/.bmad/` folder, and 7.1.0 removed it. [V, P52 CHANGELOG]

**Expect security warnings.** The Skills CLI shows ratings from three scanners, and some BMAD skills come up as medium or high risk. The docs give the reasons: skills run Python scripts, customization files can add steps that a skill runs, and some skills read text written by other people. "Add only customizations you trust." [V, P52 `install-bmad.md`]

## Update

| Route | What to do |
|---|---|
| From chat | `/bmad setup`. It checks versions, runs the update, then refreshes `_bmad/` |
| From a terminal | `npx bmad-method update` or `npx skills update`, **then** `/bmad setup` |
| Plugin install | Update in your tool's plugin manager, **then** `/bmad setup` |
| Pinned to a tag | The update command stays on the tag. `/bmad status` reports `pinned` and prints the command to move |
| Staying on v6 | `npx bmad-method@6 install` |

[V, P52 `install-bmad.md`]

**`/bmad status` replaces reading the manifest.** It writes nothing, and reports each module's version plus anything stale, duplicated, retired or missing. [V, P52 `references/setup.md`] The BMad Agent also checks for updates when you talk to it, at most once a day. If you decline a version, it stays quiet until a newer one ships. [V, P52 `add-modules.md`]

**Setup also:**

- asks any new configuration questions;
- moves your override file when a skill was renamed, unless a file with the new name already exists, in which case you merge them;
- offers to delete retired skills, and checks whether a migration applies. It always asks before deleting or migrating. [V, P52 `install-bmad.md`, `references/setup.md`]

**A failed setup is less protected from 7.2.1.** At 7.1.0, setup built a whole new `_bmad/` and swapped it in, so a failed run left the old one alone. 7.2.1 changes only its own files, in place, so it can't overwrite what other open sessions are writing there. Each script folder is still swapped in one step, scripts go before settings, and a retry with the same answers is meant to work. But a run that stops partway can leave some folders new and others old. If that happens, run setup again. [V, P53 CHANGELOG v7.2.1, `setup.py`; I on the mixed state and the advice] On 6.12.0, a failed update did leave a half-changed install ([updating-bmad.md](updating-bmad.md), Experiment 13). No failure was tested on v7. [?]

## Where settings go

**Project settings**, highest priority first [V, P52 `configuration.md`]:

1. `_bmad/custom/config.user.toml`: yours, not committed.
2. `_bmad/custom/config.toml`: the team's, committed.
3. `_bmad/config.toml`: setup's answers. Leave it to setup.
4. Defaults shipped with each module.

**Skill settings**, highest priority first [V, P52 `configuration.md`]:

1. `_bmad/custom/<skill>.user.toml`: yours, one skill.
2. `_bmad/custom/rules.user.toml`: yours, many skills.
3. `_bmad/custom/<skill>.toml`: the team's, one skill.
4. `_bmad/custom/rules.toml`: the team's, many skills.
5. The skill's own `customize.toml`. Updates overwrite it, so never edit it.

A single value replaces the one below it. Plain lists add up. List items with a `code` or `id` replace the matching item. [V, P52]

You don't have to write these by hand. Tell `bmad-customize` what you want and whether it's for the team or just you. It shows the change, writes it, and checks the result. [V, P52 `customize-bmad.md`]

### Rules that cover many skills (new in 7.1.0)

`rules.toml` applies one setting to every skill whose name matches a pattern:

```toml
[[rules]]
id = "team-workflow-standards"
match = "bmad-*"

[rules.workflow]
persistent_facts = ["file:{project-root}/docs/api-standards.md"]
```

[V, P52 `configuration.md`, example shortened]

Two things to know:

- **Personal rules outrank the team's file for a single skill.** A pattern in your `rules.user.toml` can override a deliberate team setting in `bmad-build.toml`. In the lab, a personal `review = "none"` rule for `bmad-*` beat the team's `review = "thorough"`. [V, P52; V-lab, Experiment 26]
- **A typo is handled differently in each place.** In `rules.toml`, a key the skill doesn't have is skipped. In `<skill>.toml`, the same typo stops a rendered skill (next section). [V, P52 `configuration.md`, `render_skill.py`; V-lab, Experiment 26]

### A bad override stops some skills and not others

Eight Method skills are **rendered**, meaning a script builds their instructions on each run: Amelia, Sofia, `bmad-build`, `bmad-build-auto`, `bmad-code-review`, `bmad-walkthrough`, `bmad-retrospective` and `bmad-qa-generate-e2e-tests`. (At 7.3 the last one is retired, and `bmad-distill` in the core tools is rendered too. [V, P70]) If an override sets a key one of these skills doesn't declare, that skill halts and names the file and key. [V, P52 `SKILL.md` files, `render_skill.py`; V-lab for `bmad-build` and `bmad-walkthrough`, Experiment 26]

Other skills merge the file without that check. An unknown key in Mary's, John's, Sally's or Winston's file was passed along with no warning, and only the separate `--check` command reported it. [V-lab, Experiment 26] `bmad-customize` runs that check for you. After a hand edit, ask it to check the file. [V, P52 `customize-bmad.md`; I on the advice]

## Moving from v6 to v7

The documented order: back up `_bmad/` and `_bmad-output/`, install the v7 skills, run `/bmad setup`, then accept the cleanup and migration it offers. [V, P52 `install-bmad.md`]

### At 7.3.0: the upgrade guide

7.3 adds a dedicated guide, written for "moving from 6.12.4 to 7.3". [V, P66 `docs/start/upgrade-from-v6.md`, this subsection]

**Choose a path first:**

| Your project | The guide says |
|---|---|
| v6.5 to v6.12, with planning files to keep (`SPEC.md`, `epics.md`, `sprint-status.yaml`, dated PRD or architecture folders) | Migrate |
| v6.0 to v6.4 | Start fresh in v7 "at your next clean epic boundary, rather than migrating twice" |
| In the middle of an epic | "Finish the epic first, then migrate at the epic boundary" |
| Built on Game Dev Studio | Stay on v6 until its v7 module ships |
| Not ready | Keep updating 6.12 with `npx bmad-method@6 install` |

**Where v6's building skills went.** `bmad-quick-dev`, `bmad-create-story`, `bmad-dev-story` and `bmad-dev-auto` all map to Amelia (`bmad-agent-dev`). `bmad-qa-generate-e2e-tests` maps to her TEST action. The Scrum Master, QA, Quick Flow Solo Dev and Tech Writer agents are retired, and `bmad-spec`, sprint planning, sprint status and readiness checks all go to Sofia. "`bmad-agent-dev` does not read" old `_bmad/custom/bmad-build*.toml` overrides. Move them with `bmad-customize`, mapping `quick`/`thorough` to `low`/`medium`/`high` and moving `workflow.persistent_facts` and activation steps to the `agent.` keys.

**What the migration does at 7.3:**

- It backs up `_bmad/` and the planning folders to `.v6-v7-migration-backup-<datetime>/` and changes nothing until you approve its plan.
- Each v6 document folder moves whole into the new initiative, and `epics.md` plus `sprint-status.yaml` become a ticket tree, "with each story's v6 build record as its plan". The originals stay unchanged in `archive-v6/`. Files under git move with `git mv`.
- **New at 7.3: it checks its own work.** Each plan or entry is checked "against the original story’s acceptance criteria". If a check fails or can't be verified, "the record stays in `draft`". Epic statuses it infers from story progress are flagged for you to review. [V, P66; P61 CHANGELOG "v6 migration"]
- **`bmad-spec` folders** are handled by shape. A `SPEC.md` alone stays a document for Sofia to break down later. One with `stories.yaml` and `stories/` becomes an epic, with capabilities carried into requirements and story criteria into ticket entries. Story ids get renumbered (`3-2` can become `32`), and the original is kept in `v6_key`.

**Checked in the lab at 7.3.0 ([Experiment 26c](lab-log.md#experiment-26c-v7-overrides-at-730), scripts only).** Every removed key stops Amelia at startup with a clear message: `review_layers`, both lens tables, `unattended_worker`, and also `[workflow] persistent_facts`, the usual home of a v6 team's standing rules. `review = "thorough"` halts Amelia but still works in `bmad-code-review`, which maps it to `high`. An old `bmad-build.toml` is ignored by Amelia without any warning, so a pinned `thorough` silently becomes `medium`. **Run `setup.py --status` (or `bmad status`) before upgrading:** it lists override files for retired skills (`custom_unused`) and files with keys a skill no longer declares (`custom_incompatible`), without changing anything. [V-lab, Experiment 26c]

**After migrating,** the guide asks you to compare against the backup: story counts per epic, one finished build record, one open story and its dependencies, a linked companion, the active initiative. Then ask `/bmad What's next?` and check it matches your next planned story. Before the first build, check Amelia's commit setting and review level.

### What happens to your v6 customizations

| Your v6 file or setting | In v7 |
|---|---|
| Agent overrides (Mary, John, Winston, Sally, Amelia) | File name and top-level keys still match. Menu items replaced by two-letter code no longer match anything |
| `bmad-build.toml`, `bmad-build-auto.toml`, `bmad-code-review.toml` | 7.1 to 7.2: work unless they set `review_layers`, `oneshot_review_layers` or `open_spec`. Those keys are gone, so **the skill halts**. 7.3: Amelia doesn't read the build overrides at all, and `review_layers`, `quick_lenses` and `thorough_lenses` must be replaced before the skill runs (see "At 7.3.0" above) |
| `bmad-walkthrough.toml` | Halts if it sets `activation_steps_prepend` or `activation_steps_append` |
| `bmad-quick-dev.toml`, `bmad-dev-auto.toml` | Renamed to `bmad-build.toml` and `bmad-build-auto.toml` by setup |
| `bmad-prd.toml`, `bmad-product-brief.toml`, `bmad-prfaq.toml`, `bmad-ux.toml`, `bmad-architecture.toml`, `bmad-spec.toml` and other removed skills | **Not carried over.** Setup flags them as unused, and the cleanup deletes them if you accept it |
| `planning_artifacts`, `implementation_artifacts`, `project_knowledge` | No longer read. Documents go in the active initiative's folder |
| `user_name`, `communication_language`, `document_output_language`, `user_skill_level` | No longer read, and no built-in key replaces them |
| `[agents.*]` roster entries in config | Gone. Agent details come from the skills and `_bmad/custom/` |

[V, P52: CHANGELOG v7.0.0, `retired.toml`, `migrate_v6.py`, `migrate-an-old-module.md`, and a comparison of every `customize.toml`'s top-level keys at v6.12.0 and v7.1.0. V-lab, Experiment 26: the `review_layers`, `open_spec` and walkthrough halts, the `bmad-quick-dev.toml` rename, the cleanup deleting `bmad-prd.toml` and `bmad-ux.user.toml`, and the cleanup removing `document_output_language`.]

**To keep a v6 document customization, rebuild it.** A required PRD section becomes a template extension in `_bmad/custom/facilitate-templates/`. A standing rule for all documents goes in `bmad-facilitate.toml`. [V, P52 `adopt-bmad-across-a-team.md`] See [v7-facilitate.md](v7-facilitate.md).

### The cleanup

Setup lists the v6 leftovers and asks once before removing them: old installer files, old settings, and overrides for skills that aren't installed. It first copies `_bmad/` to `.v6-v7-migration-backup-<datetime>/`, and in the lab the deleted override files were there. [V, P52 `references/setup.md`, `migrate_v6.py`; V-lab, Experiment 26] **That copy doesn't include your planning documents.** The migration makes the fuller one. [V, P52 `migration-1.toml`]

### The migration

`bmad migrate method` turns the v6 planning folder into an initiative, and `epics.md` with `sprint-status.yaml` into a ticket tree.

- It writes only a backup and a plan until you approve the plan.
- By default it asks you to finish in-progress stories in v6 first.
- In a project already under git, it commits after each step. It never pushes.
- It lists, but doesn't edit, old paths found elsewhere in your project. [V, P52 `migration-1.toml`]

**The backup gap found in the lab looks fixed.** In [Experiment 19](lab-log.md), on the October preview, setup took a git-ignored output folder for a committed one and would have skipped the backup. The preview's rule let a clean, committed git folder count as the backup. At 7.1.0 that exception is gone: the migration always copies `_bmad/` and the whole output folder, and must confirm that the copy holds every file. [V-lab for the preview; V, P34 and P52 on the two rules; ? on 7.1.0 behavior]

**Already on a v7 preview?** A second migration moves each breakdown into a `tickets/` folder. [V, P52 `migration-2.toml`]

## For a team

- **Where a rule goes depends on its reach:** `rules.toml` for many skills, Amelia for development work, `bmad-facilitate` for all documents, a template extension for one document type, and `AGENTS.md` for rules that must hold outside BMAD too. [V, P52 `adopt-bmad-across-a-team.md`]
- **A rule on Amelia may not reach every build.** The docs say it "applies to every workflow she dispatches", but a full-route build hands off to a subagent that sees only the plan. See [v7-agents.md](v7-agents.md). [V, P52, P51; I on the gap]
- **Several repos can share one `_bmad/`,** through a common parent folder or `git config bmad.workspace <path>`. A repo can opt out with `core.standalone = true`. Git worktrees find the main checkout's `_bmad/` on their own, so they need no setup. [V, P52 `configuration.md`; P53 `install-bmad.md`]
- **Central sources and destinations are only partly wired in, and setup doesn't ask about them.** You can list your Confluence space or Jira project once in `_bmad/custom/config.toml`, but the docs say bundled skills will adopt it "soon". Until then, publishing runs through the `bmad-facilitate` settings. [V, P52 `configuration.md`, `adopt-bmad-across-a-team.md`] 7.2.0 removed those prompts from `bmad setup`, and 7.2.1 made `knowledge.py` resolve `[core.knowledge_sources.<id>]` entries. [V, P53 `CHANGELOG.md` v7.2.0, v7.2.1]

## Compared with v6

| | v6.12 ([updating-bmad.md](updating-bmad.md)) | v7.1.0 |
|---|---|---|
| Install | One installer does everything | Install the skills, then `/bmad setup` |
| Check versions | `_bmad/_config/manifest.yaml` | `/bmad status` |
| `_bmad/config.toml` on update | Regenerated, old copy kept as `.bak` | New keys added; existing keys kept |
| Central overrides | Ignored by many skills on 6.12.0, fixed in 6.12.1 | One shared resolver; the old YAML files aren't read |
| One rule for many skills | Repeat it in each file | `rules.toml` |
| Unknown override key | No check found in the renderer | Halts the eight rendered skills |
| Config formats | TOML plus leftover YAML | TOML only |

[V on v7 cells, P52; v6 cells from [updating-bmad.md](updating-bmad.md)]

## What this means

All [I]. Experiment 26 supports the first two; the last is untested:

- **"Customizations survive updates" holds within a version line, not across v6 to v7.** A team with PRD, UX or architecture overrides has real rework to plan for.
- **Check three things before upgrading a customized project:** which files are in `_bmad/custom/`, whether any of them sets a review layer, and whether anyone relies on the output-language setting.
- **A team upgrade is one change, made once.** The team files are shared, so one person should migrate on a branch and everyone else should pull the result and run `/bmad setup`.

## Not yet checked

- The full path on 7.x. Experiment 26 ran BMAD's scripts directly, so it skipped the installer, the chat-driven `/bmad setup`, and the migration. A real v6 project with custom files is the most useful next test. [?]
- A true version-to-version update. Experiment 26 re-ran setup at the same version: override files stayed byte-identical and a hand edit to `_bmad/config.toml` was kept. [V-lab; ? for a newer release]
- The `npx bmad-method` installer itself. It lives in a separate repository (`bmad-code-org/bmad-installer`) that wasn't read. [?]
- Whether a 6.12 override that sets only still-valid keys behaves the same in v7. Key names were compared, not meanings or nested keys. [?]
- Whether any setting reliably replaces `document_output_language`. A `persistent_facts` line is the obvious thing to try. [?]

---

??? info "About this page"

    > **Checked at 7.3.0 on 2026-12-24 (P66).** New "At 7.3.0: the upgrade guide" subsection, from the 7.3 `upgrade-from-v6.md`, and a 7.3 note in the customizations table. The rest of the page describes 7.1.0 to 7.2.1. Experiment 26 was rerun at 7.3.0 as Experiment 26c (2026-12-24). Install and update mechanics weren't re-read at 7.3.

    *Describes BMAD-METHOD **v7.1.0** (tag `v7.1.0`, worktree `labs\BMAD-METHOD-v7.1.0`). Source P52 in `../sources.md`, which says what was read in full and what was only searched. Updated for **7.2.1** after the re-pin (P53): the failed-setup paragraph was rewritten because 7.2.1 replaced that mechanism, and Experiment 26's script tests were rerun on 7.2.1 with the same results. Tags: [V] traced to those files, [V-lab] seen in a lab run on the version named, [I] inferred, [?] unchecked. Experiment 26 ran the setup, rendering and cleanup scripts of both versions; no agent session or build has run on either. Sixth v7 page (Carl's 2026-12-01 decision: v6 pages kept, v7 pages beside them). Drafted 2026-12-12 at Carl's go-ahead; reviewed by Carl 2026-12-26.*
