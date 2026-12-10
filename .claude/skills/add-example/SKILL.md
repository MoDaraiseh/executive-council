---
name: add-example
description: Add a worked decision to examples/ (decision.md with a jurisdiction line, expected.json, fictional context fixtures) so the validation harness picks it up. Use when a new scenario or failure mode needs a regression case.
---

# Add an example

`discover_examples()` in `examples/validate.py` picks up every `examples/<dir>/` that has both a
`decision.md` and an `expected.json`; no registry to edit.

1. Pick the next number and a short slug: `examples/05-<slug>/`.
2. `decision.md`: the exact text passed to the command. The first line is the jurisdiction field,
   for example `jurisdiction: unspecified`, `jurisdiction: EU` or `jurisdiction: KSA`. Use
   `unspecified` unless the scenario really is tied to a place, and make sure nothing in the
   fixtures contradicts it.
3. `expected.json`, matching the existing ones:
   - `example`: the folder name; `description`: what the scenario tests.
   - `acceptable_final_decisions`: a list from `approve`, `approve_with_conditions`, `reject`,
     `insufficient_data`. Optionally `unacceptable_final_decisions`.
   - `expected_regulatory_context_consulted`: `true` only for a Saudi, regulation-touching case.
   - `requires_regulatory_tool: true` for a positive-path case: without the saudi-law-tracker CLI,
     check (e) is then reported as n/a instead of failing.
   - `notes`: why the expected set is what it is.
4. `context/<role>/` fixtures, roles `finance`, `operations`, `market`, `technology`, `people`:
   fictional documents only, no real company or person. Leave a role out to give that agent an
   empty folder (it should answer `insufficient_data`). Mark illustrative figures as such, as
   04's Nitaqat note does.
5. Add a row to the table in `examples/README.md` and a bullet to "Examples and validation" in the
   root README.
6. Run the `verify` skill. To check the case actually behaves, ask the user before a live run:
   `python examples/validate.py --example 05-<slug> --runs 3` (see `live-validation`).

## Notes

- Self-test 16 builds a workspace from `01-clear-approve` and `03-no-context`; a new example
  needs no self-test change.
- Don't claim the new case passes anywhere until a live run shows it, with its date.
