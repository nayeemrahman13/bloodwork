---
name: bloodwork
description: Audit a repo's orchestration, config, state transitions, batching, or checkpoint writes for tangled side effects, hidden mutations, unchecked invariants, and crash gaps. Use for /bloodwork, before an expensive compute run or data migration, or when asked for a control-plane or Blood-lens audit.
---

# Run bloodwork on a control plane

Bloodwork inspects the code that coordinates work, validates configuration, tracks state, and writes artifacts. It skips domain math, query engines, and UI rendering.

## When to use bloodwork

Run bloodwork before a change that costs compute money, mutates persistent state, or crosses several modules with loose types. Good targets include training pipelines, ETL jobs, CLI orchestrators, background workers, billing scripts, and migration runners.

Skip bloodwork when another tool fits the job better.

- Use `code-review` for style smells and spec conformance on a recent diff.
- Use `improve-codebase-architecture` to find shallow modules and better seams.
- Use `create-formal-verification-skill` when concurrency races or protocol safety require a persistent model checker or proof.
- Skip pure UI code and thin CRUD endpoints whose schema layer already enforces every invariant.

## Choose the audit mode

Default to the read-only lens audit below. It inspects the repo in its native language and finishes fast with no extra toolchain.

If the user asks to compile a throwaway port in `anomalyco/blood`, or if a complex state machine needs mechanical checking and `blood` is installed, read [`BLOOD-PORT.md`](BLOOD-PORT.md) first.

## Map the control plane

Inspect the repo read-only before running any edit. List every file that handles configuration parsing, cross-module hashing or serialization, batching, state transitions, retries, or checkpoint and log writes.

Mark the boundary where pure coordination logic hands off to compute kernels, databases, or external APIs.

Done when you have listed every control-plane file and its external boundaries.

## Check the four markers

Inspect each control-plane file against four markers borrowed from Blood's type and effect rules. Name the exact `file:line` for every finding.

1. **Effects (`needs`).** Find ambient filesystem reads, random number generation, wall-clock calls, environment lookups, subprocesses, or global monkey patches mixed into pure validation or orchestration logic.
2. **Ownership (`mut`).** Find in-place mutations of shared configs, batches, module globals, or mode flags (such as `train` or `eval` toggles and feature switches) that a caller does not expect or that stay dirty if an exception fires.
3. **Invariants (`where`).** Find contracts enforced only by convention across modules. Look for divergent hash or serialization rules, duplicated untyped config checks, mismatched option or size limits, unverified group uniformity, and missing finite-number checks.
4. **Failure and cleanup (`fails` and `errdefer`).** Find direct writes to final checkpoint or manifest paths, partial artifacts left after a mid-run crash, missing failure logs, and remote or temporary resources leaked on error.

For every contract break or crash you claim, run a short read-only check or trace the exact call path that triggers it.

Done when you have checked every control-plane file against all four markers and backed each bug with a repro or trace.

## Present the report and pause

Group findings by severity so the user can decide what to fix.

- **Bugs.** Broken contracts or silent data and metric corruption.
- **Crash and state risks.** Partial writes, leaked resources, or dirty state left after an error.
- **Structural friction.** Tangled I/O and duplicated validation that block unit testing.

For each item, give the exact `file:line`, the failure mode, and the smallest idiomatic fix. Stop after the report and wait for the user to approve edits.

Done when you have presented the report and the user has approved which findings to fix.

## Refactor into idiomatic code

Apply only the approved fixes using standard idioms of the repo's language.

- Replace loose dicts with frozen validated config types, such as Python dataclasses, TypeScript schemas, or Go structs.
- Move shared hashes and serializers into one module that every caller imports.
- Write checkpoints and manifests to a sibling temporary file, flush the file, and swap it into place with an atomic rename.
- Guard mode flips, temporary files, and remote resources with `try` and `finally`, context managers, or `defer`.
- Pass RNG seeds or clocks explicitly where reproducibility matters.

Write the refactor so a maintainer can read it cold without knowing Blood. Keep standard language idioms and skip custom Result wrappers, dependency-injection containers, or foreign-language ceremonies.

Add a regression test for every fixed bug or invariant. Run the full existing test suite and delete any temporary `scratch/blood_audit/` folder.

Done when every approved finding has a passing regression test, the full test suite passes, and no scratch files remain.
