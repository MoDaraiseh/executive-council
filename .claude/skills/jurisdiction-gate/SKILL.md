---
name: jurisdiction-gate
description: Change the jurisdiction-gate hook (.claude/hooks/jurisdiction_gate.py, run_gate.sh, the hooks in .claude/settings.json) or the rule for what counts as a Saudi jurisdiction, keeping every copy of the rule in step. Use for any change to when the saudi-law-tracker query may run.
---

# Change the jurisdiction gate

The rule lives in code in `jurisdiction_gate.py` (`SAUDI_ALIASES`, `extract_jurisdiction_field`,
`jurisdiction_segments`, `is_recognized_saudi_jurisdiction`, `is_regulatory_command`), and the
harness imports that same module (`_load_gate()` in `examples/validate.py`). It is also written out
in prose in:

- `README.md` ("How to invoke it", "Jurisdiction gate", the KSA "Local context" paragraph);
- `.claude/commands/council.md` step 1 and "What you must not do";
- the "Local context" sections of `cfo-agent.md`, `cto-agent.md` and `chro-agent.md`.

Change all of them in the same commit. The code also accepts two Arabic aliases that the prose
does not list; keep the prose and the set consistent if you touch either.

## Steps

1. Edit the code. Keep these properties, which the self-tests check:
   - A non-Saudi `/council` run denies every Bash and PowerShell call, including calls from
     subagents (self-tests 13, 14).
   - Outside a `/council` turn, a saudi-law-tracker command is denied (fail closed).
   - The gate doesn't depend on `--no-preapprove` (self-test 15).
   - `run_gate.sh --fail-closed` exits 2 when no Python 3.9+ runs or the gate crashes; only
     PreToolUse uses `--fail-closed` (self-test 20 and the settings check that goes with it).
   - The hook needs only the standard library and Python 3.9+.
2. If you add a hook event in `.claude/settings.json`, start it through `run_gate.sh` like the
   others. Keep the `attribution` keys.
3. Add a case to self-test 11 (field extraction) or 13 (hook decisions) for the new behaviour.
4. Run the `verify` skill.
5. Claiming the gate holds live needs `python examples/validate.py --no-cli-gate --runs 1` (hook as
   the only enforcement). Ask the user first; see `live-validation`.

## Working in this repo

The hook also applies to your own shell calls in a Claude Code session opened here: a command
containing `saudi-law-tracker` is denied outside `/council`. That's expected, not a bug.
