# Driver Matrix — Hardware to OS Matching

> Last updated: 2026-08-09
> Status: Initial scaffold -- no drivers matched yet

---

## Purpose

This file cross-references the hardware inventory against operating systems
in use or planned for the retro PC builds. Each table shows what drivers are
needed, where to get them, and whether they are available locally.

The goal: when building or restoring a machine, look up the OS column, find
the hardware rows, and know exactly which drivers to install and where they
live.

---

## Operating Systems Tracked

| OS | Version | Build | Architecture | Status |
|----|---------|-------|--------------|--------|
| MS-DOS | 7.1 | PIII Multi-Boot | x86 | Planned |
| Windows 98 SE | 4.10.2222 | PIII Multi-Boot | x86 | Planned |
| Windows Server 2003 R2 | 5.2.3790 | PIII Multi-Boot | x86 | Planned |
| BeOS R5 Pro | 5.0.3 + BONE | PIII Multi-Boot | x86 | Planned |
| Debian | TBD | PIII Multi-Boot | x86 | Planned |
| Windows 10 | 22H2 | Stream Rig | x64 | Planned |

Add more OS rows as builds are added.

---

## GPU Drivers

| Hardware (Make/Model) | DOS | Win98 SE | Win2003 R2 | BeOS R5 | Debian | Win10 | Driver Source | Local Copy | Notes |
|-----------------------|-----|----------|------------|---------|--------|-------|---------------|------------|-------|
| | | | | | | | | | |

**Driver sources to note:**
- NVIDIA: nvlegacy drivers (ForceWare 81.98 for Win98, 82.69 for Win2003)
- AMD/ATI: Catalyst legacy (varies by card era)
- 3dfx: Voodoo drivers (amigamerlin, x3dfx community drivers)
- BeOS: often limited to VESA/Rage 128; check BeOS compatibility lists
- DOS: usually not needed (VESA, or Glide for 3dfx)

---

## Sound Card Drivers

| Hardware (Make/Model) | DOS | Win98 SE | Win2003 R2 | BeOS R5 | Debian | Win10 | Driver Source | Local Copy | Notes |
|-----------------------|-----|----------|------------|---------|--------|-------|---------------|------------|-------|
| | | | | | | | | | |

**Notes:**
- DOS: TSR drivers (CTCM, CTSYNTH for Creative; UNIVBE for generic)
- Win98: VxD and early WDM drivers
- Win2003: WDM drivers (many Win2K/XP drivers work)
- BeOS: limited support; Sound Blaster 16/AWE/Audigy have BeOS drivers
- Debian: ALSA -- check snd-* module support per chipset
- Win10: most legacy cards unsupported; use generic if available

---

## Motherboard / Chipset Drivers

| Hardware (Make/Model) | DOS | Win98 SE | Win2003 R2 | BeOS R5 | Debian | Win10 | Driver Source | Local Copy | Notes |
|-----------------------|-----|----------|------------|---------|--------|-------|---------------|------------|-------|
| | | | | | | | | | |

**Notes:**
- Chipset INF drivers (Intel, VIA, SiS, ALi)
- ACPI/APIC drivers
- BIOS updates if applicable

---

## Network Drivers

| Hardware (Make/Model) | DOS | Win98 SE | Win2003 R2 | BeOS R5 | Debian | Win10 | Driver Source | Local Copy | Notes |
|-----------------------|-----|----------|------------|---------|--------|-------|---------------|------------|-------|
| | | | | | | | | | |

**Notes:**
- DOS: packet drivers (CRYNWR packet driver collection)
- Win98/2003: NDIS drivers from manufacturer
- BeOS: limited NIC support (3Com, some Realtek)
- Debian: kernel module (e100, 3c59x, 8139too, etc.)
- Win10: most legacy NICs have inbox drivers

---

## Storage Controllers

| Hardware (Make/Model) | DOS | Win98 SE | Win2003 R2 | BeOS R5 | Debian | Win10 | Driver Source | Local Copy | Notes |
|-----------------------|-----|----------|------------|---------|--------|-------|---------------|------------|-------|
| | | | | | | | | | |

**Notes:**
- IDE/PATA: usually inbox in all OSes
- SATA controllers (Promise, SIIG, VIA): may need manufacturer drivers
- SCSI: ASPI layer for DOS/Win98, manufacturer drivers for others

---

## Peripherals

| Hardware (Make/Model) | Type | DOS | Win98 SE | Win2003 R2 | BeOS R5 | Debian | Win10 | Driver Source | Local Copy | Notes |
|-----------------------|------|-----|----------|------------|---------|--------|-------|---------------|------------|-------|
| | | | | | | | | | | |

Types: mouse, keyboard, joystick, gamepad, wheel

---

## Driver Archive Sources

| Source | URL | What it covers | Quality |
|--------|-----|----------------|---------|
| Phil's Computer Lab driver archive | https://phil-s pc.net/ (verify URL) | Retro GPU, sound, chipset | Curated, period-correct |
| Vogons drivers forum | https://www.vogons.org/ | Community-collected drivers | Forums, links |
| NVIDIA legacy drivers | https://www.nvidia.com/drivers (legacy) | GeForce legacy | Official archive |
| AMD legacy drivers | https://www.amd.com/support (legacy) | Radeon/ATI legacy | Official archive |
| 3dfx archive | http://www.falconfly.de/ | Voodoo 1-5 drivers | Community archive |
| DriverGuide | https://www.driverguide.com/ | Broad, user-uploaded | Variable quality |
| Win2K/XP driver archive | https://www.catalog.update.microsoft.com/ | WU catalog | Official |

---

## Local Driver Storage

Drivers should be mirrored to the retro file server for access during builds.

| Server Path | Contents | Status |
|-------------|----------|--------|
| /srv/retro/drivers/dos/ | DOS TSRs, packet drivers | Not started |
| /srv/retro/drivers/win98se/ | Win98 SE drivers | Not started |
| /srv/retro/drivers/win2003/ | Win2003 R2 drivers | Not started |
| /srv/retro/drivers/beos/ | BeOS drivers | Not started |
| /srv/retro/drivers/debian/ | Linux firmware/modules | Not started |
| /srv/retro/drivers/win10/ | Win10 legacy drivers | Not started |

File server: CT 116, 192.168.5.228 (SMB share accessible from retro machines)

---

## Legend

- **Driver Source:** Where to download (URL, disc, local path)
- **Local Copy:** Whether a copy exists on the file server or local disk
- **Notes:** Version numbers, compatibility warnings, install order quirks
- **blank cell:** Not applicable or not yet researched