# PenguinTruck Organization Meta Repository

This repository is the single source of truth for cross-repository planning, milestones, backlog tracking, ABI contracts, and GitHub organization defaults across all **PenguinTruck** repositories.

| File | Purpose |
|---|---|
| [`profile/README.md`](profile/README.md) | Public organization landing page rendered at [github.com/PenguinTruck](https://github.com/PenguinTruck). |
| [`ROADMAP.md`](ROADMAP.md) | Multi-repo milestones (`M0`–`M5`) and architectural direction. |
| [`TODO.md`](TODO.md) | Prioritized cross-repo backlog, tech debt, and next actions. |
| [`ABI-CONTRACTS.md`](ABI-CONTRACTS.md) | Shared binary/protocol interfaces (`shm_video.h`, `shm_audio.h`, Vulkan RPC, `nt-fs` protocol) and compatibility rules. |
| [`.github/ISSUE_TEMPLATE/`](.github/ISSUE_TEMPLATE/) | Default Bug Report & Feature Request templates inherited by org repositories. |

## Scope Rule

- **Cross-repo milestones, ABI changes, and multi-component specs** belong here (`PenguinTruck/.github`).
- **Single-repo bugs and PRs** belong in each component's own repository Issues.
