Measured host tuning, XFS/Btrfs storage and swap layout, reboot guard, Tier-0 installer, and bench harness for `podinit`.

# T-007: Blank data disk XFS/Btrfs/ext4 layout and scaled swap, zswap, cgroup memory.low, earlyoom, BBR, and needrestart tuning (GitHub #5)

**Source:** GitHub #5
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

Small-RAM Linux VPS hosts (1-8 GB RAM) thrash, OOM-kill SSH daemons, or hit
`/tmp` `ENOSPC` unless disk layout, swap, `zswap`, cgroups, `earlyoom`,
`needrestart`, and network queues are configured together. GitHub #5
requires:
1. `--data-disk /dev/X` enforcing `pod-sysinfo`'s hard-stop blank-disk guard
   (`O_EXCL`, empty `/holders`, `wipefs`/signature check, 16 MiB zero check,
   no `--force` override), defaulting to `xfs` (`reflink=1,crc=1`),
   supporting `btrfs` (subvolumes `@swap`, `@work`, `@podvm`, `@systmp`,
   `@cache`, `@tools`, `chattr +C` on `/data/podvm/disks`, `btrfs filesystem
   mkswapfile`) and `ext4`, mounting via Class A systemd `.mount`/`.swap` +
   `tmpfiles.d` + `tmp.mount.d` (skipped on WSL2 `/mnt/wslg`) or managed
   OpenRC `/etc/fstab` block, and exporting `TMPDIR=$DATA/tmp`.
2. Auto-scaled low-RAM formulas preserving `Azathothas/ToolKit#47` verbatim
   at 3.8 GB+ (`swap_size`, `dirty_bytes`, `dirty_background_bytes`,
   `memory_low`), activating new swap before `swapoff` on old swap or
   `/dev/zram0`, configuring `zswap` (`zstd`, `zsmalloc`,
   `max_pool_percent=35`, `shrinker_enabled=1`) + cross-distro initramfs
   `zstd` module + 6 VM sysctls + THP `madvise` (keeping `MGLRU min_ttl_ms=0`
   and `DAMON_RECLAIM` off).
3. Ancestor-chain `MemoryLow` propagation to `podssh-interactive.slice` and
   `podssh-serve.service`, atomic `heavy-bin/{cargo,make,ninja}` shims ->
   `heavy-run`, `earlyoom` with Class A `SupplementaryGroups=systemd-journal`
   drop-in for `/proc` `hidepid=2`, 9 BBR+`fq` sysctls + `tc qdisc`,
   no-LLMNR, 500M journald cap, and `needrestart` exclusions.

## Premise

Read GitHub #5 on 2026-12-01. Depends on T-004 and `PodUtils/podcrates#275`.

## Approach

Implement deterministic formula calculators with table-driven unit tests
checking exact outputs on 1 GB, 3.8 GB, and 8+ GB profiles. Implement the
storage, swap ordering, initramfs/zswap, cgroup drop-in, `heavy-run`,
`earlyoom`, BBR, and `needrestart` converge units, plus disposable VM tests
verifying effective kernel `memory.low` and `earlyoom` visibility under
`hidepid=2,gid=systemd-journal`.

## Prove

```sh
cargo test --workspace tuning_formulas
cargo test --workspace storage_and_cgroup_units
```

# T-008: Box-safe podinit-reboot-guard with grub-reboot rollback, Tier-0 podinit-install.sh offline bundle, and built-in bench harness (GitHub #5)

**Source:** GitHub #5
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Unattended reboots can corrupt running `podvm` ext4/SQLite disks or leave a
host unreachable after a bad kernel update. Operators also need a zero-dep
POSIX bootstrapper for airgapped hosts and a built-in self-benchmark. GitHub
#5 requires:
1. `podinit-reboot-guard` and `podinit-boxes-drain.service` (plus OpenRC
   init script) honoring `--reboot-policy drain|defer|force` and `--timezone`,
   refusing reboot while `/run/podinit.lock` or `box export` holds
   `systemd-inhibit`, running `podinit box stop --all --sync --timeout 180`,
   configuring `GRUB_DEFAULT=saved`, `kernel.panic=10`, one-shot
   `grub-reboot` / `tries-left=2`, and `podinit-boot-healthy.service`
   committing the new kernel only after `podssh` is online.
2. Tier-0 `podinit-install.sh` over `PodUtils/podcrates` installer core
   (`PodUtils/podcrates#277`: `main()` EOF guard, compiled-in SHA-256
   pre-exec check, `noexec`-safe staging ladder, `--offline` bundle).
3. `podinit bench --json` embedding a bounded memory-pressure and
   interactive-latency benchmark reporting build duration, PSI `full` stall
   seconds, interactive latency `p50`/`p95`/`max`, and OOM count.

## Premise

Read GitHub #5 on 2026-12-01. Depends on T-007 and `PodUtils/podcrates#277`.

## Approach

Implement the reboot guard, drain unit, boot-health commit unit, and GRUB
rollback logic with failure-injection tests. Build `podinit-install.sh` on
the pinned `podcrates` POSIX installer core and test offline airgapped
provisioning in `dash`, `busybox sh`, and `bash --posix`. Implement
`podinit bench --json` with bounded resource limits and schema tests.

## Prove

```sh
cargo test --workspace reboot_guard_and_bench
sh scripts/test-install-offline.sh
```
