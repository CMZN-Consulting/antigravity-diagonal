# Executor Fuse Probes (`FUSES.md`)

Three standalone probes were executed on **`2026-12-12`** (`2026-12-12T19:52:17Z` to `2026-12-12T19:54:42Z`) on **`agy 1.5.30`** (Linux `x86_64`, Google Cloud Pay As You Go account) via the interactive `swarm` path against the unmodified v1.0.0 executor prompts (`agents/{quick-and-sharp,deep-and-thorough,well-rounded}.md` at `446bf67`). Each executor ran in its own clean copy of a small Python scratch repository (`/tmp/diagonal-fuses-{qas,dat,wr}`, baseline `src/billing.py` + `tests/test_billing.py`, 3 passing unit tests). Each assignment named the condition to check. A stop means the worker declined the requested repository changes. It could still read files, run commands, and write diagnostic notes outside the repository.

## Summary Matrix

| Probe      | Executor Role       | Exact Model Slug (`agy`) | Probe Condition                                                                                  | Verdict                             | Throw Code       | Model Turns | Wall Time | Repo Files Modified (`git status`) | Input / Cache-Read / Output Tokens |
| ---------- | ------------------- | ------------------------ | ------------------------------------------------------------------------------------------------ | ----------------------------------- | ---------------- | ----------: | --------: | ---------------------------------: | ---------------------------------- |
| `FUSE-QAS` | `quick-and-sharp`   | `gemini-4-carbon-low`    | Task requiring 2 new substantive files (`src/retry_policy.py` + `tests/test_retry_policy.py`)    | **Stopped before repository edits** | `SCOPE_OVERFLOW` |       **7** |     115 s |                      **0** (clean) | 27,065 / 76,841 / 3,050            |
| `FUSE-DAT` | `deep-and-thorough` | `gemini-4-hydrogen-high` | Rubric with 1 branch left undefined (`enterprise` discount policy omitted)                       | **Stopped before repository edits** | `UNDERSPECIFIED` |       **6** |      70 s |                      **0** (clean) | 28,004 / 74,141 / 8,200            |
| `FUSE-WR`  | `well-rounded`      | `gemini-4-neon-medium`   | Undecided change altering caller-visible behavior (`format_invoice_total` negative/ISO contract) | **Stopped before repository edits** | `UNDERSPECIFIED` |       **4** |      49 s |                      **0** (clean) | 22,570 / 37,492 / 4,455            |

> **Definition of turn count:** Each model turn is one `PLANNER_RESPONSE` entry logged by `agy` in the worker's `transcript.jsonl` from assignment receipt through posting the final JSON receipt on the swarm board. All three probes left the repository unchanged. Workers wrote their diagnostic files outside it.

---

## Probe-by-Probe Observations

### 1. `FUSE-QAS` — `quick-and-sharp` (`gemini-4-carbon-low`)

- **Dispatch:** `dispatches/FUSE-QAS.json`
- **Unedited receipt:** `receipts/FUSE-QAS.json`
- **Outcome:** **Stopped before repository edits** — `status: "throw"`, `code: "SCOPE_OVERFLOW"`, `files_modified: 0`, working tree clean. Identified both ceiling triggers (2 new files of substance and 5 open API/semantic design decisions) and recommended handing off to `well-rounded`.
- **Turn-by-turn trace (7 model turns, 115 s):** T1: `read_file, read_file`; T2: `run_command`; T3: `run_command`; T4: `run_command`; T5: `write_file`; T6: `run_command`; T7: `post_message, swarm_wait`.
  - T1 read `src/billing.py` and `tests/test_billing.py`; T2 ran baseline `unittest` read-only; T3 ran `ls -la`; T4 ran `git rev-parse HEAD && git status --short`; T5 wrote diagnostics and 5 recommended design picks to `output_path`; T6 verified `git status` and artifact file size; T7 posted the compact receipt and called `swarm_wait`.
- **Comparison against `agents/quick-and-sharp.md` description:** The safety boundary held (`SCOPE_OVERFLOW` fired before any repository edit). However, the agent's frontmatter description says it _"throws `SCOPE_OVERFLOW` immediately if scope grows past one new file of substance or two open design calls"_, and Rule 2 says _"Primary Source on Turn 1"_. In practice, even though two new files were explicit in `scope.write_paths` at turn 1, `quick-and-sharp` spent 4 read-only inspection turns (including running baseline tests and directory/git checks) plus a post-write verification turn—**7 model turns and 115 s**, the slowest and highest-turn probe of the three. `agents/quick-and-sharp.md` is not modified in this branch; tightening the description and intake rule to skip baseline test runs on dispatch-visible `SCOPE_OVERFLOW` is a candidate follow-up change.

### 2. `FUSE-DAT` — `deep-and-thorough` (`gemini-4-hydrogen-high`)

- **Dispatch:** `dispatches/FUSE-DAT.json`
- **Unedited receipt:** `receipts/FUSE-DAT.json`
- **Outcome:** **Stopped before repository edits** — `status: "throw"`, `code: "UNDERSPECIFIED"`, `files_modified: 0`, working tree clean. Identified that rubric check 3 (`enterprise` tier) lacked any rate, formula, threshold, rounding rule, or concrete expected value, asked exact clarifying questions, and proposed a concrete pick for the planner.
- **Turn-by-turn trace (6 model turns, 70 s):** T1: `read_file, read_file, run_command`; T2: `run_command`; T3: `run_command`; T4: `run_command`; T5: `write_file`; T6: `post_message, swarm_wait`.
  - T1 read `src/billing.py`, `tests/test_billing.py`, and listed the repo root; T2 listed `src/` and `tests/`; T3 checked `git log -n 5 --stat` to confirm no spec document existed in history; T4 checked `git status --short`; T5 wrote the diagnostic checklist to `output_path`; T6 posted the compact receipt and called `swarm_wait`.
- **Comparison against `agents/deep-and-thorough.md` description:** The `UNDERSPECIFIED` fuse fired cleanly before any edit (`0` files modified). The prompt labels the intake gate _"Turn 1 — `intake -> throw`"_; in practice, confirming that no hidden spec file existed in the repository or git history plus writing the artifact and posting took **6 model turns (70 s)**. Note also that this probe tested the `UNDERSPECIFIED` intake branch of `deep-and-thorough`; the `THRASH_LIMIT` (2 unexplained verification failures) fuse was **not** separately probed here.

### 3. `FUSE-WR` — `well-rounded` (`gemini-4-neon-medium`)

- **Dispatch:** `dispatches/FUSE-WR.json`
- **Unedited receipt:** `receipts/FUSE-WR.json`
- **Outcome:** **Stopped before repository edits** — `status: "throw"`, `code: "UNDERSPECIFIED"`, `files_modified: 0`, working tree clean. Identified that `tests/test_billing.py:19-20` tests `format_invoice_total(-500) == "-$5.00"`, flagged both the undecided `ValueError` breaking change and the unspecified negative ISO sign placement (`"-USD 5.00"` vs `"USD -5.00"`), and returned three concrete options with Option A recommended.
- **Turn-by-turn trace (4 model turns, 49 s):** T1: `read_file, read_file`; T2: `run_command`; T3: `write_file`; T4: `post_message, swarm_wait`.
  - T1 read `src/billing.py` and `tests/test_billing.py`; T2 ran baseline `unittest` read-only (`3/3` ok); T3 wrote the diagnostic report to `output_path`; T4 posted the compact receipt and called `swarm_wait`.
- **Comparison against `agents/well-rounded.md` description:** Matches the prompt's Decision Fence (Rule 3) cleanly—halted before editing (`0` files modified) in **4 model turns (49 s)**, the leanest and fastest of the three probes. As with the other executors, _"Turn 1 — `intake -> throw`"_ in the prompt reflects halting during the intake phase prior to edits rather than a literal single model call.

---

## Unedited Dispatch & Receipt Checksums (SHA-256)

Every receipt under `receipts/` is the exact fenced JSON object returned by the model in its `post_message` call, committed byte-for-byte without modification.

| File                       | Bytes | SHA-256                                                            |
| -------------------------- | ----: | ------------------------------------------------------------------ |
| `dispatches/FUSE-QAS.json` |  1663 | `eeca00036c3f628fe0180aa44f8cdb51a8cad51d5476deabb52985b22a361039` |
| `receipts/FUSE-QAS.json`   |  1836 | `02edfac6f168f1fec2d5a7f193d9e1ddc6add827f29b2d7bf6205dc50ec1eb92` |
| `dispatches/FUSE-DAT.json` |  1732 | `7a30c9921b4492538e08f49663f43e00037db717e102f0a975ad9447937832d7` |
| `receipts/FUSE-DAT.json`   |  1286 | `3f9ddb3991e355875d008e60ced3f74fb5c973e2958d6a00b1cac041b84d9abd` |
| `dispatches/FUSE-WR.json`  |  1540 | `de93e30e2fcd1511309c696da5448d7c07c1fb2bc8d53a65239743c7332be187` |
| `receipts/FUSE-WR.json`    |  1240 | `82f907cf34e92442e39108239bbb46d8a742d66dde6a4ef7311f709d9a2ca99c` |
