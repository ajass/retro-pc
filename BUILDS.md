# Retro PC Build Tracker

Current, past, and future retro PC builds.

---

## Current

### PIII Multi-Boot
- **Status:** Planning — hardware confirmed, partition layout and install sequence defined
- **Hardware:** Slot 1 Intel Pentium III, 128GB IDE/PATA, TBD GPU/sound/RAM
- **OSes:** Windows 98 SE (with DOS 7.1), BeOS R5 Pro (with BONE), Windows Server 2003 R2 (workstation), Debian
- **Boot manager:** BootIt Bare Metal (EMBR mode)
- **Files:** builds/piii-multiboot/
- **Started:** 2026-07-09
- **Open items:** Motherboard model, RAM amount, GPU, sound card, Debian version choice, BootIt BM license

### Stream Rig
- **Status:** Planning — HP EliteDesk owned, OSSC ordered, cables needed
- **Hardware:** HP EliteDesk Mini G3 (i5-7500T, 16GB RAM, 128GB SSD), Kaico OSSC v1.8, AVerMedia GC551G2
- **Software:** Windows 10, OBS Studio (Intel QuickSync H.264 encoder), Twitch
- **Files:** builds/stream-rig/
- **Started:** 2026-07-28
- **Remaining:** VGA cable, 3.5mm Y-splitter, pegboard/bench organization

---

### Retro File Server
- **Status:** File server LXC created (CT 116). Samba + nginx + tftpd-hpa installed and running. Win11 authenticated write share working. Guest share confirmed via smbclient. HTTP and TFTP verified. Retro machine testing pending.
- **Architecture:** TrueNAS NFS export -> Proxmox /mnt/pve/retrorepo -> bind-mount into torrent LXC (/downloads/complete/retro) + file server LXC (/srv/retro). Samba + nginx + tftpd-hpa.
- **Files:** builds/retro-file-server/
- **Started:** 2026-08-06
- **Remaining:** File server LXC creation, Samba/nginx/tftpd install, test from retro machines

---

## Past

*(none yet)*

---

## Future

*(open — candidate builds may be added here as they are scoped)*