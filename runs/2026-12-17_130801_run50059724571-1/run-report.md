<!-- ci-quality-gates:run-report -->
## Run report

PR #22 · commit `7137974` · 2026-12-17 13:08 UTC · trigger: pull_request

**Result: ✅ PASSED — merge allowed**

**Test selection:** scope `full` — Shared, build or pipeline file changed (`.github/workflows/pr.yml`), so the full suite runs (3 changed files).

| Gate | Result | Measured | Threshold |
|---|---|---|---|
| Smoke | ✅ PASS | 5/5 passed (100%) | ≥ 100% pass, no retries |
| Contract | ✅ PASS | 4/4 passed (100%) | ≥ 100% pass, no retries |
| Critical tier | ✅ PASS | 9/9 passed (100%) | ≥ 100% pass, no retry credit |
| Non-critical tier | ✅ PASS | 11/11 passed (100%), flaky 0 (0%) | ≥ 80% pass, ≤ 20% flaky |

**Evidence:** [Run and artifacts (Allure results, Playwright traces, Surefire XML)](https://github.com/SamikshaPatel/ci-quality-gates/actions/runs/50059724571) · [CI contract](https://github.com/SamikshaPatel/ci-quality-gates/blob/713797438bfa53aa143ece98949554eaf3d4ec51/CI_CONTRACT.md) · [Gate config](https://github.com/SamikshaPatel/ci-quality-gates/blob/713797438bfa53aa143ece98949554eaf3d4ec51/quality-gates.yml) · [Allure report (every test, steps, screenshots)](https://samikshapatel.github.io/ci-quality-gates/runs/2026-12-17_130801_run50059724571-1/allure/) · [Run history](https://samikshapatel.github.io/ci-quality-gates/)
