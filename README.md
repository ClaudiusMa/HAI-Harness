# HAI-Harness

HAI-Harness is a repo-as-truth collaboration architecture for humans and AI agents.

**Want to contribute or understand where the project is heading?** Start with the [contributor guide and project records](https://github.com/ClaudiusMa/HAI-Harness/blob/main/CONTRIBUTING.md).

*Author's Note: In my own testing, whether spinning up a rapid 0-to-1 demo or tackling complex long-running tasks, this harness consistently improves on an unstructured agent workflow. My core assumption is that every product needs its own independent harness layer—one that governs both human and AI. Open to discussion on this.*

## The Philosophy: Horsepower & Transmission

In this system, humans and AI are peers. Both humans and AI are the high-octane fuel driving the project. They provide the raw cognitive horsepower.

But raw intelligence isn't enough without a system to direct it. Left alone, AIs act like amnesiac interns—they forget instructions from 100 turns ago and hallucinate progress. Humans aren't much better—we forget why we made a product decision three months ago, or we step on each other's toes when collaborating.

The collaboration harness is built on one simple idea: humans and AI don’t need more context—they need accurate context. It treats people and agents as peers in a shared operating system, using the repository as the durable source of truth.

- **A user's live direction governs the current session; the repository preserves what future sessions can rely on.**
- **The latest confirmed human decision wins, and conflicts with stale documents must be surfaced rather than silently resolved.**
- **If a durable decision is not written back to the repo, it will not reliably survive the session.**
- **We don't rely on model memory, and we don't rely on human memory.**
- **Every participant must read the current state and explicit handoff files before taking action.**

## The Roadmap & Current Progress

### ✅ Layer 1: The Management System — Operational

The foundational architecture for durable memory, context control, planning, and task routing is in place.

- `.hai/Human/`: The durable human memory. It holds context across different work sessions and synchronizes multiple human collaborators. Agents keep it current for you and change it only with your approval; they don't read it unless explicitly instructed.
- `.hai/Agents/`: The operating layer for current product truth, planning, task contracts, design contracts, handoffs, lessons, and archived history.
- When the user names no role, the session takes the project's default, set once in the `AGENTS.md` block: the project's own instructions (the install default, so HAI applies only when a HAI role such as Claudia is named), Claudia, or a custom role.
- Claudia leads: she plans and, by default, builds in the task lane herself, so decisions, code and verification share one context. She delegates to Augustus or Julius only on a trigger: you ask, heavy prior discussion, wide reading, risk review, independent parallel pieces, or routine bulk work that can run on a lighter tier. Augustus and Julius are two names for one [worker role](Agents/worker.md), so two workers can run side by side; a standing bias for one of them goes in `project_context.md`. For unclear bug causes, failed repairs without an established cause, or investigations needing runtime/intermittent/cross-component evidence, Claudia selectively routes to [Momus](Agents/momus.md). Known, reproduced, bounded fixes stay with the lane's current writer using [debugging](Agents/skills/debugging/SKILL.md); an ordinary bug does not add another agent or report cycle.
- Hephaestus owns non-code human-interface design and design review. Athena independently reviews enterprise product design. Both work against `Agents/design.md`.
- Active task authority lives in `Agents/planning.md` and `Agents/tasks/`; handoffs carry the contract across role boundaries, not chat memory.
- Builds, confirmed decisions, broken assumptions, and outward acts have explicit gates. Local builds and test runs need no check-in; paid, external, shared-data or irreversible runs do.

### ✅ Layer 2: Coordinated Team Mode — Operational

*The Problem:* Throwing multiple agents at a codebase causes chaotic pile-ups and overlapping edits.

The repository-level coordination system is operational:

- Claudia is the root controller for the user task. She builds in her own lane by default and delegates to role-isolated Augustus or Julius child workers only on a trigger, without changing her own role. Each lane has one writer at a time.
- A separately created top-level task is a peer controller, not spare worker capacity. Moving ownership between controllers requires explicit user approval and an accepted handoff.
- Model tier and reasoning effort are decided per task, with quality as the bar. Claudia runs on the model and effort you set. She chooses each worker's tier and effort from the task itself: whether it can be checked mechanically, how much judgment it needs, its blast radius, its breadth and its track record. Checkable routine work runs light behind a verifier, open judgment or risky work runs deep, and she escalates on evidence. Harness files never name a provider, model or version.
- A strict Parallel Split Gate rejects concurrent work unless write scopes, dependencies, verification, and mutable setup are independent.
- Worker contracts record exact scope, ordering, preservation requirements, approval state, verification, and stop conditions.
- Workers report broken assumptions back to Claudia and the user instead of silently widening scope.
- Native CLI worktree lanes isolate implementation on `task/<task-slug>` branches and gate hook-preserving local integration on explicit approval.
- The `traffic-control` skill performs a read-only census across peer-controller tasks and the current task's child workers, then returns exactly one state: `CLEAR`, `SEQUENCE`, `TRANSFER_REQUIRED`, or `BLOCKED`.
- Fast Resume avoids a full repeat census only when the same root controller resumes the same child worker in the same worktree with unchanged or narrower scope and no relevant drift.

HAI-Harness supplies the durable contracts, Git isolation, and coordination method; it deliberately uses the host agent platform for task transport and child-worker execution rather than implementing its own agent runtime or scheduler.

### 🟡 Layer 3: Evaluation — Started, Domain-Specific

*The Problem:* LLMs are blindly confident. They will mark a feature as "done" even when the UI is broken or the logic is flawed.

What exists now:

- Execution and design evaluation are separate responsibilities.
- Athena performs read-only enterprise product-design review and assigns concrete fixes to whoever produced the artifact: Claudia or the worker.
- Hephaestus creates durable, build-ready interface contracts and can review the resulting implementation without modifying product code.
- Review findings and implementation corrections move through explicit design artifacts and handoffs.
- Momus owns bounded diagnosis, probes and fixes, and verification of the original symptom on the final candidate. You can also name Momus directly. While he holds the incident lane's writer slot he may write probes and the fix himself, or hand a sizeable fix to a worker. Existing repair authority carries through; diagnosis-only stays read-only. He stops after three unsuccessful applied fixes by default. A fix he wrote in a risk area gets a fresh reviewer who did not write it; he can satisfy an assigned independent source review only for a change he did not write.

What is not built yet:

- A general adversarial `Evaluator` covering application logic, security, reliability, performance, and UI behavior.
- An evaluator running in a harness-provided isolated sandbox.
- A mandatory pass/fail evaluation gate that can block completion automatically.

Design review and bounded bug symptom verification are available; the general adversarial evaluator remains future work.

### 🟡 Layer 4: Agentic Infrastructure & Background Sweeping — Started

*The Problem:* Over time, lessons, patterns, and handoffs bloat into noisy overhead.

What exists now:

- `lesson-logger` promotes confirmed failures toward deterministic checks or capped Standing Gates before retaining conditional lesson files.
- `Agents/lessons/INDEX.md` is the capped always-loaded routing layer and intake-sweep cursor.
- The retired retrospective, patterns, and graveyard paths remain as compatibility tombstones.

Still planned:

- **Auto-Sweeping:** A background process that deduplicates, compresses, and organizes lessons and stale coordination history.
- **Pluggable Hooks:** CI-style checkpoints where scripts or linters can halt work that breaks an architectural rule.

Today, archive structure and compact promotion exist, but background cleanup and automatic execution of project-specific checks remain future work.

## Installing HAI-Harness Into An Existing Project

HAI-Harness is a plugin for your repository, not a runtime dependency and not a new project structure. Everything it ships or stores lives in one `.hai/` folder. Outside that folder it owns exactly one thing: a marked block in your own `AGENTS.md`, which carries the short startup rules every agent must see. The rest of your `AGENTS.md`, your other agent configuration, and your app stay yours.

### First-time install

From inside an existing project:

```sh
cd your-existing-project
npx github:ClaudiusMa/HAI-Harness init
```

After install you'll have:

- `AGENTS.md` at the project root — yours. `init` creates it if you have none; otherwise it appends the HAI-Harness block between `<!-- hai-harness:start -->` and `<!-- hai-harness:end -->` and leaves everything else as you wrote it. The block points agents at `.hai/Agents/onboarding.md` and tells them not to read `.hai/Human/`.
- `.hai/Agents/` — the agent operating layer, including `.hai/Agents/hai-harness.mjs`, the project's own dependency-free copy of the CLI. Agents run lanes with `node .hai/Agents/hai-harness.mjs …`, which needs no PATH entry, npm, or network.
- `.hai/Agents/custom/roles/` and `.hai/Agents/custom/skills/` — your own agents and skills (see below).
- `.hai/Human/` — your human-owned workspace for product thinking. Visibility follows your project's sharing and version-control policy; agents do not read it by default.
- `.hai/.hai-harness.json` — the installed-version receipt, update-check preference, and the hashes of the core files as installed.

Verify the install at any time:

```sh
npx github:ClaudiusMa/HAI-Harness doctor
node .hai/Agents/hai-harness.mjs doctor
```

### Safe updates

HAI-Harness evolves. To pull the latest role definitions and onboarding files without touching your project-specific content:

```sh
npx github:ClaudiusMa/HAI-Harness update --dry-run
npx github:ClaudiusMa/HAI-Harness update
```

`update` refreshes core files (the project's copy of the CLI, onboarding and built-in role methods, shipped skills, templates and README files, and `.hai/Human/onboarding.md`) and the block in your `AGENTS.md`. It creates a missing lesson index or generated worker task file but never replaces populated project state.

It never overwrites your edits:

- A core file is replaced only while it still holds a version HAI-Harness shipped. The package lists every version it has ever shipped, and the receipt records what was installed. A core file your project edited is kept and listed as "Locally modified, kept". Move the customization into a custom role or skill, or `project_context.md`, then take the shipped version for that one file with `update --accept-upstream .hai/Agents/onboarding.md`. `doctor` keeps reporting edited core files until then.
- Only the text between the markers in `AGENTS.md` is rewritten. If you delete the block, `update` leaves it out and `doctor` tells you agents will not see the startup rules; `init` puts it back. Duplicate or unbalanced markers leave the file untouched.
- Files HAI-Harness no longer ships are removed only when unedited; edited ones are kept and reported.
- Planning, context, design, worker queues, handoffs, lessons, archives, `custom/`, and `Human/` content remain untouched.

Reserve `init --force` for an intentional full reset. `init`, `update` and `migrate` carry the packaged templates, so they run only from the published package; the project copy of the CLI refuses them and prints the `npx github:ClaudiusMa/HAI-Harness …` command to run instead.

### Custom roles and skills

Add your own agents in `.hai/Agents/custom/roles/<name>.md` and your own skills in `.hai/Agents/custom/skills/<name>/SKILL.md`. `update` never touches those folders except their READMEs, which give the format. A role starts with frontmatter naming it, describing it, saying which requests Claudia routes to it (`route-when`), and what it may change (`writes: code | docs | none`).

The rules are deliberately strict so agents do not mistake or misuse a custom role:

- A message that names no role goes to the project's default (see Default role below). Addressing a custom role by name ("Apollo, …") selects it; mentioning it ("ask Apollo …") does not.
- Built-in role and skill names win (`worker`, the role Augustus and Julius share, counts as one); a custom file that reuses one is ignored.
- Every harness rule binds custom roles (lanes, a clean primary, approvals, the Human boundary). A role file may add or narrow rules, never loosen them.
- A role never writes beyond its `writes` level, however it is assigned.
- Claudia reads only each role's frontmatter, routes to it only when `route-when` clearly matches, never gives code to a `docs` or `none` role, and asks you when a built-in and a custom role both fit.
- `doctor` reports incomplete or shadowing custom roles and skills.

Project-wide routing notes belong in `.hai/Agents/project_context.md`, never in core role files.

### Project settings

A project changes how the harness's commands behave in one file of its own, `.hai/settings.json`, committed with the project. `init` and `update` never write it, so it survives every update, and a project with no settings file gets every default. `doctor` prints the settings lanes use and reports an invalid file, a setting it does not know (ignored, so check the spelling) and a file on disk that differs from the committed one.

```json
{
  "lanes": {
    "neverBlock": ["wiki/", "notes/"]
  }
}
```

- `lanes.neverBlock`: folders whose uncommitted files do not stop `worktree create` or `worktree approve`. Use it when other work lands straight in the primary checkout and stays uncommitted for a while, such as pages a note-taking session writes to `main`. Every other uncommitted file still blocks, as does a merge left unfinished there, and the commands print which folders they let through. Folders only, relative to the project root; `.hai/` and `.git/` cannot be listed. `approve` still refuses, and keeps the lane, when the lane changed a file that is uncommitted in the primary checkout. In the primary checkout the conflict-copy sweep never moves or reports files in these folders.

Lane commands read the settings committed on the branch the lane integrates into, so a change counts only after it is committed there, and an edited but uncommitted settings file blocks lanes like any other harness file. An invalid committed file stops lane commands with the reason until the fix is committed. They read `.hai/settings.json` at the repository root; a harness installed in a subfolder of a repository gets the defaults. The file is yours: an agent may propose a setting, and adds or changes one only when you say so.

Add or change the file in a task lane like any other change. When lanes are already blocked by the very files you want to list, commit the settings file by itself on the primary checkout, which leaves the other uncommitted files as they are:

```sh
git add .hai/settings.json
git commit -m "Add project settings" -- .hai/settings.json
```

### Default role

A message that names no HAI role goes to the project's default, stored once in the block's start marker (`<!-- hai-harness:start default=own -->`) so it travels with `AGENTS.md` and costs agents nothing extra:

- `own` (the install default; `none` is accepted as the same thing): no default role. The project's own instructions in `AGENTS.md` govern; HAI's rules, lanes and approvals apply only when someone names a HAI role ("Claudia, …", "Apollo, …"). A project with no `AGENTS.md` of its own gets the same default: Claudia answers only when named.
- `claudia`: Claudia handles every unnamed request. Opt in with `--default-role claudia` on `init` or `update`.
- a custom role name, such as `apollo`. `own` and `none` are reserved and cannot be custom role names.

Change it once with `npx github:ClaudiusMa/HAI-Harness update --default-role own|claudia|<custom role>`; later updates keep it, and `doctor` shows it.

### Upgrading from the root layout (0.2.x)

Earlier releases installed `Agents/` and `Human/` at the project root and owned the whole root `AGENTS.md`. There is nothing extra to run: the ordinary `update`, from a clean task lane, moves the install into `.hai/` and then updates it.

```sh
npx github:ClaudiusMa/HAI-Harness update --dry-run
npx github:ClaudiusMa/HAI-Harness update
```

The move uses `git mv`, so history follows. An unedited old `AGENTS.md` becomes just the block; an `AGENTS.md` you wrote keeps its content and gains the block. Core files you edited are kept and reported. `update` stops and explains, without moving anything, when the checkout has uncommitted changes or when a gitignored file would stop being ignored at its new `.hai/` path (add the ignore rule, commit, and run it again). If a move is ever interrupted, the next `update` finishes it. Files it cannot classify are reported, never moved: a role-like file such as `Agents/apollo.md` (move it to `custom/roles/` and add the frontmatter), a skill HAI-Harness does not ship (move it to `custom/skills/`), project notes still saying `node Agents/…`, and other open task lanes, which merge `main` after the move lands. `migrate` remains available as the move on its own.

### Update Beacon

Installed projects run `node .hai/Agents/check-for-update.mjs` at session startup. The dependency-free checker makes at most one weekly HTTPS `GET` to GitHub's latest published Release endpoint. It sends no project content, identifiers, file paths, telemetry, or account data. Drafts, prereleases, and version metadata merged to `main` cannot trigger a notice; only a published stable GitHub Release can. Current and offline checks are silent; when a newer stable release exists, the checker shows one notice for that release and offers:

```sh
npx github:ClaudiusMa/HAI-Harness update --dry-run
```

The beacon never downloads or applies an update. Disable or re-enable it for a project with:

```sh
node .hai/Agents/check-for-update.mjs --disable
node .hai/Agents/check-for-update.mjs --enable
```

`doctor` reports the cached or newly checked state as `current`, `update available`, `disabled`, or `unknown/offline`. The `.hai/.hai-harness.json` receipt records the installed version, stable channel, project preference, whether the `AGENTS.md` block was installed, and the hashes of core files as installed; `init` and `update` refresh it while preserving an opt-out. Cadence, cached results, and last-notified state stay in Git-local metadata (or the user's local cache outside Git), so routine checks do not dirty the project worktree. Teams that commit installed harness files should decide explicitly whether the stable receipt belongs in version control.

### Source task template and installed task state

The published upstream contains only `Agents/tasks/TEMPLATE.md`. During `init`, HAI-Harness renders project-local `Agents/tasks/augustus.md` and `Agents/tasks/julius.md` from that template. Those generated files become project-owned queue state: `update` creates either one if missing, but never overwrites a populated installed task file. This prevents live or historical assignments from a field instance from leaking back into the distributable scaffold.

### Native task worktrees

```sh
node .hai/Agents/hai-harness.mjs worktree create my-task --integration develop
node .hai/Agents/hai-harness.mjs worktree status
node .hai/Agents/hai-harness.mjs worktree approve --approved "Complete my task"
```

Create runs from the clean primary checkout and creates `task/<task-slug>` from the branch it has checked out, normally `main`. The lane lives in one shared folder beside the project, `<parent>/_worktrees/<project>/<task-slug>`, so a folder of several projects keeps all lanes in one place. Lanes made by earlier releases at `<project>-worktrees/<task-slug>` still approve and clean up; to move one while nobody is working in it, run `mkdir -p <parent>/_worktrees/<project>` and then `git worktree move <old path> <parent>/_worktrees/<project>/<task-slug>` from the primary checkout. Keep `_worktrees` a real folder, not a symlink: cleanup refuses lanes it reaches through a symlink. `worktree status --all` lists lanes and the files they share. Approval runs from the task lane and preserves Git hooks. It first merges the latest `main` into the lane. If that brought changes, it stops so you can re-test. If it conflicts, it changes nothing and lists the files. Otherwise it fast-forwards `main` to a local merge commit. A dirty primary checkout blocks both create and approve. No push, PR, deployment, or publication is performed.

If other work lands straight in the primary checkout (notes or pages another session writes to `main`), list its folders under `lanes.neverBlock` in the project's settings file; see [Project settings](#project-settings).

Lanes must come from `worktree create`. A branch made with plain `git worktree add` has no recorded integration branch or base, so `approve` and `cleanup` say it was not created by the harness and explain the recovery: create a real lane from the clean primary, run `git merge <that branch>` inside it, and approve from there. Never set `hai*` git config by hand to make them pass.

### Cloud-sync conflict copies

Projects kept in iCloud Drive or a similar sync service can collect duplicates named `<name> <N>` (`index 2`, `notes 2.md`, `refs/heads/task/x 2`), including inside `.git`, where a ref copy surfaces as `fatal: bad object`. Repositories and lanes stay where they are and keep syncing. Instead, `worktree create`, `approve`, and `cleanup` sweep the Git common directory, registered worktree admin directories, harness task packets, and untracked files in the primary and the current lane before they act; `node .hai/Agents/hai-harness.mjs worktree sweep` does the same on demand, and `doctor` reports the findings without moving anything.

A copy moves to a reversible quarantine (a dated folder under the Git common directory's `hai-harness/quarantine/`, same relative paths, with a manifest) only when it is provably redundant: byte-identical to the original, a loose ref copy whose commit is already contained in the real ref, or a Git `index <N>` cache copy. Tracked files are never touched and nothing is deleted. Everything else is kept and reported with both paths and a next step. A kept copy that Git or the harness reads (a ref, `HEAD`, a worktree admin directory, a task-packet directory) stops the lane commands until you resolve it, and `approve` refuses while a differing sync duplicate of an existing file, or an untracked directory beside a directory of the original name, sits in the lane it would commit; if such a path is intentional, renaming it or staging it explicitly with `git add` lets approve proceed. For a path you have approved, `node .hai/Agents/hai-harness.mjs worktree sweep --quarantine <path>` moves that one copy (Git metadata, or an untracked file of this checkout; a relative path is resolved against `--target`, default the current directory) into the same quarantine; its manifest line is marked user-directed.

### Keeping Human/ current

Agents keep Human records current through [human-scribe](Agents/skills/human-scribe/SKILL.md), and you approve every batch. Provisional why-entries and pending/deferred drafts live outside Agents and product files in a task packet in Git common metadata. Its identity binds the task branch, base, integration and physical harness scope; root and `--target .hai` are separate scopes, and there is no global inbox fallback.

`worktree create` starts the lane's packet. An entry is needed when project context, the design guide, `designs/` or a role doc changes, or for a decision you should see again; recording a request in `planning.md` needs none. Agents record one:

```sh
node .hai/Agents/hai-harness.mjs human-sync note --target . --change "Agents/design.md: accent is teal" --why "You picked it over blue" --origin user --area design
node .hai/Agents/hai-harness.mjs human-sync --target .
```

`note` appends the next numbered entry and acknowledges the lane's traced files. It writes nothing unless `--change` names every traced file changed since the last acknowledgment. Committing a noted edit is not new drift. In an older lane, `note` or `human-sync init` creates the packet; use `init --migrate` when both legacy Agents trail/inbox files exist (it verifies copies before retiring them). `status` then `acknowledge --through T<n> --head <HEAD> --snapshot <digest>` remain the manual form.

Capture is offline and read-only: the CLI makes no model or network call. It lists entries after the inbox cursor. Agents record drafts with `human-sync draft` (the cursor moves itself) and your answers with `human-sync resolve`; Claudia presents pending and deferred items in one batch. Claudia, or the worker holding the lane's writer slot, deduplicates and applies only approved Human items in the verified task lane with the accepted changes before integration. Approved README drafts go through a task lane. Unreviewed and deferred choices remain provisional. `doctor` warns about waiting drafts and unrecorded traced changes. No command approves a Human draft.

```sh
node .hai/Agents/hai-harness.mjs human-sync checkpoint --output /private/checkpoints/task.json --target .
```

The checkpoint parent must exist and its new file must be outside every registered repository worktree. Packets remain in Git common metadata after lane cleanup, but Git push/fetch never transfers them. Transfer the checkpoint explicitly for cross-machine recovery and reconcile the original identity; import automation is not implemented. Retain the lane and packet for unfinished work and record the physical packet/checkpoint in its handoff.

Automatic session attachment, submit freezing, full lifecycle/host write enforcement, generation fencing and distributed coordination remain pending.

### Prompt-hygiene diagnostics

`doctor` checks required scaffold files and flags live startup context above generous limits: 1,200 lines for `Agents/planning.md` and 400 lines for each worker task file. Move completed queues and historical evidence to `Agents/handoffs/` or `Agents/_archive/`.

### Source and visual-work boundaries

This repository is the canonical published HAI-Harness upstream. Installed copies are field-instance evidence, not trees to bulk-copy back; promote reusable method changes path-by-path. Storybook exploration logging is opt-in: ordinary visual changes must not touch, build, or update Storybook unless the user explicitly asks the agent to log visual explorations there.

### Release discipline

A push to origin `main` runs the release planner automatically. When installable product paths changed since the last `vX.Y.Z` tag (`Agents/`, `Human/`, `bin/`, `scaffold/`, `package.json`, `release.json`, `README.md`, `LICENSE`, `hai-meta`), the workflow bumps the shared patch version in `package.json` and `release.json` and opens a pull request. It stops there. That pull request is created only when the repository allows GitHub Actions to create pull requests. After you review and merge that pull request, the workflow tags `v<version>` on that merge and publishes the stable GitHub Release. The workflow does not merge the pull request. A `.hai/`-only push does not publish, and a later push does not publish an untagged version that is already in `package.json`. The Update Beacon remains notice-only: installed projects learn about the release but never auto-apply it. Package publication and any external announcement stay separate outward acts.

## Current Limitations

- HAI-Harness is a repository overlay with native Git task-lane helpers, not a general agent runtime or sandbox.
- The review layer is currently design-specific, not a comprehensive correctness evaluator.
- Enforcement is primarily procedural: agents follow `AGENTS.md`, role boundaries, task scopes, and approval gates. Deterministic policy enforcement remains future infrastructure.
- Background sweeping and execution of project-specific Tier 0 checks are not automated yet; the compact index, promotion ladder, and hook-preserving local Git workflow are available now.

## How to Operate the Harness (The User Guide)

### 1. Repo-as-Truth

Live user direction can correct stale repository state during a session. But only durable repository state can reliably coordinate a future session.

* **Do not** assume an agent or person remembers a rule because it appeared earlier in a chat.
* **Do** flag conflicts, follow the latest confirmed human decision, and write durable conclusions back through the owning role.

### 2. Treat Sessions as Replaceable

Long conversations accumulate stale assumptions. The harness makes a fresh context safe because authority lives in current plans, task files, design contracts, and handoffs.

* Let sessions continue through the host's context compaction; start a fresh session when responsibility changes or the host can no longer resume the old one.
* Keep one role per agent session; do not impersonate another role midstream.
* Claudia remains the root controller. She builds in her lane by default and delegates to role-isolated child workers on a trigger when the host platform supports it.
* Treat separately created top-level tasks as peer controllers. Sequence around them or request an explicit ownership transfer; never repurpose them as workers.
* Before pausing or changing ownership, leave a task-centric handoff that states verified facts and the exact next step.

### 3. The Standard Workflow & Active Skills

A passive markdown file loses value when it becomes stale. This workflow combines current execution contracts with focused **Skills** that maintain decisions, alignment, handoffs, and lessons.

When you sit down to work, follow this loop:

1. **Draft the Intent:** `Human/brief.md`, `decisions.md`, and open questions capture the human side of the project. Agents keep them current with your approval and read `Human/` only when explicitly authorized.
2. **Plan With Claudia:** Claudia acts as the root controller, clarifies the request, maintains Current Product Truth, and records strategy in `Agents/planning.md`.
3. **Approve Human Updates:** Agents trace why they changed agent docs. At closeout, **`human-scribe`** shows the drafted decisions and open questions in one batch, and writes only what you approve.
4. **Define Durable Context:** Keep architecture, boundaries, and non-negotiable rules in `Agents/project_context.md`; keep iteration state out of it.
5. **Audit Alignment When Needed:** The read-only **`guardian`** compares authorized `Human/` intent with the agent operating layer and reports mismatches without resolving them.
6. **Design When Needed:** Hephaestus creates a non-code contract under `Agents/designs/`; Claudia then builds it, or delegates it on a trigger. Athena can independently review enterprise design quality.
7. **Record the Work:** Claudia records requirements, rejected options, dependencies, write scopes, approvals, stop conditions and verification in `Agents/planning.md`. When she delegates, she writes the worker's Augustus/Julius task file, including its model tier and effort. Parallel work is allowed only when the Parallel Split Gate passes.
8. **Isolate and Execute:** Claudia creates a native task worktree from the clean primary checkout and builds there, or hands the lane to a delegated worker when a trigger applies. Run implementation and the project's own preview/dev command in that exact lane.
9. **Control Traffic:** When controllers, child workers, or mutable scopes may overlap, use **`traffic-control`** to return `CLEAR`, `SEQUENCE`, `TRANSFER_REQUIRED`, or `BLOCKED` before adding motion. Use Fast Resume only for the same settled controller/child/worktree lane without scope growth or drift.
10. **Evaluate and Approve:** Athena or Hephaestus can issue design-review handoffs. After focused checks, and an independent review for risk-area changes, explicit `worktree approve` commits and merges locally; remote acts remain separate.
11. **Learn and Archive:** Claudia uses **`lesson-logger`** only for confirmed preventable failures, routing them to checks, Standing Gates, or capped conditional lessons. Move superseded task/handoff history under `Agents/_archive/`.

## Developing this project

We use HAI-Harness to develop itself through the same local-source installer and
updater used by other projects: `./hai-meta sync` runs `update` against the
repository root, so this repository's harness lives in `.hai/` and its root
`AGENTS.md` holds a repository note plus the same managed block other projects get.
The product's own `Agents/`, `Human/` and `scaffold/AGENTS.md` (the block's source)
are templates, not this repository's live context. When you change a core file, run
`node scripts/shipped-hashes.mjs` so installs recognize the new version; a test checks. The [contributor guide](https://github.com/ClaudiusMa/HAI-Harness/blob/main/CONTRIBUTING.md)
links current direction, confirmed decisions, active work, open questions, and
recorded history, and explains the source-to-`.hai/` workflow.
Development records, the root redirect, and `hai-meta` are tracked in the repository
but excluded from the installable package. Machine-local settings, caches, and
installation receipts remain ignored.
