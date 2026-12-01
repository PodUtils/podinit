Agent VM orchestrator (`podinit box`), dual-wire gateway, golden OCI image, LLM interfaces, `adopt`/`replace`, and releases for `podinit`.

# T-009: podinit box agent VM lifecycle, clean-room git finalize, encrypted cold teleport, and pure-Rust dual-wire gateway (GitHub #6)

**Source:** GitHub #6
**Category:** feature
**Milestone:** M2
**Priority:** P1
**Effort:** L
**Status:** open

## Problem

Operators and LLMs need a safe lifecycle CLI (`podinit box`) to run isolated
Debian 13 coding-agent VMs with zero host-loopback exposure, safe git
finalization, encrypted cross-tier teleportation, and a low-memory dual-wire
LLM gateway. GitHub #6 requires:
1. `podinit box` (`up`, `exec`, `tunnel`, `status`, `stop`, `rm`, `finalize`,
   `export`, `import`): strict name validation (`^[a-z0-9][a-z0-9-]{0,62}$`),
   path safety, auto-scaled memory, zero-sudo `podbox` execution
   (`podinit-box@.service`), `--podvm-net none` + dual `--podvm-channel`
   (`egress.sock:127.0.0.2:3128` and `gateway.sock:127.0.0.2:4000`) +
   persistent `--disk` ext4 at `/state`, tier-gated `isolation_grade` policy
   (guest sudo and Codex `danger-full-access` only on `hardware_vm`; fail
   closed exit `79` on `cooperative_only` for untrusted repos), synchronous
   `/run/podvm/ready.json` gate, `--no-repo-setup` default, safe git clone
   flags, and `podinit box tunnel <name> --json` via `--podvm-expose` Unix
   socket forwarding with exact `podssh -L` output.
2. Clean-room `finalize` streaming a `git bundle`/patch over virtio-serial
   into a hardened host clean clone + fail-closed secret scanner without ever
   mounting guest ext4 on the host kernel; encrypted `export`/`import`
   (`.podbox.tar.zst.age`) with default secret/transcript scrubbing, `age`
   encryption, and Ed25519 manifest signature portable across `machine`,
   `namespace`, and `incus`.
3. Pure-Rust dual-wire `podinit gateway` (`DynamicUser=yes`,
   `Group=pod-egress`, Landlock, < 15 MiB RSS) embedding `pod-broker` +
   `PodUtils/podcrates#276` translator with `SO_PEERCRED` per-box socket
   registration and `LoadCredential=` / `PodUtils/podkey#1`.

## Premise

Read GitHub #6 on 2026-12-01. Depends on T-004, `PodUtils/podvm#712` to
`#714`, and `PodUtils/podcrates#276`.

## Approach

Implement the `podinit box` subcommands, policy validator, clean-room bundle
importer with secret scanner, age+Ed25519 export/import pipeline, and
`podinit gateway` daemon. Add integration tests verifying blocked host
loopback/IMDS, malicious guest `.git/hooks/post-checkout` non-execution on
`finalize`, scrubbed secrets on `export`/`import`, and `SO_PEERCRED` socket
isolation.

## Prove

```sh
cargo test --workspace box_lifecycle_and_finalize
cargo test --workspace gateway_dual_wire
```

# T-010: Multi-arch Cosign-signed agent-box:debian13 OCI workflow plus podinit skill, llms-txt, and stdio MCP server (GitHub #6)

**Source:** GitHub #6
**Category:** feature
**Milestone:** M2
**Priority:** P2
**Effort:** M
**Status:** open

## Problem

GitHub #6 requires `PodUtils/podinit` to build, Cosign-sign, and smoke-test
multi-arch (`x86_64` and `arm64`) `ghcr.io/podutils/agent-box:debian13` OCI
images (`base`, `+browser`, `+dind`) with `systemd` PID 1, `dbus-user-session`,
cgroup v2 delegation, non-shadowed `/usr/local/bin` SHA-256-pinned toolchains
and coding-agent harnesses, and `/etc/podvm-skel/` dotfile seeding. It also
requires embedded `SKILL.md` (`podinit skill` installed to
`~/.agents/skills/podinit/SKILL.md`, keeping host `~/AGENTS.md` strictly
outside untrusted boxes), `podinit llms-txt` via `pod-manual`, and a stdio
`podinit mcp` server exposing status, verify, plan, and `box_*` JSON-RPC
tools.

## Premise

Read GitHub #6 on 2026-12-01. Depends on T-001 and T-009.

## Approach

Add pinned containerfiles and SHA-256 tarball manifests for `base`,
`+browser`, and `+dind` variants plus a GitHub Actions workflow building,
Cosign-signing, and smoke-testing both architectures. Implement `podinit
skill`, `podinit llms-txt`, and stdio `podinit mcp` with schema-validated
JSON-RPC unit tests.

## Prove

```sh
cargo test --workspace mcp_and_skill
sh scripts/test-agent-box-image.sh --variant base
```

# T-011: Reversible podinit adopt and destructive podinit replace modes using PodUtils/podos and podvm host rung (GitHub #7)

**Source:** GitHub #7
**Category:** feature
**Milestone:** M3
**Priority:** P2
**Effort:** L
**Status:** open

## Problem

GitHub #7 adds two install modes beside `apply`, both consuming artifacts
from `PodUtils/podos#1` and running via `PodUtils/podvm`:
1. `podinit adopt` (reversible, keeps host kernel): installs a minimal POSIX
   host shim (kernel cmdline/initramfs zswap, `grub-reboot`/boot-health
   commit, data disk/swap ordering, boot unit) and runs the trusted host
   image via `podvm --podvm-tier host` (`PodUtils/podvm#715`). Removing the
   shim restores the original host's managed surface byte-identical.
2. `podinit replace` (destructive, brings kernel too): installs `podos` over
   the existing root (or kexec takeover), refused without explicit
   confirmation and verified dual access roads, guarded by `grub-reboot` and
   `podinit-boot-healthy.service` rollback.
Both modes must emit 4-class `--dry-run --json` plans, report mode/rung/
`isolation_grade`/`bench` in `verify --json`, separate kernel vs userland
reboot ownership, and report rootless hosts as out of scope for `adopt` and
`replace`.

## Premise

Read GitHub #7 and `PodUtils/podos#1` on 2026-12-01. Depends on T-004, T-008,
`PodUtils/podos#1`, and `PodUtils/podvm#715`.

## Approach

Implement the `adopt` shim generator, `replace` guarded installer, explicit
reboot-ownership handshake, and `verify --json` mode reporting. Prove the
lifecycle `[adopt, adopt, remove, purge, adopt]` across Debian 13, Ubuntu
24.04, and Alpine/OpenRC VMs, verify `bench` stays within 10% of native, and
test automatic rollback when a replacement kernel fails to bring `podssh`
online.

## Prove

```sh
cargo test --workspace adopt_and_replace
```

# T-012: Release pipeline with SHA256SUMS, Sigstore bundles, ghcr.io publishing, pod-lab user-path gate, and blind QA

**Source:** owner rulings (Releases 2026-11-09, Discipline 2026-11-15, ghcr.io 2026-11-19)
**Category:** release
**Milestone:** M3
**Priority:** P1
**Effort:** M
**Status:** open

## Problem

Before cutting the first `podinit` beta release, the repository needs a
tagged release workflow that builds static musl `x86_64` and `aarch64`
binaries, stamps `podinit-install.sh` and offline bundles, writes
`SHA256SUMS` and `SHA256SUMS.sigstore.json`, publishes to GitHub Releases
and `ghcr.io/podutils/podinit`, runs a `pod-lab` user-path gate, and passes a
blind QA pass.

## Premise

Read `docs/decisions.md` and `docs/maintenance.md` on 2026-12-01. Depends on
T-001 through T-011.

## Approach

Add `release.yml`, `user-gate.yml`, and `qa-bundle.sh` following the
`PodUtils/podcrates` and `PodUtils/podrunner` release contract. Verify dry
runs, `pod-release verify`, `ghcr.io` push probe, and a fresh Housekeeper
blind QA pass before tagging.

## Prove

```sh
sh scripts/check-static.sh target/x86_64-unknown-linux-musl/release/podinit
cargo todo check
```
