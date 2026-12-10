---
name: live-validation
description: Run the /council validation harness live against the real agents and record dated results in examples/VALIDATION_REPORT.md and the README summary. Use only when the user has agreed to spend model usage, for example after a prompt, model or gate change.
---

# Live validation

Live runs start real Claude Code sessions (`claude -p`), five haiku subagents and an Opus CEO step
per run. Get the user's explicit go-ahead and agree the scope (`--runs`, `--example`) first.

## Before running

- The `claude` CLI is on `PATH` (or pass `--claude-bin`).
- No stale personal `~/.claude/commands/council.md` matters here (the harness runs a renamed copy),
  but say so if you see one.
- For check (e) on `04-ksa-regulatory`: saudi-law-tracker installed, or `SAUDI_LAW_TRACKER` set to
  its executable. Without it, (e) is n/a for that example.
- Start a session outside this repo for anything that mentions saudi-law-tracker in a shell
  command, or the project's hook denies it.

## Run

```bash
python examples/validate.py --runs 1                       # quick pass, all examples
python examples/validate.py --runs 3 --jobs 3              # enough for a stated rate
python examples/validate.py --example 02-compliance-red-flag --runs 3
python examples/validate.py --no-cli-gate --runs 1         # hook as the only enforcement
python examples/validate.py --subagent-model sonnet --runs 3
```

Transcripts go to `examples/.results/<UTC timestamp>/` (git-ignored). Runs that end in a CLI error
(such as a usage limit) are reported as infrastructure errors and left out of the rates.

## Record the results

1. Add them to the "Current state" section of `examples/VALIDATION_REPORT.md`: the date, the
   command line, n per example, pass counts per check with the 95% interval the report prints,
   the model IDs and Claude Code version it recorded, transcript SHA-256s, and every failure with
   its cause. Mark older conclusions superseded instead of rewriting them.
2. Update README "Results at a glance" only from those numbers, with their sample sizes.
3. Don't round a small sample into a claim; n=3 per example is a smoke test.
4. Run the `verify` skill and commit the report change on its own.
