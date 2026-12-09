# Diagonal

A Google Antigravity (`agy`) plugin implementing a **4-tier Gemini 4 multi-subagent orchestration architecture**: one upfront **`planner`** (`Gemini 4 Neon @ XHigh`) decomposing work into a parallelized-within-each-step DAG over three specialized executors (**`deep-and-thorough`** on `Hydrogen @ High`, **`well-rounded`** on `Neon @ Medium`, and **`quick-and-sharp`** on `Carbon @ Low`), wired together with file-backed receipts and exception-only replanning.

---

## Why Diagonal Over `gemini-pro-orchestrator`

In **Gemini Enterprise** and **Vertex AI / Application Default Credentials (ADC)**, Antigravity's built-in Orchestrator (`gemini-pro-orchestrator`) is locked to a fixed two-model, single-thread pairing: **`Gemini 4 Carbon (High)`** planning and reviewing over **`Gemini 4 Hydrogen (High)`** executing—with no Gemini 4 Neon, no custom tier routing, and no parallel step fan-out.

Diagonal replaces that fixed two-model loop with four coupled roles across the full Gemini 4 effort curve:

| Dimension | Built-in `gemini-pro-orchestrator` (Vertex / ADC / Enterprise) | **Diagonal (`antigravity-diagonal`)** |
|---|---|---|
| **Models & effort tiers** | Fixed 2-model pair: `Carbon @ High` + `Hydrogen @ High` | 4 exact tiers: `Neon @ XHigh` + `Hydrogen @ High` + `Neon @ Medium` + `Carbon @ Low` |
| **Execution topology** | Single-threaded planner ↔ executor hand-offs in one chat | Parallelized-within-each-step DAG with disjoint write scopes and step gates |
| **Context hygiene** | Tool output and intermediate logs accumulate in one thread | Executors write bulk logs/evidence to disk (`output_path`); Main reads compact JSON receipts only |
| **Planner cost profile** | Re-engaged repeatedly on progress reviews and mid-turn checks | Invoked once upfront, sleeps at zero token cost while steps pass, woken **only** on `throw` or gate failure |
| **Failure containment** | Executor friction escalates ad hoc | Hard `intake → throw` fuses (2-failure thrash fuse on `Hydrogen @ High`; early scope fuse on `Carbon @ Low`) |

---

## Gemini 4 Lineage & Effort-Curve Rationale

### DeepMind Gemini 4 Lineage

All four tiers stay inside one coherent Gemini 4 family, eliminating cross-generation prompt drift:

```text
Gemini 4 Argon (root)
  └── Gemini 4 Carbon (based on Argon)
        ├── Gemini 4 Hydrogen (adapted from Carbon)
        └── Gemini 4 Neon     (adapted from Carbon)
```

### Why It's Called *Diagonal* (Artificial Analysis Effort Curve)

Plotting Artificial Analysis Intelligence Index scores across Gemini 4 model weight (`Hydrogen → Neon → Carbon`) and reasoning effort (`Low → Medium → High → XHigh`) reveals a sharp **model-tier × effort inversion** across the three executors, anchored by `Neon @ XHigh` as planner:

```text
Effort ↑
XHigh  │                   [planner: Neon @ XHigh — 62]
High   │ [deep-and-thorough: Hydrogen @ High — 51]
Medium │          [well-rounded: Neon @ Medium — 55]
Low    │                               [quick-and-sharp: Carbon @ Low — 54]
       └───────────────────────────────────────────────────────────────────→ Model Weight
           Hydrogen                  Neon                    Carbon
```

| Model × Effort | Artificial Analysis Score | Diagonal Role | Why This Operating Point Wins |
|---|---:|---|---|
| **`Neon @ XHigh`** (`gemini-4-neon-xhigh`) | **62** | `planner` | Peak Gemini 4 reasoning depth—paid **once** upfront to verify premises, cut clean parallel write boundaries, and author falsifiable rubrics/gates, then kept asleep unless a step throws or fails a gate. |
| **`Neon @ Medium`** (`gemini-4-neon-medium`) | **55** | `well-rounded` | Recovers **+11 points** over `Neon @ Low` (**44**) without paying `XHigh` verbosity—the Pareto-optimal default generalist for scoped builds, bug fixes, refactors, and reviews. |
| **`Carbon @ Low`** (`gemini-4-carbon-low`) | **54** | `quick-and-sharp` | Retains frontier judgment on a short thinking leash (**54**, vs `Neon @ Low` **44** and `Hydrogen @ Low` **27**, even edging `Hydrogen @ High` **51**)—ideal for fast claim verification, security/proof/design second opinions, first reads of failures, and single-file surgical fixes. |
| **`Hydrogen @ High`** (`gemini-4-hydrogen-high`) | **51** | `deep-and-thorough` | Jumps **+24 points** over `Hydrogen @ Low` (**27**) at Hydrogen's high throughput and lowest token price—ideal for 20–50 turn multi-file sweeps, spec-compliance checklists, and systematic enumeration against a concrete written rubric. |

---

## Architecture & Wire Contract

```text
User prompt (/diagonal <objective>)
  │
  ▼
Main Coordinator (skills/diagonal/SKILL.md)
  ├── Step 0: Fail-closed preflight — verifies all 4 exact Gemini 4 slugs exist (no fallback)
  ├── Step 1: planner (gemini-4-neon-xhigh) ──► /tmp/diagonal/<run-id>/plan.json
  │
  ├── Step 2: Mechanical step loop (S1 → S2 → … → Sn)
  │     ├── Parallel fan-out within each step:
  │     │     ├── deep-and-thorough (gemini-4-hydrogen-high) ──► artifact + compact receipt
  │     │     ├── well-rounded      (gemini-4-neon-medium)   ──► artifact + compact receipt
  │     │     └── quick-and-sharp   (gemini-4-carbon-low)    ──► artifact + compact receipt
  │     └── Run step gate (command + receipt invariant)
  │           ├── PASS ──► advance mechanically (planner stays asleep at 0 tokens)
  │           └── THROW or GATE FAIL ──► Step 3: wake planner with delta only (max 2 replans/step)
  │
  └── Step 4: Teardown workers + concise final report citing verified paths & counts
```

### Tightly Coupled Schemas

All four agents share one strict **dispatch payload** and one **compact file-backed receipt** (full schemas and throw codes live in [skills/diagonal/references/contract.md](skills/diagonal/references/contract.md)):

- **Dispatch payload** (`planner → Main → executor` — four core fields plus routing metadata `task_id`, `agent`, `workspace_mode`):
  - `scope`: `{ objective, read_paths, write_paths, out_of_scope }`
  - `rubric`: `{ checks, done_criteria }`
  - `output_path`: path under `/tmp/diagonal/<run-id>/` for bulk logs, checklists, and diffs
  - `throw_conditions`: explicit triggers that must halt work and emit `status: "throw"`
- **Compact file-backed receipt** (`executor → Main`):
  - `status`: `"ok" | "throw"`
  - `artifact_path`: exact file written on disk
  - `summary`: 1–3 sentence grounded verdict
  - `throws`: `[]` on `ok`, or structured `[{ code, reason, recommended_action }]` on `throw`
  - `counts`: `{ items_checked, items_total, checks_passed, checks_failed, files_modified }`

### Role Fuses (`intake → throw`)

- **`deep-and-thorough`** (`gemini-4-hydrogen-high`): verifies all scope premises and rubric completeness at turn 1; throws `UNDERSPECIFIED` on any underspecified branch and trips `THRASH_LIMIT` immediately after **2 unexplained verification failures**.
- **`well-rounded`** (`gemini-4-neon-medium`): verifies premises and `write_paths` at turn 1; keeps existing caller-visible behavior unchanged on open calls (throws `UNDERSPECIFIED` before breaking contracts); re-reads `git diff` over `write_paths` before replying.
- **`quick-and-sharp`** (`gemini-4-carbon-low`): goes straight to primary sources on turn 1; throws `SCOPE_OVERFLOW` immediately if scope grows past **1 new file of substance** or **2 open design calls**, recommending `well-rounded` or `deep-and-thorough` for the rest.

---

## Requirements

- **Hard model requirement (no degraded fallbacks):** your Antigravity account/provider must expose **all 3 Gemini 4 models / 4 effort tiers**:
  - `gemini-4-neon-xhigh` (`Gemini 4 Neon (XHigh)`)
  - `gemini-4-hydrogen-high` (`Gemini 4 Hydrogen (High)`)
  - `gemini-4-neon-medium` (`Gemini 4 Neon (Medium)`)
  - `gemini-4-carbon-low` (`Gemini 4 Carbon (Low)`)
  - Available on **Vertex AI (postpay / ADC)**, **Gemini Enterprise**, Google AI Pro (paid / eligible trial), Google AI Ultra, or a personal Gemini API key (`GEMINI_API_KEY`). If any of the four models is absent, Diagonal fails closed during Step 0 preflight rather than silently downgrading.
- **Note on Antigravity plugin schema & exact model pinning:** Antigravity's `agents/*.md` loader currently validates frontmatter `model:` strictly against its four abstract tiers (`inherit | flash_lite | flash | pro`) and skips agent files with raw model slugs. Diagonal therefore ships valid tier mappings (`pro`, `flash_lite`, `flash`, `pro`) in `agents/*.md` with `mainAgent: true` and `subagent: false`—blocking silent coarse-tier auto-routing via `invoke_subagent` outside `/diagonal` while preserving headless `agy --agent <role> --model <slug> -p "<prompt>"`—and `skills/diagonal/SKILL.md` enforces exact `(model, effort)` pinning fail-closed via `swarm` in interactive App/CLI sessions.
- **Customizing models or roles:** fork this repository and edit `agents/` (and the pinned model table in `skills/diagonal/SKILL.md`) to fit your account or team lineup.

---

## Installation

### From GitHub

```bash
agy plugin install https://github.com/CMZN-Consulting/antigravity-diagonal
agy plugin list
```

### From a Local Clone or Fork

```bash
git clone https://github.com/CMZN-Consulting/antigravity-diagonal.git
cd antigravity-diagonal
agy plugin validate --strict .
agy plugin install .
```

Verify all 4 required models are active on your account (including **Vertex AI (postpay / ADC)** and **Gemini Enterprise**):

```bash
agy models | grep -E '^gemini-4-(neon-(xhigh|medium)|hydrogen-high|carbon-low)\b'
```

---

## Example Workflow

Invoke `/diagonal` once with your objective—zero manual subagent choreography required:

```text
/diagonal Audit all handlers under src/api/ for missing auth middleware, patch every gap,
and verify with targeted unit and integration tests.
```

1. **Preflight (Main):** checks `gemini-4-neon-xhigh`, `gemini-4-hydrogen-high`, `gemini-4-neon-medium`, and `gemini-4-carbon-low` exist; initializes `/tmp/diagonal/<run-id>/`.
2. **Plan (`planner` @ `Neon XHigh`):** verifies `src/api/` and `src/middleware/auth.ts` read-only, writes `/tmp/diagonal/<run-id>/plan.json` with 3 steps, returns a 10-line receipt, and goes to sleep (`waiting`, 0 tokens):
   - **Step S1 (parallel read-only):**
     - `S1-T1` → `quick-and-sharp` (`Carbon @ Low`): verify `requireAuth` contract and `PUBLIC_ROUTES` invariants in `src/middleware/auth.ts`.
     - `S1-T2` → `deep-and-thorough` (`Hydrogen @ High`): enumerate `1..14` route handlers in `src/api/`, check each against `requireAuth` / `PUBLIC_ROUTES`, write full matrix to `/tmp/diagonal/<run-id>/S1-T2.md`.
   - **Step S2 (parallel disjoint writes):**
     - `S2-T1` → `quick-and-sharp` (`Carbon @ Low`): surgical one-file patch on `src/api/export.ts` if simple.
     - `S2-T2` → `well-rounded` (`Neon @ Medium`): add targeted auth regression tests in `tests/api/auth.test.ts`.
   - **Step S3 (verification gate):** run targeted test suite and confirm zero uncovered handlers.
3. **Exception-only replan (if triggered):** suppose `S2-T1` discovers `src/api/export.ts` uses SSE streaming tokens requiring a second helper file and 3 open status-code/header decisions. `quick-and-sharp` halts immediately under its early fuse and returns `status: "throw"` (`code: "SCOPE_OVERFLOW"`) with its findings saved to `/tmp/diagonal/<run-id>/S2-T1.md`. Main wakes `@planner` with **only** the failed receipt, receives `plan-delta-R1.json` rerouting `S2-T1` to `well-rounded` (`Neon @ Medium`) with settled additive defaults, runs the patched step + gate to `exit 0`, tears down all workers, and delivers a concise grounded summary.

---

## Repository Layout

```text
antigravity-diagonal/
├── plugin.json                            # Validated Antigravity plugin manifest
├── README.md                              # Architecture, effort-curve rationale, setup
├── LICENSE                                # MIT License
├── assets/
│   └── logo.svg                           # 1:1 square plugin icon (light & dark themes)
├── agents/
│   ├── planner.md                         # Target: gemini-4-neon-xhigh
│   ├── deep-and-thorough.md               # Target: gemini-4-hydrogen-high
│   ├── well-rounded.md                    # Target: gemini-4-neon-medium
│   └── quick-and-sharp.md                 # Target: gemini-4-carbon-low
└── skills/
    └── diagonal/
        ├── SKILL.md                       # Zero-choreography DAG orchestration skill (/diagonal)
        └── references/
            └── contract.md                # Dispatch/receipt JSON examples, throw codes, headless CLI
```

---

## License

MIT — see [LICENSE](LICENSE).
