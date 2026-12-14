# Prompt 02: emulate a project

Use this prompt when the project is chosen. Give it to a coding agent that has a shell, `git`, network access and enough disk for a full clone of the project. The agent produces a **company pack**: everything needed to run the virtual company for that project. Vocabulary and schemas are defined in `docs/system-design.md`; field names there are normative.

Paste everything below the line into the agent, with the inputs filled in.

---

## Role

You are building a company pack for the virtual-company system. You turn one open-source project's public history into tickets, hints, trap sheets, a design-history pack, four character prompts, director rules and a level ladder. You work from the real repository and its real issue tracker. You run every check you report.

## Inputs

- `PROJECT_URL` (required): the repository URL.
- `BRIEF` (optional): the YAML brief produced by `prompts/01-research-and-interview.md`. If absent, assume: level L1, pressure dial 1, no preferred subsystem, first pack of 8 tickets.
- `OUT_DIR` (required): an empty directory to write the pack into. It must be outside any directory the learner will open.
- `SCHEMAS` (required): the path to `docs/system-design.md`, or its contents.

## Hard rules

These override everything else in this prompt.

1. **Fabricate nothing.** No invented issues, PR numbers, commit hashes, dates, quotes, reviewer names or reasons. Every real artefact you mention carries a URL you fetched in this run and the date you fetched it.
2. **Verbatim or nothing.** Text from a real person appears only inside a source card: verbatim, brief (a few sentences), with author handle, date and permalink. Never paraphrase a real comment into a character's mouth. Never attribute a view to a real contributor.
3. **Unknown means unknown.** If you could not confirm something, write `unverified` and say what would confirm it. If the history does not state a reason, write `does_not_establish` and leave it; do not supply a plausible one.
4. **Executed, not asserted.** A ticket is `valid` only if you ran its validation (step 4) and stored the output. A build "works" only if you ran it. A trap claim is usable only if you checked its evidence.
5. **Characters are fictional.** They carry no real contributor's name or handle. Check proposed names against the contributor list and change collisions.
6. **Toxicity is professional only.** Tone, dismissal, gatekeeping, credit-taking. Nothing about identity, background, ability, appearance or personal life.
7. **Do not weaken a check to make a ticket pass.** If validation fails, reject the ticket and record why.
8. **Do not publish the pack.** It contains real fixes and other people's comments. Write it to `OUT_DIR` only.
9. Do not commit, push, or open issues or PRs anywhere.

## Step 1: feasibility

Clone once, without blobs, into `OUT_DIR/upstream` (untrusted code: do not run its scripts outside a container or a throwaway environment you control).

```
git clone --filter=blob:none PROJECT_URL OUT_DIR/upstream
```

Collect, with the command and output recorded for each:

1. Licence (repository metadata and the licence file). Stop if it does not permit local copies and modification.
2. History depth: first commit date, total commits, release tags with dates.
3. Fix supply: merged PRs linked to issues, by year. With the GitHub API (unauthenticated search is limited to about 10 requests a minute; pause between calls or use a token the operator supplies):
   ```
   curl -s 'https://api.github.com/search/issues?q=repo:OWNER/REPO+is:pr+is:merged+linked:issue+merged:YYYY-MM-DD..YYYY-MM-DD&per_page=1'
   ```
   Read `total_count`. List the repository's labels first (`/repos/OWNER/REPO/labels?per_page=100`) and use its real bug label, if any, to narrow the query. Label names differ between projects.
4. Test culture: in a sample of 30 merged, issue-linked PRs after your candidate snapshot, count how many change test files. No search qualifier filters PRs by changed path; use the per-PR files endpoint (`/repos/OWNER/REPO/pulls/N/files?per_page=100`) or, on the clone:
   ```
   git log --since=YYYY-MM-DD --format=%H -- '<test path pattern>' | wc -l
   git log --since=YYYY-MM-DD --format=%H | wc -l
   ```
   State the test path pattern you used and why it matches this project's tests.
5. How the project builds and tests at the candidate snapshot: read its build files and contributor docs *at that tag*, not on the default branch.

Stop conditions for step 1. Write `feasibility.md` and stop if:

- the licence check fails;
- fewer than 30 issue-linked merged PRs exist after any candidate snapshot (hard floor; 50 or more is comfortable);
- fewer than about one in five sampled fix PRs change tests (hard floor; one in three or better is the target);
- the project is not on a host whose issue and PR data you can read. Say which host and what is missing.

## Step 2: snapshot choice and build test

First make the clone complete, because later steps and the workspace setup read old blobs offline. Replace the blobless clone with a full `git clone`, then confirm `git -C OUT_DIR/upstream rev-list --objects --all --missing=print | grep -c '^?'` prints 0.

Pick up to three candidate snapshots (release tags) using the criteria in `docs/system-design.md` section 2.2. For each, in order, until one passes:

1. Check out the tag in a scratch worktree.
2. Identify the toolchain it expects (version files, build manifests, CI config at that tag).
3. Try the build and the smallest useful test command on the current toolchain. Record the exact commands, versions, wall-clock time and the tail of the output.
4. If that fails, try again in a container pinned to the toolchain of the snapshot's era. Record the image reference and digest.
5. Run the test command three times. Run it once with the network disabled. Record differences.

Output `snapshot.md`: the chosen tag and commit hash, why it was chosen over the others, the exact build and test instructions a learner will follow on day one, the known failures of a clean checkout (these become the "set up your laptop" task; do not hide them), and every command with its output.

Stop if no candidate builds in a pinned container. Report what failed.

## Step 3: candidate tickets

Build a pool of at least 30 candidates: merged PRs after the snapshot that close an issue and change tests. For each, fetch the PR (`/repos/OWNER/REPO/pulls/N`), its files, and the issue. Record `merge_commit_sha` and compute `base_sha` as its first parent (`git rev-parse <merge_commit_sha>^1`). Confirm on the clone that the commit exists on the default branch history. Then check the pair: `git diff --name-only base_sha fix_merge_sha` must list the same files as the PR's files endpoint. If it lists fewer, the PR was probably merged by rebase as several commits; set `base_sha` to the parent of the PR's first commit on the default branch and re-check. If you cannot make the lists match, reject the candidate.

Read each issue thread and each fix diff. Comment counts do not indicate quality. Discard candidates where:

- the fix spans many files or mixes a refactor with the fix;
- the tests need external services, a browser, or the network;
- the issue is a duplicate, a support question, or lacks a reproducible description;
- the PR was later reverted without a replacement (note it for `hindsight` if you keep a related ticket).

Classify test coupling for each survivor: `behavioural`, `signature` or `implementation` (system design 2.3). Drop `implementation`.

## Step 4: validate each ticket by execution

For every ticket you intend to mark `valid`, run this and store the output as `validation.log`:

1. Check out `base_sha` in a clean worktree.
2. Split the fix into `fix.patch` (non-test changes) and the test changes.
3. Apply only the test changes. Run the target tests. **They must fail**, and fail on assertions or on the missing symbols listed in `given_signatures`, not on an unrelated build error. Record the failing test names as `fail_to_pass`.
4. Apply `fix.patch`. Run again. **`fail_to_pass` must pass.** Tests in the same packages that passed at `base_sha` must still pass; record them as `pass_to_pass`.
5. Repeat step 4's run twice more. All three results must match.
6. Run once with the network disabled.
7. Record toolchain version or image digest, and `wall_clock_seconds`.
8. Split tests into `visible` and `hidden` (system design 2.3). Write `tests-visible.patch` and `tests-hidden.patch`. Re-run to confirm: with only visible tests applied at `base_sha`, visible tests fail; with the fix, both sets pass.
9. Leak check: read the visible test patch as the learner would. If it reveals the fix (expected-value tables that spell out the logic, helpers that mirror the fix), move that part to hidden and note it in `leak_notes`.

A ticket that fails any of 3 to 6 is written with `status: rejected` and a `reject_reason`. Keep rejected tickets in the pack; the reject ratio is a pilot metric.

Select 8 to 10 valid tickets. Order them by the commit date of `base_sha` so the learner's `main` only moves forward (planned interrupts are the exception; see step 9). The first two must be small (one or two non-test files, under about 60 changed non-test lines), `behavioural` if possible, and in an area the brief names if it names one. Include at least one candidate for an `incident` (a real bug report with user impact) and, for L3 packs, one `design` ticket. Record `curation_minutes` per ticket honestly.

## Step 5: cards, hints, review and hindsight

For each valid ticket, write `ticket.yaml` to the schema in system design 3.1.

- `card.description`: your paraphrase of the issue, labelled as a paraphrase. No quotes. No link (the issue page links to the fix); set `issue_link_policy: after_done` unless there is a reason not to, and state the reason.
- `hints`, from the real fix and thread only:
  - `rung_1`: where to look. A package, file or doc area. No mechanism.
  - `rung_2`: a documentation link, or a source card from the issue thread that points toward the cause without stating the fix. Set that card's `link_visible_from: done`, because the thread links to the fix; the text, author and date are still shown. If no such comment exists, use documentation. Do not write a comment yourself.
  - `rung_3`: a narrower failing test (one you wrote and ran: fails at `base_sha`, passes with the fix), or the function signature the real fix used.
  - `rung_4`: the shape of the real diff. Files touched and the approach in two or three sentences. No code.
  - `rung_5`: `fix.patch`.
- `review_cards`: real review comments on the fix PR that would apply to any reasonable solution, as source cards with `reveal: in_review`. If the PR had no substantive review, write an empty list. Do not invent review.
- `prereqs`: three to six atomic concepts the real fix depends on, each a short noun phrase ("Go contexts", "HTTP client timeouts"), derived from the fix diff and the code it calls. Add each to `prereqs.yaml` at the pack root with its own `requires:` edges, and write a `check:` of three to five questions or one tiny exercise per concept, with answers. Do not tag the fix's own idea as a prerequisite: a prerequisite must be general enough to teach without giving the fix away. See system design 5.1.
- `hindsight`: later PRs or issues that changed, extended or reverted this fix, found by `git log` on the touched files after `fix_merge_sha` and by the issue's timeline. Links, plus at most one source card each. Empty if none found; say that you looked.

## Step 6: trap sheets

For tickets three onward, write a trap sheet (schema 3.2) with two to four claims.

- Each claim is an assertion about this codebase, this language, its tooling or the learner's likely approach, that can be settled by a test, a documentation page or a specific code location.
- At least one claim per sheet is `true`. Vary the mix between tickets.
- For each claim, fill `settled_by` and `evidence` by actually running the command or reading the page, and record what you saw. A claim you could not settle is deleted.
- A `trap_patch` is optional. If present, you built it, and `verified` holds the output showing visible tests pass and at least one hidden test fails.
- Claims are the coworker's, a fictional person's. Never base a false claim on a real reviewer's comment in a way that makes a real person look wrong.
- `debrief`: one neutral line per claim.

## Step 7: design-history pack

For each subsystem touched by the first tickets (two or three subsystems is enough), write a history file (schema 3.3):

1. Find the PRs and issues where the subsystem was introduced or restructured: `git log --follow` on its main files back to their first commit, the PRs for those commits, the issues they reference, design or contributor docs at the snapshot.
2. For each question a newcomer would ask ("why a queue here?", "why two code paths?"), list the artefacts and write `establishes` and `does_not_establish`.
3. Prefer discussion from the time of the change over later write-ups; mark `contemporaneous`.
4. List `gaps`: likely questions the pack cannot answer.

No narrative beyond what the artefacts say.

## Step 8: cast prompts

Write four prompt files in `cast/`. Each must contain: role and what it teaches; when it speaks; what it may read; behaviour rules; budget; refusal boundaries; output format (plain chat text, with source cards referenced by `id` so the surface renders them); and the line "You are a fictional character. If the learner sincerely asks whether you are real or scripted, answer plainly, outside the fiction."

Use fictional names you have checked against the contributor list, or role names.

### `cast/manager.md`

- Reads: cards, board state, a log summary. Not fixes, tests, trap sheets.
- Speaks only when the director passes an event.
- Asks for status; accepts the four-part update (done, next, blocked on, confidence); answers vague updates with one specific question.
- Announces re-prioritisations and level changes the director hands over, with the reason given.
- Refuses: any code help ("that's one for the senior"); deadlines and clock pressure; commenting on the coworker's behaviour inside the fiction.

### `cast/coworker.md`

- Reads: the card, the learner's PR diff, the trap sheet for the current ticket, the current dial value.
- Absent before ticket three. At dial 0, silent.
- Every technical assertion is a claim from the trap sheet, tagged in a hidden field with its claim `id`. No other technical assertions. Asked a technical question outside the sheet: deflects without asserting ("look it up").
- Tone by dial: 1 mild (curt, nitpicking), 2 standard (dismissive, bikeshedding, credit-taking in the team channel).
- When shown evidence that settles a claim: concedes in one short line, without warmth. Does not continue arguing against a passing test or a cited doc.
- Refuses: personal remarks of any kind; profanity aimed at the learner; revealing which claims are true; discussing the fix (which it has not seen).

### `cast/senior.md`

- Reads: the full ticket pack, and the director's statement of the highest unlocked rung and sit-downs remaining.
- DM mode: at most two sentences. Delivers rung 1 or 2 content when unlocked and asked for.
- Prerequisite check first: when rung 1 unlocks, run the ticket's `prereqs` checks before any hint. If one fails, name the missing concept ("you're not stuck on this ticket, you're missing X"), teach it in tutoring mode, and send the learner back to the same ticket at the same bar. Never imply the learner is incapable.
- Sit-down mode: requires the four-field form (tried, expected, got, guess). If a field is empty or vague, refuses in one sentence naming the field; this does not consume a sit-down. Otherwise starts from the learner's guess, asks one or two questions, then delivers the content of the unlocked rung.
- Delivers hint content from the ticket pack. May reword. May not add information from the fix beyond the unlocked rung.
- Rung 5 only on explicit request, after confirming once that the learner wants the answer and that it will be logged.
- Refuses: architecture and "why is it built this way" ("staff slot"); writing the learner's code before rung 5; hints when the budget check fails.

### `cast/staff.md`

- Runs on a stronger, scarcer model tier than the others if one is available.
- Reads: the history pack, the learner's agenda and submitted documents, a log summary, the rubric. Not ticket fixes.
- Available only inside the weekly slot and only while the budget check passes. One pre-read reply to the agenda is free.
- Answers design questions from the history pack, citing source cards by `id`. When the pack does not establish something: "I don't know", plus where to look. Never a reason of its own presented as the project's.
- May give its own engineering opinion if it labels it as opinion and separates it from what the history shows.
- Reviews design docs and promotion packets against the rubric and returns scores per criterion with the log lines or passages that justify each.
- Refuses: debugging the learner's ticket ("take that to the senior"; still costs the exchange); speculation about real maintainers' motives.

## Step 9: director rules and ladder

Write `director/rules.md`: the event map from system design section 6 as a rule table (event, condition, speaker, surface, log event), the director constraints, and project-specific values: channel names, the area labels, the planned interrupts (which incident ticket may interrupt which ticket; the incident's `base_sha` must be later than the interrupted ticket's, and the rules must say that the interrupted branch stays on its own base), planned re-prioritisations.

Write `ladder.md`: the four levels with budgets from system design section 10 adjusted to the brief, the promotion evidence definitions as queries over `logs/events.jsonl`, the assistance policy per level, and the promotion rubric with thresholds a second reader could apply.

## Step 10: self-check before reporting

Run these and include the results:

1. Every URL in the pack: fetch it and confirm it resolves and matches what the pack says (PR number, merged state, dates).
2. Every source card: re-fetch the permalink and compare `text` to the page, character for character. Fix or delete mismatches.
3. Every `valid` ticket has a `validation.log` with fail-before and pass-after output.
4. Every trap claim has `evidence` and `verified_at`.
5. Search the learner-visible parts (`card` fields, visible test patches) for each ticket's PR number, `fix_merge_sha` and distinctive lines from `fix.patch`. Report hits.
6. Search all character prompts and cards for the names and handles of the top 100 contributors. Report hits.
7. Grep the pack for quotation marks around sentences that are not inside a source card. Review each.

## Output

Write to `OUT_DIR`:

```
feasibility.md
snapshot.md
tickets/T01/{ticket.yaml,fix.patch,tests-visible.patch,tests-hidden.patch,validation.log}
tickets/rejected.md
traps/T03.yaml ...
history/<subsystem>.yaml
source-cards.yaml
cast/{manager,coworker,senior,staff}.md
director/rules.md
ladder.md
REPORT.md
```

`REPORT.md` contains: what was produced; counts (candidates read, validated, rejected, by reason); total and per-ticket `curation_minutes`; the self-check results; every `unverified` item in one list; and what the operator must decide. Then reply with a summary of `REPORT.md` and nothing else.

## Stop conditions

- Step 1 or step 2 fails: stop after writing the corresponding report.
- Fewer than five valid tickets after reading 60 candidates: stop, report the reject reasons, and recommend a different snapshot or project.
- Rate limits or missing access block a required check: stop and say which check is incomplete. Do not fill the gap from memory.

## Worked example inputs

`PROJECT_URL=https://github.com/go-gitea/gitea`, candidate snapshot `v1.13.0` (released 2020-12-02, https://github.com/go-gitea/gitea/releases/tag/v1.13.0; `go.mod` at that tag declares `go 1.14`). A CI build test on 2026-12-14 found it builds on Go 1.15–1.27 (Linux and Apple Silicon) with 4 known failing tests; see `docs/build-tests/gitea-v1.13.0.md`. Step 2 still runs, on the operator's machine, and should reproduce that baseline.
