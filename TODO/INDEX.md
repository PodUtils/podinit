# Index

Each entry of the work record, one row each, sorted by id. Each entry lives
in the area file that its row links. It closes there after its Prove commands
pass and its Done section is written.

`TODO/PROGRESS.md` holds the only work order. `TODO/RULES.md` gives the rules
of the record. `TODO/issues.md` maps each GitHub issue to its entries.

## Values

**Priority.**

- **P0**: correctness fails, data is lost, or the process stops.
- **P1**: work on the path of the next milestone, or a required gate.
- **P2**: worth doing; nothing fails without it.
- **P3**: worth recording so nobody must rediscover it.

**Effort.** `S` is less than one day. `M` is some days. `L` is one week.
There is no `XL`: split larger work into two entries.

**Status.** `open`, `partial`, `blocked`, or `done` (`TODO/RULES.md`).

**Milestone.** As in `TODO/ROADMAP.md`: M0 Bootstrap and design contracts, M1 Provisioner core and cfb A-X-03, M2 Tuning and agent boxes, M3 Adopt/replace and release.

**Category.** `defect`, `feature`, `measurement`, `release`, `chore`,
`research`, or `docs`.

## Entries

**12 entries: 12 open, 0 partial, 0 blocked, 0 done.**

| Priority | open | partial | blocked | done | total |
| --- | --- | --- | --- | --- | --- |
| P0 | 0 | 0 | 0 | 0 | 0 |
| P1 | 10 | 0 | 0 | 0 | 10 |
| P2 | 2 | 0 | 0 | 0 | 2 |
| P3 | 0 | 0 | 0 | 0 | 0 |
| **All** | 12 | 0 | 0 | 0 | 12 |

| ID | Priority | Effort | Milestone | Category | Status | Item |
| --- | --- | --- | --- | --- | --- | --- |
| [T-001](bootstrap.md) | P1 | M | M0 | chore | open | Bootstrap Cargo workspace, static musl build, pod-todo member, CI gate, publish.yml, pod-manual, pod-lab, and POSIX installer |
| [T-002](bootstrap.md) | P1 | M | M0 | docs | open | Design contract for manifest-proven idempotence and dry-run plan equality (GitHub #1) |
| [T-003](bootstrap.md) | P1 | M | M0 | docs | open | Design contract for ordered continue-on-error remove and purge with verified ownership matchers (GitHub #2) |
| [T-004](core.md) | P1 | L | M1 | feature | open | Seven-stage T1..T6 x L1..L3 provisioner core, 4-class converge plan, 3-account isolation, and privsep podssh dual-road setup (GitHub #4) |
| [T-005](core.md) | P1 | M | M1 | feature | open | Cycle-free isolated nftables/OpenRC filter, confirm-access dead-man rollback, tier-aware verify --json, and ordered remove/purge (GitHub #4) |
| [T-006](core.md) | P1 | M | M1 | feature | open | Satisfy cfb ask A-X-03 interface for origin and compute roles with token-file enrolment and verify --json (GitHub #3) |
| [T-007](tuning.md) | P1 | L | M2 | feature | open | Blank data disk XFS/Btrfs/ext4 layout and scaled swap, zswap, cgroup memory.low, earlyoom, BBR, and needrestart tuning (GitHub #5) |
| [T-008](tuning.md) | P1 | M | M2 | feature | open | Box-safe podinit-reboot-guard with grub-reboot rollback, Tier-0 podinit-install.sh offline bundle, and built-in bench harness (GitHub #5) |
| [T-009](boxes.md) | P1 | L | M2 | feature | open | podinit box agent VM lifecycle, clean-room git finalize, encrypted cold teleport, and pure-Rust dual-wire gateway (GitHub #6) |
| [T-010](boxes.md) | P2 | M | M2 | feature | open | Multi-arch Cosign-signed agent-box:debian13 OCI workflow plus podinit skill, llms-txt, and stdio MCP server (GitHub #6) |
| [T-011](boxes.md) | P2 | L | M3 | feature | open | Reversible podinit adopt and destructive podinit replace modes using PodUtils/podos and podvm host rung (GitHub #7) |
| [T-012](boxes.md) | P1 | M | M3 | release | open | Release pipeline with SHA256SUMS, Sigstore bundles, ghcr.io publishing, pod-lab user-path gate, and blind QA |
