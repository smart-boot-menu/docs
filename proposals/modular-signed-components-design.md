# Design Specification: Modular Signed Components & Fast RAM/Storage Deployment

- **Status:** Final Candidate (v6 — Converged after 5 Adversarial Red-Team Rounds: 84 verified findings resolved; 0 Critical, 0 High, 0 Medium remaining — Ready for User Review & Implementation Handoff)
- **Date:** 2026-11-28
- **Target Repositories:** `docs`, `sbm-common`, `sbm-core`, `sbm-uefi`, `install`, `sbm`, `sbm-server` (crypto dep alignment)
- **Related ADRs:** ADR-001, ADR-002, ADR-006, ADR-007, ADR-010, ADR-012, ADR-013, ADR-014
- **Related Specifications:** Spec 02 (Boot Policy), Spec 03 (EFI–Linux Handoff & Recovery), Spec 04 (Storage & Installation Plans), Spec 06 (Remote Protocol & Security), Spec 07 (Releases, Compatibility & Diagnostics)
- **Threat Model Reference:** [`docs/threat-model/README.md`](../threat-model/README.md) (TB-1..TB-4, T1..T12, Mandatory Safety Invariants 1–5)

---

## 1. Problem Statement, Goals & Non-Goals

### 1.1 Current Architectural Pain Points

Bare-metal dogfooding on physical hardware (`HP Pavilion Gaming Laptop 16-a0xxx`) and codebase auditing identified five structural defects in SBM's current update story:

1. **Monolithic Recovery Linux Userspace:** `sbm-recovery-ui` (~1.6 MiB), `sbm-cored` (~2.3 MiB), `sbm-ctl` (~1 MiB), and `sbm-live` (~2.3 MiB) are baked into the ~202 MiB `dm-verity` SquashFS built by `sbm-core/scripts/build-alpine-core.py`. Updating a single UI binary persistently requires rebuilding and streaming the full SquashFS, regenerating the verity tree, patching the UKI `.cmdline` `roothash`, and running Full OTA or re-flashing.
2. **Ad-Hoc Unsigned RAM Overlays:** Fast iteration currently relies on manual SSH copies into `/run/sbm-dev` plus `mount --bind`. They vanish on reboot, carry no cryptographic signatures, cannot update UEFI binaries, and cannot safely update `sbm-cored` (which `sbm-init` currently spawns once in the background at `build-alpine-core.py:1276` with zero supervision).
3. **Unsigned Code-Execution Paths & Broken Legacy OTA:**
   - `sbm-cored/src/lan_ota.rs` (`/v1/ota/uefi`, `/v1/ota/bundle`, `/v1/ota/core`) verifies only `X-SBM-SHA256` + a cleartext LAN bearer token (zero Ed25519 signature), uses an unverified `try_mount_sbm_labeled_esp()` / `/run/sbm/boot-efi` fallback (`lan_ota.rs:259-281, 1549-1615`; `lib.rs:46, 186, 789, 805`), explicitly rejects internal installs (`install-receipt.json`) and full-OTA media (`full-ota/receipt.json`), and breaks `install/crates/sbm-live/src/live.rs::boot_files()` (`media.json` mismatch) and `live/maintenance.rs::check_files()`.
   - `sbm-uefi/crates/sbm-app/src/main.rs:276-286` chainloads `EFI/sbm/bundle.json` -> `custom_ui_efi` with zero signature, hash, or crash-loop protection.
   - `/usr/lib/sbm/install-desktop` (`build-alpine-core.py:1480-1519`) runs `apk --allow-untrusted` directly into `/usr`/`/lib`, and `/v1/screen/input` (`sbm-recovery-ui/src/input.rs:173-187`) allows remote keyboard injection of `F2`/`s` to open a local root shell.
4. **Writable Root Overlay Undermining TCB Immutability:** `build-alpine-core.py:1811-1827` mounts a writable `overlayfs` across the entire `/` filesystem, making `/usr/lib/sbm/*` and `/sbin/sbm-init` writable in `upperdir`.
5. **No Unified Cross-Reboot Testing Workflow:** Switching between Recovery Linux and Smart Boot Menu (UEFI) drops RAM overlays and loses in-memory theme toggles (`sbm-uefi` never persists toggles; `sbm-recovery-ui` writes only plain-text `/run/sbm/appearance` and reads unsigned `bundle.json` directly from ESP in `theme.rs:61-80`).

### 1.2 Goals

1. **Sub-5-Second Component Iteration:** Build, sign, and deploy any individual SBM component over LAN in ~2–6 seconds without rebuilding the ~202 MiB base OS SquashFS.
2. **Signed Everything (Fail-Closed):** Every executable and config component deployed to `ram`, `trial`, or `storage` MUST carry a canonical Ed25519-signed `ComponentManifest` verified at deploy time AND on every boot before execution. A stolen LAN bearer token alone MUST NEVER execute unsigned code.
3. **Explicit, Honest Deploy Modes:**
   - `ram`: ephemeral Recovery Linux testing (zero ESP writes; guaranteed reverted on reboot).
   - `trial`: one-shot UEFI testing (hardware watchdog + nonce-bound volatile EFI proof + auto-revert unless explicitly promoted).
   - `storage`: persistent updates across reboots for both Recovery Linux and UEFI, with crash-safe two-phase commits, `.prev` rollback, and automatic crash-loop fallback.
4. **Zero-Bricking Guarantees:** Bad binaries, crashes, hangs, power loss mid-write, USB unplug, out-of-space, Secure Boot enforcement, and ABI/IPC mismatches MUST NEVER brick Recovery Linux or UEFI boot.
5. **Kernel-Enforced Read-Only TCB:** `/sbin/sbm-init`, `/usr/lib/sbm/sbm-component-boot`, `/usr/lib/sbm/trust/release-keys.json`, `/usr/lib/sbm/release`, and `/usr/lib/sbm/recovery-console` remain on read-only `dm-verity` SquashFS (no writable `upperdir` over `/usr`, `/lib`, or `/sbin`).
6. **Clean Production vs. Dev Trust Separation:** `SBM_PRODUCTION_TRUST=1` unconditionally disables dev keys at compile time / inside `dm-verity` with zero runtime unlock backdoors.

### 1.3 Explicit Non-Goals

- **Not a general-purpose package manager** (Spec 07 §17a). Components are a compile-time allowlist of SBM-owned binaries and bounded assets.
- **Not a UEFI Secure Boot bypass.** Under `SecureBoot == 1`, firmware PE Authenticode enforcement remains authoritative for every EFI binary; SBM's Ed25519 signature is layered metadata & defense-in-depth verification.
- **Not a replacement for `base-os` Full OTA.** Kernel, initramfs, UKI (whose embedded `.cmdline` `roothash` is cryptographically coupled to the `dm-verity` SquashFS partition), drivers, `linux-firmware`, Alpine base utilities, `sbm-init`, and `sbm-component-boot` continue updating atomically via Full OTA (`/v1/ota/full`).

---

## 2. Open-Source Prior Art & Dependency Alignment (ADR-010)

### 2.1 Build-vs-Reuse Evaluation

| Prior Art | Role Evaluated | Decision & Rationale |
|---|---|---|
| **`systemd-sysext` / `systemd-sysupdate`** | Signed `dm-verity` DDI overlays over `/usr` (Spec 07 §17a) | Requires `systemd` + `cryptsetup` + kernel PKCS#7 keyring; ADR-014 intentionally replaced `systemd` in x86_64 Recovery Linux with BusyBox + `sbm-init` (~130 MiB RAM, <2s boot). Keep metadata concepts aligned for future Fedora/Asahi `mkosi` profiles; do not add `systemd` to Alpine Recovery Linux. |
| **TUF (`tough` v0.24.0)** | Multi-role remote release catalogs (`install/crates/sbm-release`) | Heavy (`std`, HTTP, `aws-lc-rs`); unsuitable in `#![no_std]` UEFI or boot verifier. Keep TUF for remote release repositories; use compact Ed25519 `ComponentManifest` on device. |
| **`ed25519-dalek` (`3.0.0`, `no_std` + `alloc`)** | Pure-Rust Ed25519 signing & `verify_strict()` (already in `sbm-server/Cargo.toml:22`) | Works identically in `x86_64/aarch64-unknown-uefi` (`no_std`), static Linux musl, and macOS host. Zero C deps, zero `unsafe` in SBM crates. **Adopt as single org-wide Ed25519 engine.** |
| **`sbm-protocol::canonical`** | Existing `#![no_std]` compact canonical JSON serializer (`sbm-common/crates/sbm-protocol/src/canonical.rs`) | Proven with Spec 06 §16.1 golden vectors. **Reuse exact serializer** with domain `b"sbm-comp-v1\0"`. |
| **`rustix` (`1.1.x`)** | Safe Rust Linux syscalls (`mount`, `unmount`, `statvfs`, `syncfs`, `flock`, `waitpid`, `kill_process`, `reboot`, `termios::tcflush`) | Already present in `sbm-core/Cargo.lock` (`1.1.6`). Preserves `#![forbid(unsafe_code)]` across `sbm-cored` and `sbm-component-boot` without shelling out to BusyBox `mount`. **Adopt.** |
| **RAUC / OSTree / Mender** | Full A/B rootfs / ostree deployment | Heavy daemon/glib stacks designed for full distros; overkill for 1–3 MiB static binaries. **Do not adopt.** |

### 2.2 Cross-Repo Crypto & Dependency Unification

Currently `sbm-server/Cargo.toml:21-22` pins `sha2 = "0.10"` alongside `ed25519-dalek = "3.0.0"` (which transitively pulls `sha2 0.11`), while `sbm-uefi`, `sbm-core`, and `install` also pin `sha2 = "0.10"`. To eliminate duplicate `sha2`/`digest` trees across all 5 repositories:

1. **Single Crate Version Across All 5 Repos (`sbm-common`, `sbm-uefi`, `sbm-core`, `install`, `sbm-server`):**
   - `ed25519-dalek = { version = "3.0.0", default-features = false, features = ["alloc", "zeroize", "fast"] }` (`fast` enables precomputed basepoint tables for fast UEFI verification).
   - `sha2 = { version = "0.11", default-features = false }` (updating `sbm-server/Cargo.toml:21` as well, and keeping `[profile.release.package.sha2] opt-level = 3` + adding `[profile.release.package.ed25519-dalek] opt-level = 3` in `sbm-uefi/Cargo.toml`).
2. **New Shared Crate `sbm-common/crates/sbm-verify`:**
   - `#![no_std]` + `alloc` + `#![forbid(unsafe_code)]`; depends on `sbm-types` and `sbm-protocol` (clean acyclic DAG: `sbm-types` -> `sbm-protocol` -> `sbm-verify`).
   - Default features: verification only (`verify_component`, strict duplicate-key-rejecting JSON parser, unified `PeEfi`, `ElfStaticMusl`, `JsonBundle`, `QoiImage` structural validators).
   - Optional `sign` feature (enabled ONLY in host tools `sbm-manager-cli` / release tooling): pulls `rand_core` / `getrandom` CSPRNG for Ed25519 keygen and manifest signing.
3. **`sbm-core` Syscall Crate:** Standardize `sbm-cored` and `sbm-component-boot` on `rustix = { version = "1.1", default-features = false, features = ["std", "net", "fs", "mount", "process", "system", "termios"] }` (`termios` is required for `rustix::termios::tcflush` in `set_fbcon_bound`, moved from `sbm-recovery-ui/src/main.rs:2193`), removing `rustix = "0.38.44"` from BOTH `sbm-cored/Cargo.toml:20` AND `sbm-recovery-ui/Cargo.toml:18` (dropping `rustix` from `sbm-recovery-ui` completely).
4. **Git-Rev Sequencing:** Because `sbm-uefi/Cargo.toml:26-27` and `install/Cargo.toml:23-24` pin `sbm-common` by commit `rev` (while `sbm-core` uses local `path`), Phase 1 commits and tests `sbm-common` first, then bumps the pinned `rev` in `sbm-uefi` and `install` before Phases 3–5.

---

## 3. Component Taxonomy, Read-Only TCB & Shared Preferences

### 3.1 Fixed Component Allowlist (`ComponentId`)

Every updatable component MUST be a variant of `ComponentId` in `sbm-types`. Arbitrary target paths are forbidden. Canonical ESP paths use lowercase `EFI/sbm/...` everywhere; all ESP lookups use a case-insensitive path resolver so FAT32 and legacy `EFI/SBM/...` layouts (as well as case-sensitive `sbm-sim` test fixtures) resolve consistently.

| `ComponentId` (wire string) | Tier | Required `PayloadFormat` | Allowed `ComponentArch` | Max Size | Canonical Runtime / Storage Target |
|---|---|---|---|---|---|
| `uefi-boot` | UEFI | `pe_efi` | `x86_64`, `aarch64` | 8 MiB | Standard USB: `\EFI\BOOT\BOOT{X64,AA64}.EFI`<br>Internal SSD or Full-OTA USB: `\EFI\sbm\sbm-<arch>.efi` |
| `uefi-ui` | UEFI | `pe_efi` | `x86_64`, `aarch64` | 8 MiB | `\EFI\sbm\components\<arch>\uefi-ui.efi` |
| `uefi-bundle` | UEFI | `json_bundle` | `any` | 256 KiB | `\EFI\sbm\bundle.json` |
| `uefi-logo` | UEFI | `qoi_image` | `any` | **256 KiB** *(matches `dashboard.rs:605`; max 32 logo assets per ESP)* | `\EFI\sbm\cache\logos\<asset_name>.qoi` (`asset_name`: `^[a-z0-9][a-z0-9_-]{0,63}$`) |
| `recovery-ui` | Linux | `elf_static_musl` | `x86_64`, `aarch64` | 16 MiB | `/usr/bin/sbm-recovery-ui` |
| `cored` | Linux | `elf_static_musl` | `x86_64`, `aarch64` | 16 MiB | `/usr/bin/sbm-cored` |
| `ctl` | Linux | `elf_static_musl` | `x86_64`, `aarch64` | 8 MiB | `/usr/bin/sbm-ctl` *(independently hot-updatable alongside `cored` — never stranded in RO `/usr`)* |
| `installer` | Linux | `elf_static_musl` | `x86_64`, `aarch64` | 16 MiB | `/usr/lib/sbm/sbm-live` |

### 3.2 Kernel-Enforced Read-Only TCB & Privilege Separation

In `sbm-core/scripts/build-alpine-core.py:1811-1827`, the initrd MUST **stop** mounting a writable `overlayfs` over `/`. Instead:

1. **Direct Read-Only `dm-verity` Root:** Mount `/dev/mapper/sbm-root` **directly read-only (`MS_RDONLY`)** at `/newroot`.
2. **Pre-Created Mountpoints in SquashFS (`build-alpine-core.py:1237-1241`):** Add **`efi`** and **`opt/desktop`** to the rootfs directory creation list inside the SquashFS so `/efi` and `/opt/desktop` exist as empty mountpoint directories on RO `/` (preventing `EROFS` in `sbm-cored/src/lib.rs:815` `fs::create_dir_all("/efi")` and in `install-desktop`).
3. **Scoped Writable Mounts Only:** Mount writable `tmpfs` filesystems ONLY on runtime/config mountpoints:
   - `/newroot/run` (moved from initrd `/run`), `/newroot/tmp`, `/newroot/root`, `/newroot/opt/desktop` (tmpfs for on-demand desktop/GParted chroot), `/newroot/var` (overlay over `/newroot/var` with tmpfs upper/work), and `/newroot/etc` (overlay over `/newroot/etc` with tmpfs upper/work for `wpa_supplicant`, `sshd`, `resolv.conf`, `hostname`).
4. **Immutable `/sbin`, `/bin`, `/lib`, `/usr`:** Zero writable `upperdir` over executables or libraries!
   - Non-overridable TCB files: `/sbin/sbm-init`, `/usr/lib/sbm/sbm-component-boot`, `/usr/lib/sbm/trust/release-keys.json`, `/usr/lib/sbm/release`, `/usr/lib/sbm/recovery-console`, kernel, initrd.
   - Component overrides are strictly point-in-place read-only bind-mounts onto the 4 allowlisted target files (`/usr/bin/sbm-recovery-ui`, `/usr/bin/sbm-cored`, `/usr/bin/sbm-ctl`, `/usr/lib/sbm/sbm-live`).
5. **Desktop / GParted Extension Under RO `/usr` (`build-alpine-core.py:1104-1127, 1477-1531`, `sbm-cored/src/lib.rs:565-641`, `sbm-runtime/src/ipc.rs:298-299`):**
   - `/usr/lib/sbm/install-desktop` MUST NOT write to `/usr` or `/lib` and MUST NOT use `--allow-untrusted`.
   - Add **`unshare`** and **`chroot`** to `bb_links` in `build-alpine-core.py:1104-1127` (both supported in Alpine v3.21 BusyBox 1.37.0).
   - Because Xorg (`DEFAULT_MODULE_PATH=/usr/lib/xorg/modules`, `XKB_BASE_DIRECTORY=/usr/share/X11/xkb`), GTK3/Fontconfig, `startx`, `openbox`, and Alpine's `/usr/sbin/gparted` wrapper hardcode absolute `/usr/...` and `/etc/...` paths, `install-desktop` bootstraps a **self-contained chroot rootfs inside `/opt/desktop` tmpfs**:
     1. Create `/opt/desktop/etc/apk/keys` and copy `/etc/apk/repositories` + `/etc/apk/keys/*` (pinned Alpine signing keys from read-only `dm-verity`) into `/opt/desktop/etc/apk/`.
     2. Run `apk --root /opt/desktop --initdb -U add alpine-baselayout xorg-server xf86-video-fbdev xf86-input-libinput xinit xterm font-dejavu openbox gparted ...` (keeping all existing desktop packages from `build-alpine-core.py:1519`, verified against the pinned keys, zero `--allow-untrusted`).
     3. Copy `/etc/resolv.conf` into `/opt/desktop/etc/resolv.conf`.
     4. Launch the desktop / GParted session inside a private mount namespace (`unshare -m`) that bind-mounts `/dev`, `/dev/pts`, `/proc`, `/sys`, `/run`, and `/tmp` into `/opt/desktop/{dev,dev/pts,proc,sys,run,tmp}` and executes `chroot /opt/desktop /usr/bin/startx` (taking `/dev/fb0` and holding `GpartedDiskLease`). On direct-fb Alpine images (which have no `labwc`/XWayland), `sbm-cored/src/lib.rs:565-641` (`launch_gparted`) invokes this `/opt/desktop` Xorg/Openbox `startx` session (reserving direct XWayland `gpartedbin` for `labwc` profiles), and `sbm-runtime/src/ipc.rs:298-299` (`tool_catalog()`) checks `/opt/desktop/usr/libexec/gpartedbin` alongside host paths. Host `/usr`, `/lib`, and `/sbin` stay 100% RO `dm-verity`!
   - Desktop installation (`POST /v1/extensions/desktop` and `ClientRequest::InstallDesktop`) is **disabled** when `SBM_PRODUCTION_TRUST=1`.
   - Both existing callers (`sbm-recovery-ui/src/main.rs:617-631` and `sbm-ctl.rs:38-50`) route through `ClientRequest::InstallDesktop` over `/run/sbm/cored.sock`.
6. **Base OS Release Metadata (`/usr/lib/sbm/release`, immutable inside `dm-verity`):**
   ```ini
   SBM_VERSION=26.11.28#24
   SBM_BASE_ABI=1
   SBM_BASE_BUILD_UNIX=1795900000
   SBM_PRODUCTION_TRUST=0
   SBM_BASE_IPC_MIN=1.0
   SBM_BASE_IPC_MAX=1.0
   SBM_BASE_EPOCH_CORED=1
   SBM_BASE_EPOCH_CTL=1
   SBM_BASE_EPOCH_RECOVERY_UI=1
   SBM_BASE_EPOCH_INSTALLER=1
   SBM_BASE_EPOCH_UEFI_BOOT=1
   SBM_BASE_EPOCH_UEFI_UI=1
   SBM_BASE_EPOCH_UEFI_BUNDLE=1
   SBM_BASE_EPOCH_UEFI_LOGO=1
   ```
   *(For UEFI, equivalent compile-time constants `UEFI_BASE_ABI`, `UEFI_BASE_EPOCH_*`, and `UEFI_BUILD_UNIX` are generated in `sbm-uefi/crates/sbm-app/build.rs`.)*
7. **Process Privilege Separation, Device Permissions & Honest Boundary:**
   - **Users, Groups, Shadow & Hotplug Device Nodes (`build-alpine-core.py:1145-1156, 1272-1273`):**
     - Add groups `video`, `input`, `tty`, and `sbm-ui` (`990`) to `/etc/group`; add `sbm-ui:x:990:990:...` to `/etc/passwd` + `sbm-ui:!:19000:0:99999:7:::` to `/etc/shadow` with supplementary groups `video,input,tty,sbm`.
     - **Unlock `sbm` for pubkey SSH (`build-alpine-core.py:1154`):** Change `sbm:!:19000:0:99999:7:::` -> **`sbm:*:19000:0:99999:7:::`** (password disabled, account NOT locked!) so Alpine's non-PAM `openssh-server` accepts pubkey logins for `sbm` (`PasswordAuthentication no` remains enforced).
     - Populate `/etc/mdev.conf` using POSIX ERE **`+`** (so `/dev/tty` stays `0666 root:root` for `sbm` `uid=1000`!):
       ```text
       fb[0-9]+ root:video 0660
       input/event[0-9]+ root:input 0660
       tty[0-9]+ root:tty 0660
       ```
     - Run `mdev -s` followed by persistent netlink hotplug daemon **`mdev -d`** before spawning `sbm-recovery-ui`, ensuring BOTH initial `/dev/{fb0,tty0,tty1,input/event*}` AND asynchronously probed/hotplugged devices (`i915`/`amdgpu` replacing `simpledrm` `/dev/fb0`, USB keyboards/mice) receive `0660` with `video`/`input`/`tty` group ownership.
   - **Runtime Directory & IPC Permissions:**
     - `sbm-component-boot supervise` runs as PID 1 (`uid=0`) and spawns `sbm-cored` (`uid=0`) and `sbm-recovery-ui` (`uid=990 sbm-ui`, groups `video,input,tty,sbm`, zero capabilities).
     - `/run/sbm` is `0750 root:sbm`; `/run/sbm/cored.sock` is `0660 root:sbm`; `/run/sbm/ui/` is `0750 sbm-ui:sbm`.
     - Update `sbm-cored::peer_allowed()` (`sbm-cored/src/lib.rs:1349-1357`) to accept **`uid == 0 || uid == 990 (sbm-ui) || uid == 1000 (sbm)`**, and replace `!root_peer(&stream)` at `sbm-cored/src/lib.rs:120` (removing `root_peer` at `1337-1346`) with `is_local_console_peer(&stream)` so `sbm-ui` can invoke `InternalInstall`.
     - `sbm-recovery-ui` writes screenshots and readiness inside `/run/sbm/ui/` (`/run/sbm/ui/screen.qoi` and `/run/sbm/ui/ready`); update `sbm-cored/src/remote_screen.rs:17` (`SCREEN_QOI_PATH = "/run/sbm/ui/screen.qoi"`) and `build-alpine-core.py:1339` to match.
     - Shared runtime files read by `sbm-recovery-ui` (`/run/sbm/remote-input.jsonl`, `/run/sbm/screen-client.ts`, `/run/sbm/install-progress`, `/run/sbm/{wifi-debug,wpa_supplicant,cored,init}.log`) are created `0640 root:sbm` (readable by `sbm-ui`).
     - `sbm-recovery-ui` never writes `/dev/kmsg` directly (stderr -> `/run/sbm/recovery-ui.log`) and delegates Wi-Fi (`WifiScan`, `WifiConnect { ssid, psk, hidden }`), `InstallDesktop`, and `SetFbconBound` to `sbm-cored` over `/run/sbm/cored.sock`.
   - **Local Root Shell (`ExitCode::from(77)`):** `F2` (gated strictly on local evdev input, never `RemoteKey`) causes `sbm-recovery-ui` to exit with code `77`; PID-1 supervisor spawns `/bin/busybox setsid -c /bin/sh -i </dev/tty1 >/dev/tty1 2>&1` as root and respawns `sbm-recovery-ui` when the shell exits (§7.1).
   - **SSH Privilege Boundary:**
     - `lan_ota::render_lan_sshd_dropin` (`lan_ota.rs:541`) defaults to **`PermitRootLogin no`** and **`AllowUsers sbm`** (diagnostic SSH as non-root `sbm` `uid=1000` gated by `ForceCommand /usr/bin/sbm-ctl ssh-gate`), with explicit `PidFile /run/sshd.pid` in `build-alpine-core.py:1186-1197` / `lan_ota.rs:618`.
     - Add `#[serde(default)] pub allow_root_ssh: bool` to `RemoteProvisionConfig` (`lan_ota.rs:86-105`, unconditionally ignored when `SBM_PRODUCTION_TRUST=1`), and update `lan_ota.rs:151` (`allowed_users`) to `vec!["sbm"]` (appending `"root"` only if `allow_root_ssh && !production_trust`).
     - Update all 5 hardcoded `"root"` SSH callers/hints across the codebase to `"sbm"` (`install/crates/sbm-manager-cli/src/remote.rs:454`, `install/crates/sbm-manager-cli/src/main.rs:328`, `install/crates/sbm-manager/src/main.rs:2055`, `sbm-core/crates/sbm-recovery-ui/src/ssh_panel.rs:108, 648`, `sbm-core/scripts/build-alpine-core.py:1419`).
   - **Honest residual limit:** Because `sbm-cored` and `sbm-live` require root capabilities (`CAP_SYS_ADMIN` for disk/ESP operations), a code-execution compromise inside a *signed* `cored` binary still has root privileges in RAM until reboot; similarly, if a developer explicitly opts into `allow_root_ssh: true` on a `SBM_PRODUCTION_TRUST=0` stick, root SSH inherently holds full kernel authority over the host.

### 3.3 Shared Mutable User Preferences (`EFI/sbm/state/appearance.json`)

User appearance preferences are non-executable data separated from signed executable components:
- **Canonical path:** `\EFI\sbm\state\appearance.json` on the resolved boot ESP (schema in Appendix A.4, max `4 KiB`, `#[serde(deny_unknown_fields)]`).
- **Precedence:**
  1. `\EFI\sbm\state\appearance.json` (if present, valid, ≤ 4 KiB) overrides `dark`/`high_contrast`/`tinted`.
  2. Verified `\EFI\sbm\bundle.json` (`default_theme`, `color_tint`) supplies initial defaults when `appearance.json` is absent.
  3. Hardcoded default: `{ dark: true, high_contrast: false, tinted: false }`.
- **Sync behavior & Removal of Direct ESP Reads:**
  - In `sbm-uefi`: toggling theme (`dark`/`light`) or tint (`g` / button) writes `\EFI\sbm\state\appearance.json` via `persist::atomic_write` (best-effort; read-only media falls back silently to in-memory).
  - In `sbm-recovery-ui`: delete direct ESP `bundle.json` reads (`sbm-recovery-ui/src/theme.rs:61-80`) and retire plain-text `/run/sbm/appearance` in BOTH `sbm-recovery-ui/src/theme.rs:36-92` AND `sbm-cored/src/remote_screen.rs:40-45`. Instead, `sbm-cored` owns `/run/sbm/appearance.json` (`0644 root:sbm`, populated at startup from resolved boot ESP `appearance.json` -> verified `bundle.json` -> default), exposes it in `SystemSnapshot`, and on `ClientRequest::SetAppearance` atomically updates `/run/sbm/appearance.json` AND `\EFI\sbm\state\appearance.json` (serialized under `/run/sbm/boot-esp.lock`; ESP write skipped in `ram-only` profile).
  - Both `sbm-uefi` and `sbm-recovery-ui` read the exact same file on startup, so light/dark and color/mono toggles persist seamlessly across UEFI ↔ Recovery Linux reboots.

---

## 4. Cryptographic Design, Signing Profile & Trust Model

### 4.1 Key Scopes & Trust Anchors

| Scope | Wire String | Public Key Location | Private Key Location | Allowed Media | UI Indicator |
|---|---|---|---|---|---|
| `Release` | `"release"` | Compiled into `sbm-uefi` (`sbm-boot::trust`) AND `/usr/lib/sbm/trust/release-keys.json` in read-only `dm-verity` SquashFS | Offline release signing ceremony / CI KMS (never on target or dev laptop) | All builds | Standard verified status |
| `Dev` | `"dev"` | Provisioned at `\EFI\sbm\trust\dev-keys.json` by `SBM Manager` / `sbm-manager-cli` at flash time, OR enrolled via **local physical console** in Recovery Linux | Developer host ONLY (`0600` under `SBM-Manager/signing-keys/<label>.ed25519.json`, NEVER written to USB/SSD) | **ONLY** builds with `SBM_PRODUCTION_TRUST=0` | Persistent amber `DEV-SIGNED` pill in both UEFI & Recovery Linux headers |

#### Strict Trust Rules (Fail-Closed)
1. **Full 256-Bit `key_id`:** `key_id` MUST equal `"sha256:"` + all **64 lowercase hex characters** of `SHA-256(raw_32_byte_ed25519_pubkey)`. Verifiers recompute `key_id` from `public_key_ed25519_hex` and reject mismatches.
2. **Zero Production Bypass:** When `SBM_PRODUCTION_TRUST=1` (Linux) or Cargo feature `production-trust` (UEFI) is set, `\EFI\sbm\trust\dev-keys.json` is **unconditionally ignored**. There is NO runtime unlock flag, EFI variable, or ESP toggle to override production lockdown.
3. **Strict Scope Isolation:** Keys in `release-keys.json` verify ONLY `key_scope == "release"`. Keys in `dev-keys.json` verify ONLY `key_scope == "dev"`.
4. **No Remote Key Enrollment:** There is **NO** HTTP endpoint to add, modify, or remove keys in `dev-keys.json`. Enrollment inside Recovery Linux is strictly local-only (enforced server-side via `SO_PEERCRED` checking `uid == 990 (sbm-ui)` or local root TTY without `sshd` — see Appendix B.1 — and local evdev mouse click confirmation).
5. **Revocation Precedence:** Any `key_id` listed in embedded `release-keys.json::revoked_key_ids` is rejected unconditionally across all scopes.
6. **Per-Key Component Restriction:** Every key lists `allowed_components: Vec<ComponentId>`. Verification MUST assert `key.allowed_components.contains(&manifest.component)`.
7. **Anchoring Dev Trust & Honest Threat Boundary:**
   - Because `\EFI\sbm\trust\dev-keys.json` lives on the FAT32 ESP, on `SBM_PRODUCTION_TRUST=0` media an attacker with root/Admin on an installed OS (T8) or physical evil-maid access (T10) could overwrite `dev-keys.json` if unanchored.
   - **Mitigation 1 (Secure Boot Gate):** On `SBM_PRODUCTION_TRUST=0` builds, `dev`-scoped **UEFI** binaries (`uefi-boot`, `uefi-ui`) remain subject to firmware Secure Boot when `SecureBoot == 1`.
   - **Mitigation 2 (TPM 2.0 Digest Pinning, Phase 2 / When TPM Present):** When a TPM 2.0 is available and the user locally approves `dev-keys.json`, SBM pins `SHA-256(dev-keys.json)` in a dedicated TPM NV index; if `dev-keys.json` changes on disk without matching the pinned digest, boot-time verification refuses dev components and displays a prominent local tamper warning until re-approved physically.
   - **Honest Limit (§10):** Without TPM pinning (or on machines without TPM 2.0), `SBM_PRODUCTION_TRUST=0` media trades off T8 ESP-tamper resistance for fast local development. Production security requires `SBM_PRODUCTION_TRUST=1` builds (embedded release keys only; zero trust roots on the FAT32 ESP).

### 4.2 Component Manifest Schema (`ComponentManifest`, `schema_version: "1.0"`)

Leaf enums (`ComponentArch`, `ComponentId`, `PayloadFormat`, `KeyScope`) and new `SbmErrorCode` variants live in **`sbm-common/crates/sbm-types`** (`#![no_std]` + `alloc`). `ComponentManifest` and all wire/storage schemas (`TrustKeySet`, `ComponentLedger`, `ComponentQuarantine`, `AppearanceConfig`, `UefiUiBootState`, `UefiTrialMeta`, `BackingDiskIdentity`, `RuntimeComponentState`) live in **`sbm-common/crates/sbm-protocol`** alongside `ProtocolVersion`, `CommandEnvelope`, `BootPolicy`, and `RecoveryManifest` (preserving a clean acyclic crate DAG: `sbm-types` -> `sbm-protocol` -> `sbm-verify`):

```rust
// In sbm-common/crates/sbm-types:
#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum ComponentArch {
    X86_64,
    Aarch64,
    Any,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "kebab-case")]
pub enum ComponentId {
    UefiBoot,
    UefiUi,
    UefiBundle,
    UefiLogo,
    RecoveryUi,
    Cored,
    Ctl,
    Installer,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum PayloadFormat {
    PeEfi,
    JsonBundle,
    QoiImage,
    ElfStaticMusl,
}

#[derive(Debug, Clone, Copy, PartialEq, Eq, Serialize, Deserialize)]
#[serde(rename_all = "snake_case")]
pub enum KeyScope {
    Release,
    Dev,
}

// In sbm-common/crates/sbm-protocol (uses sbm_types::* + crate::ProtocolVersion):
#[derive(Debug, Clone, PartialEq, Eq, Serialize, Deserialize)]
#[serde(deny_unknown_fields)]
pub struct ComponentManifest {
    pub schema_version: String,              // MUST be "1.0"
    pub component: ComponentId,
    pub arch: ComponentArch,
    pub version: String,                     // 1..=64 printable ASCII
    pub build_id: String,                    // 1..=64 ASCII [A-Za-z0-9._-]
    pub security_epoch: u32,                 // >= base OS epoch for this component
    pub sequence: u64,                       // >= 1; monotonic per ledger key
    pub payload_format: PayloadFormat,       // MUST match component.expected_format()
    pub payload_size: u64,                   // 1..=component.max_bytes()
    pub payload_sha256: String,              // 64 lowercase hex chars
    pub min_base_abi: u32,                   // >= 1
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub max_base_abi: Option<u32>,           // If Some(m), m >= min_base_abi
    pub ipc_protocol_min: ProtocolVersion,   // { "major": u16, "minor": u16 }
    pub ipc_protocol_max: ProtocolVersion,   // >= ipc_protocol_min
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub asset_name: Option<String>,          // Required iff component == UefiLogo; forbidden otherwise
    pub key_scope: KeyScope,
    pub key_id: String,                      // "sha256:<64 lowercase hex>"
    pub issued_at_unix: i64,                 // MUST be > 0
    #[serde(default, skip_serializing_if = "Option::is_none")]
    pub expires_at_unix: Option<i64>,        // If Some(e), MUST be > issued_at_unix
    pub signature_ed25519_hex: String,       // 128 lowercase hex chars (64-byte Ed25519 sig)
}
```

### 4.3 Component Signing Profile v1 & Strict Parsing (Normative)

1. **Domain Separator:** `pub const COMPONENT_SIGNING_DOMAIN_V1: &[u8] = b"sbm-comp-v1\0";`
2. **Preimage:** `COMPONENT_SIGNING_DOMAIN_V1 || canonical_json` produced by `sbm_protocol::component_signing_preimage(&manifest) -> Vec<u8>` via a dedicated `SignableComponent<'a>` mirror struct in `sbm-protocol/src/canonical.rs`. Because existing `canonical.rs:162` serializes `Option::None` as `null` unless annotated, `SignableComponent<'a>` MUST carry `#[serde(skip_serializing_if = "Option::is_none")]` on `max_base_abi`, `asset_name`, and `expires_at_unix`.
3. **Field Order:** Exact struct field declaration order in §4.2 excluding `signature_ed25519_hex`, omitting any `Option::None` field. Nested `ProtocolVersion` serializes as `{"major":<u16>,"minor":<u16>}`. No insignificant whitespace. Standard JSON string escaping.
   - Example canonical preimage (prefix `sbm-comp-v1\0` shown as `\0`):
     ```text
     sbm-comp-v1\0{"schema_version":"1.0","component":"recovery-ui","arch":"x86_64","version":"26.11.28-dev.1","build_id":"dev-a1b2c3d4-1795900123","security_epoch":1,"sequence":1,"payload_format":"elf_static_musl","payload_size":1652696,"payload_sha256":"ca1e...","min_base_abi":1,"ipc_protocol_min":{"major":1,"minor":0},"ipc_protocol_max":{"major":1,"minor":0},"key_scope":"dev","key_id":"sha256:9f86...","issued_at_unix":1795900123}
     ```
4. **Strict Single JSON Parser (`sbm_verify::parse_strict_json`):**
   - ALL verifiers (`sbm-uefi`, `sbm-component-boot`, `sbm-cored`, `sbm-live`, `sbm-manager-cli`) MUST parse security-relevant JSON through `sbm_verify::parse_strict_json::<T>(bytes, max_bytes)`:
     1. Reject if `bytes.len() > max_bytes` (prevents UEFI/recovery OOM).
     2. Run a `#![no_std]` zero-`unsafe` **strict JSON token pre-scanner** (max nesting depth `16`) that unescapes object keys per RFC 8259 and tracks seen keys in a `BTreeSet<String>` per active object frame — **rejecting ANY duplicate object key** (closing the gap where `serde_json` silently overwrites duplicate keys inside `BTreeMap`/`Value` such as `ledger.json.entries`).
     3. Deserialize via `serde_json::from_slice` into a `#[serde(deny_unknown_fields)]` target type.
   - Hand-rolled substring extractors (like `sbm-uefi/crates/sbm-app/src/dashboard.rs:611`) are **forbidden** for any security-relevant file (`*.sig.json`, `dev-keys.json`, `ledger.json`, `quarantine.json`, `bundle.json`, `appearance.json`, `*.trial.meta.json`).
5. **Single Mandatory Verification Entrypoint (`sbm_verify::verify_component`):**
   Every verifier calls one function that checks ALL of the following in strict fail-closed order:
   1. `schema_version == "1.0"`, `component == expected_component`, `arch == expected_arch`, `payload_format == component.expected_format()`.
   2. `asset_name` matches `^[a-z0-9][a-z0-9_-]{0,63}$` (iff `UefiLogo`; `None` otherwise) and equals `expected_asset_name`.
   3. `payload_size` in `1..=component.max_bytes()`, `payload_sha256` valid 64 lowercase hex, `issued_at_unix > 0`, `expires_at_unix` (if `Some`) `> issued_at_unix`, `sequence >= 1`.
   4. `security_epoch >= base_epoch(component)`, `min_base_abi <= base_abi`, `max_base_abi.is_none_or(|m| base_abi <= m && m >= min_base_abi)`.
   5. Trust lookup: reject if `key_scope == Dev && production_trust`; reject if `key_id` in embedded `revoked_key_ids`; find key in scope-matching `TrustKeySet`; recompute `SHA-256(pubkey) == key_id`; assert `key.allowed_components.contains(&component)`.
   6. Expiration check (both `key.expires_at_unix` AND `manifest.expires_at_unix`):
      - Clock plausibility floor: `min_plausible_unix = base_build_unix.saturating_sub(86_400)` (24-hour tolerance for minor BIOS RTC timezone/drift skew while still catching 1970/2000 CMOS resets).
      - If **either** expiration is `Some(exp)`: **fail closed** if `now_unix < min_plausible_unix` OR `now_unix > exp`.
      - Clockless operation (`now_unix < min_plausible_unix`) is allowed **ONLY** when both `key.expires_at_unix` and `manifest.expires_at_unix` are `None` (governed by `security_epoch` + `revoked_key_ids`).
   7. **Ed25519 `verify_strict(&preimage, &sig)`** (run BEFORE allocating/reading payload on HTTP uploads!).
   8. Payload verification (once payload bytes are in RAM): `actual_len == manifest.payload_size`, `SHA-256(payload) == manifest.payload_sha256`, and structural validator (§4.4) passes.

### 4.4 Unified Structural Payload Validators (in `sbm-verify`)

1. **`PeEfi` (`uefi-boot`, `uefi-ui`):**
   - Unified with `sbm-uefi/crates/sbm-boot/src/pe.rs::efi_application_machine` (eliminating `lan_ota.rs:1097`'s fail-open `_ => machine` bug).
   - Require `MZ` header, bounded `e_lfanew`, `PE\0\0`, exact `Machine` (`0x8664` for `x86_64`, `0xAA64` for `aarch64`; reject all others), `OptionalHeader.Magic == 0x20b` (PE32+), `Subsystem == 10` (`IMAGE_SUBSYSTEM_EFI_APPLICATION`), valid section table bounds within `payload.len()`.
   - Helper `pe_has_authenticode_sig(bytes) -> bool`: checks PE32+ DataDirectory index 4 (`IMAGE_DIRECTORY_ENTRY_SECURITY`) has non-zero offset + non-zero size lying strictly inside `bytes.len()`.
2. **`ElfStaticMusl` (`recovery-ui`, `cored`, `ctl`, `installer`):**
   - Magic `\x7fELF`, ELF64 (`EI_CLASS = 2`), little-endian (`EI_DATA = 1`), `e_type` ∈ `{ET_EXEC (2), ET_DYN (3)}`, exact `e_machine` (`EM_X86_64 = 62` or `EM_AARCH64 = 183`), `e_entry != 0`.
   - Checked bounds on program header table: `e_phoff + e_phnum * e_phentsize <= payload.len()` and `e_phentsize >= 56`.
   - Require at least one executable `PT_LOAD` (`p_flags & PF_X != 0`).
   - **Forbid `PT_INTERP`** AND scan any `PT_DYNAMIC` entries to **forbid `DT_NEEDED`** (ensuring truly static musl binaries).
3. **`JsonBundle` (`uefi-bundle`):**
   - Valid strict UTF-8 JSON matching `UiBundleConfig` (`#[serde(deny_unknown_fields)]`, no duplicate keys); **`custom_ui_efi` field is FORBIDDEN** (rejected with `invalid_schema`).
4. **`QoiImage` (`uefi-logo`):**
   - Length `22..=262_144`, magic `qoif`, `1 <= width <= 1024`, `1 <= height <= 1024`, `channels` ∈ `{3, 4}`, `colorspace` ∈ `{0, 1}`, and exact 8-byte QOI end marker `[0,0,0,0,0,0,0,1]` at tail.

### 4.5 Anti-Rollback (Split Ledgers + `pinned_override` + Cross-Scope `.prev`), IPC & Precedence

1. **Directory-Scoped Ledgers (Preventing Overflow & Multi-Arch Split-Brain):**
   - **`EFI/sbm/components/common/ledger.json`** (compact JSON via `serde_json::to_vec`, max **`64 KiB`**): governs `arch == "any"` components (`uefi-bundle`, `uefi-logo`, up to 32 logos + 1 bundle across both scopes).
   - **`EFI/sbm/components/<arch>/ledger.json`** (compact JSON, max **`16 KiB`**): governs arch-specific components (`uefi-boot`, `uefi-ui`, `recovery-ui`, `cored`, `ctl`, `installer` — ≤ 6 slots × 2 scopes = ≤ 12 entries, < 6 KiB).
   - Before writing an updated ledger, `sbm-cored` asserts serialized length `<= cap` (failing closed with HTTP `507 Insufficient Storage` / `insufficient_esp_space` rather than ever writing an oversized ledger).
2. **Separated Watermarks (`entries`) & Slot Pointers (`slots`):**
   - `entries` is keyed by **`"<slot_key>:<key_scope>"`** (where `slot_key` is `"<component>"` or `"uefi-logo/<asset_name>"`, NEVER `key_id`): stores `{ highest_sequence, pinned_override }` where `pinned_override: Option<{ build_id, payload_sha256, sequence }>`.
   - `slots` is keyed by **`"<slot_key>"`**: stores `{ active_key_scope, active_build_id, prev_ref: Option<{ key_scope, build_id, payload_sha256 }> }`. Keeping `prev_ref` with its exact `key_scope` guarantees that deploying a `release` build over an active `dev` build (or vice versa) still verifies `.prev` cleanly on crash-loop fallback!
3. **Monotonic Sequence & `pinned_override` Rules (Zero Cross-Scope Leaks):**
   - **Normal deploy:**
     - `deploy(ram)` requires `manifest.sequence >= highest_sequence` (allowing rapid re-tests of an already-signed `.sbmc` artifact; fresh `sbm-manager-cli` deploys default `--sequence` to `max(now_unix, target_highest_sequence + 1)` so `promote` always succeeds cleanly).
     - `deploy(trial)` ALWAYS requires **strictly `manifest.sequence > highest_sequence`** (`allow_downgrade` is **forbidden** on `deploy(trial)` — to trial an older binary on a dev stick, simply re-sign it with the default monotonic sequence, keeping boot-time trial verification clean with zero trial-override ledger state!).
     - `deploy(storage)` and `promote` require **strictly `manifest.sequence > highest_sequence`** (unless `dev` + `allow_downgrade=true` on `SBM_PRODUCTION_TRUST=0`). On normal `storage`/`promote` commit: update `highest_sequence = manifest.sequence`, update `slots[slot_key]`, and **clear `pinned_override = None` across BOTH `<slot_key>:dev` AND `<slot_key>:release`**!
   - **Intentional rollback (`rollback(to=prev)`) or `dev`-only `--allow-downgrade` (`SBM_PRODUCTION_TRUST=0` ONLY, NEVER `Release` keys):** keeps `highest_sequence` intact (never lowering the monotonic watermark!), clears `pinned_override = None` on the opposite scope, and sets `pinned_override = Some({ build_id, payload_sha256, sequence })` on `entries["<slot_key>:<installed_scope>"]` for the exact installed payload.
   - **Boot-time acceptance (enforced by BOTH `sbm-component-boot` AND `sbm-uefi`):**
     - Active slot passes anti-rollback iff:
       1. When `slots[slot_key]` is present, `manifest.key_scope == slots[slot_key].active_key_scope` (preventing stale cross-scope overrides), AND
       2. `manifest.sequence >= entry.highest_sequence` **OR** `(manifest.build_id, manifest.payload_sha256, manifest.sequence) == entry.pinned_override` (still unconditionally enforcing `security_epoch >= base_epoch(component)` and `revoked_key_ids`).
     - Fallback `.prev` slot passes iff `slots[slot_key].prev_ref == Some({ key_scope, build_id, payload_sha256 })` AND `security_epoch >= base_epoch(component)`.
   - **`ledger.json` is NEVER wiped by remote `POST /v1/components/reset`!** Only a local physical console factory reset clears `ledger.json`.
4. **Base-OS Upgrade Precedence:**
   - When Full OTA upgrades the base OS to a higher `SBM_BASE_EPOCH_<COMPONENT>` or incompatible `SBM_BASE_ABI`, older components fail §4.3 step 4 at boot, are skipped cleanly (base binary runs), and are reported as `superseded` in `state.json`.
5. **Pairwise IPC & Installer Compatibility Checks:**
   - All Linux IPC structs in `sbm-runtime/src/ipc.rs` MUST follow strict additive evolution: newly added fields carry `#[serde(default)]`, existing fields are never renamed/removed within a major `ProtocolVersion`, and `ClientRequest::Hello` / `ClientResponse::Hello` enables runtime negotiation.
   - In `install/crates/sbm-live/src/live.rs:35-71`, **inline `InstallOptions`'s 4 fields** (`esp`, `new_esp`, `placement`, `expected_partition_table_sha256`) directly into `Request::Prepare` (removing `#[serde(flatten)]`, which `serde` forbids alongside `deny_unknown_fields`), then apply `#[serde(deny_unknown_fields)]` to `Request` and `Placement` with `#[serde(default)]` on additive fields (`carry_dev_components`, `dev_components_ack`), governed by `installer`'s `ipc_protocol_min/max`.
   - Both `sbm-component-boot` (at boot) and `sbm-cored` (on deploy) compute `negotiate_protocol(cored_range, peer_range)` for every active peer (`recovery-ui`, `ctl`, `installer`):
     - At boot: incompatible peers fall back to `base` (`incompatible_ipc` in `state.json`).
     - At deploy time: incompatible single-component deploys return HTTP `409 Conflict` (`incompatible_protocol_version`) unless peers are reset first.

---

## 5. Strict Boot-ESP Identity, Storage Layout & Crash-Safe FAT32 Commits

### 5.1 Stable Boot-Medium Identity (Fixing `/dev/sdX`, Dual-ESP & Legacy Fallbacks)

1. **Initrd Identity Capture (`build-alpine-core.py` `/init`):**
   - Immediately after locating `ROOT_DEV` and `VERITY_DEV` (BEFORE `toram=always` replaces them with `/dev/loop*`), initrd captures the parent disk's **GPT Disk GUID** (LBA 1 bytes `56..72`), `root_partuuid` (`ROOT_UUID`), and `verity_partuuid` (`VERITY_UUID`), writing `/run/sbm/backing-disk-identity.json` (`0644`, schema in Appendix A.7). Never rely on volatile `/dev/sdX` names!
2. **Strict Boot-ESP Resolution (Spec 03 §8) & Deletion of Legacy Fallbacks:**
   - **DELETE** `try_mount_sbm_labeled_esp()` and `/run/sbm/boot-efi` from BOTH `sbm-cored/src/lan_ota.rs:259-281, 1549-1615` AND `sbm-cored/src/lib.rs:46, 186, 789, 805` (`BOOT_EFI_MOUNT` / `boot_efi_mount()`). ALL ESP accesses resolve strictly as follows:
     1. Read `/run/sbm/backing-disk-identity.json` -> match the physical block device whose GPT Disk GUID == `gpt_disk_guid` AND containing partition `root_partuuid` (rejecting swapped USBs in `toram=always` mode immediately!).
     2. Read `LoaderDevicePartUUID` from `/sys/firmware/efi/efivars/LoaderDevicePartUUID-4a67b082-0a4c-41cf-b6c7-440b29bb8c4f` (skipping the 4-byte `efivarfs` attribute prefix).
     3. Locate the partition on that exact disk with `PARTUUID == LoaderDevicePartUUID`, `fstype == vfat`, and GPT type GUID `C12A7328-F81F-11D2-BA4B-00A0C93EC93B` (unambiguously handles dual-ESP Full-OTA USBs).
     4. **Fallback when `LoaderDevicePartUUID` is absent** (direct QEMU `-kernel` dev boot): accept ONLY if the matched disk has **exactly one** GPT ESP partition (never scanning other disks!).
     5. Bound wait up to 3s at boot for udev/mdev block node settlement. On ambiguity or failure: fail closed (zero storage components loaded, run immutable `base` binaries, record `boot_esp_unresolved`).
3. **Single Canonical Mountpoint & Lock (`/efi` + `/run/sbm/boot-esp.lock`):**
   - `sbm-component-boot boot` mounts the boot ESP temporarily at `/run/sbm/boot-esp-ro` (`MS_RDONLY | MS_NOEXEC | MS_NOSUID | MS_NODEV`) before `sbm-cored` starts, verifies components into RAM, checks `EFI/sbm/remote.json` to emit `/run/sbm/lan-active` (if `lan_enabled == true`), and **unmounts `/run/sbm/boot-esp-ro` before `sbm-cored` spawns**.
   - Once `sbm-cored` starts, `/efi` is the single canonical RW mountpoint (required by `sbm-live::usb_source()` at `live.rs:301-320`).
   - ALL runtime ESP accesses — `sbm-cored` component deploys, `WifiConnect` (`EFI/sbm/wifi.json`), `SetAppearance` (`EFI/sbm/state/appearance.json`), `lan_ota::spawn_persistent_boot_logger`, `sbm-live`, and `sbm-component-boot rollback-crash` — serialize on **`flock(/run/sbm/boot-esp.lock)`** and reuse `/efi` if already mounted (checked via `/proc/self/mountinfo`), NEVER creating duplicate VFAT mounts!

### 5.2 Boot ESP Directory Layout & Headroom

*(Canonical lowercase `EFI/sbm/...`; resolved case-insensitively on FAT32 and test fixtures.)*

```text
<BOOT_ESP>/
└── EFI/
    ├── BOOT/
    │   ├── BOOTX64.EFI                      # Active uefi-boot (standard USB)
    │   └── BOOTX64.EFI.prev
    └── sbm/
        ├── sbm-x86_64.efi                   # Active uefi-boot (internal SSD / full-OTA USB)
        ├── sbm-x86_64.efi.prev
        ├── bundle.json                      # Active uefi-bundle (verified via uefi-bundle.sig.json)
        ├── bundle.json.prev
        ├── cache/
        │   └── logos/
        │       ├── <asset>.qoi              # Active uefi-logo (<=32 assets; verified via logos/<asset>.sig.json)
        │       └── <asset>.qoi.prev
        ├── trust/
        │   └── dev-keys.json                # Opt-in dev pubkeys (ignored if SBM_PRODUCTION_TRUST=1)
        ├── state/
        │   └── appearance.json              # Shared light/dark/tint/high_contrast preference
        └── components/
            ├── common/                      # arch == "any" components
            │   ├── ledger.json              # Compact JSON (<=64 KiB) for uefi-bundle & uefi-logo
            │   ├── uefi-bundle.sig.json
            │   ├── uefi-bundle.prev.sig.json
            │   └── logos/
            │       ├── <asset>.sig.json
            │       └── <asset>.prev.sig.json
            └── x86_64/                      # Or aarch64/
                ├── ledger.json              # Compact JSON (<=16 KiB) for arch-specific components
                ├── quarantine.json          # Bounded (<=16 KiB, <=64 entries) crash-loop quarantine
                ├── recovery-ui.bin / recovery-ui.sig.json (+ .prev.bin / .prev.sig.json)
                ├── cored.bin / cored.sig.json (+ .prev.bin / .prev.sig.json)
                ├── ctl.bin / ctl.sig.json (+ .prev.bin / .prev.sig.json)
                ├── installer.bin / installer.sig.json (+ .prev.bin / .prev.sig.json)
                ├── uefi-boot.sig.json / uefi-boot.prev.sig.json
                ├── uefi-boot.trial.efi / uefi-boot.trial.sig.json / uefi-boot.trial.meta.json
                ├── uefi-ui.efi / uefi-ui.sig.json (+ .prev.efi / .prev.sig.json)
                ├── uefi-ui.trial.efi / uefi-ui.trial.sig.json / uefi-ui.trial.meta.json
                ├── uefi-ui.trial.armed      # Single-boot marker (deleted+flushed BEFORE StartImage)
                └── uefi-ui.boot-state.json  # Bounded crash-loop retry counter (read via read_durable_bounded)
```

- **Standalone ESP Sizing:** Update `sbm-core/scripts/build-alpine-core.py:2067` from `max(48, ... + 16)` to **`max(96, (uki_size * 2) // MiB + 64)`** so standalone images always have ≥ 64 MiB free for signed components + `.prev` backups.
- **Headroom Guardrail:** Before any `storage` or `trial` write, check `rustix::fs::statvfs(&esp_dir_fd)` and require `free_bytes >= payload_size.checked_mul(2).and_then(|n| n.checked_add(8 * MIB))` (returning HTTP `507 Insufficient Storage` if insufficient). For `uefi-logo`, also enforce `existing_logo_count < 32` when introducing a new `asset_name` (returning `409 Conflict` / `too_many_logo_assets`).

### 5.3 Crash-Safe Two-Phase FAT32 Commit Protocol

Because FAT32 is non-journaled, every persistent write uses string suffix concatenation (`format!("{path}.tmp")`, **never** `Path::with_extension`):

1. **Verify everything in RAM first** (§4.3 + §4.4 + §4.5). Never write unverified bytes to ESP.
2. **Atomic `.prev` backup:** Only if the current active files exist AND pass verification (so a corrupt active slot never clobbers a known-good `.prev`!):
   - Copy active payload -> `<prev_payload>.tmp` (`sync_all`) -> rename to `<prev_payload>`.
   - Copy active manifest -> `<prev_manifest>.tmp` (`sync_all`) -> rename to `<prev_manifest>`.
   - `fsync` parent dir FD.
3. **Stage new payload & manifest:**
   - Write `<manifest>.tmp` -> `sync_all()` -> rename to `<manifest>.new`.
   - Write `<payload>.tmp` -> `sync_all()`.
   - `fsync` parent dir FD.
4. **Commit:**
   - Rename `<payload>.tmp` -> `<payload>` (dir `fsync`).
   - Rename `<manifest>.new` -> `<manifest>` (dir `fsync`).
   - Write `ledger.json.tmp` (compact JSON, asserting `<= cap`) -> `sync_all()` -> rename to `ledger.json` (dir `fsync`).
   - Call targeted **`rustix::fs::syncfs(&esp_dir_fd)`** (never global `sync`, which can hang on unrelated dead USB drives!).
5. **Interrupted-Commit Reconciliation (Closes `uefi-boot` Power-Cut Split-Brain):**
   - If power fails between the `<payload>` rename and the `<manifest>.new` -> `<manifest>` rename, on next boot `sbm-component-boot`, `sbm-uefi`, and `sbm-live` check if `<manifest>.new` exists, passes full Ed25519 verification, AND its `payload_sha256` matches `SHA-256(<payload>)`:
     - If YES: complete the commit (`<manifest>.new` -> `<manifest>` when RW, or accept it as the active verified manifest when RO).
     - If NO: discard stale `<manifest>.new` / `*.tmp` and verify `<payload>` against `<manifest>` (falling back to `.prev` or `base` on mismatch).

---

## 6. Deployment Modes, Boot Verification & UEFI Trial Safety

### 6.1 Deploy Mode Matrix (Zero Silent Storage Writes)

| Deploy Mode | Linux (`recovery-ui`, `cored`, `ctl`, `installer`) | UEFI Executable (`uefi-boot`, `uefi-ui`) | UEFI Data (`uefi-bundle`, `uefi-logo`) | Survives Reboot? |
|---|---|---|---|---|
| `ram` | Verify in RAM -> `/run/sbm/components/verified/<id>.<gen>` (`0555`) + cache manifest at `/run/sbm/components/ram/<id>.sig.json` (`0600`) -> RO bind-mount -> live reload. **Zero ESP writes.** | **Rejected (`400 Bad Request`):** *"UEFI components execute before Linux RAM exists; use `--to trial` for one-shot safe testing or `--to storage` to persist."* | **Rejected (`400 Bad Request`):** *"Use `--to storage` (with `.prev` rollback)."* | **No** |
| `trial` | **Rejected (`400 Bad Request`):** *"Use `--to ram` for ephemeral Linux testing."* | Verify in RAM -> BitLocker & Secure Boot gates -> write `*.trial.efi` + `.trial.sig.json` + `.trial.meta.json` (random 32-byte `trial_nonce`) -> arm 1-shot boot (§6.3). Never modifies active binary. | **Rejected (`400 Bad Request`):** *"Use `--to storage`."* | **1 boot only** (auto-reverts unless promoted) |
| `storage` | Verify in RAM -> two-phase ESP write (§5.3) -> copy to `/run/sbm/components/verified/` (unlinking any `/run/sbm/components/ram/<id>.sig.json`) -> RO bind-mount -> live reload (unless `apply_live=false`). | Verify in RAM -> BitLocker & Secure Boot gates -> for `uefi-boot`, require prior verified `trial` (unless `--force-direct` on `dev` key with `SecureBoot == 0`) -> two-phase ESP write. | Verify in RAM -> two-phase ESP write. | **Yes** (verified on every boot) |

### 6.2 Linux Boot-Time Verification (`sbm-component-boot boot`)

`/usr/lib/sbm/sbm-component-boot` is a static musl Rust binary (`#![forbid(unsafe_code)]`, using `rustix 1.1`) stored in the read-only `dm-verity` SquashFS.

1. `/sbin/sbm-init` mounts `/proc`, `/sys`, `/dev`, `/dev/pts`, `/sys/firmware/efi/efivars`, runs `mdev -s` and starts `mdev -d`, and creates:
   - `/run/sbm` (`0750 root:sbm`),
   - `/run/sbm/components/verified` (`0755 root:root` so `sbm` `uid=1000` `ForceCommand /usr/bin/sbm-ctl ssh-gate` and `sbm-ui` `uid=990` can resolve `/proc/self/exe`),
   - `/run/sbm/components/{staged,ram}` (`0700 root:root`),
   - `/run/sbm/ui` (`0750 sbm-ui:sbm`).
2. `/sbin/sbm-init` runs `/usr/lib/sbm/sbm-component-boot boot`:
   - Resolves boot ESP strictly per §5.1. If unresolved, writes `/run/sbm/components/state.json` (`base` for all) and exits `0`.
   - Mounts boot ESP at `/run/sbm/boot-esp-ro` (`MS_RDONLY | MS_NOEXEC | MS_NOSUID | MS_NODEV`).
   - Checks `EFI/sbm/remote.json` (case-insensitive): if `lan_enabled == true` and `/run/sbm/lan-revoked` is absent, writes `/run/sbm/lan-active` (`0600 root:root`) so first-boot `sbm-cored` binds `:7483` synchronously before `cored.ready`!
   - Loads embedded `/usr/lib/sbm/trust/release-keys.json` + `/usr/lib/sbm/release`; if `SBM_PRODUCTION_TRUST=0`, loads `<esp>/EFI/sbm/trust/dev-keys.json` (≤ 16 KiB, strict JSON).
   - Loads `EFI/sbm/components/<arch>/ledger.json` (≤ 16 KiB) and `quarantine.json` (≤ 16 KiB, ≤ 64 entries).
   - For each Linux component in `[cored, ctl, recovery-ui, installer]`:
     - Resolves active manifest (including §5.3 `.new` reconciliation). Checks quarantine (`build_id` not quarantined), `ledger.json` `active_key_scope` + sequence / `pinned_override` (§4.5.3), and runs `sbm_verify::verify_component` phase 1–7 BEFORE reading payload bytes.
     - Copies payload bounded by `manifest.payload_size` directly into `/run/sbm/components/verified/<id>.0` in RAM tmpfs while computing SHA-256 (100% TOCTOU-free). Runs `ElfStaticMusl` validator on the RAM file.
     - If active fails or is quarantined: tries `<id>.prev.bin` + `<id>.prev.sig.json` through the exact same verification (matching `ledger.slots[id].prev_ref` across scopes and `security_epoch >= base_epoch`).
     - If `.prev` fails or is absent: removes temp file and leaves immutable `base` binary selected.
   - **Pairwise IPC check (§4.5.5):** Verifies `negotiate_protocol()` between selected `cored` and each selected peer (`recovery-ui`, `ctl`, `installer`); any incompatible peer falls back to `base`.
   - For each selected override: `chmod 0555`, performs Linux's mandatory two-step RO bind-mount via `rustix::mount`:
     1. `mount_bind("/run/sbm/components/verified/<id>.0", canonical_target)`
     2. `mount_remount(canonical_target, MountFlags::BIND | MountFlags::RDONLY)`
   - Unmounts `/run/sbm/boot-esp-ro` cleanly.
   - Atomically writes `/run/sbm/components/state.json` (`0644 root:sbm`).
3. `/sbin/sbm-init` closes FD 3 (`exec 3>&-`), preserves early background module/DHCP & QEMU `ttyS0` debug hooks, sends initial cursor-blank `\033[?25l` to `/dev/tty1`, and `exec`s `/usr/lib/sbm/sbm-component-boot supervise` as PID 1 (§7.1).

### 6.3 UEFI Verification, One-Shot Trial & Crash-Loop Guard (`sbm-uefi`)

#### A. Watchdog Hygiene, Compile-Time Floors, Durable Bounded Reads & Signed Assets
1. **Fix Early Watchdog Disarm (`sbm-app/src/main.rs:54`):** Remove the unconditional `boot::set_watchdog_timer(0, 0, None)` on line 2 of `main()`. Keep the 60s hardware watchdog armed across initialization, GOP setup, volume discovery, and first framebuffer blit! Disarm the watchdog ONLY:
   - once the interactive menu loop has painted its first frame and confirmed boot state (so idle users in the UEFI menu are never reset after 60s), OR
   - immediately prior to user/policy-triggered `chainload()` into an OS or Recovery Linux.
2. **Compile-Time Release Metadata & Split-Ledger Enforcement:** `sbm-app/build.rs` bakes `UEFI_BASE_ABI`, `UEFI_BASE_EPOCH_{UEFI_BOOT,UEFI_UI,UEFI_BUNDLE,UEFI_LOGO}`, and `UEFI_BUILD_UNIX`. Before accepting components, `sbm-uefi` enforces:
   - `EFI/sbm/components/<arch>/ledger.json` (≤ 16 KiB) + `quarantine.json` (≤ 16 KiB) for `uefi-ui`,
   - `EFI/sbm/components/common/ledger.json` (≤ 64 KiB) + `quarantine.json` (≤ 16 KiB) for `uefi-bundle` and `uefi-logo`.
3. **Durable Bounded Reads & Parent-Dir Flushes:**
   - Enhance `UefiVolume::write`, `UefiVolume::rename`, and `UefiVolume::remove` (`sbm-app/src/volume.rs:234-280`) to explicitly `flush()` the parent directory handle (and verify absence on `remove`).
   - Add `persist::read_durable_bounded(vol, path, max_bytes, decode)` (`sbm-boot/src/persist.rs`, using `vol.read_prefix(path, max_bytes + 1)` and rejecting `len > max_bytes`, falling back to `<path>.tmp` on `NotFound`) and mandate it for `uefi-ui.boot-state.json` and `appearance.json` (closing the `atomic_write` delete-before-rename crash window).
   - Cap ALL ESP reads in `sbm-uefi`: `4 KiB` (`appearance.json`, `boot-state.json`, `*.trial.meta.json`), `16 KiB` (manifests, `dev-keys.json`, `<arch>/ledger.json`, `quarantine.json`), `64 KiB` (`common/ledger.json`), `256 KiB` (`bundle.json`, logos), `8 MiB` (`uefi-ui`).
4. **Removal of Unsigned Paths:**
   - Delete legacy `custom_ui_efi` parsing/chainloading from `sbm-app/src/{dashboard.rs,main.rs}`.
   - Verify `\EFI\sbm\bundle.json` against `EFI/sbm/components/common/uefi-bundle.sig.json` (+ `common/ledger.json`, `quarantine.json`, §5.3 `.new` reconciliation) before parsing; fall back cleanly to built-in UI defaults on failure.
   - Verify every `\EFI\sbm\cache\logos\<asset>.qoi` against `EFI/sbm/components/common/logos/<asset>.sig.json` (+ `common/ledger.json` key `"uefi-logo/<asset>:<scope>"`, `quarantine.json`). Delete the unverified `\EFI\SBM\logos\` fallback path in `dashboard.rs:396-409`.

#### B. `uefi-ui` One-Shot Trial, `LoadOptions` Launch Contract & Crash-Loop Guard (Zero TOCTOU, Zero Recursion)
1. **Explicit `LoadOptions` Contract (Eliminating Recursion & Double-Read):**
   - Before calling `StartImage`, `uefi-boot` sets UTF-16 `LoadOptions` on the loaded image (`LoadedImage::set_load_options`, backed by a buffer that outlives `boot::start_image`, matching `sbm-app/src/chainload.rs:56`) to:
     `sbm-ui-role=<trial|active|prev>;sha256=<64hex>;build_id=<str>[;nonce=<64hex>]`
     *(Every field is validated safe ASCII: `build_id` matches `^[A-Za-z0-9._-]{1,64}$`, so `;` and `=` cannot appear.)*
   - On startup, `sbm-app` parses `LoadOptions`: if `sbm-ui-role=` is present, it **skips `uefi-ui` delegation unconditionally** (preventing infinite recursion!) and already knows its role, verified `sha256`, `build_id`, and trial `nonce` (if `trial`).
   - **Critical Isolation Rule:** When `sbm-app` is running as **`uefi-boot.trial.efi`** (§6.3.C.3), it MUST ALSO **skip `uefi-ui` delegation unconditionally** so `uefi-boot.trial.efi` validates its own GOP, volume discovery, policy, and Recovery Linux handoff and writes `SbmTrialConfirmed` (preventing an installed `uefi-ui.efi` from hijacking Linux handoff and blocking `uefi-boot` promotion!).
2. **Atomic Single-Fetch Load (`chainload_verified_buffer` in `sbm-app/src/chainload.rs`):**
   - Read `uefi-ui[.trial].efi` ONCE into a RAM `Vec<u8>` bounded by `manifest.payload_size <= 8 MiB`.
   - Run full `sbm_verify::verify_component` (asserting `manifest.component == UefiUi`, `<arch>/ledger.json`, `quarantine.json`, `PeEfi`, `verify_strict`, `SHA-256`, `actual_len == payload_size`) on that exact RAM slice.
   - Call `BS->LoadImage(BootPolicy=FALSE, ParentImageHandle, ExactFileDevicePath, buf.as_ptr(), buf.len(), &mut handle)` (UEFI Spec §7.4: executes the exact verified RAM buffer while preserving `FileDevicePath`, Secure Boot PE verification, and TPM PCR 4 measurement; on `EFI_SECURITY_VIOLATION` or error, unload any handle and never retry pathlessly).
3. **Trial Path (`uefi-ui.trial.armed`):**
   - When `deploy(uefi-ui, mode=trial, reboot=true)` runs in `sbm-cored`, set `policy.one_shot = "sbm-core:slot-a"` (matching `live/ota.rs:365`) so trial `uefi-ui` boots straight back into Recovery Linux instead of falling through to Windows/default OS!
   - If `uefi-ui.trial.armed` exists:
     1. **Delete `uefi-ui.trial.armed` + flush parent dir FIRST.** If deletion returns ANY error (e.g. `EFI_WRITE_PROTECTED`), **abort trial launch** and fall through to built-in UI immediately!
     2. Read & verify `uefi-ui.trial.sig.json` + `uefi-ui.trial.efi` in RAM (requiring `manifest.sequence > ledger.highest_sequence`), and read `uefi-ui.trial.meta.json` (`trial_nonce`, asserting `trial_sha256 == manifest.payload_sha256` and `meta.build_id == manifest.build_id`).
     3. Arm 60s hardware watchdog: `boot::set_watchdog_timer(60, 0x10001, Some(cstr16!("sbm-uefi-ui-trial")))`.
     4. Set `LoadOptions` (`sbm-ui-role=trial;sha256=<sha256>;build_id=<build_id>;nonce=<trial_nonce>`) and execute `chainload_verified_buffer`. On synchronous return/error: disarm watchdog, write `uefi-ui.trial.failed` (with `sha256` & status), and fall through to active/built-in UI.
     5. Inside trial `uefi-ui`: after GOP init, volume discovery, and first framebuffer blit — and **strictly BEFORE** `main.rs:440` invokes `boot_entry()` on `countdown_ms == Some(0)` or user launch — write volatile EFI runtime variable **`SbmUiTrialConfirmed`** under `sbm_vendor()` (`d8f4a21c-7b6e-4c91-9e32-8a5c1f0e3b40`, attributes `BOOTSERVICE_ACCESS | RUNTIME_ACCESS`, NOT `NON_VOLATILE`) containing `{"schema_version":"1.0","trial_sha256":"<sha256>","build_id":"<build_id>","trial_nonce":"<nonce>"}` (values read directly from `LoadOptions`), then disarm the watchdog once the interactive loop is running (or immediately pre-chainload).
4. **Persistent Path (`uefi-ui.efi` + `uefi-ui.boot-state.json`):**
   - Read `EFI/sbm/components/<arch>/uefi-ui.boot-state.json` via **`persist::read_durable_bounded(..., 4096, ...)`** (schema in Appendix A.5):
     - If `slot == "active"` and `unconfirmed_boots >= 2` -> active crashed/hung twice; switch candidate to `prev` (`unconfirmed_boots = 0`).
     - If `slot == "prev"` and `unconfirmed_boots >= 1` -> `.prev` also failed; skip `uefi-ui` completely and boot built-in UI with diagnostic banner!
   - Read & verify candidate (`uefi-ui.efi` or `uefi-ui.prev.efi`) in RAM **BEFORE** touching `uefi-ui.boot-state.json`!
   - Only AFTER verification succeeds: write updated `uefi-ui.boot-state.json` (`unconfirmed_boots += 1`, via `persist::atomic_write` + parent dir flush), arm 60s watchdog (`cstr16!("sbm-uefi-ui")`), set `LoadOptions` (`sbm-ui-role=active|prev;sha256=<sha256>;build_id=<build_id>`), and execute `chainload_verified_buffer`.
   - On synchronous error: disarm watchdog, update `uefi-ui.boot-state.json` cleanly, and fall back to next slot or built-in UI.
   - Healthy `uefi-ui` deletes `uefi-ui.boot-state.json` (parent dir flushed) and THEN disarms the watchdog.

#### C. `uefi-boot` One-Shot Trial & Nonce-Bound Promotion (BitLocker + Secure Boot + `BootNext` Safe)
1. **Pre-Flight Safety Gates (for BOTH `trial` AND `storage`, AND `promote`/`rollback`/`reset`):**
   - **BitLocker Gate (Threat Model Invariant #3):** Run shared BitLocker detection across all attached disks; if BitLocker is present and `bitlocker_ack != true`, return HTTP `403 Forbidden` (`bitlocker_ack_required`).
   - **Secure Boot Gate:** Read `/sys/firmware/efi/efivars/SecureBoot-8be4df61-93ca-11d2-aa0d-00e098032b8c`, accounting for Linux `efivarfs`'s 4-byte attribute header (**`SecureBoot == 1` iff `bytes.len() >= 5 && bytes[4] == 1`**). When `SecureBoot == 1`:
     - Reject any `PeEfi` lacking a non-empty PE Authenticode signature (`!pe_has_authenticode_sig(&payload)`) with HTTP `403 Forbidden` (`secure_boot_unsigned_pe`).
     - Reject `dev`-scoped direct `storage` writes to `uefi-boot` (`--force-direct` forbidden under `SecureBoot == 1`); require a verified `trial` boot first!
2. **Staging `uefi-boot` Trial (`mode=trial`):**
   - Acquire OS-level **`flock(/run/sbm/bootnext.lock)`** (`0600`, shared across `sbm-cored`'s `boot_switcher.rs`, `lan_ota.rs:2131-2183` `handle_remote_boot_next`, `components.rs`, AND `sbm-live`'s `live/ota.rs`). Reject with HTTP `409 Conflict` (`boot_next_already_armed`) if `BootNext` is already set unless `force=true` (never allowed while Full OTA journal is active).
   - Generate cryptographically random 32-byte `trial_nonce` (64 lowercase hex).
   - Write `EFI/sbm/components/<arch>/uefi-boot.trial.efi`, `uefi-boot.trial.sig.json`, and `uefi-boot.trial.meta.json` (`{ schema_version: "1.0", trial_sha256, build_id, trial_nonce }`) via two-phase commit (§5.3).
   - Scan `efibootmgr -v` and delete any prior trial `Boot####` entry matching exact GPT device path `HD(part,GPT,<esp_partuuid>,...)/\EFI\sbm\components\<arch>\uefi-boot.trial.efi` (never match by human label string alone!).
   - Create ONE fresh `efibootmgr --create-only` entry `"Smart Boot Menu (Trial)"` pointing to that exact path (NOT in `BootOrder`), set `efibootmgr --bootnext <num>`, and read back `efibootmgr -v` to confirm `BootNext` persisted (returning `boot_next_unsupported_on_medium` + cleaning up if firmware dropped it).
   - When `reboot=true`: set `policy.one_shot = "sbm-core:slot-a"` (matching `live/ota.rs:365`) so trial `uefi-boot` renders its menu/GOP and hands off straight back into Recovery Linux for verification + promotion!
3. **Inside Trial `sbm-app` (Zero Self-Hash TOCTOU, Zero FAT32 Forgery, Zero `uefi-ui` Hijack):**
   - Detects trial mode via case-insensitive suffix `\uefi-boot.trial.efi` on `host_image().path`, and **skips `uefi-ui` delegation unconditionally**.
   - Keeps the 60s hardware watchdog armed through GOP + volume discovery + first framebuffer blit; renders the `TRIAL` (and `DEV-SIGNED` if verified against `dev-keys.json`) header pills.
   - Immediately before launching Recovery Linux (proving GOP, input/policy, AND Linux handoff all succeeded!), reads `uefi-boot.trial.meta.json` (`trial_nonce`, `trial_sha256`, `build_id`) and writes volatile EFI runtime variable **`SbmTrialConfirmed`** under `sbm_vendor()` (`d8f4a21c-7b6e-4c91-9e32-8a5c1f0e3b40`, attributes `BOOTSERVICE_ACCESS | RUNTIME_ACCESS`, NOT `NON_VOLATILE`) with `{"schema_version":"1.0","trial_sha256":"<sha256>","build_id":"<str>","trial_nonce":"<nonce>"}`.
   - **Boot Picker Exclusion (`discover.rs:732` & `main.rs:864-889`):** Update `sbm-boot/src/discover.rs::skipped()` / `is_helper_file()` to perform case-insensitive **prefix** matching excluding `\EFI\SBM\COMPONENTS\` (covering `uefi-boot*.efi` and `uefi-ui*.efi` on all arches), plus `\EFI\SBM\SBM-*.EFI` and `\EFI\BOOT\BOOT{X64,AA64}.EFI` on the boot volume so neither stable SBM nor trial/UI binaries pollute the boot picker.
4. **Promoting `uefi-boot` or `uefi-ui` (`POST /v1/components/promote`):**
   - At Linux startup, `sbm-cored` reads `/sys/firmware/efi/efivars/SbmTrialConfirmed-d8f4a21c-7b6e-4c91-9e32-8a5c1f0e3b40` and `SbmUiTrialConfirmed-d8f4a21c-7b6e-4c91-9e32-8a5c1f0e3b40`:
     - **Normative `efivarfs` Attribute Check (matching `sbm-runtime/src/handoff.rs:242-246`):** Require `bytes.len() > 4 && bytes[..4] == [0x06, 0x00, 0x00, 0x00]` (`BOOTSERVICE_ACCESS | RUNTIME_ACCESS`, strictly rejecting `NON_VOLATILE` variables!), and parse `&bytes[4..]` via `sbm_verify::parse_strict_json::<UefiTrialMeta>(&bytes[4..], 4096)`.
   - `promote` verifies that the matching volatile EFI confirmation variable exists, its `trial_nonce`, `trial_sha256`, AND `build_id` all match `*.trial.meta.json` AND `*.trial.sig.json` (returning `409 trial_not_yet_booted` otherwise), and for `uefi-ui` that `uefi-ui.trial.armed` is absent and no matching `uefi-ui.trial.failed` exists.
   - Re-verifies `*.trial.efi` + `*.trial.sig.json` completely in RAM (including `ledger.json`, `quarantine.json`, BitLocker, Secure Boot), commits two-phase to the canonical storage path (with `.prev` backup), updates `ledger.json` (clearing `pinned_override` across both scopes), and cleans up trial files + trial `Boot####`/`BootNext` (under `flock(/run/sbm/bootnext.lock)`).

---

## 7. Rust PID-1 Supervision, Live Reload & Crash-Loop Auto-Rollback

### 7.1 `sbm-component-boot supervise` (Complete PID-1 Supervisor)

`/sbin/sbm-init` performs minimal early mount + `mdev -s` + `mdev -d` + background module/DHCP & QEMU `ttyS0` debug probe kickoff, runs `sbm-component-boot boot`, closes FD 3 (`exec 3>&-`), sends initial cursor-blank `\033[?25l` to `/dev/tty1`, and `exec`s `/usr/lib/sbm/sbm-component-boot supervise` (`#![forbid(unsafe_code)]`, `rustix 1.1`, `CLOCK_MONOTONIC`, `flock`).

#### PID-1 Core Responsibilities
1. **Zombie Reaping & Child Dispatch:** Loop on `waitpid(-1, WNOHANG)` upon `SIGCHLD` so ALL orphaned grandchildren are reaped cleanly; dispatch lifecycle state transitions ONLY for tracked `{cored_pid, ui_pid, shell_pid}`.
2. **Shutdown Signal Handling & `sbm-cored::delayed_systemctl()` Integration:**
   - Handle `SIGTERM`, `SIGUSR1` (halt), `SIGUSR2` (poweroff), and `SIGINT` (reboot) by sending `SIGTERM` to active children, waiting up to 2s, sending `SIGKILL` to stragglers, calling `syncfs` & unmounting `/efi` if mounted, and invoking `rustix::system::reboot(...)`.
   - Update `sbm-cored/src/lib.rs:1229-1254` (`delayed_systemctl()`) to signal PID 1 via `rustix::process::kill_process(Pid::INIT, Signal::Int)` (reboot) / `Signal::Usr2` (poweroff) instead of calling global `/bin/sync` + `reboot -f`/`poweroff -f` (falling back to `reboot -f`/`poweroff -f` ONLY if PID-1 signaling fails).
3. **Explicit Stdio & Privilege Wiring:**
   - `sbm-cored` (`uid=0`, `gid=0`): stdin `/dev/null`, stdout/stderr appended to `/run/sbm/cored.log` (`0640 root:sbm`).
   - `sbm-recovery-ui` (`uid=990 sbm-ui`, groups `video,input,tty,sbm`, zero caps): stdin `/dev/tty1`, stdout/stderr appended to `/run/sbm/recovery-ui.log` (`0640 root:sbm`).
4. **Ordered Readiness Contract (Eliminating Startup Races):**
   - Supervisor starts `sbm-cored` FIRST (unlinking `/run/sbm/cored.ready` and starting a **10-second monotonic timer**).
   - `sbm-cored` binds `/run/sbm/cored.sock` (`0660 root:sbm`). If `/run/sbm/lan-active` exists and `/run/sbm/lan-revoked` is absent, it binds `:7483` synchronously BEFORE writing `/run/sbm/cored.ready` (`{"pid": <u32>, "build_id": "<str>"}`).
   - Supervisor starts `sbm-recovery-ui` (and its **10-second monotonic timer**) **ONLY AFTER `cored.ready` is validated** (or after `cored` completes failover to `base`) so slow `cored` start/reload never triggers false-positive `recovery-ui` quarantine!
   - `sbm-recovery-ui` opens `/dev/fb0` (or headless framebuffer), receives its first `ClientRequest::Snapshot` (decoupled from `local_frame_painted` and `handoff_verified`, so QEMU `-nographic` headless boots succeed), and atomically writes `/run/sbm/ui/ready` (`{"pid": <u32>, "build_id": "<str>"}`).
   - Supervisor validates `ready.pid == child_pid`. If a 10s monotonic deadline expires -> `SIGTERM`, wait 2s, `SIGKILL`, count an unhealthy exit.

#### Exit Code Classification (Zero False-Positive Quarantines)
| Exit Code | Meaning | Counted as Unhealthy Crash? |
|---|---|---|
| `0` | Normal clean exit | **No** |
| `143` (`SIGTERM`) | Intentional reload (ONLY when `/run/sbm/components/reload-<svc>.intent` exists) | **No** (if intent marker present; **Yes** if unexpected) |
| `75` | `sbm-cored` orderly staged self-reload (`ExitCode::from(75)` after dropping leases & draining HTTP) | **No** |
| `76` | `sbm-recovery-ui` KMS `/dev/fb0` geometry switch (`main.rs:2337, 2374`) | **No** (even before `ui/ready`!) |
| `77` | `sbm-recovery-ui` local `F2` root shell handoff (supervisor writes `/run/sbm/ui-shell.active`, binds `fbcon`, runs root `/bin/sh -i </dev/tty1 >/dev/tty1 2>&1`, unbinds `fbcon`, unlinks `/run/sbm/ui-shell.active`, respawns fresh `sbm-recovery-ui` — replacing `main.rs:2215-2231` & `2228`) | **No** |
| Any other exit / signal / 10s ready timeout | Crash or hang | **Yes** |

#### Crash-Loop Auto-Rollback & USB-Unplug Resilience
If service `S` ∈ `{cored, recovery-ui}` records **2 consecutive unhealthy exits within 30 monotonic seconds** while running an active `ram` or `storage` override:
1. Acquire `flock(/run/sbm/components/mutation.lock)` (serializing concurrent rollbacks).
2. **Immediately (in-RAM first, NEVER blocked by dead USB!):**
   - `unmount(canonical_target, UnmountFlags::DETACH)` to drop the broken overlay, and unlink `/run/sbm/components/ram/<S>.sig.json` (if present).
   - Add `(S, bad_build_id, bad_sha256, reason)` to `/run/sbm/components/quarantine-ram.json`.
   - Select fallback: `ram -> verified storage -> base`, or `storage -> verified .prev -> base`.
   - Mount fallback (if non-base), update `/run/sbm/components/state.json`, log `SBM_COMPONENT_AUTOROLLBACK` to `kmsg` + `/run/sbm/init.log`, and respawn `S`.
3. **Best-effort ESP quarantine persistence (bounded 3s, only if failing source was `storage`):**
   - Acquire `flock(/run/sbm/boot-esp.lock)`, reuse `/efi` (or mount boot ESP RW briefly), append to `EFI/sbm/components/<arch>/quarantine.json` (capped at 64 entries / 16 KiB, FIFO eviction), `syncfs(&esp_dir_fd)`. On USB unplug (`EIO`/`ENODEV`), log warning and continue — fallback is already live!
4. Only if even immutable `base` `sbm-recovery-ui` fails twice does the supervisor rebind `vtcon` and launch `/usr/lib/sbm/recovery-console` on `tty1`.

### 7.2 Live Reload Flows, RAM Manifest Lifecycle & Active-Session Protections

ALL mutating component/OTA/install endpoints acquire BOTH:
- `flock(/run/sbm/internal-install.lock)` (same OS lock used by `sbm-live/src/live.rs:1454-1461` and `sbm-cored/src/internal_install.rs`), AND
- `flock(/run/sbm/components/mutation.lock)`,
and re-check `!lan_revoked()` (both in-memory `LAN_REVOKED` AND root-only `/run/sbm/lan-revoked`) inside the lock before committing.

- **RAM Manifest Cache (`/run/sbm/components/ram/<id>.sig.json`, `0600 root:root`):**
  - Written atomically on `deploy(ram)` (for `recovery-ui`, `ctl`, `installer` directly by `sbm-cored`; for `cored` by `sbm-component-boot apply-staged` when `reload-cored.pending` carries `{"mode":"ram"}`) so `POST /v1/components/promote` has the signed manifest + verified binary in `/run/sbm/components/verified/<id>.<gen>` to promote cleanly to `storage`.
  - Unlinked unconditionally on `deploy(storage)`, `promote`, `rollback`, `rollback-crash`, and `reset(ram|all)` so stale RAM manifests never linger.

1. **`recovery-ui` live reload:**
   - Reject with HTTP `409 Conflict` (`local_shell_active`) if `/run/sbm/ui-shell.active` exists (managed exclusively by PID-1 supervisor on `RC=77`) or `internal_install` is busy.
   - Write verified binary to `/run/sbm/components/verified/recovery-ui.<gen>` (`0555`), detach old bind-mount (`UnmountFlags::DETACH`), bind-mount + remount `MS_RDONLY`, **immediately `unlink()` previous `<old_gen>`** (zero tmpfs leak; enforce 64 MiB total cap on `/run/sbm/components/verified/`), and update/unlink `/run/sbm/components/ram/recovery-ui.sig.json`.
   - Write `/run/sbm/components/reload-recovery-ui.intent`, send `SIGTERM` to supervised `recovery-ui` PID.
2. **`ctl` (`sbm-ctl`) and `installer` (`sbm-live`) live reload:**
   - Swap RO bind-mount + unlink old gen immediately + update/unlink `/run/sbm/components/ram/<id>.sig.json` (`ctl` is hot-updated identically to other Linux components with pairwise IPC verification against `cored`). For `installer`, purge `/run/sbm/install-stage-*` and `/run/sbm/install-plan-*`.
3. **`cored` (`sbm-cored`) orderly self-reload:**
   - Reject with HTTP `409 Conflict` if `internal_install` is busy OR `GpartedDiskLease` is active!
   - Write verified binary + manifest to `/run/sbm/components/staged/cored` + `cored.sig.json` + atomic marker `/run/sbm/components/reload-cored.pending` (`{"mode":"ram"|"storage"}`).
   - Write & flush HTTP `200 OK` (`{"ok": true, "component": "cored", "reloading": true, ...}`), close listener, **cleanly unwind `main()`** (dropping all guards/leases cleanly — NEVER raw `std::process::exit(75)`!) and return `ExitCode::from(75)`.
   - Supervisor sees `RC=75` + `reload-cored.pending`:
     - **Always reads & unlinks `reload-cored.pending`** before/regardless of apply outcome (preventing failed-apply loops).
     - Re-verifies staged binary (`manifest.component == Cored`, `quarantine`, `ledger`, `ElfStaticMusl`, `verify_strict`), swaps RO bind-mount, moves `staged/cored.sig.json` -> `/run/sbm/components/ram/cored.sig.json` iff `mode == "ram"` (otherwise unlinks any existing `/run/sbm/components/ram/cored.sig.json`), unlinks remaining staged files, and respawns `sbm-cored`. (`sbm-recovery-ui` opens a fresh `UnixStream` per 2s poll at `main.rs:270-281` and reconnects seamlessly.)
   - **Preserving SSH, LAN & Revocation State Across Reloads:**
     - `lan_ota::revoke_all()` writes `/run/sbm/lan-revoked` (`0600`) and unlinks `/run/sbm/lan-active`; `spawn_boot_provisioning()` checks `/run/sbm/lan-revoked` first and does nothing if present (TB-2 preserved across restarts!).
     - `lan_ota::RemoteEnable`/`RemoteDisable` keep `/run/sbm/lan-active` in sync so reloaded `sbm-cored` binds `:7483` synchronously before `cored.ready`.
     - `lan_ota::configure_lan_sshd()` compares SHA-256 of desired `sshd_config` + `authorized_keys` against `/run/sbm/sshd-config.sha256`; if `sshd` is running and hashes match, **do NOT kill or restart `sshd`** (active SSH sessions survive `cored` reloads uninterrupted; if config changed, send `SIGHUP` to `/run/sshd.pid` only — NEVER `pkill sshd`!).
     - `spawn_persistent_boot_logger()` skips if `/run/sbm/boot-log-done` exists and acquires `flock(/run/sbm/boot-esp.lock)` before writing.

---

## 8. Coherence With `media.json`, `maintenance.rs`, Internal Install & Full OTA

1. **Unified Medium Loader Resolution (Allowing Components on ALL Media Types):**
   - Remove the blanket `install-receipt.json` / `full-ota/receipt.json` refusal for component deploys.
   - Resolve `uefi-boot` target canonically (matching `boot_switcher.rs:94-99`):
     - `EFI/sbm/install-receipt.json` or `EFI/sbm/state/full-ota/receipt.json` present -> `\EFI\sbm\sbm-<arch>.efi`.
     - Else if `EFI/sbm/media.json` present -> `\EFI\BOOT\BOOT{X64,AA64}.EFI`.
     - Else -> fail closed (`boot_medium_unrecognized`).
2. **`install/crates/sbm-live/src/live/maintenance.rs::check_files()` Updates:**
   - Expand **BOTH** the directory allowlist (`maintenance.rs:66-72`) AND the file/prefix allowlist (`maintenance.rs:90-99`) under `efi/sbm/`:
     - Directories: `efi/sbm/components` (recursive), `efi/sbm/trust`, `efi/sbm/cache` (recursive), `efi/sbm/state`.
     - Files/sidecars: `efi/sbm/sbm-<arch>.efi.prev`, `efi/sbm/bundle.json`, `efi/sbm/bundle.json.prev`, `efi/sbm/state/appearance.json`, `efi/sbm/trust/dev-keys.json`, plus any verified `efi/sbm/components/**` and `efi/sbm/cache/logos/*.qoi[.prev]`.
   - When `efi/sbm/sbm-<arch>.efi`'s SHA-256 differs from `receipt.files`, accept it iff `efi/sbm/components/<arch>/uefi-boot.sig.json` passes full `sbm_verify::verify_component` against trusted keys (still rejecting unsigned tampering!).
   - Uninstall (`remove_sbm`) cleanly removes `efi/sbm/components/`, `efi/sbm/trust/`, `efi/sbm/cache/`, `efi/sbm/state/appearance.json`, and `.prev` sidecars.
3. **`install/crates/sbm-live/src/live.rs` Internal Install Updates:**
   - `boot_files()` (`live.rs:550-575`): checks the active USB UEFI loader (`EFI/sbm/sbm-<arch>.efi` if `ota::ACTIVE_RECEIPT` exists, else `EFI/BOOT/BOOT{X64,AA64}.EFI`) against **either** `EFI/sbm/media.json` **or** a validly signed `EFI/sbm/components/<arch>/uefi-boot.sig.json`.
   - `source_key()` (`live.rs:724-736`): hashes `EFI/sbm/media.json`, `/run/sbm/backing-disk-identity.json`, `EFI/sbm/components/<arch>/ledger.json`, `EFI/sbm/components/common/ledger.json`, `EFI/sbm/components/<arch>/uefi-boot.sig.json`, and `EFI/sbm/trust/dev-keys.json` so component deploys ALWAYS invalidate stale `/run/sbm/install-stage-*` caches.
   - **Separate `carryover_files` List (Clean `stage_name()` & `receipt.files` Separation):**
     - Keep carried-over component/trust/logo/state files in a dedicated `carryover_files: Vec<CarryoverFile>` list (NOT mixed into `stage_name()` / `receipt.files`, preserving `maintenance.rs` base-receipt verification cleanly), while summing their exact byte size into `esp_bytes` for `check_target_esp()` free-space validation!
     - `release`-signed `storage` components on the USB carry over to the internal SSD ESP automatically; `dev`-signed components (and `dev-keys.json`) do **NOT** carry over by default unless explicitly opted in via `#[serde(default)]` fields (`Plan::dev_components: Vec<String>`, `Request::Prepare::carry_dev_components: bool`, `Request::Apply::dev_components_ack: bool`) with confirmation in `sbm-recovery-ui/src/installer.rs` and `sbm-ctl.rs:163-201`.
4. **`install/crates/sbm-live/src/live/ota.rs` Full OTA Preservation (Fixed-Size ESP Safe):**
   - Acquire `flock(/run/sbm/bootnext.lock)` around `efibootmgr` mutations in `live/ota.rs`.
   - Extend `ota.rs:356-362` (`preserve_configs`) with explicit free-space pre-flight against the fixed-size incoming `candidate_esp` (`statvfs`):
     1. Always preserve tiny mandatory state first: `EFI/sbm/state/appearance.json`, `EFI/sbm/components/<arch>/ledger.json`, `EFI/sbm/components/common/ledger.json`, `quarantine.json`, and conditional `EFI/sbm/trust/dev-keys.json` (ONLY if the incoming OTA image has `SBM_PRODUCTION_TRUST=0` — stripped on upgrade to production images!).
     2. Skip `.prev` backup files AND skip any component superseded by the incoming OTA's higher `SBM_BASE_EPOCH_*` or incompatible `SBM_BASE_ABI`.
     3. Verify remaining eligible active components (`components/**`, `bundle.json`, `cache/logos/*.qoi`) fit within `candidate_esp` free bytes with ≥ 4 MiB headroom; if not, fail pre-flight cleanly with `insufficient_esp_space` (never half-copying mid-OTA).

---

## 9. Wire Protocol, HTTP API, Security Hardening, CLI & UI

### 9.1 Framed Binary Upload (`Content-Type: application/vnd.sbm.component+v1`)

```text
[4 bytes: magic "SBMC"]
[2 bytes: format_version = 1 (big-endian u16)]
[4 bytes: manifest_len (big-endian u32, MUST be 1..=16_384)]
[manifest_len bytes: UTF-8 JSON ComponentManifest]
[payload_size bytes: raw component payload]
```

**Strict HTTP & Parsing Rules (Hardening `sbm-cored/src/lan_ota.rs`):**
1. Cap concurrent HTTP connections to **16** (return `503` or drop excess).
2. Cap request-line and every header line to **8 KiB** via `Read::take` (preventing pre-auth OOM DoS).
3. Reject `Transfer-Encoding` (`400`), duplicate `Content-Length` (`400`), or missing `Content-Length` on `POST` (`411 Length Required`).
4. Strip `?token=` query-string authentication on ALL mutating `POST` routes (`Authorization: Bearer <token>` header only); redact all `Authorization` headers/tokens from `cored.log` and `kmsg`.
5. Compute `expected_total = 10u64.checked_add(manifest_len as u64)?.checked_add(manifest.payload_size)?` and assert `content_length == expected_total` and `manifest.payload_size <= component.max_bytes()` (else `413 Payload Too Large`).
6. **Verify Ed25519 `verify_strict()` on `ComponentManifest` BEFORE reading or allocating a single byte of payload!** (Zero bandwidth/RAM amplification on forged uploads.)
7. Extend `write_json_response()` (`lan_ota.rs:1516-1525`) with exact status phrases for `409 Conflict`, `410 Gone`, `411 Length Required`, `413 Payload Too Large`, `415 Unsupported Media Type`, `422 Unprocessable Entity`, `503 Service Unavailable`, and `507 Insufficient Storage`. All error bodies return `{"code": "<sbm_error_code>", "error": "<human message>"}`.

### 9.2 HTTP Endpoints (`:7483`) & Legacy Endpoint Retirement

| Method & Path | Request | Response (`200 OK`) |
|---|---|---|
| `GET /v1/components` | — | `{"schema_version":"1.0","base_abi":1,"production_trust":false,"dev_keys_enrolled":1,"components":[...]}` |
| `POST /v1/components/deploy` | Query: `mode=ram\|storage\|trial`, optional `apply_live=true\|false`, `reboot=true\|false`, `bitlocker_ack=true\|false`, `allow_downgrade=true\|false` *(forbidden on `mode=trial`)*, `force=true\|false`, `force_direct=true\|false`. Body: `SBMC` frame (`application/vnd.sbm.component+v1`). | `{"ok":true,"component":"...","asset_name":null,"mode":"...","version":"...","build_id":"...","sha256":"...","key_scope":"...","reloading":false,"rebooting":false}` |
| `POST /v1/components/promote` | JSON: `{"component":"...","bitlocker_ack":false,"allow_downgrade":false,"reboot":false}` *(`allow_downgrade` allowed ONLY for Linux `ram` promotion on `dev` + `SBM_PRODUCTION_TRUST=0`)* | `{"ok":true,"component":"...","promoted_from":"trial\|ram","sha256":"..."}` |
| `POST /v1/components/rollback` | JSON: `{"component":"...","asset_name":null,"to":"prev\|base","bitlocker_ack":false,"reboot":false}` *(optional `asset_name` required iff `component == "uefi-logo"`)* | `{"ok":true,"component":"...","asset_name":null,"active_source":"storage\|base","sha256":"..."}` |
| `POST /v1/components/reset` | JSON: `{"scope":"ram\|trial\|storage\|all","bitlocker_ack":false,"reboot":false}` | `{"ok":true,"scope":"...","reset_components":[...]}` |

**Clean Retirement of Unsigned Backdoors:**
1. **Immediate `410 Gone` Retirement:** Legacy `/v1/ota/uefi`, `/v1/ota/bundle`, AND `/v1/ota/core` are retired in Phase 3 with HTTP **`410 Gone`** (`{"code":"deprecated_endpoint","error":"Use /v1/components/deploy for signed components or /v1/ota/full for base OS images"}`). Kernel/initrd/SquashFS updates remain on Full OTA (`/v1/ota/full`) because the UKI's embedded `roothash` is cryptographically coupled to the `dm-verity` SquashFS.
2. **Hardened `install-desktop` & `/v1/extensions/desktop`:** Installs strictly into `/opt/desktop` chroot tmpfs with pinned Alpine keys (no `--allow-untrusted`, no `/usr` writes) and returns `403` when `SBM_PRODUCTION_TRUST=1`.
3. **Remote Input & `/v1/ctl` Tightening:** Tag keyboard/pointer events from `/run/sbm/remote-input.jsonl` as `UiEvent::RemoteKey(...)` / `UiEvent::RemoteClick(...)` in `sbm-recovery-ui/src/input.rs`, blocking `F2`/`s` shell exit (`exit 77`) and privileged confirmations (`InternalInstall`, `EnrollDevKey`, `RevokeDevKey`, `ResetComponents`) from remote input. Restrict `POST /v1/ctl` to an explicit remote-safe allowlist (`Snapshot`, `SetBrightness`, `SetAppearance`, `RemoteStatus`, `RemoteDisable`, `ToolProbe`, `GetComponents`), blocking `Launch`, `InstallDesktop`, `RemoteEnable`, `InternalInstall`, `EnrollDevKey`, `RevokeDevKey`, and `ResetComponents`.
4. **Transport Note (Phase 2 Follow-Up):** `:7483` currently uses cleartext HTTP on LAN (per ADR-013/014). Signed components guarantee a sniffed bearer token STILL cannot execute unsigned code; wrapping `:7483` in pairing-pinned TLS (or per-request Spec 06 §16.1 signed `CommandEnvelope`) is tracked as the next transport hardening step.

### 9.3 Exact State-Transition Table

| Operation | Preconditions | Effect on Active / `.prev` / `ledger` / `quarantine` / `BootNext` |
|---|---|---|
| `deploy(ram)` | Linux component; `sig`+`ELF`+`IPC` valid; `seq >= ledger.highest_sequence` (or `dev` + `allow_downgrade`); not quarantined (unless `dev` + `force`); `!busy` | Mounts new RAM gen, writes `/run/sbm/components/ram/<id>.sig.json`, unlinks old gen, reloads service. **ESP untouched.** Does NOT modify `ledger.json`. |
| `deploy(trial)` | UEFI exec (`uefi-boot`/`uefi-ui`); `sig`+`PE` valid; BitLocker + Secure Boot gates pass; strictly `seq > ledger.highest_sequence` (`allow_downgrade` forbidden -> `400`); for `uefi-boot`, `BootNext` free (under `flock(/run/sbm/bootnext.lock)`) | Generates random 32-byte `trial_nonce`; writes `*.trial.efi` + `.trial.sig.json` + `.trial.meta.json` (+ `uefi-ui.trial.armed` or exact-path `BootNext`); sets `policy.one_shot = "sbm-core:slot-a"` whenever `reboot=true`. Active binary untouched. |
| `deploy(storage)` | Valid `sig`+format+`IPC`; `seq > ledger.highest_sequence` (or `dev` + `allow_downgrade`); BitLocker + Secure Boot gates (for `uefi-boot`, requires prior verified trial unless `dev` + `force_direct` + `SecureBoot==0`); ESP headroom (+ `<= 32` logos; ledger `<= cap`) | Backs up verified active -> `.prev`; commits two-phase; updates `ledger.slots[slot_key]`, clears `pinned_override` across BOTH scopes & advances `highest_sequence` (or sets `pinned_override` on installed scope if `dev` + `allow_downgrade`); clears prior component quarantine if `sha256` differs; unlinks `/run/sbm/components/ram/<id>.sig.json` & applies live for Linux. |
| `promote` | `uefi-boot` / `uefi-ui`: volatile EFI var (`SbmTrialConfirmed` / `SbmUiTrialConfirmed`, `bytes[..4] == [6,0,0,0]`) matches `*.trial.meta.json` (`trial_nonce`, `trial_sha256`, `build_id`) & `*.trial.sig.json` (plus `trial.armed` absent & no matching `trial.failed` for `uefi-ui`); strictly `seq > highest_sequence`. Linux `ram`: active source is `ram` with cached `/run/sbm/components/ram/<id>.sig.json`; `seq > highest_sequence` (or `dev` + `allow_downgrade=true`). | Re-verifies full checks (BitLocker, Secure Boot, `ledger`, `quarantine`); commits two-phase to `storage`; updates `ledger.json` (clearing `pinned_override` across both scopes, or setting it on installed scope if Linux `ram` + `dev` + `allow_downgrade`); cleans trial files + trial `Boot####`/`BootNext` or unlinks `/run/sbm/components/ram/<id>.sig.json`. |
| `rollback(to=prev)` | Verified non-quarantined `.prev` matching `ledger.slots[slot_key].prev_ref` exists (or for Linux `ram`, reverts to verified `storage` first); `asset_name` required for `uefi-logo`; BitLocker/Secure Boot gates for UEFI | **One-way:** deletes active, promotes `.prev` -> active (or `ram` -> `storage`), clearing `slots[slot_key].prev_ref` and unlinking `/run/sbm/components/ram/<id>.sig.json`. Clears `pinned_override` on opposite scope and sets `pinned_override` on `entries["<slot_key>:<promoted_scope>"]` (NEVER decrementing `highest_sequence`) so reboot succeeds! |
| `rollback(to=base)` | `asset_name` required for `uefi-logo`; BitLocker gate if UEFI | Deletes active + `.prev` overrides; clears `pinned_override` across BOTH scopes & deletes `slots[slot_key]` (`highest_sequence` untouched); unlinks `/run/sbm/components/ram/<id>.sig.json`; Linux unmounts bind-mount -> immutable `base`. |
| `rollback-crash` | Supervisor 2 crashes / 30s | Unmounts overlay immediately; unlinks `/run/sbm/components/ram/<S>.sig.json`; adds `(component, build_id, sha256)` to RAM quarantine (+ best-effort 3s ESP `quarantine.json`); falls back `ram -> storage -> base` or `storage -> .prev (via prev_ref) -> base`. |
| `reset(scope)` | `scope` ∈ `{ram, trial, storage, all}`; BitLocker gate if touching UEFI | `ram`: unmounts RAM overlays, unlinks `/run/sbm/components/ram/*.sig.json`, re-mounts verified `storage` if present else `base`. `trial`: deletes `*.trial.*`, removes trial `Boot####` & `BootNext` (under `bootnext.lock`). `storage`: removes storage overlays & clears `pinned_override` across both scopes + `slots` -> `base`. **`ledger.entries[*].highest_sequence` NEVER wiped remotely.** |

### 9.4 Developer CLI (`sbm-manager-cli`) & `justfile` Ergonomics

1. **Host Dev Signing Key Storage (`0600`):**
   - Path: `~/Library/Application Support/SBM-Manager/signing-keys/<name>.ed25519.json` (macOS) or `$XDG_CONFIG_HOME/sbm-manager/signing-keys/<name>.ed25519.json` (Linux); override via `SBM_SIGNING_KEY`.
   - Format: `{"schema_version":"1.0","label":"<name>","key_id":"sha256:<64hex>","public_key_ed25519_hex":"<64hex>","secret_seed_ed25519_hex":"<64hex>","created_at_unix":<i64>}` (never written to USB/SSD; zeroized in memory via `ed25519-dalek` `zeroize`).
   - Host/port/token resolution reuses `remote::resolve_target_stick()` (`sticks.json`).
   - **Default `--sequence`:** When `--sequence` is omitted on `deploy --sign`, `sbm-manager-cli` queries `GET /v1/components` and picks `max(now_unix as u64, target_highest_sequence + 1)`; on offline `sign`, defaults to `now_unix as u64`.
2. **CLI Subcommands:**
   - `sbm-manager-cli component keygen [--name default]`
   - `sbm-manager-cli component trust-export [--name default] [--out dev-keys.json]` (SBM Manager also auto-exports into USB `EFI/sbm/trust/dev-keys.json` when flashing with dev mode enabled)
   - `sbm-manager-cli component sign <component> <file> --arch <arch> [--version <v>] [--sequence <n>] [--asset-name <n>] [--key default] --out <file.sbmc>`
   - `sbm-manager-cli component deploy <component> --artifact <file> --to <ram|storage|trial> [--asset-name <n>] [--sign] [--key default] [--reboot] [--bitlocker-key-ready] [--allow-downgrade] [--force] [--force-direct]`
   - `sbm-manager-cli component promote <component> [--bitlocker-key-ready] [--allow-downgrade] [--reboot]`
   - `sbm-manager-cli component rollback <component> [--asset-name <n>] --to <prev|base> [--bitlocker-key-ready] [--reboot]`
   - `sbm-manager-cli component reset --scope <ram|trial|storage|all> [--bitlocker-key-ready] [--reboot]`
   - `sbm-manager-cli component status [--json]`
3. **One-Command `sbm/justfile` Build + Sign + Deploy Recipes:**
   Decouple `sbm-manager-cli` from Cargo workspace paths; put the build-command map cleanly in `sbm/justfile`:
   - `just deploy recovery-ui ram` / `storage` -> `cargo zigbuild --release -p sbm-recovery-ui --target x86_64-unknown-linux-musl` + `sbm-manager-cli component deploy ...`
   - `just deploy cored ram` / `storage`, `just deploy ctl ram` / `storage`, `just deploy installer ram` / `storage`
   - `just deploy uefi-boot trial` / `storage`, `just deploy uefi-ui trial` / `storage`
   - `just deploy all storage` (deploys `recovery-ui`, `ctl`, `installer` first, `uefi-boot`/`uefi-ui` next, `cored` last, then verifies `component status`).

---

## 10. Threat Model Mapping (`docs/threat-model/README.md`)

| Threat | Architectural Mitigation | Honest Residual Limit |
|---|---|---|
| **T1 / T2 (Stolen LAN Bearer Token / Compromised Remote)** | Bearer token alone cannot run unsigned code: every component requires valid Ed25519 `verify_strict` signature; legacy unsigned OTA endpoints retired (`410`); remote keys/clicks cannot trigger `exit 77` root shell or local-only confirmations; `/v1/ctl` allowlisted; `PermitRootLogin no` / `AllowUsers sbm` by default; dev keys cannot be enrolled remotely. | Cleartext `:7483` HTTP exposes bearer token on LAN (mitigated for code exec by Ed25519; Phase 2 adds pairing-pinned TLS / `CommandEnvelope`). Compromising BOTH bearer token AND host dev private key compromises dev-mode sticks. |
| **T3 (Downgrade, Freeze, Mix-and-Match)** | Domain-separated Ed25519 `verify_strict`, strict duplicate-key-rejecting JSON pre-scanner, immutable base `security_epoch` floor, split `common/` + `<arch>/` `ledger.json` with exact-match `pinned_override` (cleared across both scopes), `active_key_scope` enforcement & cross-scope `prev_ref` (enforced by BOTH Linux & UEFI), `quarantine.json` bounds, pairwise `negotiate_protocol()` IPC checks, fail-closed clock check (24h RTC skew tolerance) for expiring dev keys/manifests. | On systems without TPM 2.0, an attacker with ESP write access can roll back `ledger.json` within the same `security_epoch` (mitigated in production by `security_epoch` bumps in base OS + TUF catalogs + TPM NV pinning). |
| **T5 / T12 (Mid-Install Swap / Power Loss / Disk Misidentification)** | OS-level `flock(/run/sbm/{internal-install,boot-esp,bootnext,components/mutation}.lock)`; stable GPT Disk GUID + `PARTUUID` identity (legacy `try_mount_sbm_labeled_esp()` & `BOOT_EFI_MOUNT` deleted); BitLocker gate on all UEFI mutations; two-phase FAT32 commits + `.prev` + boot reconciliation; UEFI `persist::read_durable_bounded` + parent-dir `flush()`; PID-1 clean `/efi` unmount on shutdown. | Physical FAT32 controller failure can still corrupt an active sector; `.prev` and immutable `dm-verity` base recover Linux, and trial-first protects `uefi-boot`. |
| **T8 / T9 (ESP Tampering / EFI Persistence / BadUSB TOCTOU)** | Read-only `dm-verity` `/usr`, `/lib`, `/sbin` (`/opt/desktop` chroot tmpfs for GParted with pinned Alpine keys); unprivileged `sbm-ui` (`uid=990`) UI process with `mdev -d` (`[0-9]+`) device scoping; zero-TOCTOU RAM copy+verify for Linux; zero-TOCTOU `LoadImage(ExactDevicePath, VerifiedRamBuffer)` + `LoadOptions` for `uefi-ui`; volatile EFI var (`bytes[..4] == [6,0,0,0]`) + random `trial_nonce` proof for UEFI trials; signed `uefi-bundle` & `uefi-logo`; Secure Boot PE check before `uefi-boot` deploy; unconditional dev-key disablement on `SBM_PRODUCTION_TRUST=1`. | **Honest limit:** `SBM_PRODUCTION_TRUST=0` media with ESP `dev-keys.json` (without TPM NV pinning) does NOT resist an attacker who already has root/Admin on an installed OS (T8) or physical evil-maid access (T10). Production security requires `SBM_PRODUCTION_TRUST=1` + UEFI Secure Boot (`SecureBoot == 1`). |
| **T10 (Bricking / Crash Loops)** | Complete Rust PID-1 supervisor (`sbm-component-boot supervise`: `waitpid` reaper, shutdown signals wired to `delayed_systemctl`, ordered `cored -> ui` readiness, `exit 75/76/77` classification, 2-in-30s crash-loop auto-rollback + USB-unplug-safe fallback to `.prev`/base); UEFI 60s watchdog kept armed through GOP+blit + `uefi-ui.boot-state.json` counter + isolated `BootNext` trial for `uefi-boot`. | Hardware firmware ignoring `BootNext` on USB falls back to explicit `--force-direct` on dev builds with `.prev` backup. |

---

## 11. Normative Appendix: Schemas, IPC, CLI & Error Codes

### A. On-Disk & Runtime JSON Schemas (Defined in `sbm-protocol`, All `#[serde(deny_unknown_fields)]`, `schema_version: "1.0"`)

1. **`TrustKeySet` (`release-keys.json` / `dev-keys.json`, max `16 KiB`):**
   ```json
   {
     "schema_version": "1.0",
     "scope": "dev",
     "keys": [
       {
         "key_id": "sha256:<64 lowercase hex>",
         "label": "felg-macbook-dev",
         "public_key_ed25519_hex": "<64 lowercase hex>",
         "allowed_components": ["uefi-boot", "uefi-ui", "uefi-bundle", "uefi-logo", "recovery-ui", "cored", "ctl", "installer"],
         "created_at_unix": 1795900000,
         "expires_at_unix": null
       }
     ],
     "revoked_key_ids": []
   }
   ```
2. **`ComponentLedger` (`EFI/sbm/components/<arch>/ledger.json` max `16 KiB` & `EFI/sbm/components/common/ledger.json` max `64 KiB`, compact JSON; corrupt/missing -> empty floor `0` + logged warning):**
   ```json
   {
     "schema_version": "1.0",
     "entries": {
       "recovery-ui:dev": { "highest_sequence": 4, "pinned_override": null }
     },
     "slots": {
       "recovery-ui": {
         "active_key_scope": "dev",
         "active_build_id": "dev-abc",
         "prev_ref": { "key_scope": "dev", "build_id": "dev-aaa", "payload_sha256": "<64hex>" }
       }
     }
   }
   ```
   *(In `common/ledger.json`, keys use `"uefi-bundle:<scope>"` / `"uefi-logo/<asset>:<scope>"` in `entries` and `"uefi-bundle"` / `"uefi-logo/<asset>"` in `slots`. On `rollback(to=prev)` or `dev` `--allow-downgrade`, `pinned_override` is set to `{"build_id":"<str>","payload_sha256":"<64hex>","sequence":<u64>}` on the installed scope and cleared on the opposite scope without decrementing `highest_sequence`.)*
3. **`ComponentQuarantine` (`quarantine.json` & `quarantine-ram.json`, max `16 KiB`, max `64` entries FIFO):**
   ```json
   {
     "schema_version": "1.0",
     "entries": [
       { "component": "recovery-ui", "asset_name": null, "build_id": "dev-bad", "sha256": "<64hex>", "reason": "crash_loop", "recorded_at_unix": 1795900200 }
     ]
   }
   ```
4. **`AppearanceConfig` (`EFI/sbm/state/appearance.json` & `/run/sbm/appearance.json`, max `4 KiB`; corrupt/missing -> fallback to `bundle.json` -> default):**
   ```json
   { "schema_version": "1.0", "dark": true, "high_contrast": false, "tinted": false }
   ```
5. **`UefiUiBootState` (`EFI/sbm/components/<arch>/uefi-ui.boot-state.json`, max `4 KiB`, read via `persist::read_durable_bounded`):**
   ```json
   { "schema_version": "1.0", "slot": "active", "sha256": "<64hex>", "unconfirmed_boots": 1 }
   ```
6. **`UefiTrialMeta` (`EFI/sbm/components/<arch>/uefi-{boot,ui}.trial.meta.json`, max `4 KiB`) & Volatile EFI Confirmation (`SbmTrialConfirmed` / `SbmUiTrialConfirmed`, vendor `d8f4a21c-7b6e-4c91-9e32-8a5c1f0e3b40`, `efivarfs` prefix `[0x06,0x00,0x00,0x00]`):**
   ```json
   { "schema_version": "1.0", "trial_sha256": "<64hex>", "build_id": "dev-abc", "trial_nonce": "<64 lowercase hex>" }
   ```
7. **`BackingDiskIdentity` (`/run/sbm/backing-disk-identity.json`, max `4 KiB`):**
   ```json
   { "schema_version": "1.0", "gpt_disk_guid": "<uuid>", "root_partuuid": "<uuid>", "verity_partuuid": "<uuid>" }
   ```
8. **`RuntimeComponentState` (`/run/sbm/components/state.json`, max `32 KiB`, mirrored in `GET /v1/components` & `SystemSnapshot.components`):**
   ```json
   {
     "schema_version": "1.0",
     "base_abi": 1,
     "production_trust": false,
     "boot_esp_resolved": true,
     "components": [
       {
         "component": "recovery-ui",
         "asset_name": null,
         "source": "storage",
         "version": "26.11.28-dev.4",
         "build_id": "dev-abc",
         "sha256": "<64hex>",
         "security_epoch": 1,
         "sequence": 4,
         "ipc_protocol_min": { "major": 1, "minor": 0 },
         "ipc_protocol_max": { "major": 1, "minor": 0 },
         "key_scope": "dev",
         "key_id": "sha256:<64hex>",
         "rollback_available": true,
         "quarantined_fallback": false,
         "note": null
       }
     ]
   }
   ```

### B. IPC Additions & Server-Side Local-Only Authority (`sbm-runtime/src/ipc.rs` & `sbm-cored`)

1. **Socket Access (`peer_allowed` at `sbm-cored/src/lib.rs:1349-1357`) & Local-Only Verification (`is_local_console_peer` replacing `root_peer` at `lib.rs:120, 1337-1346`):**
   - `peer_allowed()` permits `SO_PEERCRED` `uid` ∈ `{0 (root), 990 (sbm-ui), 1000 (sbm)}`.
   - For privileged local-only IPC requests (`InternalInstall`, `EnrollDevKey`, `RevokeDevKey`, `ResetComponents`, `SetFbconBound`), `is_local_console_peer()` authorizes ONLY:
     - **`uid == 990` (`sbm-ui`):** the unprivileged supervised `sbm-recovery-ui` process (which itself gates privileged actions strictly on local evdev input, never `RemoteKey`/`RemoteClick`), OR
     - **`uid == 0` on local TTY:** `/proc/<pid>/fd/0` resolves to `/dev/tty[1-9]` / `/dev/console` AND walking `/proc/<pid>/stat` parent PIDs up to PID 1 NEVER encounters `sshd` or `sshd-session` (with `PermitRootLogin no` / `AllowUsers sbm` enforced by default in `lan_ota.rs:541` so SSH operators run as `sbm` `uid=1000` and cannot impersonate `uid=0` or `uid=990`).
2. **New `ClientRequest` / `ClientResponse` Variants (all additive, `#[serde(default)]` on new fields):**
   - `ClientRequest::Hello { protocol_min, protocol_max }` -> `ClientResponse::Hello { protocol_min, protocol_max, features }`
   - `ClientRequest::GetComponents` -> `ClientResponse::Components { state: RuntimeComponentState }`
   - `ClientRequest::ResetComponents { scope }` -> `ClientResponse::Ack` *(local-only)*
   - `ClientRequest::SetAppearance { dark, high_contrast, tinted }` -> `ClientResponse::Ack`
   - `ClientRequest::WifiScan` / `ClientRequest::WifiConnect { ssid, psk, #[serde(default)] hidden: bool }` -> `ClientResponse::WifiNetworks` / `Ack` *(enables unprivileged `sbm-ui`; `WifiConnect` writes `scan_ssid=1` when `hidden` and acquires `flock(/run/sbm/boot-esp.lock)` before persisting `EFI/sbm/wifi.json`)*
   - `ClientRequest::InstallDesktop` -> `ClientResponse::Ack` *(rejected when `SBM_PRODUCTION_TRUST=1`; replaces direct spawn in `sbm-recovery-ui/src/main.rs:617-631` and `sbm-ctl.rs:38-50`)*
   - `ClientRequest::SetFbconBound { bound }` -> `ClientResponse::Ack` *(local-only; enables unprivileged `sbm-ui`)*
   - `ClientRequest::EnrollDevKey { key_json }` / `ClientRequest::RevokeDevKey { key_id }` -> `ClientResponse::Ack` *(local-only, rejected if `SBM_PRODUCTION_TRUST=1`)*
   - `SystemSnapshot` adds `#[serde(default)] pub components: Vec<ComponentStatus>`, `#[serde(default)] pub dev_signed_active: bool`, and `#[serde(default)] pub appearance: Option<AppearanceConfig>`.

### C. `sbm-component-boot` CLI Contract & Exit Codes

| Subcommand | Role | Exit Codes |
|---|---|---|
| `sbm-component-boot boot` | Mount boot ESP RO, write `/run/sbm/lan-active` if `remote.json` enables LAN, verify & RO-bind-mount storage components, unmount ESP, write `state.json` | `0` = all ok; `2` = one or more components fell back to `.prev`/`base` (non-fatal, logged); `1` = unexpected fatal I/O error (init still proceeds with immutable `base`) |
| `sbm-component-boot supervise` | Complete PID-1 supervisor (`waitpid` zombie reaper, `SIGTERM`/`SIGUSR1`/`SIGUSR2`/`SIGINT` shutdown, ordered `cored -> ui` monotonic readiness, `sbm-ui` `uid=990` drop, `exit 75/76/77` handling, crash-loop rollback) | Never returns unless system reboot/poweroff |
| `sbm-component-boot apply-staged cored` | Internal helper called by supervisor on `cored` exit 75 (reads & unlinks `reload-cored.pending`, re-verifies `/run/sbm/components/staged/cored*`, swaps bind-mount, caches `/run/sbm/components/ram/cored.sig.json` iff `mode == "ram"`, cleans staged dir) | `0` = swapped; `1` = rejected (old `cored` retained) |
| `sbm-component-boot rollback-crash <cored\|recovery-ui>` | Internal helper called by supervisor on 2-in-30s crash loop | `0` = rolled back to `.prev`/`base`; `1` = already on `base` |

### D. New `SbmErrorCode` Variants (`snake_case`) & HTTP Status Mapping

Add to `sbm-common/crates/sbm-types/src/lib.rs::SbmErrorCode`:
- `400 Bad Request`: `invalid_schema`, `unsupported_deploy_mode`, `invalid_component_frame`
- `403 Forbidden`: `signature_invalid`, `dev_key_not_enrolled`, `production_build_rejects_dev_key`, `key_revoked`, `bitlocker_ack_required`, `secure_boot_unsigned_pe`, `unauthorized_scope`
- `404 Not Found`: `component_slot_empty`, `target_not_found`
- `409 Conflict`: `replay_or_downgrade`, `component_quarantined`, `operation_in_progress`, `local_shell_active`, `boot_next_already_armed`, `boot_next_unsupported_on_medium`, `boot_medium_unrecognized`, `trial_not_yet_booted`, `incompatible_protocol_version`, `too_many_logo_assets`
- `410 Gone`: `deprecated_endpoint`
- `411 Length Required`: `content_length_required`
- `413 Payload Too Large`: `payload_too_large`
- `507 Insufficient Storage`: `insufficient_esp_space`

---

## 12. Phased Cross-Repo Implementation Roadmap (Handoff Checklist)

| Phase | Repos | Exact Files & Deliverables | Mandatory Verification Gate |
|---|---|---|---|
| **1. Shared Types, Strict Parser & Crypto Unification** | `sbm-common`, `sbm-uefi`, `sbm-core`, `install`, `sbm-server` | Add leaf enums (`ComponentId`, `ComponentArch`, `PayloadFormat`, `KeyScope`) and new `SbmErrorCode` variants in `sbm-types`; add `ComponentManifest`, `TrustKeySet`, `ComponentLedger` (split `entries` + `slots` with `pinned_override` & `prev_ref`), `ComponentQuarantine`, `UefiTrialMeta`, `UefiUiBootState`, `AppearanceConfig`, `BackingDiskIdentity`, `RuntimeComponentState`, `COMPONENT_SIGNING_DOMAIN_V1`, `SignableComponent` (`#[serde(skip_serializing_if = "Option::is_none")]`), and `component_signing_preimage()` in `sbm-protocol` (clean acyclic DAG `sbm-types` -> `sbm-protocol` -> `sbm-verify`); create `sbm-common/crates/sbm-verify` (`ed25519-dalek 3.0.0` `["alloc","zeroize","fast"]`, `sha2 0.11`, `#![no_std]` + `alloc` + `#![forbid(unsafe_code)]`, token pre-scanner duplicate-key-rejecting `parse_strict_json`, `PeEfi`/`ElfStaticMusl`/`JsonBundle`/`QoiImage` validators, `sign` feature with CSPRNG); publish `test-vectors/component-signing.v1.json`; bump pinned `sbm-common` rev & `sha2 0.11` across ALL 5 repos (including `sbm-server/Cargo.toml:21`). | `cargo test` (`no_std` + `std` + UEFI target compile), `cargo clippy --all-targets -- -D warnings`, golden test vectors including tamper, duplicate-key (`BTreeMap` & struct), and malleability rejection. |
| **2. Read-Only TCB, Boot Verifier & PID-1 Supervisor** | `sbm-core` | Add `crates/sbm-component-boot` (`#![forbid(unsafe_code)]`, `rustix 1.1`, `sbm-verify`, complete PID-1 zombie reaper + shutdown signals + ordered `cored -> ui` readiness + `sbm-ui` `uid=990` spawn + `exit 75/76/77` handling + `/run/sbm/components/ram/cored.sig.json` lifecycle + `/run/sbm/lan-active` emission); update `scripts/build-alpine-core.py` (RO `dm-verity` `/usr`, `/lib`, `/sbin`; pre-create `/efi` and `/opt/desktop` in SquashFS; add `unshare` & `chroot` to `bb_links` `1104-1127`; add `video`/`input`/`tty`/`sbm-ui` groups & `sbm-ui` `uid=990` user; unlock `sbm` shadow entry `1154` from `!` to `*`; `/etc/mdev.conf` with ERE `[0-9]+` + `mdev -d`; explicit `PidFile /run/sshd.pid`; update `recovery-console` hint `1419` to `ssh sbm@...`; update line `1339` to `/run/sbm/ui/screen.qoi`; `/run/sbm/backing-disk-identity.json` in initrd; 96 MiB min standalone ESP; `/usr/lib/sbm/release` epoch/ABI/build_unix fields; embedded `release-keys.json`; `exec 3>&-` then `exec sbm-component-boot supervise`; update `install-desktop` to copy `/etc/apk/{repositories,keys}` and run `apk --root /opt/desktop --initdb -U add ...` including `xinit`/`xterm`/`font-dejavu` with pinned Alpine keys & NO `--allow-untrusted`, launched via `unshare -m` + `chroot /opt/desktop /usr/bin/startx`). | Mock tmpfs/ESP unit tests; QEMU boot tests: `ssh sbm@...` pubkey login succeeds, tampered binary rejected, `pinned_override` rollback & cross-scope `.prev` fallback survive reboot, crash-loop auto-rollback to `.prev` and `base`, USB-unplug resilience, `sbm-ui` device/hotplug access (`fb0`, `input`, `tty0/1`) while `/dev/tty` stays `0666`, headless `ui/ready`, `exit 76` KMS switch, `exit 77` root shell + clean UI respawn, clean `poweroff`/`reboot` via PID 1. |
| **3. Daemon API, Privilege Separation, Hardening & Recovery UI** | `sbm-core` | Upgrade `sbm-cored` to `rustix 1.1` (features `["std","net","fs","mount","process","system","termios"]`) and drop `rustix 0.38.44` from `sbm-recovery-ui/Cargo.toml:18`; update `sbm-cored::peer_allowed()` (`lib.rs:1349-1357`) for `uid ∈ {0, 990, 1000}`, replace `!root_peer(&stream)` (`lib.rs:120`, removing `1337-1346`) with `is_local_console_peer(&stream)`, and update `delayed_systemctl()` (`lib.rs:1229-1254`) to signal PID 1 (`SIGINT`/`SIGUSR2`); update `launch_gparted` (`lib.rs:565-641`) for `/opt/desktop` chroot `startx` on direct-fb Alpine and `tool_catalog()` (`sbm-runtime/src/ipc.rs:298-299`) for `/opt/desktop/usr/libexec/gpartedbin`; delete `try_mount_sbm_labeled_esp()` & `/run/sbm/boot-efi` from BOTH `lan_ota.rs:259-281, 1549-1615` AND `lib.rs:46, 186, 789, 805`; default `render_lan_sshd_dropin` (`lan_ota.rs:541`) to `PermitRootLogin no` / `AllowUsers sbm` + `PidFile /run/sshd.pid`, add `#[serde(default)] allow_root_ssh: bool` to `RemoteProvisionConfig` (`lan_ota.rs:86-105`, ignored when `SBM_PRODUCTION_TRUST=1`), and update `lan_ota.rs:151` (`allowed_users`); add `crates/sbm-cored/src/components.rs` (`/v1/components/*`, `SBMC` framing with `verify_strict` before payload alloc, `flock` on `/run/sbm/{internal-install,boot-esp,bootnext,components/mutation}.lock`, `efivarfs` 4-byte-header-checked `SecureBoot` & `SbmTrialConfirmed`/`SbmUiTrialConfirmed`, `policy.one_shot = "sbm-core:slot-a"` on trial `--reboot`, `/run/sbm/components/ram/<id>.sig.json` lifecycle, orderly exit-75 self-reload, idempotent `sshd`, `/run/sbm/lan-revoked`); harden `lan_ota.rs` (conn/header caps, status phrases, allowlisted `/v1/ctl`, `410 Gone` for `/v1/ota/{uefi,bundle,core}`); update `remote_screen.rs:17` (`SCREEN_QOI_PATH = "/run/sbm/ui/screen.qoi"`), `remote_screen.rs:40-45` & `theme.rs:36-92` to shared `/run/sbm/appearance.json` (deleting direct ESP reads) and `0640 root:sbm` runtime files; update `sbm-runtime/src/ipc.rs` (`Hello`, `WifiScan`, `WifiConnect { ssid, psk, hidden }` with `boot-esp.lock`, `InstallDesktop`, `SetFbconBound`, `SetAppearance`, `components`) and `sbm-recovery-ui` (`sbm-ui` user, `/run/sbm/ui/{screen.qoi,ready}`, tag `RemoteKey`/`RemoteClick`, `exit 76` at `main.rs:2337,2374`, `exit 77` for `F2` shell, `ssh_panel.rs:108,648` -> `sbm`, `DEV-SIGNED` badge, Components panel + Reset button); update `sbm-ctl.rs:38-50` to IPC `InstallDesktop`. | `cargo fmt --all -- --check`, `cargo clippy --all-targets -- -D warnings`, `cargo test`, headless UI render tests, unprivileged `sbm-ui` + `peer_allowed` + `InternalInstall` integration test, live LAN API + `ram -> promote` + crash-loop integration tests. |
| **4. CLI, Keygen, `maintenance.rs`, `live.rs` & `ota.rs`** | `install`, `sbm` | Add `sbm-manager-cli component {keygen,trust-export,sign,deploy,promote,rollback,reset,status}` (with `--asset-name`, `--allow-downgrade` on `promote`, and smart default `--sequence`) using `sbm-verify` (`sign` feature); update default SSH user to `"sbm"` in `sbm-manager-cli/src/{remote.rs:454,main.rs:328}` and `sbm-manager/src/main.rs:2055`; update `SBM Manager` dev-key provisioning (`EFI/sbm/trust/dev-keys.json`); update `sbm-live/src/live/maintenance.rs` (BOTH dir allowlist `66-72` AND file/prefix allowlist `90-99` + `check_files` signed loader + uninstall); update `live.rs` (inline `InstallOptions` into `Request::Prepare` before adding `#[serde(deny_unknown_fields)]`, `boot_files`, `source_key` with both ledgers, separate `carryover_files` counted in `esp_bytes`, `dev_components_ack`); update `live/ota.rs` (`flock(/run/sbm/bootnext.lock)`, fixed-size ESP pre-flight headroom + epoch/ABI filtering in `preserve_configs` preserving both ledgers); update `sbm-ctl.rs:163-201` confirmation flow; add `just deploy <comp> <mode>` recipes to `sbm/justfile`. | `cargo test`, `cargo fmt --all -- --check`, `cargo-zigbuild clippy -p sbm-live --target x86_64-unknown-linux-musl --all-targets -- -D warnings`, maintenance/repair/uninstall & fixed-size OTA carryover tests after component deploys. |
| **5. UEFI Enforcement, Trial Guard & Shared Appearance** | `sbm-uefi` | Add `sbm-verify` + compile-time `UEFI_BASE_ABI`/`UEFI_BASE_EPOCH_*`/`UEFI_BUILD_UNIX` (`build.rs`); remove early watchdog disarm at `sbm-app/src/main.rs:54` (disarm only after GOP+blit+confirm or pre-chainload); add `chainload_verified_buffer()` (`ExactDevicePath` + `SourceBuffer` + `LoadOptions` `sbm-ui-role=...;sha256=...;build_id=...[;nonce=...]`) to `sbm-app/src/chainload.rs`; skip `uefi-ui` delegation unconditionally when running as `uefi-boot.trial.efi`; add parent-dir `flush()` in `UefiVolume::{write,rename,remove}` (`volume.rs:234-280`) and `persist::read_durable_bounded()`; enforce signed `uefi-ui` (`<arch>/ledger.json` + `active_key_scope` + `pinned_override` + `prev_ref`, `quarantine.json`, `trial.armed`, `boot-state.json`, 60s `cstr16!` watchdog, volatile `SbmUiTrialConfirmed` written before `boot_entry()`), signed `uefi-bundle` & `uefi-logo` (`common/ledger.json` ≤ 64 KiB); delete unsigned `custom_ui_efi` & `\EFI\SBM\logos\`; update `discover.rs:732` prefix-skip (`\EFI\SBM\COMPONENTS\`, `\EFI\SBM\SBM-*.EFI`, `\EFI\BOOT\BOOT*.EFI`), trial `SbmTrialConfirmed` volatile EFI var, `TRIAL`/`DEV-SIGNED` header pills, and shared `appearance.json` read/write. | `cargo test`, OVMF QEMU tests: signed `uefi-ui` loads without recursion, `uefi-boot` trial succeeds even when persistent `uefi-ui` is installed, tampered `uefi-ui`/`bundle`/`logo` rejected, trial sets `SbmTrialConfirmed`/`SbmUiTrialConfirmed` (with `build_id` + `trial_nonce`) & auto-reverts on hang, 2-crash fallback to `.prev`/built-in, `pinned_override` rollback persists across reboot, Secure Boot signed vs unsigned tests. |
| **6. One-Time Base Image Rollout & HP Validation** | `sbm-core`, `docs` | Rebuild one base Recovery Linux image (`build-alpine-core.py`), deploy once to HP USB, verify <5s signed `ram`, `trial`, and `storage` deploys + UEFI↔Recovery appearance sync on HP bare metal. Promote proposal to ADR-015 + normative Spec 08 (or Spec 07 §17b). | Bare-metal HP validation report in `docs/hardware/hp-pavilion-16-baremetal-notes.md`. |

---

## 13. Red-Team Convergence Audit Trail

This specification was hardened through five consecutive independent adversarial red-team rounds verified directly against the codebase (`sbm-common`, `sbm-core`, `sbm-uefi`, `install`, `sbm`, `sbm-server`, `docs`):

| Round | Focus | Findings | Key Issues Resolved |
|---|---|---|---|
| **Round 1** | Security/Crypto + Systems/Reliability (2 independent red-teamers) | **44** (18 Security, 26 Systems) | Replaced writable `/` overlayfs with RO `dm-verity` `/usr` & `/sbin`; unified `ed25519-dalek 3.0.0` + `sha2 0.11` + `sbm-verify`; closed BadUSB TOCTOU (`LoadImage(ExactDevicePath, SourceBuffer)`); replaced BusyBox supervisor with Rust PID-1 `sbm-component-boot supervise`; added BitLocker/Secure Boot gates, GPT Disk GUID + `PARTUUID` ESP resolution, two-phase FAT32 commits + `.new` reconciliation, `flock` coordination, and HTTP hardening. |
| **Round 2** | Second-order integration & codebase verification | **18** (5C, 5H, 6M, 2L) | Pre-created `/efi` & `/opt/desktop` in SquashFS; multi-asset `uefi-logo` keying + `.prev`; `pinned_override` so `rollback(to=prev)` survives reboot; removed early `sbm-app` watchdog disarm; added `LoadOptions` contract, volatile `SbmTrialConfirmed`/`SbmUiTrialConfirmed` with random `trial_nonce`, UEFI `build.rs` compile-time floors, `persist::read_durable_bounded`; privilege-separated `sbm-ui` (`uid=990`) + `exit 77` root shell + `PermitRootLogin no`; OS-level `flock(/run/sbm/bootnext.lock)`; deleted legacy `try_mount_sbm_labeled_esp()`; fixed `sbm-live` carryover & fixed-size OTA ESP pre-flight; added `#![no_std]` duplicate-key JSON pre-scanner. |
| **Round 3** | Deep runtime/compile verification of v3 mechanisms | **13** (3C, 6H, 3M, 1L) | Updated `sbm-cored::peer_allowed()` for `uid=990`; added `video`/`input`/`tty` groups + `/etc/mdev.conf` + `mdev -d`; switched `/opt/desktop` to `unshare -m` + `chroot` for Xorg/GParted; skipped `uefi-ui` delegation inside `uefi-boot.trial.efi`; mandated Linux `efivarfs` 4-byte `[6,0,0,0]` attribute check; split `common/ledger.json` (64 KiB) + `<arch>/ledger.json` (16 KiB) with cross-scope `prev_ref`; wired `delayed_systemctl()` to PID-1 signals; updated all 5 hardcoded `"root"` SSH callers to `"sbm"`; inlined `InstallOptions` before `#[serde(deny_unknown_fields)]` on `sbm-live::Request`. |
| **Round 4** | End-to-end codebase & state-machine audit of v4 | **7** (1C, 3H, 3M, 0L) | Unlocked `sbm` shadow entry (`!` -> `*`) for non-PAM Alpine OpenSSH; completed `/opt/desktop` chroot (`bb_links` `unshare`/`chroot`, `/etc/apk/{repositories,keys}`, direct-fb `launch_gparted`, `tool_catalog()`); added `;build_id=` to `LoadOptions`; aligned `--allow-downgrade` across `trial`/`promote`; switched `/etc/mdev.conf` to ERE `[0-9]+` (protecting `/dev/tty`); closed cross-scope `pinned_override` leak & `/run/sbm/components/ram/<id>.sig.json` lifecycle; addressed `root_peer`, `BOOT_EFI_MOUNT` in `lib.rs`, and `WifiConnect.hidden`. |
| **Round 5** | Final convergence audit of v5 | **2** (0C, 0H, 1M, 1L) | Resolved `sbm-types` ↔ `sbm-protocol` cyclic dependency by placing `ComponentManifest` & schemas in `sbm-protocol` (keeping leaf enums in `sbm-types`); added `"termios"` to `sbm-cored`'s `rustix 1.1` features for `tcflush`. **Converged (0 Critical, 0 High, 0 Medium).** |
