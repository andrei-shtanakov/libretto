# Audit: `output NAME = expr` inside block bodies

- **Date:** 2026-12-21
- **Item:** `todo://libretto/output-scope-audit` (`TODO.md`)
- **Scope:** audit only. No grammar, spec or program was changed. The result
  feeds a later spec decision.

## Result

All nine sites are a block's **final statement**, and in every one the author
meant "return this value to the caller". None was meant to export a program
output. Per `compiler.md` each is an **E029** compile error. In a direct
`libretto run` the behaviour is not defined by `libretto.md`, but under either
plausible reading the caller receives the intended value; the readings differ
only in whether extra program outputs get registered.

A root-scope formulation exists for every site only by moving the declaration
to the call site, and in every case it changes the program's exported
interface. The intent-preserving rewrite is the block return
(`output <expr>`), not a root-scope declaration.

The corpus scan also found the **mirror defect, not previously recorded**:
five bare `output <expr>` statements at root scope in example 51 (E030).

## What the specs say

| Form | Where valid | Meaning | Source |
| --- | --- | --- | --- |
| `output name = expr` | root scope only | register a program output; register-only, never alters control flow | `compiler.md:477-518`, `:3130`; `libretto.md:490`, `:980-988` |
| `output expr` | block bodies only (`block` or `do:`) | return from the invocation immediately | `compiler.md:522-555`, `:3131`; `libretto.md:491`, `:990-1000` |

- Disambiguation is syntactic: `output IDENTIFIER =` always parses as
  `outputBinding` (`compiler.md:3134-3135`). So a named form in a block is
  never read as a return by the grammar.
- `outputBinding` in a block body is an Error, E029 (`compiler.md:566`,
  `:2939`). `outputReturn` at root scope is an Error, E030 (`compiler.md:572`,
  `:2940`).
- A block that finishes without executing a block return yields the value of
  its last executed statement (`compiler.md:553-555`, `libretto.md:1216-1218`).

## Method

Every `.libretto` file under `skills/libretto/examples/` and
`skills/libretto/lib/` (60 programs) was scanned for `output` statements, with
triple-quoted prompt bodies excluded and each statement classified by whether
it sits inside a `block` definition or a `do:` block.

| | Count |
| --- | --- |
| `output NAME = expr` statements | 43 |
| — of which inside a block body | **9** (examples 44, 50) |
| `output expr` statements | 35 |
| — of which at root scope | **5** (example 51) |

The nine match the list in `TODO.md` exactly; there are no others. No named
output sits inside a `do:` block.

## What a conforming run does

Two paths exist, and they disagree.

1. **`libretto compile`** (`compiler.md`). Example 44 gets three E029 errors,
   example 50 gets six. Compilation fails; nothing runs.
2. **`libretto run` without compiling.** `SKILL.md` routes `run` to
   `libretto.md` alone, and `compiler.md:3249` allows direct interpretation.
   `libretto.md` says the named form is "valid at root scope only" and defines
   nothing for the case where it appears in a block. Two readings are
   plausible:
   - **R1 — literal:** "works like `let` but also registers the value as a
     program output". The statement binds the name in the frame and registers
     an output. Because it is the block's last statement, the fall-through
     rule returns its value to the caller.
   - **R2 — intent:** the VM treats it as a block return.

Because all nine sites are terminal, **R1 and R2 give the caller the same
value and the same control flow**. This is the difference from the three sites
rewritten in #24, where a `return` followed the named form and the pair was
needed to return at all.

R1 and R2 differ in side effects only:

- R1 registers up to three extra program outputs in example 44 and six in
  example 50, beyond the one each program declares at root (`action_items`,
  `final_result`).
- Where such a binding is stored under R1 is itself unspecified. Block-local
  bindings are frame-local, `bindings/{name}__{execution_id}.md`
  (`compiler.md:1245-1253`), while program outputs are root bindings with
  `kind: output` (`state/filesystem.md:206-239`). The specs do not say which
  rule wins.

## Per-site findings

"Root-scope form" is the mechanical alternative: delete the statement's name
inside the block and declare `output NAME = do <block>(...)` at the call site.

### Example 44 — `skills/libretto/examples/44-run-endpoint-ux-test.libretto`

| Line | Block | Statement | Callers | Root-scope form |
| --- | --- | --- | --- | --- |
| 102 | `setup_execution` | `output execution_info = execution_info` | `:203` `let exec = do …` | Possible at `:203`; adds a program output |
| 139 | `observe_websocket` | `output ws_feedback = resume: ws_observer` | `:220` in `parallel:` | Possible at `:220`; adds a program output |
| 186 | `observe_filesystem` | `output file_feedback = resume: file_observer` | `:221` in `parallel:` | Possible at `:221`; adds a program output |

- **Intent, all three:** return the value. The callers bind it under a
  different name (`exec`, `ws_results`, `file_results`) and the program's only
  intended output is `action_items` (`:227`).
- **Line 102** also redeclares, in the same frame, the `execution_info` bound
  by `let` at `:86`. It is redundant even as a return: the `let` at `:86`
  would be the last executed statement without it.

### Example 50 — `skills/libretto/examples/50-run-endpoint-ux-test-with-remediation.libretto`

| Line | Block | Statement | Callers | Root-scope form |
| --- | --- | --- | --- | --- |
| 274 | `observe_websocket` | `output ws_feedback = resume: ws_observer` | `:532` in `parallel:` | Possible; adds a program output |
| 303 | `observe_filesystem` | `output file_feedback = resume: file_observer` | `:533` in `parallel:` | Possible; adds a program output |
| 365 | `investigate_error` | `output diagnosis = resume: researcher` | `:563`, `:568` | Only by turning `let diagnosis = ""` (`:546`) into the output; two call sites cannot both declare it (E024) |
| 380 | `verify_diagnosis` | `output verification = session: diagnosis_verifier` | `:572`, `:582` (in a loop) | Only at `:572`; `:582` stays a bare reassignment |
| 434 | `quick_fix_cycle` | `output fix_result = { fix, review }` | `:604` | Possible at `:604`; adds a program output |
| 453 | `deploy_and_verify` | `output deploy_result = { deploy, smoke, success: **…** }` | `:505` (inside `bigger_change_flow`), `:615` | **None for `:505`** — that caller is itself a block body; possible at `:615` only |

- **Intent, all six:** return the value. The program's only intended output is
  `final_result` (`:547`), which already carries `diagnosis`, the fix and the
  deploy result as fields.
- **Name collisions with root bindings.** Four of the six names are also
  declared at root: `diagnosis` (`:546`), `verification` (`:572`),
  `fix_result` (`:604`), `deploy_result` (`:615`). As block locals that is a
  shadowing Warning. Under R1, as registered program outputs, it is "Output
  name conflicts with variable" (`compiler.md:565`).
- **Line 380** is the whole block body, so the session would be the return
  value by fall-through even with the name removed.
- **Lines 434 and 453** are the only sites where an explicit return is
  load-bearing: the statement before each is not the value to return (a loop
  at `:413`, a `let` at `:447`).
- **Line 453** embeds a discretion (`**smoke test passed**`) as an object
  field value. Whether the expression grammar permits that was not examined;
  it is outside this item.

## New finding: bare `output` at root scope in example 51

`skills/libretto/examples/51-run-endpoint-ux-test-fast.libretto` defines no
blocks, yet uses the block-return form five times at root: lines 107, 116,
129, 139 and 148. Each is E030 per `compiler.md:572`.

The intent differs from the nine above. Lines 107, 116 and 129 sit inside
`if` guards followed by more statements, so they are meant as **early program
exit with a result**. The language has no such statement: the named form is
register-only and the bare form is block-only. Unlike the nine, these have no
drop-in canonical rewrite; the program would have to be restructured into
`if`/`else` chains or wrapped in a block.

`libretto-tools lint` flags neither E029 nor E030. It treats `output` as a
declaration keyword and skips block bodies for the flat-namespace check
(`tools/src/libretto_tools/lint.py`), but does not check scope placement.

## Input for the spec decision

The audit does not decide; it narrows the options.

1. **Rewrite the nine sites to `output <expr>`, grammar untouched.** Same
   approach as #24. Semantics-preserving at all nine, since each is terminal.
   Leaves example 51 open.
2. **Grow the grammar** so a named `output` in a block is a return. Conflicts
   with the syntactic disambiguation at `compiler.md:3134-3135` and with the
   register-only rule, and does nothing for example 51.
3. **Treat example 51 separately.** It raises a different question — whether
   the language needs an early program exit — and should not be folded into
   the decision on the nine.

Independently of the choice, E029 and E030 are mechanical checks. Adding them
to `libretto-tools lint` would have caught all fourteen sites; today CI
reports the corpus as clean.

`ROADMAP.md` → P2.5 described this gap as "further `output name = expr` block
returns in example 50". It was corrected alongside this audit to include
example 44 and the example 51 finding.
