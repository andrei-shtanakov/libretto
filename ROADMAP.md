# Libretto Roadmap

## P0 — Infrastructure (quick wins)

- [x] Root README.md
- [x] Fix example numbering collisions (51 unique files)
- [x] Synchronize documentation counters

## P1 — Runtime Reliability

- [x] **Cost budgets** — done (Phase 4, 2026-07-16): `budget: N tokens`
  (exact w.r.t. recorded usage) or `budget: $X` (estimate) in grammar;
  VM halt-on-overage with `budget_exceeded` control receipt (`libretto.md`,
  Budget Enforcement)
- [x] **Concurrency limits** — done (Phase 0, 2026-07-16): `parallel (max_concurrent: N):`
  in the grammar (`compiler.md`, `maxConcurrentMod`), also applying to `parallel for`;
  throttle semantics in `compiler.md` (Concurrency Throttle) and enforcement in
  `libretto.md`; two validation rules; recognised keyword in `libretto-tools lint`
- **Pause/cancel protocol** — standardize substrate interaction for graceful stop. Format: marker in `state.md` + VM check before each session spawn

## P2 — Developer Experience

- **Deterministic replay** — save all discretion evaluations (`**...**`) and their outcomes in state. On replay, substitute saved decisions instead of re-evaluating.
  *Recording half done (Phase 1, 2026-07-16): every discretion emits a receipt with condition/outcome/branch (`contracts/receipt.md`). Remaining: a VM replay mode that substitutes recorded outcomes.*
- [x] **Structured error reporting** — on runtime failure emit: statement, line context, agent state, retry count.
  *Done: failed statements emit receipts with `error.type/message/retry_count` (Phase 1), plus the optional `error.source` (line and text) and `error.agent_state` (memory path and fingerprint) added to v1 on 2026-12-22 (`contracts/receipt.md`); `libretto-tools inspect` surfaces both.*
- [x] **`libretto inspect <run>`** — done (Phase 1, 2026-07-16): deterministic `libretto-tools inspect|verify` over the receipt ledger; `lib/inspector.libretto` remains the no-tooling fallback

## P2.5 — Spec decisions surfaced by the linter (2026-07-16)

Bundled programs used four constructs absent from `compiler.md` (reported
as OP009 warnings by `libretto-tools lint`). **Decided and closed (#24):
the programs were rewritten, the grammar was not grown.** Lint over the CI
scope is now 0 OP009 warnings and 0 errors across 60 programs:

- [x] **`import "skill" from "source"`** — examples 11, 12 → `use "@handle/slug"`
  plus the existing `skills:` agent property. Slugs equal the old skill names.
  *Not covered by the rewrite:* `use` resolves only from the registry, so the
  old `github:`/`npm:`/relative-path sources are now publisher handles. Whether
  non-registry sources should be expressible is a separate, unopened decision.
- [x] **`return`** — example 50 → `output <expr>`, the Phase 0 block return, which
  both sets the result and ends the invocation. The `output name = expr` it
  followed is root-scope-only and register-only, so it never returned.
- [x] **`break`** — example 50 → loop restructured so the `until` condition carries
  the exit (no loop-control statement exists, and `loopBlock` takes discretion
  only). Verify ahead of the loop; refine and re-verify per iteration.
- [x] **`assert <expr>:`** — lib/profiler → `if **...**:` + `throw`, condition
  inverted; an unhandled throw fails the program, which is the guard's behaviour.

Two adjacent gaps of the same family, both about `output` scope, are closed
(audit: `docs/audits/2026-12-21-output-scope-audit.md`); the grammar was not
grown for either, and the linter now rejects both forms as errors:

- [x] **`output name = expr` as a block return** — nine sites in examples 44
  and 50 (E029) → the block return `output <expr>` (OP010).
- [x] **Bare `output expr` at root scope** — five sites in example 51 (E030),
  meant as early program exit, which the language does not have → the flow
  moved into a block, where each is a legal block return, invoked by one
  root-scope `output result = do ...` (OP011).

One gap remains open and unflagged: plain relational conditions (`==`, `!=`)
in `if`, which `ifStatement → "if" discretion` does not cover.

## P3 — Language Extensions

- **Type annotations for bindings** — optional typing: `let research: ResearchReport = session "..."`. Compile-time validation via `compiler.md`
- **`timeout:` property** — native timeout for sessions (`timeout: 60s`). Currently no way to limit subagent execution time
- **`watch:` event blocks** — react to external events (filesystem, webhooks). New primitive for event-driven workflows.
  *Phase-6-gated (ADR 2026-07-16, accepted—deferred: `docs/decisions/2026-07-16-phase6-responsibility-v2.md`) — only makes sense with standing responsibilities; interim pattern: scheduled `--resume` (`guidance/patterns.md` → scheduled-resume)*

## P4 — Ecosystem

- **Registry governance** — p.libretto.md: program versioning, SLA, namespacing, discovery. Currently no versions — `use "alice/research"` always fetches latest
- **Stdlib expansion** — add: test runner (run .libretto as tests), deploy helper, notification integrations
- **Pluggable observability** — observer pattern: backends Noop/Log/File/Webhook. VM emits events, observer processes them

## P5 — Research

- **Syntax register benchmarking** — formal A/B testing of 6 syntax registers (functional, Borges, Folk, etc.) on learnability and memorability
- **Multi-VM coordination** — protocol for multiple VMs working in parallel on a single task (distributed execution)
- **Formal verification** — can .libretto programs be proven correct? Identify a subset of the language amenable to formal verification
