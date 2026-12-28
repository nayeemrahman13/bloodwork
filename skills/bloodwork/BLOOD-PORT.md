# Compile a throwaway Blood port

Use this path only when the user asks to compile a port in `anomalyco/blood`, or when a state machine has subtle retry, rollback, or lifecycle transitions that justify mechanical checking.

## Check the local toolchain first

Run `which blood` before creating any files. If `blood` is not installed, stop and tell the user. Offer either to install `anomalyco/blood` or to run the read-only lens audit in [`SKILL.md`](SKILL.md).

Locate Blood's current skill file inside `anomalyco/blood/skills/` before writing Blood code so your port uses current syntax for `needs`, `provide`, `fails`, `mut`, `move`, `where`, `defer`, and `errdefer`.

## Port only the control plane

Create a temporary directory at `scratch/blood_audit/` and port only four pieces of the target repo.

- Configuration parsing and invariant checks (`where` clauses).
- Training, pipeline, or worker state transitions (`fails`, `defer`, and `errdefer`).
- Effect boundaries for disk, network, clock, and RNG (`needs` and `provide`).
- Batching, grouping, hashing, and metric aggregation (`mut` and `move`).

Stub heavy compute, model weights, databases, and external APIs behind small opaque interfaces, such as `step(batch) -> StepOutput`.

## Extract findings from compiler errors

Run `blood check` and `blood test`. Record each compiler or type rejection that exposes a real flaw in the source repo. Ignore errors caused only by Blood syntax or pre-alpha toolchain gaps.

Fold the genuine findings into the Step 3 report in [`SKILL.md`](SKILL.md) under the same four markers, with exact source `file:line` references, and pause for user sign-off.

## Clean up after refactoring

Once you finish the idiomatic refactor in the target repo and the test suite passes, delete `scratch/blood_audit/` completely. Confirm with `git status` that no Blood files remain in the repo.
