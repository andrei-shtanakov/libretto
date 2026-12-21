# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What This Is

Libretto is a programming language for AI sessions — zero-dependency, pure-specification. There is no runtime binary, no package.json, no build system. The entire project is markdown (`.md`) and prose program (`.libretto`) files that an LLM reads to become the Libretto VM. "Simulation with sufficient fidelity is implementation."

**License:** MIT

## Architecture

The project has a layered documentation architecture where each layer builds on the previous:

| Layer | Files | Purpose |
|-------|-------|---------|
| **Skill entry** | `SKILL.md` | Activation triggers, command routing, file locations |
| **VM spec** | `libretto.md` (36KB) | Execution semantics — how to run programs |
| **Language spec** | `compiler.md` (83KB) | Full grammar, validation rules, compilation |
| **State backends** | `state/filesystem.md`, `state/in-context.md`, `state/sqlite.md`, `state/postgres.md` | Four state management strategies |
| **Session primitives** | `primitives/session.md` | Subagent context management, compaction guidelines |
| **Authoring guidance** | `guidance/patterns.md`, `guidance/antipatterns.md` | Best practices for writing .libretto programs |
| **Standard library** | `lib/*.libretto` (9 programs) | Inspector, profiler, cost-analyzer, memory, etc. |
| **Examples** | `examples/*.libretto` (51 programs) | From hello-world to "build a browser from scratch" |
| **Alternative syntaxes** | `alts/*.md` (5 files) | Borges, Folk, Arabian Nights, Homer, Kafka keyword skins |

### Key Concept: Specification-as-VM

The LLM reads `libretto.md` and becomes the VM. Each `session` statement triggers a real `Task` tool call spawning a real subagent. The VM never holds full binding values — only pointers to where outputs are stored (filesystem paths or DB coordinates).

### Command Routing (via SKILL.md)

| Command | What loads |
|---------|-----------|
| `libretto run <file>` | `libretto.md` + `state/filesystem.md` (default) |
| `libretto compile <file>` | `compiler.md` only |
| `libretto help` | `help.md` |
| `libretto examples` | `examples/` listing |
| `libretto update` | Migration logic (in SKILL.md) |

### Context Budget Warning

`compiler.md` is 83KB (~2971 lines). Only load it when the user explicitly requests compilation/validation. After compiling, recommend `/compact` before running — don't keep both `compiler.md` and `libretto.md` in context simultaneously.

## Working With This Codebase

### Editing Specifications

Changes to `libretto.md` or `compiler.md` affect ALL `.libretto` programs. These are the core VM and language specs — edit with care. Verify changes against examples.

### Writing New .libretto Programs

Load `guidance/patterns.md` and `guidance/antipatterns.md` before authoring. Key patterns: captain's chair (examples 29-31), fan-out-fan-in, RLM recursive processing (examples 40-43).

### Standard Library (`lib/`)

The stdlib forms a self-improvement loop:
```
Run Program -> Inspector -> VM Improver -> PR
                         -> Program Improver -> PR
                         -> Cost Analyzer -> optimizations
```

### State Backends

Default is filesystem (`state/filesystem.md`). State lives in `.libretto/runs/{YYYYMMDD}-{HHMMSS}-{random6}/`. Four backends available — filesystem, in-context, sqlite (experimental), postgres (experimental). Each is a separate `.md` spec the VM loads.

### Alternative Syntaxes (`alts/`)

These map the same semantics to different keyword sets (e.g., `agent` -> `dreamer`, `session` -> `dream` in Borges register). Used for learnability research, not production.

## File Conventions

- `.libretto` — executable programs (Python-like indentation, no actual Python)
- `.md` — specifications, documentation, state files
- `.libretto/` directory (in user projects) — runtime state, agent memory, config
- `bindings/{name}.md` — subagent outputs (written by subagents, not the VM)
- `agents/{name}/memory.md` — persistent agent state with segment files `{name}-NNN.md`

## Validation

Two tiers — deterministic (CI-enforced, keyless) and LLM-driven:

**Deterministic (`.github/workflows/ci.yml`, required on every PR):**
1. `libretto-tools lint <file.libretto>` — mechanical subset of `compiler.md`
   (indentation, keywords across all 6 registers, balanced blocks, flat
   namespace, agent/block references, `output` scope placement). Errors fail
   CI; OP009 warnings mark constructs pending a spec decision, and OP010/OP011
   warnings mark `output` used in the wrong scope (E029/E030) until the
   bundled programs are rewritten. It is a linter, not the compiler.
2. `libretto-tools verify <run-dir>` — receipt-ledger chain consistency
   (`contracts/receipt.md`) over the committed runs in `examples/runs/`.
3. `tests/fixtures/` — regression corpus (lint cases with expected
   diagnostics; corrupted run ledgers) exercised by `tools/tests/`.
4. Python quality gates on `tools/`: pytest, ruff, pyrefly.

**LLM-driven (manual, advisory):**
1. `libretto compile <file>` — full semantic validation against `compiler.md`
2. The 51 examples as the implicit interpretation suite — all must also
   lint clean
3. `lib/inspector.libretto` — post-run evaluation of execution fidelity
4. Model smoke before releases: `libretto run examples/01-hello-world.libretto`
   in a Libretto-capable host (deliberately not automated in CI)

## Repo scope & boundaries

- **Этот репо:** `libretto` — git-корень `all_ai_orchestrators/libretto/`, remote `git@github.com:andrei-shtanakov/libretto.git`.
- **Соседи (READ-ONLY reference):** все остальные подпроекты воркспейса — их код не
  редактировать. Состав флота — `ai-orchestrators-workspace/workspace-manifest.toml`
  (SSOT); рукописные списки соседей в CLAUDE.md не ведём — они дрейфуют.
- **Канон имени репо = имя каталога после обычного `git clone`** (`maestro`, `libretto`).
- Нужна правка у соседа → **стоп**: запиши handoff в `../prograph-vault/authored/notes/`
  (кросс-проектное) или `../_cowork_output/` (черновик), не трогай его файлы.
- Кросс-репные контракты — **вендорить пиненой копией внутрь**, не ссылаться наружу.
- Полное правило (SSOT): `../prograph-vault/authored/rules/repo-boundaries.md`.

## Git workflow (у репо есть remote)

- Ветка `<type>/<slug>` → push → `gh pr create`. **Прямые коммиты в `main`
  запрещены**, как и локальный мерж ветки в `main` в обход PR.
- **Ревью PR — терминальный прогон от ai-prosto** (дефолт с 2026-08-28):
  `sh ../devtools/review-pr.sh <repo> <pr> --dry-run`, затем без `--dry-run` — вердикт публикуется
  PR-ревью. Находки отрабатывать как обычно: валидное — фикс-коммитом,
  невалидное — ответить с обоснованием, не применять вслепую. CI-гейт
  codex-review (где есть) — advisory-фолбэк по лейблу `codex-review`, его
  красноту/зависание не перегонять. **Copilot по умолчанию не запрашивать** —
  только по явной просьбе владельца. SSOT: `../prograph-vault/authored/rules/git-workflow.md`.
- **Мерж — агент по умолчанию** (ADR-ECO-011 «DarkFactory», ратифицирован 2026-08-30):
  при approve ревью-контура и зелёных обязательных проверках PR мержит агент и сам
  выполняет хвост чистки ниже. Мерж — **только от профиля ai-prosto**:
  `GH_CONFIG_DIR=~/.config/review gh pr merge`, и перед ним сверить логин
  (`GH_CONFIG_DIR=~/.config/review gh api user --jq .login` → `ai-prosto`). Голый
  `gh pr merge` уйдёт от основного аккаунта и запишет агентский мерж человеческим,
  обнулив `merged_by` — наблюдаемый различитель agent/human
  (аудит `gh pr list --json mergedBy`).
  Request-changes или неприбывшее включённое ревью = `unknown` ⇒ мерж не выполняется,
  PR остаётся человеку. Человеческий мерж — opt-in: строка `Мерж: человек` в этой
  секции (здесь НЕ объявлена) либо `merge_policy` экосистемного конфига. Объявление
  прогона (`merge_authority: human`, ADR-ECO-008 D5) — третий, самый узкий уровень:
  прогон может ужесточить политику до человеческого мержа, ослабить репо-оверрайд —
  нет. **Всегда человеку, без переопределения:** PR по authority-root путям
  (ADR-ECO-004 I2) и PR без предъявленного evidence базового слоя.
- После мержа (кем бы то ни было): `git switch main && git pull --ff-only`, затем удалить
  влитую ветку в **обеих половинах**: локально `git branch -d <ветка>` (после squash-мержа
  `-d` откажется — сверить, что `git diff main <ветка>` пуст, и удалить
  `git branch -D <ветка>`) и на origin
  `git push origin --delete <ветка>`, если GitHub не удалил сам; затем `git fetch --prune`.
- Никогда не делать force-push в общие ветки; не трогать другие репо (см. scope выше).
- Полное правило (SSOT): `../prograph-vault/authored/rules/git-workflow.md`.

## Входящие запросы (inbox)

В начале работы проверь входящие: `gh issue list --label inbox --state open`.
Issue с лейблом `inbox` — запрос от соседнего репо, ещё **не** пункт плана.
Принять = завести пункт в `TODO.md` с указанным `slug:`; принял под другим
именем — поправь `slug:` в теле issue.
Отказать = `gh issue close --reason "not planned"`.
Нужна работа в соседнем репо — не редактируй его: заведи там issue
(`slug:` + `from:` + проза). Правило: ADR-ECO-006 — канон в `ecosystem-kb`
(каталог `prograph-vault/` в корне воркспейса),
`authored/decisions/2026-07-28-adr-eco-006-cross-repo-issue-inbox.md`.

Исходящее ожидание — вторая половина того же ритуала: «ждём соседа» существует
**только** как чекбокс `TODO.md` с `@blocked_by:todo://<repo>/<id>` (переходно —
`<repo>#<номер>`); память сессий, заметки и handoff-доки — лишь зеркало. Находка
PF-BLOCKER-STALE по этому репо = «ожидание доставлено — действуй или переставь тег».
Правило (SSOT): `../prograph-vault/authored/rules/cross-repo-waits.md`.

## `../_cowork_output/` — dev-only

Координационный dev-scratch воркспейса; у пользователей и клонов проекта его НЕТ.
Shipped/runtime-код никогда не читает и не резолвит пути под ним; кросс-репные
контракты вендорятся пиненой копией внутрь, не ссылкой наружу. Ссылаться на него
могут только dev-тулинг самого воркспейса и документация. Канонические факты живут
в репо-владельце (пример: SSOT agents-catalog — `atp-platform/method/agents-catalog.toml`,
ADR-ECO-003). Полное правило (SSOT): `../prograph-vault/authored/rules/cowork-output.md`.
