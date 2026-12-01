# Progress

`TODO/INDEX.md` holds 12 entries: 12 open, 0 partial, 0 blocked, 0 done.

This page holds the counts, the current state, the work order, and the
questions for the owner. `docs/HANDOFF.md` holds onboarding details. Write
the current state only; git keeps the history.

## State

* Skeleton initialized on 2026-12-01. No Cargo workspace or release exists on
  2026-12-01 (T-001).
* All 7 open GitHub issues (`#1` through `#7`) are mapped to T-002 through
  T-011.
* `PodUtils/podcrates` watcher and `issue-sync.yml` pins are at `v0.86.0`.

## Work order

Finish each entry, close it in place, update this page in the same commit,
then take the next entry.

1. T-001 (P1, M0): Bootstrap Cargo workspace, static musl build, `pod-todo`
   member, CI gate, `publish.yml`, `pod-manual`, `pod-lab`, and POSIX
   installer.
2. T-002 (P1, M0): Design contract for manifest-proven idempotence and
   dry-run plan equality (GitHub #1).
3. T-003 (P1, M0): Design contract for ordered continue-on-error remove and
   purge with verified ownership matchers (GitHub #2).
4. T-004 (P1, M1): Seven-stage `T1..T6 x L1..L3` provisioner core, 4-class
   converge plan, 3-account isolation, and privsep `podssh` dual-road setup
   (GitHub #4).
5. T-005 (P1, M1): Cycle-free isolated `nftables`/OpenRC filter,
   `confirm-access` rollback, tier-aware `verify --json`, and ordered
   `remove`/`purge` (GitHub #4).
6. T-006 (P1, M1): `cfb` ask `A-X-03` roles and acceptance suite (GitHub #3).
7. T-007 (P1, M2): Blank data disk layout and scaled low-RAM host tuning
   (GitHub #5).
8. T-008 (P1, M2): Box-safe reboot guard, Tier-0 installer, offline bundle,
   and `bench` harness (GitHub #5).
9. T-009 (P1, M2): `podinit box` lifecycle, clean-room `finalize`, encrypted
   cold teleport, and pure-Rust dual-wire gateway (GitHub #6).
10. T-010 (P2, M2): `agent-box:debian13` OCI workflow plus `skill`,
    `llms-txt`, and `mcp` (GitHub #6).
11. T-011 (P2, M3): `podinit adopt` and `podinit replace` modes using
    `PodUtils/podos` and `podvm` host rung (GitHub #7).
12. T-012 (P1, M3): Release pipeline, `ghcr.io` publishing, `pod-lab`
    user-path gate, and blind QA.

## Questions for the owner

None is open.
