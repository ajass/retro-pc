# DOS 3D-Accelerated Games — Real Hardware Play Guide

For the Win98 PIII build (ASUS 440BX, AGP 2x). Covers ISO
preparation, CD mounting on real hardware, no-CD options, and
BIN/CUE-to-ISO conversion.

## The Core Issue

Most DOS games from 1996-1998 do NOT have copy protection. They
simply check for a CD in the drive (volume label or file presence).
GameCopyWorld focuses on Windows-era copy protection (SafeDisc,
SecuROM, LaserLock) and has very few DOS no-CD patches. The Tomb
Rider GCW page shows "Protection: None" — only game tools, no
no-CD fix. This is typical for DOS titles.

This means you have three options on real hardware, and none of
them require a patched exe.

## Option 1: Burn ISOs to CD-R (Simplest, Universal)

Works for every game. No patches, no tools, no compatibility
issues. The Win98 build has an optical drive.

Burn with any burning software:
- Linux: Brasero, K3b, or `cdrecord`
- Windows 98: Easy CD Creator, Nero, or CDRWIN
- Modern PC: Any burning program, then move CD-R to the build

CD-R is cheap. A spindle of 50 costs ~$15. You only need one per
game (install once, play from CD).

Downside: you need a CD-R drive and blank discs. If the Win98
build has a CD-RW drive, burn directly on it. Otherwise burn on
a modern PC and move the discs.

## Option 2: DAEMON Tools on Win98 (Virtual Mount)

DAEMON Tools was available for Windows 98. It creates a virtual
CD-ROM drive and mounts ISO files directly. No CD-R burning.

Steps:
1. Install DAEMON Tools on the Win98 build
2. Mount the ISO as a virtual CD drive
3. Install the game from the virtual drive
4. The game sees a real CD-ROM drive — no patching needed

Download: Old version of DAEMON Tools (v3.29 or v3.47) supports
Win98. Available on archive.org and retro computing sites.
Search "daemon tools windows 98" on archive.org.

Caveat: DAEMON Tools is a Windows program. It works for DOS
games running under Win98 (DOS sessions), but not for pure
DOS mode (booting to DOS without loading Windows). If a game
requires pure DOS mode (not Win98 DOS box), use Option 1 or 3.

## Option 3: FAKECD.EXE (DOS Virtual CD)

FAKECD is a DOS TSR (terminate-and-stay-resident) utility that
maps a hard drive folder to a CD-ROM drive letter. The game
thinks it is reading from a CD, but it is reading from the
hard drive. Faster load times, no disc swapping.

Steps:
1. Copy the CD contents to a folder on the hard drive
   (e.g., C:\GAMES\TOMBRAID\)
2. Run FAKECD to assign a drive letter:
   `FAKECD D: C:\GAMES\TOMBRAID`
3. Install the game from D:
4. Play — the game sees D: as a CD-ROM drive

FAKECD variants:
- FAKECD.EXE — original, widely circulated on BBS and
  coverdisc CDs in the 90s
- FAKECD by Christoph J. Buchholz — most common version
- SUBST — built-in DOS command, simpler but some games
  detect it is not a real CD-ROM and refuse to run

Where to get FAKECD:
- Search "fakecd.exe" on archive.org
- VOGONS file library
- DOS utilities collections on retro computing sites

Caveat: FAKECD is a TSR and consumes memory. On a 64MB PIII
system, this is negligible. Some games check for specific CD
volume labels — FAKECD can set the volume label to match.

## No-CD Patches — What Actually Exists

Most DOS games on our list do not need no-CD patches because
they have no copy protection. The CD check is just a volume
label or file presence check, defeatable by Options 2 or 3.

GameCopyWorld coverage for our specific titles:

| Game | GCW Page | No-CD Patch? | Notes |
|---|---|---|---|
| Tomb Raider | Yes | No | "Protection: None." Save editors only |
| Carmageddon | Yes (Carmageddon 2 page) | No | DOS original not listed separately |
| Quake | Yes (Quake II page) | No | Quake DOS is shareware/registered, no CD check |
| Blood | No | No | Not on GCW. GOG/Steam re-releases handle this |
| Descent II | Yes (Descent 3 page) | No | DOS version not listed separately |
| Shadow Warrior | Yes | No | 3D Realms shareware model |
| Grand Theft Auto | Yes | No | DOS version not listed separately |
| All others | No | No | Too obscure for GCW |

The pattern is clear: DOS games predate the copy protection arms
race. No-CD patches are a Windows-era phenomenon. For DOS on
real hardware, FAKECD or DAEMON Tools is the answer.

## Quake — Special Case

Quake is the easiest. The registered version (quake106 on
archive.org) installs fully to the hard drive. The CD is only
needed for installation and CD audio (music). After install,
GLQuake runs from the hard drive with no CD check.

If you want CD audio music, you need the CD mounted (or rip
the audio tracks to MP3/OGG and use a source port that supports
external music files).

## BIN/CUE to ISO Conversion

Several archive.org downloads are BIN/CUE format, not ISO. For
burning to CD-R, BIN/CUE works fine with most burning software
(CDRWIN, Nero, Brasero, cdrecord). But if you want ISO for
DAEMON Tools or consistency, you need to convert.

### Which Games Need Conversion

Already ISO (no conversion needed):
- Tomb Raider Gold — .bin/.cue (actually BIN/CUE)
- Actually, let me re-check the format column from the archive
  sources file...

From dos-3d-games-archive-sources.md:

Already ISO format (mount/burn directly):
- Blood: Blood_DOS_1997_for_Windows_10.iso
- NASCAR Racing 2: .iso
- NASCAR Racing 1999: Nascar1999.iso
- Actua Soccer: Actua Soccer.iso
- VR Soccer '96: VRSoccer96Semifinals3D.iso
- Burnout Drag Racing: BURNOUT_Ver_1_23.iso
- Battlecruiser 3000AD: .iso
- Lands of Lore 2: LOLG_CD1-4.iso (4 ISOs)
- Redguard: Redguard.iso (also .mdf — use the ISO)

BIN/CUE format (needs conversion to ISO, or burn as BIN/CUE):
- Grand Theft Auto: GrandTheftAuto.bin/.cue
- Carmageddon: Carma.bin/.cue
- Descent II: descent-ii.bin/.cue
- Shadow Warrior: SWARRIOR.bin/.cue
- Screamer Rally: scrmrlly.bin/.cue
- Fatal Racing: FATAL.bin/.cue
- EF2000: Track 01.bin/.cue (multi-track: 7 audio + 1 data)
- Extreme Assault: Extreme Assault.bin/.cue
- Archimedean Dynasty: AD.bin/.cue
- Prost Grand Prix: PGP.bin/.cue
- Dreams to Reality: DREAMS1-2.bin/.cue
- Tomb Raider Gold: TR1_GOLD_D1.bin/.cue
- Starfighter 3000: .cue/.img (IMG format, close to ISO)
- Quake: QUAKE106.BIN/.cue

### Conversion Tools

**bchunk** (Linux/macOS):
```
sudo apt install bchunk       # Debian/Ubuntu
brew install bchunk           # macOS

# Single-track (data-only) BIN/CUE to ISO:
bchunk game.bin game.cue game_iso

# Multi-track (e.g., EF2000 with audio + data):
# bchunk extracts each track separately.
# Track 1 (data) becomes the ISO.
# Tracks 2+ (audio) become .cdr files (CD audio).
bchunk EF2000.bin "CD [EF_DIR].cue" ef2000_iso
# Result: ef2000_iso01.iso (data), ef2000_iso02.cdr (audio), ...
```

**ccd2iso** (Linux):
```
sudo apt install ccd2iso
ccd2iso input.img output.iso
```
Use for CloneCD IMG files (Starfighter 3000).

**Windows tools**:
- UltraISO — opens BIN/CUE, saves as ISO. Commercial, ~$30.
- PowerISO — same. Commercial, ~$30.
- MagicISO — same. Free version limited to 300MB.
- ISOBuster — can extract data track from BIN/CUE to ISO.
  Free version handles most cases.

### Multi-Track BIN/CUE (EF2000)

EF2000 has 7 audio tracks + 1 data track. The data track is
what you need for the ISO. The audio tracks are CD audio
(in-game music).

For burning to CD-R: burn the full BIN/CUE with CDRWIN or
Brasero — it will recreate the multi-track CD perfectly,
including audio.

For DAEMON Tools: DAEMON Tools mounts BIN/CUE directly.
No conversion needed. Mount the .cue file.

For ISO-only: extract the data track with bchunk. You lose
CD audio music (game still plays, just no music). If the game
has MIDI or Sound Blaster music as an alternative, this is
fine. EF2000 has a software music option.

### Summary Table: Format and Best Approach

| Rank | Game | Format | Burn CD-R | DAEMON Tools | FAKECD |
|---|---|---|---|---|---|
| 1 | Tomb Raider Gold | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 2 | Quake | BIN/CUE | Burn BIN/CUE | Mount .cue | Install from CD, run from HD (no CD check) |
| 3 | Grand Theft Auto | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 4 | Carmageddon | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 5 | Blood | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 6 | Descent II | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 7 | Shadow Warrior | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 8 | Redguard | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 9 | NASCAR Racing 2 | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 10 | Screamer Rally | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 11 | EF2000 | BIN/CUE (multi) | Burn BIN/CUE | Mount .cue | Copy + FAKECD (loses CD audio) |
| 12 | Extreme Assault | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 13 | Lands of Lore 2 | ISO (x4) | Burn ISOs | Mount .iso | Copy + FAKECD (swap discs) |
| 14 | Archimedean Dynasty | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 15 | Actua Soccer | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 17 | Fatal Racing | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 18 | NASCAR 1999 | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 21 | Burnout Drag Racing | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 24 | Starfighter 3000 | IMG/CUE | Burn CUE | Mount .cue | Copy + FAKECD |
| 25 | VR Soccer '96 | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 27 | Battlecruiser 3000AD | ISO | Burn ISO | Mount .iso | Copy + FAKECD |
| 28 | Prost Grand Prix | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |
| 29 | Dreams to Reality | BIN/CUE | Burn BIN/CUE | Mount .cue | Copy + FAKECD |

## Recommendation for the Win98 Build

The fastest path to playing all 23 games:

1. Install DAEMON Tools v3.47 on the Win98 build (one-time)
2. Mount ISO or BIN/CUE as virtual CD for each game
3. Install each game from the virtual CD
4. Play from the virtual CD

No CD-R burning. No patching. No FAKECD memory overhead.
DAEMON Tools handles both ISO and BIN/CUE natively. For
multi-track BIN/CUE (EF2000), DAEMON Tools mounts the .cue
file and all tracks are available, including CD audio.

If a game requires pure DOS mode (not a Win98 DOS box):
- Burn the ISO/BIN/CUE to CD-R
- Boot to DOS with CD-ROM driver loaded
- Install and play from the CD

If DAEMON Tools is unavailable or you prefer not to install it:
- Burn each game to CD-R (simplest, most reliable)
- Or use FAKECD.EXE for hard-drive-only play

## Sources

- GameCopyWorld: Tomb Raider page (Protection: None, no no-CD fix)
  https://gamecopyworld.eu/games/pc_tomb_raider.shtml
- FAKECD by Christoph J. Buchholz (archive.org, VOGONS)
- DAEMON Tools v3.47 (Win98 compatible, archive.org)
- bchunk: https://wiki.archlinux.org/title/bchunk
- Baeldung BIN/CUE to ISO guide:
  https://www.baeldung.com/linux/convert-cue-bin-img-images-to-iso