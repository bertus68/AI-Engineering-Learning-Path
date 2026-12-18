# Learning Progress

## Overall status

- Schedule: 60 minutes/day, 5 days/week.
- Current phase: Phase 00 — Setup & Tooling.
- Current lesson: Lesson 01 — Dev Environment.
- Status: In progress — environment verification passed; lesson study and exercise remain.
- Completion is based on verified exercises, not reading alone.

## Lesson record

| Phase | Lesson | Status | Evidence |
|---|---|---|---|
| 00 | 01 — Dev Environment | In progress | Termux environment verified: Python 3.14.10, Git 2.56.1, both available on PATH; Android Linux aarch64 |
| 00 | 02 — Git & Collaboration | Planned | — |

## Session log

### Session 01 — Dev Environment

- Objective: understand the development environment's layers and inspect the current Termux setup.
- Changes made to environment: none.
- Verification commands:

```bash
python --version
git --version
command -v python
command -v git
uname -a
```

- Result:
  - Python: 3.14.10 — passed (requirement: 3.11+).
  - Git: 2.56.1 — passed.
  - Python executable: `/data/data/com.termux/files/usr/bin/python`.
  - Git executable: `/data/data/com.termux/files/usr/bin/git`.
  - Platform: Android/Linux, kernel 4.19.87, aarch64.
- Assessment: minimum beginner environment checks passed. No packages installed or system changes made. Lesson remains in progress pending study of the environment layers and the practical exercise.

## Completion criteria

A lesson may be marked **Complete** only after its required exercise has been reviewed and the learner has demonstrated understanding. Record evidence or a concise summary in the relevant lesson file.
