<p align="left">
  <img src="docs/logo.svg" alt="Bloodwork logo" width="52" height="52" />
</p>

# Bloodwork

Bloodwork is a read-only coding-agent skill inspired by [`anomalyco/blood`](https://github.com/anomalyco/blood). It audits orchestration code, configuration loaders, state transitions, caches, and checkpoint writes in your repo's native language, without compiling Blood.

## Install the skill

Install the skill with the skills CLI:

```bash
npx skills add nayeemrahman13/bloodwork
```

Or clone this repo and link `skills/bloodwork` into your agent's skills directory:

```bash
git clone https://github.com/nayeemrahman13/bloodwork.git
ln -s "$PWD/bloodwork/skills/bloodwork" ~/.claude/skills/bloodwork
ln -s "$PWD/bloodwork/skills/bloodwork" ~/.gemini/config/skills/bloodwork
```

Invoke `/bloodwork` before a paid compute run, a data migration, or a change to stateful orchestration code.

## Check four markers without porting your repo

The default read-only audit in [`skills/bloodwork/SKILL.md`](skills/bloodwork/SKILL.md) borrows four constraint markers from Blood and checks each one across your control-plane files:

- **Effects (`needs`).** Ambient filesystem reads, clocks, random number calls, environment lookups, subprocesses, and global monkey patches mixed into pure validation or orchestration code.
- **Ownership (`mut`).** In-place mutations of shared configs, batches, globals, and mode flags that stay dirty after an exception.
- **Invariants (`where`).** Contracts enforced only by convention across modules, including divergent hash formats, mismatched limits, and missing finite-number checks.
- **Failure and cleanup (`fails` and `errdefer`).** Direct writes to final checkpoint or manifest paths, partial artifacts after a mid-run crash, missing failure logs, and leaked resources.

If you want to compile a throwaway port with the `blood` toolchain on a tricky state machine, follow [`skills/bloodwork/BLOOD-PORT.md`](skills/bloodwork/BLOOD-PORT.md).

## What the benchmarks measured

We ran **two single-round stateless benchmarks** on `kimi-k3-1-pro-fast` (high effort for audits, low effort for blind grading with reviewer identity and severity stripped). Neither benchmark ran a live multi-turn loop that edits code, runs tools, and re-reviews.

![Bloodwork benchmark summary](docs/x-card.png)

Across **16 independent open-source cases (26 real bugs, zero local files)** pooled from Martian PRs, `distdebug-bench`, `accelerate`, `pytorch-lightning`, `dagster`, `celery`, `temporalio/sdk-go`, and `temporalio/sdk-typescript`:

- Generic bug-hunting prompt: 13 of 26 real bugs (50.0%).
- `bloodwork` v1 standalone: 16 of 26 real bugs (61.5%), with 3 wins, 13 ties, 0 losses, and about 8% fewer reasoning tokens in both suites.
- Paired post-fix snapshots (`accelerate` #4680 and `temporalio/sdk-typescript` #2787 at merge commit): 0 already-fixed false positives for both reviewers.
- Clean UI and copy pull requests (`grafana` #141230 and `sentry` #136049): 0 findings on Grafana in both runs, 0 findings on Sentry in Suite 1, and 1 false positive each on Sentry in Suite 2.

On a separate **home-field check** (our own six-file Python ML training pipeline, six bugs), the generic prompt caught 1 of 6 while `bloodwork` v1 caught 6 of 6 (5 of 6 in an earlier grading pass). We report that case separately because the four markers fit that loosely typed Python control plane closely.

In Suite 1's three-axis comparison, adding `bloodwork` v1 to Standards plus Spec moved recall from 8 to 18 of 24 overall (7 to 12 of 18 on external cases alone, versus 11 of 18 with the generic third reviewer). A longer experimental v2 prompt dropped overall recall from 18 to 12 of 24, even though its liveness rule caught an `etcd` hang and a `Ray` hang, so this repo keeps v1.

Read both full case tables, example catches, and statistical limits in [`docs/benchmark.md`](docs/benchmark.md).

## When to run bloodwork and when to skip it

Run `bloodwork` when a bug will waste compute money, corrupt persisted state, or cross loosely typed module boundaries. Good targets include training pipelines, ETL jobs, CLI orchestrators, background workers, billing scripts, and migration runners.

Skip `bloodwork` on pure UI layout, styling, docs, and copy edits. Use a diff-review skill for style smells and spec checks, and use property tests or a model checker when you need a proof for consensus code or lock-free queues. In strongly typed languages such as Rust, strict Go, and Haskell, the compiler handles many local mutation and nullability bugs, so `bloodwork` pays off mainly on non-atomic persistence, cross-service schema drift, cache symmetry, and async cancellation hangs.

## License

This repository uses the [MIT License](LICENSE).
