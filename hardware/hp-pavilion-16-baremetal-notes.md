# Bare-Metal Notes: HP Pavilion Gaming Laptop 16-a0xxx (`EXP-HW-HP01`)

**Last Updated:** 2026-11-28  
**Hardware:** HP Pavilion Gaming Laptop 16-a0xxx  
**CPU:** Intel Core i5-10300H @ 2.50 GHz (Comet Lake-H, 8 threads)  
**RAM:** 16 GiB (`16,146,524 KiB`)  
**GPUs:** Intel UHD Graphics (`8086:9bc4`, CometLake-H GT2) + NVIDIA GeForce GTX 1650 Mobile / Max-Q (`10de:1f99`)  
**Display (UEFI GOP / `simpledrm`):** `1920×1080`, 32bpp, stride `7680`  
**NICs:** Realtek RTL8822CE 802.11ac PCIe Wi-Fi (`10ec:c822`, `wlan0`), Realtek RTL8111/8168 GbE (`10ec:8168`, `eth0`)  
**Touchpad:** Elan I2C-HID (`ELAN072E:00 04F3:3167`, ACPI `ELAN072E:PNP0C50:` on Intel Comet Lake I2C `#0`/`#1` `8086:06e8`/`8086:06e9`)

---

## 1. Storage & UEFI Boot Inventory (Observed Live 2026-11-28)

### Internal & Removable Block Devices
1. **NVMe SSD (`02:00.0`):** `Phison Electronics Corporation E12 NVMe Controller [1987:5012]`
   - Contains existing GPT ESP `partition 5` with `GRUB` (`\EFI\GRUB\grubx64.efi`) and `rEFInd Boot Manager` (`\EFI\refind\refind_x64.efi`).
   - **CRITICAL BLOCKER FOUND IN `26.11.28#8`/`#9`:** `modprobe nvme` failed with:
     ```text
     modprobe: ERROR: path=/lib/modules/6.12.119-0-lts/kernel/drivers/hwmon/hwmon.ko.gz error=No such file or directory
     modprobe: ERROR: could not insert 'nvme': Unknown symbol in module
     ```
     `nvme-core.ko.gz` depends on `drivers/hwmon/hwmon.ko.gz`, which was pruned during Alpine rootfs trimming in `sbm-core/scripts/build-alpine-core.py`. The builder now retains the transitive `modules.dep` closure and `sbm-init` probes `vmd` and `nvme`. Build #20 detected the NVMe.
2. **SATA HDD/SSD (`00:17.0`, `/dev/sda`, `931.5G`):**
   - `sda1` `128G` NTFS (`sata-ntfs`)
   - `sda2` `256G` exFAT (`sata-exFAT`)
   - `sda3` `128G` F2FS (`sata-F2FS`)
   - `sda4` `100M` VFAT (`W10-BOOT` — Windows Boot Manager `\EFI\Microsoft\Boot\bootmgfw.efi`)
   - `sda5` `16M` (Microsoft Reserved)
   - `sda6` `546M` NTFS (`w10-diag`)
   - `sda7` `221.3G` NTFS (`sata-ntfs-w10`)
3. **SBM USB Stick (`/dev/sdb`, `29.9G`, `Flash Drive`):**
   - `sdb1` `256M` VFAT (`SBM`, mounted `/efi`)
   - `sdb2` `203M` SquashFS (`root-x86-64` -> `/dev/mapper/sbm-root`)
   - `sdb3` `2M` `DM_verity_hash` (`root-x86-64-verity`)

### Existing Firmware `BootOrder` (via `efibootmgr -v`)
- `BootOrder: 0003,0001,0000,0008,0007,9999,0002`
  - `Boot0000*` Windows Boot Manager (`sda4`, `\EFI\Microsoft\Boot\bootmgfw.efi`)
  - `Boot0001*` GRUB (NVMe p5, `\EFI\GRUB\grubx64.efi`)
  - `Boot0002` Ubuntu (inactive)
  - `Boot0003*` rEFInd Boot Manager (NVMe p5, `\EFI\refind\refind_x64.efi`)
  - `Boot0007*` Internal Hard Disk (SATA)
  - `Boot0008*` Solid State Disk (NVMe)
  - `Boot9999*` USB Drive (UEFI)

---

## 2. Empirical Hardware Fixes Verified Live

| Issue Observed on HP Laptop | Root Cause | Permanent Fix |
|---|---|---|
| **NVMe SSD invisible in `lsblk`** | `nvme-core.ko.gz` depends on `drivers/hwmon/hwmon.ko.gz`, which was pruned in `build-alpine-core.py`. | Retain the transitive module dependency closure and probe `vmd` and `nvme` during startup. Verified on the HP. |
| **Touchpad cursor wouldn't move** | Missing ACPI/platform/I2C modalias probing (`intel-lpss-pci`, `i2c-designware-platform`, `i2c-hid-acpi`, `hid-multitouch`) + `sbm-recovery-ui` treated `EV_ABS` as absolute touchscreen instead of relative touchpad deltas. | Fixed in `sbm-core@cf8b52b` (`input.rs` + `build-alpine-core.py`). Verified live via hot-reload. |
| **Typed text appeared over GUI then vanished** | Linux framebuffer console (`vtcon1`: `(M) frame buffer device`) remained bound (`bind=1`) to `/dev/fb0`, echoing `tty1` characters over `sbm-recovery-ui`. | Fixed in `sbm-core@cf8b52b` (`set_fbcon_bound(false)` in `sbm-recovery-ui/src/main.rs` + `sbm-init`). The GUI rebinds the console in the local root shell (`F2`). |
| **Menu looked frozen ~20–30s on launch** | `sbm-uefi` gave no visual feedback during 19.4 MiB USB SHA-256 stream, `LoadImage`, and `quiet` kernel init. | Fixed in `sbm-uefi@5274122` (`paint_loading_with` + `LaunchProgress` live progress bar + timestamped terminal log). |
| **High RAM usage (~526 MiB) / slow USB boot** | `sbm.toram=always` copied unused firmware blobs into RAM; USB probe delay defaulted to 1s+. | `sbm.toram=demand` (`demand-verity`, ~39 MiB cached / ~330 MiB total RAM on 16 GiB laptop) + `usb-storage.delay_use=0` (`sbm-core@a969e28`, `cf8b52b`). |

---

## 3. Bare-Metal Development & OTA Workflow

- Build the x86_64 Recovery Linux image natively with `sbm-core/scripts/build-alpine-core.py`. Assemble the unified image with `install/scripts/build-media.sh --arch x86_64 --no-compress LOCK OUT_DIR`. Keep the image, SHA-256 sidecar, release manifest, and build receipt together. Local media in `build/` is generated output.
- On macOS, launch `install/target/release/sbm-manager`. Its own version and the selected media version come from separate builds. The drive picker and erase confirmation show the negotiated USB link speed, and the flash log records that speed alongside transfer progress.
- Use the Manager's paired settings for `sbm-manager-cli ota status`, `remote screen`, and `remote screenshot --out recovery-screen.png`. If `.local` resolution fails, read the current IPv4 address in the Recovery Linux header and pass it as `--host`. A direct IP probe distinguishes hostname resolution from link or service failure.
- For SSH, enroll only the ED25519 fingerprint shown in **Logs & Shell** or derived from the saved per-pairing host key on the Mac. Then connect with `ssh -i ~/.ssh/sbm_remote_ed25519 -o StrictHostKeyChecking=yes root@sbm-recovery.local`. With the hostname already pinned, use `-o HostKeyAlias=sbm-recovery.local` when connecting by current IP. The login key and saved host key have different roles. Keep both private.
- To test a UI change without a reboot, cross-build the static x86_64 musl binary and copy it to a root-only directory in Recovery Linux RAM over verified SSH. Check its digest, bind-mount it over `/usr/bin/sbm-recovery-ui`, and send the existing UI `SIGTERM` when the installer is idle. `sbm-init` starts the replacement. The same approach can overlay `/usr/lib/sbm/sbm-live` for read-only preview testing.
- For an internal install, a verified raw image staged in `/run/sbm/install-source` is consumed by the next preview. Keep Recovery Linux running until confirmation. Full USB OTA uses a separate staged trial and activation flow. A loader-only USB update may invalidate the original media inventory. [Staged installs, full OTA, and SSH identity](https://github.com/smart-boot-menu/install#full-recovery-linux-lan-updates)

## 4. Validation boundary

Build `26.11.28#23` was verified as a local x86_64 candidate and staged over SSH in RAM. The laptop was running build `#20` with the updated UI, daemon, and installer loaded for testing. A reproducible source build needs the checked-in code and a fresh media lock with the chosen EFI and Recovery Linux digests.

- The default #23 preview reused the existing 800 MiB NVMe ESP and kept the 512 GiB ext4 Arch partition in place. A separate preview put a dedicated ESP, Recovery Linux data, and the verity tree at the selected end of the free region. The #23 default preview matched the live GPT digest.
- The screenshot command captured the live installer error and later verified the top status and brightness controls. The panel reached 70% and 100% through `sbm-cored`.
- The paired #20 host key survived two QEMU cold boots. The live HP SSH fingerprint matched the Manager's saved pairing. Bare-metal SSD apply, cold boot without USB, rollback, and filesystem resizing have yet to be exercised on this laptop.

### Safety rules

- Apply installation or resize plans only after reviewing and explicitly confirming them inside Recovery Linux. Internal disks are inspected read-only during preview.
- Flash removable media through SBM Manager. Development and validation tools on macOS use regular image files.
- Keep `#![forbid(unsafe_code)]` in `sbm-gfx`, `sbm-recovery-ui`, and `install`, and keep `clippy -- -D warnings` clean.

## Idle fan investigation

Detailed measurements and limitations are recorded in [HP Pavilion Recovery Linux hardware probes](https://github.com/smart-boot-menu/research/blob/main/hardware/hp-pavilion-16-recovery-probes-2026-11-28.md).

With the USB-booted Recovery Linux session idle on the HP, sampled CPU usage was 96–98% idle. The SATA and NVMe disks still received about 13 MB/s of reads combined during a 12-second sample. Pausing the framebuffer GUI for 12 seconds stopped reads on both disks. They resumed with the GUI. The snapshot poll was running full `lsblk` filesystem-signature discovery and SMART checks every two seconds.

After hot-reloading the display snapshot cache, neither internal disk registered a read during the next 12-second sample with the GUI active. Temperatures were around 58°C. The NVIDIA PCI function remained active without a bound GPU driver. These observations establish the drive-polling load. The cause of the fan speed remains unverified.

A RAM-only copy of the matching Alpine `hwmon` module allowed `nvme` to attach. The live NVMe GPT passed verification. It has a 512 GiB ext4 partition, an existing 800 MiB ESP with roughly 679 MiB available, and a 418.7 GiB unallocated tail extent. The ESP contains GRUB and rEFInd. A full internal install can coexist on this layout without shrinking an existing partition.

The default full-install preview reused that ESP and placed Recovery Linux data and its dm-verity hash tree in the unallocated tail. The hash-tree partition is 2 MiB for this image; it stores verification metadata, while the Recovery Linux payload is in the separate data partition. A dedicated-ESP preview showed all three new partitions in the selected free extent. Neither preview changed the NVMe partition table.

The build #8 USB's loader hash differed from the hash in its media inventory after a UEFI-only update. A read-only full-install preview using the verified build #16 image staged over SSH in Recovery Linux RAM passed. It selected the existing NVMe ESP and placed the Recovery Linux data and verity partitions in the unallocated tail. The NVMe GPT and firmware boot order were unchanged after preview.

### Intermittent Wi-Fi reachability

During a failed connection window the Mac's neighbor entry for the HP was incomplete and it could reach neither SSH nor the LAN API. Once reachable, the HP reported a continuous RTL8822CE association and the same DHCP address. A live on → off → on Wi-Fi power-save test used three probes after eight-second idle gaps per phase. Ping replies took 51–86 ms with power save enabled and 8–13 ms with it disabled. All nine probes reached both TCP services, and the link monitor recorded no address or route changes. The cause of the complete reachability drops remains unverified.

Repeated `sbm-cored` reloads had left five DHCP clients on the Wi-Fi interface. The DHCP hook flushed the address even on a renewal of the same lease. Four stale clients were retired while preserving the active lease and route. The startup code now reuses an existing client for the interface, and the DHCP hook preserves an unchanged address on renewal.

On build `26.11.28#20`, 20 paired TCP probes to SSH and the LAN API took 29–785 ms with Wi-Fi power saving on, and one pair timed out. After disabling it, all 20 pairs connected in 5–37 ms. macOS also resolved `sbm-recovery.local` and retrieved the authenticated LAN status. Recovery Linux now disables Wi-Fi power saving when it connects.

### Panel brightness and internal install

The HP exposed no backlight device with `simpledrm`, even with the ACPI video module loaded. Loading the matching Alpine `i915` module exposed `intel_backlight` and the native framebuffer. A live `sbm-cored` test changed the hardware readout from 120,000 at 100% to 84,000 at 70% and back to 120,000. The image retains the Intel display power-management firmware for this driver and probes it in the background on portable systems with an Intel boot display that lack a backlight interface.

An authenticated remote screen capture showed that a full install preview rejected a small USB image’s GPT on a larger stick. The backup GPT at the flashed image boundary was valid, and the stick still had a GPT signature at its physical tail. The installer now validates both GPT headers within the flashed image for read-only source access. The live NVMe preview passed, reusing its 800 MiB FAT ESP and leaving the 512 GiB ext4 partition in place. Target GPT validation and the full OTA checks still use the physical disk geometry.

### USB flashing

The Samsung stick negotiated USB Full Speed (12 Mb/s) on the Mac. The 467 MiB write averaged about 910 KB/s before read-back verification began. The Mac read and hashed the source in under a second. The negotiated link rate explained the roughly nine-minute write. [Apple USB connection speeds](https://developer.apple.com/documentation/usbdriverkit/tiousbhostconnectionspeed)
