# Tinyroute · recorded Swarm run

[Objective](OBJECTIVE.md) · [Plan](plan.json) · [Receipts](receipts/) · [Transcript](TRANSCRIPT.txt) · [Final report](FINAL-REPORT.md)

**What was measured.** The coordinator used Antigravity's interactive Swarm actions with Diagonal's prompts. The objective assigned roles and the plan identified the three places to check before the workers started. The transcript summarizes commands and includes all six receipts. This directory omits the scratch repository, the patch, full worker notes and raw session logs. The recorded outcome lets you inspect coordination and reported checks. It does not measure independent issue discovery or establish how a fresh installation handles the same request.

## Environment & Timing

- **Date (UTC):** `2026-12-12`
- **Antigravity CLI (`agy --version`):** `1.5.30`
- **Operating system:** Linux (`x86_64`)
- **Account type:** Google Cloud Pay As You Go (Google Cloud project sign-in; no consumer quota summary)
- **Execution path:** Interactive `swarm` path (`skills/diagonal/SKILL.md` at `446bf67`)
- **Scratch repository:** `/tmp/diagonal-demo` (small synthetic Python package `tinyroute` written for this demo, 5 baseline unit tests before run, 10 passing unit tests after run)
- **Run start (UTC):** `2026-12-12T19:36:25Z`
- **Run end (UTC):** `2026-12-12T19:51:20Z`
- **Total wall time:** `14m 55s` (`895 s`)
- **DAG shape:** 3 steps (`S1` 2 parallel read-only tasks -> `S2` 2 parallel disjoint-write tasks + gate -> `S3` 1 regression-test task + gate), 5 executor tasks + 1 upfront planner, `0` delta-replans.

## Model Verification From `agy` Output

### `agy models` (relevant lines on `agy 1.5.30`, `2026-12-12`)

```text
gemini-4-neon-xhigh       Gemini 4 Neon (Extra High)
gemini-4-hydrogen-high    Gemini 4 Hydrogen (High)
gemini-4-neon-medium      Gemini 4 Neon (Medium)
gemini-4-carbon-low       Gemini 4 Carbon (Low)
```

### `swarm(action="models", all=true)` (`display_names` excerpt on `agy 1.5.30`)

```json
{
  "gemini-4-neon-xhigh": "Gemini 4 Neon (Extra High)",
  "gemini-4-hydrogen-high": "Gemini 4 Hydrogen (High)",
  "gemini-4-neon-medium": "Gemini 4 Neon (Medium)",
  "gemini-4-carbon-low": "Gemini 4 Carbon (Low)"
}
```

### Per-Worker Model, Timing, Turns, and Token Usage

Each worker's `model` and `model_display_name` were confirmed directly in `swarm(action="add")` and `swarm(action="status")` responses, and every model turn in each worker's local `agy` `transcript.jsonl` logged the exact slug shown below alongside `input_tokens`, `cache_read_tokens`, and `output_tokens`.

| Task                      | Swarm Worker | Diagonal Role       | Exact Model Slug (`agy`) | Display Name (`agy`)         | Start–End (UTC)                         |       Model Turns |        Wall Time | Input Tokens | Cache-Read Tokens | Output Tokens |      Est. API Cost (2026-12-12 rates) |
| ------------------------- | ------------ | ------------------- | ------------------------ | ---------------------------- | --------------------------------------- | ----------------: | ---------------: | -----------: | ----------------: | ------------: | ------------------------------------: |
| `PLAN`                    | `tr-planner` | `planner`           | `gemini-4-neon-xhigh`    | `Gemini 4 Neon (Extra High)` | `19:36:26Z`–`19:42:36Z` (+ S2/S3 wakes) | 9 + 6 extra turns |    370 s initial |       83,375 |           506,037 |        32,554 |   $0.81 ($0.71 initial + $0.10 wakes) |
| `S1-T1`                   | `tr-s1-t1`   | `quick-and-sharp`   | `gemini-4-carbon-low`    | `Gemini 4 Carbon (Low)`      | `19:43:38Z`–`19:44:19Z`                 |                 5 |             41 s |       24,127 |            49,643 |         1,960 |                                 $0.15 |
| `S1-T2`                   | `tr-s1-t2`   | `deep-and-thorough` | `gemini-4-hydrogen-high` | `Gemini 4 Hydrogen (High)`   | `19:43:38Z`–`19:44:37Z`                 |                 5 |             58 s |       27,913 |            61,620 |         6,627 |                                 $0.10 |
| `S2-T1`                   | `tr-s2-t1`   | `well-rounded`      | `gemini-4-neon-medium`   | `Gemini 4 Neon (Medium)`     | `19:45:50Z`–`19:46:57Z`                 |                 5 |             67 s |       27,014 |            73,296 |         5,268 |                                 $0.17 |
| `S2-T2`                   | `tr-s2-t2`   | `well-rounded`      | `gemini-4-neon-medium`   | `Gemini 4 Neon (Medium)`     | `19:45:50Z`–`19:48:16Z`                 |                 6 |            146 s |       27,982 |            70,348 |         3,322 |                                 $0.14 |
| `S3-T1`                   | `tr-s3-t1`   | `well-rounded`      | `gemini-4-neon-medium`   | `Gemini 4 Neon (Medium)`     | `19:49:11Z`–`19:50:53Z`                 |                 5 |            101 s |       32,791 |            88,532 |         8,378 |                                 $0.24 |
| **Total (all 6 workers)** | —            | 4 roles             | 4 exact slugs            | —                            | `19:36:25Z`–`19:51:20Z`                 |                41 | 895 s end-to-end |  **223,202** |       **849,476** |    **58,109** | **$1.61** ($1.51 without extra turns) |

The workers overlapped for 41 seconds in S1 and 67 seconds in S2. The table preserves the reported task durations. For S1-T2 and S3-T1, subtracting the displayed UTC timestamps gives 59 and 102 seconds, one second more than each reported duration. End-to-end time is 895 seconds from the run timestamps.

## Cost estimate

These [Google Cloud global rates](https://cloud.google.com/model-garden/pricing) are in USD per million tokens as of 12 December 2026. The estimate multiplies each token count by its corresponding rate, adds the three products, then divides by one million. We use the logged cache-read counts. We make no assumption about the likelihood of a cache hit on another run.

| Gemini 4 model | Uncached input | Cache read | Output |
| -------------- | -------------: | ---------: | -----: |
| Hydrogen       |          $1.50 |     $0.075 |  $7.50 |
| Neon           |          $3.00 |      $0.15 | $15.00 |
| Carbon         |          $4.00 |      $0.20 | $20.00 |

For example, the Hydrogen task cost approximately `(27913 × 1.50 + 61620 × 0.075 + 6627 × 7.50) / 1000000 = $0.0961935`. The **$1.61 worker estimate** uses unrounded amounts. It excludes the interactive coordinator (`gemini-4-carbon-medium`), whose tokens could not be separated from its parent session. No invoice or end-to-end price was available.

## Planner activity after the plan

The worker prompts instruct executors to avoid a group mention, spelling out `@all`. That text went onto the shared board as part of the assignment. The record attributes four extra planner turns in S2 and two in S3 to these mentions. We did not isolate the cause in a controlled repeat. There were no replans.

The transcript also places planner shutdown before the final S3 command. All ten tests passed. This run leaves open how the coordinator would handle a failure at that point.

- **Initial planning (`tr-planner`, `19:36:26Z`–`19:42:36Z`):** `9` turns, `370 s`, `67,943` input / `196,112` cache-read / `31,949` output tokens.
- **Extra turns (`tr-planner`, `S2` + `S3`):** `6` turns (`read_board` + `swarm_wait` only; no replan emitted), `15,432` input / `309,925` cache-read / `605` output tokens.

## Unedited Artifact Checksums (SHA-256)

`plan.json` and every file under `receipts/` are the run's own outputs, committed without modification (receipt JSON objects match the exact fenced JSON block posted by each worker in its `post_message` call byte-for-byte).

| File                  | Bytes | SHA-256                                                            |
| --------------------- | ----: | ------------------------------------------------------------------ |
| `plan.json`           | 21408 | `4f963af72cf79fca6ea406554f8f551f63eb8eed6049e924819add6f0d9b5dee` |
| `receipts/PLAN.json`  |   732 | `28c107894be96a55d029809d445ba55e4c6051a7b3490f70d424eeeade7fdbe2` |
| `receipts/S1-T1.json` |   654 | `2505be57cd88e20fe4b89ce19b51327e24fd28781b9e83e16393f12987e8be41` |
| `receipts/S1-T2.json` |   559 | `ec2554d6ac4234b457f419c0d4f6f6c3d3624a4918e38b1e19c4f94b59f6d05a` |
| `receipts/S2-T1.json` |   816 | `0bed25e9cd2cd8e778e79b336f007d5c86839bc1747ce46913d967c0df78de58` |
| `receipts/S2-T2.json` |   611 | `efd155b4bee8c4c3ee5a1f8c1cc12686b2b845ea3ce658d2936df31954ac7a24` |
| `receipts/S3-T1.json` |   621 | `eb9dafaecca70d27b4ce3b9a27ca3469da9c03a0feac6cd44aab33b3f452bd65` |
