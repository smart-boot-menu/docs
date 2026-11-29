# ADR-013: Modular Pluggable UEFI UIs, Headless SSH Remote Recovery, Shared `@g-ai/rc` Internet Pairing, and LAN OTA Updates

- **Status:** Accepted (partially superseded by [ADR-014](ADR-014-recovery-linux-direct-fb-demand-verity-and-internal-install.md) for built-in `:7483/screen` browser remote screen and Recovery Linux direct-`/dev/fb0` GUI)
- **Date:** 2026-11-28
- **Related:** ADR-002 (Graphics & GUI Separation), ADR-007 (Remote Management & Security), ADR-012 (Profiles, Modularity & UX), ADR-014 (Recovery Linux & Internal Install)

## Context

After achieving first bare-metal UEFI graphical boot on physical hardware (`EXP-HW-HP01`), three architectural requirements surfaced immediately:

1. **Modular UEFI Boot Menu UIs:** Users and developers need to choose between built-in UEFI UI frontends (defaulting to the latest Hardware Dashboard Bento UI with Compact/Detailed views, QR brand tile, and cached QOI hardware logos) and optionally drop in their own custom `.efi` UI frontend without rebuilding SBM Core or re-flashing the recovery OS.
2. **Remote Access Purpose & Minimal Attack Surface:** The primary goal of remote access in SBM Core is enabling an engineer or LLM assistant to diagnose and repair a broken OS install remotely (`lsblk`, `efibootmgr`, `blkid`, filesystem checks, Windows BCD / Linux boot repair, `sbm-ctl`). After evaluating RustDesk (requires PipeWire + WirePlumber + `xdg-desktop-portal-wlr` + non-Fedora upstream binaries, adding ~40–80 MiB and Wayland portal consent friction) and `wayvnc` on LAN, we decided **no remote GUI desktop is exposed over the network**. **Headless pubkey-only SSH + an authenticated Control/Diagnostics/OTA API** provides strictly better utility for LLM-assisted and human recovery with minimal footprint and attack surface.
3. **Zero-Unplug Development Iteration (OTA) & Future Internet Pairing:** Repeatedly unplugging and re-flashing a USB stick during bare-metal development is too slow. Inspired by `esp32-tools/esp32-bios` (`bios_mdns`, `bios_crypto` constant-time SHA-256 verification, and streaming atomic OTA updates), SBM Core needs a LAN OTA mechanism for UEFI binaries, bundles, and Core UKIs. Over the Internet, remote pairing should not reinvent a bespoke protocol — it should extract and share the one-use pairing primitive from `0sfs/rc/src/pairing.ts` into the common `g-ai` ecosystem (`@g-ai/rc/pairing`).

## Decisions

### 1. Pluggable UEFI UI Configuration (`\EFI\SBM\bundle.json`)

`sbm-app` reads `\EFI\SBM\bundle.json` on the boot ESP at startup:
- `ui`: selects the active built-in frontend:
  - `hardware-compact` *(default)* — Bento Hardware Dashboard (Compact 4-slot drive view, QR tile, QOI CPU/GPU badges, live `v` / `l` / `h` hotkeys)
  - `hardware-detailed` — Bento Hardware Dashboard (Detailed partition/LBA map)
  - `schematic` — Hardware schematic layout
  - `storage` — Partition-first storage inspector
  - `classic` — Qualified 0.0.1 card-grid UI
- `custom_ui_efi`: optional ESP-relative path (e.g. `\EFI\SBM\ui\custom.efi`). When present on the boot ESP, `sbm-app` chainloads it directly; if absent or if it returns/fails, `sbm-app` falls back cleanly to the built-in UI.
- **Hardware Logo QOI Cache:** `sbm-manager-cli` verifies selected AVIF badges from `hardware-logos/index.json` by SHA-256 and transcodes them to uncompressed QOI (`\EFI\SBM\cache\logos\<id>.qoi`) so `sbm-gfx` (`no_std`, zero-`unsafe`) renders crisp vendor CPU/GPU badges at UEFI boot time.

### 2. Wi-Fi Auto-Connect (`\EFI\SBM\wifi.json`)

- `SBM Manager` / `sbm-manager-cli current-wifi --with-password` detects the host Mac's active Wi-Fi network (using `networksetup -listpreferredwirelessnetworks` + OS-consented Keychain lookup) so the user can pre-configure recovery Wi-Fi with one click.
- On `sbm-core` boot, `sbm-cored` translates `\EFI\SBM\wifi.json` into `0600` `/var/lib/iwd/<ssid>.psk` (or `.open`) profiles using `iwd`'s exact SSID filename encoding and restarts `iwd.service`.

### 3. Headless SSH + Authenticated LAN Control & OTA (`\EFI\SBM\remote.json`)

- **Strict Opt-In & Zero Remote GUI:** If `\EFI\SBM\remote.json` is absent or `lan_enabled` is false, zero LAN listeners are started. No VNC, RDP, or RustDesk listener is opened on LAN.
- **mDNS Discovery:** `systemd-networkd` and `systemd-resolved` enable `MulticastDNS=yes`, advertising `<hostname>.local` (default `sbm-recovery.local`).
- **Headless SSH (`sshd`):** Activated only when `ssh_enabled` is true and at least one valid OpenSSH public key (`ssh-ed25519`, etc.) is provisioned. Enforces `PubkeyAuthentication yes`, `PasswordAuthentication no`, `KbdInteractiveAuthentication no`, and `PermitRootLogin prohibit-password`.
- **Authenticated HTTP/1.1 Control, Diagnostics & OTA (`:7483`):**
  - The USB ESP stores **only** `auth_token_sha256` (never the raw bearer token). The operator's host stores the raw 256-bit token locally in `~/Library/Application Support/SBM-Manager/sticks.json` (`0600`).
  - Every authenticated endpoint verifies `Authorization: Bearer <token>` against `auth_token_sha256` via constant-time byte comparison (`constant_time_eq`).
  - Endpoints:
    - `GET /v1/health` — minimal readiness/discovery metadata
    - `GET /v1/status` — live `SystemSnapshot`, LAN IPs, mDNS host, OTA state
    - `POST /v1/ctl` — executes `ClientRequest` JSON against `sbm-cored`
    - `POST /v1/diag` — read-only boot/partition audit (`lsblk`, `efibootmgr -v`, `blkid`)
    - `POST /v1/ota/uefi` — verifies `X-SBM-SHA256` + PE32+ machine arch (`0x8664`/`0xAA64`), backs up `BOOTX64.EFI` -> `.prev`, atomically replaces via temp+fsync+rename, optional `?reboot=1`
    - `POST /v1/ota/bundle` — atomically updates `EFI/SBM/bundle.json`, `EFI/SBM/ui/custom.efi`, or `EFI/SBM/cache/logos/*.qoi`
    - `POST /v1/ota/core` — streams UKI directly to `slot-a/*.new` while hashing SHA-256 (low RAM), verifies PE32+ + digest, atomically swaps with `.prev` backup, and updates `EFI/sbm/recovery/manifest.json`
    - `POST /v1/reboot` — clean reboot
- **Immediate Revocation:** Pressing **Disable** in `sbm-ui` (or sending `ClientRequest::RemoteDisable`) immediately flips the API kill switch, stops `sshd.service`, and deletes runtime drop-ins and `authorized_keys`.

### 4. Internet Remote Pairing Architecture -> Shared `g-ai` Component (`@g-ai/rc/pairing`)

Transport 2 (Internet / cross-NAT headless remote recovery) will **not** introduce a separate third-party remote-desktop protocol. Instead, we will extract the one-use invitation/pairing mechanism from `0sfs/rc/src/pairing.ts` into the shared `@g-ai/rc` repository (with a tiny matching Rust client crate `g-ai-rc-pairing` for `sbm-cored` & `sbm-manager-cli`):

- **Shared Protocol Primitives (from `0sfs/rc/src/pairing.ts`):**
  - 256-bit one-use `joinSecret` (`createJoinSecret`) and random `sessionId` (`createSessionId`)
  - Short-lived invitation window (`INVITATION_TTL_MS = 120_000`, single redemption, consumed on first join)
  - Explicit origin policy (`private-host` LAN vs HTTPS relay origin)
- **How SBM Uses `@g-ai/rc/pairing` Over the Internet:**
  1. The user on the broken laptop clicks **Start Internet Support Session** in `sbm-ui` (or boots with a one-shot pairing token).
  2. `sbm-cored` opens an outbound TLS/WebSocket connection to the `g-ai` relay (no inbound firewall ports required) and displays a short 120-second one-use pairing code / QR on screen.
  3. The helper (or LLM via `sbm-manager-cli`) redeems the one-use invitation, establishing an end-to-end authenticated tunnel carrying **only** the SSH stream and `:7483` Control/Diagnostics/OTA API.
  4. The session stays visibly badged on `sbm-ui` with a single-click **Revoke** button and automatically terminates on reboot.

## Consequences

- **Positive:** Zero Wayland/PipeWire/RustDesk bloat; image size stays lean for RAM-only (`toram`) boot; LLM and human operators get full headless SSH + structured diagnostics + 5-second Wi-Fi OTA iteration; Internet pairing reuses proven `0sfs` / `@g-ai/rc` security primitives across `g-ai` projects.
- **Trade-off:** No remote graphical screen-sharing over LAN or WAN by default. Operators rely on SSH, `sbm-ctl`, and structured JSON diagnostics (which cover 100% of OS boot/partition repair workflows).
