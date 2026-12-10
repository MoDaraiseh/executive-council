---
name: change-council-prompts
description: Edit a C-suite agent (.claude/agents/*-agent.md) or the /council command (.claude/commands/council.md) without breaking the reply schemas, the jurisdiction rule or the human-review requirement the harness checks. Use for any prompt, model or decision-logic change.
---

# Change the agents or the /council command

1. Read the file you are changing and the matching constants in `examples/validate.py`:
   - Subagent reply: `SUBAGENT_SCHEMA_FIELDS` (`role`, `recommendation`, `confidence`,
     `key_risks`, `key_benefits`) and `SUBAGENT_OPTIONAL_FIELDS` (`conditions`).
   - Council verdict: `COUNCIL_SCHEMA_FIELDS` and `COUNCIL_SUMMARY_KEYS`. The command's
     "Output format" block must list exactly these fields; check (c) fails on any extra one.
   - Values: `RECOMMENDATION_VALUES`, `CONFIDENCE_VALUES`, `SUBAGENT_ROLE_VALUES`.
   A schema change means changing the prompt, those constants, the README's schema text and the
   self-test fixtures (`_good_subagent_reply`, `build_*_transcript`) together.
2. Keep what the README promises:
   - Each agent reads every file under its own `context/<role>/` and returns `insufficient_data`
     if the folder is empty.
   - The near-veto on compliance, security or legal objections, and `insufficient_data` as a
     signal, not a vote.
   - The human-review sentence inside `reasoning` for `approve` / `approve_with_conditions`.
   - KSA-specific items are weighed only when the `jurisdiction:` field is Saudi (cfo, cto, chro).
     Their wording of the rule must match the hook; see `jurisdiction-gate`.
3. Model lines: agents use `model: haiku` and the command `model: opus`. `command_model()` in the
   harness reads the command's line, and self-test 15 expects `opus`. Change a model only with
   live evidence (README "Subagent model" section).
4. Run the `verify` skill.
5. Prompt changes only show their effect in live runs. Ask the user before running
   `python examples/validate.py --runs 1` (or `--runs 3` for a claim), then record the result
   (`live-validation` skill).

## Pitfalls

- A personal `~/.claude/commands/council.md` overrides the repo's command in interactive use
  (README "Known issues"). The harness runs a renamed copy, so test through the harness.
- JSON with a raw newline inside `reasoning` breaks check (c); keep the "Reminder" instructions
  about `\n`.
