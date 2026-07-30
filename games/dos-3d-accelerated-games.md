# DOS Games with 3D Acceleration (Glide / OpenGL)

Compiled 2026-07-28. Sources: VOGONS DOS Glide Games List (Stiletto),
VOGONS Revised Voodoo Games for DOS, gulikoza's DOSBox Glide
compatibility page, VOGONS MiniGL threads.

Notes on the link types:
- Static Link: Glide is compiled into the game executable. Harder to
  wrap/emulate (nGlide/dgVoodoo cannot intercept the calls).
- Dynamic Link: Game loads external glide2x.ovl / glide2x.dll. Easy to
  wrap with nGlide, dgVoodoo, openglide, etc.

## DOS Glide Games

| Game | Link Type | Notes |
|---|---|---|
| Actua Soccer (OEM) | Static | |
| Actua Golf | Static | Gremlin/Interplay |
| Archimedean Dynasty / Schleichfahrt | Dynamic | Use nGlide or dgVoodoo2 for best results in DOSBox |
| Battle Arena Toshinden | Static | |
| Battlecruiser 3000AD / 3000AD 2.0 | Static | |
| Blood (+ Plasma Pack) | Dynamic | Needs 3dfx patch. Works with dgVoodoo. Set memsize=63 in DOSBox |
| Burnout: Championship Drag Racing | Static | Includes Player's Choice Edition |
| Carmageddon (+ Max Pack, Splat Pack) | Dynamic | Needs 3dfx patch (3dfxrow.zip). Works with dgVoodoo |
| Descent II (D2_3dfx / D2VOODOO) | Static | Officially supported 3dfx patch. Works with openglide. Also: Destination Quartzon (OEM), The Infinite Abyss |
| Dreams to Reality | Dynamic | Menus not visible with openglide. Voodoo1-only on real hardware |
| EuroFighter 2000 (EF 2000) | Static | Includes TACTCOM + GFX+ expansion. v2.0 also exists |
| Extreme Assault | Dynamic | Demo confirmed working in DOSBox Glide |
| Fatal Racing / Whiplash | Static | OEM version. Incompatible with DOSBox Glide (needs hw emulation) |
| Grand Theft Auto | Dynamic | Includes Limited Edition, Mission Pack #1 London 1961 |
| Jet Fighter III: Platinum Edition | Static | |
| Jet Fighter: Full Burn | Static | |
| Lands of Lore 2: Guardians of Destiny | Dynamic | Some wrapper-related problems. Use memsize=63 for larger levels |
| NASCAR Racing 2 | Static | Includes Grand National Series Expansion Pack |
| NASCAR Racing 1999 Edition (DOS) | Static | |
| Pyl (Pył) | Static | Polish title |
| Prost Grand Prix (1998) | Static | |
| Redguard: The Elder Scroll Adventures | Dynamic | Set cycles <20000 to start, memsize=63 for larger levels |
| Screamer 2 / Bleifuss 2 | Dynamic | Set lfb=write for best performance in DOSBox |
| Screamer Rally / Bleifuss Fun | Dynamic | Set lfb=write for best performance in DOSBox |
| Shadow Warrior | Dynamic | |
| Starfighter 3000 (OEM) | Static | |
| Tie Break Tennis 98 | Static | |
| Tomb Raider | Both | Static and dynamic link versions exist. Use Eidos Voodoo Rush patch. Also: Tomb Raider Gold, Unfinished Business |
| UEFA Champions League 96/97 | Static | |
| VR Soccer '96 (OEM) | Static | |
| Whiplash | Static | Same as Fatal Racing |
| X-CAR: Experimental Racing | Both | Static and dynamic link versions |

Additional titles from gulikoza's list (less commonly confirmed):
- Battlecruiser 3000AD (Interplay)
- Dreadnought (Ocean UK)
- Gears n Guts (Gremlin/Interplay)
- iM1A2 Abrams Tank (Interactive Magic)
- Mercs
- Mortificator (Lobotomy/Playmates)
- Toshinden (Digital Dialect/Playmates)
- Virtua Squad
- Xidious (Eclipse Software)

## DOS OpenGL (MiniGL) Games

3dfx MiniGL was a subset of OpenGL 1.1 created by 3dfx as a stopgap,
implementing only the functions needed for specific games. Early
3dfx hardware (Voodoo 1/2) lacked full OpenGL support. The MiniGL
driver was distributed as a local file (e.g. opengl32.dll) in the
game folder.

| Game | Notes |
|---|---|
| Quake (GLQuake) | The primary DOS OpenGL game. Use latest 3dfx MiniGL (1.47). DOS version supports software + OpenGL rendering |

Note: Quake 2 and Half-Life also use MiniGL but are Windows-only.
They are not DOS games. Various other games listed as "3dfx" or "Glide"
on some lists actually use Direct3D or OpenGL under Windows.

## Games Sometimes Mistaken for DOS 3D-Accelerated

These are commonly misattributed. Clarification:

| Game | Reality |
|---|---|
| MDK | 3dfx version is Windows-only. DOS version exists but software-only |
| POD | Windows-only (confirmed by multiple VOGONS posters) |
| Incoming | Windows-only |
| Unreal | Windows-only |
| Terminal Velocity | Has S3 ViRGE support, not 3dfx/Glide |
| MechWarrior 2 | Had separate 3dfx edition, but compatibility is complex. Titanium release was Direct3D |
| SpecOps | Windows-only |
| Alien Vs Predator | Windows-only, Direct3D |
| Magic Carpet 2 | 1995 game, predates Glide. No Glide patch known |

## Emulation Notes

For DOSBox users (with the gulikoza Glide patch or nGlide/dgVoodoo):
- Dynamic-link games work best: just swap the glide2x.ovl/dll
- Static-link games are harder: need the DOSBox Glide patch or real
  Voodoo hardware
- OpenGL/MiniGL games (Quake) need the 3dfx MiniGL driver placed
  locally
- Real Voodoo 1 hardware has the best compatibility. Voodoo 2 adds
  speed but some games (Dreams to Reality) are Voodoo1-only
- nGlide (Zeus Software) is a modern Glide wrapper for Windows that
  handles most dynamic-link DOS games when run through DOSBox

## References

- VOGONS DOS Glide Games List: https://www.vogons.org/viewtopic.php?f=13&t=886
- VOGONS Revised Voodoo Games for DOS: https://www.vogons.org/viewtopic.php?t=14486
- gulikoza DOSBox Glide compatibility: http://www.si-gamer.net/gulikoza/glide.html
- VOGONS MiniGL discussion: https://www.vogons.org/viewtopic.php?t=86524
- nGlide compatibility: http://www.zeus-software.com/downloads/nglide/compatibility
- vetz Voodoo 2 DOS Glide compatibility matrix: https://www.infania.net/misc/gona/3D/index.html