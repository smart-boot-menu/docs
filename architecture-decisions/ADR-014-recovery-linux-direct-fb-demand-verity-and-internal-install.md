# ADR-014: Recovery Linux Naming, Zero-Bloat Demand-Paged Direct-Framebuffer GUI, Built-In Browser Remote Screen, UEFI Loading Feedback, and Internal NVMe Install Roadmap

- **Status:** Accepted (Supersedes ADR-013's "zero remote GUI screen" trade-off and ADR-003's default Fedora/Wayland/Iced footprint for x86_64 recovery media)
- **Date:** 2026-11-28
- **Related:** ADR-001, ADR-002, ADR-003, ADR-006, ADR-010, ADR-011, ADR-012, ADR-013

## Context

Bare-metal testing on physical hardware (`HP Pavilion Gaming Laptop 16-a0xxx`, see [`hardware/hp-pavilion-16-baremetal-notes.md`](../hardware/hp-pavilion-16-baremetal-notes.md)) exposed four product and engineering realities:

1. **Naming clarity:** Calling the Alpine rescue OS `"SBM Core"` in boot menus, status screens, and installer UI confused operators. Its user-facing name MUST be **`Recovery Linux`** (while internal crate/repository names such as `sbm-core`, `sbm-cored`, and `BootTargetKind::SbmCore` remain stable for wire compatibility).
2. **Mathematical floor for RAM & boot time:**
   - Pre-loading a desktop compositor (Wayland/`labwc` + Mesa + GTK3/GParted + Iced) into RAM or copying ~200+ MiB of SquashFS (`sbm.toram=always`) inflated RAM usage (~526 MiB in QEMU) and slowed USB boot.
   - PCIe Wi-Fi NICs (e.g., Realtek RTL8822CE) have no UEFI SNP/UNDI drivers, so wireless networking and LAN OTA remain in Recovery Linux rather than `sbm-uefi`.
   - At the same time, a terminal-only recovery OS is too intimidating for non-expert users; Recovery Linux needs a crisp local GUI AND zero-install remote GUI access without paying a desktop-environment boot-time tax.
3. **Visual feedback during UEFI chainload:** Loading a ~19.4 MiB UKI over USB + streaming SHA-256 verification + `UEFI LoadImage` + `quiet` kernel init previously left the static UEFI boot menu frozen on screen for ~20–30s with no feedback.
4. **Moving off USB onto the internal NVMe SSD:** Now that Wi-Fi LAN OTA (`:7483`) is proven on bare metal, the next milestone is installing SBM persistently onto internal NVMe/SATA storage directly from a guided Recovery Linux GUI (obeying ADR-006 / ADR-010 / ADR-011 safety invariants).

## Decisions

### 1. User-Facing Terminology
- All user-facing strings in `sbm-uefi`, `sbm-core`, and `install` (`SBM Manager` / `sbm-manager-cli`) MUST refer to the rescue OS as **`Recovery Linux`** (never `"SBM Core"` or `"SBM Core Slot A"`).
- **Boot UEFI App** lists discovered firmware apps and loaders. It includes **Return to Smart Boot Menu (UEFI)** and per-entry launch logs. Recovery Linux and UEFI correlate their events by request ID. [Boot policy and launch diagnostics](../specifications/02-boot-policy-and-commands.md#return-to-the-picker-and-launch-diagnostics)

### 2. Zero-Bloat Alpine Musl `Recovery Linux` Stack (`sbm-core`)
- **Native macOS/Linux builder (zero QEMU Linux VM):** `sbm-core/scripts/build-alpine-core.py` builds the Recovery Linux UKI (`~19.4 MiB`), SquashFS (`~202 MiB` zstd-15), and dm-verity hash tree natively on the host without spawning a 4–5 GiB QEMU builder VM.
- **Demand-paged dm-verity (`sbm.toram=demand` / `demand-verity`):** Rather than copying the entire SquashFS (mostly unused `linux-firmware` blobs) into tmpfs at boot, the initrd mounts the SquashFS directly through `dm-verity` so the kernel page cache faults in only the blocks actually used (~39 MiB cached / ~330 MiB total RAM on a 16 GiB laptop; ~129.6 MiB in QEMU).
- **USB boot speed:** Initrd probes USB host controllers (`xhci-pci`, `xhci-hcd`, `ehci-pci`, `usb-storage`, `uas`) first and passes `usb-storage.delay_use=0` on the kernel command line.
- **Pure-Rust direct-`/dev/fb0` GUI (`sbm-recovery-ui`, ~1.7 MiB static musl):**
  - Renders directly to `/dev/fb0` (`simpledrm`) with zero Wayland/X11/Mesa/GTK/Qt overhead, using `#![forbid(unsafe_code)]` (except where strictly scoped in platform code; `sbm-recovery-ui` itself enforces `#![forbid(unsafe_code)]`).
  - A portable system with an Intel boot display and no backlight interface can load `i915` in the background. The UI follows the replacement framebuffer. **Overview & Boot** adjusts the kernel backlight through `sbm-cored`, which applies 100% when it first finds a supported panel. The image carries Intel display power-management firmware.
  - The header shows status messages and keyboard shortcuts above the main content.
  - Unbinds the framebuffer console and silences `tty1` echo while owning `/dev/fb0`. Opening the local root shell clears the GUI before the text console takes over. The browser shows that the local shell is open until the GUI returns.
  - Supports I2C-HID / clickpad touchpads via `/sys/class/input/<eventN>/device/properties` (`INPUT_PROP_POINTER` / `INPUT_PROP_BUTTONPAD`), translating `EV_ABS` (`ABS_X`/`ABS_Y` and `ABS_MT_POSITION_X`/`ABS_MT_POSITION_Y`) into smooth relative pointer deltas + tap-to-click + physical clickpad `BTN_LEFT`, with 500ms `/dev/input` hotplug rescanning.
- **Built-In Browser Remote Screen (`:7483/screen`):**
  - `sbm-recovery-ui` writes atomic QOI framebuffer snapshots to `/run/sbm/screen.qoi` and reads injected remote input events from `/run/sbm/remote-input.jsonl`.
  - `sbm-cored` serves an authenticated, zero-dependency HTML5 `<canvas>` QOI viewer at `GET /screen`, `GET /v1/screen/frame`, and `POST /v1/screen/input` on `:7483` (opened via `sbm-manager-cli remote screen`).
  - `sbm-manager-cli remote screenshot --out recovery-screen.png` fetches an authenticated frame and saves it as PNG on the host.
  - When SSH is enabled, **Logs & Shell** shows the current ED25519 host fingerprint for client verification.
  - Remote-enabled provisioning saves a per-pairing SSH host key on the boot ESP and keeps a private backup in SBM Manager. Restoring the same pairing on reflash preserves the identity. A full SSD install inherits the USB identity or creates one while migrating legacy SSH settings. Full USB OTA copies the saved identity to the updated ESP. Recovery Linux loads the provisioned key for SSH and reports a missing or invalid key as a provisioning error. The key is accessible through physical access to the medium.
  - This supersedes ADR-013's "zero remote GUI" restriction while preserving ADR-013's exact security model (opt-in `remote.json`, constant-time SHA-256 bearer token auth, instant revocation, zero VNC/RDP/RustDesk/Wayland bloat).
- **Opt-In Desktop / GParted Only:**
  - A full graphical desktop + GParted is strictly opt-in — downloadable at image build time (`SBM_WITH_DESKTOP=1`) or on demand after boot via `/usr/lib/sbm/install-desktop` (triggered from the `Install Desktop / GParted` button in `sbm-recovery-ui`). Default Recovery Linux boots without desktop bloat.

### 3. Responsive UI and Boot Handoff

**SBM interfaces must acknowledge input promptly and show the current state throughout long operations.** Keep event handling and repainting available while work runs. Show measured progress when the amount of work is known and an active status with the current step when it is unknown. Give bounded waits a clear outcome and offer recovery or cancellation when it is safe. Show completion only after the displayed operation actually finishes.

Firmware calls can take exclusive control of execution and the display. Paint a named wait state before entering a blocking firmware call or transferring control. UEFI reports verification progress as it reads the UKI and shows **Starting Recovery Linux** for the handoff. Recovery Linux displays startup status as soon as it owns a usable local display and replaces that status with the management UI or a diagnostic. Normal startup proceeds without an extra keypress.

Use the existing GOP and Linux console or framebuffer for this feedback. Keep the demand-paged verity boot path and its memory target.

### 4. Guided Internal NVMe/SATA Installation

- Alpine's module pruning retains the full `modules.dep` closure. `sbm-init` probes `vmd` and `nvme`. On the HP, restoring `hwmon.ko.gz` allowed `nvme-core` to load and exposed the NVMe disk.
- **Drives & Health → Install SBM to Internal Drive** inspects the live layout read-only. Choose a full or UEFI-only install, reuse an eligible ESP or create a dedicated one, and optionally place the group of new partitions at either edge of a selected free region. The review displays the current and proposed layouts, including all partitions and detected filesystems.
- The installer warns when placing SBM at the start of the disk could require moving or resizing filesystems. **Prepare space** creates room after a supported partition and requires a separate review and a current backup. Moving a partition's start is outside the guided resize flow.
- `sbm-live` runs inside Recovery Linux. It revalidates `DiskIdentity` and the GPT digest before applying the locally confirmed plan, records a binary GPT backup with `sgdisk`, writes under `EFI/sbm`, and registers the specific loader using `efibootmgr`. The install receipt records the files, created partitions, and firmware change for repair, uninstall, and rollback. Existing Windows, GRUB, and rEFInd files are preserved. [Storage and installation plans](../specifications/04-storage-and-installation-plans.md)
- The full install uses either the verified boot USB or a verified x86_64 raw image staged in Recovery Linux RAM. The UEFI app is a file on an existing or dedicated ESP; Recovery Linux data and its dm-verity hash tree are separate partitions. The small hash-tree partition holds integrity metadata, not a second OS image. An image-sized GPT is accepted for read-only source access on a larger USB after verifying both image headers. An internal target still requires a GPT that matches the physical disk.
- Build `26.11.28#23` passed media verification and a read-only full-install preview on the HP's NVMe. Bare-metal application of the plan and a cold boot from the internal SSD still need to be verified. [HP validation notes](../hardware/hp-pavilion-16-baremetal-notes.md)

## Consequences

- **Positive:** Recovery Linux boots rapidly with ~39 MiB SquashFS page cache, full local touchpad + framebuffer GUI, zero-dependency browser remote screen, instant Wi-Fi OTA, and live UEFI loading feedback.
- **Operational invariant:** Any kernel module pruning in `build-alpine-core.py` MUST resolve full `modules.dep` dependency closure so drivers like `nvme` (`hwmon.ko.gz`) never silently fail to load on bare metal.
