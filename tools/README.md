# libretto-tools

Deterministic verification tooling for Libretto runs — the reader side of
`contracts/receipt.md` (`libretto.receipt.v1`). No LLM involved; output is
byte-stable across invocations.

**This package is optional.** Running `.libretto` programs never requires it —
the spec core stays zero-dependency. The tools exist for CI, audit, and
inspection of run artifacts after the fact.

## Commands

```sh
uv run libretto-tools inspect <run-dir> [--json]
uv run libretto-tools verify <run-dir>
uv run libretto-tools lint <file.libretto> [...]
uv run libretto-tools ir-check <file.libretto> [--ir <path>]
uv run libretto-tools cost <run-dir> [--json] [--compare <baseline-run>]
uv run libretto-tools doctor [root]
```

- **inspect** — headless summary of a run: dispositions
  (rendered/skipped/failed), token rollups per agent and per `usage.basis`
  (exact/estimated/unavailable — estimates are labeled, never laundered),
  failed statements (with source line and agent-memory pointer when the
  receipt carries them), recorded discretion outcomes, chain status. `--json`
  emits machine-readable output for agents and CI.
- **verify** — chain-consistency check: schema validity, canonical
  hashability, `content_hash` correctness, `prev` linkage, and the
  `run.json` `ledger_head` anchor. Exit 0 = consistent, 1 = broken,
  2 = unreadable. A manifest that trails the ledger by exactly one receipt
  is reported as a torn-write **warning**, not an error. So is an
  `error.source.text` with leading or trailing whitespace (a writer rule
  of the contract, not a chain defect).

- **lint** — deterministic check of the mechanically decidable subset of
  `compiler.md`: indentation, known keywords (canonical + all five
  alternative registers), balanced blocks, root-scope flat-namespace
  duplicates, agent/block reference resolution. **A linter, not the
  compiler** — semantic validation stays with `libretto compile` (LLM).
  Diagnostics OP001–OP008, OP010 and OP011 are errors; OP009 marks
  constructs bundled programs use that the grammar doesn't define yet
  (warning; see ROADMAP P2.5). OP010 flags a program output
  (`output name = expr`) declared in a block body (`compiler.md` E029) and
  OP011 a block return (`output expr`) at root scope (E030). Exit 0 = no
  errors.

- **ir-check** — validates a compile IR (`contracts/ir.md`,
  `libretto.compile-ir.v1`) produced by the LLM compiler: schema,
  content hash, **source freshness** (the `compile --check` stale gate),
  dense static statement IDs (per `libretto.statement-id.v1`), and
  reference integrity. Default IR location:
  `<source-dir>/dist/<stem>.ir.json`. Exit 0 fresh/valid, 1
  missing/stale/invalid, 2 source unreadable.

- **cost** — token rollups by statement, agent, model, status, and
  `usage.basis`; skip share and `reused_from` provenance; `--compare`
  reports the delta between a baseline run and a (possibly skip-heavy)
  re-run. Integer percentages, deterministic output.

- **doctor** — keyless workspace health check: spec/contract files
  present, state directory writable, compiled IRs fresh, run ledgers
  chain-consistent (pre-receipt legacy runs are recognized and skipped,
  not flagged). The host-capability half of `libretto doctor` (can this
  substrate actually spawn sessions, etc.) is the embodied VM's job —
  see `SKILL.md` and `contracts/adapters.md`.

`<run-dir>` is a `.libretto/runs/{run-id}/` directory containing
`receipts.jsonl` (+ `run.json`). Committed sample runs live in
`examples/runs/` and verify keylessly. The regression corpus for lint and
verify lives in `tests/fixtures/` (repo checkout only, not shipped).

## Development

```sh
cd tools
uv sync
uv run pytest
uv run ruff check .
uv run pyrefly check
```
