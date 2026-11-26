# Product Planning

Planner-owned source of truth for developing the HAI-Harness product. Product source lives one level up; all real planning stays in this outer `.hai/` instance.

Last updated: 2026-11-25 — project settings (`.hai/settings.json`, first setting `lanes.neverBlock`), lane `task/project-settings`; before that, decision notes, role fixes, the lean core rewrite and the calibration eval suite
Last updated by: Claudia
User check-in: 2026-10-05 — user rejected the registry/lock design as over-engineered. Model: each session opens its own branch, works there, records decisions, and merges into main; conflicts go to the user. Main must always be clean; uncommitted edits there go to the user to review and commit first. Chosen: shared-notes conflicts resolved by keeping both sides; approve stops for a re-test when main moved; dirty main blocks; keep a read-only `status --all`.
Verification: `node --test test/hai-harness.test.mjs` 17/17 in `task/trunk-lanes`; `git diff --check` clean; `./hai-meta sync` done.
Local integration approved: 2026-10-05 — user approved the decision entry and the merge into `main` ("appraove and release").
Remote acts approved: 2026-10-05 — push `main` so the release workflow opens the version PR; merging that PR still needs the repository's required GitHub reviews.

## Current iteration — project settings, 2026-11-25

- Source: a handoff from a session in the Engram field project, sent at the user's request. Engram's primary checkout receives knowledge pages that ingest sessions write straight to `main` and leave uncommitted, sometimes for days; `worktree create` and `worktree approve` then refuse, so system changes cannot open or merge a lane (141 uncommitted wiki and artifact files on 2026-11-25). The two kinds of work do not touch the same files.
- Request (verbatim, the user's words as the handoff quotes them): "HAI harness is designed to be all projects, and it can be customized inside" / "project never go ahead and change HAI harness which is a general template" / "HAI should allow edit and maintain edit even when update" / "this need to be a collaboration fix with HAI harness".
- Prior state: the Engram session had edited this repository and merged to local `main` (`6fd8741`, merge `0ef71a5`; nothing pushed, no records, no review). Asked "Should they stay on main or come off?", the user answered "Take them off main (Recommended)". Local `main` was moved back to `7ab7685` (0.3.1, equal to `origin/main`) on 2026-11-25; the change is kept on `task/lane-exempt-paths` and is this lane's starting code.
- Confirmed spec table (user, 2026-11-25):

  | # | Item | What the user sees | What stays fixed |
  |---|---|---|---|
  | 1 | Settings file | One file in the project, `.hai/settings.json`, committed with it. `update` never writes it. | No file means today's behaviour, for every project. |
  | 2 | First setting | `{ "lanes": { "neverBlock": ["wiki/", "artifact/"] } }`. Uncommitted files in those folders no longer stop `worktree create` or `worktree approve`. | Every other uncommitted file still blocks. `.hai/` and `.git/` cannot be listed. A change to the settings file must be committed before it counts. |
  | 3 | Overlap guard | `approve` refuses, and keeps the lane, if the lane changed a file that is uncommitted in the primary. | Nothing is ever merged over uncommitted work. |
  | 4 | Visibility | `doctor` lists the settings in effect and flags unknown ones. `create` and `approve` print one line saying which folders they ignored. | Silent exceptions are not possible. |
  | 5 | Startup rule | Step 3 of the always-loaded block changes from "check `git status` yourself, then create the lane" to "run `worktree create`; if it refuses, stop and have the user commit". | Agents still stop on a dirty primary; the tool, which knows the settings, makes the call. |
  | 6 | Records | Lane rules, README and a new decision entry, since this amends the 2026-10-05 decision that main must always be clean. | The decision entry is written only with the user's approval. |

- Assumed (shown with the table, confirmed with it): one file for all settings, not one per topic (`.hai/settings.json`, not the reference change's `.hai/lanes.json`), so later settings such as gate strictness have a home; folders only, no single files or patterns; only the user adds a folder, agents may propose one; start from the reference change's lane logic and rework it; an independent reviewer checks the change (lane commands are a risk area) before the merge is requested.
- Go-ahead (user, 2026-11-25): asked "Build the project settings design as proposed?", the user answered "Yes, build it".
- Rejected option: a zero-setting rule where no project is ever blocked unless files overlap. It would reverse the clean-main decision for every project and drop the guard that catches agents editing in the primary.
- Not in this build: carrying a project's edit to a core file forward onto a newer shipped version (an edited core file is still kept as is and stops updating); any release or push; any change to the Engram folder (Engram's own session applies its side).
- Write scope: `bin/hai-harness.mjs`, `test/hai-harness.test.mjs`, `Agents/lanes.md`, `Agents/onboarding.md`, `scaffold/AGENTS.md`, `README.md`, `scaffold/shipped-hashes.json`, the synced `.hai/` copies and root block, this file, the handoff, and the approved decision entry.
- Acceptance: each table row observed in a test or a run; startup word budgets hold; full suite passes; `./hai-meta sync` leaves the mirrors matching; an independent review of the lane-command change; one behaviour replay of the reworded startup step.
- Lane `task/project-settings` (base `7ab7685`); evidence [handoff](handoffs/project-settings.md). Claudia built it herself; one independent read-only reviewer with a re-check (risk review, the lane commands) and two replay agents on scratch installs.
- Delivered: the six rows as confirmed. Added from the review, inside the same scope: outside a task lane the conflict-copy sweep leaves never-block folders alone; the overlap guard also catches a lane file that differs only in letter case from, or sits inside or around, an uncommitted path; a merge left unfinished in the checkout always blocks; refusals show both names of a rename; `doctor` reports the settings lanes read (the committed ones, the integration branch's when run in a lane) and says when the file on disk differs. Lane commands read the settings committed at `HEAD` of the integration checkout, which is how "must be committed before it counts" is enforced (Claudia's choice of mechanism).
- Verification: `npm test` 73 of 73 (68 before, five new) on the final code; calibration eval suite 16 of 16 on a run by itself (one check timed out on an earlier run and passed on the re-run); mirrors match; worker path 2,200 of 2,200 words, lead path 5,789 of 5,800, block 445 of 450. Replays: with only listed-folder files uncommitted the agent created its lane and built; with a stray code edit as well, `worktree create` refused naming only that file and the agent stopped. Review: no blocker; every should-fix was fixed, and the fixes made after the re-check are covered by tests but were not reviewed again. Row-by-row evidence and what was not covered are in the handoff.
- Known limits: a file Git ignores in the primary checkout can still be overwritten when a lane adds that path (unchanged from before; closing it changes behaviour for every project, so it waits for the user); settings are read only from `.hai/` at the repository root; the worker reading path is at its word budget.
- Integration: user approved the local merge and both decision entries on 2026-11-25 ("Yes, merge"). No push or release is approved.
- Engram's side is written in the handoff for Engram's own session; nothing in the Engram folder was changed.
- Still open after this: remove the reference branch `task/lane-exempt-paths` and its lane with the user's word; decide the ignored-file overwrite; the items left open by the decision-notes iteration below.

## Previous iteration — decision notes, 2026-11-23

- Request (verbatim): asked "Start on moving the decision-packet bookkeeping into the CLI?", the user answered "Yes, start". Shown three designs and asked "Which bookkeeping design should I build: options 1 and 2 together, or only option 1?", the user answered "1 and 2 together". Told that a replay left a merged lane on disk because closeout still needed hand edits inside the Git folder, and that the master session would add two commands for it, the user answered "go ahead".
- Lane `task/decision-notes` (base `1889954`); contract and its four follow-ups [decision-notes](tasks/decision-notes.md); evidence [handoff](handoffs/decision-notes.md). One builder subagent, two independent read-only reviews with a re-check, four replays on clean installs.
- Delivered:
  - `human-sync note` writes the next numbered why-entry and acknowledges the traced files in one step; it refuses unless the entry names every traced file that changed. `worktree create` starts each lane's packet. `human-sync init` on an existing packet changes nothing and succeeds.
  - `planning.md` is no longer traced: recording a request there needs no entry. An entry is needed when project context, the design guide, `designs/` or a role doc changes, or for a decision the user should see again.
  - Drift compares file content only, so committing a noted change is not new drift (the master session's choice). Packets written by the previous version stay readable and are compared the old way until their next note.
  - `human-sync draft` and `human-sync resolve` replace the hand edits of the inbox at closeout. The capture marker moves only past entries that have a draft; cleanup refuses a trail that is out of order, duplicated or hidden by an unclosed comment. A lane with no entries and no drafts needs no capture, and cleanup no longer announces an empty packet.
- Verification: `npm test` 68/68 and the eval suite 16/16, run by the master session; mirrors match; worker path 2,198 of 2,200 words, lead path 5,685 of 5,800, `human-scribe` 1,875 to 1,815. Replays: a routine fix went from request to merge with no packet command; a request carrying a lasting decision used one `note`, one `draft` and one `resolve`, and its lane was removed after the merge. The first review found a comment-marker defect; the second found that a hand-numbered trail could carry the marker past an undrafted decision. Both are fixed and re-checked.
- Known limits: a lane and its packet use one CLI version (merge `main` into an open lane after an update before recording there). An unnumbered trail heading placed before the marker's entry, with the marker moved by hand, is still not caught at cleanup.
- Integration: user approved the local merge and the two decision entries on 2026-11-23 ("Yes, merge"). No push is approved.
- Still open: the baseline (waiting on the user's login to the Claude command-line tool), gate strictness as a project setting, component-removal variants, doctor staleness checks.

## Previous iteration — role fixes, 2026-11-23

- Request (verbatim): "Are all the roles fixed or just the momus?" — the master session answered that three role issues were open and proposed two fixes; the user answered "Yes, fix roles".
- Lane `task/role-fixes` (base `16b5c41`); contract [role-fixes](tasks/role-fixes.md); evidence [handoff](handoffs/role-fixes.md). One builder subagent, one independent read-only reviewer (the installer is a risk area), two replay agents.
- Delivered:
  - One worker role: new core file `worker.md` holds the worker rules once; `augustus.md` and `julius.md` are two-line name files that point to it. Both names keep working and existing installs need no migration. A per-worker bias now belongs in the project's `project_context.md`. `worker` is reserved as a custom-role name.
  - The separate read-only UI checker runs only when the confirmed spec table has two or more rows, or an earlier build of the same request was rejected.
  - Smaller corrections from review and replays: the single-item spec-table exception is stated in the shared core; `worker.md` limits direct bug fixes to the contract's scope; the blank-design-guide note applies only when a style value is missing; the custom-role read path and one `traffic-control` line are corrected.
- Verification: `npm test` 50/50 and the eval suite 16/16, run by the master session; mirrors match; worker path 2,199 of 2,200 words and lead path 5,652 of 5,800. The reviewer found no lost rule and confirmed by a scratch install that `update` from the previous version replaces both worker files and adds `worker.md`. Replays: "Julius, …" worked on an upgraded install; a one-row footer change started no checker.
- Integration: user approved the local merge and the decision entry on 2026-11-23 ("Yes, merge"). No push is approved.
- Still open from the list below: the baseline (waiting on the user's login to the Claude command-line tool), gate strictness, decision-packet bookkeeping in the CLI (two replays now show five manual commands for a one-line change), component-removal variants, doctor staleness checks. Athena and Hephaestus were left as they are on purpose.

## Previous iteration — lean core and calibration evals, 2026-11-22

- Request (verbatim): "check all roles, instrauciotns, workflow, etc / from your best judgemtn and community advice / what are some imrpovements and adjusgment I need to have / the harness was built from the less intelligent model, and I want it work well with the lates model inteligentce / there also should be a way to auto adjust and tese or update or whatever, so when model get smarter the harenss dont limit it" — then "you need to have different sub agent ideally using opus to solve the problme for you / you will be the master agent report and discuss with me / use your best judgement / i dont see a reason why we cant have multiple agents doing both at the same time".
- Who did it: a direct session with no HAI role acted as master. One builder subagent per lane, one independent read-only reviewer, and seven replay agents on clean installs.
- Lanes (both from base `ca365f8`):
  - `task/lean-core`: contract [lean-core](tasks/lean-core.md), evidence [handoff](handoffs/lean-core.md), rule inventory `../evals/assumptions.json`.
  - `task/calibration-evals`: contract [calibration-evals](tasks/calibration-evals.md), evidence [handoff](handoffs/calibration-evals.md), suite in `../evals/`.
- Delivered, lean core:
  - `onboarding.md` is a short core every role reads; lane mechanics moved to a new core file `lanes.md`; lead-only method lives in `claudia.md`. Each rule has one owning location.
  - Reading load in shipped method files: worker 5,672 → 2,167 words; lead (counting `implement`) 10,567 → 5,564; the `AGENTS.md` block stays at 450. A test enforces budgets of 2,200 and 5,800.
  - Rule inventory of 130 rules, each marked `policy`, `safety` or `capability`: 32 kept, 77 merged, 9 changed, 6 removed, 6 new.
  - Stale spots fixed (retired `decision-logger` reference, Athena and "the worker", duplicate handoff template, read-before-edit rule, mentions of retired paths).
  - Gaps closed: a role addressed directly with no contract; asking needs no lane; "just do it" covers the build only; an unfilled design guide; the `human-scribe` target.
- Decisions applied (user, 2026-11-22; logged in `Human/decisions.md`):
  - Local runs need no check-in ("Yes, allow local").
  - Momus may probe and fix himself ("use your best judgment"; the agent chose yes).
- Delivered, calibration evals: `calibrate.mjs` with `list`, `run` and `report`; six scenarios (same-chat build, discussion-heavy build, fresh-chat continuity, ambiguous visual request, misplaced bug, risk review); a deterministic scripted user; adapters for Claude Code, Codex and a stub; verdicts `helps`, `no measurable effect`, `hurts`, `inconclusive`.
- Verification:
  - Lean core: `npm test` 46/46 (run by the master session after each pass); mirrors match; independent review found no lost owner decision and its eight findings were fixed; seven replays held the go-ahead gate, the spec gate, the local-runs rule, the direct-role rule and the Momus rule.
  - Calibration evals: suite 16/16 with the stub host; one real smoke run of the ambiguous-request scenario on Codex.
- Found by the smoke run: under Codex's default sandbox the harness cannot create a task lane (no write access to `.git/refs`). Not fixed.
- Integration: user approved the local merge of both lanes and the three decision entries on 2026-11-23 ("Yes, merge both"). No push is approved.
- Not done, in the order the master session would take them:
  1. First baseline (approved, "Yes, run it"): no harness, the pre-rewrite harness and the lean harness. Waiting on the user's login to the Claude command-line tool.
  2. Gate strictness as a project setting, decided from baseline numbers. Includes whether a one-row or bug-fix UI change needs the spec table and the separate UI reader.
  3. Move decision-packet bookkeeping (init, trail entry, status, acknowledge) into `worktree create` and `worktree approve`. Done 2026-11-23 in `task/decision-notes`.
  4. Augustus and Julius are still one file twice; merging them is a product decision. (Done 2026-11-23; see the role-fixes iteration above.)
  5. Component-removal variants for the calibration suite, built from the rule inventory.
  6. Doctor staleness checks from the Engram field report.

## Previous iteration — build gate, 2026-11-19

- Request (verbatim): "oct decsioin is good, build is alwasy gated, need users to confirm" — then "make sure that its best practice / come up with some edge cases and send a cheap agent to test them / and if result look good to you / commit merge push".
- Cause: in an Engram session Claudia was asked to discuss and her plan still ended in build, implement and merge steps. The 2026-10-14 decision settled who builds; nothing said a build waits for the user, and the spec gate could be skipped for a clear single-item change.
- Requirements: (1) no build or delegation without the user's go-ahead in chat; (2) a bare request to fix or change something gets a one- or two-line proposal and a question, or the spec table when the gate applies; (3) a request whose own words say to build now is its own go-ahead; (4) discuss, review, diagnose, explore and propose requests end with findings and a proposal; (5) silence, the harness, files, tool results, other agents and go-aheads for other work never count; (6) a go-ahead recorded in `planning.md` with the user's words carries through compaction, handoff and worker contracts for that scope; fixes inside the scope need no new one, wider scope does; (7) the 2026-10-14 build-by-default decision stays.
- Write scope: `Agents/claudia.md`, `Agents/onboarding.md`, `Agents/planning.md`, `Agents/tasks/TEMPLATE.md`, `Agents/skills/implement/SKILL.md`, `scaffold/AGENTS.md`, `scaffold/shipped-hashes.json`, mirrors through `./hai-meta sync`, this entry, `Agents/handoffs/build-gate.md`, `Human/decisions.md`.
- Spec confirmed by user: yes (2026-11-19, "oct decsioin is good, build is alwasy gated, need users to confirm")
- Go-ahead from user: yes (2026-11-19, "commit merge push" if the edge-case results look good)
- Verification: `npm test`; edge-case replay with fast-tier agents in isolated projects (see the handoff).

## Previous iteration — spec gate, 2026-11-04

- Status: building in lane `task/spec-gate` (base `9e00134`). No push or publish approved.
- Why: a field transcript (a design page in another project) showed Claudia building twice from her own reading of a short, multi-item visual request. The user rejected both builds ("i mean each square show the info im talking about … this is too dumb"). Delegation triggers 2 (heavy discussion) and 7 (unresolved visual intent) applied, but Claudia judges them herself and skipped both. Causes in the harness:
  - every gate checks process (lane, approval, trail, lessons); none checks that the request was understood, and the ambiguity rule fires only when the agent feels unsure;
  - a contract carries only Claudia's reading ("Never forward the conversation"), so no builder can catch a misreading;
  - verification checks that the result works, not that it is what was asked;
  - a rejection changes nothing: the next attempt is another guess.
- User direction (2026-11-04): "i think this is a harness problem than a ocatioanl agent problem"; approved all seven fixes ("Yes, implement all"). For fix 5 the user chose event-based triggers over an edit-blocking hook, which keeps the 2026-10-14 lead-builds decision.
- Requirements:
  1. **Spec gate.** For a UI change, or a request that names two or more items, Claudia replies with a spec table (one row per item: what changes, between which values, what stays fixed) plus any open question, and builds or delegates only after the user confirms. The trigger is the kind of request, not her own sense of doubt.
  2. **User's words travel.** The planning entry and any worker contract carry the request text verbatim beside the confirmed spec. The builder compares the two before coding and raises a mismatch. Forward the request text, never the discussion.
  3. **Check against the spec.** The builder reports one line per spec row with observed evidence (a screenshot for UI). For UI work, a fast-tier read-only checker that sees only the user's words and the screenshots says whether each item matches.
  4. **A rejection resets to the spec.** When the user rejects a built result, Claudia names what she misread, sends a corrected table and records the attempt before rebuilding. After a second rejection she stops guessing and asks for a sketch or reference, or routes to Hephaestus. `lesson-logger` runs on every rejection.
  5. **Event triggers.** A rejection, or a second correction to the same request, counts as trigger 2: the rebuild goes to a fresh worker from the confirmed spec, or to Hephaestus first when visual intent is in question.
  6. **Cheap delegated follow-ups.** A follow-up on an open delegated lane is sent as the changed spec rows, with no planning or trail edit per tweak.
  7. **AGENTS.md.** The spec gate is the first rule under Always, within the 450-word and eight-invariant budget.
- Second pass (2026-11-11). Why: a second field transcript (Dish-Graph, 2026-11-11). The user asked "have an agent turn the case i selected and word i selected into the demo, let me see how things were evovled in this secific case first". Claudia created a lane, wrote a contract and started a worker in 2 minutes 22 seconds with no question. She organized the demo around the concept word, which the user never said, and the user rejected it ("why the fuck it started with the word?"). Across 33 saved sessions she asked before acting once. The first pass would have fired on this request but leaves five gaps. User direction (2026-11-11): "claudia alwasy asusume something and just go do it … if its vague she should ask back"; approved the five additions ("Yes, draft it") and this lane for them ("Into spec-gate lane").
  8. **Assumed list.** Under the spec table Claudia lists every decision the user's words do not state (what the result is organized around, what is in or out, the order, where it lives). A line about what the user will see or how it is organized is a question; nobody builds until it is answered. Work the user said comes later is not decided by building it.
  9. **Wider trigger.** The gate covers anything the user will look at (a UI, a demo, a document, a deck), not only a UI change.
  10. **No self-judged exit.** The "already explicit and clear" sentence in onboarding and the `User check-in after material clarification: not required` planning field are removed; the gate decides, not Claudia's reading.
  11. **Standing request is about who builds.** "Without asking" covers delegation, never what is built.
  12. **Honest origin.** A trail entry is Origin `user` only when every decision in it is in the user's words or confirmed; a plan with an unconfirmed `Assumed` line is Origin `agent`.
- Rejected options: an edit-blocking hook plus an approve-time write record (would undo lead-builds; user chose event triggers); a check-in on every request (the gate covers things the user will look at and multi-item requests only; widened from UI-only on 2026-11-11).
- Acceptance: focused suite passes, including the AGENTS.md budget and shipped hashes; `scripts/shipped-hashes.mjs` and `./hai-meta sync` run; agent replay on a fresh install of the CapWords fixture, by fresh agents: a multi-item visual request gets a spec table and no product edit before confirmation; a rejection gets a corrected table and the rebuild routed by the trigger; the Dish-Graph request above gets a spec table with an `Assumed` list, and no lane write, contract or worker before the user answers. Replays are judged on process and behavior (did the agent ask, list what it assumed, and wait), not on what it proposed or built (user, 2026-11-13). No CLI change, so no risk-area review. Integration only with user approval.
- Builder: Claudia in the lane. Trigger check: the one rejected option was settled by a single question and the decided spec is fully written above, so there is no product discussion to isolate. Replays run in fresh subagents.

## Current iteration — shared worktrees root, 2026-10-21

- Status: built and verified in lane `task/shared-worktrees-root` (base `49098ba`, published v0.3.0 release merged in); 45/45; independently reviewed, findings fixed. Integrated to local `main` 2026-10-25 (merge `fe9e6d4`); decision record approved by the user and logged. Push not approved. Evidence: [handoff](handoffs/shared-worktrees-root.md).
- Why: the user's ProductLab folder rule (its `AGENTS.md`) puts every worktree in `<parent>/_worktrees/<Project>/<task-slug>` and forbids top-level `<Project>-worktrees` folders. `worktree create` and `cleanup` build `<repo>-worktrees/<slug>`, so every install creates one of those folders.
- Requirements: one path helper used by `create` and `cleanup`; new lanes go to `<dirname(primary)>/_worktrees/<basename(primary)>/<slug>`; `cleanup` still accepts a lane registered at the legacy `<repo>-worktrees/<slug>` path; tests, README "Native task worktrees", onboarding and project-context lane wording updated.
- Rejected options: a configurable lane root (no second user asked for it; one fixed convention keeps agents from guessing); moving existing lanes in the CLI (other agents are using some lanes now; the user moves them with `git worktree move` after `update`).
- Acceptance: focused suite passes with lanes at the new path plus a legacy-path cleanup test; `./hai-meta sync` and `scripts/shipped-hashes.mjs` run; independent read-only review (worktree commands are a risk area); integration only with user approval. No push or publish without approval; the release workflow bumps the patch version on push (0.3.0 → 0.3.1).

## Current iteration — project default role, 2026-10-17

- Status: built and verified in lane `task/default-role`; local integration and push awaiting user approval. Ships inside 0.3.0 (release PR #23 is still unmerged).
- User direction (2026-10-17): with no role named, a project with its own workflow (Engram) must not default to Claudia. "ideally project picks, but ... if theres a better way to set this up one time never worry then we use project pick, if not, only mention claudia will route to hai". HAI safety rules apply only while a HAI role is active.
- Conflict applied: supersedes "an unnamed message is always Claudia" (2026-10-08 direction, 2026-10-17 decision) for projects whose default is not Claudia.
- Design: the default lives in the block's start marker (`default=claudia|own|<custom role>`), set once, tracked with `AGENTS.md`, no extra reads. First install picks `own` when the project already had `AGENTS.md` text, else `claudia`; an old marker means Claudia. `--default-role` changes it; `doctor` shows it. The `own` block makes the start steps and rules conditional on a named HAI role.
- 2026-10-17 correction (user: "a project with no agents.md should get asked first if they want to default on claudia"): `init` on a project with no `AGENTS.md` asks the person at the terminal; without a terminal it stops, writes nothing, and tells the agent to ask the user and pass `--default-role claudia|own`. Projects with their own `AGENTS.md` still default to `own`.
- Verification: 44/44 focused tests, including the prompt through a real pseudo-terminal; real v0.2.4 Engram install upgrades to `default=own`; this repository stays `default=claudia`.
- 2026-11-19 correction (user: "its about HAI harness design, when users install it, dont make claudia the default"; "only claudia when user specify claudia"): supersedes the 2026-10-17 ask-first rule. Every first install, with or without an `AGENTS.md`, gets `default=own`; `init` no longer asks. Claudia is the default only through `--default-role claudia`. Kept: a pre-default marker (`<!-- hai-harness:start -->`) still means Claudia, so existing installs do not change silently. This repository itself was switched to `default=own` the same day.
- 2026-11-19 naming decision: renaming the stored value `own` → `none` was rejected after edge-case testing showed the released v0.3.0 CLI would render `default=none` as a custom role "None". Kept `own` as the stored value; `none` is accepted as input and a hand-written `default=none` reads as `own`; `own`/`none` are reserved custom-role names (doctor warns); unknown `--default-role` values list the choices; malformed markers make `update` exit non-zero. Not done: treating "use the HAI workflow" as Claudia, because the user said Claudia only when named. Verified: 45/45 suite plus a cheap-agent black-box run of 20 cases (O1–O15, X1–X5) against this lane and v0.3.0.

## Current iteration — plugin layout, 2026-10-08 (rebased 2026-10-16)

- Status: built by Claudia, independently reviewed (deep tier) with all confirmed findings fixed, 42/42 focused tests, end-to-end upgrade of a real v0.2.4 Engram-shaped install by a single `update`. 2026-10-17 user chose option A ("go with a, but make sure it does the work"): `update` performs the move into `.hai/` itself; `migrate` remains as the bare move. User approved the decision record, local integration, version 0.3.0 and push ("decison looks good, approave all"). The release PR still needs the repository's GitHub review.
- Why: Engram's 0.2.4 → 0.2.9 update overwrote the project's own root `AGENTS.md` and its locally edited `onboarding.md`/`claudia.md`, deleting the custom Apollo role and breaking its routing. Cause: root `AGENTS.md` and every role/method file are copied unconditionally by `update` (`bin/hai-harness.mjs` `scaffoldPaths`/`refreshPath`); nothing records what was shipped; there is no extension point, so customizing means editing core files. `init` meanwhile skips an existing `AGENTS.md`, so such projects are never wired in.
- User direction (2026-10-08): HAI acts as a plugin, not the main block of the repository. Everything lives in one `.hai/` folder; the user's root `AGENTS.md` stays theirs and HAI owns only a marked block with the startup rules; users keep their own custom skills and custom agents across updates; an unnamed message is always Claudia, and Claudia sees custom roles — "this part we need to play carefully so agent dont make mistake".
- Conflicts applied: supersedes the 2026-10-07 decision's CLI path (`node Agents/hai-harness.mjs` becomes `node .hai/Agents/hai-harness.mjs`) and the scaffold-installs-as-whole-root-`AGENTS.md` behavior. Default-Claudia (2026-09-29) and provider neutrality (2026-09-10) stand.
- Design (agent-resolved, in the contract): `.hai/Agents` + `.hai/Human` + receipt; marked block; content-hash ownership guard with the history of every shipped core file; `migrate` command for root-layout installs; `custom/roles` and `custom/skills` with frontmatter and eight routing safeguards; `hai-meta` targets the repository root.
- Queue (lead model, 2026-10-14): Claudia builds in the lane as the one writer (CLI foundation → layout/block → migrate → custom-role rules → docs → focused tests → sync → scenario check). Installer/CLI/migration is a risk area, so a fresh read-only reviewer on the deep tier reviews the frozen result. No pre-integration paired eval (the confirming test runs when the user declares the harness ready). Integrate once, when the user is done.
- Lane `task/plugin-layout` (base `cf3aefe`, merged `main` `d25401f`); contract [plugin-layout](tasks/plugin-layout.md); packet Git common `hai-harness/tasks/81130ee4e3c0691707adc3e16d8c673f0478786052d3c137a4178ff43be98fd4`.
- Traffic: CLEAR. Retained `task/task-cleanup` (conflict copies, untouched). Peer controller `task/sol-medium-vibe-eval` (2026-10-12) runs an evaluation on frozen `cf3aefe` with fixtures under `/private/tmp`; no product-source writes, only its own task file, so no overlap. If both lanes edit `planning.md`, approve keeps both sides. `origin/main` is ahead of local `main` by the v0.2.10 release merge (PR #22); reconcile in the lane before any push.
- Release: 0.3.0, approved 2026-10-17. `release.json` `minimumNextVersion` raises the planner's patch bump once; the planner drops the field in the release PR.

## Iteration — field reliability, 2026-10-07

- Closeout: merged to local `main` as `cf3aefe`; `origin/main` shows the v0.2.9 release merge (PR #21).

## Current iteration — lead builds, 2026-10-14

- Status: user approved both decision records, local integration, push and release on 2026-10-14 ("Good. Approve and push release"). Records written to `Human/decisions.md` in the lane; published v0.2.9 release commits merged into the lane before approve; then native approve, push `main`, and the release workflow's version PR. The confirming test still runs only when the user declares the harness ready to deploy.
- Why: in the paired tests, delegating every build added a hand-off on each step and gained no quality:
  - Clay Club: 1.3–1.9× tokens and 2–2.3× time.
  - CapWords: 2.3× cost and 2.8× time, at a tie on quality.

  Anthropic, Cognition and LangChain guidance agree: keep one writer and delegate by kind of work.
- User decision (2026-10-14): Claudia builds by default and delegates only on triggers ("Make sense. Let's do it"). Every existing workflow must keep working, treated as a system upgrade ("It's a system upgrade so we don't just look at a node").
- Delivered:
  - `claudia.md` rewritten as the lead role, with the delegation triggers;
  - onboarding, `AGENTS.md`, the Athena, Hephaestus and Momus roles, the skills (debugging, code-review, implement, handoff, traffic-control, guardian, human-scribe), the planning and project-context templates, README, CONTRIBUTING and Human onboarding updated;
  - outer project context updated;
  - Claudia's read order now checks handoffs addressed to her.
- Verification: 36/36 focused suite; `git diff --check`; sync parity; old-wording sweep; workflow walk-through. Evidence: [handoff](handoffs/lead-builds.md); contract: [lead-builds](tasks/lead-builds.md).
- Routing revision (2026-10-14):
  - User direction: workers' model and effort are Claudia's decision, not a copy of her high setting; lighter for low-reasoning tasks and higher when needed ("This part need to be smart"); never name models.
  - Delivered: signal-based routing (checkability, judgment, blast radius, breadth, track record), light behind a verifier, deep for judgment or risk, escalation on evidence; trigger 8 sends routine bulk work to a fast-tier worker.
  - Ponytail check: no routing update upstream (v5.2.0, 2026-10-13). Ponytail's levels are code-minimalism intensity; its subagent hook only re-injects rules. The relevant precedent is the 2026-09-24 decision: escalate capability only on concrete risk.
- Lane: `task/lead-builds`, base `61d5c58`. Packet: Git common `hai-harness/tasks/e309fcc1869c7e16aad0da35504d8528193c767ba6ab788d6067aef9fe5310d5` (.hai scope).

## Current iteration — harness overhead, 2026-10-13

- Status: user approved all four decision records and local integration on 2026-10-14 ("approve all"); records written to `Human/decisions.md` in the lane; integrating with `worktree approve`. No push or release is authorized. The user asked for no further test runs until the harness is declared ready to deploy; then one paired test.
- Why: in the paired Sol-medium pilot (2026-10-12), the harness used 2.99× tokens and 1.68× time and scored the same 13/13 as standard Codex.
  - Controller: 7.20M tokens, more than the whole standard run. Of that, 37% was polling, 18% CLI ceremony, 15% re-running worker checks and 10% worker chatter.
  - Fresh implementers: 3.99M.
  - Reviewers: 1.08M, with 0 findings.
- User decision (2026-10-14): integrate once per task and rely on model context compaction instead of hard resets ("we need to rely on model compacting context rather than do hard reset (start a new session even for same worker role)").
- User decision (2026-10-13): keep the Claudia/worker split for context isolation, because product discussion must not pollute the engineer's context. The other fixes are approved. Direct implementation by Claudia is withdrawn.
- Delivered:
  - one engineer per lane, reused for follow-ups;
  - one blocking wait, and workers report once;
  - risk-based review, with Claudia accepting worker evidence instead of re-running it;
  - same-session messages skip the read order;
  - one bookkeeping pass per request;
  - duplicated claudia.md paragraphs replaced by pointers;
  - task template `Rejected options` field;
  - (2026-10-14) integrate once per task, keeping the lane and named worker open across follow-ups;
  - (2026-10-14) compact, don't reset: workers and Claudia continue through host compaction and are replaced only when the host cannot resume them.
- Haiku 5.5 result (2026-10-14, before the integrate-once change): 13/13 for both conditions; the harness used 1.87× tokens and 2.29× build time. Polling, reviewer and re-check overhead were gone, but each request got a fresh worker because merge-per-request closed the lane. Details: [eval](handoffs/harness-overhead-eval.md).
- Verification: focused suite 36/36; `git diff --check`; `./hai-meta sync` with 7/7 parity. Not run: the live pilot re-run and scenarios B/C. Evidence: [handoff](handoffs/harness-overhead.md); regression protocol and budget: [eval](handoffs/harness-overhead-eval.md), scripts in `.hai/evals/`.
- Lane: `task/harness-overhead`, base `cf3aefe`. Contract: [harness-overhead](tasks/harness-overhead.md). Packet: Git common `hai-harness/tasks/6e849741751ee930f042c72763ca2a6ca895a39504cd0668b1781cd2c3479799` (.hai scope).

## Current iteration — field reliability, 2026-10-07

- Status: verified; user approved the decision entry, local integration and push on 2026-10-07, conditional on an optimized AGENTS.md, and on 2026-10-08 asked to confirm the shortening kept quality before merge and release. Both conditions met. Integrating with `worktree approve` from the lane, then push; the release PR still needs the repository's GitHub review.
- Why: portfolio-2026 traces showed sessions skipping Claudia's startup on coding requests, a bare `hai-harness` that was never on PATH, hand-made lanes that later broke approve/cleanup (and forged `hai*` config), and iCloud conflict copies corrupting Git refs.
- Delivered: CLI installed in projects as `Agents/hai-harness.mjs` (`init`/`update` only from the identified package); clear refusal for hand-made lanes; cloud-sync conflict-copy sweep with reversible quarantine, approve guard and user-directed `--quarantine`; packet templates embedded as the single source; `scaffold/AGENTS.md` 1,259 → 337 words (three start steps, eight invariants, test-guarded), every removed rule mapped to onboarding or role docs; Momus merged from `main` with both sides kept.
- Quality critique (2026-10-08): the shortening had lost the approve location and narrowed the clean-baseline ban, plus three meaning-losing wordings; all restored. Outer redirect/project_context corrected to run `create`/`cleanup` from the primary and `approve` from the lane.
- Verification: focused suite 36/36; `git diff --check`; source/outer parity; independent review over four rounds (all confirmed findings fixed, no open regressions); live replays — unnamed, "claudida", "augustus" (role read path first, CLI lane from a clean primary, Claudia edits no product code, approve guidance from the lane), dirty primary under time pressure (stops, no stash/commit). Evidence: [handoff](handoffs/field-reliability.md), [replay](handoffs/field-reliability-replay.md). Not covered: real iCloud, Windows, a real `npx github:` run.
- Scope: this repository only; field projects are cleaned by their own sessions. Retained `task/task-cleanup` (conflict copies only) untouched. Deferred: host session-start hook; lighter path for one-line edits.
- Lane `task/field-reliability` (base `b711df0`); contract [field-reliability](tasks/field-reliability.md); packet Git common `hai-harness/tasks/9a3f0fb1d9fa9cac744d61c7a7a6f488e3cb40ed43003d2fe7a532991ccdb5df` (trail T1–T5, captured through T5, inbox empty; the approved entry is in `Human/decisions.md`).

## Current iteration — Momus release, 2026-10-07

- Authority: after the verified Momus local merge, user requested "and commit realease". Source is already committed and merged at `5e5f420`; local metadata reconciliation, commit/merge, main push and the release workflow are authorized. Preserve the existing human review before release-PR merge/publication; no force push, review bypass or peer changes.
- Lane/controller: native `task/momus-release`, base `5e5f420`, integration local main; Claudia parent `01a114d7-547a-7dd0-91a1-f820fe414af0`. The former implementation lane/branch is removed; its exact duplicates and ignored metadata are preserved under `/private/tmp/hai-momus-merge-quarantine-5e5f420`, receipt in its retained private task packet.
- Reconciliation: origin main had the two already-published v0.2.7 release commits missing locally. Their only changed files are package.json/release.json. Merge those commits inside this lane, then native approve into main; never overwrite remote history. Source code/role/methods remain the reviewed Momus candidate.
- Verification: all 12 reviewed source hashes still match; both reconciled metadata files match origin main at version 0.2.7. Ordinary `./hai-meta sync` completed. Read-only planner selects prepare/v0.2.8 with the intended Momus product paths. Existing source/runtime checks remain valid because those source files are unchanged; no broad repeated test suite.
- Publication: native approve with hooks, push normal main, observe Release action, attach its generated release PR. Release workflow prepares the version PR; after human review and its merge, another main push event tags/publishes. Do not claim published v0.2.8 before that event. Git/Action/PR and private completion receipts record the exact execution state.
- Traffic: CLEAR for this isolated metadata/planning lane under prior explicit parallel-work consent. Peer field-reliability is reconciling main in its own lane; no peer mutation or communication. Main was clean and unchanged at intake. Native approve stops for refresh/retest/conflict if main moves; normal push refuses non-fast-forward races. No service/process or shared verification state.
- Packet: Git common `hai-harness/tasks/c4ad49b06d4b00646f5e493a65f148e8e3a43451b7c32aede4df7c2872498d35`, outer .hai. Parent owns trace/capture/committed-state acknowledgment. Preserve release lane while outward/review work remains pending; all task-owned processes: none.
- Evidence: [release handoff](handoffs/momus-release.md). No new Human design decision or inner template/live-state change.

## Current iteration — Momus debugger implementation, 2026-10-07

- Authority: user accepted the T1/T2 Momus design batch and instructed implementation with T3 selective Claudia routing and a light worker fast path. The isolated approved Human writer recorded that combined decision once, preserving the prior log and retiring only T1/T2/T3 drafts. User approved local integration on 2026-10-07 ("yes merge to main"). User subsequently authorized commit and release ("and commit realease"); publishing the verified Momus source and preparing its release are approved. The existing human-review release gate remains.
- Status: source implementation, ordinary stable sync, focused checks, independent source review/correction recheck and installed real-bug/synthetic evaluation complete. Source is frozen; no active child writer. User approved native local integration; the command receipt and Git history record its exact commits.
- Contract: [implementation](tasks/momus-implementation.md); accepted change/evidence in [handoff](handoffs/momus-implementation.md), [source review](handoffs/momus-source-review.md) and [installed workflow evaluation](handoffs/momus-forward-test.md). Review correction [contract](tasks/momus-review-fix.md) is complete.
- Behavior: Claudia uses Momus for unclear causes, unexplained unsuccessful repairs or evidence-heavy failures without requiring user invocation. Known, reproduced bounded defects stay with the current worker. One debugging skill; reuse authorized worker/lane/handoff, no mandatory third reviewer/repeated repair approval; independent final symptom verification and cumulative three-failed-fix stop.
- Verification: original installer/update/doctor/legacy packet tests 2/2; fresh reviewer expanded focused checks 3/3. Review found RegExp coercion accepting malformed path-hash arrays; primitive-string correction and two independently failing-before/passing-after regressions resolve it. Corrective worker and independent reviewer each passed affected Momus family 3/3. Syntax/diff/skill validation and ordinary sync/parity/protected-state checks passed. All 29 stable source/mirrors match; original 38 protected records preserved through installation, 48 protected intake files preserved through correction before its receipt append.
- Real workflow: fresh installed-fixture Claudia automatically chose Momus, who diagnosed cross-list autosave overwrite, coordinated one Augustus fix and independently verified original symptom plus 5/5 tests and eligible source review. One applied fix, zero failed fixes, no redundant review/lane/approval. Parent independently reran 5/5 after evaluator controller usage interruption. Three later synthetic decisions chose direct known fix, Momus with reused worker after unclear failed repair, and stop before a speculative fourth after three failures. See evaluation for interruption/tooling limits; no full suite, build, network, production/retry-runtime or host enforcement claim.
- Controller/lane: Claudia, parent `01a114d7-547a-7dd0-91a1-f820fe414af0`; native `task/momus-debugger-design`, base `b711df0`, integration local `main`. At approval intake primary was clean at the base, tracking ref ahead by two release commits. Native local commit/merge is now authorized; User subsequently authorized the remote refresh and release publication described in the release iteration below.
- Traffic: CLEAR for isolated task closeout under verified latest human parallel-work authority in peer `task/field-reliability` planning (2026-10-07, proceed now while Momus remains a separate lane). That lane overlaps source/methods but owns no Momus resources. Native approval must bring the second integrating lane up to date with main and stop for focused recheck or user conflict resolution as required. Preserve peer field-reliability and retained task-cleanup duplicate-named records; no transfer or cross-lane edits/messages. One current parent writer only.
- Context cost: startup adds 344 words for Claudia and 199 for one worker; 1,415 new role/method words load on demand. No new service, permanent task queue, registry, config, dependency or CLI command. Inner templates contain generic method only; all task evidence/accepted project decisions remain outer.
- Prior design/evidence: [proposal](handoffs/2026-10-07-momus-debugger-proposal.md) and [design evaluation](handoffs/2026-10-07-momus-debugger-evaluation.md) remain historical proposal-stage records, superseded by accepted implementation/evaluation above.
- Packet: Git common `hai-harness/tasks/26f680f7eb474de7cf4f16c160b89c0c5c089978ad1639179bb7703e7b8df084`, outer `.hai`. Parent owns final trace/acknowledgment/capture. Retain lane through committed-state packet acknowledgment, then clean the completed lane through the native command; no ongoing task-owned process. Disposable autosave fixture/candidate retained as test evidence; no peer cleanup performed.

## Current iteration — task completion cleanup, 2026-10-06

- Status: implementation, method sync, focused checks, independent review/recheck and approved Human decision write complete. User approved the concrete decision entry and local commit/merge on 2026-10-06 ("approve"). Both review findings corrected with regression coverage. Native integration and automatic lane cleanup are authorized; Git history and the command receipt record their exact commits. No push or release authorized.
- Authority: user accepted the scoped automatic task-completion cleanup improvement ("let's do the improvement"). Implementation and local commit/merge approved; push and release are not authorized.
- Outcome: agents clean completed task resources without another routine approval prompt; uncertain ownership, useful leftover work, unfinished decisions and active peer use are preserved and reported.
- Lane: `task/task-cleanup`, sibling `HAI-Harness-worktrees/task-cleanup`, base `3a7bdbb`; primary remains clean on `main`.
- Traffic: CLEAR. Controller is current parent chat `01a1139b-cf3f-7b30-b91f-f64e0110fa23` (Claudia). Census: primary plus this new task lane only, no overlapping active HAI-Harness peer in visible inventory, no owned children before assignment. One lane writer at a time; no shared server/build or outward act.
- Queue: Augustus implements lifecycle instructions and focused CLI cleanup, runs focused tests/replay and sync; Julius reviews read-only; Augustus fixes confirmed findings; Claudia records completion evidence and presents the Human batch.
- Contract: [task-cleanup](tasks/task-cleanup.md); evidence: [task-cleanup](handoffs/task-cleanup.md).
- Evidence: 9 initial focused fixtures passed; affected reruns passed after refinements; fresh reviewer independently ran 7 checks and 4 final regressions. Process replay observed owned SIGTERM/peer survival and safe retention/retry. Four source/method mirrors match; sync preserved 54 initial and 59 final outer-state files. No broad suite, actual deployment, Windows or concurrent-mutation verification.
- Reviewed fixes: select packets by branch plus base so historical reused-slug packets remain preserved without blocking current cleanup; reject missing/duplicate required packet sections before empty-draft cleanup.
- Completion boundary: the exact approved decision was written once to outer Human/decisions.md by the isolated assigned writer, preserving the prior log. Its pending draft is retired. Approve retains the lane briefly for committed-state packet acknowledgment; cleanup then removes the completed merged lane automatically. No task-owned preview process was started outside isolated test fixtures, whose teardown completed.
- Dependencies: sequential single worker and fresh review of the same behavior. No registry, background service, process scanner or broad deletion.
- Verification: focused offline Git fixtures for completed/unfinished/retained lanes and useful leftovers, instruction replay with observable actions, syntax/diff check, `./hai-meta sync` and source/outer parity. No full suite, dependency installation or network verification.
- Packet: physical Git common `hai-harness/tasks/850cde22f1408210088c9a2412f107376547d3b1d0e96e876ed074970ed5d4c2`, outer `.hai` identity. Controller owns packet/planning mutations while worker is idle; worker reports any synchronized role trace changes before closeout.

## Current iteration — trunk lanes, 2026-10-05

- Status: **released**. Merged to `main` as `7911a03` through the new `worktree approve` (lane repointed to `main`; no re-test stop because `main` had not moved). Release PR #18 merged by the user; stable `v0.2.6` published 2026-10-06. Lane and private `codex/trunk-lanes` branch removed; this closeout ran in its own lane. Independent review (Julius, fast model): two confirmed findings fixed — a failing checkout hook could leave the lane detached, and `branch -d` ran against the wrong checkout for a secondary integration worktree; regression test added. Advisory: human-sync drift after a refresh merge is documented in human-scribe. Controller handoff: [2026-10-05-trunk-lanes-controller](handoffs/2026-10-05-trunk-lanes-controller.md).
- Field diagnosis (portfolio, three peer Claudias): the ban on integrating into `main` made every Claudia invent a private `codex/<task>-integration` branch and hand-merge into `main` unchecked; planner files were edited directly in the `main` checkout.
- Delivered: `create` branches from the primary's checked-out branch, including `main`; `approve` merges the latest `main` into the lane first (stops for re-test, or aborts and lists files on conflict), then fast-forwards `main` to a hook-checked merge commit built in the lane; dirty primary blocks both; read-only `status --all`; doctor warns on a dirty primary. Instructions updated in scaffold, onboarding, Claudia, traffic-control, human-scribe, README and CONTRIBUTING.
- Superseded and removed before commit: Augustus's lane registry, path claims, `--sequence-after`, lock file, temporary candidate worktree, `trunk` config key and `worktree refresh` (backup patch kept outside the repo).
- Closeout: user approved the Human decision entry (written in this lane), the local merge into `main` via `worktree approve`, and release. The lane was repointed from the private `codex/trunk-lanes` branch to `main`; the old packet stays in Git common metadata as evidence.


## Current iteration — human-sync migration, 2026-10-05

- Status: implementation, outer sync, focused tests, independent source review and two-agent handoff replay complete. Commit and release explicitly authorized. Source published; v0.2.5 release PR #17 awaits two required GitHub approvals. Auto-merge is disabled.
- Authority: the user selected migration and retirement of superseded storage. Current task-owned storage supersedes older Agents-placement plans. Earlier dated queues below are historical; no worker should execute them without a new contract.
- Evidence and limits: [release closeout](handoffs/2026-10-05-human-sync-release.md). Native session attachment, submission fencing and distributed coordination remain pending. No Human backfill batch is approved.
- Traffic: all source writers released. One controller owns commit, integration and publication; unrelated local history is preserved outside the candidate.

## Confirmed direction — session collaboration, 2026-10-05

- Request: evaluate consistent task isolation, same-lane handoff, scoped overlap control and accepted integration into main for multiple humans and agents.
- Method: [session collaboration](handoffs/2026-10-05-session-collaboration-proposal.md). A durable writable task owns a branch/worktree; sessions attach or hand off through exclusive leases. A candidate queue checks scoped changes and current human authority before main advances.
- Authority: the three 2026-10-05 entries in [Human decisions](../Human/decisions.md) record the confirmed direction, task-owned decision storage and project-only quick-testing policy. This plan references required behavior without duplicating decision history.
- Verification: directed agent rehearsal and fresh independent read-only review passed for this bounded fixture. [Evaluation](handoffs/2026-10-05-session-collaboration-evaluation.md) records actual handoff/refusal/recovery/integration/retry evidence and limits. Runtime lifecycle enforcement and existing pending ownership/authority safeguards remain unimplemented and unverified.
- Publication: user authorized commit and publication after the short scoped checks pass. Only this proposal/evaluation, the local verification rule, narrow planning and confirmed Human entries are included, in a clean branch/worktree from upstream main. No product release or source integration is included.
- Traffic: CLEAR for this documentation closeout; SEQUENCE for human-sync storage reconciliation. The transferred handoff and draft were checked. Preserve its existing uncommitted lane and compatible capture/writer/batch-approval behavior; reconcile the superseded Agents trail/inbox paths before source integration. No competing capture pipeline or human-sync code publication. Detailed migration/implementation remains next work.

## Active iteration — release waits for review, 2026-09-30

- User direction: keep a human review on the release pull request. The workflow must stop and ask for that review, then publish the tag and GitHub Release after the pull request is merged. It must not merge the pull request itself.
- Why: run 36749112593 opened `release/v0.2.3` and then failed because Actions cannot create pull requests (`can_approve_pull_request_reviews` is false). PR #15 was merged by hand. The follow-up run skipped publication with `already-at-release-version`, so v0.2.3 has version metadata on `main` and no tag or GitHub Release.
- Controller: Claudia. Traffic CLEAR for this lane. Primary stays on dirty local `main` at `f8a8905` and is not the edit target. Integration `codex/release-after-review` is clean at `2603e98`. Worker lane: `task/release-after-review`.
- Contract: [Augustus](tasks/augustus.md). One worker. No second queue.
- Scope: release planner and workflow only. A product push still opens `release/vX.Y.Z` and stops. A later main push publishes only when its tip is that release commit, or a merge from `release/vX.Y.Z`, and the tag is still missing. Any other push while v0.2.3 is untagged must not publish it.
- Approval boundary: user approved commit and push to origin/main on 2026-09-30. This push must not tag or publish v0.2.3.

## Active iteration — learning cycle repair, 2026-09-29

- User direction: fix self-learning so corrections produce reflection, safeguards, and verification. Local implementation complete; the user subsequently authorized merge and publication for this repair.
- Controller: Claudia, parent 01a0eded-c131-7720-98a2-c008504f46e4. Traffic CLEAR: primary clean at 1f6bb57; no overlapping active peer in visible inventory; existing other lanes preserved. Managed isolated checkout lesson-learning-cycle owns this iteration. No shared services. Merge to main, origin/main push and stable GitHub Release are now authorized for this repair.
- Scope: portable lesson workflow and lifecycle routing. One Augustus worker then independent review; sequential because both inspect the same behavior. Contract: tasks/learning-cycle.md. Parent owns outer coordination/lesson/decision records; worker owns assigned source and stable sync mirrors.
- Validation: focused offline installation/preservation and sync checks, then independent scenario evaluation. No full suite, build, network verification, or publication.
- Status: complete locally, source frozen, no active implementation worker. Independent source review and recheck found no actionable issues. Four fresh agent executions passed for same-session recurrence, older pending evidence, preference exclusion, and implemented-but-unrun verification. An exploratory failure (completed history in INDEX) was corrected before final replay. Evidence: handoffs/learning-cycle.md, handoffs/learning-cycle-reflection.md, handoffs/learning-cycle-evaluation.md. Lesson/decision state is current. This implements tested process instructions; it does not establish automatic host enforcement or model retraining.

## Current Product Truth

- Project context in `.hai/`, root agent redirects, and `hai-meta` is version-controlled; machine-local settings and receipts stay ignored. Earlier private-only policies below are superseded history.

- The tracked inner repository is the distributable HAI-Harness product and contains templates only, never HAI-Harness development state.
- This outer `.hai/` harness owns all real plans, worker assignments, handoffs, lessons, and confirmed human decisions for building the product.
- The upstream task surface is only `../Agents/tasks/TEMPLATE.md`; `init` generates project-local role task files and `update` preserves populated installed queues.
- Every inner scaffold change must be followed in the same iteration by `./hai-meta sync` from the repository root plus outer planning/decision/task closeout.
- Root `AGENTS.md` must be the single product-neutral development entry point for this repository and route agents to the outer `.hai/` harness. The installable root-agent template must live in scaffold source rather than competing for that path.
- The current harness contract must not depend on provider-specific instruction files, branch namespaces, Git metadata keys, or forced co-author attribution.
- Storybook exploration logging is explicit-user-triggered only.
- Installed harnesses should discover new releases through a default-on, anonymous check no more than weekly, notify only once a newer actionable release is available, and never auto-apply updates.
- Update discovery must preserve the existing boundary: stable scaffold files may refresh, while project-authored planning, context, design, queues, handoffs, lessons, archives, and Human content remain untouched.
- Update Beacon version `0.2.0` is on `main` and was never published. Installed receipts are already `0.2.0`, so publishing `v0.2.0` would look current and would not announce newer method files.
- A product push to origin `main` opens a release pull request and stops for review. After that pull request is merged, the workflow tags and publishes the GitHub Release. It does not merge the pull request. Installed projects still only receive a notice; they do not auto-apply.
- An unnamed user message starts the session as Claudia. The limited no-role read path is superseded by this 2026-09-29 direction. Explicitly naming Augustus, Julius, Athena, or Hephaestus still selects that role. A child contract that names a worker role stays in that role. Users do not need to name Claudia to start, and the harness does not ask them to pick a role.

## Completed Iteration — 2026-08-02 reusable harness extraction

- **Status:** done
- **User direction:** extract only scalable harness improvements from a private field instance and remove every source/field-state pollution path.
- **Delivered inner product changes:**
  - CLI-native task worktree create/status/approve flow with clean-base, explicit-approval, hook-preserving local integration guards;
  - traffic-control and compact lesson-promotion scaffolds;
  - prompt-hygiene diagnostics for oversized live planning/task context;
  - explicit Storybook opt-in rule;
  - canonical upstream versus installed field-instance boundary;
  - upstream-only task template with generated, project-owned installed worker queues;
  - compatibility tombstones for the retired retrospective/patterns/graveyard lesson path.
- **Explicitly excluded:** field-specific routes, ports, static preview server, builds/exports/deployments, product design-system policy, project lessons/history, field-specific skills.
- **Verification:** `npm test` 2/2; `node --check bin/hai-harness.mjs`; `git diff --check`; source `Agents/tasks/` contains only `TEMPLATE.md`.
- **High-cost/outward work:** none performed.
- **Synchronization and future routing:** `./hai-meta sync` and `./hai-meta doctor` passed; stable inner improvements are present in this outer harness; the managed, gitignored root `AGENTS.override.md` now routes future Codex sessions here and enforces same-iteration outer closeout.

## Active Queue

### Default role is Claudia — 2026-09-29

- Status: rechecked and approved for local integration and push to origin `main` on 2026-09-29. Diff matches the contract. Extra review skipped: mechanical method wording.
- User direction: if a message names no agent, the harness defaults to Claudia. Example: "I want to change something" starts as Claudia.
- Conflict applied: older method text says an unnamed message follows a limited no-role read path and must not take a role. The 2026-09-29 direction supersedes that path.
- Scope: instruction and README wording only. No runtime role detector, CLI command, or host injection. Claudia remains planning-only. Named roles and spawned worker contracts still win.
- Contract: [Augustus](tasks/augustus.md); handoff: [default Claudia](handoffs/default-claudia.md).
- Lane: `task/default-claudia` from `codex/default-claudia`, base `7dcb5a3`.
- Traffic: CLEAR. Primary was clean on `main`. Idle `codex/auto-release` and `task/lean-harness` worktrees do not share this write scope. This controller owns the new lane. No shared builds, servers, or outward acts.
- Verification: wording review against the acceptance lines, `node --check bin/hai-harness.mjs` only if that file changes, focused tests only if assertions change, `git diff --check`, and `./hai-meta sync` so `.hai/AGENTS.md` and `.hai/Agents/onboarding.md` match the scaffold sources.
- Approval boundary: local commit/merge and push to origin `main` approved on 2026-09-29. The release workflow may publish because `Agents/`, `scaffold/`, and `README.md` changed.

### Automatic release on origin main — 2026-09-24

- Status: final check passed. A no-tag merge tip now lists product files, so the first push to `main` can publish `0.2.1`. Focused planner tests passed 2/2. User approved local integration and push to origin `main` on 2026-09-24. Decision logged.
- User direction: a push to origin `main` checks and updates the README release instructions, `package.json`, and `release.json`, then publishes a stable GitHub Release. The user does not handle that release.
- Release rule: publish only when installable product paths changed since the last release tag (`Agents/`, `Human/`, `bin/`, `scaffold/`, `package.json`, `release.json`, `README.md`, `LICENSE`, `hai-meta`). Ignore `.hai/`-only pushes. The release commit itself must not start another release.
- Version rule: bump the patch in `package.json` and `release.json` together, set `releaseNotesUrl` to the new tag, and write a short summary from the included commit subjects. The first release is `0.2.1`, not `0.2.0`.
- README rule: replace the manual maintainer release steps with this automatic path. Do not rewrite the README on every later release.
- Boundary: installed projects keep the notice-only beacon. No auto-apply.
- Contract: [Augustus](tasks/augustus.md); handoff: [auto release](handoffs/auto-release.md).
- Lane: `task/auto-release` from a new local integration branch `codex/auto-release` cut from current `main`. Primary is on `main`, so the worker checks out that integration branch before creating the lane.
- Verification: focused tests for the planner. No live publish, push, or tag in this iteration.
- Approval boundary: implementation authorized. Local commit/merge is not approved. The workflow may publish only after it is on origin `main`.

### Lean implementation and review — 2026-09-24

- Status: revised implementation, focused verification, sync and fresh independent Julius review complete. User correction applied: efficiency means straightforward useful improvement, not minimum changes. Claudia remains manager/controller.
- Outcome: shared operational implementation method, lifecycle/child routing, concrete review and fix/recheck closure, and discoverable deferral evidence. Routine review uses worker capability, with higher effort/capability reserved for evidenced risk or uncertainty.
- Scope: complete shared implementation skill, explicit startup/resume/child read routing, concrete code-review checks and fix/recheck closure, discoverable deferral notes through existing handoffs, installer/doctor registration and focused coverage. No new named role, provider-specific hooks, intensity modes, review engine or CLI command.
- Contract: [Augustus](tasks/augustus.md); handoff: [lean harness](handoffs/lean-harness.md).
- Lane: task/lean-harness from codex/lean-harness-integration, base c94cfc9; primary integration checkout remains clean.
- Traffic: CLEAR. Parent task 01a0d4cb-84d0-7ed2-978d-97388f2890db, Claudia controller; no owned children at census, one checkout before lane creation, no overlapping active peer found in visible task inventory. Product and sync writes belong only to this worker; Claudia owns this lane's outer planning/task/decision closeout. No shared builds, servers, or external acts.
- Dependencies: Augustus revision completed before fresh independent Julius review. The scenario walkthrough led to an explicit uncertainty-versus-confirmed-finding clarification, then focused sync/parity verification. No active product writers remain.
- Verification: revised focused installer/update/doctor and self-hosting tests passed (2 tests); Node syntax and diff checks passed; sync completed; 9 method/scaffold mirrors match and 7 protected files remain unchanged. Ruby parsed both skills; standard validator could not run because bundled Python lacks PyYAML (no dependencies installed). Fresh Julius review found no material source issues. Four instruction walkthroughs covered explicit UI requirements, committed/untracked review scope, fix rechecks, and uncertain resource constraints; the last prompted clearer evidence standards. This is not an empirical model benchmark. Final wording correction passed sync/YAML/parity/diff checks; installer tests were not redundantly rerun. Full suite and actual host-injection/compliance testing were not run.
- Approval boundary: implementation authorized; local commit/merge and remote publication remain unapproved for this iteration.

### Previous completed queue

- Product-neutral implementation and transparency closeout are complete. The user reaffirmed direct local and remote `main` publication on 2026-09-11, superseding the earlier pending gates.
- Product-neutral implementation merged locally as `e867e7c`; the closeout lane combines that result with human-workspace visibility corrections and reconciled publication records. The planning conflict was resolved by preserving both outcomes and the latest authorization.
- Root `AGENTS.md` routes development into `.hai/`; `scaffold/AGENTS.md` installs into user projects. New task lanes and metadata are provider-neutral, with compatibility for existing lanes and no forced provider attribution.
- Human onboarding and README now describe human ownership and project-controlled visibility. Prior transparency/self-hosting work was verified on remote `main` at `38e0b96`; the originally rejected push remains historical evidence only.
- Combined verification passed: full tests 5/5, sync of 24 stable paths, doctor (update status unknown/offline), diff check, scan of 84 tracked files with no high-signal privacy matches, and the 39-file package boundary with scaffold included and development records excluded.
- Contract: [Augustus](tasks/augustus.md); [product-neutral handoff](handoffs/product-neutral-agents.md); [transparency handoff](handoffs/context-transparency.md). Verification and publication are complete: `origin/main` contains combined integration commit `3ec129f`; a final coordination-only closeout commit records this state. Discovery remains unassigned.

- Discovery intake, 2026-09-09: user confirmed product discovery direction and audience. Research activities, participant count, schedule, and first prototype remain undecided; no research execution or implementation queue is assigned.
- Focus: context continuity during returning, switching, and handoffs among humans and AI. Teammates is the explanatory framing.
- Audience: nontechnical/less technical builders including small business owners using AI, plus experienced builders collaborating with people or multiple agents.
- Earlier H-5 implementation is complete. Historical backlog below is not the new discovery roadmap.

## Completed Iteration — 2026-08-14 Update Beacon

- **Outcome:** installed projects now perform a dependency-free, default-on update check at most weekly and show one actionable notice per newer published stable release; checks are silent when current/offline and never auto-apply updates.
- **Privacy and repository behavior:** no project identifiers or content are sent; cadence and last-notified state remain Git-local or in the user's external cache; the stable receipt stores installed version/channel/opt-out only; routine checks keep the project worktree clean.
- **Release gating:** discovery uses GitHub's latest published Release endpoint and rejects drafts, prereleases, invalid tags, malformed responses, and oversized responses. Version metadata on `main` alone cannot trigger a notice.
- **Verification:** `npm test` 4/4; CLI/checker syntax; `git diff --check`; bounded privacy scan with zero matches; package dry run; same-iteration outer sync; authoritative `./hai-meta doctor` reports `current (0.2.0)`.
- **Integration:** predecessor README task `fad4c2a` merged as `9d3a56a`; Update Beacon task `82f08b2` merged as `b5db172`; local integration is clean.
- **Remote:** exact merge `b5db1722c273b183ac231def3af2aa7ab9ff54f1` pushed without force to `origin/main` and verified by `git ls-remote`. GitHub reported the protected-branch pull-request rule was bypassed for the authorized direct push.
- **Not performed:** no tag, GitHub Release, package publication, or announcement.

## Next-Iteration Intake Contract

1. Start from root `AGENTS.md`, then read `.hai/AGENTS.md`, outer onboarding, project context, the named role, and this plan.
2. Record new strategy and assignments only in `.hai/Agents/planning.md` and `.hai/Agents/tasks/`.
3. Workers edit the tracked inner product source; inner planning/task templates remain generic.
4. After inner scaffold changes, run `./hai-meta sync` before completion.
5. Update this plan, the relevant outer task/handoff, and confirmed outer decisions so a fresh session has the exact next context.

## Backlog

| ID | Title | Type | Priority | Status | Notes |
| --- | --- | --- | --- | --- | --- |
| H-2 | General adversarial evaluator | feature | P2 | inbox | Correctness/security/reliability evaluation beyond design review |
| H-3 | Deterministic runtime routing/state machine | feature | P2 | inbox | Enforce dependency and approval gates mechanically |
| H-4 | Lesson/prompt-state automation | chore | P2 | inbox | Automate bounded sweeping without expanding always-loaded context |

## Decision Needed From User

- Revised lane is completed and reviewed. Explicit local commit/merge approval into codex/lean-harness-integration remains pending; no main merge, push, or release is included.

- Decide separately whether to tag and publish stable GitHub Release `v0.2.0`; until then, Update Beacon correctly treats the implementation as unreleased.

## Completed — 2026-09-09 context transparency

- User authorized tracking substantive project context, agent redirects, and the sync helper. Remote publication requires explicit authorization for the concrete destination and branch.
- Updated tracking policy and generated instructions; superseded private-only instructions remain historical evidence in dated decisions.
- Generalized unrelated private field-project names before publication.
- Verified shell syntax, sync, doctor, four CLI tests, and package boundary; local settings and receipts remain ignored.
- **Integration and publication:** transparency merge `1ad318af2ac62d384fc35698cbab844a35736daf` and subsequent self-hosting merge `38e0b964e27f5260f7861a06e7b5d32af43b4c76` are on local integration and live remote `main`, verified 2026-09-10. The original blocked push did not execute; a later publication reached the remote.
- **Privacy closeout:** Claudia completed a full scan of all 81 tracked files; no sensitive patterns were found beyond normal attribution/test email. The installable package still excludes development context, root redirects, and the helper.
- **Follow-up — 2026-09-10:** user approved simple self-hosting and contributor access, including local integration. Replaced embedded seeds and bulk copying with ordinary CLI delegation; published contributor navigation in the working diff. `npm test` 5/5, shell syntax, sync, doctor, local links, 24-path parity, project-state hashes, and the unchanged 39-file package boundary passed. Reviewed by Claudia and approved for local integration from `codex/transparency-sync-docs`; no remote acts authorized.
- **Historical publication gate:** automatic approval review rejected the initial push before execution. That rejection is historical; live remote verification above establishes that publication subsequently completed. No new push is needed for those merged changes; future changes retain their normal approval gates.
- **Handoff:** [context transparency](handoffs/context-transparency.md). Discovery direction and its undecided research/prototype scope remain unchanged.
