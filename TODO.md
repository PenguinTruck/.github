# PenguinTruck Cross-Repo TODO

Track actionable cross-repo work here. Keep single-repo bugs in their respective repository Issues.

## P0 — Immediate Hygiene & Verification

- [ ] **CI workflows across all core repos**: Add `.github/workflows/ci.yml` to `penguin-vgpu`, `nt-rail`, `nt-shm-agent`, `nt-audio`, `nt-fs`, `nt-registry`, `nt-gatefs`, and `nt-seamless` (compile + `make test`, zero new warnings).
- [ ] **Fix `penguin-vgpu` README stat**: Update `~85 vkCmd*` in `penguin-vgpu/README.md` to match the current codegen count (`129` batched `vkCmd*` commands).
- [ ] **Fix minor legacy compiler warnings**:
  - `nt-shm-agent/src/nt_agent.c`: fix `%d` vs `long int` format warning and `strncpy` truncation warning.
  - `nt-gatefs/src/nt_gatefs.c`: fix `snprintf` truncation warning in `gate_readdir`.
- [ ] **Sync `nt-seamless/ROADMAP.md`**: Point `nt-seamless/ROADMAP.md` to `PenguinTruck/.github/ROADMAP.md` so roadmap updates happen in one place.

## P1 — Core Runtime Polish (M2)

- [ ] **Next-gen desktop frontend (`nt-seamless-ui`)**: Replace the temporary PyQt5 scaffold UI with a dedicated non-GPL frontend (e.g., `PySide6` LGPL-3.0 / Tauri / GTK4) talking to `nt-seamless`'s MIT backend.

- [ ] **Audio underrun / micro-stutter audit (`nt-audio` + `nt-shm-agent`)**: Add live xrun & ring-fill min/max telemetry to `nt-audio-host --status`, verify JACK period vs `IAudioClient3` wakeup jitter under heavy disk/CPU load.
- [ ] **Anti-cheat / zero-driver downgrade preset (`nt-seamless` + `nt-rail` + `nt-audio`)**: Expose 4 selectable per-Bottle runtime tiers in `nt-seamless` / UI: (1) `Wine + ntfs3`, (2) `RealNT Seamless` (default), (3) `RealNT Seamless (Reduced-Hook)` (`--cursor-park none`, `--set-mic rdp-audin`), and (4) `RealNT Console Fullscreen` (`SM_REMOTESESSION=0`, no RDP session, IVSHMEM console-session capture for games that reject RDP).
- [x] **RDP-over-VSOCK / IVSHMEM loopback tunnel (`nt-rail` + `nt-shm-agent`)**: Forward RDP RAIL traffic across `AF_VSOCK` / IVSHMEM to Guest `127.0.0.1:3389` (keeping stock Microsoft `termsrv.dll` untouched with zero custom `TermService` DLLs), eliminating `virbr0`/DHCP IP dependence and enabling `--no-net` air-gapped seamless Bottles.
- [ ] **Shared ABI header drift guard**: Add a lightweight check script (or shared protocol submodule/checksum check in CI) ensuring `shm_video.h` and `shm_audio.h` stay byte-identical across `nt-rail`, `nt-shm-agent`, and `nt-audio`.
- [ ] **Unified workspace build script (`nt-seamless`)**: Provide `scripts/bootstrap-workspace.sh` to clone/update and build all sibling `PenguinTruck/*` repos in one command.
- [ ] **Update `nt-fs` historical test scripts**: Consolidate the ad-hoc `nt-fs/tests/*.py` and `swap/tests/*.py` stress scripts into documented pytest/unittest targets alongside `mount/tests/test_mount.py`.

## P2 — Feature Expansion (M3 / M4)

- [ ] **Wayland compositor adapters (`penguin-providers/compositors/`)**: Implement first Wayland compositor plugin (`kwin-wayland` / `hyprland` / `gnome-mutter` / `sway`) against the `penguin-providers` contract so `nt-rail` stays compositor-agnostic.

- [ ] **`penguin-vgpu` Linux/Docker guest ICD (`guests/linux/`)**: Abstract transport layer (VSOCK + Unix socket) and implement Linux ICD `.so` + `vk_icd.json` so Docker containers can share the host GPU via `nt-vk-host`.
- [ ] **`penguin-vgpu` per-client VRAM quota & queue pacing**: Enforce configurable per-VM/per-container VRAM limits and submit fairness in `host/nt_vk_host.c`.
- [ ] **`penguin-vgpu` direct presentation path**: Explore presenting Vulkan swapchain images directly into `nt-rail` X11 windows via host `dma-buf` / DRI3 without guest WGC readback.
- [ ] **XDG Portal FileChooser + OpenURI (`nt-gatefs` + `nt-shm-agent`)**: Forward Windows open/save dialogs to Linux host portal and auto-whitelist selected paths in `nt-gatefs`.
- [ ] **Headless minimal shell & RAM snapshot resume (`nt-seamless` + `nt-fs`)**: Fast 1–2 s warm boot path without full `explorer.exe` shell overhead.

## P3 — Cross-OS Seamless & Packaging (M5 / M6)

- [ ] **macOS (OSX) compatibility track (M5)**: Evaluate emerging Linux kernel-level macOS/Darwin compatibility layers alongside a macOS KVM seamless + `penguin-vgpu` (`guests/macos/`) fallback path.
- [ ] **Android phone seamless projection (M5)**: Per-app virtual-display projection from a physical Android phone (USB / Wi-Fi) into native Linux desktop windows with clipboard/audio/file bridge.
- [ ] **Android VM / container seamless (M5)**: Per-app seamless windows + `penguin-vgpu` Vulkan HAL/ICD (`guests/android/`) for local Android VMs/containers (no Linux seamless VM needed — Docker covers Linux).
- [ ] **GitHub Releases pipeline (M6)**: Tag `v0.1.0` and publish signed cross-compiled Windows guest bundles (`nt-shm-agent`, `penguin-vgpu`, `nt-fs-agent`).
- [ ] **Distro packages (M6)**: Debian/Ubuntu `.deb`, Arch AUR `PKGBUILD`, and Nix flake definitions.

## P4 — EnTruck & Consumer Linux Distribution (M7)

- [ ] **EnTruck unified compatibility meta-layer**: Design the single painless installer/runtime unifying `nt-seamless` (Windows RealNT/Wine), macOS, and Android seamless modules on top of mainstream Linux distros.
- [ ] **Curated Linux + Wine software ecosystem**: Build clear, beginner-friendly installation recipes and software catalog minimizing manual Wine/runtime tinkering.
- [ ] **A/B atomic partition & rollback base**: Select/configure the base distro's A/B system slot architecture so failed driver or OS updates always recover cleanly.
- [ ] **BYO-Agent maintenance partition & hooks**: Expose a guarded A/B staging/repair environment where users can connect any external agent/LLM tool (`agy`, Claude Code / `cc`, OpenCode, etc.) to automate GPU driver installation and system fixes safely behind A/B rollback (no on-device LLM hosting required).
