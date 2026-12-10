---
name: verify
description: Run executive-council's checks exactly as CI does (ruff lint, ruff format, the 20 offline harness self-tests). Use before every commit and after any change to examples/validate.py, the hook, the agents, the command or the examples.
---

# Verify

CI (`.github/workflows/ci.yml`) runs these on Ubuntu and Windows with Python 3.13. Run them from
the repository root.

1. Ruff, at the version CI pins (a different minor version can format differently):
   ```bash
   pip install "ruff>=0.17,<0.18"
   ruff check . && ruff format --check .
   ```
   If format fails, run `ruff format .` and review the diff. Rules come from `ruff.toml`
   (line length 120, EXE, DTZ, PLW1510, RUF059).
2. Harness self-tests, offline (no `claude` CLI, no model usage):
   ```bash
   python examples/validate.py --self-test; echo "exit=$?"
   ```
   Every self-test must print `PASS` and the exit code must be 0. Don't pipe it into `tail` or
   `grep` without checking the exit code; a pipe hides a failure.
3. If you edited `examples/validate.py`, check it is still executable in git:
   `git ls-files -s examples/validate.py` should start with `100755`.
4. If you edited `.claude/settings.json`, check it parses: `python -m json.tool .claude/settings.json`.

## What this does not cover

- Whether the agents and the CEO step still behave: that takes live runs (`live-validation`
  skill), which cost real model usage and need the user's go-ahead.
- Check (e) of the positive-path example needs the saudi-law-tracker CLI; without it the live
  harness reports (e) as n/a.

## After pushing

```bash
gh run list -R MoDaraiseh/executive-council --workflow ci.yml --limit 1
gh run watch -R MoDaraiseh/executive-council <run-id> --exit-status
```
