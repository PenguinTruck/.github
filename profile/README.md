# PenguinTruck

Modular open-source infrastructure for seamless Linux + Windows desktop integration, paravirtualized Vulkan GPU remoting, zero-copy IVSHMEM media bridges, and dual-engine (`RealNT KVM` ↔ `Wine over kernel ntfs3`) Bottle orchestration.

## Repository Map

| Repository | License | Layer | Summary |
|---|---|---|---|
| [**nt-seamless**](https://github.com/PenguinTruck/nt-seamless) | MIT | Orchestrator | Pure-Python dual-engine Bottle orchestrator (`RealNT KVM` ↔ `Wine + ntfs3`), backend, and `nt-bottle` CLI. |
| [**nt-seamless-ui**](https://github.com/PenguinTruck/nt-seamless-ui) | **GPL-3.0** | Desktop UI | Optional PyQt5 scaffold desktop manager (`lsw-ui`), isolated due to `PyQt5` GPL-3.0 licensing. |
| [**penguin-vgpu**](https://github.com/PenguinTruck/penguin-vgpu) | MIT | GPU Remoting | Paravirtualized Vulkan 1.3 remoting stack (`nt-vk-host` + guest ICD `nt-vk-icd64.dll` + `vk.xml` RPC codegen) without SR-IOV or vGPU licenses. |
| [**nt-rail**](https://github.com/PenguinTruck/nt-rail) | MIT | Seamless Display | Linux X11 compositor + FreeRDP 3 RAIL client, IVSHMEM WGC blitter, Porter-Duff layered alpha compositing, clipboard/file transfer + XDND, Z-order sync, cursor parking, and `nt_balloon.py`. |
| [**nt-shm-agent**](https://github.com/PenguinTruck/nt-shm-agent) | MIT | Windows Agent | Guest user-session agent (`nt-shm-agent.exe` + `nt-tsf64/32.dll`): per-window WGC capture, high-frequency input/cursor-park, WASAPI `IAudioClient3` loopback + mic, and TSF IME bridge. |
| [**nt-audio**](https://github.com/PenguinTruck/nt-audio) | MIT | Audio Bridge | Ultra-low-latency Linux IVSHMEM audio daemon (`nt-audio-host`) with JACK, PipeWire, PulseAudio, and ALSA backends + adaptive drift-compensating resampler. |
| [**nt-fs**](https://github.com/PenguinTruck/nt-fs) | MIT | Storage (`C:\`) | Transparent online/offline Windows `C:\` FUSE3 bridge (`nt-fs-host`, `nt-fs-agent.exe`), 3D Branch-on-Lock, suspend/conflict queue & base swapper (`lsw`), and polkit/systemd kernel `ntfs3` mounter. |
| [**nt-fs-disk**](https://github.com/PenguinTruck/nt-fs-disk) | **GPL-2.0** | Offline NTFS | Optional rootless offline NTFS-on-qcow2 server (links `libntfs-3g`, isolated in its own GPL-2.0-or-later repository). |
| [**nt-registry**](https://github.com/PenguinTruck/nt-registry) | MIT | Registry | Pure-Python Windows Registry (`regf`) hive reader, `.reg`/Wine codec, and bidirectional `RealNT ↔ Wine` registry sync (`nt-reg`). |
| [**nt-gatefs**](https://github.com/PenguinTruck/nt-gatefs) | MIT | Storage (`Z:\`) | Permission-gated Linux → Windows reverse FUSE filesystem proxy (`nt-gatefs`) with interactive host access confirmation. |
| [**penguin-providers**](https://github.com/PenguinTruck/penguin-providers) | MIT | Linux Ecosystem | Pluggable Linux desktop, Wayland compositor, dialog, and distro adapters (KDE/GTK sidebar places ready; Wayland compositor PRs welcome). |

## Architecture Overview

```text
Linux Host Desktop
├── nt-seamless (Orchestrator + CLI) ◄── nt-seamless-ui (Optional PyQt5 UI)
├── nt-rail (X11 Compositor + FreeRDP 3 RAIL + XDND/Clipboard) ◄── IVSHMEM (128 MB) ──► nt-shm-agent (WGC + Input + TSF IME)
├── nt-audio (JACK / PipeWire / Pulse / ALSA)                  ◄── IVSHMEM Ring ──────► nt-shm-agent (WASAPI IAudioClient3)
├── penguin-vgpu (nt-vk-host on RTX / Radeon / Intel)          ◄── AF_VSOCK RPC ──────► nt-vk-icd64.dll (DXVK / Zink / Vulkan)
├── nt-fs (nt-fs-host + lsw + kernel ntfs3 / nt-fs-disk)       ◄── AF_VSOCK / qcow2 ──► nt-fs-agent.exe (Windows C:\)
├── nt-registry (regf + .reg / Wine sync)                      ◄── QGA / NTFS hive ───► RealNT & Wine prefixes
└── nt-gatefs (Permission-gated Linux FUSE)                    ─── virtiofs / Z:\ ────► Windows Guest
```

## Planning & Cross-Repo Tracking

- [ROADMAP.md](https://github.com/PenguinTruck/.github/blob/main/ROADMAP.md) — Organization milestones (`M0`–`M7`): Windows seamless, multi-guest `penguin-vgpu`, macOS & Android seamless, and the long-term **EnTruck** consumer Linux distribution (A/B rollback + curated Wine/app ecosystem + BYO-Agent safe repair partition)
- [TODO.md](https://github.com/PenguinTruck/.github/blob/main/TODO.md) — Active cross-repo backlog & known tech debt
- [ABI-CONTRACTS.md](https://github.com/PenguinTruck/.github/blob/main/ABI-CONTRACTS.md) — Shared wire/IVSHMEM ABI boundaries across repositories
