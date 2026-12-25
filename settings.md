# Fallout 3 -- Settings

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P1 2026-12-09 (exact in-game Settings tab and slider names are NOT confirmed; ini keys and the PC-fix section are sourced; nothing here was tested by running the game)

Source numbers resolve in `sources/p1_references.md`. The headings below are by topic, not by menu tab, because the tab names inside Settings were not readable (the retail manual's page 40 was not in the readable text). Part 2 of this file, "PC stability and modern-Windows compatibility", is stand-alone third-party territory: nothing else in the guide depends on it.

## Launcher / in-game menu names (what is confirmed)

The main menu entries are CONTINUE, NEW, LOAD, SETTINGS, CREW, DOWNLOADS; SETTINGS "takes you to the Settings Menu where you can adjust your gameplay, display, audio, and control preferences" (user-uploaded copy of the retail PC manual, 5 of 23 pages visible). The four categories (Gameplay, Display, Audio, Controls) come from that one-line description only; the exact tab names inside Settings are unconfirmed.
_source: P1-research 2026-12-09, refs 418 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

The launcher opens before the game (Steam build file `FalloutLauncherSteam.exe`; Epic `FalloutLauncherEpic.exe`). Its main screen shows most graphics options: resolution and anti-aliasing (up to 8x MSAA), anisotropic filtering (up to 15 samples), a Windowed toggle and an "Options" screen with a Graphics Adapter selector, a Resolution selector and a Windowed box under "Mode". Buttons seen in forum descriptions: Play, Options, Data Files, Tech Support, Exit; only Play and Options are confirmed by the pages read. Antialiasing, Anisotropic and Advanced button names are not confirmed.
_source: P1-research 2026-12-09, refs 400,413,436,438 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 4 sources, 1 language]

The Windows fix pages treat `FalloutLauncherSteam.exe` and `FalloutLauncherEpic.exe` as separate programs for graphics-preference and compatibility settings.
_source: P1-research 2026-12-09, refs 436,438 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Other confirmed behavior: the launcher's Vsync toggle is described as "broken" (set `iPresentInterval=0` in the ini instead); HDR in the in-game option refers only to HDR rendering (the image remains SDR); separate volume sliders exist for music, footsteps, voice, effects and radio, in-game audio supports up to 7.1 and cutscene audio is 2.0; subtitles show one subtitle at a time and there is no separate closed-captions mode; there is no native color-blind mode; if Play and options are greyed out, the registry key `HKLM\Software\Wow6432Node\Bethesda Softworks\Fallout3` string `Installed Path` (with a trailing backslash) must point at the game folder.
_source: P1-research 2026-12-09, refs 400 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Not confirmed from a readable source: the in-game tab holding the difficulty slider, the exact labels of the slider, the subtitle toggle and controller sensitivity, and the controller dead-zone settings. (TweakGuides was unreadable; a person with a saved copy of that page could settle it.)

## Difficulty

The five-level difficulty slider and its multipliers are in `mechanics.md` (Difficulty slider).

## File and config locations

Config INIs: `%USERPROFILE%\Documents\My Games\Fallout3\` (`Fallout.ini`, `FalloutPrefs.ini`); saves in the `Saves` subfolder; on Linux with Proton `<SteamLibrary>/steamapps/compatdata/22300/pfx/`. Back up `fallout.ini` before editing; tweaks can be tried in-session with the console command `SetGS <setting> <value>` (session-only). Resolution is stored in `FalloutPrefs.ini` (`iSize W=`, `iSize H=`). A stale `sD3DDevice` in `FalloutPrefs.ini` (old GPU name) can stop the game starting; PCGamingWiki says to copy the `PrimaryAdapterString` from the Winsat registry key. Edit the live file in Documents, not the template `Fallout_default.ini` in the install folder.
_source: P1-research 2026-12-09, refs 400,423,437 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

The launcher can rewrite graphics values and previously forced Vsync via `FalloutPrefs.ini` on every run (a mod author). The STEP INI guide says the ini files installed with the game "have many errors (at least in the DVD and Steam versions)" and to ignore tweak-guide entries not on a known valid list; it recommends read-only INIs after launcher setup. The Fallout 3 Configator (a 2009-2010 Nexus utility) exposes many variables the launcher cannot.
_source: P1-research 2026-12-09, refs 412,439 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

The threaded-AI keys sit in `Fallout.ini` per PCGamingWiki and a Steam post, in `FalloutPrefs.ini` per Windows Report: which file is right is contested.
_source: P1-research 2026-12-09, refs 400,438,440 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## INI tweaks that matter for the vanilla game

| Tweak | Section / key | What it does | Label |
|---|---|---|---|
| Disable mouse acceleration | `[Controls]` `fForegroundMouseAccelBase=0`, `fForegroundMouseAccelTop=0`, `fForegroundMouseBase=0`, `fForegroundMouseMult=0` (menu cursor: `bBackground Mouse=1`) | removes default acceleration; may also fix a dead mouse in menus | 2 sources |
| Disable Vsync | `[Display]` `iPresentInterval=0` | turns off double-buffered Vsync; the launcher can force it back on | 3 sources |
| Multi-core | `[General]` `bUseThreadedAI=1`, `iNumHWThreads=2` (try 1 if crashes); a second list adds `iNumHavokThreads` and `[Havok] iNumThreads`; `bMultiThreadAudio=0` | fixes random crashes on many-core CPUs on older builds; PCGamingWiki says it is "not required for ... the latest Steam version" (1.7.0.4) | 3 sources |
| Exit hang | `bMultiThreadAudio=0` | fixes the game hanging on close | 2 sources |
| Pip-Boy FOV | `[Display]` `fPipboy1stPersonFOV=47.0` | a smaller number gives a bigger, closer Pip-Boy | 1 source |
| Scope overlay | `[Display]` `fScopeScissorAmount=0` | removes the grey side bars in large scopes | 1 source |
| Screen splatter | `[ScreenSplatter]` `bScreenSplatterEnabled=0` | disables the blood splatter effect | 1 source |
| Z-fighting / texture flicker | `[Display]` `fNearDistance=8` (default 5) | reduces flicker; too high shows through walls | 1 source |
| Quiet holotape and museum voices | `fFilterDistortionGain=-18.2` raised to about -9.2; `fFilterdBAttenuation=11.5` lowered to about 2.5 | raises the volume of filtered voices | 1 source |
| Creative X-Fi radio stutter | `iAudioCacheSize` 2048 to 4096 | for radio stutter on Creative sound cards only | 1 source |
| Skip intro preload | `[General]` `bPreloadIntroSequence=0` | speeds menu loading | 1 source |
| Hacking thresholds | `[Hacking]` very hard 100, hard 75, average 50, easy 25, very easy 0 | minimum skill per terminal tier; adjustable | 1 source |
| Essential NPCs | `bEssentialTakeNoDamage=0` makes essential NPCs killable (author marks it NOT RECOMMENDED); `bForceNPCsUseAmmo=1` makes NPCs use ammo | difficulty-related | 1 source |
| Loaded grids | `uGridsToLoad` safe default 5; higher values "cause save corruption" per one author | | 1 source |

_source: P1-research 2026-12-09, refs 400,412,423,438 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

(The "N sources" column is per row; the table tag carries the lowest count. No key named `fMouseAccel` was found; `fDefaultFOV` is not a vanilla key in the pages read.) Frame rate and physics: the engine is tied to frame rate and above 60 FPS physics and game speed can misbehave; leave `iFPSClamp` alone; fix tools for high refresh rates are in part 2.
_source: P1-research 2026-12-09, refs 400,412,423 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

## Widescreen, ultra-wide, multi-monitor and field of view

Ultra-wide works by setting `iSize W=` and `iSize H=` in `FalloutPrefs.ini`; scaling is Hor+ and the menu and HUD are not stretched. Multi-monitor: the HUD appears on the middle display; adjust `iSafeZoneXWide`, `iSafeZoneYWide`, `iSafeZoneX` (examples: 3840x1024 uses 610/15/610; 5040x1050 uses 770/15/770); the source page flags this as needing a citation.
_source: P1-research 2026-12-09, refs 400 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Field of view: no in-game slider was confirmed; edit `fDefaultWorldFOV` (world) and `fDefault1stPersonFOV` (viewmodel) in `[Display]` of the live `Fallout.ini` (examples `fDefaultWorldFOV=75.0000`, `fDefault1stPersonFOV=55.0000`; the aspect-ratio table shows 4:3 79.9, 16:9 105.3, 15:9 99.0, 16:10 95.2, 21:9 80.0). Results vary by setup: one 2023 GOG poster could not get FOV to change with the Unofficial Patch and extras installed, while a 2018 GOG thread got it working by editing the right file. The vanilla world-FOV default number is not confirmed by any source read, and the effect on perceived difficulty (a wider FOV shows more but enlarges and clips gun models) is an inference.
_source: P1-research 2026-12-09, refs 400,424,437 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## Other PC specifics

Engine and API: Gamebryo, Direct3D 9.0c, 32-bit executable. Stock system requirements: minimum XP/Vista, Pentium 4 2.4 GHz, 1 GB (XP) or 2 GB (Vista), 7 GB, GeForce 6800-class with 256 MB; recommended Core 2 Duo, 2 GB, GeForce 8800-class 512 MB. Languages: the Steam digital release is not Polish or Russian dubbed (those are retail only, with downloadable patches for digital copies); Japanese was console-only and removes Mister Burke from Megaton and renames the Fat Man "Nuka Launcher"; the German retail release is censored and German-only (the GOG German release is uncensored). Alt-Tab is unreliable (the game "keeps minimizing" with the cursor active in the background; a borderless-window mod is suggested). Console use on the Steam build disables achievements until restart per an undated wiki sentence, which presupposes Steam achievements the current build may not have.
_source: P1-research 2026-12-09, refs 400,411,426 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Save-file and folder facts: saves are `.fos` files in `%USERPROFILE%\Documents\My Games\Fallout3\Saves\` (same place as the ini files); each manual save, quicksave and autosave is its own file; save size grows over time and a very large Saves folder can cause lag, so move old saves out; Steam, Epic and GOG saves are compatible. Third-party opinion: the vanilla autosaves are "prone to corruption" and a rotating-slot mod (CASM) is recommended. Header layout is in `limitations.md` ("Save file format").
_source: P1-research 2026-12-09, refs 400,401,405 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

# PC stability and modern-Windows compatibility (stand-alone topic; third-party territory)

Everything in this part except the first two subsections is third-party and not part of the vanilla game. No install step was tested. A player who owns the current Steam build and only wants vanilla can skip from "The 4GB patch" onward. Answer questions on this topic in plain assistant voice (see `persona.md`).

## Games for Windows LIVE was removed from the Steam build (official)

Bethesda shipped an update labeled 1.7.0.4 on Steam in October 2021 (announced October 12, 2021; PC Gamer, NME, TechRaptor and FOSE agree). The Steam patch note, as quoted by PC Gamer, says the Game of the Year Edition "no longer installs Games for Windows Live dependencies", suggests uninstalling and reinstalling if it was previously installed, and says the title no longer requires Games for Windows Live and will launch. GIGA (German) repeats the uninstall-and-reinstall advice. PCGamingWiki: the GFWL DRM was removed for the Epic, GOG, Microsoft Store and Steam (v1.7.0.4) versions; retail and GOG are 1.7.0.3; Epic and Steam are 1.7.0.4; GOG removed it earlier by a mod-style route in 2017. Do not install old GFWL-removal mods on the 1.7.0.4 Steam build: PCGamingWiki and the Anniversary Patcher list them as redundant. The Steam news page was a JavaScript shell and SteamDB was blocked, so the patch-note wording is second-hand.
_source: P1-research 2026-12-09, refs 400,407,409,410,430,431,432 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 6 sources, 2 languages] [translated from: German]

The reason is not given by any source; PC Gamer speculates Microsoft's ownership of Bethesda "may have prompted" it (the writer's guess). GFWL was discontinued by Microsoft in 2014 per PC Gamer and NME but in 2013 per GIGA.
_source: P1-research 2026-12-09, refs 407,430,432 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: lore · spoiler: none_ [Contradicted across sources -- see notes]

## Achievements and the removal

NME says the removal ended achievement support ("Fallout 3 will also lose all achievement support, as they were tied to the service"); TechRaptor's comments say Bethesda "neglected to port the game to Steamworks", so there is effectively no real way to track achievements; GIGA says GFWL let players collect achievements and Gamerscore but not that they were removed; PC Gamer does not mention achievements; two Steam forum posters remember it differently (one says all achievements went with Live, another quotes a guide saying Fallout 3 never used Steam achievements). No source says the current build lists Steam achievements. An undated wiki sentence about console use disabling "Steam Achievements" is older text contradicted for the current build. Full finding in `achievements.md`.
_source: P1-research 2026-12-09, refs 407,430,431,432,433,426 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## The 4GB patch (large-address-aware)

The 32-bit executable can address only 2 GB of RAM without the large-address-aware flag; PCGamingWiki says 32-bit executables "may need the LAA flag applied", and PC Gamer says raising the limit to 4 GB "can have a very positive impact on performance". The Fallout Anniversary Patcher (lStewieAl, Nexus, uploaded October 15, 2021) "makes the game 4GB aware"; the ModDB package by carinth01 bundles the freeware NTCore 4GB Patch to run on `Fallout3.exe` (and `fose_loader.exe`); the GOG build ships LAA pre-applied. It changes the executable, not content or game rules; risks: a Steam update or "verify files" can undo it, and an "Invalid executable" error appears if the game is not at 1.7.0.4.
_source: P1-research 2026-12-09, refs 400,408,409,412 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 4 sources, 1 language]

## Multi-core and stutter fixes

| Fix | Problem it solves | Where from / how applied | Risks |
|---|---|---|---|
| INI multi-core fix (`bUseThreadedAI=1`, `iNumHWThreads=2`) | random crashes on multi-core CPUs on older builds | PCGamingWiki recipe; edit `Fallout.ini`; "not required for the latest Steam version" | engine may struggle above 60 FPS; `iNumHWThreads` above 2 reported to crash; keep `bMultiThreadAudio=0` |
| 4GB MCTF package (ModDB, carinth01, v1.5 April 2026) | crashes, stutter, load times | replaces default and ini files and applies the 4GB patch; author warns not to change `iNumHWThreads`, `bMultiThreadAudio`, `uGridsToLoad` | changes many ini values (decals, shadows, 16x MSAA, `fDecalLifetime=600`); the author's "100% proven fix" claim is unverified; launcher can silently re-override presets |
| FOSE plugin "Fallout 3 Tick Fix" | micro-stuttering | needs FOSE (and the 1.7.0.3 downgrade for Steam) | requires the FOSE chain |
| FOSE plugin "Combat Lag Fix" | frame-rate drop in combat | same | same |
| FOSE plugin "Out-of-Memory Fix" / Heap Replacer | RAM use, out-of-memory errors with big textures, load times | same | same |
| FOSE plugin "zlib Updated" | slow zlib decompression causing stutter and long loads | same; replaces zlib 1.2.1 with 1.3.1 (about 2x faster per its page) | same |
| FO3 BSA Decompressor | stutter from compressed archives | repacks game BSA files uncompressed | disk use; reverting needs file verification |
| High FPS Physics Fix / T.E.M.P.O. / Fallout 3 High FPS Fix | game speed and physics break above 60 FPS | recommended cap of 120 FPS | one page says the High FPS Fix was "pretty much entirely generated using AI" and is experimental |
| Fallout Stutter Remover (`MaximumFPS=60`) | too-fast game on high-FPS monitors | needs FOSE | none stated |
| Triple Buffering (FOSE) | halved FPS and instability from double-buffer Vsync | same | same |

_source: P1-research 2026-12-09, refs 400,409,411,412,414,423 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

(Nearly all fixes rest on PCGamingWiki, Nexus and ModDB mod pages, which is one ecosystem, plus one Steam thread and PC Gamer. No fix was verified by running it.)

## FOSE, the 1.7.0.3 downgrade, and the unofficial bug-fix patches

FOSE (Fallout Script Extender): expands scripting for mods; "does not modify the Fallout3.exe or the G.E.C.K. files on disk, so there are no permanent side effects"; supports Steam and retail 1.7.0.3, not the 1.7.0.4 Steam build; not the Microsoft Store or Epic versions without the Anniversary Patcher. After 1.7.0.4, FOSE stopped working (PC Gamer, October 19, 2021: the team had "no timeframe" for an update). The Fallout Anniversary Patcher downgrades 1.7.0.4 to 1.7.0.3, keeps GFWL removed, makes the exe 4GB-aware, auto-loads FOSE from `Fallout3.exe` (do not use `fose_loader.exe`) and fixes a file-handle limit, a mod-limit bug and (v1.1) an Intel graphics crash. Risks: it binary-patches the exe; "Invalid executable" if the install is not on current Steam files; not for Tale of Two Wastelands 3.2 (use its own downgrader); the German low-violence version is unsupported; Steam updates can revert it; the exe becomes older than the current Steam build, so any 1.7.0.4-only fix is lost.
_source: P1-research 2026-12-09, refs 400,408,409,410 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 4 sources, 1 language]

Updated Unofficial Fallout 3 Patch (UUFO3P; Nexus, Hairylegs222 and BenWah, with Tale of Two Wastelands backports; version 3.6.6, updated December 6, 2026): fixes in-game errors and bugs in the base game and all DLC and restores broken cut content "only if fixable"; about 58,000 records. Requirements include the English GOTY edition (or v1.7.0.3+), all five DLC files present, FOSE v1.3 beta 2, Command Extender, ButcherPete FOSE, the Anniversary Patcher, ArchiveInvalidation Invalidated and a mod manager (Mod Organizer 2 preferred); start a new game, not an existing save. Other mods will conflict and "WILL MOST LIKELY BREAK YOUR SAVEGAME". PCGamingWiki says that without all five DLCs "an older bugged version will be installed". It changes vanilla behavior on purpose (quest, dialogue, leveled-list, repair-glitch and exploit fixes). The Unofficial Fallout 3 ESM Patcher optimizes thousands of records and many fixes are ported from UUFO3P.
_source: P1-research 2026-12-09, refs 400,411,413 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

Examples of vanilla behavior the 3.6.6 changelog says it changes: the Megaton player-home locker exploit for free home upgrades; the vendors' "100 repair glitch"; the Declaration of Independence and its forgery stop being quest items after Stealing Independence; a Jefferson Memorial barrier gap that let the player skip quest stages is blocked; Mentats can cause addiction (they had 0 chance); essential Little Lamplight dogs. Engine bugs the patch says remain: floating NPC weapons, wrong murder-reaction dialogue gender, looping minigun and gatling sounds, doubled follower armor after "Let's trade equipment", inaccurate multi-projectile V.A.T.S. crits, Gauss Rifle damage output.
_source: P1-research 2026-12-09, refs 413 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Small fixes listed on PCGamingWiki (each a one-line description there; none opened): Water Edges Fix, Female Pip-Boy Fix, Pip-Boy Mesh Fix, Point Lookout Horizon fix, ActorCause Save Bloat Fix (said to cut save size by up to 30%), Lip Motion Fix, Feral Ghoul Dialogue Restoration, Enable Multi-Core Threading, Sunlight Fix, Viewmodel Shading Fix, Command Extender, lStewieAl's Tweaks, ButcherPete FOSE, CASM, Yet Another Steam Overlay Fixer, Ogg Vorbis Libraries. Mod managers: Vortex or Mod Organizer 2.
_source: P1-research 2026-12-09, refs 400,411 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Windows 10 and 11 notes (vanilla-compatible, none tested)

If the game will not start at all, delete `Fallout.ini`, `FalloutPrefs.ini` and `RendererInfo.txt` from `Documents\My Games\Fallout3` (the game rebuilds them; a Steam post adds: keep the Saves folder and check folder permissions). For a crash right after launch, open Windows Settings > System > Display > Graphics, find Fallout3 and the launcher (`FalloutLauncherSteam.exe` or `FalloutLauncherEpic.exe`), Options > High Performance (add them with Browse if not listed). Compatibility mode: `Fallout3.exe` > Properties > Compatibility > Windows XP (Service Pack 3) (other XP service packs or Windows 7 if that fails) plus "Run as administrator"; one Steam poster says Windows Vista mode works better on current Windows 10/11. Multi-GPU laptops: force the discrete GPU for both the game and the launcher. Intel graphics crash: the Anniversary Patcher v1.1 fixes it; an older "Intel HD Graphics Bypass" mod is listed as redundant. PCGamingWiki's base-game troubleshooting list (vanilla-safe): disable extra monitors on start-up crashes; match `sD3DDevice` to the GPU; rename `Data\Music` or `Data\Video` to test a codec issue; run as administrator; use the DSOAL or LAV codec options for Pip-Boy radio stutter; set `bMultiThreadAudio=0` if the game hangs on exit.
_source: P1-research 2026-12-09, refs 400,409,411,436,438,440 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 6 sources, 1 language]

What players on the current Steam build report (Steam community guides and their comments, 2021 to 2026; none tested here):

| Problem | What worked for them |
|---|---|
| Crash right after Play, or no start at all, on Intel graphics and on some NVIDIA laptops | the "Intel HD Graphics Bypass Package" (a third-party file from Nexus): its `d3d9.dll` goes beside `Fallout3.exe` and its `FALLOUT.ini` into `Documents\My Games\Fallout3` |

_source: https://steamcommunity.com/sharedfiles/filedetails/?id=3395617547 , https://steamcommunity.com/sharedfiles/filedetails/?id=2633110339 , https://steamcommunity.com/sharedfiles/filedetails/?id=3554423352 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

Reported in one place each:

- A laptop with two graphics chips: the game had picked the wrong one. Write the name of the right card into `sD3DDevice="..."` in `FalloutPrefs.ini`.
- The settings files may sit under `OneDrive\Documents\My Games\Fallout3` instead of `Documents`.
- Crash on "New Game" with an AMD card: the player blamed the newer drivers; the game ran for them once DXVK (a third-party graphics layer) was in use.
- That same guide tells people to download `xlive.dll` from a file-sharing site. The current Steam build no longer uses Games for Windows LIVE (see above), so there is no reason to (model reading, 2026-12-24).

_source: https://steamcommunity.com/sharedfiles/filedetails/?id=3220819875 2026-12-24 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

Steam may count only the time spent in the launcher. The guide's way round it: give the launcher file another name and put a copy of `Fallout3.exe` in its place under the launcher's old name, so Steam starts the game directly. In the comments, one player's crash on loading stopped only when Bluetooth headphones were switched off.
_source: https://steamcommunity.com/sharedfiles/filedetails/?id=3484692177 2026-12-24 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

The multi-core lines are already in the default ini file, says a commenter in February 2026; others there say the game runs on Windows 11 with nothing changed.
_source: https://steamcommunity.com/sharedfiles/filedetails/?id=1586739526 2026-12-24 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

Windows Report still lists "Install Windows Game Live" as a step; that step is obsolete for the Steam build after 1.7.0.4 (no GFWL dependency) and applies only to retail copies. Forum opinions on Windows 11 conflict inside one Steam thread ("runs fine as standard" versus "Alt-Tabbing is a crash and always has been"): a single source with internal disagreement. One Steam poster's claims that DirectX 9 support is "broken/removed" in new drivers and that the Xbox app interferes deliberately are unverified opinion.
_source: P1-research 2026-12-09, refs 407,411,438,440 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## Sources

https://www.pcgamingwiki.com/wiki/Fallout_3 ; https://www.pcgamer.com/fallout-3-finally-freed-from-games-for-windows-live-scourge/ ; https://www.pcgamer.com/if-last-weeks-surprise-fallout-3-update-broke-your-mods-heres-a-fix/ ; https://www.nexusmods.com/fallout3/mods/24913 ; https://fose.silverlock.org/ ; https://www.moddb.com/mods/fallout3-winxp78-multicore-threading-4gb-laa ; https://www.nexusmods.com/fallout3/mods/19122 ; https://www.nexusmods.com/fallout3/mods/20611 ; https://steamcommunity.com/app/22370/discussions/0/3323114398575204522 ; full list in `sources/p1_references.md`.
