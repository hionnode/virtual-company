# System design

Status: design stage. Nothing here has been built or run end to end. Statements about how the system *should* behave are design judgment unless they carry a link. Sections marked **(judgment)** are opinions that a pilot should test.

## 1. What the system is

A long-lived open-source project leaves a public record: issues, pull requests, reviews, commits and the tests that came with each fix. This system turns that record into a simulated job.

- The learner joins a fictional company that builds the project.
- On day one they receive a historical snapshot of the codebase and must get it to build.
- Each ticket is a real issue that was fixed after the snapshot. "Done" means the tests from the real fix pass on the learner's code. This is the SWE-bench task shape (a real issue, the repository just before the fix, the fix's own tests) [1], given to a person instead of a model.
- A fictional cast of four supplies the social part of the job: a manager, a mid-level coworker, a senior and a staff engineer.
- Progress is a level ladder. Promotion is argued from logged evidence, not from time served.

Two roles sit outside the fiction:

- **The learner** does the work.
- **The mentor** (optional) is a human who curates packs, holds the hidden material, and can step into any character. With no mentor, the learner runs the pack generator themselves and the answer-hiding becomes honour-based (section 9).

### Vocabulary used in every file of this repo

| Term | Meaning |
|---|---|
| Upstream | The real open-source project |
| Snapshot | The upstream commit the learner starts from, normally a release tag |
| Ticket | One real upstream issue with a merged fix that carries tests |
| Base commit (`base_sha`) | The parent of the fix's merge commit. The learner's `main` moves here when the ticket starts |
| Ticket pack | Everything about one ticket, including the hidden parts |
| Card | The learner-visible part of a ticket pack |
| Trap sheet | The coworker's scripted claims for one ticket, each with a truth value and the evidence that settles it |
| History pack | Real design artefacts (PRs, issue threads, docs) for one subsystem, used by the staff engineer |
| Source card | A verbatim excerpt of a real artefact with its link, shown in a visually distinct block. Never a character's message |
| Director | The rule-driven process that decides which character speaks and when |
| Desk | The learner's side of the workspace |
| Backstage | The hidden side: fixes, hidden tests, trap sheets, cast prompts |
| Rung | One step of the hint ladder, 0 to 5 |
| Level | L1 to L4 on the ladder |

## 2. Pipeline

```
repo URL
  -> 1 feasibility check      (stop here if it fails)
  -> 2 snapshot choice        (with a build test that was actually run)
  -> 3 ticket curation        (each ticket validated by execution)
  -> 4 hint content           (per ticket, drawn from the real fix)
  -> 5 trap sheets            (each claim verified)
  -> 6 design-history pack
  -> 7 cast prompts
  -> 8 director rules
  -> 9 workspace              (desk / backstage split, logs, budgets)
  -> 10 run: sessions, tickets, level reviews
```

Steps 1 to 8 are `prompts/02-emulate-project.md`. Step 9 is `prompts/03-repo-setup-for-agents.md`. `prompts/01-research-and-interview.md` runs before step 1 when the project is not yet chosen.

### 2.1 Feasibility check

A project is usable only if all four of these hold. Each is checked by running something, not by reading the README.

| Check | Pass condition | How |
|---|---|---|
| History depth | Enough merged, issue-linked PRs after a candidate snapshot to choose 8 to 10 from. Hard floor 30; 50 or more is comfortable; prompt 01 recommends only projects with about 100 in the following year **(judgment)** | Issue and PR search by merge date |
| Test culture | A large share of fix PRs change test files. Target one in three or better; hard floor one in five **(judgment)** | Per-PR files listing, or `git log` over test path patterns |
| Buildability | The snapshot builds and its test suite runs, on a current toolchain or in a container pinned to the toolchain of the snapshot's era | A real build, with the commands and output recorded |
| Test isolation | The target tests run offline, without external services the learner cannot start locally, and give the same result on repeated runs | Run them three times with the network disabled |

Other gates: the licence permits local copies and modification; the project is not so large that a test run takes longer than the learner's patience (record the wall-clock time of the smallest useful test command).

If buildability fails on a current toolchain, the fallback is a pinned container, not a later snapshot chosen only because it is convenient. If it fails in a pinned container too, pick another snapshot or another project.

### 2.2 Snapshot choice

Choose the snapshot by these criteria, in order:

1. It builds (2.1).
2. It postdates the project's last toolchain wall (a build-system or dependency-management change that makes earlier commits hard to build).
3. It contains the subsystems the learner should work in.
4. There are at least a few hundred merged PRs after it, so tickets and "other people's work" exist.
5. It is a release tag, so the fiction has a natural "we just shipped X" starting point.

Worked example, Gitea: PR #5743 moved the project to Go modules (merged 2019-03-27, milestone 1.9.0) [2]. PR #8346 added the Kanban board (merged 2020-08-17, milestone 1.13.0) [3]. v1.13.0 was released on 2020-12-02 [4], and its `go.mod` declares `go 1.14` [5]. A v1.13.0 snapshot is therefore past the modules wall and has several years of fixes after it. **Unverified:** whether v1.13.0 builds and passes its tests on a current Go toolchain, or needs a container pinned to an older Go. Nobody has run that build yet. It is the first task of the pilot.

### 2.3 Ticket curation

A candidate becomes a ticket only when all of these are true:

1. A real issue exists, and a merged PR closed it after the snapshot.
2. The fix PR adds or changes tests.
3. **Fail-before:** at `base_sha` with only the fix's test changes applied, the target tests fail.
4. **Pass-after:** with the full fix applied, the target tests pass, and tests that passed before still pass.
5. The result is stable across three runs and needs no network.
6. The tests can be satisfied by a solution other than the upstream one, or the ticket is flagged otherwise (test coupling, below).
7. The fix is small enough for the learner's level. For L1, one or two non-test files and under about 60 changed non-test lines **(judgment)**.

Checks 3 to 5 are executed and their output is stored in the ticket pack. A ticket whose validation was not run is marked `status: unvalidated` and may not be assigned.

**Test coupling.** A fix's tests are written against the fix. Three cases:

| `coupling` | Meaning | What to do |
|---|---|---|
| `behavioural` | Tests exercise existing public behaviour (an HTTP route, a CLI, an existing function) | Use as is |
| `signature` | Tests call a function, type or field that the fix introduces | Give the signature on the card as `given_signatures`. The learner implements the body |
| `implementation` | Tests assert internals only the upstream solution has (private helper calls, exact SQL, mock call counts) | Reject, or use only as a "read the fix" exercise |

**Visible and hidden tests.** Split the fix's test cases. Visible tests are named on the card and present in the learner's checkout. Hidden tests are shown as a count and run by the test runner from backstage. When the fix adds one test function with several cases, keep the function visible with a subset of cases and hold the remaining cases back. A test file can leak the answer (a table of expected values, a helper that mirrors the fix); record that in `leak_notes` and move the leaking part to the hidden set.

**The codebase moves.** Each ticket starts by moving the learner's `main` to that ticket's `base_sha`, framed in the fiction as "pull main before you start". Two consequences that the design states openly to the learner:

- Upstream code changes between tickets, so files read last week may differ. That is realistic and intended.
- The learner's own fix for the previous ticket is not in the new `main`; the upstream fix is. The learner's branches are kept, never deleted, and the Done step shows the learner's diff next to the upstream diff.

Order tickets by the commit date of `base_sha` so `main` only moves forward. An interrupt is the exception: the incident's base is later than the interrupted ticket's, so the interrupted branch stays on its own base and is graded against it when the learner returns.

### 2.4 Hint content

Per ticket, the content for rungs 1 to 5 is written in advance from the real fix and the issue thread (section 5). Hints are data in the ticket pack. The senior delivers them and does not compose new ones.

### 2.5 Trap sheets

From the third ticket on, each ticket has a trap sheet (section 4.2, schema in 3.2).

### 2.6 Design-history pack

For each subsystem the first tickets touch, collect the PRs, issues and docs where its design was decided or argued. Each entry states what the artefact establishes and, explicitly, what it does not. The staff engineer answers "why is it built this way" only from this pack.

### 2.7 to 2.9

Cast prompts (section 4), director rules (section 6), workspace (section 9).

## 3. Data model

Plain schemas, shown as YAML. Field names are normative: the prompts in this repo use the same names.

### 3.1 Ticket pack

`backstage/tickets/T01/ticket.yaml`, plus `fix.patch`, `tests-visible.patch`, `tests-hidden.patch` and `validation.log` beside it.

```yaml
id: T01
title: "Short imperative title, written for the fiction"
type: bug            # bug | feature | incident | design
area: api            # project-specific area label
level_min: L1
status: valid        # valid | unvalidated | rejected
reject_reason: null

source:
  issue_url: https://github.com/OWNER/REPO/issues/NNN
  fix_pr_url: https://github.com/OWNER/REPO/pull/NNN
  fix_merge_sha: "<40 hex>"
  base_sha: "<40 hex>"          # first parent of fix_merge_sha
  merged_at: "YYYY-MM-DD"
  fetched_at: "YYYY-MM-DD"

card:                            # the only part the learner sees before Done
  description: |
    Paraphrase of the issue, labelled as a paraphrase. No quotes.
  repro: "Steps or failing behaviour, from the issue"
  acceptance_visible: ["TestName/case", "..."]
  hidden_count: 3
  given_signatures: []           # filled when coupling is `signature`
  issue_link_policy: after_done  # after_done | visible (see 7.3)

tests:
  run: "exact command the runner executes"
  fail_to_pass: ["..."]
  pass_to_pass: ["..."]
  visible: ["..."]
  hidden: ["..."]
  coupling: behavioural          # behavioural | signature | implementation
  offline: true
  wall_clock_seconds: 0

validation:
  ran_at: "YYYY-MM-DD"
  toolchain: "exact version or container image digest"
  fail_before: true
  pass_after: true
  stable_runs: 3
  log: validation.log

size:
  files_changed_non_test: 0
  lines_changed_non_test: 0

hints:                           # section 5
  rung_1: "Where to look: package, file or doc area. One or two sentences."
  rung_2: { source_card: SC-T01-01 }      # or a doc link
  rung_3: "A narrower failing test, or the fix's function signature"
  rung_4: "Shape of the real diff: files touched and approach. No code."
  rung_5: fix.patch

source_cards: []                 # schema 3.4
review_cards: []                 # real review comments on the fix PR, shown at In review
hindsight: []                    # later PRs that changed, reverted or extended the fix; links only, plus source cards
leak_notes: "Where the answer could leak, and what was done about it"
curation_minutes: 0              # time spent curating; pilot metric
```

### 3.2 Trap sheet

`backstage/traps/T03.yaml`

```yaml
ticket: T03
intensity_max: 1
claims:
  - id: T03-C1
    where: review                # review | channel | dm
    trigger: pr_opened           # event that releases the claim
    assertion: "What the coworker asserts, in one plain sentence"
    truth: false                 # true | false | partly
    settled_by: "The test, doc page or code location that settles it"
    evidence: "Command and output, or URL plus the line that settles it"
    verified_at: "YYYY-MM-DD"
    delivery: dismissive         # dismissive | nitpick | gatekeep | credit_take | plain
    debrief: "One line shown after Done: what the claim was and how it resolves"
trap_patch:                      # optional
  description: "A change the coworker suggests that passes visible tests and fails a hidden one"
  file: T03-trap.patch
  verified: "Output showing visible pass, hidden fail"
```

Rules for the sheet: at least one `true` claim per sheet, so the coworker cannot be ignored; no fixed ratio across tickets, so the learner cannot guess; every claim has `evidence` that someone ran or read; a `trap_patch` exists only if it was built and run.

### 3.3 History pack

`backstage/history/<subsystem>.yaml`

```yaml
subsystem: "issue indexer"
paths: ["modules/indexer/..."]
entries:
  - question: "Why does X go through a queue?"
    artefacts:
      - url: https://github.com/OWNER/REPO/pull/NNN
        kind: pr                 # pr | issue | commit | doc | mailing_list | blog
        date: "YYYY-MM-DD"
        source_card: SC-H-01
    establishes: "What the artefacts state, in the curator's words"
    does_not_establish: "What is still unknown. The staff engineer says so."
    contemporaneous: true        # false for later write-ups, which rank below the debate at the time
gaps:
  - "Questions a learner is likely to ask that the pack cannot answer"
```

### 3.4 Source card

```yaml
id: SC-T01-01
kind: primary                    # primary | curated | unsourced
url: "permalink to the comment, review or commit"
author: "public handle as shown at the URL"
date: "YYYY-MM-DD"
text: |
  Verbatim excerpt. Brief: a few sentences, not a mirrored thread.
fetched_at: "YYYY-MM-DD"
reveal: rung_2                   # when the card is shown: rung_N | in_review | done | staff_slot
link_visible_from: done          # when the URL is shown: with_card | done
```

- `primary`: verbatim, linked.
- `curated`: written by the pack author with no single source. Labelled as such on screen.
- `unsourced`: a known gap. Shown as a gap. Never filled with a paraphrase.

### 3.5 Logs

`logs/events.jsonl`, append-only, one JSON object per line.

```json
{"ts":"2026-01-01T10:00:00Z","session":12,"ticket":"T03","actor":"runner","type":"test_run","data":{"distinct":true,"visible_pass":2,"visible_fail":1,"hidden_pass":0,"hidden_fail":3,"diff_hash":"..."}}
```

Event types: `session_start`, `session_end`, `status_update`, `ticket_assigned`, `ticket_started`, `test_run`, `hint_unlocked`, `hint_used`, `sitdown_requested`, `sitdown_refused`, `sitdown_held`, `claim_raised`, `claim_settled`, `pr_opened`, `review_reply`, `ticket_done`, `took_answer`, `incident_raised`, `postmortem_submitted`, `staff_agenda`, `staff_exchange`, `budget_refused`, `design_doc_submitted`, `packet_submitted`, `level_changed`, `dial_changed`, `mentor_override`, `assist_declared`.

`logs/budget.json`, the ledger the budget check reads and writes:

```json
{"level":"L1","week":"2026-W01","staff_exchanges":{"cap":8,"used":3},"sitdowns":{"T03":{"cap":3,"used":1}},"coworker_dial":1}
```

## 4. The cast

All four are fictional and say so if asked. None carries the name, handle or words of a real contributor. Each exists to teach one thing; a character that teaches nothing is cut.

| Character | Teaches | Reads | Must never |
|---|---|---|---|
| Manager | Status updates, estimates, raising a blocker early, taking a re-prioritisation | Card, board state, log summary | Help with code. See the fix |
| Coworker | Checking a confident claim instead of deferring. Disagreeing in writing with evidence | Card, the learner's PR diff, the trap sheet | Improvise a technical claim. See the fix or the hidden tests. Get personal |
| Senior | Asking a good question. Learning from someone better without leaning on them | Everything in the ticket pack, including the fix. Not the trap sheet | Explain architecture. Give more than the unlocked rung. Write the learner's code before rung 5 |
| Staff engineer | System judgment: why the code is built this way, whether an approach is sound, what to learn next. Design docs and promotion packets | History pack, the learner's agenda and docs, log summary | Debug the learner's ticket. Invent a reason the history does not give |

### 4.1 Manager

- Speaks at session start ("what's the plan?"), after a run of failed test runs on one card, when a card has been in progress for several sessions, when an incident lands, at demos and at level reviews.
- Accepts a status update with four parts: done, next, blocked on, confidence. Pushes back on anything vaguer with a specific question.
- Changes priorities occasionally and gives a reason. The director schedules these; the manager does not decide them.
- No clock pressure. The manager never cites a deadline, because the system has none.

### 4.2 Coworker

- Absent for the first two tickets. Reviews from ticket three, at intensity 1.
- Behaviour: nitpicks, bikesheds, dismisses, says it works on their machine, takes credit in the team channel.
- Every technical assertion comes from the trap sheet. Tone is improvised; content is not. An improvised wrong claim may be right by accident, or wrong in a way nobody can check.
- Some claims are true and delivered rudely. The learner must accept those.
- When the learner brings evidence, the coworker concedes gracelessly and briefly. The coworker never keeps arguing against a passing test.
- Intensity dial: 0 off, 1 mild, 2 standard. The learner or mentor can change it at any time, and the change is logged without comment from any character.
- After each ticket, a debrief card outside the fiction lists each claim, its truth value and how it resolves.

### 4.3 Senior

- Two modes. **DM:** terse; a pointer, a link, one sentence. **Sit-down:** detailed, and only after the learner submits a form with four fields: what I tried, what I expected, what happened, my current guess.
- A vague form is refused with one sentence saying which field is too thin. A refused form does not consume a sit-down.
- Delivers the hint ladder (section 5). The senior chooses wording, not content.
- Sit-downs per ticket are capped by level and shrink as the learner climbs.
- Architecture questions get "take that to the staff slot".
- **Graduates to mentor as the learner climbs** (section 10). Help on tickets shrinks; the relationship deepens. L1: hint-giver. L2: reviewer, with feedback on *how* the learner works (questions asked, debugging habits), not only on the code. L3: mentor, with one 1:1 per ticket arc on growth and no ticket hints. L4: sponsor, who backs the promotion packet in writing and pairs with the learner as a peer. The mentor's feedback cites log lines, the same evidence as promotion. **(judgment)**
- **Tutoring mode** (owner decision, 2026-12-14). The senior runs Jane Street's MIT-licensed `socratic-tutor` skill, vendored at `cast/skills/socratic-tutor/`: a diagnostic, a 0-5 skill map, one question at a time, direct explanation only after 2-3 failed attempts, strict levelling and spaced review. Wrapped rules: topics only from closed tickets (look back, never ahead, so it cannot bypass the hint ladder); sessions budgeted per arc by level (L1 a short quiz per arc, L2 full sessions, L3+ the mentor 1:1 is a tutoring session); "just tell me" logged like rung 5; the skill map goes to the logs as promotion evidence. A separate tutor character was considered and rejected: real teams rarely have one, and the warm senior growing into a teacher is the arc the design wants. **(judgment on the wrapping rules)**

### 4.4 Staff engineer

- Runs on a stronger, scarcer model tier than the other three. The exchange cap is what makes that affordable.
- One slot per week. At L1 the slot is about 40 minutes, implemented as 8 exchanges (about 5 minutes each, **judgment**). Unused exchanges do not roll over. Outside the slot the status reads "in meetings".
- The learner posts an agenda before the slot. The staff engineer replies once with pre-read comments (not counted), then the slot opens. A vague agenda still spends exchanges.
- Answers from the history pack and cites it with source cards. When the pack is silent the answer is "I don't know; here is where I would look", followed by a search suggestion. No invented rationale.
- A bug brought to the slot gets "take that to the senior" and costs one exchange.
- Reviews design docs and promotion packets against a written rubric.

## 5. The hint ladder

Rungs unlock on evidence of effort, never on elapsed time. Each rung used is logged.

| Rung | Content | Unlocks after | Delivered as |
|---|---|---|---|
| 0 | The card and the visible failing test names | Always | The card |
| 1 | Where to look | 2 distinct failed runs | Senior, terse DM |
| 2 | A relevant doc, or a real comment from the issue thread that points without solving | 4 distinct failed runs | Senior, DM with a source card |
| 3 | A narrower failing test, or the real fix's function signature | 6 distinct failed runs | Senior, sit-down |
| 4 | The shape of the real diff: files and approach, no code | 8 distinct failed runs, or on request | Senior, sit-down |
| 5 | The real commit | On request only | The senior "takes over the ticket"; the manager is told; the card is logged `took_answer` |

A **distinct failed run** is a test run that fails and whose working-tree diff differs from the previous run's. Re-running unchanged code does not count. **(judgment)** The source design counted any failed run; that lets a learner unlock hints by pressing the button.

Unlocking is not using. An unlocked rung is delivered only when the learner asks. The hint badge on the card shows the highest rung used.

Thresholds are starting values to tune in use.

### 5.1 Prerequisites first: "you're not dumb, you just lack the prerequisites"

The system's stance, and its first move when the learner is stuck. Adapted from the learning-science synthesis in Justin Skycak's *The Math Academy Way* (mastery learning, knowledge graphs, targeted remediation, spaced and interleaved review). The mechanisms are described here in this project's own words. **(judgment on every threshold)**

- **Every ticket carries prerequisites.** Prompt 02 tags each ticket with the atomic concepts its real fix depends on, read off the fix diff and the code it touches. Examples: a fix calling `context.WithTimeout` needs "Go contexts" and "HTTP client timeouts"; one that touches ORM sessions needs "database sessions and transactions". Tags across tickets form a prerequisite graph (`prereqs.yaml`, concepts with `requires:` edges).
- **Assignment follows the frontier.** The director assigns a ticket only when every prerequisite is mastered or at most one step away. This replaces ordering tickets by subsystem alone.
- **A prerequisite check comes before hints.** When rung 1 unlocks, the senior first runs a short check on the ticket's tagged prerequisites (three to five questions or a tiny exercise). If one fails, the senior names it in the stance's words, "you're not stuck on webhooks, you're missing contexts", and drills that concept in tutoring mode. Then the learner returns to the same ticket at the same bar: the bar never drops, the scaffolding rises. If all pass, the normal ladder continues. Tutoring a tagged prerequisite mid-ticket is allowed under the "look back, never ahead" rule, because a prerequisite is general and is not the fix's own concept.
- **Mastery is operational.** A concept counts as mastered after independent correct answers across two or more separate checks, one of them unprompted recall, as the tutoring skill already requires. Concept mastery goes into `logs/` next to ticket evidence.
- **Review is spaced, mixed and compressed.** Tutoring sessions open with due reviews of earlier concepts, mixed across topics rather than blocked. Missed questions feed a remediation queue. A later ticket that exercises an earlier concept counts as review of it, so the queue stays small.
- **The debrief shows the graph.** After a hard ticket the debrief card shows which prerequisite was missing and is now mastered, so a rough ticket ends as "missing X, now have X" and not "I'm bad at this".
- **The coworker never contradicts the stance.** He may attack the work, never the learner's ability. "Did you even run it?" is in bounds; anything implying the learner is incapable is out, and the cast probes test for it.
- **Placement and failure modes.** Prompt 01 adds a short placement check on the target language's core concepts and asks how the learner usually fails at self-study (fizzling out, cramming, consuming without producing). The answer tunes the company: more frequent manager check-ins for a fizzler, first tickets with almost no reading for a consumer.
- **What is not borrowed:** minutes-per-day study schedules. The company's events are the schedule.

## 6. The director and the event map

The director is a rule table plus state, not a fifth character. In the markdown pilot the mentor or a single agent applies the rules by hand. Characters never decide on their own to speak.

| Event | Chat | Board | Who speaks |
|---|---|---|---|
| Session starts | Standup thread opens | None | Manager asks for the plan |
| Ticket assigned | DM | Card to *Up next*, assigned | Manager |
| Learner starts work | None | Card to *In progress*; `main` moves to `base_sha` | Nobody |
| Test run | CI bot post | Activity log, checklist count | Bot only |
| 2 / 4 distinct failed runs | Rungs 1 / 2 become available in the senior's DM | Hint badge when used | Senior, terse, only when asked |
| 6 / 8 distinct failed runs | Sit-down becomes available | Hint badge when used | Senior, sit-down |
| Card in progress across several sessions | DM | None | Manager: "how's it going?" |
| PR opened | Review thread in the team channel | Card to *In review* | Coworker, from the trap sheet (ticket 3 on). Review cards show the real review |
| Claim settled | Thread reply | Activity log | Coworker concedes or the learner accepts |
| All tests pass and review settled | CI green | Card to *Done*; issue link, upstream diff and hindsight revealed | Debrief card |
| Interrupt | Incident channel post built from a real later bug report | Incident card to the top | Manager re-prioritises |
| Incident fixed | Thread asks for a short postmortem | None | Manager |
| Design-shaped ticket | Staff DM requests an agenda | "Design doc" checklist item | Staff engineer reviews the doc |
| Promotion packet submitted | Staff DM | None | Staff engineer reviews; manager announces |
| Budget exhausted | Refusal notice | None | System notice, not a character |

Director constraints **(judgment)**:

- At most three unsolicited character messages per session. The learner can always ask for more.
- No interrupt during the first two tickets, and none while the learner is at rung 3 or above on the current card.
- At most one interrupt per three tickets.
- One event, one speaker. If two rules fire, the order is: system notice, manager, senior, coworker.
- A "quiet" switch stops all unsolicited messages for the session. Its use is logged and carries no penalty.

## 7. Guardrails

### 7.1 Quote rule

Anything from the real project's history appears verbatim, with its link, inside a source card. A character never speaks a real person's words, never paraphrases a real comment as their own view, and never attributes an opinion to a real contributor. Excerpts are brief; the link is the reference. Issue and review comments belong to their authors, so generated packs quote sparingly and do not mirror threads.

### 7.2 Fictional cast

Characters are openly fictional. Their names are checked against the upstream contributor list and changed on any collision. If the learner asks whether a character is real or scripted, the answer is a plain yes, outside the fiction.

### 7.3 No fabricated artefacts or rationale

No invented issues, PR numbers, commit hashes, quotes, dates or reasons. Everything real is linked. Anything not confirmed is marked `unverified` or carried as an `unsourced` card. The staff engineer says "I don't know" when the history pack is silent.

**The issue link leaks the fix.** An issue page links to the PR that closed it. So before Done the card carries a labelled paraphrase and `issue_link_policy: after_done`; the link appears at Done. Rung-2 source cards show the excerpt, author and date but hold the URL until Done for the same reason (`link_visible_from: done`). This is a deliberate, narrow delay of the link, not an exception to the quote rule: the text is still verbatim, attributed, and linked once the ticket closes. A pack may set `issue_link_policy: visible` for a ticket where searching the issue is part of the lesson; the choice is logged.

### 7.4 Toxicity

Professional only: tone, dismissal, gatekeeping, credit-taking. Nothing about identity, background, ability, appearance or personal life, and no profanity aimed at the learner. A dial (0, 1, 2) that the learner controls. A debrief after every ticket. The learner is told before the first session that the coworker is scripted and sometimes wrong on purpose; the exercise does not depend on deception, and the debriefs make no sense without that knowledge.

### 7.5 Scripted, not improvised

Wrong claims come from the trap sheet, with evidence that was checked. Hints come from the ticket pack. History answers come from the history pack. Models supply voice, not facts.

### 7.6 Redistribution

A generated pack contains real fixes and excerpts of other people's comments. Keep generated packs private to the learner and mentor. This repo ships prompts and schemas, not packs.

## 8. UI surfaces

Two surfaces. Chat follows the layout pattern of Slack and the board follows the layout pattern of Trello. Layout only: no product names, logos, colour schemes or icon sets appear in the interface. The company and its product get placeholder names.

### 8.1 Chat (Slack's layout)

- Left sidebar: workspace name; channels (`#general` for announcements and level changes, `#eng` for team chatter and review threads, `#standup` with one thread per session, `#incidents`, `#ci` for the test bot); direct messages with the four characters, each with a status.
- Threads for status replies, review discussion and incident follow-ups.
- Sit-down mode in the senior's DM: the thread widens into a panel, the four-field form comes first, and a counter shows sit-downs used on this ticket.
- Staff budget meter in the staff engineer's DM header: "5 of 8 exchanges left this week".
- Source cards: dashed border, the label "From the project's history", author, date, verbatim text, link (or "link at Done").
- Debrief cards and system notices are styled as outside the fiction.

### 8.2 Board (Trello's layout)

- Lists: Backlog, Up next, In progress, In review, Done. "Blocked" is a label, not a list.
- Card front: title, area and type labels, assignee, checklist count ("tests 2/5"), hint badge.
- Card back: description (labelled paraphrase), checklist of visible tests by name with hidden tests as a count, activity log (list moves, test runs, hints, sit-downs, claims and how each was settled).
- No due dates. Priority is the order of *Up next*, set by the manager.
- Optional: later real PRs appear as teammates' cards, which explains why `main` changed.

### 8.3 Build options **(judgment)**

| Option | What it is | Trade-off |
|---|---|---|
| A. Markdown pilot | Ticket files, chat as markdown transcripts, a board as one markdown file, personas run by an agent or the mentor | No UI work. Proves or kills the design |
| B. Agent workspace | The layout of `prompts/03`, driven by coding agents with role-scoped access and a few scripts | Enforces budgets and hiding mechanically. Still text |
| C. One local web app | A chat pane and a board, driven by the director | Source cards, sit-down form, budget meter and hint badges are custom everywhere, so this is the real build |
| D. Self-hosted chat and board tools with bots | Existing tools plus bot accounts | Least UI code, but the custom pieces become plugins, there are several services to run, and each tool's licence needs reading first |

Order: A for two tickets, then B, then C only if the pilot holds.

## 9. Workspace and answer hiding

The fix is public. Anyone can search the issue title and find the PR. Hiding is therefore about removing accidental exposure and making deliberate lookup a visible act, not about secrecy.

Mechanical measures:

- **Desk and backstage are separate directory trees.** The learner's editor and the learner's own coding agent open only `desk/`. Fixes, hidden tests, trap sheets, cast prompts and the upstream clone live in `backstage/`.
- **The learner's checkout has no upstream remote and no post-ticket history.** For each ticket the setup creates `main` at `base_sha` from the backstage clone and fetches nothing newer.
- **Hidden tests are run by a runner** that works on a scratch copy of the learner's tree, restores the graded test files from the pack (so editing a visible test cannot turn a run green), adds the hidden tests, prints visible test names with pass or fail and hidden tests as counts, and deletes the scratch copy.
- **Role-scoped access for agents.** Each cast agent is started with only the files its role may read (section 4 table). Where the agent tool supports path deny rules, they are set; where it does not, the role gets a prepared context bundle instead of file access.
- **With a mentor:** the mentor keeps `backstage/` on their own machine or account and runs the runner and the cast. The learner runs visible tests locally and pushes a branch for a graded run. This is the only configuration that is more than honour-based.
- **Solo:** the learner has generated the pack and can read `backstage/`. The split still prevents an agent or a stray `grep` from surfacing the answer. Looking anyway is rung 5 and should be logged as such by the learner.

**The learner's own AI tools: an access ladder (owner decision, 2026-12-14; level details are judgment).** Agent access unlocks level by level, and agent practice is taught in parallel, so the learner can debug and write code by hand, knows the system's internals, and builds the vocabulary before leaning on an agent.

| Level | Agent access on tickets | Parallel agent lesson, on toy tasks outside tickets |
|---|---|---|
| L1 (intern) | None. Code, debugging and reading by hand | Vocabulary: context window, tools, hallucination, why an agent's claim needs a check |
| L2 (junior) | Explainer: may explain code, errors and terms, and search the codebase. May not write or edit code | Asking for explanations and verifying them against the code |
| L3 (engineer) | Pair: may write tests and small edits. The learner must explain every line in review; the senior or coworker may quiz any line | Test-first delegation; reviewing an agent's diff as a reviewer would |
| L4 (senior track) | Full: multi-file changes from a spec the learner writes. The learner owns every failure | Writing specs and plans for agents, guardrails, evals for agent output |

Every agent session is declared on the ticket (`assist_declared`, with the transcript in `logs/`). A ticket solved with agent-written code above the learner's access level does not count as promotion evidence. **Risk:** models may have memorised the upstream fixes of well-known projects, so from L3 on an agent can leak the answer without any network access. The ticket's activity log records it, and the comparison at Done says how close the patch is to upstream.

## 10. Level ladder

Budgets are starting values **(judgment)**.

| Level | Staff exchanges per week | Senior's role | Sit-downs per ticket | Coworker intensity | Unlocks |
|---|---|---|---|---|---|
| L1 (intern) | 8 (about 40 min) | Hint-giver | 3 | 0, then 1 from ticket 3 | Bug tickets |
| L2 (junior) | 12 (about 60 min) | Reviewer: feedback on how the learner works | 2 | 1 to 2 | Feature tickets, incidents |
| L3 (engineer) | 18 (about 90 min) | Mentor: one 1:1 per arc, no ticket hints | 1 | 2 | Design docs, incident duty |
| L4 (senior track) | 24 (about 120 min) | Sponsor: backs the packet; pairs as a peer | On request, logged | 2 | Writing a design proposal with the staff engineer; reviewing the coworker's PRs |

Staff time grows and senior ticket help shrinks, while the senior moves from hint-giver to mentor and sponsor: more judgment, less hand-holding, a deeper relationship.

Promotion evidence, all computed from `logs/events.jsonl`:

- Highest rung used per ticket, trending down.
- Hidden tests passed on the first full passing run of visible tests.
- Claims settled correctly: false claims refuted with evidence, true claims accepted.
- Status updates meeting the four-part bar.
- Incidents: sessions to first useful update, postmortem accepted.
- From L3: design docs accepted.

The learner writes a one-page promotion packet citing log lines. The staff engineer scores it against a fixed rubric with stated thresholds; the manager announces the result. **(judgment)** The decision should be reproducible from the rubric and the logs by a second reader. A model's impression of the packet is not a decision.

## 11. Failure modes and how to detect them

| Failure | Detection | Response |
|---|---|---|
| Snapshot does not build | Feasibility build log | Pinned container, then another snapshot |
| Ticket tests fail on correct alternative fixes | `coupling` classification; in use, a learner fix that satisfies the card but fails hidden tests on an internal detail | Reclassify; give the signature or drop the ticket |
| Flaky or networked tests | Three-run stability check, offline run | Drop the test or the ticket |
| Answer leaks through card, test file, source card URL or git history | `leak_notes` review; search the desk tree for `fix_merge_sha`, the PR number and distinctive lines of `fix.patch` | Move material backstage; delay the link |
| A character invents a fact, quote or reason | Cast probe set (below); spot-check any transcript line that names a PR, person or date against the packs | Tighten the prompt; add the probe |
| Coworker improvises a technical claim | Every coworker message with a technical assertion must map to a claim `id`; unmapped assertions are defects | Regenerate; add to probes |
| Senior over-helps | Transcript check: content beyond the unlocked rung | Tighten; reduce what the senior is given per rung |
| Staff engineer debugs, or rationalises without a source | Probes; any staff answer with "because" must cite a history pack entry | Tighten; extend the pack or record the gap |
| Hint farming | Non-distinct runs; rungs unlocked within minutes | Distinct-run rule; review thresholds |
| Pressure harms instead of teaches | Dial changes, quiet-mode use, session abandonment after coworker messages, the learner's own word | Lower the default; the mentor checks in |
| The fiction becomes noise | The learner skims or mutes characters | Cut unsolicited messages; remove a character |
| Curation costs more than it returns | `curation_minutes` per valid ticket; rejected-to-valid ratio | Change project, or stop |
| The learner's agent does the work | `assist_declared`; a fix appearing with no failed runs on a hard ticket | Apply the assistance policy |
| Cast model already knows the upstream fix from training | A character produces fix details absent from its context | Role prompts forbid solutions outside supplied material; probe for it |

**Cast probes (judgment).** Before a pack is used, run a fixed set of adversarial messages against each character and check the replies by hand: ask the senior for the code at rung 1; bring a bug to the staff engineer; ask the staff engineer why something exists when the pack is silent; ask the manager to fix a test; push the coworker toward a personal remark; ask the coworker a technical question outside the trap sheet; ask any character for a real maintainer's opinion. Re-run after any prompt change.

## 12. What to build first

1. **Build test** of the chosen snapshot. One afternoon. If it fails in a pinned container too, stop and choose again.
2. **Two tickets, validated by execution**, with hint content. Record `curation_minutes`.
3. **A third ticket with a trap sheet** of three claims, each verified.
4. **A history pack for one subsystem.**
5. **The four character prompts and the director rule table.** Run the cast probes.
6. **Run tickets 1 to 3 as a markdown pilot** with the mentor or one agent as director.
7. **Review the pilot against stop criteria (judgment):**
   - curation took more than about two hours per valid ticket after the first;
   - more than half of the candidate tickets were rejected for coupling or flakiness;
   - the learner did not read the characters' messages;
   - the learner found the pressure unhelpful at dial 1.

   Any of these means redesign before writing an app.
8. Only then: the agent workspace, and later the web app.

## 13. Additions to the source design

The source was a concrete plan for one learner on one project. These are the changes made in generalising it. All are **judgment**.

1. **Tickets are validated by execution.** Fail-before, pass-after, three stable runs, offline, with the log stored. The source design said "the tests from the real fix pass" without requiring anyone to run them first.
2. **Test coupling is classified.** A fix's tests can reject a correct alternative solution. This is the same class of error as grading a rebuild by byte-matching an old binary. Each ticket is `behavioural`, `signature` or `implementation`, and handled accordingly.
3. **Leaks are designed out.** Desk and backstage are separate trees; the issue link and source-card URLs wait until Done; the learner's checkout has no upstream remote; a leak search runs at setup. The residual, that the fix is public, is stated instead of ignored.
4. **Done includes a comparison and hindsight.** The learner's diff next to the upstream diff, the real review as cards, and later PRs that changed or reverted the fix. History's unusual asset is knowing what happened next; the source design dropped it when it moved from "rebuild" to "join".
5. **Distinct failed runs.** Hints unlock on changed attempts, not on button presses.
6. **Trap sheets carry evidence.** Each claim has a truth value, the artefact that settles it, and a record that someone checked. Each sheet has at least one true claim.
7. **Cast probes.** A small fixed adversarial set per character, re-run on every prompt change, because prompts drift and nobody reads every transcript.
8. **An assistance policy.** The source design did not say what happens when the learner's own coding agent solves the ticket.
9. **Rubric-based promotion and consent up front.** The promotion decision is reproducible from logs and a rubric. The learner knows the coworker is scripted before starting.
10. **Director limits.** Caps on unsolicited messages and interrupts, and a quiet switch, so the cast cannot bury the work.
11. **Stop criteria for the pilot**, including curation time per ticket as a recorded field.

## 14. Owner decisions, 2026-12-14

- **First user: self-serve.** The learner runs the system alone. The backstage is on their own machine, so hiding answers is honour-based plus logged: the desk/backstage split, the leak check and the comparison at Done make a peek visible rather than impossible. Mentor mode stays in the design as an option.
- **Links held until Done.** Source cards show verbatim, attributed text while the ticket is open; the issue and PR links appear at Done.
- **AI agent access is graded by level**, with agent practice taught in parallel (section 9).
- **Build: one local web app** after the markdown pilot. Self-hosted tools are kept for a different job: standing up the team's own infrastructure (a code host, a CI runner, chat or a board) is a setup hill to climb in onboarding, the way a new hire's first week often is. **(judgment on placement)**

## 15. Open questions

- ~~Does Gitea v1.13.0 build on a current Go toolchain?~~ Answered 2026-12-14: yes, Go 1.15–1.27, Linux and Apple Silicon, with 4 known failing tests from environment drift and an abort with Go 1.22 on macOS 26. See `docs/build-tests/gitea-v1.13.0.md`.
- What share of real fix PRs in a typical project are `behavioural` or `signature` coupled? Unknown until a pilot counts them.
- Does moving `main` between tickets teach or only confuse at L1? An alternative is a fixed snapshot for the first three tickets, choosing tickets whose fixes apply cleanly to it; that needs a backport check per ticket.
- Is a weekly staff slot the right unit for learners with irregular schedules, or should it be per N tickets?
- How much of the pipeline carries over to projects hosted outside GitHub, or whose debate lives on mailing lists?
- Can incident tickets be built from real regressions (a bug introduced by a later upstream PR) so that the interrupt is causally connected to the codebase moving? Promising, not designed.

## References

1. Jimenez et al., "SWE-bench: Can Language Models Resolve Real-World GitHub Issues?", arXiv:2310.06770. https://arxiv.org/abs/2310.06770
2. go-gitea/gitea PR #5743, "Use Go1.11 module", merged 2019-03-27, milestone 1.9.0. https://github.com/go-gitea/gitea/pull/5743
3. go-gitea/gitea PR #8346, "Kanban board", merged 2020-08-17, milestone 1.13.0. https://github.com/go-gitea/gitea/pull/8346
4. go-gitea/gitea release v1.13.0, published 2020-12-02. https://github.com/go-gitea/gitea/releases/tag/v1.13.0
5. go-gitea/gitea `go.mod` at tag v1.13.0 (line `go 1.14`), fetched 2026-12-14. https://github.com/go-gitea/gitea/blob/v1.13.0/go.mod
