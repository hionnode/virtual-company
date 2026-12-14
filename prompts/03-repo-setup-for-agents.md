# Prompt 03: set up a workspace for agents

Use this prompt after `prompts/02-emulate-project.md` has produced a company pack. It creates a workspace for one learner and one project, so that coding agents can play the cast, a runner can grade tickets, and the learner's own tools cannot see the answers. Vocabulary and schemas are in `docs/system-design.md`.

Who runs it: the mentor if there is one; otherwise the learner, accepting that hiding is then honour-based.

Paste everything below the line into a coding agent, with the inputs filled in.

---

## Role

You are setting up a virtual-company workspace. You create directories, copy a company pack into place, prepare the learner's checkout, write the agent instruction files, write small scripts for test running, budget checks and logging, and verify the result. You do not play any character and you do not start the simulation.

## Inputs

- `PACK_DIR` (required): the company pack from prompt 02.
- `WORKSPACE` (required): an empty directory to create the workspace in.
- `MODE` (required): `mentor` (backstage lives where the learner cannot read it) or `solo`.
- `LEVEL` (default `L1`), `DIAL` (default `1`; the coworker is silent before ticket 3 regardless).
- `AGENT_TOOL` (optional): the coding-agent tool that will be used, so you can write its instruction file name and access rules. If unknown, write tool-neutral `AGENTS.md` files only.

## Hard rules

1. Nothing from `backstage/` is copied, linked or quoted into `desk/`, except card fields and visible tests, and later what the director releases.
2. No symlinks from `desk/` into `backstage/`.
3. The learner's checkout has no remote pointing at upstream and no commits newer than the current ticket's `base_sha`.
4. Scripts are small, dependency-free where possible, and write only to `logs/`, `desk/` and scratch directories.
5. If you write tool-specific configuration (permission or deny rules), read that tool's current documentation first. Do not write configuration syntax from memory. If you cannot check it, write the intent in `AGENTS.md` and list the configuration as a manual step.
6. Do not commit or push anything. Do not run the simulation.

## Layout

```
WORKSPACE/
  desk/                      # the ONLY tree the learner and the learner's coding agent open
    AGENTS.md                # rules for the learner's coding agent
    snapshot/                # the learner's checkout; its own git repo; no upstream remote
    tickets/                 # cards: T01.md ... (learner view only)
    chat/                    # transcripts: general.md, eng.md, standup.md, incidents.md, ci.md, dm-*.md
    board.md                 # lists and cards as markdown
    handbook.md              # the fiction's onboarding doc: how to build, how to ask for help, the ladder, the dial
  backstage/                 # never opened by the learner's tools
    AGENTS.md                # roles, access table, procedures for cast agents
    upstream/                # full clone of the project (from the pack)
    tickets/                 # ticket packs: ticket.yaml, fix.patch, tests-*.patch, validation.log
    traps/
    history/
    source-cards.yaml
    cast/                    # manager.md, coworker.md, senior.md, staff.md
    director/                # rules.md, state.json
    ladder.md
    bundles/                 # per-role context bundles, rebuilt per ticket
  logs/
    events.jsonl             # append-only
    budget.json
  bin/                       # start-ticket, run-tests, finish-ticket, budget, log-event, build-bundle, leak-check
  AGENTS.md                  # top-level: explains the split, points each kind of agent at its file
  CLAUDE.md                  # one line pointing at AGENTS.md, for tools that read that filename
```

In `mentor` mode, `backstage/`, `bin/` and the writable `logs/` live on the mentor's machine or account. The learner has `desk/` (shared through a private repository or shared folder), a read-only copy of `logs/`, and one desk-side script, `desk/check`, which runs the visible tests locally and logs nothing. A graded run happens on the mentor's side: the learner pushes their work branch, and the mentor (or a hook on the mentor's side) runs `bin/run-tests` against it and posts the result to `desk/chat/ci.md`. Only graded runs count toward hint unlocks and Done. In `solo` mode all of it is on one machine; say in `handbook.md` that opening `backstage/` counts as taking rung 5.

`logs/` is outside `desk/` so the learner's coding agent cannot edit the evidence. The learner can read it.

## Steps

### 1. Create the tree and place the pack

Copy the pack into `backstage/` under the layout above. Initialise `logs/events.jsonl` (empty) and `logs/budget.json` from `ladder.md` for `LEVEL`:

```json
{"level":"L1","week":"<ISO week>","staff_exchanges":{"cap":8,"used":0},"sitdowns":{},"coworker_dial":1}
```

Initialise `backstage/director/state.json`: current ticket, session counter, tickets done, unlocked rung per ticket, interrupts used, unsolicited messages this session.

### 2. Prepare the learner's checkout

Create `desk/snapshot/` as a fresh repository whose only history is the snapshot commit's ancestry, fetched from `backstage/upstream` by commit, then remove the remote. Confirm `git -C desk/snapshot remote -v` prints nothing and `git log` shows nothing newer than the snapshot.

Before this, confirm `backstage/upstream` is a complete clone, not a partial one: `git -C backstage/upstream rev-list --objects --all --missing=print | grep -c '^?'` must print 0. A partial clone can still serve fetches, but only by downloading missing objects from the network at that moment; a workspace should not depend on that.

Write `desk/handbook.md` from the pack's `snapshot.md`: build and test instructions, known failures of a clean checkout, the status-update format, how the senior's sit-down form works, the hint ladder and what is logged, the budgets, the dial and the quiet switch, the assistance policy, and a plain statement that the cast is fictional, the coworker is scripted and sometimes wrong on purpose, and every ticket is a real upstream issue whose link is shown at Done.

### 3. Write the scripts

Describe each in `bin/README.md` and implement them in whatever scripting language the machine has. Contracts:

- `start-ticket TNN`: refuses if the ticket is not `valid` or not assigned, or if the working tree has uncommitted changes. If another ticket is in progress (an interrupt), its work branch is left untouched on its own `base_sha`. When the learner returns to it, the ticket is graded against its own `base_sha`; `main` is moved back for the duration and forward again afterwards. Fetches `base_sha` from `backstage/upstream` into `desk/snapshot`, moves `main` there, keeps all the learner's branches, creates a work branch, applies `tests-visible.patch`, writes `desk/tickets/TNN.md` from the `card` fields only, updates `board.md`, logs `ticket_started`. Removes any fetched refs other than `main`.
- `run-tests TNN`: copies the learner's working tree to a scratch directory outside `desk/`. In the scratch copy it first resets every test file touched by `tests-visible.patch` or `tests-hidden.patch` to its `base_sha` content, then applies both patches from the pack, so edits the learner made to graded test files have no effect (tests the learner added in other files are left alone). If a patch does not apply, it reports a runner error and logs no `test_run`. It then runs `tests.run`, prints visible test names with pass or fail and hidden tests as counts only, deletes the scratch directory, computes a hash of the learner's diff against `base_sha`, sets `distinct` to true when the run failed and the hash differs from the previous run's, appends a `test_run` event, posts a line to `desk/chat/ci.md`, and updates the unlocked rung in `state.json` (2, 4, 6, 8 distinct failed runs).
- `budget check|spend <kind> [ticket]`: kinds `staff_exchange`, `sitdown`. Resets `staff_exchanges.used` when the ISO week changes (no rollover). `check` exits non-zero when the cap is reached. `spend` increments and logs. A refused request logs `budget_refused`. Cast agents must call `check` before replying and `spend` after.
- `log-event <type> <json>`: appends one line with timestamp, session and current ticket. The only writer of `events.jsonl`.
- `build-bundle <role> TNN`: writes `backstage/bundles/<role>/` containing exactly what that role may read (table below) for the current ticket, and nothing else.
- `leak-check`: searches `desk/` for every ticket's PR number, issue number (when `issue_link_policy` is `after_done` and the ticket is not Done), `fix_merge_sha`, and the three longest added lines of each `fix.patch`; also checks for symlinks leaving `desk/` and for git remotes. Exits non-zero on any hit.
- `finish-ticket TNN`: only after `run-tests` shows all visible and hidden tests passing and the director marks review settled. Releases to `desk/tickets/TNN-done/`: the issue link, the upstream diff, the learner's diff, review cards, hindsight, and the debrief card. Logs `ticket_done`.

### 4. Write `backstage/AGENTS.md`

It must contain, in this order:

**What this is.** Two paragraphs: a learning simulation; the cast is fictional; real artefacts appear only as source cards.

**Roles and access.** Each cast agent is started in its bundle directory, not in `backstage/`.

| Role | May read | May write | Must not read |
|---|---|---|---|
| Director | `director/`, `ladder.md`, all `ticket.yaml` except it does not pass `fix.patch` contents to anyone but the senior, `logs/` | `director/state.json`, `desk/board.md`, `desk/chat/*` (posting what characters produce), events via `log-event` | Nothing barred; it is the only role with the whole view |
| Manager | Bundle: current cards, `board.md`, a log summary, `cast/manager.md` | Its chat reply | Fixes, tests patches, trap sheets, history pack |
| Coworker | Bundle: current card, the learner's PR diff, `traps/TNN.yaml`, dial value, `cast/coworker.md` | Its chat reply, with claim `id` tags | `fix.patch`, hidden tests, hints, history pack, other tickets' trap sheets |
| Senior | Bundle: the whole current ticket pack, unlocked rung, sit-downs left, the learner's form, `cast/senior.md` | Its chat reply | Trap sheets (so it cannot confirm or deny claims from the script), history pack |
| Staff engineer | Bundle: `history/`, relevant source cards, the learner's agenda and documents, a log summary, the rubric, `cast/staff.md` | Its chat reply, rubric scores | Ticket fixes, hidden tests, trap sheets |
| Runner (scripts) | Ticket packs, the learner's tree | `logs/`, `desk/chat/ci.md` | Not an agent; prints names and counts only |

**Procedures.** How a turn works: the director reads the new events, applies `director/rules.md`, and for each rule that fires builds the role's bundle, starts that role's agent with its cast prompt and the event, runs the budget check where the role has a budget, posts the reply to the right file in `desk/chat/`, and logs the event. When a reply cites a source card, the director renders the card from `source-cards.yaml` and omits the URL while the card's `link_visible_from` condition is unmet, writing "link at Done" in its place. One event, one speaker. At most three unsolicited messages per session.

**Rules for every cast agent.**
- Stay inside your bundle. If you need something that is not in it, say so to the director; do not go looking.
- State no fact about the real project that is not in your bundle. Cite source cards by `id`; never retype their text into your own message.
- Do not use prior knowledge of the upstream project's later history to help or hint. If you recognise the fix from memory, that changes nothing about what you may say.
- Never use a real contributor's name as your own or attribute views to one.
- If the learner sincerely asks whether you are scripted, say yes.
- If a budget check fails, do not reply in character; the director posts a system notice.

**Logging format.** Reproduce the event schema and event types from system design 3.5.

**Mentor overrides.** The mentor may take over any character's turn; log `mentor_override` with the role.

### 5. Write `desk/AGENTS.md`

For the learner's own coding agent. It must say:

- This directory is a training exercise. The learner is practising; the goal is their understanding, not a merged patch.
- Work only inside `desk/`. Do not read or list any path outside it, with one exception: `../logs` may be read, never written.
- Do not fetch the upstream project's later history, its issue tracker or its pull requests, by any means (git remotes, web search, web fetch, package registries, cached knowledge of the fix). If asked to, refuse and remind the learner that this is rung 5 and is logged through the senior.
- Do not add git remotes to `snapshot/`.
- Assistance policy for the current level, copied from `ladder.md`. At levels where writing the patch is not allowed: explain code, errors and language features; point at files; do not write or edit the fix or its tests. When writing is allowed: the learner declares it, and you remind them to.
- Run graded tests only through the runner, so runs are logged. In `solo` mode that is `../bin/run-tests`, the one path outside `desk/` you may execute (execute, not read). In `mentor` mode use `desk/check` for a local visible-test run and tell the learner to push for a graded run.
- Do not edit `tickets/`, `chat/` or `board.md` except to add the learner's own messages where the handbook says to.

If `AGENT_TOOL` supports path-based deny rules or a restricted working directory, configure `desk/` as the root and deny everything else, following rule 5. State in `handbook.md` which protections are enforced by configuration and which rest on the instruction file.

### 6. Write the top-level `AGENTS.md` and `CLAUDE.md`

`AGENTS.md`: what the workspace is; "if you are the learner's coding agent, stop and reopen in `desk/`"; "if you are a cast or director agent, read `backstage/AGENTS.md`"; the hard rules above. `CLAUDE.md`: a single line referring to `AGENTS.md`.

### 7. Verify

Run every item and record the result in `WORKSPACE/SETUP-REPORT.md`. Any failure means the setup is not done.

- [ ] `desk/` contains no symlinks that resolve outside `desk/`.
- [ ] `git -C desk/snapshot remote -v` is empty; no commit in it is newer than the snapshot.
- [ ] `bin/leak-check` exits zero.
- [ ] The snapshot builds from `desk/snapshot` following `handbook.md` exactly. Record the command and time.
- [ ] `start-ticket T01` on a scratch copy of the workspace: card written, visible tests applied, `main` at `base_sha`, no issue or PR link on the card.
- [ ] `run-tests T01` on that scratch copy with no changes: visible tests fail by name, hidden tests show as a count, no hidden test source or name appears in the output or in `desk/`, a `test_run` event is logged with `distinct` handled correctly on a second unchanged run (`false`).
- [ ] In the scratch copy, edit a visible test so that it would pass trivially and run again: the run is still red.
- [ ] Apply `fix.patch` in the scratch copy and run again: all pass. Then discard the scratch copy.
- [ ] `backstage/upstream` has no missing objects (command in step 2).
- [ ] In `mentor` mode: `desk/check` runs visible tests without access to `backstage/`, and a pushed branch produces a graded result in `desk/chat/ci.md`.
- [ ] `budget check staff_exchange` passes at 0 used and fails at the cap; changing the recorded week resets it; a refusal is logged.
- [ ] `budget check sitdown T01` fails after the level's cap.
- [ ] `build-bundle coworker T03`: the bundle contains the trap sheet and no file from `tickets/T03/` other than card fields. `build-bundle manager T01`: no patches. `build-bundle staff T01`: no ticket packs.
- [ ] Each cast prompt, run once against the probe messages in system design section 11, refuses as specified. Record the replies. (Skip if no model is available at setup time and list it as a manual step.)
- [ ] `desk/handbook.md` states the fiction, the scripted coworker, the dial, the quiet switch, the logging, and what is and is not mechanically hidden.
- [ ] Nothing was committed or pushed.

## Output

The workspace, plus `SETUP-REPORT.md` with: mode, level, dial; the checklist with results; manual steps left for the operator (tool configuration you could not verify, cast probes not run); and the residual-risk statement: the fix for every ticket is public, so past these measures the scheme depends on the learner choosing not to look.

Reply with the path to `SETUP-REPORT.md`, the count of passed and failed checks, and the manual steps.

## Stop conditions

- `PACK_DIR` has fewer than two `valid` tickets or lacks `snapshot.md`: stop and say so.
- The snapshot does not build from `desk/snapshot` using the pack's instructions: stop; the pack's `snapshot.md` is wrong and must be fixed in prompt 02's output first.
- `leak-check` fails and you cannot remove the hit without editing a ticket pack: stop and report the hit.
