# PenguinTruck Roadmap & Milestones

Guiding principle: **Swappable guest execution cores** — starting with Windows (`Wine + ntfs3`, `Windows 7`, `Windows 10/11`, future `Windows 12`) and expanding toward **macOS (OSX)** and **Android** seamless desktop integration — with zero hard-coded guest kernel offsets, clean MIT-licensed core components, and strict GPL isolation (`nt-fs-disk`, `nt-seamless-ui`). Linux-on-Linux seamless VMs are an explicit non-goal (Docker / standard Linux containers already handle Linux isolation; only `penguin-vgpu`'s Linux container ICD is planned for GPU sharing).

Long-term north star: unify all compatibility layers under **EnTruck** and ship a **consumer-ready Linux distribution** built on an existing Linux base — with A/B atomic rollback protection, a clear app/Wine ecosystem, and a guarded A/B maintenance partition where users can plug in any external AI agent / LLM provider (`agy`, Claude Code, OpenCode, etc.) to safely automate GPU driver installation and system troubleshooting so everyday users can actually use Linux painlessly.

---

## M0 — Core Prototype & Storage Foundations ✅ (Done)

- **Layered qcow2 Bottles**: Read-only zstd base image + instant CoW layers, QGA, `vhost-vsock`, `ivshmem-plain` (128 MB).
- **Transparent `C:\` Storage (`nt-fs` + `nt-fs-disk`)**:
  - Live `AF_VSOCK` FUSE3 bridge (`nt-fs-host` + `nt-fs-agent.exe`) with `-T user|admin|system` ACL enforcement.
  - 3D Branch-on-Lock (`nt_fs_branch.c`), suspend/resume conflict queue (`lsw queue`), SSD write auditor (`nt-fs-writes`), and Windows base-image swapper (`lsw swap`).
  - Fast offline kernel `ntfs3` mounting via polkit + systemd (`lsw mount up/down/status`), with rootless `nt-fs-disk` fallback.
- **Registry & Dual-Engine Orchestrator (`nt-registry` + `nt-seamless`)**:
  - Pure-Python `regf` parser, `.reg` / Wine codec, bidirectional `RealNT ↔ Wine` registry sync.
  - Zero-conversion `Wine over kernel ntfs3` surgical `drive_c` symlink layout + PyQt5 Bottle Manager (`lsw-ui`).
- **Reverse Linux File Proxy (`nt-gatefs`)**: User-scoped FUSE proxy with interactive host permission prompts.

---

## M1 — Seamless Desktop, Audio & GPU MVP ✅ (Done)

- **Seamless X11 + RAIL (`nt-rail` + `nt-shm-agent`)**:
  - FreeRDP 3 RAIL control plane + zero-copy IVSHMEM WGC capture preserving premultiplied ARGB32 alpha (Win11 rounded corners, `PopupHost` shadows).
  - In-memory Porter-Duff `SRC_OVER` compositing for owned layered overlays (e.g. WMP glass transport bars).
  - Host-master Z-order synchronization (`_NET_CLIENT_LIST_STACKING` + `NT_SHM_MOUSE_RAISE`), deferred first-frame map, live-anchor drag handoff, double-click maximize fix.
  - Bidirectional `MS-RDPECLIP` text/image/file copy-paste + X11 XDND v5 file drop.
  - 3-mode cursor parking (`--cursor-park monitor|window|none`, default static `200x200` off-display virtual monitor).
  - 64-bit & 32-bit TSF IME bridge (`nt-tsf64.dll` / `nt-tsf32.dll`).
- **Low-Latency Audio (`nt-audio` + `nt-shm-agent`)**:
  - Lock-free IVSHMEM audio ring + WASAPI `IAudioClient3` (~2.67 ms hardware period) + JACK / PipeWire / PulseAudio / ALSA host backends + adaptive drift-compensating cubic Hermite resampler + hot-switchable mic modes (`auto`, `shm-vcable`, `rdp-audin`, `off`).
- **Paravirtualized Vulkan 1.3 (`penguin-vgpu`)**:
  - `vk.xml`-driven RPC codegen (374 marshaled structs, 129 batched `vkCmd*`, 106 auto-RPC + 69 manual ops, 99 device extensions), `MEM_WRITE_WATCH` dirty-page tracking, running Vulkan, D3D11 (DXVK), and OpenGL (Mesa Zink) workloads on host NVIDIA/Intel/AMD GPUs.
- **10-Repo Decoupling**: Published 8 MIT core repos (`nt-seamless`, `penguin-vgpu`, `nt-rail`, `nt-shm-agent`, `nt-audio`, `nt-fs`, `nt-registry`, `nt-gatefs`) + 2 cleanly isolated GPL repos (`nt-seamless-ui` GPL-3.0 for PyQt5, `nt-fs-disk` GPL-2.0 for `libntfs-3g`).

---

## M2 — Reliability, CI & Cross-Repo Hygiene 🔄 (Next)

- **`nt-audio` Next Up (v1.x → v2)**:
  - **v1.x Polish** (✅ `SCHED_FIFO` RT + explicit `pkexec` RT auth + selectable latency profiles done): upgrade `audio_dsp.c` to **8-tap Windowed Sinc** resampler + Auto-mode **Adaptive Headroom** + semi-dedicated P-core VM `vcpupin` integration.
  - **v2 (`nt-hda`)**: Word-Clock-locked out-of-process virtual Intel HDA (`hdaudio.sys`, zero custom driver, anti-cheat safe) with a **14+1 Dynamic Multi-Pin Slot Pool** exposing stable per-app PipeWire nodes (`win-<AppName>`) for KDE Volume, OBS capture, and `qpwgraph` routing — see [`nt-audio/DESIGN_V2.md`](https://github.com/PenguinTruck/nt-audio/blob/main/DESIGN_V2.md).
- **Shared ABI header sync & CI**: Add GitHub Actions build + unit-test workflows across all 8 MIT repos (Linux GCC + MinGW-w64 cross-compile + Python tests) and automated ABI header consistency checks between `nt-rail`, `nt-shm-agent`, and `nt-audio`.
- **Packaging & single-command workspace bootstrap**: Top-level bootstrap script or `justfile`/`Makefile` in `nt-seamless` to clone, build, and verify sibling `PenguinTruck/*` repos.
- **RAIL / X11 edge cases & transport hardening**:
  - ✅ **RDP-over-VSOCK tunnel**: `AF_VSOCK:3389` ↔ Guest `127.0.0.1:3389` (`nt-vsock-rdp.exe`) + selectable RAIL/TCP transport in `lsw-ui`.
  - ✅ **Embedded RAIL widgets & Windows → Linux Default Browser**: Native `XReparentWindow` embedding in `nt-rail` + DISM XML merge & 1-click wizard for Win11 24H2 UCPD.
  - Wayland-native compositor plugins via [**penguin-providers**](https://github.com/PenguinTruck/penguin-providers) (`kwin-wayland`, `hyprland`, `gnome-mutter`, `sway-wlroots`, `niri` — community PR-friendly).
  - HiDPI / fractional scaling & multi-monitor layout synchronization.
  - **4-tier graceful degradation per Bottle**: `Wine + ntfs3` → `RealNT Seamless` (default) → `RealNT Seamless (Reduced-Hook: --cursor-park none, --set-mic rdp-audin)` → `RealNT Console Fullscreen` (`SM_REMOTESESSION=0`, non-RDP IVSHMEM console capture for strict games that block RDP sessions).

---

## M3 — Multi-Guest & Resource-Partitioned `penguin-vgpu` 📋 (Planned)

- **Guest ICD expansion**:
  - `guests/linux/`: Linux/Docker container Vulkan ICD over Unix domain socket / `AF_VSOCK` + shared `memfd`/`dma-buf`.
  - `guests/android/`: Android (Waydroid / Cuttlefish / Crosvm) Vulkan HAL/ICD client.
  - `guests/macos/`: MoltenVK / macOS guest client exploration.
- **Multi-tenant vGPU resource governance (Host side)**:
  - Per-guest VRAM quota accounting in `nt-vk-host` (`vkAllocateMemory` hard caps + eviction telemetry).
  - Queue submit rate/time-slice pacing & Linux DRM cgroup (`drm.weight` / `drm.memory`) integration.
  - Optional future Linux kernel module / DRM scheduler integration for hard GPU preemption beyond user-space API pacing.
- **Zero-copy presentation**: Direct host `dma-buf` / X11 DRI3 / Vulkan swapchain presentation into `nt-rail` windows without CPU readback.

---

## M4 — Desktop Integration & XDG Portals 📋 (Planned)

- **XDG Desktop Portal bridges**:
  - `org.freedesktop.portal.FileChooser`: COM proxy for `CLSID_FileOpenDialog` / `CLSID_FileSaveDialog` that auto-whitelists selected Linux files in `nt-gatefs`.
  - ✅ `org.freedesktop.portal.OpenURI` / Default Browser: Forward guest `http://`/`https://`/`mailto:` links to Linux default browser via `AF_VSOCK:5680` + DISM merge + embedded RAIL wizard.
  - `org.freedesktop.portal.Notification`: Bridge Windows toast notifications to Linux desktop notifications.
- **Input & privilege upgrades**:
  - Optional Windows VHF (Virtual HID Framework) driver backend for UIPI/UAC/DirectInput support (with user-mode `SendInput` preserved for zero-driver/anti-cheat setups).
- **Fast cold-start & headless shell**:
  - Minimal replacement logon shell (avoiding full `explorer.exe` desktop overhead when running standalone apps).
  - RAM snapshot warm-start integration with `nt-fs` suspend/resume queue.

---

## M5 — Cross-OS Seamless Expansion: macOS & Android 📋 (Planned)

Extend PenguinTruck's seamless window, audio, clipboard, file-bridge, and `penguin-vgpu` architecture beyond Windows to **macOS** and **Android** (while keeping Linux workloads on native Docker/containers rather than building redundant Linux-on-Linux seamless VMs):

- **macOS (OSX) Strong Compatibility**:
  - **Linux kernel-level macOS/Darwin compatibility layer**: Track and integrate with emerging Linux kernel-level macOS/Darwin/Mach compatibility approaches to run macOS apps directly on the Linux kernel without full VM overhead where feasible.
  - **macOS VM seamless fallback**: Seamless per-app window projection, shared clipboard/files, low-latency audio, and `penguin-vgpu` (`guests/macos/` MoltenVK / Metal → Vulkan RPC) acceleration for full macOS KVM guests.
- **Android Dual-Mode Seamless Integration**:
  - **Physical Phone Seamless Projection**: Project individual Android apps from a connected phone (USB / Wi-Fi) as native Linux desktop windows (per-app virtual display projection + shared clipboard, audio, IME, and file drag-and-drop).
  - **Android VM / Container Seamless**: Seamless per-app windowing + `penguin-vgpu` Vulkan HAL/ICD (`guests/android/`) acceleration for local Android VMs/containers (Cuttlefish / Crosvm / KVM Android / Waydroid).
- **Linux Workloads (Explicit Non-Goal for Seamless VM)**:
  - No standalone Linux seamless VM orchestration — Docker and standard Linux containers are already sufficient (only optional `penguin-vgpu` container ICD in M3 for GPU sharing/partitioning).

---

## M6 — Releases & Distro Packaging 📋 (Future)

- Versioned semantic releases (`v0.1.0`+) with prebuilt guest binaries (`nt-shm-agent.exe`, `nt-tsf*.dll`, `nt-vk-icd64.dll`, `nt-fs-agent.exe`) attached via GitHub Releases.
- Distro packaging (`.deb`, Arch AUR `PKGBUILD`, Nix flake) with clean separation between MIT core packages and optional GPL packages (`nt-fs-disk`, `nt-seamless-ui`).

---

## M7 — EnTruck & Consumer-Ready Linux Distribution 📋 (Long-Term Vision)

Turn Linux into a genuinely everyday-usable operating system for non-technical users, built on top of an existing mainstream Linux distribution base:

- **EnTruck (Unified Seamless Compatibility Suite)**:
  - Single painless umbrella layer pre-installed natively (and installable on existing distros) combining `nt-seamless` (Windows RealNT/Wine), macOS compatibility, and Android seamless integration under one coherent user experience.
- **Curated Linux & Wine App Ecosystem**:
  - Clear, guided, low-friction software and Wine installation recipes/catalog so everyday users can install common Windows, Linux, macOS, and Android apps without wrestling with cryptic CLI steps.
- **A/B Atomic Partitioning & Self-Healing Rollback**:
  - Built-in A/B system partitions (or atomic snapshot boot slots) so a broken kernel update or botched GPU driver install automatically/cleanly rolls back to the last known-good system state.
- **Bring-Your-Own-Agent Maintenance Sandbox (External LLM / Coding Agents)**:
  - Does **not** require hosting a local LLM on-device. Instead, the OS exposes a guarded staging/recovery A/B partition where users can connect whichever external agent or LLM provider they prefer (e.g., `agy`, Claude Code / `cc`, OpenCode, or any custom provider) to automatically install/fix GPU drivers (NVIDIA/AMD/Intel), codecs, and system issues — backed by guaranteed A/B rollback if anything goes wrong.
