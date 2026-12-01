Core 7-stage provisioner pipeline, isolation, firewall rollback, verify, and cfb A-X-03 for `podinit`.

# T-004: Seven-stage T1..T6 x L1..L3 provisioner core, 4-class converge plan, 3-account isolation, and privsep podssh dual-road setup (GitHub #4)

**Source:** GitHub #4
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

GitHub #4 requires the core static musl provisioner implementing a
circularity-free 7-stage state machine across all 6 Linux host capability
tiers (`T1..T6`) and 3 outbound-only network lanes (`L1..L3`), supporting
composable roles (`minimal`, `sandbox`, `devbox`, `agent`, `origin`,
`compute`) and declarative `podinit.toml` (`schema = 1`, CLI flags override):
1. Stage 0: acquire `pod-core::lock::FileLock` and `systemd-inhibit
   --what=shutdown`; classify `(Tier, isolation_grade, Lane)` honoring
   `private_only = true` with zero public dials; emit 4-class `Plan`
   (`ManagedFiles`, `GeneratedOnce`, `ResourceEffects`,
   `ProtectedOperatorFiles`) via `--dry-run --json` with per-unit
   `applied`/`unchanged`/`skipped (reason)`.
2. Stage 0.5: clock-first sync (`ptp_kvm` if `/dev/ptp0` exists, else
   `chronyd -Q` / HTTPS `Date` check) and loopback-only
   `/etc/chrony/conf.d/50-podinit.conf` (`port 0`).
3. Stage 1a: three isolated identities (`pod` operator with validated
   sudoers/doas and hard refusal to drop sudo without an alternate root road;
   zero-sudo `podbox` owning `PODVM_STORE` `0700` with `kvm`+`pod-egress`
   groups and `/etc/subuid`+`/etc/subgid`; `pod-gateway` `DynamicUser=yes`
   with `Group=pod-egress` and `LoadCredential=`). Write operator keys only
   to `/etc/podinit/authorized_keys`.
4. Stage 1b: install Sigstore + rollback-floor verified `podssh` on rootfs
   with SELinux `restorecon`, concrete numeric `<POD_UID>` in
   `podssh-serve.service`, render-time `SupplementaryGroups=`, mandatory
   Noise XX `--allow`, `PODSSH_PUBLIC=off` under `private_only`, strict
   secret-file permission/non-symlink checks, and dual-road redundancy guard.

## Premise

Read GitHub #4 on 2026-12-01. Depends on T-001, T-002, and shared crate
additions in `PodUtils/podcrates#275` plus `PodUtils/podssh#370` and `#371`.

## Approach

Implement the declarative config parser, Stage 0 probe/lock/inhibit driver,
4-class converge planner, Stage 0.5 clock sync, Stage 1a account/key
provisioning, and Stage 1b `podssh` installer and unit renderer. Keep every
external command mockable via allowlisted fake `PATH` tests and verify
negative safety guards (refusing unsafe sudo drop, refusing single-road
lockout without `--single-road-accept-lockout-risk`, refusing symlink or
group-readable secrets).

## Prove

```sh
cargo test --workspace stage_core
cargo test --workspace privsep_podssh_guard
```

# T-005: Cycle-free isolated nftables/OpenRC filter, confirm-access dead-man rollback, tier-aware verify --json, and ordered remove/purge (GitHub #4)

**Source:** GitHub #4
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub #4 requires:
1. Isolated `table inet podinit_filter` loaded via cycle-free
   `podinit-nftables.service` (`DefaultDependencies=no`,
   `After=local-fs.target nftables.service`, `Before=network-pre.target`, no
   `firewalld.service` in `After=`; `/etc/init.d/podinit-nftables` on
   Alpine/OpenRC; never `flush ruleset`), permitting `lo`,
   `established,related`, DHCPv4 (`udp 68`), DHCPv6 (`udp 546`), ICMPv4
   PMTUD, and ICMPv6 NDP + PMTUD.
2. Authenticated `podinit confirm-access --token <ephemeral>` 120-second
   dead-man rollback whenever `drop-inbound` or disabling `sshd` runs over a
   live session (unless `--headless-no-confirm` with verified dual roads).
3. Tier- and reboot-aware `podinit verify --json` (distinguishing `live` vs
   `pending_reboot` plus `verify --post-reboot`): pure-Rust `/proc/net/*`
   zero-listener gate (`Verdict::Skip` on `no-proc`), `systemd-analyze
   verify`, ancestor `/sys/fs/cgroup/.../memory.low` check, and ephemeral
   `127.0.0.1` `podvm` isolation canary reporting honest `isolation_grade`.
4. Ordered continue-on-error `remove` and `purge` using `pod-beneath`
   (`openat2`) and negative-tested `is_ours` matchers from T-003.

## Premise

Read GitHub #4 and #2 on 2026-12-01. Depends on T-003 and T-004.

## Approach

Implement isolated nftables/OpenRC unit rendering, dead-man rollback timer
and token confirmation path, pure-Rust `/proc/net/*` listener census and
`verify --json` evaluator, and `pod-beneath`-backed `remove`/`purge`. Test
rollback expiry restoring prior firewall and `sshd` state, planted public
listener detection, and lifecycle matrix `[apply, apply, remove, purge,
apply]` across disposable Debian 13, Ubuntu 24.04, Alpine/OpenRC,
Fedora/SELinux VMs and `pod-lab` `T5`/`T6` profiles.

## Prove

```sh
cargo test --workspace nftables_rollback
cargo test --workspace verify_and_remove
```

# T-006: Satisfy cfb ask A-X-03 interface for origin and compute roles with token-file enrolment and verify --json (GitHub #3)

**Source:** GitHub #3
**Category:** feature
**Milestone:** M1
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

GitHub #3 tracks `cfb` ask `A-X-03`: one idempotent command from the vendor
console or cloud-init that turns a fresh Linux server into a fleet node for
roles `origin` or `compute` (users and groups, inbound-drop nftables, zero
public listeners, unattended upgrades, pinned install of required PodUtils
tools plus `Incus` for `compute`, then enrolment via `--token-file F`),
supporting `--dry-run`, JSON reporting, and `podinit verify --json`.
Acceptance on Debian 13 and Ubuntu 24.04 VMs requires two runs yielding the
same state, `ss -ltnu` showing no public listener, `podinit verify --json`
passing, and a deleted firewall rule being detected and restored by a second
run.

## Premise

Read GitHub #3 and its embedded `A-X-03` specification on 2026-12-01.
Depends on T-004 and T-005.

## Approach

Map `--role origin|compute --token-file F [--dry-run]` onto the T-004/T-005
pipeline, adding role manifests for `origin` and `compute` (including pinned
Incus setup for `compute` and `podnode` enrolment handoff). Add automated VM
acceptance tests proving idempotence, zero public listeners, rule-deletion
recovery on second run, and `podinit verify --json` schema compliance.

## Prove

```sh
cargo test --workspace cfb_ax03_roles
```
