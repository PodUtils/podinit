# Handoff

This page gives a fresh session everything it needs to start work on
`podinit` immediately.

## Current state (2026-12-01)

* Repository state: skeleton only (documentation, agent hooks, watchers,
  `issue-sync.yml`, and `TODO/` record). No Cargo workspace or binary exists
  on 2026-12-01 (T-001).
* Pinned `PodUtils/podcrates` release for watchers and `issue-sync.yml`:
  `v0.86.0` (commit `22d1a7557c982b8eb5bef5b8c0e030f5ac54f6ef`).
* Open GitHub issues: 7 (`#1` through `#7`).

## Open GitHub issues

| Issue | Kind | Subject | Entries |
| --- | --- | --- | --- |
| #1 | report | tailsplit 9: prove idempotence with operator-file manifest and dry-run plan equality | T-002 |
| #2 | report | airhand 9: ordered continue-on-error uninstall with verified ownership matchers | T-003 |
| #3 | tracker | cfb asks: tracker for `A-X-03` owned by `podinit` | T-006 |
| #4 | report | Universal Compute Provisioner core (7-stage T1..T6 x L1..L3, 3-account, podssh, nftables, rollback, verify) | T-004, T-005 |
| #5 | report | Measured host defaults, XFS/Btrfs storage/swap, reboot guard, Tier-0 installer, offline bundle, bench | T-007, T-008 |
| #6 | report | `podinit box`, `agent-box:debian13` OCI image, dual-wire gateway, finalize, cold teleport, skill/mcp | T-009, T-010 |
| #7 | report | `podinit adopt` and `podinit replace` using `PodUtils/podos#1` and `podvm` host rung | T-011 |

## First steps for the next session

1. Run `sh scripts/session-start.sh` (or `--no-watchers` plus the two
   `--run-watcher` daemon tasks on Gemini / Antigravity Cloud) and source
   `. ./scripts/cloud-env.sh`.
2. Read `TODO/PROGRESS.md` and start with `T-001` (Cargo workspace, edition
   2024, static musl target, `podinit-todo` member crate, CI gate,
   `publish.yml`, `pod-manual`, `pod-lab`, POSIX installer).
3. Complete `T-002` and `T-003` design contracts so every stage of `T-004`
   onward conforms to the manifest-equality and ownership-matcher rules.

## Relevant upstream crates and sibling references

* `PodUtils/podcrates` (`v0.86.0`+): `pod-core`, `pod-beneath`,
  `pod-hostprobe`, `pod-broker`, `pod-manual`, `pod-lab`, `pod-release`,
  `pod-todo`; open upstream asks `PodUtils/podcrates#275` (`pod-sysinfo` and
  4-class converge), `#276` (dual-wire inference translator), and `#277`
  (Tier-0 installer enhancements).
* `PodUtils/podssh#370`, `#371`: privsep `podssh` and Sigstore verification.
* `PodUtils/podvm#712`, `#713`, `#714`, `#715`: persistent disk, channels,
  `isolation_grade`, and `--podvm-tier host`.
* `PodUtils/podos#1`: kernel and userland images for `adopt` and `replace`.

## Open blockers and questions

No owner questions are open. Upstream crate additions (`pod-sysinfo`,
dual-wire translator, installer core updates) are tracked in
`PodUtils/podcrates`; open COORD issues `(to podcrates)` as implementation
reaches each dependency.
