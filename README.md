# Deadline Sentinel

An OpenMinion 0.1 agent that guards hackathon and bounty deadlines. It reads
a JSON deadline list, computes urgency with deterministic tools (the model
narrates, the tools do the arithmetic — hours-left numbers are never
hallucinated), asks for human approval before marking anything done, and
keeps a durable session so tomorrow's brief knows what you asked today.

Built for Cortensor Hackathon #5 with `openminion==0.1.27`.

**Demo:** [docs/demo/deadline-sentinel-demo.mp4](docs/demo/deadline-sentinel-demo.mp4)
· **Submission:** [DoraHacks BUIDL 55463](https://dorahacks.io/build/55463)
· **Status:** submitted, awaiting judging (checked 25 Dec 2026; see
[STATUS.md](STATUS.md) for open upstream PRs and honest limits).

## Run

```bash
python3 -m venv .venv && .venv/bin/pip install "openminion==0.1.27"
# Configure any provider (local Ollama shown; hosted presets work too):
ollama pull qwen2.5:0.5b
OPENMINION_HOME=$PWD .venv/bin/openminion setup --provider ollama --model qwen2.5:0.5b --no-chat
# Daily brief:
OPENMINION_HOME=$PWD NO_PROXY=localhost,127.0.0.1 .venv/bin/python src/deadline_sentinel.py
# Mark something done (write tool -> approval prompt; --approve to allow):
OPENMINION_HOME=$PWD .venv/bin/python src/deadline_sentinel.py --approve \
  "Mark 'Cortensor Hackathon #5 submission' done"
```

Deadlines live in `data/deadlines.json` (`name`, `due` ISO-8601 with
timezone, `kind`, `done`). Edit freely; the agent re-reads it every run.
The bundled entries are the builder's real December 2026 deadlines,
refreshed 25 Dec 2026: past entries are marked done (the Terminal 3
entry closed unsubmitted — see that repo's README), and the remaining
entries are upcoming at refresh time. Replace them with your own
deadlines before relying on the brief.

## How it uses OpenMinion

- **Tools**: `urgency_report` is `@tool(min_scope="READ_ONLY", idempotent=True)`
  and runs without confirmation; `mark_done` is a plain write tool, so the
  default action policy asks for approval first (see demo).
- **Forced first tool call**: `forced_tools=["urgency_report"]` guarantees the
  brief is grounded in computed numbers before the model writes a word.
- **Sessions**: fixed `session_id="deadline-sentinel"` gives durable
  continuity across runs.
- **Provider neutrality**: same code runs on Ollama locally or any hosted
  preset from `openminion setup --list-providers`.

See `docs/SDK_WORKFLOW.md`, `docs/BUILDING_BLOCKS_TESTED.md`, and
`docs/WHAT_WE_LEARNED.md`.

## Submission and upstream follow-through

- DoraHacks BUIDL: https://dorahacks.io/build/55463
- Cortensor community-projects PR (open):
  https://github.com/cortensor/community-projects/pull/286
- OpenMinion bug reports and fix PRs (open, not merged as of 25 Dec 2026):
  issues https://github.com/openminion/openminion/issues/1299 and
  https://github.com/openminion/openminion/issues/1301, fix PRs
  https://github.com/openminion/openminion/pull/1300 and
  https://github.com/openminion/openminion/pull/1302, coordinated in
  https://github.com/openminion/openminion/issues/1306
- Private security report: filed through the OpenMinion repository's
  private vulnerability reporting; public tracking (sanitized summary
  only) at https://github.com/openminion/openminion/issues/1308

MIT license — see [LICENSE](LICENSE).
