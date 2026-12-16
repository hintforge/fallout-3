# Fallout 3 -- Controls

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-09
**research_run:** P1 2026-12-09 (PC keyboard and mouse defaults confirmed; controller layout comes from the Xbox 360 console guide; remap and accessibility threads were unreachable)

Keybindings for the PC (keyboard and mouse) version, controller input, and what is known about remaps. Source numbers resolve in `sources/p1_references.md`: the retail PC manual diagram [418], StrategyWiki [415], MagicGameWorld [416], GameStar (German, 2008) [422] and SuperCheats [417].

## Default bindings (PC keyboard and mouse)

| Action | Default |
|---|---|
| Move forward / strafe left / back / strafe right | W / A / S / D |
| Look | Mouse |
| Attack | Left mouse button |
| Aim / Block | Right mouse button (also labeled Alt in the manual's key diagram) |
| Activate | E |
| Open or close the Pip-Boy (hold = Pip-Boy light) | Tab |
| Ready weapon / reload (hold to holster or ready) | R |
| Jump | Space |
| Sneak | Left Ctrl |
| Run / Always run | Left Shift / Caps Lock |
| Auto-move forward | Q |
| Wait | T |
| Grab (pick up or drop) | Z |
| Toggle first/third person (hold to adjust camera; wheel zooms in third person) | F (and mouse wheel) |
| Quick save / quick load | F5 / F9 |
| Hotkey slots for weapons and aid | Number keys 1 to 0 |
| Pause menu | Esc |
| Console | the ` / ~ key |

_source: P1-research 2026-12-09, refs 415,416,418,422 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 4 sources, 2 languages]

(Rows carry different corroboration: movement is confirmed by four sources, run/auto-move by two, the Esc pause menu by one [415]. The table tag shows the strictest common count.) The label for the aim/block key differs between sources (the manual diagram lists both "Alt L" and right-click; web tables list Alt in one place and right mouse in another); the sources do not disagree on function. Treat right mouse as primary and Alt as an alternate or legacy label until tested.
_source: P1-research 2026-12-09, refs 415,416,418 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## V.A.T.S. controls (PC)

| Action | Default |
|---|---|
| Enter V.A.T.S. (hold to scan) | V |
| Select target / target a body part | Left click, mouse over the part |
| Switch target | click the left/right arrows (A/D listed by one source) |
| Accept the queued attacks | E |
| Exit V.A.T.S. / cancel queued attacks | Right click |

_source: P1-research 2026-12-09, refs 415,416,418 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

Tapping the V.A.T.S. key rapidly reveals hidden or far enemies; holding it on PC zooms out while keeping targets highlighted.
_source: P1-research 2026-12-09, refs 204 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Controller

Native XInput support; PCGamingWiki lists "Full controller support" as "Partial support" (some menus still need keyboard and mouse). The cell marks for controller remapping, sensitivity and Y-inversion did not survive text extraction, so they are not stated here. Known bug: with a controller the drop button can disappear from the inventory, preventing item drops.
_source: P1-research 2026-12-09, refs 400 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Default Xbox 360-style layout as documented for the console game: left stick move, right stick look, left-stick click crouch, right-stick click pick up/drop, A activate, B Pip-Boy (hold = flashlight), X reload (hold = holster), Y jump, right trigger attack, left trigger aim/block, right bumper V.A.T.S., left bumper first/third person (hold = adjust camera), D-pad quick-swap weapons, Start pause, Back wait. In V.A.T.S.: left stick body part, right stick target, A confirm, B cancel, right trigger select target. Caveat: this is the Xbox 360 console guide; that the PC build's XInput mapping is identical is assumed, not stated. You cannot toggle walk/run on a controller: push the left stick part-way to walk.
_source: P1-research 2026-12-09, refs 417 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

The in-game Controls menu allows remapping: a 2013 commenter on the console guide says Start > Settings > Controls > action mapping changes the buttons. A New Vegas forum thread says controls can be switched but not unmapped and that there is no external control config file (shares the engine; not confirmed for Fallout 3).
_source: P1-research 2026-12-09, refs 417,420 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

`FalloutPrefs.ini` `[Controls]` holds bindings as hex codes (digits 3-4 keyboard, 5-6 mouse, 7-8 controller; `FF` = unbound): one forum user's inference from a New Vegas ini.
_source: P1-research 2026-12-09, refs 420 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

## Common remaps players make

Sources on recommended remaps are thin. Alternate move keys: a 2009 Nexus thread has a player with a wrist problem who wanted the right mouse button as "move forward"; the game "does not really allow it" natively, and an external remapping program made right-click trigger sneak instead. Deleting `FalloutPrefs.ini` restores default controls (a second copy may sit in the Saves folder).
_source: P1-research 2026-12-09, refs 419 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

Mouse acceleration is on by default: set `fForegroundMouseAccelBase`, `fForegroundMouseAccelTop`, `fForegroundMouseBase` and `fForegroundMouseMult` to 0 in `[Controls]`; `bBackground Mouse=1` is for the menu cursor. A Japanese fan-wiki thread titled "abnormal mouse acceleration in patch 1.1.0.35" and a Bethesda forum thread are cited by PCGamingWiki as the origin (cited, not read).
_source: P1-research 2026-12-09, refs 400,423 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Mod-added hotkeys (grenade throw and others) exist; one modder moves "hold breath" (default C) to K and the flashlight (B) to L to avoid clashes (mod-specific, not vanilla). A "PC Keyboard Map" mod by DMichaels is a printable keyboard map of the vanilla keys.
_source: P1-research 2026-12-09, refs 421 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

On PC the console command `player.getav karma` shows the exact karma value.
_source: P1-research 2026-12-09, refs 101,203 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Accessibility-rebind discussion

One-handed or limited-wrist play: only the 2009 thread above; no dedicated accessibility-rebind guide for Fallout 3 was found. A console-guide commenter complains there is no option to choose left- versus right-hand movement on controller; no fix was offered. No hold/toggle option for sneak and no per-input controller dead-zone setting were documented by any source read. The claim that "Take All" and "Exit" cannot be remapped came from a search summary of a Nexus profile page and was not read. A 2008 German hands-on says mouse aiming is easier than gamepad aiming and that new players may lean on V.A.T.S. (pre-release opinion).
_source: P1-research 2026-12-09, refs 417,419,422 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

## Sources
- https://strategywiki.org/wiki/Fallout_3/Controls ; https://www.magicgameworld.com/pc-controls-for-fallout-3/ ; https://www.scribd.com/document/324871785/Fallout-3-PC-Manual ; https://www.gamestar.de/artikel/fallout-3-angespielt-so-steuert-sich-die-pc-version,1948509.html ; https://www.supercheats.com/guides/fallout-3/xbox-360-controls ; https://www.pcgamingwiki.com/wiki/Fallout_3 ; https://www.nexusmods.com/fallout3/mods/20611
