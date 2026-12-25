---
name: diagonal
description: >-
  Orchestrates multi-step engineering, audits, refactors, and investigations across a
  4-tier Gemini architecture (Neon XHigh planner over parallel Helium High, Neon Medium,
  and Carbon Low executors) with file-backed receipts and exception-only replanning. Use for
  complex multi-file builds, spec-compliance sweeps, root-cause investigations, or tasks
  that benefit from DAG planning and parallel execution. Don't use for single-turn Q&A,
  trivial one-file typos, or tasks already scoped to one quick read.
license: MIT
---

# Diagonal — 4-Tier Gemini Orchestration

Run an end-to-end, zero-choreography DAG workflow: one upfront **`planner`** (`gemini-4-neon-xhigh`) decomposes the objective into parallelized steps over three specialized executors, Main executes every passing step mechanically via compact file-backed receipts, and Main escalates back to **`planner`** **only** on `status: "throw"` or a failed step gate.

Read [references/contract.md](references/contract.md) only if you need the formal JSON schemas, worked examples, or headless CLI (`agy -p`) dispatch snippets.

---

## 1. Hard Model Requirement (No Degraded Fallbacks)

Diagonal strictly requires **all four** exact Gemini `(model, effort)` slots. **Never** silently downgrade models, swap effort tiers, substitute another model, or fall back to coarse `invoke_subagent` tiers (`pro`/`flash`/`flash_lite`) when exact pinning is unavailable.

| Role | Agent Definition | Required Exact Model Slug | Display Name | Responsibility |
|---|---|---|---|---|
| `planner` | `../../agents/planner.md` | `gemini-4-neon-xhigh` | `Gemini Neon (Extra High)` | Upfront DAG plan & exception-only delta-replans |
| `deep-and-thorough` | `../../agents/deep-and-thorough.md` | `gemini-helium-high` | `Gemini Helium (High)` | Exhaustive multi-file sweeps, checklists, spec compliance |
| `well-rounded` | `../../agents/well-rounded.md` | `gemini-4-neon-medium` | `Gemini Neon (Medium)` | Default generalist builds, bug fixes, refactors, reviews |
| `quick-and-sharp` | `../../agents/quick-and-sharp.md` | `gemini-4-carbon-low` | `Gemini Carbon (Low)` | Short-leash frontier judgment, claim verification, surgical fixes |

---

## 2. Step 0 — Fail-Closed Preflight

Why `swarm` is used for interactive execution: Antigravity's `invoke_subagent` tool currently accepts only coarse tier enums (`inherit | flash_lite | flash | pro`) and cannot pin exact `(model, effort)` slugs. All four bundled `agents/*.md` therefore set `subagent: false` and `mainAgent: true`—preventing silent coarse-tier auto-routing via `invoke_subagent` outside `/diagonal` while preserving headless `agy --agent <role> --model <exact-slug> -p "<prompt>"`. **This skill explicitly instructs Main to use the `swarm` tool** so every role runs on its exact Gemini `(model, effort)` slug and `planner` sleeps at zero token cost between steps.

1. **Interactive App / CLI session (`swarm` tool available — primary path):**
   - Call `swarm(action="models", all=true)`.
   - Confirm **all four** required slugs (or their exact display names) appear in the available model list:
     `gemini-4-neon-xhigh`, `gemini-helium-high`, `gemini-4-neon-medium`, `gemini-4-carbon-low`.
   - If **any** of the four is missing: **STOP IMMEDIATELY**. Do not start a swarm, spawn any worker, or silently substitute another model. Report the exact missing model(s) and state that Diagonal requires all four exact `(model, effort)` slots with no silent fallback (note: on Gemini Enterprise and Google Cloud Pay As You Go, `gemini-helium-high` requires `agy` CLI `1.5.32+`, administrator enablement, and a `global` or `us` location; users who want a different lineup can edit `agents/` and `skills/diagonal/SKILL.md` in a fork).
2. **Headless CLI / CI pipeline (`swarm` tool unavailable, unsandboxed `agy` on `PATH`):**
   - Run `agy models` and verify all four exact slugs appear. If any is missing, exit immediately with the missing slugs. Use `agy --agent <role> --model <exact-slug> --output-format json -p "<prompt>"` per [references/contract.md](references/contract.md).
3. **Neither exact-pinning runtime available:**
   - **STOP IMMEDIATELY** and tell the user this surface cannot enforce Diagonal's 4-tier exact `(model, effort)` pinning (do not silently degrade to coarse `invoke_subagent` tiers).

---

## 3. Orchestration Loop

### Step 1 — Initialize Run & Invoke `planner` (`gemini-4-neon-xhigh`)

1. Create a run directory outside the user's git working tree: `/tmp/diagonal/<run-id>/` (e.g., `YYYYMMDDTHHMMSSZ-<short-slug>`). Never store receipts or scratch artifacts inside tracked repository paths.
2. Read `../../agents/planner.md` (relative to this `SKILL.md`) to load the exact `planner` role prompt.
3. Name the swarm: `swarm(action="title", title="Diagonal: <short objective>")`.
4. Spawn `planner` via `swarm(action="add", name="planner", model="gemini-4-neon-xhigh", workspace="inherit", brief=...)`. The brief MUST embed the **verbatim** `planner` system prompt (complete body after YAML frontmatter, including the `Required Plan JSON` and `Required Reply to Main` JSON blocks—never summarize or drop the receipt schema), the user's objective, the active workspace path, and `output_path: "/tmp/diagonal/<run-id>/plan.json"`.
5. Wait reactively for `@planner`'s compact JSON receipt (never poll in a loop).
6. Inspect the receipt:
   - If `status == "throw"` (for example, `USER_DECISION_REQUIRED`): kill `planner`, read `/tmp/diagonal/<run-id>/plan.json` if written, and present the exact options and recommendation to the user.
   - If `status == "ok"`: read `/tmp/diagonal/<run-id>/plan.json` and validate that every step defines parallelizable `tasks[]` (with disjoint `write_paths` for `workspace_mode: "inherit"`) and a `gate`. Leave `planner` in `waiting` state (zero token cost while asleep).

### Step 2 — Execute Each Step Mechanically (Parallel Within Step)

Track `completed_receipts = []` and `replan_counts = {}` per `step_id`. For each step `S` in `plan.steps`:

1. **Load role prompts once per role used in `S`:** read `../../agents/<agent>.md` (body after YAML frontmatter) for each unique executor role appearing in `S.tasks`.
2. **Fan out in parallel:** launch **every** task `T` in `S.tasks` concurrently in one turn via `swarm(action="add")`:
   - `name`: lowercase worker name derived from `T.task_id` (e.g., `s1-t1`, `s1-t2`).
   - `model`: exact required slug for `T.agent` (`gemini-helium-high` | `gemini-4-neon-medium` | `gemini-4-carbon-low`).
   - `workspace`: `"inherit"` (read-only tasks or disjoint writers) or `"share"` (only when `T.workspace_mode == "share"`).
   - `brief`: embed the **verbatim** role prompt from `../../agents/<T.agent>.md` (complete body after YAML frontmatter, including its `Required Reply to Main` JSON block—never summarize or truncate the receipt schema) + the full dispatch payload JSON (`task_id`, `agent`, `workspace_mode`, `scope`, `rubric`, `output_path`, `throw_conditions`) + explicit rule: reply ONLY to `@coordinator` with the compact receipt JSON.
3. **Wait reactively** until every task in `S` returns its compact JSON receipt:
   ```json
   {"task_id":"S1-T1","status":"ok|throw","artifact_path":"...","summary":"...","throws":[{"code":"...","reason":"...","recommended_action":"..."}],"counts":{"items_checked":0,"items_total":0,"checks_passed":0,"checks_failed":0,"files_modified":0}}
   ```
   (`"throws"` is `[]` when `"status": "ok"`, and a non-empty array of `{"code","reason","recommended_action"}` objects when `"status": "throw"`; `counts.files_modified` counts repository files only.)
4. **Keep Main's context lean:**
   - Do **not** read bulk files at `artifact_path` while receipts return `status: "ok"` and `counts.checks_failed == 0`, except targeted slices genuinely needed to integrate a `share` workspace or answer the user's final question.
   - Verify receipt schema and consistency: required top-level keys `task_id`, `status` (`"ok"` or `"throw"`), `artifact_path`, `summary`, `throws` (array of `{code, reason, recommended_action}` objects), and `counts` (`items_checked`, `items_total`, `checks_passed`, `checks_failed`, `files_modified`); `status == "ok"` requires `throws == []` and `counts.checks_failed == 0`; `status == "throw"` requires non-empty object entries in `throws`. Treat any missing key, wrong status token, bare-string throw entry, or contradiction as `status: "throw"`.
5. **Land edits & reap step workers:**
   - For `workspace="share"` workers returning `status: "ok"`, integrate their verified changes into the main workspace **in the merge order specified in `S.gate`** before calling `swarm(action="kill", name=...)`. If a merge conflict cannot be resolved cleanly, save the conflicting diff under `/tmp/diagonal/<run-id>/`, kill step workers cleanly, and escalate to **Step 3** as a gate failure.
   - Kill finished step workers (`s<step>-t<index>`) once their receipts are recorded and verified edits are landed. Keep `planner` alive in `waiting` state across every step—including the final step—until its `S.gate` passes.
6. **Evaluate step gate (`S.gate`):**
   - If ANY receipt in `S` returned `status: "throw"`, go straight to **Step 3 (Escalation)**.
   - Otherwise, run `S.gate.command` (if non-null) and check `exit_code == S.gate.expected_exit` and `S.gate.receipt_invariant`.
   - If the gate passes: append step receipts to `completed_receipts` and advance mechanically to the next step **without waking `planner`**.
   - If the gate fails: go to **Step 3 (Escalation)**.

### Step 3 — Exception-Only Escalation (`planner` Delta-Replan)

Invoke `planner` **only** when a task throws or a step gate fails:

1. Increment `replan_counts[S.step_id]`. If `replan_counts[S.step_id] > 2`, stop immediately, kill remaining workers (including `planner`), and report the exact failure, `artifact_path`s, and recommended next decision to the user.
2. Wake the existing asleep `@planner` worker (preserving its full plan context) with a compact `delta_replan` message containing:
   - `mode: "delta_replan"`
   - `plan_path`: active plan file path
   - `failed_step`: `S.step_id`
   - `completed_receipts`: compact receipts from prior passing steps
   - `failed_receipts`: compact receipts from step `S` (including `artifact_path`s so `planner` can read the full diagnostics on disk)
   - `gate_failure`: `{ command, exit_code, stderr_tail }` (or `null` if triggered by executor throw)
   - `output_path`: `"/tmp/diagonal/<run-id>/plan-delta-R<k>.json"`
3. Wait reactively for `@planner`'s compact JSON receipt (same schema as Step 1.4):
   - If `status == "throw"`: tear down all workers and escalate the decision/blocker to the user.
   - If `status == "ok"`: read `plan-delta-R<k>.json` and execute only the patched step and affected downstream steps using Step 2 (embedding the full verbatim role prompt and receipt schema in every replanned worker brief).

### Step 4 — Final Verification, Teardown & Report

1. Only after the final step's `S.gate.command` exits with `expected_exit` and `receipt_invariant` holds (or after `replan_counts[step_id] > 2` halts the run), kill `planner` and confirm via `swarm(action="status")` that zero Diagonal workers remain active.
2. Run a quick `git status` check (if inside a git repo) to confirm no temporary run files leaked into the working tree.
3. Deliver a concise final report to the user summarizing:
   - Steps executed (and whether any exception delta-replans occurred)
   - Modified/created repository paths
   - Verified gate commands and observed pass/fail counts
   - Run artifact directory (`/tmp/diagonal/<run-id>/`) for full logs and receipts
