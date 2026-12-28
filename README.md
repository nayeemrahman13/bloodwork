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

## What the benchmark measured

We ran a **single-round stateless benchmark** across 12 cases: five public pull requests from Martian's code-review benchmark, three distributed bug bundles from `distdebug-bench`, two clean merged UI and copy pull requests, and two snapshots of a six-file Python ML training control plane. This benchmark did not run a live multi-turn loop that edits code, runs tools, and re-reviews.

![Bloodwork benchmark results](docs/benchmark-chart.png)

All runs used `kimi-k3-1-pro-fast` for both auditing and blind grading, with reviewer identity and severity stripped before grading:

- Standards plus Spec alone caught 8 of 24 real defects (9 of 29 total items, including 5 Low-severity style and doc items).
- Adding a generic bug-hunting third reviewer caught 12 of 24 real defects, used 57.8k average tokens, and emitted 1 false positive on a clean UI pull request.
- Adding `bloodwork` v1 caught 18 of 24 real defects, used 58.1k average tokens, and emitted 0 findings on both clean UI and copy pull requests.

We also tested a longer v2 draft with extra rules and aggressive pruning. Recall dropped from 18 to 12 of 24 real defects, even though its new liveness rule uniquely caught an `etcd` hang and a `Ray` hang. Because the shorter prompt won on breadth, this repo ships v1.

Read the full dataset table, methodology, example catches, and limits in [`docs/benchmark.md`](docs/benchmark.md).

## When to run bloodwork and when to skip it

Run `bloodwork` when a bug will waste compute money, corrupt persisted state, or cross loosely typed module boundaries. Good targets include training pipelines, ETL jobs, CLI orchestrators, background workers, billing scripts, and migration runners.

Skip `bloodwork` on pure UI layout, styling, docs, and copy edits. Use a diff-review skill for style smells and spec checks, and use property tests or a model checker when you need a proof for consensus code or lock-free queues. In strongly typed languages such as Rust, strict Go, and Haskell, the compiler handles many local mutation and nullability bugs, so `bloodwork` pays off mainly on non-atomic persistence, cross-service schema drift, cache symmetry, and async cancellation hangs.

## License

This repository uses the [MIT License](LICENSE).
