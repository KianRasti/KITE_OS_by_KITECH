# KITE_OS™ — Technical Analysis

**System**: KITE_OS™ 1.0 — Built by **KITech** (Kian Rasti)  
**Target Hardware**: HP EliteBook Folio 9480m (4th Gen Intel Haswell ULT, Intel HD Graphics 4400 GT2)  
**Baseline Commit**: `ef09bb7` (`main`)  
**Date**: 2026-11-22

---

## 1. Hardware Constraints & Architectural Drivers

The HP EliteBook Folio 9480m imposes strict silicon and SKU constraints that shape every layer of KITE_OS:

| Hardware Dimension | Physical Constraint | Architectural Decision in KITE_OS |
| :--- | :--- | :--- |
| **CPU ISA** | Haswell ULT (`AVX2`, `FMA`, `BMI1`, `BMI2`) | Built on Arch Linux + **CachyOS `x86-64-v3`** repositories (`[cachyos-v3]`, `[cachyos-core-v3]`, `[cachyos-extra-v3]`) ahead of generic `[core]`/`[extra]`. |
| **OpenGL Driver** | Intel Gen7.5 GT2 (HD 4400) | Strictly pinned to Mesa **`crocus`** (`MESA_LOADER_DRIVER_OVERRIDE=crocus`); `iris` (Gen8+) is prohibited and blocked by CI invariants. |
| **Video Decode (VA-API)** | Gen7.5 fixed-function media | Strictly pinned to **`libva-intel-driver` (`i965`)**; `intel-media-driver` (`iHD`) is prohibited. |
| **Vulkan Ceiling** | `anv` Haswell supports **Vulkan 1.2 max** | **DXVK pinned to `1.10.3`** (DXVK 2.0+ requires Vulkan 1.3 `VK_EXT_graphics_pipeline_library`). DX12 falls back to WineD3D OpenGL 4.6 (`crocus`), never VKD3D-Proton. |
| **RAM SKUs** | 4 GB / 8 GB / 16 GB DDR3L | Dynamic runtime scaling via `kite-hw-tune` (adaptive `zram` ratio/algorithm, `vm.swappiness`, blur pass budget, and container/VM lifecycle). |
| **Storage SKUs** | mSATA/SATA SSD (`rotational=0`) or HDD (`rotational=1`) | Dynamic udev/service I/O scheduler assignment (`none`/`kyber` on SSD, `bfq` on HDD) + Btrfs `compress=zstd:1,noatime` across `@`, `@home`, `@kitebridge`, `@snapshots`. |

---

## 2. Subsystem Architecture Analysis

### 2.1 Base ISO & Session Orchestration (`iso-profile/`)
- **Package Resolution**: `iso-profile/pacman.conf` prioritizes CachyOS `x86-64-v3` repositories. `core/libffi` is explicitly pinned ahead of `mesa` in `iso-profile/packages.x86_64` to satisfy `multilib`'s `lib32-libffi` version lock (`libffi=3.8.1`).
- **Build-Time Staging (`customize_airootfs.sh`)**:
  - Stages all 5 core components (`kite-hw-tune`, `kite-shell`, `kite-bridge`, `kite-ai`, `installer`) from `/opt/kite-os-src`.
  - Explicitly creates user `kite` and `/home/kite` during ISO assembly (preventing the `systemd-sysusers` timing gap where `/home/kite` did not exist during `mkarchiso`).
  - Installs `/etc/skel/.bash_profile` so both live user `kite` and any Calamares-created user automatically launch `/usr/local/bin/kite-session` on `/dev/tty1`.
- **Hardware-Aware Session Wrapper (`/usr/local/bin/kite-session`)**:
  - **DBus Guarantee**: Re-execs under `dbus-run-session` when `DBUS_SESSION_BUS_ADDRESS` is unset, ensuring SystemTray (`StatusNotifierItem`), Notifications, and PipeWire audio sockets initialize cleanly.
  - **Config Self-Healing**: Automatically restores `~/.config/hypr/hyprland.lua` and `~/.config/quickshell/` from `/etc/skel` or `/usr/local/share/kite-shell` if absent.
  - **PCI Vendor GPU Dispatch**: Scans `/sys/class/drm/card*/device/vendor`. On Intel (`0x8086`), enforces `crocus` + `i965`. On virtual GPUs (`vmwgfx`, `virtio`, `bochs`, `vboxvideo`), unsets Haswell-only overrides, enables `AQ_NO_ATOMIC=1`, `WLR_NO_HARDWARE_CURSORS=1`, and `QT_QUICK_BACKEND=software`, and promotes `Virtual-1` from `800×600` to `1600×900@60` (with `1366×768@60` fallback).
  - **Quickshell Watchdog**: Waits for Hyprland's `wayland-*` socket in `$XDG_RUNTIME_DIR`, runs `kite-settings sync --no-reload`, and starts `quickshell -p ~/.config/quickshell/shell.qml` with logs persisted to `~/.local/state/kite-os/quickshell.log`.

### 2.2 Dynamic Hardware Tuner (`kite-hw-tune/`)
- Generates a unified hardware profile consumed by `kite-settings`, `kite-shell`, and `kite-ai`:
  - **4 GB Tier**: `zram` 150% (`lz4`), `vm.swappiness=180`, static/simplified glass, aggressive idle teardown of Wine/Waydroid; targets `< 260 MB` idle RAM.
  - **8 GB Tier**: `zram` 100% (`zstd`), `vm.swappiness=150`, live 2-pass Dual-Kawase blur on AC (1-pass on battery), cgroup-frozen idle Waydroid; targets `~350 MB` idle RAM.
  - **16 GB Tier**: `zram` 50% (`zstd`), `vm.swappiness=100`, pre-warmed Wine/Waydroid daemons, on-demand KVM hugepages for macOS GUI bridge.

### 2.3 Windows 11 Glass Desktop Shell (`kite-shell/`)
- **Compositor Configuration (Hyprland 0.55+ Lua Transition)**:
  - CachyOS ships Hyprland 0.55+, which uses a **Lua** configuration engine (`~/.config/hypr/hyprland.lua`) via `hl.config({...})` and `hl.bind(...)`.
  - `kite-shell/hypr/hyprland.lua` provides native Lua configuration with defensive `pcall` wrappers around dispatchers (`hl.dsp.exec_cmd`, `hl.dsp.window.*`, `hl.dsp.workspace.*`) so minor upstream API shifts cannot trip Emergency Mode.
  - Legacy `.conf` modules (`hyprland.conf`, `glass.conf`, `keybinds.conf`, `windowrules.conf`) are preserved alongside `hyprland.lua` for `kite-settings` sync compatibility and invariant verification.
- **Quickshell Qt6/QML Layer-Shell**:
  - `shell.qml` orchestrates `ShellState`, global shortcuts (`kite:*`), `Wallpaper.qml` (`WlrLayer.Background`), `Taskbar.qml`, `StartMenu.qml`, `QuickSettings.qml`, `NotificationCenter.qml`, and `SnapLayouts.qml`.
  - All floating overlays use screen-clamped expressions (`Math.min(desired, Math.max(min, (screen ? screen.height : 720) - 72))`) to guarantee zero clipping across `800×600`, `1366×768`, `1600×900`, and `1920×1080` displays.
  - `Wallpaper.qml` renders an Aero Blue ambient glass gradient and subtle `KITE_OS™ • Built by KITech` watermark purely in QtQuick with zero external wallpaper daemon RAM overhead.
  - `StartMenu.qml` includes built-in 1-click quick launchers (**Terminal**, **Files**, **Settings**, **Install KITE_OS**) independent of `DesktopEntries` indexing latency.

### 2.4 Universal App Runtime (`kite-bridge/`)
- **Windows**: `wine-cachyos` + kernel `/dev/ntsync` + DXVK `1.10.3`.
- **Android**: `waydroid` multi-window Wayland mode (`persist.waydroid.multi_windows=true`) + `binder_linux` + `libndk`/`libhoudini`.
- **macOS**: Native `.dmg`/HFS+/APFS mounting (`darling-dmg`, `hfsprogs`, `apfs-fuse`), Mach-O CLI execution via Darling, and full Cocoa GUI `.app` execution via on-demand Haswell passthrough OSX-KVM (`-cpu Haswell-noTSX,+invtsc,vendor=GenuineIntel`).

### 2.5 Local Data Mining & BYOK Cloud Agent (`kite-ai/`)
- **Zero-Daemon-RAM Design**: Socket-activated via `kite-aid.socket` and idle-indexed via `kite-index.timer` (`ionice -c 3`) into embedded SQLite FTS5 (`bm25` + `trigram`).
- **Privacy & Token Economics**: `.kiteignore` blocks `.ssh`, `.gnupg`, `.env*`, browser profiles, and `/etc/shadow` prior to read. Local 64-bit SimHash deduplication (`Hamming <= 3`) and 25-word TF-IDF/TextRank fingerprints constrain BYOK cloud prompts to `<= 400` input tokens with `F1..F10` path aliasing and static `SYSTEM_PREFIX` caching. Automatically degrades to Tier 0 (0-token local search) on `4G` Battery.

### 2.6 Installer & Branding (`installer/` & OS Identity)
- Calamares provisions Btrfs subvolumes (`@`, `@home`, `@kitebridge`, `@snapshots`) with `compress=zstd:1,noatime`, cleans live `archiso` hooks and `autologin.conf` (`shellprocess_cleanup.conf`), enforces Haswell driver pins (`shellprocess.conf`), and provisions user groups including `render` (`users.conf`).
- **KITech™ Attribution** is embedded consistently across `/etc/os-release`, `/etc/issue`, `/etc/motd`, `profiledef.sh`, UEFI/BIOS/GRUB boot entries, Calamares `branding.desc`, `Wallpaper.qml`, `StartMenu.qml`, and `SystemPage.qml`.

---

## 3. Root-Cause Analysis of Live VMware Debugging Findings

Live testing of the built ISO surfaced six concrete integration issues that static tests alone could not expose:

| # | Symptom Observed | Root Cause | Engineering Fix |
| :--- | :--- | :--- | :--- |
| 1 | VirtualBox `exitcode=0x00000004` (`SIGILL`) on boot | Windows Hyper-V NEM fallback ("green turtle") masked `AVX2`, breaking `x86-64-v3` binaries. | Standardized VM testing on **VMware Workstation Pro** (passes full `AVX2` ISA to guest). |
| 2 | Hyprland crashed / `kitty` exited in 0.5s in VMware | `/etc/environment` forced `MESA_LOADER_DRIVER_OVERRIDE=crocus` on VMware's `vmwgfx` virtual GPU. | Created `/usr/local/bin/kite-session` with PCI vendor detection (`0x8086` → `crocus`; VM GPU → unset + `AQ_NO_ATOMIC=1`) and added pure-Wayland `foot` terminal. |
| 3 | Hyprland Emergency Mode (`unexpected symbol near '#'`) & 3 config errors | CachyOS Hyprland 0.55+ switched to Lua (`hyprland.lua`) and deprecated `dwindle.pseudotile`, `misc.vfr`, and legacy CSS gradient strings in `col.active_border`. | Authored native `kite-shell/hypr/hyprland.lua` using Hyprland 0.55 `hl.config` / `hl.bind` APIs. |
| 4 | `PanelWindow is not a type` in `quickshell.log` | `QuickSettings.qml`, `NotificationCenter.qml`, and `SnapLayouts.qml` imported `Quickshell.Wayland` without `import Quickshell`. | Added `import Quickshell` to all three panel files. |
| 5 | `wl_display#1: invalid arguments for wl_surface#47.attach` | Qt6 Wayland EGL buffer sharing failed on `vmwgfx` SVGA3D. | Set `QT_QUICK_BACKEND=software` exclusively in the VM branch of `kite-session` (using `wl_shm` buffers while keeping hardware `crocus` EGL on Intel HD 4400). |
| 6 | Start Menu top clipped off-screen | VMware booted at `800×600` while `StartMenu.qml` hardcoded `implicitHeight: 620` (+ `58px` margin = `678px`). | Clamped all 4 overlay panels dynamically to `screen.width`/`screen.height` and auto-switched `Virtual-1` to `1600×900@60` on VM boot. |

---

## 4. Security, Privacy & Performance Trade-offs

- **Live ISO vs. Installed Security**: Passwordless `root`/`kite` and `getty@tty1` autologin exist strictly for Live ISO usability; `shellprocess_cleanup.conf` removes `autologin.conf` during Calamares installation and `users.conf` enforces non-weak passwords for installed systems.
- **VM Compatibility vs. Bare-Metal Performance**: `QT_QUICK_BACKEND=software` and `AQ_NO_ATOMIC=1` are gated strictly on `is_intel_gpu == 0`, guaranteeing zero regression on real Intel HD 4400 hardware.
- **Invariant Enforcement**: `scripts/check_invariants.py` performs syntax-aware AST, INI, YAML, shell, QML, and negative-token scans across all 8 modules on every CI run, preventing accidental regressions (`iris`, `iHD`, DXVK 2.x, VKD3D-Proton, or broken Btrfs/AI constraints).
