# podinit

`podinit` is one idempotent, static musl Linux host provisioner and agent-box
orchestrator. It turns a fresh Linux server into a hardened fleet node or
developer/agent host across host capability tiers (`T1..T6`) and
outbound-only network lanes (`L1..L3`), manages isolated `podvm` coding-agent
boxes, and supports adopting or replacing a root host with the `PodUtils/podos`
distribution.

## Status

Skeleton: design and work record only; no binary or release exists on
2026-12-01 (T-001 to T-012 are open).

## Planned capabilities

* **Idempotent 7-stage host provisioner (`apply`, `verify`, `remove`, `purge`):**
  4-class `Plan` (`ManagedFiles`, `GeneratedOnce`, `ResourceEffects`,
  `ProtectedOperatorFiles`), `--dry-run --json` plan equality proven by
  manifest hashes (`#1`), ordered continue-on-error uninstall with verified
  ownership matchers (`#2`), and full compatibility with `cfb` ask `A-X-03`
  (`podinit apply --role origin|compute --token-file F`, `#3`).
* **3-account isolation and privsep `podssh`-first dual-road access (`#4`):**
  separated `pod`, `podbox`, and `pod-gateway` accounts, isolated cycle-free
  `nftables` (`table inet podinit_filter`) and OpenRC rules, and
  authenticated `podinit confirm-access` 120-second dead-man rollback.
* **Measured low-RAM tuning, storage layout, and box-safe reboots (`#5`):**
  blank data disk XFS/Btrfs/ext4 layout, auto-scaled swap/zswap/VM/cgroup
  `memory.low`/BBR/`earlyoom`/`needrestart` defaults, `podinit-reboot-guard`
  with `grub-reboot` rollback, Tier-0 POSIX `podinit-install.sh` with
  `--offline` bundle support, and built-in `podinit bench --json`.
* **Agent VM orchestrator, gateway, OCI image, and LLM interfaces (`#6`):**
  `podinit box` (`up`, `exec`, `tunnel`, `status`, `stop`, `rm`, `finalize`,
  `export`, `import`), pure-Rust dual-wire `podinit gateway`, Cosign-signed
  `ghcr.io/podutils/agent-box:debian13` OCI images (`base`, `+browser`,
  `+dind`), `podinit skill`, `podinit llms-txt`, and stdio `podinit mcp`.
* **Distribution install modes (`#7`):** reversible `podinit adopt` (host
  shim plus trusted host image over `podvm` host rung) and destructive
  `podinit replace` using `PodUtils/podos#1` artifacts with boot-health
  rollback.

## Relationship to PodUtils

* `PodUtils/podcrates`: shared `pod-*` crates (`pod-core`, `pod-beneath`,
  `pod-hostprobe`, `pod-sysinfo`, `pod-broker`, `pod-manual`, `pod-lab`,
  `pod-release`, `pod-todo`), watchers, and POSIX installer core (`v0.86.0`).
* `PodUtils/podinfo`: read-only host probe and `A-X-25` role qualification
  run before `podinit apply`.
* `PodUtils/podssh`: primary outbound-only remote access transport installed
  and configured in Stage 1b.
* `PodUtils/podvm`: executes `podinit box` guests and the `--podvm-tier host`
  rung for `podinit adopt`.
* `PodUtils/podnode`: optional fleet supervisor that consumes
  `podinit verify --json` and coordinates box-safe fleet reboots.
* `PodUtils/podos`: builds the kernel and userland images consumed by
  `podinit adopt` and `podinit replace`.
* `PodUtils/podkey` and `PodUtils/podsnap`: secret credential storage for
  `podinit gateway` and future snapshot seam for `podinit box export`.

## Documents

* [AGENTS.md](AGENTS.md)
* [docs/HANDOFF.md](docs/HANDOFF.md)
* [docs/decisions.md](docs/decisions.md)
* [docs/hosted-sessions.md](docs/hosted-sessions.md)
* [docs/maintenance.md](docs/maintenance.md)
* [TODO/PROGRESS.md](TODO/PROGRESS.md)
* [TODO/ROADMAP.md](TODO/ROADMAP.md)
* [SECURITY.md](SECURITY.md)

## License

`0BSD` ([LICENSE](LICENSE)).
