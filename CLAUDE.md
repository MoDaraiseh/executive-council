# CLAUDE.md — executive-council

Never add Co-Authored-By trailers, 'Generated with Claude Code' lines, or session links to commits, PR descriptions or tags.

See [README.md](README.md) for what this project is, how to invoke `/council`, the decision logic,
the human-review requirement, and how `context/` works. In short: `/council` sends one decision to
five C-suite subagents (CFO, COO, CMO, CTO, CHRO), each reading only its own `context/<role>/`
folder, and a CEO step on Opus combines their JSON replies into one verdict. A hook reads the
`jurisdiction:` field in code and allows the saudi-law-tracker query only for a Saudi decision.

## Rules that always apply

- Decision support only. Never remove the human-review sentence or the "not legal advice" scope.
- Never invent a figure. Pass rates, run counts, model IDs and dates in README.md and
  examples/VALIDATION_REPORT.md come from real `examples/validate.py` runs, with their date.
- Live harness runs call the `claude` CLI and spend real model usage: run them only with the
  user's explicit go-ahead. `--self-test` is offline and free.
- `context/<role>/` is for real, often sensitive documents and is git-ignored apart from each
  `README.md`; never commit anything else there. Example fixtures live under
  `examples/<NN-name>/context/` and are fictional.
- The jurisdiction rule is one rule in several places; change them together (see the
  `jurisdiction-gate` skill).
- Commit in small, focused steps, authored as the repository owner. Push only when asked.

## Commands (repo root; Python 3.10+ for the harness, 3.9+ for the hook)

```bash
pip install "ruff>=0.17,<0.18"                    # what CI pins
ruff check . && ruff format --check .             # lint + format (ruff.toml, line length 120)
python examples/validate.py --self-test           # 20 offline self-tests, as CI runs them
python examples/validate.py --runs 1              # LIVE: all 4 examples once (needs claude CLI)
python examples/validate.py --example 04-ksa-regulatory --runs 3
```

While Claude Code runs in this project, the jurisdiction-gate hook is active for your own shell
calls too: outside a `/council` run it denies any command that contains `saudi-law-tracker` (even a
`cd` into that repo). Run such commands from a session opened elsewhere.

## Skills (`.claude/skills/`)

- `verify`: ruff and the offline self-tests, as CI runs them; before every commit.
- `add-example`: add a worked decision under `examples/` with its expected outcome and fixtures.
- `change-council-prompts`: edit an agent or the `/council` command without breaking the schemas
  the harness checks.
- `jurisdiction-gate`: change the hook, its launcher or the Saudi-jurisdiction rule everywhere it
  is stated.
- `live-validation`: run the harness live and record the results in VALIDATION_REPORT.md.

The harness copies `.claude/` into each run's workspace but leaves `skills/` out (self-test 16),
so these skills never reach a scored council run.

## Layout

- `.claude/commands/council.md`: the CEO step (`model: opus`), its process, decision logic and
  exact output JSON.
- `.claude/agents/{cfo,coo,cmo,cto,chro}-agent.md`: the five subagents (`model: haiku`, tools
  `Read, Grep, Glob`), each with the 5-field reply schema; cfo/cto/chro have a KSA "Local
  context" section.
- `.claude/hooks/jurisdiction_gate.py` + `run_gate.sh`: the gate, registered in
  `.claude/settings.json` for UserPromptSubmit, PreToolUse (fails closed), PostToolUse and
  SessionEnd.
- `context/<role>/README.md`: what belongs in each role's folder.
- `examples/NN-name/`: `decision.md` (starts with `jurisdiction:`), `expected.json`, optional
  `context/<role>/` fixtures. `examples/validate.py`: the harness and its self-tests.
  `examples/VALIDATION_REPORT.md`: dated live results. `examples/.results/`: raw transcripts
  (git-ignored).

## Conventions

- Python files: ruff defaults plus EXE, DTZ, PLW1510, RUF059 (`ruff.toml`), target py310.
  `validate.py` stays executable (mode 100755 in git) and uses UTC timestamps.
- CI (`.github/workflows/ci.yml`): Ubuntu and Windows, Python 3.13, ruff + `--self-test`. Actions
  are pinned to full commit SHAs.
- Keep VALIDATION_REPORT.md's "Current state" section first; older entries stay as the dated
  record and are marked superseded, not rewritten.
