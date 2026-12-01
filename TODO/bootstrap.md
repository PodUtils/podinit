Bootstrap of the Cargo workspace, CI gates, and core safety design contracts for `podinit`.

# T-001: Bootstrap Cargo workspace, static musl build, pod-todo member, CI gate, publish.yml, pod-manual, pod-lab, and POSIX installer

**Source:** skeleton bootstrap (owner rulings 2026-11-05 to 2026-12-01)
**Category:** chore
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

`PodUtils/podinit` holds only the skeleton documentation, agent hooks, and
work record. Before implementing provisioner stages, it needs a Rust edition
2024 Cargo workspace (`podinit` binary, `podinit-core` library, and
`podinit-todo` wrapping `pod-todo` from `PodUtils/podcrates` at a pinned git
tag), static musl compilation for `x86_64` and `aarch64` (no `PT_INTERP`, no
`DT_NEEDED`), `rust-toolchain.toml`, `rustfmt.toml`, `deny.toml`, a CI gate
workflow (fmt, clippy, test, record check, 500-line size check, commit-msg
check, static probe, cargo-deny), `publish.yml` with `crates-io = false`,
`pod-manual` CLI wiring, `pod-lab` host profiles, and a POSIX `sh` installer
using the `PodUtils/podcrates` installer core.

## Premise

Read `AGENTS.md` and `docs/decisions.md` on 2026-12-01. No Cargo manifest or
CI gate workflow exists on 2026-12-01.

## Approach

Create the virtual workspace pinned to `PodUtils/podcrates` tag `v0.86.0` (or
newest tag). Add `.cargo/config.toml` with `+crt-static` and `cargo todo`
alias. Add static probe, file-size, and commit-msg checks into CI workflows
with commit-SHA-pinned actions and `timeout-minutes`. Wire `pod-manual` for
help/man/llms-txt and create `publish.yml` with `crates-io = false`.

## Prove

```sh
cargo fmt --all --check
cargo clippy --workspace --all-targets --all-features -- -D warnings
cargo test --workspace --all-features
cargo todo check
sh scripts/check-static.sh target/x86_64-unknown-linux-musl/release/podinit
```

# T-002: Design contract for manifest-proven idempotence and dry-run plan equality (GitHub #1)

**Source:** GitHub #1
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub #1 requires fixing how `podinit`'s two core promises ("idempotent" and
"`--dry-run` prints the plan") are verified before code hardens its plan
format. The lifecycle proof must run only on a disposable root machine
(refusing hosts that already carry `podinit` state or lack disposable
markers), plant operator-owned files that must never change, run
`[apply, apply, remove, purge, apply]`, hash the whole managed surface
`(path, mode, owner, sha256)` and symlinks `(path, target)` before and after
each step, verify `diff(before, after) == dry_run_plan`, verify the second
`apply` produces an empty plan and empty diff, verify no unexpected public
listener or stray process exists, and verify unit tests use mock-only `PATH`
allowlists. Because the donor (`tailsplit`) is GPL-3.0-or-later, write all
design and harness code from the specification alone under `0BSD`.

## Premise

Read GitHub #1 on 2026-12-01. No design document or lifecycle test harness
exists on 2026-12-01.

## Approach

Write the idempotence and lifecycle proof specification in `docs/` defining
the canonical manifest format, disposable-host guard (`CI` marker + euid 0 +
image marker file), managed-surface diff schema, and negative plant tests
(mutated operator file, omitted plan item, unlisted fake `systemctl` verb).
Build the reusable manifest-comparison and mock-`PATH` test harness in the
workspace tests once T-001 lands.

## Prove

```sh
cargo test --workspace manifest_idempotence
cargo todo check
```

# T-003: Design contract for ordered continue-on-error remove and purge with verified ownership matchers (GitHub #2)

**Source:** GitHub #2
**Category:** docs
**Milestone:** M0
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub #2 requires `podinit` removal (`remove` preserving operator-owned
files and `purge` deleting all `podinit`-owned artifacts) to execute steps in
a fixed, dependency-justified order (stop/disable units, deregister control
plane while node identity still exists, delete data/config directories,
delete unit files, delete node identity last), continue past any failed step
while collecting every failed step name, exit non-zero listing remaining
steps on stderr, succeed cleanly on a second run after partial removal,
refuse to delete any path unless pure `is_ours` matchers prove ownership
(tested with negative prefix-collision cases), keep one shared inventory read
by both bootstrap and removal, and support zero-mutation `--dry-run`.

## Premise

Read GitHub #2 on 2026-12-01. No inventory schema or ownership matcher code
exists on 2026-12-01.

## Approach

Document the single data-driven artifact inventory shared by `apply`,
`remove`, and `purge`, the exact step order with justification for each step,
and the pure `is_ours` matcher rules. Implement table-driven unit tests
covering accepted names, rejected prefix-colliding names, forced mid-step
failure with continuation and non-zero exit, second-run completion, and
zero-mutation `--dry-run`.

## Prove

```sh
cargo test --workspace uninstall_matchers
cargo todo check
```
