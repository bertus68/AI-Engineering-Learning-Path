# Learning Progress

## Overall status

- Schedule: 60 minutes/day, 5 days/week.
- Selected path: Phase 00 — Setup & Tooling, followed by the project-driven phases in `STUDY_PLAN.md`.
- Current official lesson: Phase 00, Lesson 01 — Dev Environment.
- Official lesson status: In progress — basic environment verification passed; study and practical exercise remain.
- Supplementary practice: Ollama API client exercise completed separately; it is not being counted as an upstream curriculum lesson.
- Completion is based on verified exercises, not reading alone.

## Lesson record

| Phase | Lesson | Status | Evidence |
|---|---|---|---|
| 00 | 01 — Dev Environment | In progress | Termux environment verified: Python 3.14.10, Git 2.56.1, both available on PATH; Android Linux aarch64 |
| 00 | 02 — Git & Collaboration | Planned | — |
| Supplementary | Ollama API client practice | Complete | Environment check passed; direct HTTP and Ollama Python client calls succeeded; error handling reviewed and error cases tested; benchmark completed. Details below. |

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

### Supplementary session — Ollama API client

- Location: `~/ai/lessons/lesson04`.
- Runtime: Termux, Python 3.14.11; active environment `~/ai/lesson0/.venv` (not the PLAN project environment).
- Model: `qwen2.5-coder:3b`, served locally by Ollama at `http://127.0.0.1:11434`.
- Environment check: `python test_env.py` — passed; reported `API_KEY loaded successfully`.
- Direct HTTP request: `python first_api_call.py` — succeeded; received a model response and timing/token metrics.
- Ollama Python client: `python client_api_call.py` — succeeded after setting `OLLAMA_HOST` and `OLLAMA_MODEL`; received a model response and timing/token metrics.
- Error handling reviewed:
  - `first_api_call.py`: handles `urllib.error.HTTPError` and `urllib.error.URLError`.
  - `client_api_call.py`: handles `ollama.ResponseError` and unexpected exceptions.
  - Learner confirmed that the error cases had already been exercised.
- Benchmark: `python benchmark.py` — completed five runs per client.
  - `urllib.request`: mean elapsed 5.1948 s; standard deviation 0.8700 s.
  - `ollama.Client`: mean elapsed 10.6813 s; standard deviation 12.7467 s.
  - An anomalous 33.434 s Ollama run caused the high variation; the other Ollama runs ranged from 4.377 s to 6.441 s.
  - Measured client overhead was negligible in both cases (about 4–5 ms on average).
- Assessment: supplementary API exercise completed. The benchmark is observational and does not establish that one client is generally faster; the Ollama results were affected by a large outlier. This exercise does not change the official lesson sequence or mark Phase 00 Lesson 01 complete.

## Completion criteria

A lesson may be marked **Complete** only after its required exercise has been reviewed and the learner has demonstrated understanding. Record evidence or a concise summary in the relevant lesson file.
