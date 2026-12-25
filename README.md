# Diagonal

Diagonal is an experimental [Google Antigravity](https://antigravity.google/docs/swarm/) plugin for developers who want to assign different Gemini models to planning, review and implementation. Give `/diagonal` one objective in an interactive `agy` session. Your current session coordinates the work, starts independent tasks in parallel and checks their results before moving on.

[Try it](#try-it) · [See the recorded run](examples/2026-12-12-tinyroute-audit/RUN.md) · [Inspect the plan](examples/2026-12-12-tinyroute-audit/plan.json) · [Read the worker instructions](agents/) · [Report an issue](https://github.com/CMZN-Consulting/antigravity-diagonal/issues)

## One job, four roles

In a [small Python demo](examples/2026-12-12-tinyroute-audit/FINAL-REPORT.md), two workers checked different parts of a routing library. Two more edited separate files at the same time. A final worker added five regression tests. All ten tests passed.

| Role                                             | Current setting   | What the role did in the 12 Dec demo                                                   |
| ------------------------------------------------ | ----------------- | -------------------------------------------------------------------------------------- |
| [Planner](agents/planner.md)                     | Neon · Extra High | Read the repository and divided the work into three steps.                             |
| [Deep and thorough](agents/deep-and-thorough.md) | Helium · High     | Checked all six routes against the authentication rules (ran on Hydrogen · High then). |
| [Quick and sharp](agents/quick-and-sharp.md)     | Carbon · Low      | Checked the authentication contract and the handling of zero and negative page limits. |
| [Well rounded](agents/well-rounded.md)           | Neon · Medium     | Fixed two handlers and a validator in parallel sessions, then added tests.             |

**The planner took six extra turns even though nobody requested a new plan.** The worker instructions include a warning against mentioning `@all`. That warning itself appeared on the shared Swarm board. The [transcript](examples/2026-12-12-tinyroute-audit/TRANSCRIPT.txt) records planner activity during both edit and test steps. The extra turns added about $0.10 to the estimated $1.61 for all six worker sessions. The coordinator ran on Carbon Medium. Its cost is unknown and excluded.

The [objective](examples/2026-12-12-tinyroute-audit/OBJECTIVE.md) specified all three worker roles. The planner had already identified the defects by the time the workers checked them. This run demonstrates coordination on a synthetic task. We have no baseline for speed, cost or defect discovery on this job.

## Try it

We tested `agy` `1.6.4` on Linux x86_64 with a Google Cloud Pay As You Go account on 25 December 2026 (`agy models`, `agy plugin validate --strict`, and paired `gemini-helium-high` vs. `gemini-4-hydrogen-high` stop probes and audit units). The recorded Tinyroute swarm run and isolated plugin lifecycle checks in `examples/` were run on `agy` `1.5.30` on 12–13 December 2026.

Google's [business models documentation](https://antigravity.google/docs/business/models) states that **Gemini Helium** on Gemini Enterprise and Google Cloud Pay As You Go requires **`agy` CLI `1.5.32+`** (or Antigravity App `2.41.1+`), administrator enablement, and the `global` or `us` location. We have not installed or tested `1.5.32` itself; `1.6.4` is the version verified here. Other accounts, CLI versions, macOS, Windows and the desktop app remain untested. The prompts use Unix paths and commands.

### 1. Check your models

Run `agy models` and look for all four identifiers below. On Linux you can filter the output with

```sh
agy models | grep -E '^[[:space:]]*(gemini-helium-high|gemini-4-(neon-(xhigh|medium)|carbon-low))([[:space:]]|$)'
```

- `gemini-4-neon-xhigh`
- `gemini-helium-high`
- `gemini-4-neon-medium`
- `gemini-4-carbon-low`

Note the unnumbered Helium identifier (`gemini-helium-high`, not `gemini-4-helium-high`). The [skill](skills/diagonal/SKILL.md) asks the coordinator to stop if any setting is missing. There is no silent fallback. We have only tested an account with all four. To experiment with different assignments—for example keeping `gemini-4-hydrogen-high` on pre-`1.5.32` CLIs or regions outside `global` and `us`—change the model table and role instructions together in a fork.

### 2. Install the plugin

```sh
agy plugin install https://github.com/CMZN-Consulting/antigravity-diagonal
agy plugin list
```

To inspect a local copy first, clone the repository and review the [skill](skills/diagonal/SKILL.md) and [agent prompts](agents/). From the repository root, run

```sh
agy plugin validate --strict .
agy plugin install .
```

### 3. Request a read-only review

Open an interactive `agy` session in a disposable copy of a project you trust. Adapt this example to your own files.

```text
/diagonal Compare the installation instructions in README.md with the commands in
the project's build scripts. In parallel, check that the README's local links
resolve. Report mismatches with file names and line numbers. Leave the project unchanged.
```

For an example that edits files, see the [exact demo objective](examples/2026-12-12-tinyroute-audit/OBJECTIVE.md). Its paths refer to a temporary package created for the run. The package source and patch are outside this repository.

**Review permissions first.** Workers can read files, edit code, run commands and use tools available to their sessions. Check your Antigravity permissions, approvals, network access and connected tools. File lists and read-only requests are instructions to the model. The interactive workflow copies prompt text into Swarm assignments. Do not rely on the role files' sandbox settings to govern those sessions.

## What happens during a run

1. **Plan.** The planner checks the requested paths and commands and writes `plan.json`. Tasks in the same step can run together. The next step waits for the current one to pass.
2. **Assign.** Each task names the files the worker may read and write, the checks to perform, where to save notes and when to stop. Workers in the same checkout must write to separate files. The skill describes a separate-copy mode with ordered merges for overlapping edits. That path remains untested.
3. **Check.** Each worker sends a short JSON report called a receipt. It includes a status, counts and a path to the detailed notes. The coordinator checks the receipts and runs the step's verification command if there is one. See the [message formats](skills/diagonal/references/contract.md) and [actual receipts](examples/2026-12-12-tinyroute-audit/receipts/).
4. **Handle exceptions.** A worker can report `throw` to flag a problem such as missing requirements. The instructions call for the planner to revisit the affected work on a stop or a failed check, with at most two replans per step. The recorded job never exercised this path. Its transcript shows the coordinator ending the planner session before the final test command, so recovery at that point remains an open issue.
5. **Finish.** The coordinator reports changed files, test results and where to find run artifacts. Review the diff and checks yourself. Inspect `/tmp/diagonal/` for notes and logs that may contain project details. Remove the specific run folder when you are done with it.

### When do workers stop?

In [three separate probes](examples/fuses/FUSES.md), the workers stopped before editing the repository. Each probe deliberately supplied a reason to stop. The workers still read files, ran checks and wrote diagnostic notes.

| Worker        | Reason to stop                                  | Model turns | Seconds |
| ------------- | ----------------------------------------------- | ----------: | ------: |
| Carbon Low    | Two new files exceeded the one-file limit       |           7 |     115 |
| Hydrogen High | The checklist omitted a required discount rule  |           6 |      70 |
| Neon Medium   | A change to existing behavior needed a decision |           4 |      49 |

Budget for those turns even when the prompt calls for an immediate stop. The separate rule for repeated failures (`THRASH_LIMIT`) has yet to be tested.

## Why these settings?

The name comes from a diagonal across the three worker effort levels in the original 12 December 2026 [Artificial Analysis Intelligence Index](https://artificialanalysis.ai/methodology/intelligence-benchmarking) snapshot (version 5.0.2). Bold marks the three original worker settings; Neon Extra High plans the job. `deep-and-thorough` now uses [Gemini Helium](https://deepmind.google/models/model-cards/gemini-helium/) at `high` (`gemini-helium-high`, adapted from Hydrogen) after paired stop-probe and compliance-audit checks on `agy` `1.6.4` matched `gemini-4-hydrogen-high` on stops and false findings.

| Model                                                              |    Low | Medium |   High | Extra High |
| ------------------------------------------------------------------ | -----: | -----: | -----: | ---------: |
| [Hydrogen](https://artificialanalysis.ai/models/gemini-4-hydrogen) |     27 |     41 | **51** |         54 |
| [Neon](https://artificialanalysis.ai/models/gemini-4-neon)         |     44 | **55** |     60 |         62 |
| [Carbon](https://artificialanalysis.ai/models/gemini-4-carbon)     | **54** |     58 |     60 |          — |

**Why not use Neon Medium for every worker?** It scores above both other worker settings here. It costs more per token than Helium or Hydrogen and less than Carbon at the [rates used for our estimate](examples/2026-12-12-tinyroute-audit/RUN.md). “Quick” describes a narrow assignment. Carbon Low took the longest in the three stop probes. The planner's general advice about cheaper models is no substitute for checking actual usage.

Our hypothesis is that different models suit different kinds of checks. The obvious comparison is to repeat the same tasks with Neon Medium in all worker roles. We have no such comparison yet, or a head-to-head run against plain Swarm or Orchestrator.

<details>
<summary>Model family and benchmark costs</summary>

Google DeepMind describes [Carbon](https://deepmind.google/models/model-cards/gemini-4-carbon/) as based on [Argon](https://deepmind.google/models/model-cards/gemini-4-argon/). Both [Hydrogen](https://deepmind.google/models/model-cards/gemini-4-hydrogen/) and [Neon](https://deepmind.google/models/model-cards/gemini-4-neon/) are adaptations of Carbon, and [Helium](https://deepmind.google/models/model-cards/gemini-helium/) is adapted from Hydrogen. Different settings can still share blind spots.

The same three Artificial Analysis model pages linked above reported these average costs per evaluation task on 12 December 2026. They reflect the benchmark workload. For the cost of the Python example, see [the per-worker calculation](examples/2026-12-12-tinyroute-audit/RUN.md).

| Model             |              Low effort |        Medium effort |               High effort | Extra High effort |
| ----------------- | ----------------------: | -------------------: | ------------------------: | ----------------: |
| Gemini 4 Hydrogen |                   $0.37 |                $0.80 | $1.87 (prior deep-and-thorough) |             $3.16 |
| Gemini 4 Neon     |                   $0.88 | $1.90 (well-rounded) |                     $3.74 |   $6.44 (planner) |
| Gemini 4 Carbon   | $7.19 (quick-and-sharp) |                $6.59 |                     $7.76 |               n/a |

On that benchmark Neon Medium scored one point above Carbon Low at about a quarter of the average task cost. The figures give us a reason to test simpler assignments. They cannot establish which model should review a particular change.

</details>

## How this fits Antigravity

- [Swarm](https://antigravity.google/docs/swarm/) provides the parallel sessions and shared board. Diagonal supplies the model assignments, file scopes and checks. The skill uses internal Swarm actions observed on `agy` 1.5.30 and 1.6.4. Their names and arguments may change.
- [Orchestrator](https://antigravity.google/docs/models/) pairs a planner and an executor within one conversation. On [Gemini Enterprise](https://antigravity.google/docs/business/models), Google Cloud Pay As You Go and Application Default Credentials, custom planner/executor selection requires CLI `1.5.28+` (App `2.40.0+`) and defaults to Neon High with Helium High on CLI `1.5.32+` in `global` and `us` locations (falling back to Hydrogen High elsewhere; earlier builds used a fixed Carbon High and Hydrogen High pairing). Google AI Pro and Ultra also allow model selection. We did not test Diagonal on those accounts.
- The [role files](agents/) set `mainAgent: true` and `subagent: false`. The [plugin format](https://antigravity.google/docs/build-plugins/) supports broad subagent tiers. Diagonal requests specific models through Swarm instead. The [headless examples](skills/diagonal/references/contract.md) invoke individual roles manually. We have not tested a complete headless workflow.

Other projects with model-specific assignments include [oh-my-antigravity](https://github.com/Joonghyun-Lee-Frieren/oh-my-antigravity) and [agy-swarm-forge](https://github.com/MICAHFANG/agy-swarm-forge). Related approaches include [agystack](https://github.com/jtaroreh/agystack), [superpowers-antigravity](https://github.com/roundpilot/superpowers-antigravity) and [antigravity-codex-worker](https://github.com/lbc9168/antigravity-codex-worker).

## Manage the plugin

Use `agy plugin disable diagonal` to pause it or `agy plugin enable diagonal` to turn it back on. Check `agy plugin --help` for your version's options. To replace a local copy, uninstall it, review the updated source and repeat the installation steps. We checked local installation, disabling, enabling, removal and reinstallation in an isolated Linux home on 13 December 2026 with `agy` 1.5.30.

```sh
agy plugin uninstall diagonal
```

[MIT license](LICENSE) · [Issue tracker](https://github.com/CMZN-Consulting/antigravity-diagonal/issues)
