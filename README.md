# Retro PC

Combined project for retro PC builds, streaming setups, and DOS/Win98 game research.

Repo: github.com/ajass/retro-pc

## Structure

```
retro-pc/
  BUILDS.md              — Build tracker (current / past / future)
  builds/
    piii-multiboot/         — Slot 1 Pentium III multi-boot machine
    stream-rig/             — HP EliteDesk + OBS streaming setup
  games/
    dos-3d-accelerated-games.md
    dos-3d-games-archive-sources.md
    dos-3d-games-popularity-ranking.md
    dos-3d-real-hardware-play-guide.md
  inventory/
    INVENTORY.md            — Parts inventory by category (GPU, CPU, RAM, etc.)
    DRIVERS.md              — Driver matrix: hardware matched to OS drivers
  references/
    crt-flyback-crackle-repair.md
```

## Builds

See [BUILDS.md](BUILDS.md) for status of all builds.

### PIII Multi-Boot (builds/piii-multiboot/)
Slot 1 Intel Pentium III, 128GB IDE drive. Multi-boots Windows 98 SE (with DOS 7.1), BeOS R5 Pro (with BONE), Windows Server 2003 R2 (workstation conversion), and Debian using BootIt Bare Metal.

- [PROJECT.md](builds/piii-multiboot/PROJECT.md) — Full plan: hardware, partitions, install sequence, pitfalls
- [bootit-bm-research.md](builds/piii-multiboot/bootit-bm-research.md) — BootIt BM feature analysis
- [bootit-bm-manual-reference.md](builds/piii-multiboot/bootit-bm-manual-reference.md) — Manual reference for this build
- [server2003-workstation-conversion.md](builds/piii-multiboot/server2003-workstation-conversion.md) — Server 2003 to gaming workstation guide
- [nlite-configuration-guide.md](builds/piii-multiboot/nlite-configuration-guide.md) — nLite settings for lean Server 2003

### Stream Rig (builds/stream-rig/)
HP EliteDesk Mini G3 (i5-7500T, 16GB, 128GB SSD) + Kaico OSSC v1.8 + AVerMedia GC551G2 capture card. Streams retro PC output to Twitch via OBS with Intel QuickSync encoding.

- [build-plan.md](builds/stream-rig/build-plan.md) — Full build plan: hardware, Windows 10 setup, OBS config, OSSC settings, wiring, troubleshooting

## Game Research (games/)
DOS 3D-accelerated game research: master list, archive.org ISO sources, popularity rankings, and real hardware play guide for the PIII Win98 build.

- [dos-3d-accelerated-games.md](games/dos-3d-accelerated-games.md) — Master list of DOS games with 3D acceleration (Glide/OpenGL)
- [dos-3d-games-archive-sources.md](games/dos-3d-games-archive-sources.md) — Archive.org ISO sources for each game
- [dos-3d-games-popularity-ranking.md](games/dos-3d-games-popularity-ranking.md) — Popularity rankings for streaming appeal
- [dos-3d-real-hardware-play-guide.md](games/dos-3d-real-hardware-play-guide.md) — ISO prep, CD mounting, no-CD options on real hardware

## References

- [references/crt-flyback-crackle-repair.md](references/crt-flyback-crackle-repair.md) — Fix for CRT flyback transformer crackling/clicking (dust arcing): discharge, cleaning, solder inspection. Source: r/crtgaming thread on LG CRT with electric clicking and image flicker.

## Inventory (inventory/)

Parts catalog and driver matrix for all retro hardware owned.

- [inventory/INVENTORY.md](inventory/INVENTORY.md) — Full parts inventory by category: GPUs, CPUs, motherboards, RAM, sound cards, storage, networking, peripherals, monitors/CRTs, cables, software, cases/PSUs, tools, misc. Tracks quantity, condition, era, status (in-use/spare/for-sale/to-recycle), and location.
- [inventory/DRIVERS.md](inventory/DRIVERS.md) — Driver matrix cross-referencing hardware against operating systems (DOS, Win98 SE, Win2003 R2, BeOS R5, Debian, Win10). Lists driver sources, local copies, and file server storage paths.

## Merged From

This repo combines two former repos:
- github.com/ajass/pipeline-retro-pc (PIII multi-boot build)
- github.com/ajass/retro-stream-pc (streaming setup + game research)