# socratic-tutor (vendored)

Copied unmodified from [janestreet/agent_skills](https://github.com/janestreet/agent_skills/tree/master/socratic-tutor) at commit `45a7e47ad18b692e0df94df5619bc38b482f3d51`, under the MIT licence in `LICENSE.md` (copyright Jane Street). `SKILL.md` is their text.

## How this system uses it

The skill is the senior's **tutoring mode**, one of the ways the senior graduates into a mentor (see `docs/system-design.md`, section 4.3). The director wraps it with these rules, which override the skill where they conflict:

1. **Look back, never ahead.** Topics come only from concepts in the learner's closed tickets. A request to be taught the concept behind the open ticket is declined with "after you close it", so tutoring cannot bypass the hint ladder.
2. **Budgeted per arc, by level.** L1: a short quiz after each arc. L2: full sessions. L3 and up: the mentor 1:1 runs as a tutoring session.
3. **"just tell me" is logged** like hint rung 5.
4. **The skill map is evidence.** Its levels (0-5, raised only after two or more independent checks, one unprompted) go into `logs/` and can be cited in the promotion packet.
5. **"save state" blocks are written to `logs/tutor/`**, so the next session resumes from the file and not from the learner's paste.
6. The guard against starting a quiz on a one-off question stays: in DMs the senior is still terse.
