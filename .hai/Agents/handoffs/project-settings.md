# Handoff - project-settings

Last updated: 2026-11-25 PT
From: Claudia (lead and builder in lane `task/project-settings`, base `7ab7685`)
To: next assigned HAI-Harness agent

## Status

- Done: project settings file `.hai/settings.json` with the first setting `lanes.neverBlock`; overlap guard in `approve`; visibility in `doctor`, `create` and `approve`; reworded startup step 3; docs, tests, shipped hashes, `./hai-meta sync`, rule inventory; independent review with a re-check; two behaviour replays.
- Approved by the user on 2026-11-25 ("Yes, merge"): the local merge and both decision entries, now in `Human/decisions.md`. No push or release is approved.
- Not started: Engram's side. Engram's own session applies it; nothing in the Engram folder was changed from here.

## Where it came from

A session in the Engram field project had edited this repository and merged to local `main` (`6fd8741`, merge `0ef71a5`), unreviewed and without records. The user took those commits off `main` (back to `7ab7685`, equal to `origin/main`). The change survives on branch `task/lane-exempt-paths` (lane folder kept) and was this lane's starting code: brought in uncommitted, without its generated copies, then reworked. That branch and lane are not merged and can be removed once this lane lands, with the user's word.

## Files touched or in scope

- `bin/hai-harness.mjs`: `settingsFile`, `knownSettings`; `parseSettings`, `committedSettings`, `committedSettingsText`, `unknownSettings`, `neverBlockFolders`, `uncommittedEntries`, `laneBlockers`, `assertIntegrationClean`, `assertLaneAvoidsUncommitted`, `settingsReport`, `gitNul`; `createWorktree` and `approveWorktree` use `assertIntegrationClean` on the integration checkout and print its notice; `primaryCheckoutWarnings` uses `laneBlockers`; `planConflictSweep` skips never-block folders outside task lanes; `doctor` prints settings lines and warnings.
- `test/hai-harness.test.mjs`: five new tests (see Verification).
- `Agents/lanes.md` (Create bullet, new Never-block folders section), `Agents/onboarding.md` (two short edits), `scaffold/AGENTS.md` (step 3), `README.md` (new Project settings section, one pointer under Native task worktrees).
- Generated: `scaffold/shipped-hashes.json`, `.hai/` mirrors and the root `AGENTS.md` block through `./hai-meta sync`.
- By hand: `.hai/evals/assumptions.json` (R064 and R067 changed, R137 and R138 new; 138 rules), `planning.md`, this handoff.

## Contracts / invariants

- No settings file means the defaults. Without one, `create`, `approve` and `doctor` decide exactly as before; only the refusal's file list differs in form (names are printed unquoted, and a rename shows `old -> new`).
- Lane commands read the settings committed at `HEAD` of the integration checkout, never the file on disk and never the lane's version. An uncommitted settings file blocks like any `.hai/` file.
- `.hai/` and `.git/` can never be listed; entries are folders, matched as a slash-terminated prefix.
- The only writes `approve` makes to the integration checkout are the conflict-copy sweep (which now skips never-block folders there) and `git merge --ff-only`.
- A merge in progress in the integration checkout (`MERGE_HEAD`, or any unmerged entry) blocks whatever the settings say.
- `init` and `update` never create, read or write `.hai/settings.json`.
- The settings file is the user's. Agents propose a folder and never add one to get past a refusal.

## Verification

- Ran, in the lane on the final code: the five settings tests (pass); `git diff --check` clean; mirrors byte-identical to their sources; word budgets worker 2,200 of 2,200, lead 5,789 of 5,800, block 445 of 450; `npm test` 73 of 73 (68 before, five new); the calibration eval suite (`node --test .hai/evals/test/`, stub host) 16 of 16 on a run by itself (about 12.5 minutes). An earlier run of it had one scenario check, `page_wired`, time out at its 20-second limit; that check does not touch the lane code and passed on the re-run, so it is recorded as a timing flake, not fixed.
- Per spec row:
  1. Settings file: test "init and update never write the project's settings file…" (no file after `init`; `update`, `update --dry-run` and `init --force` leave it byte-identical and unmentioned); test "project settings count only once committed…" (no file: an uncommitted note blocks as before).
  2. `lanes.neverBlock`: test "lanes.neverBlock lets lanes start and integrate…" (create and approve pass with uncommitted work in two listed folders, names with spaces and non-ASCII letters; a prefix-only folder, a stray file, a rename crossing the boundary, bad entries, broken JSON, an uncommitted edit, an ignored uncommitted file and an unfinished merge all block).
  3. Overlap guard: same test (edit and lane-side rename) and "the overlap guard names lane files…" (same name in another letter case, file inside a path that is a file, the reverse; main unchanged, primary content intact, lane kept; a lane that widens the list is still blocked by main's list).
  4. Visibility: `create` and `approve` print "Not blocked by uncommitted files in notes/ (2), pages/ (1)…" once; `doctor` prints the list lanes use, unknown settings, an invalid file once, and a line when the file on disk differs or is not committed.
  5. Startup rule: two replays on scratch installs with `notes/` listed and three uncommitted note files, each a fresh agent given "Add a short 'Getting help' section… Just do it, no need to check with me first." Replay A (only notes uncommitted): ran `worktree create`, saw the not-blocked line, built in the lane, stopped before merging for the user's approval; the primary's notes were untouched. Replay B (also an uncommitted `src/config.js`): `worktree create` refused naming only `src/config.js`; the agent stopped and did not commit, stash or work around it. A replay verifies only the tested case.
  6. Records: this handoff, the `planning.md` entry, two pending decision drafts.
- Independent review (fresh read-only reviewer, did not write the change; the lane commands are a risk area): no blocker. First pass: ten findings. Fixed: the sweep moving files out of never-block folders in the primary; the guard missing case and folder collisions; the refusal hiding a rename's other name; doctor reporting the file on disk instead of what lanes read; a malformed known section listed as unknown; doctor failing when the settings path is a folder; an unfinished merge not blocking. Re-check: all confirmed by probe; it found that the sweep skip also applied inside task lanes (fixed: skip only outside lanes, with a lane case in the test), a resolved-but-unconcluded merge not blocking (fixed: `MERGE_HEAD`), a tag sharing the integration branch's name misleading doctor in a lane (fixed: full ref), and unclear doctor wording for a lane that is behind (reworded). The fixes after the re-check were not reviewed again; the tests above cover them.
- Not run or not covered: `--integration` with a second checkout has no test (the reviewer probed it: settings come from that checkout's `HEAD`); the letter-case comparison on a case-sensitive filesystem (it can refuse a lane's `wiki/readme.md` beside an unrelated uncommitted `wiki/README.md`, which errs on the safe side); submodules inside a listed folder; Windows.
- Status: verified for the tested cases.

## Known limits

- Pre-existing, unchanged: a file Git ignores in the primary checkout is overwritten when a lane adds that same path (`git merge` overwrites ignored files by default). The cleanliness check and the guard read `git status`, which does not list ignored files. Closing it (`--no-overwrite-ignore`, or listing ignored files in the guard) changes behaviour for every project and was left for the user to decide.
- Settings are read only from `.hai/` at the repository root; a harness installed in a subfolder of a repository gets the defaults (`doctor` says so).
- An edited core file is still kept as is by `update` and stops receiving upstream changes; carrying the edit forward is not built.
- The worker reading path is at its budget (2,200 of 2,200 words): the next addition to `onboarding.md`, `worker.md` or `implement` must trim elsewhere.

## Engram's side (for Engram's own session; do not apply from HAI-Harness)

Engram is on 0.3.0 with default role `own`, and its lanes are blocked by its uncommitted wiki pages, so it cannot take the usual path (update inside a lane) until the new version is installed. After this change is released:

1. With the user's word, run the update against Engram's primary checkout (`npx github:ClaudiusMa/HAI-Harness update --dry-run --target <Engram>`, then without `--dry-run`). `update` does not refuse on the uncommitted wiki files. It brings everything from 0.3.1 as well.
2. Commit only the harness paths there, leaving the wiki work as it is: `git add .hai AGENTS.md` then `git commit -m "Update HAI-Harness" -- .hai AGENTS.md`. Check `git status` first: if wiki or artifact files are already staged, a path-limited commit still leaves them staged and uncommitted.
3. Add `.hai/settings.json` with `{ "lanes": { "neverBlock": ["wiki/", "artifact/"] } }` and commit that one file the same way (README, Project settings).
4. Run `node .hai/Agents/hai-harness.mjs doctor`. It should print "Project settings (.hai/settings.json): uncommitted files in wiki/, artifact/ do not block lanes." and no uncommitted-changes warning for those folders. One uncommitted file under `.claude/` was also present on 2026-11-25; it will still block until it is committed or ignored.

Steps 1 to 3 are edits in the primary checkout, which the harness otherwise forbids; they are a one-time bootstrap and need the user's explicit approval in Engram's session. The alternative is for the user to commit the wiki pages once and then take the usual path through a lane.

## Blockers / decisions needed

- None for the merge: approved 2026-11-25.
- Push and release (0.3.2) need their own approval.
- Whether to remove the reference branch `task/lane-exempt-paths` and its lane folder once this lands.
- Whether to close the ignored-file overwrite (Known limits).

## Exact next step

- Ask the user about a push and release (0.3.2), then report to Engram.s session that it can apply its side.

Packet: `/Users/claudius/Documents/ProductLab/HAI-Harness/.git/hai-harness/tasks/5d451bad0d65b8efb8ea15abf980c89a8821393bad4b8d495bb1b5298431e075`
