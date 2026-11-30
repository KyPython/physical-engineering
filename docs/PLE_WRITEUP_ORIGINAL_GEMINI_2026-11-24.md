# From a Valid ZIP to a Verified Takeoff

**Reconstructed entry commit** `467d992c37abc063542117e0fdaa4182c9ecd3b4`

[Submission repository](https://github.com/KyPython/ple-submission-agy-gemini) · [Exact revision](https://github.com/KyPython/ple-submission-agy-gemini/commit/467d992c37abc063542117e0fdaa4182c9ecd3b4)

An electrical takeoff passed basic file checks with **52 devices** on a sheet that supported **51**. That one discrepancy shows what the Antigravity CLI and Gemini 4 Argon harness missed. It could open drawings and produce a complete archive, but it had no check that traced each reported quantity back to the source revision. Across the 29 public dev tasks, the original harness produced three usable exports and averaged **0.052074**. The case study follows the mismatch from drawing to archive and identifies the check that could catch it on a future run.

## Approach

This entry wraps Antigravity CLI 1.4.10 with the PLE WebSocket protocol and uses `google-cloud/gemini-4-argon` at high reasoning effort. The harness gives the model the task instructions, provisions a restricted tool configuration, and forwards allowed file, shell, and MCP operations through the task relay. The model uses the same workflow across engineering disciplines. It writes deliverables to the task workspace and returns a closing summary.

The tool interface supports viewing drawings and PDFs as page images rendered in the task container. A deterministic post-run gate checks discoverable deliverables for basic existence and syntax before the session closes. The original run exposed a gate bug. The evaluator may omit the `ok` field from a successful shell response, which the original gate treated as a failure.

![Serve and task container architecture](ple-original-run-figures/architecture.png)

*Figure 1. The serve container runs the model client. Engineering files and tools stay in the offline task container, where the harness can also inspect deliverables before it exits.*

## What the electrical takeoff exposed

On the device-takeoff task, the model submitted a usable archive and scored **0.243478**. A manual review traced one quantity error to E-201 revision 1. The count in the takeoff was 52, while the reviewed drawing supported 51. An engineering review of a takeoff would trace each quantity to the drawing revision, reconcile the schedule to the estimate, and check specified equipment and cost totals as separate steps. The agent produced the files, but its end-of-run check could not establish those relationships.

In an offline diagnostic, a manual correction to the count, catalogue assemblies and specification language scored **0.969898** on the individual verifier. The edits were evaluated together, so the experiment measures their combined effect. The autonomous result is **0.243478**. A follow-up harness would record the drawing and revision for each quantity, then reconcile quantities, assembly IDs and totals across the takeoff and estimate before packaging. This would give a reviewer a specific discrepancy to inspect and give the model a bounded repair target.

## Public dev results

The November 20–21 local run recorded a mean reward of **0.052074 over 29 dev tasks**, with three usable exports. Scores below are from the export manifest.

| Dev task | Reward |
| --- | ---: |
| data-center-site-model | 1.000000 |
| cooling-water-flush-plan | 0.266667 |
| data-hall-device-takeoff | 0.243478 |

The local kit found nine empty and seventeen missing task exports. The attempt log also recorded provider permission errors, task infrastructure build failures, and grading failures. These contributed to the low coverage.

The local results name Claude Opus 5.5 as the judge for rubric runs. The official evaluator will regrade the exported artifacts using its own setup.

![Outcomes across the 29 public dev tasks](ple-original-run-figures/dev-failure-breakdown.png)

*Figure 2. Usable exports, empty exports and missing exports account for all 29 tasks. The run averaged rewards over the full dev set.*

## Cross-model comparison

The official Opus starter provides a reference at **0.491242 over 29 tasks**, with 28 usable exports. Harness design, dev-set revision and task completion all differ between the runs. A controlled comparison would pin the dev-set revision, tool interface and grader configuration, then compare matched tasks across models and report usable-export rates alongside reward. [PLE starter and evaluation kit](https://github.com/google-research/ple)

## Efficiency and scaling

The local ledger priced six trials at **$178.78 in total**. The site-model point is from the separately logged fresh smoke trial. The chart uses ledger estimates, and there is no reconciled billed total or estimate for the other 23 tasks. Higher spend did not correspond to higher task reward in these six observations. Because the points come from different tasks, they do not identify the accuracy plateau or the marginal value of more tokens. Permission, build, and judge failures explain more of the observed coverage gap than any measured reasoning-budget limit.

![Reward versus ledger cost for six priced trials](ple-original-run-figures/score-vs-cost.png)

*Figure 3. The priced trials describe observed spending across different tasks. Measuring the return on additional tokens would require repeating the same task with a different budget.*

The next experiment would use a small fixed set of public dev tasks. For each task, record whether the provider call succeeds, the harness exports a usable deliverable, and the grader returns a reward. Repeat successful tasks with the same inputs and a second budget only after the first pass establishes a usable baseline. This separates startup and export failures from changes in engineering quality.

## Provenance

The entry commit reconstructs the top-level run harness from the manifest's Git blob IDs and modes. The committed artifact subtree matches the preserved export byte for byte. The cooling-water export records a separate tree hash. Its original export metadata identifies one difference from the reconstructed tree, in `tests/test_pdf_inspection.py`. The runtime files match across both trees. The kit reported the earlier-tree warning and counted the export as usable.

On the exact reconstruction listed above, all 31 harness unit tests passed. In the live local smoke, the harness wrote the expected file and returned `done` in 459 seconds. The local proxy routed Antigravity's two auxiliary model names to the same Gemini 4 Argon endpoint and translated their legacy thinking settings. Hosted evaluator compatibility remains unverified. Artifact validation accepted the pack with the earlier-tree warning and found no edited or refused exports. The scores in this writeup are historical public dev results. PLE reports hidden-test rankings separately. [PLE artifact rules](https://github.com/google-research/ple/blob/main/docs/artifacts.md) · [PLE benchmark leaderboard](https://ple-bench.com/leaderboard)
