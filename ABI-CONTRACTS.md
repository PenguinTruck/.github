# Cross-Repo ABI & Protocol Contracts

Because `PenguinTruck` components are decoupled into standalone repositories, any wire-format or shared-memory struct change **must** remain coordinated across both sides of an interface.

## 1. IVSHMEM Video / Input / IME (`shm_video.h`)

- **Shared by**: `nt-rail/common/shm_video.h` ↔ `nt-shm-agent/common/shm_video.h` (and magic/layout offset referenced by `nt-audio/common/shm_video.h`).
- **Backing region**: 128 MB QEMU `ivshmem-plain` PCI BAR2 (`/dev/shm/<vm>-ivshmem`).
- **Rules**:
  - Keep struct sizes, field offsets, and magic/version constants identical across all copies.
  - Any breaking layout change MUST bump the ABI version magic and update `test_rail_unit.c` (`test_shm_abi`) and `test_audio_dsp.c` (`test_abi_layout`) in the same release.
  - Non-breaking flag additions should use reserved bits/bytes with `0` = legacy default behavior.

## 2. IVSHMEM Audio Ring (`shm_audio.h`)

- **Shared by**: `nt-audio/common/shm_audio.h` ↔ `nt-shm-agent/common/shm_audio.h`.
- **Placement**: Fixed offset (`NT_SHM_AUDIO_OFFSET`) inside the same 128 MB IVSHMEM region, isolated from video frame slots.
- **Rules**:
  - Lock-free single-producer / single-consumer (SPSC) rings using acquire/release atomic head/tail indices.
  - Control fields (such as `mic_mode` and target latency) must remain atomic-safe for hot switching via `nt-audio-host --set-mic`.

## 3. Vulkan RPC Protocol (`penguin-vgpu/protocol/`)

- **Owned by**: `penguin-vgpu` (`vk_protocol.h`, `vk_codec.h`, `gen_vk_rpc.py`).
- **Consumed by**: `penguin-vgpu/host/nt_vk_host.c` ↔ `penguin-vgpu/guests/*/nt_vk_icd.*` (and lightweight window/swapchain metadata in `nt-rail/common/vk_protocol.h`).
- **Rules**:
  - `gen_vk_rpc.py` is the single generator for opcode enums and struct serializers; generated headers (`gen/`) are never committed.
  - Any new guest OS backend (`guests/linux`, `guests/android`, `guests/macos`) must speak the exact same wire codec and transport framing.

## 4. Storage FUSE / Agent / Disk Protocol (`nt-fs/nt-fs/proto.h`)

- **Shared by**: `nt-fs` (`nt-fs-host` ↔ `nt-fs-agent.exe`) and `nt-fs-disk` (GPL-2.0-or-later).
- **Rules**:
  - `nt-fs-host` communicates with `nt-fs-disk` strictly over a Unix domain socket (`-u`) as a separate process — never by linking `libntfs-3g` into MIT-licensed binaries.
  - Protocol opcodes (e.g. `OP_GETSD`, read/write/stat/rename/unlink) must stay backwards-compatible between `nt-fs` and `nt-fs-disk`.
