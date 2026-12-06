# KITE_OS™ — Project Handoff Guide

**Project**: KITE_OS™ 1.0 (HP EliteBook Folio 9480m `x86-64-v3`)  
**Creator / Brand**: Built by **KITech** (Kian Rasti)  
**Web / Portfolio**: https://kian.kitech.info | https://portfolio.kitech.info  
**Repository**: https://github.com/KianRasti/KITE_OS_by_KITECH (branch: `main`)  
**Latest Verified Commit**: `ef09bb7`  
**Last Updated**: 2026-11-22

---

## 1. Current State Summary

KITE_OS has completed **Phases 1–6** plus full **Live-ISO / VMware stabilization and KITech™ branding**. The GitHub Actions CI pipeline builds a bootable `x86-64-v3` Arch/CachyOS ISO (`kite-os-folio9480-x86_64_v3.iso`) that boots directly into the **KITE_OS Windows 11 Glass UI** (`Hyprland` 0.55+ Lua + `Quickshell` Qt6/QML) with zero manual configuration in both **VMware Workstation Pro** and on target **HP EliteBook Folio 9480m** hardware.

### Recent Commit Timeline (`main`)
| Commit | Summary |
| :--- | :--- |
| `ef09bb7` | Responsive screen-clamped Quickshell panels, VM widescreen auto-mode (`1600×900@60` / `1366×768@60`), pinned Start Menu quick-launchers, built-in Aero Blue `Wallpaper.qml` with KITech watermark |
| `6b8a84b` | VM-only `QT_QUICK_BACKEND=software` (fixes `vmwgfx` EGL `wl_surface.attach` crash) + `dbus-run-session` wrapper in `kite-session` |
| `f799a08` | Added missing `import Quickshell` to `QuickSettings.qml`, `NotificationCenter.qml`, `SnapLayouts.qml`; cleaned 3 deprecated Hyprland 0.55 Lua keys |
| `3fc1702` | Native `hyprland.lua`, hardware-aware `/usr/local/bin/kite-session`, `/etc/skel/.bash_profile` zero-config login, `/home/kite` build-time staging, `foot` + Qt6 packages, KITech™ branding across OS/bootloaders/Calamares/UI |
| `3e4c92e` | Passwordless live `root`/`kite` login + `getty@tty1` autologin |
| `76d5b25` | Pinned `core/libffi` in `packages.x86_64` to resolve `lib32-libffi` multilib conflict |
| `e5cc583` | Initial KITE_OS release (Phases 1–6: ISO profile, `kite-hw-tune`, `kite-shell`, `kite-bridge`, `kite-ai`, `installer`, E2E tests) |

---

## 2. Repository Structure

| Path | Purpose |
| :--- | :--- |
| `AGENTS.md` | Non-negotiable hardware & architectural invariants (checksum-verified by `check_invariants.py`) |
| `iso-profile/` | `archiso` profile (`packages.x86_64`, `pacman.conf`, `profiledef.sh`, `airootfs/`, `efiboot/`, `grub/`, `syslinux/`) |
| `kite-hw-tune/` | Dynamic hardware profiler & systemd power/glass tuning across 4 GB / 8 GB / 16 GB RAM and SSD/HDD SKUs |
| `kite-shell/` | Hyprland configs (`hyprland.lua` + `.conf`), Quickshell Qt6/QML desktop (`shell.qml`, `Wallpaper.qml`, `Taskbar.qml`, `StartMenu.qml`, `QuickSettings.qml`, `NotificationCenter.qml`, `SnapLayouts.qml`), `kite-settings` Studio, offline HTML preview |
| `kite-bridge/` | Universal app runtime dispatchers for Windows (`.exe`/`.msi` via Wine + `ntsync` + DXVK `1.10.3`), Android (`.apk` via Waydroid), and macOS (`.dmg`/`.app` via `darling-dmg`/Darling/OSX-KVM) |
| `kite-ai/` | Zero-idle-daemon-RAM local search & BYOK cloud agent (`kite-aid.socket`, `kite-index.timer`, SQLite FTS5, `.kiteignore`, `<= 400` input token cap) |
| `installer/` | Calamares Btrfs installer config (`@`, `@home`, `@kitebridge`, `@snapshots`), KITech Glass branding, and `validation/validate-hardware.sh` |
| `scripts/` | `check_invariants.py`, `build-iso.{sh,ps1}`, `test-qemu.{sh,ps1}`, and `scripts/tests/` |
| `.github/workflows/build-iso.yml` | Cloud CI workflow that validates invariants and builds `kite-os-folio9480-x86_64_v3.iso` inside privileged `archlinux:latest` |

---

## 3. Boot & Session Flow (Zero-Config)

### Live ISO Boot
1. Bootloader (`systemd-boot` UEFI / `syslinux` BIOS / `GRUB`) boots `linux-cachyos` (`x86-64-v3`) with Haswell kernel flags (`i915.enable_fbc=1 i915.fastboot=1 intel_pstate=active psi=1`).
2. `getty@tty1` autologins user `kite` (passwordless).
3. `/home/kite/.bash_profile` (copied from `/etc/skel/.bash_profile`) detects `/dev/tty1` with no `WAYLAND_DISPLAY` and runs `exec /usr/local/bin/kite-session`.
4. `/usr/local/bin/kite-session`:
   - Wraps itself in `dbus-run-session` if `DBUS_SESSION_BUS_ADDRESS` is unset.
   - Self-heals `~/.config/hypr/hyprland.lua` and `~/.config/quickshell/` from `/etc/skel` or `/usr/local/share/kite-shell` if missing.
   - Inspects `/sys/class/drm/card*/device/vendor`:
     - **Intel (`0x8086`)**: Exports `MESA_LOADER_DRIVER_OVERRIDE=crocus` and `LIBVA_DRIVER_NAME=i965`.
     - **VM GPUs (`vmwgfx`, `virtio`, `bochs`, `vboxvideo`)**: Unsets Intel overrides and sets `AQ_NO_ATOMIC=1`, `WLR_NO_HARDWARE_CURSORS=1`, `QT_QUICK_BACKEND=software`, then switches `Virtual-1` to `1600×900@60` (or `1366×768@60`).
   - Launches `Hyprland` and starts `quickshell -p ~/.config/quickshell/shell.qml` once the Wayland socket is active.

### Post-Install Boot (After Calamares)
1. Calamares creates the user account from `/etc/skel` (inheriting `.config/hypr/hyprland.lua`, `.config/quickshell/`, `.config/kite-os/`, and `.bash_profile`) and adds the user to `wheel,video,audio,input,render,kvm`.
2. `shellprocess_cleanup.conf` removes the live-only `archiso` mkinitcpio hooks and `/etc/systemd/system/getty@tty1.service.d/autologin.conf`.
3. On reboot, the installed user logs in on `tty1` with their password and immediately enters the KITE_OS Glass Desktop via `/usr/local/bin/kite-session`. A standard Wayland session file (`/usr/share/wayland-sessions/kite-os.desktop`) is also installed if a display manager is added later.

---

## 4. Essential Commands & Shortcuts

### Developer Verification (Windows / Linux)
```powershell
# 1. Verify all 20 hardware & architectural invariants (must report ok: true, 0 violations)
python scripts/check_invariants.py --json

# 2. Run targeted test suites
python -m pytest scripts/tests kite-shell/tests installer/tests -v

# 3. Run full repository test suite
python -m pytest -v

# 4. Syntax-check shell scripts (Windows Git Bash)
& "C:\Program Files\Git\bin\bash.exe" -n iso-profile/airootfs/usr/local/bin/kite-session iso-profile/airootfs/root/customize_airootfs.sh kite-shell/install.sh iso-profile/profiledef.sh
```

### VMware Workstation Pro Testing Setup (Recommended over VirtualBox)
> **Note**: Do **not** use VirtualBox on Windows hosts with Hyper-V/VBS enabled — VirtualBox's NEM fallback masks `AVX2`, causing `x86-64-v3` binaries to crash with `SIGILL` (`0x00000004`).
- **Guest OS**: Other Linux 6.x kernel 64-bit
- **RAM**: 8192 MB (or 4096 MB / 16384 MB to test hardware scaling tiers)
- **CPUs**: 4 cores
- **Display**: **Accelerate 3D graphics = ON**
- **Input Tip**: Click inside the VM window (or press `Ctrl+G`) so `Win` (`SUPER`) keybindings go to KITE_OS instead of Windows.

### KITE_OS Desktop Keybindings (`hyprland.lua`)
| Shortcut | Action |
| :--- | :--- |
| `Win + Q` / `Win + Return` / `Win + T` | Open Terminal (`foot`, fallback `kitty`) |
| `Win + E` | Open Files (`thunar`) |
| `Win + I` | Open KITE_OS Settings Studio (`kite-settings`) |
| `Alt + F4` / `Win + C` | Close active window |
| `Win + F` | Toggle floating mode |
| `Win + 1..4` | Switch workspaces 1–4 |
| `Win + Shift + M` | Exit Hyprland session |
| Taskbar Kite Diamond / `Win + S` | Open Start Menu & Kite AI Spotlight |

---

## 5. Non-Negotiable Invariants (`AGENTS.md`)

Never violate these rules in any future change:
1. **Intel HD 4400 (Haswell GT2)**: Always `crocus` OpenGL + `i965` VA-API (`libva-intel-driver`) + Vulkan 1.2 max (**DXVK pinned to `1.10.3`**). Never install or configure `iris`, `intel-media-driver`/`iHD`, DXVK 2.x, or VKD3D-Proton.
2. **Btrfs Layout**: Subvolumes `@`, `@home`, `@kitebridge`, `@snapshots` with `compress=zstd:1,noatime`.
3. **Dynamic Scaling**: Maintain 4 GB / 8 GB / 16 GB RAM tiers and rotational (`bfq`) vs SSD (`none`/`kyber`) I/O scheduling in `kite-hw-tune`.
4. **Blur Budget**: Keep Dual-Kawase blur bounded to `size <= 6, passes <= 2, xray = true` on AC (auto-simplified on battery / 4 GB).
5. **Kite AI**: Zero persistent boot daemon (`kite-aid.socket` socket-activation only), `.kiteignore` privacy filter, and `<= 400` input token cloud budget.
6. **File Hygiene**: Keep LF (`\n`) line endings on all `.sh`, `.lua`, `.desktop`, and Linux config files.

---

## 6. Immediate Next Steps for Handoff

1. **Verify `ef09bb7` ISO in VMware Workstation Pro**:
   - Download the latest `kite-os-folio9480-x86_64_v3` artifact from GitHub Actions (`https://github.com/KianRasti/KITE_OS_by_KITECH/actions`).
   - Confirm auto-boot into `1600×900` Aero Blue wallpaper, visible `KITE_OS™ • Built by KITech` watermark, unclipped Start Menu with pinned **Terminal / Files / Settings / Install KITE_OS** buttons, and working **Settings → System** About card.
2. **Test End-to-End Calamares Disk Installation**:
   - Click **Install KITE_OS** in the Start Menu inside VMware (with a 20+ GB virtual disk attached).
   - Complete installation, detach the ISO, reboot, log in on `tty1`, and confirm zero-config launch into KITE_OS.
3. **Bare-Metal HP EliteBook Folio 9480m Validation**:
   - Flash the ISO to USB (`Rufus` DD mode or `balenaEtcher`), boot on real Folio 9480m hardware, and run `sudo /usr/local/bin/validate-hardware.sh` (from `installer/validation/validate-hardware.sh`) to verify `crocus`, `i965`, `anv` Vulkan 1.2, `ntsync`, Wi-Fi/BT, audio, and Btrfs subvolumes.
