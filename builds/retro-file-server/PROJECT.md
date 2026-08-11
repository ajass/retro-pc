# Retro File Server — Build Plan

## Status: IN PROGRESS

## Purpose

Dedicated Proxmox LXC serving legacy protocols to retro machines
(PIII multiboot: Win98 SE, Server 2003 R2, XP, BeOS). Replaces USB/CD
file transfers with network access. Also serves as a download target
for retro torrents via existing Transmission container.

## Architecture

```
TrueNAS dataset (retrorepo, 755, owner: retro user, POSIX ACL)
  -> NFS export (mapall: retro user, Proxmox host IP only, NFSv4)
    -> Proxmox storage (retrorepo, /mnt/pve/retrorepo, pvesm-managed)
      -> Bind-mount into torrent LXC at /downloads/complete/retro
        -> Docker volume: /downloads/complete/retro (Transmission writes here)
      -> Bind-mount into file server LXC at /srv/retro (future)
        -> Samba (SMB1/NT1 for Win98/2003/XP)
        -> nginx (plain HTTP, autoindex)
        -> tftpd-hpa (TFTP/PXE)
```

## Key Decisions

- **NFS mapall (not maproot=root)**: All NFS access squashed to one
  unprivileged retro user. No root passthrough. Most secure option for
  a file-share dataset.
- **No helper script**: Manual NFS mount + bind-mount plumbing.
  Proxmox storage system manages the NFS mount via /etc/pve/storage.cfg.
- **No LAMP stack**: File serving only. Samba + nginx + tftpd-hpa.
  No database or PHP needed.
- **755 permissions**: Read-only from retro clients (Option A).
  Retro machines browse and download. Files loaded from TrueNAS or
  via Transmission torrents.
- **Proxmox-managed NFS (not fstab)**: Use pvesm/web UI to add NFS
  storage. Proxmox handles mount point creation and remounting.
- **Transmission integration**: Same Proxmox path bind-mounted into
  torrent LXC at /downloads/complete/retro. Per-torrent location
  set via Transmission web UI (right-click > Set Location).
- **Debian 12 / Samba 4.17**: LANMAN1 removed. Win98 SE works with
  NT1 + NTLM (requires AD Client Extensions on Win98). No lanman auth
  line in smb.conf.

## Completed Steps

- [x] TrueNAS dataset created: /mnt/pool8tb/retrorepo
  - Preset: Generic (POSIX ACL)
  - Case Sensitivity: Sensitive
  - Compression: LZ4
  - Permissions: 755, owner: retro user, recursive, future child datasets
- [x] TrueNAS NFS export created: /mnt/pool8tb/retrorepo
  - Mapall: retro user (not maproot — most secure option)
  - Maproot: blank (mapall overrides)
  - Authorized: Proxmox host IP only
  - NFSv4, sys security
- [x] Proxmox NFS storage added (via pvesm/web UI, NOT fstab)
  - Storage ID: retrorepo
  - Mount: /mnt/pve/retrorepo
  - Do NOT use fstab — Proxmox manages NFS mounts via /etc/pve/storage.cfg
  - "There is no need to modify /etc/fstab" per Proxmox docs
- [x] Transmission wired to retro mount
  - Torrent LXC bind-mount (mp3): /mnt/pve/retrorepo -> /downloads/complete/retro
  - LXC is privileged (no UID namespace offset)
  - No compose change needed — existing /downloads:/downloads volume
    covers the nested retro mount
  - NFS mapall squashes PUID=1000 to retro user (owner, rwx)
  - Transmission writes to /downloads/complete/retro, files land on TrueNAS
- [x] Transmission settings.json updated
  - incomplete-dir-enabled: false (was true)
  - Disabled because incomplete-dir staged to /downloads/incomplete (ugreen NFS)
    then moved to /downloads/complete/retro (TrueNAS NFS) — cross-filesystem
    move failed with permission denied
  - Arr stack (Sonarr/Radarr) only watches completed downloads via API,
    does NOT use incomplete-dir — disabling is safe
- [x] Tested retro torrent download
  - Max Payne 2 torrent downloaded successfully to /downloads/complete/retro
  - Files visible on Proxmox host at /mnt/pve/retrorepo

## Key Learnings

- TrueNAS child datasets created with root:root ownership that doesn't
  inherit from parent. Permission fix requires ACL editor with "Apply User"
  and "Apply Group" clicks before saving. Regular directories within the
  parent dataset inherit permissions automatically. Went with regular
  directories (Option A) for simplicity. Child datasets can be added later
  if per-dataset snapshot granularity is needed.
- Transmission incomplete-dir-enabled causes cross-filesystem move failures
  when download destination is on a different NFS export than incomplete-dir.
  Disabling incomplete-dir is safe — arr stack monitors via API, not by
  scanning the incomplete directory.
- Proxmox manages NFS mounts via pvesm/storage.cfg, NOT fstab. Using fstab
  causes "No such file or directory" errors and fights Proxmox's storage
  management system.

## File Server LXC (CT 116)

- CT ID: 116
- Hostname: retrorepo
- Resources: 1 core, 512MB RAM, 8GB disk
- OS: Debian 12 (Debian 12 standard template)
- Network: vmbr0, DHCP, IP 192.168.5.228
- Privileged container
- Nesting: may need enabling if systemd issues
- Bind-mount: mp0: /mnt/pve/retrorepo,mp=/srv/retro
  NOTE: bind-mount was missing from initial config. If /srv/retro shows
  local disk contents instead of TrueNAS dataset, run:
    pct set 116 -mp0 /mnt/pve/retrorepo,mp=/srv/retro
    pct reboot 116

## Installed Daemons

### Samba (smbd + nmbd)
  Status: running
  Config: /etc/samba/smb.conf
  Log level: 3 (for debugging)
  Shares:
    [retro] — guest read-only for retro machines
      path = /srv/retro
      guest ok = yes, force user = nobody
      server min protocol = NT1 (auto-negotiates up to SMB3)
      map to guest = Bad User
      create mask = 0666, directory mask = 0777
    [retro-admin] — authenticated write for Win11/modern clients
      path = /srv/retro
      guest ok = no, valid users = retroadmin
      force user = root
      create mask = 0644, directory mask = 0755
  Samba user: retroadmin (password: retroadmin)
  Note: server max protocol line was removed — Samba auto-negotiates.
  Original "SMB2_002" value was invalid in Samba 4.17. Removed cap
  so Win11 gets SMB3 and retro clients get NT1.

### nginx
  Status: running
  Config: /etc/nginx/sites-available/retro
  root /srv/retro, autoindex on, port 80
  Verified: HTTP directory listing works from Win11

### tftpd-hpa
  Status: running
  Config: /etc/default/tftpd-hpa
  TFTP_DIRECTORY=/srv/retro/tftp
  TFTP_ADDRESS=0.0.0.0:69
  TFTP_OPTIONS=--secure --create --verbose
  Verified: localhost TFTP transfer works (use 127.0.0.1 not localhost)

## Verification Results

- SMB share visible via smbclient: confirmed
- HTTP directory listing: confirmed from Win11 (http://192.168.5.228)
- TFTP file transfer: confirmed (localhost test)
- Win11 authenticated write share: confirmed (retro-admin share, retroadmin user)
  - Both shares point to /srv/retro — same dataset, two access methods
  - retro-admin writes appear instantly in retro guest share
- Win11 guest access: NOT working (0xC05D0003 — SMB3 guest auth issue)
  This is a Win11 SMB3 client behavior, not a server issue.
  Retro clients (Win98/2003/XP) use SMB1/NT1 — different negotiation path.
  Win11 writes via retro-admin authenticated share work fine.
- Bind-mount: confirmed working — CT 116 sees TrueNAS dataset contents
  (iso, snippets, drivers, utility, tftp)
- Retro machine testing: NOT YET DONE

## Remaining Steps

- [x] Fix bind-mount (applied: pct set 116 -mp0 /mnt/pve/retrorepo,mp=/srv/retro)
- [ ] Test from PIII retro machines
  - Win98 SE: net use \\192.168.5.228\retro (needs DSClient for NTLMv2)
  - Server 2003: net use, HTTP, TFTP
  - BeOS: HTTP download (if networked via BONE)
- [ ] Populate dataset with retro software (via Win11 retro-admin share or Transmission)
- [ ] PXE boot setup (future — TFTP daemon ready, needs DHCP config + boot images)
  - Reference: https://kentie.net/article/pxe98/index.htm (Win98 PXE install)
  - Requires: dnsmasq or router DHCP with PXE next-server pointing to 192.168.5.228

## Samba Config (smb.conf)

```ini
[global]
  workgroup = WORKGROUP
  netbios name = RETRO
  server string = Retro File Server
  server min protocol = NT1
  ntlm auth = yes
  security = user
  map to guest = Bad User
  guest account = nobody
  log level = 3
  logging = file
  unix extensions = no

[retro]
  path = /srv/retro
  read only = no
  guest ok = yes
  force user = nobody
  create mask = 0666
  directory mask = 0777

[retro-admin]
  path = /srv/retro
  read only = no
  guest ok = no
  valid users = retroadmin
  force user = root
  create mask = 0644
  directory mask = 0755
```

Note: `lanman auth` dropped — not available in Samba 4.17 on Debian 12.
Win98 SE needs AD Client Extensions for NTLMv2. If a client can't
authenticate, guest access (map to guest = Bad User) is the fallback.

## Transmission Integration

Existing Transmission container (linuxserver/transmission, PUID=1000,
PGID=1000, UMASK=022 default) downloads retro torrents to the same
TrueNAS dataset via bind-mount:

- Torrent LXC: /mnt/pve/retrorepo -> /downloads/complete/retro
- Docker volume: /downloads/complete/retro:/downloads/complete/retro
- After adding a retro torrent: right-click > Set Location >
  /downloads/complete/retro
- Files land on TrueNAS as retro:retro with 644 permissions
  (UMASK=022), readable by file server daemons (Other = r-x from 755)
- Media torrents unaffected — they go to /downloads as usual

## Rollback

- LXC can be destroyed — data lives on TrueNAS
- Proxmox NFS storage: pvesm remove retrorepo
- TrueNAS dataset: can be deleted after confirming no data needed
- No fstab entries to clean up (Proxmox-managed)

## Open Questions

- LXC ID for file server — what CT ID?
- Network — which bridge/VLAN? Same as other LXCs?
- Win98 AD Client Extensions — already installed on Win98 image?
- Track as builds/retro-file-server/ in retro-pc repo? (yes, this file)

## References

- Retro Samba gist (tinue): https://gist.github.com/tinue/9d9ce9c09e9e771169b27f6d0e859c4e
- Retro Shares (improved, Docker): https://github.com/tinue/retro-shares
- RetroNAS (comprehensive reference): https://github.com/retronas/retronas
- VOGONS Win98/Samba working config: https://www.vogons.org/viewtopic.php?t=97735
- Proxmox NFS storage docs: https://pve.proxmox.com/wiki/Storage:_NFS
- TrueNAS NFS best practices: https://datazone.de/en/aktuelles/truenas-nfs-best-practices-linux/
- TrueNAS mapall/maproot discussion: https://www.truenas.com/community/threads/mapall-maproot-better-explanation-please.54877/
- LinuxServer Transmission docs: https://docs.linuxserver.io/images/docker-transmission/