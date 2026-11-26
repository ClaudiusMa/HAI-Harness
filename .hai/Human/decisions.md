# Decisions
Version: current

<!--
## How To Use This File

- Record only durable human decisions here.
- Keep one version or phase header at the top if your team groups decisions that way.
- Do not use this file for open questions, routine status updates, or loose brainstorming.
-->

Use this as the human decision log for the current project version or working phase.
Archive or reset this file before changing the version header convention.

## Format

- Date:
- Decision:
- Why:
- Tradeoffs:
- Follow-up:

## Decisions

- Date: 2026-08-14
- Decision: HAI-Harness will check anonymously for updates at most weekly by default, notify users only when a new release is available, and never apply an update automatically.
- Why: The existing pull-only `update` command preserves project state but gives installed users no way to discover that a newer harness exists.
- Tradeoffs: The check makes a bounded public network request and can surface an update only when the project is opened in a HAI-Harness-backed session; users may disable the check, and inactive users still require an external release channel.
- Follow-up: Add versioned install metadata, a cached release check, quiet actionable notification, release metadata, diagnostics, tests, and documentation without weakening update-preservation guarantees.

- Date: 2026-08-02
- Decision: HAI-Harness development uses a strict two-layer model: tracked inner files are distributable product templates, while all real plans, assignments, handoffs, lessons, and human decisions live only in the gitignored outer `.hai/` harness.
- Why: Dogfooding the harness inside its own product tree polluted shipped templates and mandatory prompts with project history.
- Tradeoffs: Development requires maintaining a local outer harness and respecting a hard boundary between product source and operating state.
- Follow-up: Route future development sessions into `.hai/` before planning or execution.

- Date: 2026-08-02
- Decision: Every inner scaffold change must be followed in the same iteration by `./hai-meta sync` and an outer-harness state update recording the decision, plan, verification, and next context.
- Why: The outer harness must adopt product improvements and remain authoritative for the next development session.
- Tradeoffs: Each scaffold change has a small synchronization and documentation step before it is considered complete.
- Follow-up: Make synchronization and outer-state closeout explicit completion gates in the outer context and local override.

- Date: 2026-08-02
- Decision: The upstream product contains only `Agents/tasks/TEMPLATE.md` and a blank planning template; installed product harnesses generate and own their live worker task files.
- Why: Real HAI-Harness development tasks must never ship as part of the reusable product.
- Tradeoffs: The installer must render role-specific project-local task files and preserve them during updates.
- Follow-up: Keep installer tests covering generation and update preservation.

- Date: 2026-08-02
- Decision: Storybook exploration logging is opt-in and occurs only when the user explicitly asks an agent to log visual explorations into Storybook.
- Why: Ordinary visual changes should not automatically expand into Storybook work.
- Tradeoffs: Visual history is not captured unless the user explicitly requests it.
- Follow-up: Preserve the rule in inner scaffold contracts and outer product context.

- Date: 2026-09-09
- Decision: Focus HAI-Harness project exploration on context continuity when returning to work, switching tasks or sessions, and handing work off between humans and AI.
- Why: These are the moments where context problems occur and hurt most, as confirmed by the user.
- Tradeoffs: Narrows the investigation to these transitions; the specific solution remains undecided.
- Follow-up: Clarify the problem, stakes, and design opportunity around these transitions.

- Date: 2026-09-09
- Decision: Develop HAI-Harness from mechanisms for preserving collaboration context toward helping humans and AI continue across transitions with less reconstruction and coordination effort.
- Why: The current harness provides a foundation for context continuity, while low-effort continuation for humans and AI is the next project direction.
- Tradeoffs: Existing context structures and procedural workflows are a starting point, not evidence that the intended user experience already works.
- Follow-up: Evaluate which transition support works for the intended users, including the human returning to work.

- Date: 2026-09-09
- Decision: Allow research and evaluation to simplify or change existing HAI-Harness roles, documents, and handoff mechanisms according to whether they improve continuity.
- Why: The project should solve the context problem rather than validate the existing architecture.
- Tradeoffs: Existing mechanisms may be changed or removed if their coordination cost is not justified.
- Follow-up: Assess transition accuracy and effort when testing the existing harness and future prototypes.

- Date: 2026-09-09
- Decision: Move HAI-Harness from a personally used tool toward a product through discovery research focused on context continuity across returning, switching, and handing off work among humans and AI.
- Why: Research should identify a project direction beyond the creator's own working habits.
- Tradeoffs: The precise research method, participant count, schedule, first prototype scenario, and product solution remain undecided; the proposed six-interview plan is not approved.
- Follow-up: Determine the discovery research plan later.

- Date: 2026-09-09
- Decision: Include both nontechnical or less technical builders, including small business owners actively building with AI, and experienced builders who collaborate with people or operate multiple agents in the discovery audience.
- Why: These groups can expose human-AI, human-human, and AI-AI continuity problems beyond the creator's profile.
- Tradeoffs: Audience coverage spans different technical backgrounds and collaboration practices; exact recruiting criteria remain to be determined.
- Follow-up: Define recruitment and research activities when developing the research plan.

- Date: 2026-09-09
- Decision: Use teammates as the relationship framing for explaining the HAI collaboration layer, without making broad relationship-model exploration a research priority.
- Why: The user has chosen the teammate framing and wants discovery to find the product direction.
- Tradeoffs: Partner, mentorship, and cyberpunk relationship metaphors are not parallel research tracks; specific mechanisms remain open to change.
- Follow-up: Keep discovery centered on context continuity.

- Date: 2026-09-09
- Decision: Keep the canonical HAI-Harness project decision log eligible for Git tracking at `.hai/Human/decisions.md`, while preserving blank distributable templates and ignoring other local operating state.
- Why: The user explicitly requested that project decisions not be gitignored.
- Tradeoffs: Supersedes the decision-log portion of the 2026-08-02 all-private outer-harness policy; decision contents become reviewable for version control, but no commit or publication is authorized by this change.
- Follow-up: Preserve this exception in project ownership guidance.

- Date: 2026-09-09
- Decision: Version-control and publish all substantive HAI-Harness development context in `.hai/`, root agent redirects, and `hai-meta`, alongside the product source.
- Why: The user wants the project's human and agent context to be transparent.
- Tradeoffs: Supersedes the 2026-08-02 private-only policy and the later decisions-only exception; machine-local settings, caches, and install receipts remain ignored, and development context remains excluded from the installable package.
- Follow-up: Keep current instructions and helper-generated instructions consistent with this policy.

- Date: 2026-09-10
- Decision: Develop HAI-Harness using its tracked `.hai/` working installation, refreshed from local product source through the normal installer/update mechanism, with a thin `hai-meta` wrapper and a public contributor entry point to project context and history.
- Why: Self-hosting should exercise the same workflow available to users while making the project's current positions and their history accessible to open-source contributors.
- Tradeoffs: Reusable installed files remain duplicated by design but are maintained through the normal updater; project records and root redirects are authored once in Git instead of being duplicated as helper-generated seeds. Machine-local data stays excluded.
- Follow-up: Simplify the wrapper, verify populated project records survive initialization and updates, and link current direction, decisions, work, and recorded history from contributor guidance.

- Date: 2026-09-10
- Decision: Use root `AGENTS.md` as the single product-neutral agent instruction entry, remove `CLAUDE.md` and `AGENTS.override.md`, and eliminate Claude/Codex-specific defaults from the current HAI-Harness workflow.
- Why: HAI-Harness must work across AI products rather than encoding one provider's file, branch, metadata, or attribution conventions.
- Tradeoffs: Products that do not discover `AGENTS.md` automatically must be pointed to it by their own integration layer; HAI-Harness will not maintain parallel provider-specific instruction files.
- Follow-up: Relocate the installable root template into scaffold source, update installer and worktree behavior, synchronize `.hai`, and add provider-neutrality regression checks.

- Date: 2026-09-24
- Decision: Adopt a straightforward, effective Ponytail-inspired upgrade to the installable harness using existing worker and manager roles, a shared implementation method, and independent conditional review; efficiency does not mean minimizing the change size.
- Why: The user approved taking useful Ponytail mechanisms into HAI, questioned automatic use of the highest capability for routine review, and explicitly corrected the interpretation that efficient means minimal changes.
- Tradeoffs: Keep review assignments flexible and capability proportional to risk; add no permanent reviewer role, provider-specific hook system, or new orchestration layer. Existing safety and integration approval boundaries remain.
- Follow-up: Revised implementation, focused delivery checks, instruction walkthroughs, independent review and sync are complete; obtain explicit local integration approval.

- Date: 2026-09-24
- Decision: A push to origin main automatically checks installable product changes and publishes the next stable GitHub Release, including the shared version in package.json and release.json and the README release instructions.
- Why: The user does not want a separate release step, and installed projects cannot discover newer harness files until a stable GitHub Release exists.
- Tradeoffs: Pushes that only change .hai do not publish. Installed projects still only receive a notice and do not apply the update themselves. The first release is 0.2.1 because existing receipts are already 0.2.0.
- Follow-up: Keep the push-to-main workflow as the release path.

- Date: 2026-09-29
- Decision: Repair HAI-Harness self-learning so confirmed preventable failures produce reflection, a reusable safeguard, and explicit verification or an owned pending check.
- Why: The user identified repeated mistakes and requested a working learning process; the inspected field incident recorded rules without demonstrating their effectiveness.
- Tradeoffs: Adds focused evidence work on qualifying failures while keeping ordinary preferences outside lesson capture; procedural instructions do not guarantee model compliance.
- Follow-up: Local repair, outer sync, independent review, and four behavioral executions are complete; integration, publication and field adoption remain separate actions.

- Date: 2026-09-29
- Decision: Merge the verified learning-cycle repair into main and publish it through the existing origin/main release workflow.
- Why: The user explicitly requested merge and publication after reviewing the local repair and verification summary.
- Tradeoffs: The stable release distributes updated process instructions; field projects still require an explicit update and retain their own learning state.
- Follow-up: Verify remote integration and the published release; record the result.

- Date: 2026-10-05
- Decision: Use one branch and worktree for each independently writable HAI task, retain it across session handoffs, and integrate accepted scoped changes into main through a verified merge queue.
- Why: The user wants multiple humans and agents to collaborate while main stays clean and overlapping scopes receive traffic control.
- Tradeoffs: Requires explicit task ownership, scope coordination and integration checks; this direction supersedes the mandatory non-main integration workflow when implemented.
- Follow-up: Complete the session lifecycle and migration design, preserve existing work, and exercise destination, handoff and integration failure cases before claiming enforcement.

- Date: 2026-10-05
- Decision: Keep human decision context with each task's branch/worktree outside product code and the Agents folder, and log the confirmed decisions behind accepted changes in Human/decisions.md as part of commit-and-merge closeout.
- Why: The user wants decisions preserved without filling product code or agent context with session history.
- Tradeoffs: Supersedes the 2026-09-30 use of an Agents decision trail and inbox for session decisions; unfinished decision context must survive handoff, and the shared Human log needs serialized closeout.
- Follow-up: Reconcile the human-sync capture design with this storage boundary; include the accepted decision entries and changes in the same integration, preserving provisional notes with unfinished work.

- Date: 2026-10-05
- Decision: Always run a quick test of the changed scope when working on this HAI-Harness repository, and keep this requirement in its project context rather than the general HAI-Harness templates.
- Why: The user wants testing to happen without repeatedly asking for it, while keeping tests small and relevant to the work.
- Tradeoffs: Each change needs focused verification; this does not authorize broad or high-cost test runs and does not impose the rule on other projects.
- Follow-up: Maintain the rule in `.hai/Agents/project_context.md` and record the tested scope and evidence at closeout.

- Date: 2026-09-30
- Decision: Agents maintain the Human folder and the public README for the user. Agents record why each planning, design, or context change was made and whether it came from the user. At session closeout, a cheap filter and drafter prepare entries, the user approves them in one batch, and a writer skill called human-scribe applies only the approved ones.
- Why: The user does not write the Human folder in practice. The brief and open questions had gone stale, and existing decision entries read like agent notes.
- Tradeoffs: Nothing reaches Human/ without approval, so unreviewed items wait in a queue. Capture reads the agent layer, not chat, so decisions that are never recorded there are caught only by a doctor drift check. Product, design, and process count as the user's decisions, and guesses agents made without asking become open questions. human-scribe replaces decision-logger and adapts humanize-writing (MIT) rules without depending on it. Reflections record only the user's quoted words.
- Follow-up: After the release-review lane closes, plan and assign the implementation, then an independent review, then the first backfill run. The backfill covers the brief, open questions, plain-language rewrites of past decisions, and the README. Design: Agents/handoffs/human-sync.md.

- Date: 2026-10-05
- Decision: Migrate the existing human-sync pipeline to task-owned decision metadata, remove its superseded Agents storage after recording the conflict, and commit and release the verified result with clean code checkouts.
- Why: The user wants the current collaboration and decision-storage choices to replace conflicting older work without leaving unfinished code.
- Tradeoffs: Keep the existing capture, batch approval and writer behavior; preserve recoverable old work, and do not publish unrelated historical changes or unreviewed Human backfill drafts.
- Follow-up: Complete the scoped migration, test and review it, integrate the accepted change and confirmed rationale, then verify the released version and clean local state.

- Date: 2026-10-05
- Decision: Every agent session works on its own task branch created from a clean `main`, records its decisions there, and merges into `main` through `worktree approve`. Approve first brings the latest `main` into the branch: if that changes anything, the session re-runs its quick test; if it conflicts, the session asks the user, except that shared notes keep both sides. `main` must always be clean; uncommitted edits there go to the user to review and commit first.
- Why: Three sessions on one project each invented private integration branches and hand-merged into `main`. The user rejected a registry-and-lock redesign as over-engineered and asked for the simplest model that still handles these cases.
- Tradeoffs: No registry, locks or path claims; overlapping work is caught at merge time instead. Refines the earlier 2026-10-05 merge-queue decision: scope coordination happens at merge time, not through a registry.
- Follow-up: Release the change; remediation of existing field projects stays with the user.

- Date: 2026-10-06
- Decision: Routine task cleanup is part of verified task completion and does not require separate cleanup approval. Stop task-owned previews and clean merged local task resources after the requested workflow is complete; preserve unfinished work and uncertain ownership.
- Why: Users should not need to request routine cleanup after completing a task.
- Tradeoffs: Not stated.
- Follow-up: Not stated.

- Date: 2026-10-07
- Decision: Add Momus and one debugging skill. Claudia selects Momus for unclear causes, unsuccessful repairs or investigations requiring runtime evidence; obvious, known corrections stay with the worker. Momus investigates and reports, coordinates a scoped worker fix, independently verifies the original symptom and returns to diagnosis if it fails. Reuse the task lane, worker and handoff when possible, and stop for reassessment after three unsuccessful fixes or earlier when evidence or authority cannot support another attempt.
- Why: The user wants Claudia to know when debugging needs Momus and wants an improvement rather than burdensome extra loops.
- Tradeoffs: Not stated.
- Follow-up: Implement and verify the accepted design. Local integration and publication retain separate approval.

- Date: 2026-10-07
- Decision: Installed projects carry the harness CLI as `Agents/hai-harness.mjs`, and every instruction runs it as `node Agents/hai-harness.mjs …`. Every session checks that the primary checkout is clean and creates its lane before writing anything, and stops if the CLI fails instead of using raw Git. A session is Claudia unless the message addresses or assigns it another role, misspellings included. Cloud-sync conflict copies are cleaned as they appear: provably redundant copies move to a reversible quarantine, the rest are reported, and approve refuses to commit them. The always-loaded AGENTS.md stays short (three start steps and a few invariants); detail lives in onboarding.
- Why: In the portfolio project, sessions could not run the bare `hai-harness` command, made lanes by hand that later broke approve and cleanup, skipped Claudia's startup on coding requests, and iCloud duplicates corrupted Git branches. The user keeps iCloud as a backup and wants AGENTS.md optimized rather than grown by each fix.
- Tradeoffs: The startup rules are still instructions the agent must follow; there is no host hook. Repositories stay in iCloud, so copies keep appearing and are cleaned each time; a kept branch copy blocks lane commands until the user approves quarantining that path. Field projects are cleaned by their own sessions. The full process is heavy for one-line edits.
- Follow-up: Consider a lighter path for trivial edits.

- Date: 2026-10-13
- Decision: Keep the split between Claudia and her workers, so product discussion stays out of the engineer's context, but make it cheap. Each task lane has one engineer; follow-up requests reach it as new task briefs instead of fresh workers. Claudia waits for results instead of checking in repeatedly, and workers report once, when done or blocked. A separate reviewer is assigned only for security, authentication, data that leaves the device, shared interfaces, dependencies, migrations, installer, CLI or worktree changes, or when the user asks. Claudia accepts the worker's evidence instead of re-running its checks. A new message in the same session does not re-read the startup files, and each request gets one bookkeeping pass.
- Why: A paired same-chat pilot cost 2.99 times the tokens and 1.68 times the time of standard Codex for the same result, mostly from controller polling, fresh workers, automatic reviewers and per-request ceremony. The user said the split exists so heavy product discussion in Claudia's context does not pollute the engineer's.
- Tradeoffs: Delegation still costs a few controller turns per request, so short, fully specified work stays above the cost of a single session. Fewer reviews rely on worker evidence for self-contained changes.
- Follow-up: Measure with one paired test when the harness is ready to deploy.

- Date: 2026-10-14
- Decision: Integrate a task once, when the user is done with it, not after every request. Follow-up requests keep the same open lane and the same worker. Sessions continue through the model's context compaction instead of being replaced; a new session for the same role takes over only when the old one can no longer be resumed.
- Why: In a Haiku pilot, the merge request after every request closed the lane and forced a cold worker for each follow-up. The user wants to rely on compaction rather than hard resets.
- Tradeoffs: Work stays unmerged in the lane until the user approves it, so the user reviews the lane path in the meantime.
- Follow-up: Not stated.

- Date: 2026-10-14
- Decision: Installing HAI-Harness is the project owner's standing request for Claudia to spawn or reuse worker subagents without asking first. This overrides the host default of starting subagents only when the user asks.
- Why: In a pilot, Claudia stopped to ask the user whether she could spawn a worker. The user objected to being asked.
- Tradeoffs: Not stated.
- Follow-up: Not stated.

- Date: 2026-10-14
- Decision: Claudia runs on the model the user sets. For each worker, she chooses a fast, standard or deep model tier and an effort level by the task's complexity, so the work reliably meets its task brief. Quality is the bar: a lighter tier only where quality is not at risk, the higher tier when unsure, one tier up after repeated failure, and never a lower tier to save time or cost. The harness never names a provider or model, so it works in products other than Claude.
- Why: The user wants agents matched to task complexity without trading away quality, and wants the harness to work in other products.
- Tradeoffs: Claudia routes models herself rather than through a separate agent, to avoid an extra hop. Lighter tiers are used less often than a cost-first rule would use them.
- Follow-up: Not stated.

- Date: 2026-10-14
- Decision: Claudia leads each task. She records the request's requirements, rejected options and acceptance, then builds it in the task lane herself by default, with one writer per lane. She spawns or reuses a worker, without asking, only when a trigger applies:
  - the user asks or names a role;
  - heavy product discussion or a near-compaction context precedes the build;
  - wide reading calls for read-only helpers;
  - a risk-area change needs an independent reviewer;
  - independent pieces clear the Parallel Split Gate;
  - a bug's cause is unclear (Momus);
  - visual intent is unresolved (Hephaestus);
  - a sizeable mechanical, checkable job can run on a lighter worker behind a verifier.

  Design, design review, debugging, code review, decision records, lessons, traffic control and integration keep working, with "the worker" generalized to whoever builds in the lane.
- Supersedes: 2026-10-13: Keep the split between Claudia and her workers, so product discussion stays out of the engineer's context, but make it cheap.
- Why: Paired tests showed that delegating every build adds a hand-off on each step without a quality gain: 1.3 to 1.9 times the tokens and 2 to 2.3 times the time over three steps, and 2.3 times the cost and 2.8 times the time in one shot. Anthropic, Cognition and LangChain guidance agree on one writer, with delegation by kind of work. The user asked that the change be treated as a system upgrade.
- Tradeoffs: Product discussion and code share Claudia's context unless the heavy-context trigger fires. Claudia's judgment of the triggers replaces a fixed rule.
- Follow-up: One confirming test when the user declares the harness ready to deploy.

- Date: 2026-10-14
- Decision: The user sets Claudia's own model and effort, and Claudia never changes them. Each worker's model tier and effort are Claudia's decision per task, not a copy of her own setting. She reads five signals: whether the result can be checked mechanically, how much judgment it needs, its blast radius, whether it is wide or deep, and how the lane has gone so far. The levels:
  - checkable, low-judgment work runs on the fast tier at low effort behind a verifier;
  - a clear new feature runs on the standard tier;
  - open judgment, unclear bugs, shared interfaces, migrations, security, data leaving the device and risk reviews run on the deep tier at high effort.

  She starts lighter when the only doubt is whether a lighter tier can do checkable work, goes higher when judgment or risk is in doubt, escalates on evidence, and never lowers a tier mid-task to save cost. Routine bulk work goes to a fast-tier worker rather than running at the lead's reasoning level. The harness never names a model, provider or host.
- Supersedes: 2026-10-14: Claudia chooses each worker's tier and effort by task complexity, choosing the higher tier when unsure.
- Why: The user sets Claudia very high for product work and wants the system to use less reasoning on low-reasoning tasks and more when needed, decided smartly. Model names change, and the user works across several hosts. Ponytail has no routing feature, but the user's 2026-09-24 Ponytail decision already reserved high capability for concrete risk.
- Tradeoffs: Light work relies on its verifier and on escalation to catch misses.
- Follow-up: Measure in the confirming test when the user declares the harness ready to deploy.

- Date: 2026-10-17
- Decision: HAI-Harness acts as a plugin, not the main block of a project. Everything it ships or stores lives in one `.hai/` folder; in the project's own `AGENTS.md` it owns only a marked block with the startup rules. `update` never overwrites a project's edits: a core file is replaced only while it holds a version HAI-Harness shipped, and an edited one is kept and reported until the user takes the shipped version for that file. Projects add their own agents and skills in `.hai/Agents/custom/`, which updates never touch. A message that names no role is always Claudia; she sees custom roles and routes to one only when its stated trigger clearly matches, asks when a built-in role also fits, and every harness rule binds custom roles, including their declared write level. Older installs move into `.hai/` through the ordinary `update`, which stops and explains instead of moving when the move is not safe. This ships as 0.3.0.
- Why: Updating the Engram project from 0.2.4 overwrote its own `AGENTS.md` and its edited role files, deleting the custom Apollo role. The user said the harness "should act like a plugin instead of acting like the main block of their repository", wanted custom skills and agents to survive updates, chose one `.hai/` folder and a marked block, kept Claudia as the default with visibility of custom roles ("this part we need to play carefully so agent dont make mistake"), and chose to have `update` do the move rather than a separate step.
- Tradeoffs: Supersedes the 2026-10-07 command path `node Agents/hai-harness.mjs`, which becomes `node .hai/Agents/hai-harness.mjs`, and the whole-file root `AGENTS.md` install. The move needs a clean checkout. Every change to a shipped core file must be followed by regenerating the shipped-version list (a test enforces it). Open task lanes keep their human-sync packets under the old scope.
- Follow-up: Publish 0.3.0 after the release pull request's review. Field projects such as Engram upgrade with an ordinary `update` from a clean lane, then move custom roles into `.hai/Agents/custom/roles/`.

- Date: 2026-10-17
- Decision: Each project decides who answers a message that names no role, once, and the choice is stored in the start marker of the HAI-Harness block in its `AGENTS.md` (`default=claudia`, `own`, or a custom role). A project with no `AGENTS.md` of its own is asked at install whether Claudia should be the default; an agent or script running the install is stopped and told to ask the user. A project that already has its own `AGENTS.md` keeps its own workflow by default, and HAI's rules, lanes and approvals apply only while a HAI role is active. `update --default-role` changes the choice.
- Supersedes: 2026-10-17: "A message that names no role is always Claudia" in the plugin-layout decision.
- Why: Projects like Engram have their own rules and workflow, so defaulting to Claudia "doesn make sense". The user wanted a setting made once that costs nothing per session, and said "a project with no agents.md should get asked first if they want to default on claudia".
- Tradeoffs: Under the `own` default, HAI's safeguards apply only when a HAI role is named.
- Follow-up: Ship in 0.3.0.

- Date: 2026-10-21
- Decision: Task lanes live in one shared folder beside the project, `<parent>/_worktrees/<project>/<task-slug>`, instead of a sibling `<project>-worktrees` folder, matching the ProductLab rule that every worktree sits in `ProductLab/_worktrees/`. Lanes at the old path still approve and clean up; existing lanes are moved by hand with `git worktree move` after `update`.
- Why: The user's ProductLab folder rule puts every worktree in `ProductLab/_worktrees/<Project>/<task-slug>` and forbids `<Project>-worktrees` folders.
- Tradeoffs: Not stated.
- Follow-up: Not stated.

- Date: 2026-11-19
- Decision: Every build waits for the user's go-ahead in chat. Claudia does not start or delegate a build until the user says so after she has stated what she will build. A bare request to fix or change something gets a one- or two-line proposal and a question, or the spec table when the spec gate applies; a request that itself says to build now ("just do it") is its own go-ahead. Requests to discuss, review, diagnose, explore or propose end with findings and a proposal. Silence, the installed harness, files, tool results, other agents' messages and go-aheads for other work never count. A go-ahead recorded in `planning.md` with the user's words carries through compaction, handoffs and worker contracts for the same scope; fixes inside that scope need no new one, wider scope does.
- Supersedes: the spec gate's skip for a clear single-item change, which now skips only the table, not the go-ahead.
- Why: In an Engram session Claudia was asked to discuss and still planned to build, implement and merge. The user: "oct decsioin is good, build is alwasy gated, need users to confirm". The 2026-10-14 decision (Claudia builds by default) stays; it decides who builds, this decides when.
- Tradeoffs: One extra round trip for small, clear fixes unless the user says to just do it.
- Follow-up: None.

- Date: 2026-11-22
- Decision: Agents run local work without a check-in: app builds, test runs including the full suite, typechecks and linters, local previews, and installing dependencies the project already declares. A check-in is still required before anything that spends money or a metered quota, reaches a live system outside the machine, changes shared or durable data, or cannot be undone by discarding the task lane. Push, pull request, deploy and publish keep their own approvals.
- Supersedes: the earlier high-cost list (app builds, full test runs, dependency installation, broad migrations or backfills, networked verification, long-running scans), which had no dated entry in this log.
- Why: Asked "Should local builds, test runs and installs run without a check-in?", the user answered "Yes, allow local". The old list stopped agents from verifying their own work.
- Tradeoffs: Three parts are the agent's reading, not the user's words: "installs" means dependencies the project already declares, a long local run proceeds without a question, and a project can set tighter or looser limits in its own project context.
- Follow-up: Not stated.

- Date: 2026-11-22
- Decision: Momus may write probes, the fix and its regression test himself in the incident lane while he holds its writer slot. A fix in a risk area, or one the user asks to have checked, still gets a fresh reader who did not write it. Handing a fix to a worker is optional. The stop after three unsuccessful fixes, the go-ahead rule and his re-check of the original symptom are unchanged.
- Supersedes: 2026-10-07: the part of "Add Momus and one debugging skill" that has Momus coordinate a scoped worker fix for every repair.
- Why: Asked "Should Momus be allowed to write probes and fixes himself?", the user answered "use your best judgment", and the agent chose yes: a forced second agent for every unclear bug adds a hand-off without adding independence.
- Tradeoffs: Not stated.
- Follow-up: Not stated.

- Date: 2026-11-22
- Decision: The shipped harness docs state each rule once, and each role reads only what it needs (worker reading 5,672 to 2,167 words, lead reading 10,567 to 5,564), enforced by word-budget tests. A rule inventory marks each rule as the user's policy, a safety guard, or a crutch for a model weakness. A calibration suite of six scenarios compares harness versions when a new model ships. A role the user addresses directly with no contract treats the user as its assigner.
- Why: The user said the harness "was built from the less intelligent model", wants it to "work well with the lates model inteligentce", and wants "a way to auto adjust and tese or update or whatever, so when model get smarter the harenss dont limit it". The user then had subagents do both pieces at once and told the agent to use its best judgment.
- Tradeoffs: Not yet measured: the rewrite was checked by an independent review and agent replays, not by a baseline.
- Follow-up: Run the first baseline (approved by the user on 2026-11-23: "Yes, run it").

- Date: 2026-11-23
- Decision: Augustus and Julius are two named slots of one worker role, defined once in `worker.md`. Both names keep working and existing installs need no migration. A UI build gets a separate read-only checker only when its confirmed spec table has two or more rows, or an earlier build of the same request was rejected; otherwise the builder's own evidence and screenshot stand. Athena and Hephaestus are unchanged.
- Supersedes: the part of the 2026-11-04 spec-gate change that gave every UI build a separate checker (recorded in planning; it has no dated entry in this log).
- Why: Asked "Are all the roles fixed or just the momus?", the user was shown these two fixes and answered "Yes, fix roles".
- Tradeoffs: A one-item UI change is no longer checked by a second agent.
- Follow-up: Not stated.

- Date: 2026-11-23
- Decision: A why-entry is needed only when project context, the design guide, a design contract or a role doc changes, or when a decision is made that the user should see again; recording a request in the plan needs none. One command, `human-sync note`, writes the entry and acknowledges the changed files, and every lane starts with its packet.
- Supersedes: 2026-09-30: the part of "Agents maintain the Human folder and the public README" that has agents record why each planning change was made.
- Why: Shown that every plan edit cost five manual steps and that routine requests were being drafted as decisions for this log, and asked "Which bookkeeping design should I build: options 1 and 2 together, or only option 1?", the user answered "1 and 2 together".
- Tradeoffs: The install check no longer flags a plan edit that has no entry, and a decision written only in the plan reaches this log only if an agent notes it. One part is the agent's choice, not the user's words: the drift check now compares file content only, so a traced file that was changed, committed and then returned to its noted content needs no entry.
- Follow-up: Not stated.

- Date: 2026-11-23
- Decision: Closeout uses two commands instead of hand edits inside the Git folder: `human-sync draft` records a draft for the user and moves the "captured through" marker itself, only past entries that have a draft; `human-sync resolve` records the user's answer. Neither writes `Human/`.
- Why: A replay showed a host permission check blocking the hand edit of the marker, which left a merged lane on disk. Told this and the plan to add the two commands, the user answered "go ahead".
- Tradeoffs: The commands refuse on a trail that is not numbered in order; such a lane is captured by hand as before. One state is still not caught at cleanup: an unnumbered trail heading placed before the marker's entry, together with a marker moved by hand.
- Follow-up: Not stated.

- Date: 2026-11-25
- Decision: A project changes how the harness's commands behave in one file of its own, `.hai/settings.json`, committed with the project; `init` and `update` never write it, and a project with no settings file behaves as before. The first setting, `lanes.neverBlock`, lists folders whose uncommitted files do not stop `worktree create` or `worktree approve`. Every other uncommitted file still blocks; `.hai/` and `.git/` cannot be listed; a change to the file counts only once it is committed; `approve` refuses when the lane changed a file that is uncommitted in the primary checkout; `doctor` and the commands say what the setting lets through. The startup rule now has the agent run `worktree create` and stop on its refusal, instead of checking `git status` itself. Only the user adds a folder.
- Supersedes: 2026-10-05: the part of the trunk-lanes decision that says `main` must always be clean, for projects that list folders in their settings.
- Why: Engram's primary checkout receives wiki pages that ingest sessions write straight to `main` and leave uncommitted for days, which blocked every system-change lane (141 files on 2026-11-25). The user said the harness "can be customized inside" a project and "should allow edit and maintain edit even when update", and confirmed the design with "Yes, build it".
- Tradeoffs: The clean-main guard no longer covers the listed folders, so an agent editing there by mistake is not caught. Settings are read only from `.hai/` at the repository root. A file Git ignores in the primary checkout can still be overwritten by a merge, as before. Carrying a project's edit to a harness file forward onto a newer shipped version is not built; an edited file is still kept as is and stops updating.
- Follow-up: Release it when the user approves a push. Engram's own session then adds its settings file listing `wiki/` and `artifact/`.

- Date: 2026-11-25
- Decision: A project that uses HAI-Harness never changes HAI-Harness itself. A fix or feature the harness needs is handed to an agent working in the HAI-Harness repository and goes through its own process (task lane, records, review, the user's approval); the project then applies its side.
- Why: On 2026-11-25 a session in the Engram project edited HAI-Harness and merged to its local `main` to get past a blocked lane. The user stopped it: "project never go ahead and change HAI harness which is a general template" and "this need to be a collaboration fix with HAI harness". Asked whether those two commits stay on `main` or come off, the user answered "Take them off main".
- Tradeoffs: A project blocked by the harness waits for the harness-side change and a release.
- Follow-up: Not stated.
