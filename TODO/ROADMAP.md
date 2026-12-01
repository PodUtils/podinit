# Roadmap

The milestones of `podinit`, in order. Open work is recorded in `TODO/`.
Every entry listed under a milestone matches that milestone in
`TODO/INDEX.md`.

## M0: Bootstrap, workspace, CI gate, and design contracts

T-001 creates the Cargo workspace, static musl build, `podinit-todo` member,
CI gate, `publish.yml`, `pod-manual`, `pod-lab`, and POSIX installer
scaffold. T-002 fixes the manifest-proven idempotence and dry-run plan
equality contract (GitHub #1). T-003 fixes the ordered continue-on-error
uninstall and ownership-matcher contract (GitHub #2). Exit: CI gate is green
on each push and both core safety contracts are specified.

## M1: Provisioner core, firewall rollback, verify, and cfb A-X-03

T-004 implements the 7-stage `T1..T6 x L1..L3` provisioner, 4-class converge
plan, 3-account isolation, and privsep `podssh` dual-road setup (GitHub #4).
T-005 implements cycle-free isolated `nftables`/OpenRC rules, `confirm-access`
dead-man rollback, tier-aware `verify --json`, and ordered `remove`/`purge`
(GitHub #4). T-006 delivers the `cfb` `A-X-03` interface and acceptance suite
(GitHub #3). Exit: disposable VM matrix passes `[apply, apply, remove, purge,
apply]` with exact plan equality.

## M2: Measured defaults, reboot guard, agent boxes, and gateway

T-007 implements blank data disk XFS/Btrfs/ext4 layout and scaled low-RAM
tuning (GitHub #5). T-008 implements `podinit-reboot-guard`, `grub-reboot`
rollback, Tier-0 `podinit-install.sh`, offline bundle, and `podinit bench`
(GitHub #5). T-009 implements `podinit box` lifecycle, clean-room `finalize`,
encrypted cold teleport, and `podinit gateway` (GitHub #6). T-010 implements
the `ghcr.io/podutils/agent-box:debian13` OCI workflow plus `skill`,
`llms-txt`, and `mcp` (GitHub #6). Exit: all tuning, rollback, box isolation,
and OCI smoke tests pass.

## M3: Distribution adopt/replace modes, release publishing, and QA

T-011 implements `podinit adopt` and `podinit replace` over `PodUtils/podos`
and `PodUtils/podvm` host rung (GitHub #7). T-012 completes tagged release
publishing with `SHA256SUMS`, Sigstore bundles, `ghcr.io/podutils/podinit`,
`pod-lab` user-path gate, and blind QA. Exit: first beta release passes all
gates and blind QA.
