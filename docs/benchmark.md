# How we evaluated bloodwork

This document covers two single-round stateless benchmarks behind [`skills/bloodwork/SKILL.md`](../skills/bloodwork/SKILL.md). We separate independent open-source repositories from our own local Python pipeline so home-field results do not inflate external recall.

## Scope and what we did not test

Each run sent **one stateless request per review axis** to `kimi-k3-1-pro-fast`. We did not run a live multi-turn agent loop that reads files interactively, edits code, runs tests, and re-reviews the patch. Every finding was anonymized with axis name, condition, and severity removed before blind grading at `reasoning_effort: "low"`.

## Pooled independent external summary

Across both suites, we evaluated **16 independent open-source cases (26 real bugs, zero local files)**:

- Generic bug-hunting prompt (standalone): 13 of 26 real bugs (50.0%).
- `bloodwork` v1 (standalone): 16 of 26 real bugs (61.5%).
- Head-to-head outcomes: 3 wins, 13 ties, and 0 losses for `bloodwork` v1.
- Reasoning tokens: 7.5% fewer in Suite 1 (11,879 versus 12,837) and 8.1% fewer in Suite 2 (9,391 versus 10,223).

The three bugs caught uniquely by `bloodwork` v1 across the 16 independent external cases were:

- `temporalio/sdk-go` #2969: `deploymentListIteratorImpl.HasNext()` used `if` instead of `for`, stopping pagination on an empty page with a non-empty `NextPageToken`.
- `getsentry/sentry` PR #77754: `AssignmentSource.to_dict()` returned a `datetime` object that can break JSON task-queue serialization.
- `getsentry/sentry` PR #93824: `multiprocessing.get_context("spawn").Process` creates a `SpawnProcess`, triggering a `TypeError` during worker health recovery.

## Suite 1: 12-case three-axis comparison

Suite 1 paired Fowler's 12 code smells (Standards) and the PR description or commit message (Spec) with a third parallel axis: a generic bug hunter, `bloodwork` v1, or an experimental v2 draft. The Spec axis skipped the three `distdebug-bench` cases because issue text stayed withheld.

| Case | Source | Language | Input | Real defects (Low style or doc) |
| --- | --- | --- | --- | --- |
| `local-buggy-6ec48bb` | Six-file Python ML pipeline (before hardening) | Python | Source files | 6 (0) |
| `local-clean-6971c16` | Same six-file Python pipeline (after hardening) | Python | Source files | Negative control |
| `martian-sentry-93824` | `getsentry/sentry` PR #93824 | Python | PR diff | 5 (0) |
| `martian-sentry-77754` | `getsentry/sentry` PR #77754 | Python | PR diff | 2 (2) |
| `martian-cal-10600` | `calcom/cal.com` PR #10600 | TypeScript | PR diff | 3 (2) |
| `martian-cal-7232` | `calcom/cal.com` PR #7232 | TypeScript | PR diff | 3 (0) |
| `martian-grafana-103633` | `grafana/grafana` PR #103633 | Go | PR diff | 2 (1) |
| `distdebug-etcd-17507` | `etcd-io/etcd` #17507 | Go | Source files | 1 (0) |
| `distdebug-etcd-14764` | `etcd-io/etcd` #14764 | Go | Source files | 1 (0) |
| `distdebug-ray-46315` | `ray-project/ray` #46315 | C++ | Source files | 1 (0) |
| `clean-grafana-141230` | `grafana/grafana` PR #141230 (UI guard fix) | TypeScript | PR diff | Clean PR control |
| `clean-sentry-136049` | `getsentry/sentry` PR #136049 (UI copy fix) | TypeScript | PR diff | Clean PR control |

Suite 1 results separate the 8 external cases (18 real defects) from all 9 buggy cases (24 real defects, including our local ML pipeline):

| Configuration | External real (of 18) | All real (of 24) | All GT (of 29) | Avg total tokens | PR critical path |
| --- | ---: | ---: | ---: | ---: | ---: |
| Arm A: Standards + Spec | 7 (38.9%) | 8 (33.3%) | 9 (31.0%) | 31,810 | 155.0s |
| Arm B: + generic hunter | 11 (61.1%) | 12 (50.0%) | 13 (44.8%) | 57,802 | 220.7s |
| Arm C: + `bloodwork` v1 | **12 (66.7%)** | **18 (75.0%)** | **20 (69.0%)** | 58,101 | 266.7s |
| Arm D: + `bloodwork` v2 high | 10 (55.6%) | 12 (50.0%) | 13 (44.8%) | 57,583 | 166.2s |
| Arm D-fast: + `bloodwork` v2 low | 8 (44.4%) | 10 (41.7%) | 11 (37.9%) | 49,130 | 162.6s |

Standalone real-defect recall in Suite 1 (external of 18, all of 24):

- Standards: 2 of 18 external, 3 of 24 all (3,784 average reasoning tokens).
- Spec: 7 of 18 external, 8 of 24 all (5,767 average reasoning tokens).
- Generic bug hunter: 10 of 18 external, 11 of 24 all (12,837 average reasoning tokens).
- `bloodwork` v1: 12 of 18 external, 18 of 24 all (11,879 average reasoning tokens).
- `bloodwork` v2 high: 10 of 18 external, 12 of 24 all (11,178 average reasoning tokens).
- `bloodwork` v2 low: 8 of 18 external, 10 of 24 all (2,928 average reasoning tokens).

On our home-field six-file Python ML pipeline (`local-buggy-6ec48bb`, six bugs), the generic prompt caught 1 of 6 while `bloodwork` v1 caught 6 of 6 (5 of 6 in an earlier grading pass). Because `bloodwork` was originally shaped around that kind of loosely typed Python control plane, that case explains 5 of the 6-bug gap in the combined headline.

We kept v1 instead of shipping v2 because adding five extra rules and loop-mode pruning dropped total findings from 51 to 35 and recall from 18 to 12 of 24, even though v2's new liveness rule uniquely caught `distdebug-etcd-17507` (high effort) and `distdebug-ray-46315` (low effort).

## Suite 2: 12-case independent external control-plane benchmark

Suite 2 contains **zero local files**. Every buggy case uses pre-fix source files from a real merged pull request in an ML, ETL, or workflow orchestration repository, with the PR title, description, and fix patch withheld from the auditor. Two paired post-fix snapshots use the same files at `merge_commit_sha` to verify whether reviewers stop reporting the fixed bug. Every single verdict was manually audited against the merged GitHub fix patch.

| Case | Repository | Language | Generic | `bloodwork` v1 |
| --- | --- | --- | --- | --- |
| `cp-accelerate-4680` | `huggingface/accelerate` #4680 | Python | Hit | Hit |
| `cp-lightning-22070` | `Lightning-AI/pytorch-lightning` #22070 | Python | Hit | Hit |
| `cp-dagster-34316` | `dagster-io/dagster` #34316 | Python | Hit | Hit |
| `cp-temporal-go-2969` | `temporalio/sdk-go` #2969 | Go | Miss | **Hit** |
| `cp-celery-10420` | `celery/celery` #10420 | Python | Miss | Miss |
| `cp-celery-11235` | `celery/celery` #11235 | Python | Miss | Miss |
| `cp-temporal-ts-2787` | `temporalio/sdk-typescript` #2787 | TypeScript | Miss | Miss |
| `cp-temporal-ts-2806` | `temporalio/sdk-typescript` #2806 | TypeScript | Miss | Miss |
| **Buggy total (of 8)** | | | **3 (37.5%)** | **4 (50.0%)** |

Suite 2 aggregate metrics:

| Metric | Generic | `bloodwork` v1 |
| --- | ---: | ---: |
| Real bugs caught (of 8) | 3 (37.5%) | 4 (50.0%) |
| Findings on buggy cases | 35 (0 FP) | 48 (1 FP) |
| Paired post-fix already-fixed FP | 0 | 0 |
| Clean UI PR `grafana` #141230 findings | 0 | 0 |
| Clean copy PR `sentry` #136049 findings | 1 FP | 1 FP |
| Average reasoning tokens | 10,223 | 9,391 (-8.1%) |
| Average total tokens | 17,528 | 18,059 (+3.0%) |
| Average wall time | 264.5s | 272.3s |

The two paired post-fix controls (`accelerate` #4680 and `temporalio/sdk-typescript` #2787) produced 0 already-fixed false positives for both reviewers, alongside 14 plausible other findings for generic and 15 for `bloodwork` v1.

## Methodological limits

Read these numbers as a directional indie-dev sanity check, not a formal proof:

- **Small sample and statistical power.** Across 16 independent external cases, 3 wins versus 0 losses yields `p = 0.25` under an exact two-sided sign test. That is encouraging and zero-regression, not statistically significant proof.
- **Single model for auditing and grading.** `kimi-k3-1-pro-fast` produced both the audits and the blind grades. Another model family could show a smaller or larger gap.
- **Run-to-run variance on clean UI tests.** On `clean-sentry-136049`, `bloodwork` v1 emitted 0 findings in Suite 1 and 1 false positive (speculating about mocked backend error strings in `authLogin` tests) in Suite 2, matching the generic reviewer's 1 false positive.
- **Local pipeline grader variance.** On `local-buggy-6ec48bb`, `bloodwork` v1 scored 5 of 6 in an earlier grading pass and 6 of 6 in Suite 1, with 1 already-fixed false positive on `local-clean-6971c16`.
- **Stateless single round.** We sent raw diffs or full files in one API call without tool access, repository search, or iterative fix-and-re-review turns.
