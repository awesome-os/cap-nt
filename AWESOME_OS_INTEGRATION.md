# Awesome-OS Integration & Takeover Roadmap (`cap-nt`)

`awesome-os/cap-nt` integrates **LiberNT/LiberNT** (baseline commit `65783de`) into the Awesome-OS 4-plane architecture so we can maintain, finish, and align its kernel, graphics, and Win32 subsystems alongside our existing stack.

## Canonical Metadata
- **Capability ID:** `io.github.awesome-os.cap-nt`
- **SemVer-Triplet:** `0.0.0-t39da0e87.840afaf9.2e02e0e6.0`
- **Zone / Plane:** `runtime` / `core` (`specialize: true`, `x86_64-v3-b8g_v1@dispatch`)
- **Primary Toolchain:** `toolchain-clang.cmake` (pure Clang + LLD)
- **License Preservation:** `GPL-2.0-or-later` / `LGPL-2.1-or-later` (preserved verbatim from `COPYING*`)

## Subsystem Mapping to Awesome-OS

| `cap-nt` Subsystem | Awesome-OS Target Layer | Integration Goal |
| :--- | :--- | :--- |
| `NTOS:MM`, `NTOS:CC`, `NTOS:PNP` | `core/` + `kernel-patches` | Align memory/cache/PnP contracts with Awesome-OS kernel primitives |
| `NTFS_NEW` | `core/storage/` | Share block-ring invariants (`abi/classes/block.abi`) |
| `D3D11`, `D3D12`, `DXGI`, `DCOMP`, `VULKAN-1` | `cap-dawn`, `cap-skia`, `osmium-driver-win32` | Reuse live API tests & composition/dirty-rect swap-chain behavior |
| `WIN32U`, `GDI32`, `DWRITE` | `cap-desktop`, `osmium-driver-win32` | Fix text layout parity (`DWRITE` #4364–#4366) & window capture |
| `KERNEL32`, `NTDLL`, `CMD` | `core/` + `toolchain/sdk/` | Close Win32 API gaps (#4256) & CLI pipe/Unicode bugs (#4367–#4373) |
| `ATAPI`, `E1000E`, `HDAUDBUS`, `AR5212` | `drivers/` | Align with Awesome-OS bus/driver plane rules |

## Prioritized Takeover Backlog (from Upstream Snapshot)
1. **Win32 Compatibility Gaps:** `#4256` (`RtlSetSearchPathMode`, `ActiveComputerName`, pinned feeds), `#4249` (locale inheritance).
2. **DirectWrite Layout Fixes:** `#4364` (`DetermineMinWidth`), `#4365` (`SetIncrementalTabStop`), `#4366` (`SetFontFallback`).
3. **CLI Pipe & Encoding Parity:** `MORE` (`#4371`–`#4373`), `CHOICE` (`#4369`–`#4370`), `FORFILES` (`#4368`), `TREE` (`#4367`), `SORT` (`#4361`), `WHERE` (`#4360`).
4. **Driver Integration:** `#4291` (Atheros AR5212/AR5424 Wi-Fi HAL port) & active PRs `#4336` (`NTFS_NEW`), `#4337` (`DDRAW`), `#4375` (`NTOS:PNP`).

## Syncing Upstream
```bash
git remote add upstream https://github.com/LiberNT/LiberNT.git
git fetch upstream master
```
