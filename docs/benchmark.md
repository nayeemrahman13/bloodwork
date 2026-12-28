# How we evaluated bloodwork

This document describes the 12-case benchmark behind [`skills/bloodwork/SKILL.md`](../skills/bloodwork/SKILL.md), the results for each configuration, and the limits of what the numbers show.

## Scope and what we did not test

Each run sent **one stateless request per review axis** to `kimi-k3-1-pro-fast` and combined the findings of the axes in each arm. We did not run a live multi-turn agent loop that reads files interactively, edits code, runs tests, and re-reviews the patch. Treat these numbers as a controlled test of the prompt instructions as a parallel third reviewer, not as an end-to-end measurement of an autonomous fix loop.

## Dataset

The benchmark contains 12 cases across Python, TypeScript, Go, and C++. Nine buggy cases hold 29 ground-truth items: 24 real defects and 5 Low-severity style or documentation comments. Three cases act as negative controls.

| Case | Source | Language | Input | Ground truth |
| --- | --- | --- | --- | --- |
| `local-buggy-6ec48bb` | Six-file Python ML training control plane (before hardening) | Python | Source files | 6 real defects |
| `local-clean-6971c16` | Same six-file Python pipeline (after hardening) | Python | Source files | Negative control (0 listed) |
| `martian-sentry-93824` | `getsentry/sentry` PR #93824 (Martian benchmark) | Python | PR diff | 5 real defects |
| `martian-sentry-77754` | `getsentry/sentry` PR #77754 (Martian benchmark) | Python | PR diff | 2 real defects, 2 Low style |
| `martian-cal-10600` | `calcom/cal.com` PR #10600 (Martian benchmark) | TypeScript | PR diff | 3 real defects, 2 Low style or doc |
| `martian-cal-7232` | `calcom/cal.com` PR #7232 (Martian benchmark) | TypeScript | PR diff | 3 real defects |
| `martian-grafana-103633` | `grafana/grafana` PR #103633 (Martian benchmark) | Go | PR diff | 2 real defects, 1 Low doc |
| `distdebug-etcd-17507` | `etcd-io/etcd` #17507 (`distdebug-bench`) | Go | Source files | 1 real defect (issue withheld) |
| `distdebug-etcd-14764` | `etcd-io/etcd` #14764 (`distdebug-bench`) | Go | Source files | 1 real defect (issue withheld) |
| `distdebug-ray-46315` | `ray-project/ray` #46315 (`distdebug-bench`) | C++ | Source files | 1 real defect (issue withheld) |
| `clean-grafana-141230` | `grafana/grafana` PR #141230 (merged UI guard fix) | TypeScript | PR diff | Clean PR negative control |
| `clean-sentry-136049` | `getsentry/sentry` PR #136049 (merged UI copy fix) | TypeScript | PR diff | Clean PR negative control |

The Spec axis received the real pull request title and body for all seven GitHub PRs and the commit message for the two local snapshots. Because the `distdebug-bench` issue text stayed withheld, the Spec axis skipped those three cases.

## Arms compared

All six underlying axes returned the same JSON finding schema. Before blind grading, the harness stripped the axis name and severity field from every finding.

- **Arm A (Standards plus Spec).** A two-axis review using Fowler's 12 code smells for Standards and the PR description or commit message for Spec.
- **Arm B (Arm A plus generic bug hunter).** A compute-matched third reviewer told to act as a senior engineer and find real bugs, broken contracts, hidden mutations, missing invariants, and crash gaps.
- **Arm C (Arm A plus `bloodwork` v1).** The lean four-marker skill shipped in [`skills/bloodwork/SKILL.md`](../skills/bloodwork/SKILL.md).
- **Arm D (Arm A plus `bloodwork` v2 high).** A longer experimental draft that added a pre-scan checklist, sibling-sweep rule, symmetry checks, schema-default checks, a liveness rule, and loop-mode pruning.
- **Arm D-fast (Arm A plus `bloodwork` v2 low).** The same v2 draft run at `reasoning_effort: "low"`.

Every axis ran at `reasoning_effort: "high"` except Arm D-fast and the blind grader, which ran at `reasoning_effort: "low"`.

## Results

The table below combines findings across the active axes in each arm. Critical-path time is the slowest parallel API call per case, averaged across cases.

| Arm | Real defects (of 24) | All GT (of 29) | Unique Axis-3 real bugs | Clean PRs silent | Hardened snapshot FP | PR critical path | All critical path | Avg total tokens | Axis-3 reasoning tokens |
| --- | ---: | ---: | ---: | --- | --- | ---: | ---: | ---: | ---: |
| Arm A: Standards + Spec | 8 (33.3%) | 9 (31.0%) | 0 | No third axis | No third axis | 155.0s | 179.8s | 31,810 | 0 |
| Arm B: + generic hunter | 12 (50.0%) | 13 (44.8%) | 4 | 1 of 2 (1 FP) | 0 FP | 220.7s | 276.9s | 57,802 | 12,837 |
| Arm C: + `bloodwork` v1 | **18 (75.0%)** | **20 (69.0%)** | **10** | **2 of 2 (0)** | 1 FP | 266.7s | 298.6s | 58,101 | 11,879 |
| Arm D: + `bloodwork` v2 high | 12 (50.0%) | 13 (44.8%) | 4 | 2 of 2 (0) | 0 FP | 166.2s | 212.7s | 57,583 | 11,178 |
| Arm D-fast: + `bloodwork` v2 low | 10 (41.7%) | 11 (37.9%) | 2 | 2 of 2 (0) | 0 FP | 162.6s | 214.3s | 49,130 | 2,928 |

Standalone real-defect recall for each axis alone (out of 24):

- Standards: 3 (4 of 29 total, 26 findings on buggy cases, 168.2s average, 3,784 reasoning tokens)
- Spec: 8 (8 of 29 total, 18 findings on buggy cases, 153.4s average, 5,767 reasoning tokens)
- Generic bug hunter: 11 (11 of 29 total, 39 findings on buggy cases, 240.0s average, 12,837 reasoning tokens)
- `bloodwork` v1: 18 (19 of 29 total, 51 findings on buggy cases, 270.2s average, 11,879 reasoning tokens)
- `bloodwork` v2 high: 12 (12 of 29 total, 35 findings on buggy cases, 198.3s average, 11,178 reasoning tokens)
- `bloodwork` v2 low: 10 (10 of 29 total, 29 findings on buggy cases, 197.7s average, 2,928 reasoning tokens)

On the clean UI pull request `clean-grafana-141230`, the generic reviewer emitted 1 false positive while `bloodwork` v1, v2 high, and v2 low emitted 0 findings on both clean pull requests. On `clean-sentry-136049`, the Spec axis alone emitted 1 finding.

At nearly the same average token budget as the generic third reviewer (58,101 vs 57,802 tokens, or +0.5%), `bloodwork` v1 found 50% more real defects (18 vs 12 of 24). Arm D-fast cut Axis-3 reasoning tokens by 75% compared to v1 (2,928 vs 11,879) and added only 7.6s to the PR critical path, at the cost of lower recall (10 of 24).

## Real defects caught uniquely by bloodwork v1

These defects were missed by Standards, Spec, and the generic bug hunter, and caught by `bloodwork` v1:

- **Premature checkpoint commit (`cloud_poly.py`).** Calling `cache.commit()` before verifying checkpoint reload parity and adapter disable behavior leaves a bad checkpoint committed on failure.
- **Non-atomic checkpoint writes (`poly_model.py`).** Writing directly to the final checkpoint path risks corrupt artifacts if the process dies mid-save.
- **Incompatible option-count cap (`factory/metrics.py`).** Hard-coding a 2 to 8 option limit crashes valid larger questions with `ValueError`.
- **Unchecked batch rewrite (`training_data.py`).** Overwriting every row's question in `permute()` with the first row's question without verifying group uniformity or non-emptiness.
- **Task-queue serialization failure (`getsentry/sentry` PR #77754).** Returning a `datetime` object from `AssignmentSource.to_dict()` can break JSON task serialization.

On `getsentry/sentry` PR #93824, `bloodwork` v1 also caught a `SpawnProcess` `TypeError` during worker health recovery and the monkeypatched `time.sleep` no-op in `test_consumer.py` (the generic reviewer caught the test sleep bug too, while Standards and Spec missed it).

## Why we kept v1 instead of shipping v2

The experimental v2 draft added five instructions and loop-mode pruning. Total findings on the nine buggy cases dropped from 51 in v1 to 35 in v2 high, and recall fell from 18 to 12 of 24 real defects. On `local-buggy-6ec48bb` alone, v2 high dropped from 6 of 6 to 2 of 6, missing the hard-coded option cap, the `permute()` overwrite, the unguarded mode mutation, and the premature `cache.commit()`.

At the same time, v2's new liveness rule worked on the exact failure class it targeted:

- `bloodwork` v2 high uniquely caught `distdebug-etcd-17507` (deferred progress in `watch.go` with no retry when no watch event arrives).
- `bloodwork` v2 low uniquely caught `distdebug-ray-46315` (cancelling a task waiting on unresolved dependencies in `normal_task_submitter.cc` without failing its pending result objects).

Both hangs were missed by Standards, Spec, the generic reviewer, and v1. We still kept v1 as the published skill because trading 6 broad control-plane catches for 1 or 2 liveness catches was a bad default. Keeping the core prompt short beat piling on rules.

## Methodological limits

Read these numbers with five caveats in mind:

- **Single model for auditing and grading.** `kimi-k3-1-pro-fast` produced both the reviews and the blind grades (with axis and severity removed). Another model family could score differently or disagree with some verdicts.
- **One-item grader variance.** In an earlier grading pass, `bloodwork` v1 scored 5 of 6 on `local-buggy-6ec48bb`. In this pass, the blind grader credited v1's `verify_native` training-mode finding to the state-mutation ground-truth item, giving 6 of 6 (18 of 24 overall). Even excluding that item, Arm C scores 17 of 24, still +9 over Arm A and +5 over Arm B.
- **One already-fixed false positive.** On the hardened snapshot `local-clean-6971c16`, `bloodwork` v1 emitted 1 already-fixed false positive (claiming `training_data.labels` still enforced the fixed 8-option cap) alongside 6 real remaining defects. Both v2 variants emitted 0 already-fixed false positives.
- **Small sample size.** Twelve cases (24 real defects and 2 clean UI PRs) can reveal large prompt effects, not small differences between configurations.
- **Stateless single round.** We sent raw diffs or full source files in one call without tool access, repository search, or iterative fix-and-re-review turns.
