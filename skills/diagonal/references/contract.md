# Diagonal Wire Contract & Headless CLI Reference

Reference schemas and examples for `skills/diagonal/SKILL.md` and `agents/{planner,deep-and-thorough,well-rounded,quick-and-sharp}.md`.

---

## 1. Dispatch Payload Schema (Planner -> Main -> Executor)

Every task emitted by `planner` and dispatched by Main carries the four canonical contract keys (`scope`, `rubric`, `output_path`, `throw_conditions`) plus routing metadata (`task_id`, `agent`, `workspace_mode`):

```json
{
  "task_id": "S1-T2",
  "agent": "deep-and-thorough",
  "workspace_mode": "inherit",
  "scope": {
    "objective": "Audit every route handler under src/api/ for missing auth middleware.",
    "read_paths": ["src/api/**/*.ts", "src/middleware/auth.ts"],
    "write_paths": [],
    "out_of_scope": ["src/web/**", "package.json"]
  },
  "rubric": {
    "checks": [
      "Enumerate all exported route handlers 1..M under src/api/",
      "Verify each handler applies requireAuth or is listed in PUBLIC_ROUTES in src/middleware/auth.ts"
    ],
    "done_criteria": [
      "Every handler 1..M recorded in output_path with file:line and auth status",
      "Zero unverified handlers remaining"
    ]
  },
  "output_path": "/tmp/diagonal/20261209T180000Z-api-auth/S1-T2.md",
  "throw_conditions": [
    "src/middleware/auth.ts does not exist or exports no PUBLIC_ROUTES list",
    "Route registration uses a dynamic loader whose targets cannot be statically resolved",
    "2 unexplained verification failures on the same check"
  ]
}
```

---

## 2. Compact File-Backed Receipt Schema (Executor -> Main)

Executors write all bulk logs, checklists, diffs, and evidence to `output_path` on disk and return **only** this compact JSON receipt to Main:

```json
{
  "task_id": "S1-T2",
  "status": "ok",
  "artifact_path": "/tmp/diagonal/20261209T180000Z-api-auth/S1-T2.md",
  "summary": "Audited 14/14 route handlers under src/api/; 12 enforce requireAuth, 1 is listed in PUBLIC_ROUTES, and 1 (src/api/export.ts:42) lacks auth middleware.",
  "throws": [],
  "counts": {
    "items_checked": 14,
    "items_total": 14,
    "checks_passed": 2,
    "checks_failed": 0,
    "files_modified": 0
  }
}
```

Field rule: `counts.files_modified` counts only repository files created or modified (never `output_path` or files under `/tmp/diagonal/`); read-only tasks (`scope.write_paths: []`) and pre-edit throws MUST report `files_modified: 0`. `"throws"` MUST be `[]` when `"status": "ok"`, and a non-empty array of `{"code", "reason", "recommended_action"}` objects when `"status": "throw"`.

### Example `throw` Receipt (`quick-and-sharp` Early Scope Fuse)

```json
{
  "task_id": "S2-T1",
  "status": "throw",
  "artifact_path": "/tmp/diagonal/20261209T180000Z-api-auth/S2-T1.md",
  "summary": "Patching src/api/export.ts requires new streaming token middleware plus 3 open API-compatibility decisions; halting under early scope fuse.",
  "throws": [
    {
      "code": "SCOPE_OVERFLOW",
      "reason": "Fix requires 2 new files (middleware + integration test fixture) and 3 open design calls documented in artifact_path.",
      "recommended_action": "Reroute implementation to well-rounded after settling streaming token header format and 401 vs 403 status code."
    }
  ],
  "counts": {
    "items_checked": 3,
    "items_total": 3,
    "checks_passed": 1,
    "checks_failed": 0,
    "files_modified": 0
  }
}
```

### Canonical Throw Codes

| Code | Emitted By | Meaning |
|---|---|---|
| `FALSE_PREMISE` | All 4 agents | A path, symbol, interface, or factual assumption in `scope` does not match the repo. |
| `UNDERSPECIFIED` | All 4 agents | Rubric lacks concrete pass/fail criteria, specs conflict, or an undecided change alters caller-visible behavior. |
| `THRASH_LIMIT` | All 3 executors | 2 unexplained failures on the same verification check or approach; fuse tripped to prevent spin. |
| `SCOPE_OVERFLOW` | `quick-and-sharp` | Scope exceeds `> 1` new file of substance or `> 2` open design calls. |
| `VERIFICATION_FAILED` | All 3 executors | Required rubric check failed with an explained blocker outside `scope.write_paths`. |
| `BLOCKED` | All 4 agents | External environment, permission, or dependency block preventing completion. |
| `USER_DECISION_REQUIRED` | `planner` | Objective contains an unresolvable product/policy decision that must be confirmed by the user. |

---

## 3. Delta-Replan Escalation Payload (Main -> `planner`)

Sent **only** when an executor returns `status: "throw"` or a step gate fails:

```json
{
  "mode": "delta_replan",
  "plan_path": "/tmp/diagonal/20261209T180000Z-api-auth/plan.json",
  "failed_step": "S2",
  "completed_receipts": [
    {
      "task_id": "S1-T1",
      "status": "ok",
      "artifact_path": "/tmp/diagonal/20261209T180000Z-api-auth/S1-T1.md",
      "summary": "Confirmed auth middleware contract in src/middleware/auth.ts:18-64.",
      "throws": [],
      "counts": {"items_checked": 1, "items_total": 1, "checks_passed": 1, "checks_failed": 0, "files_modified": 0}
    }
  ],
  "failed_receipts": [
    {
      "task_id": "S2-T1",
      "status": "throw",
      "artifact_path": "/tmp/diagonal/20261209T180000Z-api-auth/S2-T1.md",
      "summary": "Scope grew past 1 new file and 2 open design calls.",
      "throws": [
        {
          "code": "SCOPE_OVERFLOW",
          "reason": "Requires 2 new files and 3 open design calls.",
          "recommended_action": "Reroute to well-rounded."
        }
      ],
      "counts": {"items_checked": 3, "items_total": 3, "checks_passed": 1, "checks_failed": 0, "files_modified": 0}
    }
  ],
  "gate_failure": null,
  "output_path": "/tmp/diagonal/20261209T180000Z-api-auth/plan-delta-R1.json"
}
```

---

## 4. Headless CLI / CI Dispatch (`agy -p`)

When orchestrating from an unsandboxed shell or CI runner (outside an interactive `swarm` session), verify all four required slugs via `agy models` and invoke each bundled plugin agent natively with `--agent` + `--model`:

```bash
# 1. Fail-closed preflight
available="$(agy models)"
for slug in gemini-4-neon-xhigh gemini-helium-high gemini-4-neon-medium gemini-4-carbon-low; do
  grep -q "^${slug}\b" <<<"$available" || { echo "Missing required Diagonal model: ${slug}" >&2; exit 1; }
done

# 2. Plan upfront with Neon @ XHigh
agy --agent planner --model gemini-4-neon-xhigh --output-format json -p "<objective + output_path>"

# 3. Dispatch executors in parallel on exact pinned models
agy --agent deep-and-thorough --model gemini-helium-high --output-format json -p "<S1-T1 payload>" &
agy --agent well-rounded      --model gemini-4-neon-medium   --output-format json -p "<S1-T2 payload>" &
agy --agent quick-and-sharp   --model gemini-4-carbon-low    --output-format json -p "<S1-T3 payload>" &
wait
```

Because `agy --model <slug> -p "<prompt>"` exits non-zero (`exit 1`) on any unavailable model, this path also enforces Diagonal's hard model requirement with zero degraded fallback.
