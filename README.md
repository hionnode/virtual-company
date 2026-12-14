# virtual-company

Turn a long-lived open-source project's public history into a simulated job.

> **You're not dumb. You just lack the prerequisites.** When the learner is stuck, the system's first move is to find the missing prerequisite and teach it, never to lower the bar or blame the learner.

The learner joins a fictional company that builds a real project. They are onboarded onto a historical snapshot of its codebase and work real issues that were fixed after that snapshot. A ticket is done when the tests from the real fix pass, the same task shape SWE-bench uses to evaluate models ([arXiv:2310.06770](https://arxiv.org/abs/2310.06770)), given to a person. Around the work sits a fictional cast of four:

| Character | What they do | What it teaches |
|---|---|---|
| Manager | Asks for status. Re-prioritises | Status updates, estimates, raising a blocker early |
| Mid-level coworker | Curt, dismissive, and scripted to be wrong some of the time | Checking a confident claim instead of deferring to it |
| Senior | Brilliant and supportive. Terse in DMs, detailed when you sit down with a written account of what you tried. Grows into a mentor; tutors past concepts with a vendored Socratic-tutor skill | Asking a good question. Delivers the hint ladder |
| Staff engineer | A stronger, scarcer model. About 40 minutes a week at entry, more as you climb | Design judgment, grounded in the project's real design history |

Progress is a level ladder earned from logged evidence: hints used, hidden tests passed, coworker claims correctly settled, quality of status updates.

## Status

Design stage. This repository contains a design document and three prompts. There is no application code, and no part of the system has been run end to end. The worked example (Gitea at v1.13.0) has not been build-tested on a current Go toolchain.

## Who it is for

- Someone learning to work in a large codebase they did not write, who wants practice with review, status reporting and asking for help, not only with code.
- A mentor who wants to set this up for a learner and hold the hidden material.
- People building learning tools who want a concrete design to argue with.

## How the pieces fit

```
prompts/01-research-and-interview.md   not sure what you want: interview + project research -> a brief
prompts/02-emulate-project.md          project URL (+ brief) -> company pack: feasibility report,
                                       snapshot, validated tickets, hints, trap sheets, history pack,
                                       cast prompts, director rules, ladder
prompts/03-repo-setup-for-agents.md    company pack -> a workspace where agents play the cast and
                                       the answers stay out of the learner's view
docs/system-design.md                  the design: pipeline, data model, cast, hint ladder, event map,
                                       guardrails, failure modes, what to build first
```

## Quick start

1. Read `docs/system-design.md` sections 1, 4, 5 and 7.
2. If you have not chosen a project, give `prompts/01-research-and-interview.md` to an agent with network access. It interviews you, checks candidate projects, and produces a brief.
3. Give `prompts/02-emulate-project.md` to a coding agent with the project URL and the brief. It starts with a feasibility check and a real build test of an old snapshot, and stops if either fails.
4. Run the first two or three tickets by hand as a markdown pilot (system design, section 12) before setting up anything else.
5. If the pilot holds, give `prompts/03-repo-setup-for-agents.md` to a coding agent to create the workspace.

## Rules the design does not bend

- Every ticket is a real issue with a real, linked fix, and is validated by running the fix's tests before and after.
- Text from the project's history appears only verbatim, attributed and linked, in a visually distinct source card. Characters never speak a real person's words.
- The cast is openly fictional. No character carries a real contributor's name.
- No invented rationale. When the history does not say why, the answer is "I don't know".
- The coworker's wrong claims are scripted and checked in advance, not improvised. The toxicity is professional only, has a dial the learner controls, and is debriefed after every ticket.
- Generated company packs contain real fixes and other people's comments. Keep them private; do not publish them.

## Worked example

Gitea is used as the example throughout. Facts cited: Go modules arrived in [PR #5743](https://github.com/go-gitea/gitea/pull/5743) (merged 2019-03-27, milestone 1.9.0); the Kanban board in [PR #8346](https://github.com/go-gitea/gitea/pull/8346) (merged 2020-08-17, milestone 1.13.0); [v1.13.0](https://github.com/go-gitea/gitea/releases/tag/v1.13.0) was released on 2020-12-02. 

**Build test (2026-12-14):** v1.13.0 builds on Go 1.15 through 1.27, on Linux and on Apple Silicon. 54 of 56 test packages pass; the 4 failing tests fail because of OpenSSH dropping DSA, an expired date window and a live GitHub API call, not because of Go. Avoid Go 1.22 on macOS 26. Full report and raw logs: [`docs/build-tests/gitea-v1.13.0.md`](docs/build-tests/gitea-v1.13.0.md).

## Credit

This design grew out of a design conversation about learning from the real history of open-source projects, and was generalised from one concrete plan into the project-agnostic system described here.

## Licence

MIT. See `LICENSE`.
