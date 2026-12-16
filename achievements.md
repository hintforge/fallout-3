# Fallout 3 -- Achievements

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**stub_source:** Xbox <!-- Xbox 360 list via vgtimes.com, kept as a checklist (the PC and Xbox lists are said to be identical with separate platform ids; the PC list ran through Games for Windows LIVE). This Steam build (1.7.0.4) has NO readable achievement tracking: see "Steam tracking finding" below. -->
**stub_fetched:** 2026-12-09
**stub_count:** 72 (50 base game resolved at P1; 22 add-on entries at P3: 19 resolved, 3 unreachable and recorded in `limitations.md`)
**recount:** partially verified against the platform's equivalent list, 22 of 22 add-on names (P3, 2026-12-16). The Steam Community stats page (https://steamcommunity.com/stats/22370/achievements) was fetched again and returned "No stats are available at this time.", so no live Steam list exists to compare. The 22 add-on names were compared with the Xbox 360 / Games for Windows LIVE list that TrueAchievements prints (all 72 names, fetched in full 2026-12-16; add-on counts 4, 4, 6, 4 and 4) and with StrategyWiki: name sets equal, 0 missing, 0 extra (the stub's three-dot "This Galaxy Ain't Big Enough..." is the page's single-character ellipsis; "Walking With Spirits" and "Into The Pitt" are spelled with capitals on TrueAchievements and in lower case on StrategyWiki). Receipt: the build's completeness check. P1 text, kept: the Steam stats page returned the same message at the P1 research run and at P1 ingestion (2026-12-09). The 50 base-game names match the Xbox 360 / Games for Windows LIVE list on StrategyWiki (50 achievements, 1,000 points) and TrueAchievements (50 base, 1,000 Gamerscore) and the other lists read.
**completeness receipt:** the build's completeness check (a working note that is not part of this guide)

## Why this file exists

This file is the corpus's single source of truth for "what achievements does this game have, and what do I need to do for each one." The reader consults it when the player asks any achievement-class question -- by name, by category, or by "what am I about to miss." On this Steam build the list is a checklist of goals: no readable source shows that the current build records any achievement. Trigger conditions below are paraphrased; the platform's developer-authored description text is not reproduced. Source numbers resolve in `sources/p1_references.md`.

## Steam tracking finding (read first)

No source read shows any achievement tracking on the current Steam edition (Fallout 3 GOTY, build 14365463, exe 1.7.0.4). SteamDB's app info page lists store data, tags and the Steam Deck test of build 14365463 and no achievements; the Steam Community stats page for the app returns "No stats are available at this time."; PCGamingWiki (edited 2 December 2026) says the Games for Windows LIVE DRM "was removed for all Epic Games Store, GOG, Microsoft Store, and Steam (v1.7.0.4) versions", the Steam version "received an update in October 2021 which also removed Games for Windows Live", and has no Steam achievements row. Games for Windows LIVE was the PC achievement layer (GamesRadar and GIGA say so); NME says the removal ended achievement support; TechRaptor says there is "effectively no real way to track your achievements"; GamesRadar and GIGA do not say whether achievements disappeared. The inference that none remain is unverified: the Steam store page is age-gated and unread, and one wiki sentence about console use disabling "Steam Achievements" is older text. Treat the 50 base-game entries below as a checklist of goals, and the 22 DLC entries as deferred.
_source: P1-research 2026-12-09, refs 310,311,312,313,325,324,430,431,432,433,426 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

P3 platform statement for the 22 add-on achievements: Fallout 3 achievements ran through Games for Windows LIVE; Steam update 1.7.0.4 removed it, and the search results show no statement that Steam achievements were added (a Steam discussion answer says Fallout 3 used Games for Windows LIVE and not Steam achievements; a petition asks Bethesda to add them; achievement mods need the Fallout Script Extender, which the update broke, and the Fallout Anniversary Patcher rolls the game back to 1.7.0.3). These pages were surfaced by a search and not fetched. Conclusion for the guide: treat all 22 add-on achievement names as goals only; no page read shows that the 1.7.0.4 Steam build awards them.
_source: P3-research 2026-12-16, refs p3:1002,1003,1004 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

One commenter claims Steam achievements existed earlier and were removed.
_source: P3-research 2026-12-16, refs p3:1002 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

The hidden flag of every entry is `unknown`: no list read (TrueAchievements, StrategyWiki, GamePressure, GameRevolution, PlayStation LifeStyle) shows a hidden or secret marker, but the Xbox 360 hidden flag is not visible on those pages either. Hidden status is "not stated"; the reader treats `unknown` as hidden.
_source: P1-research 2026-12-09, refs 307,308,309,326,327 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

Per-source differences: "Those!" is in the base list on TrueAchievements, StrategyWiki and GameRevolution (a search snippet placing it under Operation: Anchorage is not borne out). Trigger statements for quest achievements come from the TrueAchievements walkthrough and the PlayStation trophy guide, not from the quest articles; branch-by-branch detail (karma thresholds) lives in the quest and karma topics. Counter achievements (#38, #40-#43) are resolved at tip grade only.

Global rule: the base game has a point of no return near the end of the main quest; achievements not earned by then are lost unless Broken Steel is installed (see the "Take it Back!" entry).

## Progression

> **Cross-system dependency** -- see `dependencies.md` DEP-005.
> **Cross-system dependency** -- see `dependencies.md` DEP-006.
> **Cross-system dependency** -- see `dependencies.md` DEP-009.
> **Cross-system dependency** -- see `dependencies.md` DEP-015.
> **Cross-system dependency** -- see `dependencies.md` DEP-017.
> **Cross-system dependency** -- see `dependencies.md` DEP-020.
> **Cross-system dependency** -- see `dependencies.md` DEP-023.
> **Cross-system dependency** -- see `dependencies.md` PON-005.
> **Cross-system dependency** -- see `dependencies.md` SEQ-002.
> **Cross-system dependency** -- see `dependencies.md` SEQ-003.
> **Cross-system dependency** -- see `dependencies.md` SEQ-007.
> **Cross-system dependency** -- see `dependencies.md` SEQ-013.

### Vault 101 Citizenship Award
- **achievement:** vault-101-citizenship-award
- **achievement-hidden:** unknown
- **trigger_type:** progression
- **trigger:** receive the Pip-Boy 3000 from the Overseer at the 10th-birthday scene (the start of Growing Up Fast)
- **missable:** no (automatic) · **ponr-window:** n/a · **prereqs:** none
- **vector-binding:** `sections/main_quest.md` A0
- **source:** P1-research 2026-12-09, refs 100,107,125,306
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 3 sources, 2 languages]

### Escape!
- **achievement:** escape
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the quest Escape!: leave Vault 101 through the Overseer's office and the door, then confirm the exit
- **missable:** no · **ponr-window:** n/a (Trouble on the Homefront later seals the Vault) · **prereqs:** Future Imperfect
- **vector-binding:** `sections/main_quest.md` A0
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Following in His Footsteps
- **achievement:** following-in-his-footsteps
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the quest: Megaton, Moriarty's Saloon, caps from Silver at Springvale, then Galaxy News Radio; talk to Three Dog
- **missable:** no · **ponr-window:** n/a · **prereqs:** Escape!
- **vector-binding:** `sections/main_quest.md` A1
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Galaxy News Radio
- **achievement:** galaxy-news-radio
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the GNR quest: carry the dish signal from the Museum of Technology to the Washington Monument and report to Three Dog (or skip by speech and finish it later)
- **missable:** no · **ponr-window:** n/a · **prereqs:** Following in His Footsteps
- **vector-binding:** `sections/main_quest.md` A2
- **source:** P1-research 2026-12-09, refs 100,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 2 publications]

### Scientific Pursuits
- **achievement:** scientific-pursuits
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the quest: Dr. Li in Rivet City, the Jefferson Memorial rotunda holotapes, Smith Casey's garage, the Vault 112 suit and pod
- **missable:** no · **ponr-window:** n/a · **prereqs:** none noted
- **vector-binding:** `sections/main_quest.md` A3
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Tranquility Lane
- **achievement:** tranquility-lane
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** finish the Vault 112 simulation: either the fail-safe tone sequence and the Chinese-invasion terminal option, or the evil path that helps Betty (which yields the Slasher knife)
- **missable:** no (both paths complete) · **ponr-window:** n/a · **prereqs:** Scientific Pursuits underway
- **vector-binding:** `puzzles/tranquility_lane.md`
- **source:** P1-research 2026-12-09, refs 112,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** story · [Confirmed: 3 sources, 2 publications]

### The Waters of Life
- **achievement:** the-waters-of-life
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the quest: escort the scientists at the Jefferson Memorial, drain the pipes, the Enclave interrogation of Dad, escape to the Citadel
- **missable:** no (main quest; the Garza escort choice can block it) · **ponr-window:** n/a · **prereqs:** Tranquility Lane
- **vector-binding:** `sections/main_quest.md` A5
- **source:** P1-research 2026-12-09, refs 109,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** story · [Confirmed: 3 sources, 1 language]

### Picking up the Trail
- **achievement:** picking-up-the-trail
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the quest: Scribe Rothchild, the Vault 87 archive, the Little Lamplight mayor's speech check, enter Vault 87
- **missable:** no · **ponr-window:** n/a · **prereqs:** Rescue from Paradise (the Little Lamplight entrance) or a speech skip
- **vector-binding:** `sections/main_quest.md` A6
- **source:** P1-research 2026-12-09, refs 110,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Rescue from Paradise
- **achievement:** rescue-from-paradise
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the quest: Paradise Falls via Grouse (a Strictly Business favor, or 500 caps if good karma), free Penny with Rory Maclaren, Forty distraction, fast travel to Little Lamplight
- **missable:** no (the quest can be skipped; whether the achievement still unlocks on skip is not stated) · **ponr-window:** n/a · **prereqs:** Strictly Business suggested
- **vector-binding:** `sections/main_quest.md` A7
- **source:** P1-research 2026-12-09, refs 100,306,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Finding the Garden of Eden
- **achievement:** finding-the-garden-of-eden
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** free Fawkes in the Vault 87 Test Labs (fire alarm), obtain the G.E.C.K., be captured by the Enclave and speak with President Eden
- **missable:** no · **ponr-window:** Energy Weapons bobblehead window (see Vault-Tec C.E.O.) · **prereqs:** Picking up the Trail
- **vector-binding:** `sections/main_quest.md` A8
- **source:** P1-research 2026-12-09, refs 111,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** story · [Confirmed: 3 sources, 1 language]

### The American Dream
- **achievement:** the-american-dream
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** escape Raven Rock with the FEV and report to Elder Lyons at the Citadel
- **missable:** no · **ponr-window:** do not approach Raven Rock during the explosion · **prereqs:** Finding the Garden of Eden
- **vector-binding:** `sections/main_quest.md` A9
- **source:** P1-research 2026-12-09, refs 113,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** story · [Confirmed: 3 sources, 1 language]

### Big Trouble in Big Town
- **achievement:** big-trouble-in-big-town
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** rescue Red and Shorty in Germantown Police HQ, then defend Big Town (prepare with explosives, sneak, small guns or melee)
- **missable:** scenario-locked (Red must survive) · **ponr-window:** before enslaving Red in Strictly Business · **prereqs:** Red alive
- **vector-binding:** `sections/missables.md` M7
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### The Superhuman Gambit
- **achievement:** the-superhuman-gambit
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** at Canterbury Commons, talk to Uncle Roe and remove either the AntAgonizer (Ant's Sting for giving her the Mechanist's costume) or the Mechanist (Protectron's Gaze); speech, Black Widow/Lady Killer or Child at Heart help
- **missable:** no (the reward branches are exclusive; the achievement unlocks either way) · **ponr-window:** at the choice · **prereqs:** none
- **vector-binding:** `items/weapons.md`
- **source:** P1-research 2026-12-09, refs 302,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### The Wasteland Survival Guide
- **achievement:** the-wasteland-survival-guide
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** finish Moira Brown's chapters (Super-Duper Mart, radiation, Minefield, mole rat repellent, Mirelurk observer unit, injuries; chapter 3 Rivet City history, RobCo mainframe, Arlington Library)
- **missable:** scenario-locked (Moira must be alive) · **ponr-window:** before the Megaton bomb is detonated; the Dream Crusher shortcut completes it for bad karma · **prereqs:** Moira alive
- **vector-binding:** `npcs/moira-brown.md`
- **source:** P1-research 2026-12-09, refs 200,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Those!
- **achievement:** those
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Super-Duper Mart boy Brian Willks, Grayditch (Willks' house), Marigold Metro, Dr. Lesko and the ant queen hatchery; place Brian with Vera Weatherly in Rivet City
- **missable:** no (the Lesko objective is optional) · **ponr-window:** n/a · **prereqs:** none
- **vector-binding:** `items/abilities.md` (Ant Might, Ant Sight)
- **source:** P1-research 2026-12-09, refs 200,306,307
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Head of State
- **achievement:** head-of-state
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Temple of the Union (north-west of Canterbury Commons): scout the Lincoln Memorial, kill slavers, fetch the Lincoln poster from the Museum of History for Caleb Smith, wait for Hamlin at Mall Northwest Metro
- **missable:** no · **ponr-window:** n/a · **prereqs:** none noted
- **vector-binding:** `items/collectibles.md` (Lincoln)
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### The Replicated Man
- **achievement:** the-replicated-man
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Dr. Zimmer in Rivet City, holotape clues (19 sources, only several needed), Pinkerton in the bow, then the Zimmer or Harkness branch
- **missable:** no (branch-exclusive rewards) · **ponr-window:** at the branch · **prereqs:** holotapes
- **vector-binding:** `items/weapons.md`, `items/abilities.md` (Wired Reflexes)
- **source:** P1-research 2026-12-09, refs 302,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Blood Ties
- **achievement:** blood-ties
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Lucy West's letter from Megaton to Arefu, Evan King, check the families, Meresti Trainyard, Ian West, Vance
- **missable:** no · **ponr-window:** Repair bobblehead lock-out at Evan King's house (see Vault-Tec C.E.O.) · **prereqs:** the letter
- **vector-binding:** `items/abilities.md` (Hematophage)
- **source:** P1-research 2026-12-09, refs 200,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Oasis
- **achievement:** oasis
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** cleansing ritual, Harold, the Branch Tender Cypress's key, then the heart: destroy it, use Birch's sap, or use Laurel's liniment
- **missable:** no (reward branches exclusive) · **ponr-window:** at the choice · **prereqs:** none
- **vector-binding:** `puzzles/oasis_harold.md`
- **source:** P1-research 2026-12-09, refs 227,228,306
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 3 · **spoiler:** progression · [Confirmed: 3 sources, 2 languages]

### The Power of the Atom
- **achievement:** the-power-of-the-atom
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** disarm the Megaton bomb (Explosives 25) for Sheriff Simms, or detonate it for Mister Burke; talk to Simms for the reward
- **missable:** no (detonation is a point of no return for other content) · **ponr-window:** detonation costs the Strength bobblehead, Megaton houses and Moira (see M4) · **prereqs:** none
- **vector-binding:** `sections/missables.md` M4, M5
- **source:** P1-research 2026-12-09, refs 100,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Tenpenny Tower
- **achievement:** tenpenny-tower
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** negotiate the ghoul move-in with the five tenants (or kill them), Tenpenny's 500 caps, Roy Phillips, the Ghoul Mask
- **missable:** scenario-locked (do Strictly Business first) · **ponr-window:** before Tenpenny Tower is resolved · **prereqs:** Strictly Business
- **vector-binding:** `sections/missables.md` M6
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Strictly Business
- **achievement:** strictly-business
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Grouse at Paradise Falls gives a VIP list (Flak, Red, Arkansas, Susan Lancaster) to be enslaved with the Mesmetron and slave collars
- **missable:** scenario-locked · **ponr-window:** before Tenpenny Tower; after Big Trouble in Big Town; Red alive and Susan available · **prereqs:** see window
- **vector-binding:** `sections/missables.md` M6, M7
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### You Gotta Shoot 'Em in the Head
- **achievement:** you-gotta-shoot-em-in-the-head
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Mister Crowley in Underworld; collect the keys from Ted Strayer, Dukov and Dave; finish by delivering the keys, taking the armor, or killing Crowley
- **missable:** no · **ponr-window:** n/a · **prereqs:** the three keys
- **vector-binding:** `items/armor.md` (T-51b), `nav/architecture.md`
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Stealing Independence
- **achievement:** stealing-independence
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Abraham Washington (Rivet City) sends the player to the National Archives; get the password via the ink container, impersonation, Robotics Expert or by killing; the Declaration is in the main safe
- **missable:** no · **ponr-window:** n/a · **prereqs:** Sydney optional
- **vector-binding:** `items/materials.md`
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Trouble on the Homefront
- **achievement:** trouble-on-the-homefront
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** re-enter Vault 101 after the Vault 101 distress signal; Gomez, Amata, the Overseer (speech check); exit for the last time
- **missable:** scenario-locked (late in the main quest) · **ponr-window:** the quest seals Vault 101 for good · **prereqs:** an earlier main-quest stage done
- **vector-binding:** `sections/missables.md` M1, M3
- **source:** P1-research 2026-12-09, refs 306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 2 sources, 1 language]

### Agatha's Song
- **achievement:** agathas-song
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** Agatha (north-east of Meresti Trainyard): bring the Soil Stradivarius from the Vault 92 studio terminal; the sheet music is optional (for the Blackhawk)
- **missable:** no · **ponr-window:** n/a · **prereqs:** none
- **vector-binding:** `items/weapons.md` (Blackhawk)
- **source:** P1-research 2026-12-09, refs 302,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Reilly's Rangers
- **achievement:** reillys-rangers
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** start via the Chop Shop, the radio, the Statesman Hotel or a terminal; bring a fission battery for Donavan; return to Reilly; choose Eugene or the armor
- **missable:** scenario-locked (a roof generator flags the quest failed) · **ponr-window:** stay away from that generator · **prereqs:** a fission battery
- **vector-binding:** `sections/missables.md` M9
- **source:** P1-research 2026-12-09, refs 302,306,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Take it Back!
- **achievement:** take-it-back
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** complete the quest: the Liberty Prime march, the Jefferson Memorial, Colonel Autumn, activating the purifier (five ways to finish; letting it explode also counts)
- **missable:** no · **ponr-window:** telling Sentinel Lyons you are ready, then entering the Jefferson Memorial; the base game ends and every achievement not yet earned is lost unless Broken Steel is installed (`sections/dlc_broken_steel.md`) · **prereqs:** the main quest
- **vector-binding:** `sections/main_quest.md` A10
- **source:** P1-research 2026-12-09, refs 108,306,326,329
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** story · [Confirmed: 4 sources, 1 language]

### Aiding the Outcasts
- **achievement:** aiding-the-outcasts
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest Aiding the Outcasts (enter the pod) in Operation: Anchorage
- **missable:** no (cannot be missed once the add-on is started) · **ponr-window:** none · **prereqs:** Operation: Anchorage installed
- **vector-binding:** `sections/dlc_operation_anchorage.md` (Quest 1)
- **source:** P3-research 2026-12-16, refs p3:2,10,12; the name and text "Completed ..." match the TrueAchievements and StrategyWiki lists fetched at ingestion
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** dlc:operation-anchorage · [Confirmed: 2 sources, 1 language]

### The Guns of Anchorage
- **achievement:** the-guns-of-anchorage
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest by destroying the three guns and reporting to Chase
- **missable:** no for the achievement (the area itself cannot be re-entered and its four suitcases are lost, see `sections/missables.md` M55) · **ponr-window:** none · **prereqs:** Aiding the Outcasts
- **vector-binding:** `sections/dlc_operation_anchorage.md` (Quest 2)
- **source:** P3-research 2026-12-16, refs p3:3,10,12
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** dlc:operation-anchorage · [Confirmed: 2 sources, 1 language]

### Paving the Way
- **achievement:** paving-the-way
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest: the side tasks (two Chimera fuel tanks, the listening post, the pulse field) and report
- **missable:** no · **ponr-window:** none · **prereqs:** The Guns of Anchorage
- **vector-binding:** `sections/dlc_operation_anchorage.md` (Quest 3)
- **source:** P3-research 2026-12-16, refs p3:4,9,10,12
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** dlc:operation-anchorage · [Confirmed: 3 sources, 1 language]

### Operation: Anchorage
- **achievement:** operation-anchorage
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 40 points. Complete the final quest, Operation: Anchorage! (the wiki lists it as "Operation: Anchorage"; Gamepressure spells it with "!")
- **missable:** no for the achievement (the simulation closes afterwards; the Covert Ops perk needs all ten suitcases, `sections/missables.md` M58) · **ponr-window:** none · **prereqs:** Paving the Way
- **vector-binding:** `sections/dlc_operation_anchorage.md` (Quest 4)
- **source:** P3-research 2026-12-16, refs p3:5,10,12
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:operation-anchorage · [Confirmed: 2 sources, 1 language]

### Into The Pitt
- **achievement:** into-the-pitt
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest Into The Pitt: enter Downtown after Mex's gate
- **missable:** no · **ponr-window:** none · **prereqs:** The Pitt installed
- **vector-binding:** `sections/dlc_the_pitt.md` (Quest 1)
- **source:** P3-research 2026-12-16, refs p3:201,202,204
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** dlc:the-pitt · [Confirmed: 2 sources, 1 language]

### Unsafe Working Conditions
- **achievement:** unsafe-working-conditions
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest: the ten ingots, the Hole fights and the audience with Ashur
- **missable:** no · **ponr-window:** none · **prereqs:** Into The Pitt
- **vector-binding:** `sections/dlc_the_pitt.md` (Quest 2)
- **source:** P3-research 2026-12-16, refs p3:202,205
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** dlc:the-pitt · [Confirmed: 2 sources, 1 language]

### Death From Above
- **achievement:** death-from-above
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 30 points. Complete the quest (Citadel, Rockland tunnel, relay station)
- **missable:** no for the achievement (Liberty Prime is lost and Lyons can vanish, see `sections/missables.md` M64) · **ponr-window:** none · **prereqs:** Take it Back! finished with Broken Steel installed
- **vector-binding:** `sections/dlc_broken_steel.md` (Quest 1)
- **source:** P3-research 2026-12-16, refs p3:404,405,408
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** dlc:broken-steel · [Confirmed: 2 sources, 1 language]

### Shock Value
- **achievement:** shock-value
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 30 points. Complete the quest (the Tesla coil from Olney Powerworks)
- **missable:** no · **ponr-window:** none · **prereqs:** Death From Above
- **vector-binding:** `sections/dlc_broken_steel.md` (Quest 2)
- **source:** P3-research 2026-12-16, refs p3:404,405,409
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:broken-steel · [Confirmed: 2 sources, 1 language]

### The Local Flavor
- **achievement:** the-local-flavor
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest (the Calvert Mansion siege)
- **missable:** no · **ponr-window:** none · **prereqs:** Point Lookout installed; ticket from Tobar
- **vector-binding:** `sections/dlc_point_lookout.md` (Quest 1)
- **source:** P3-research 2026-12-16, refs p3:601,610,9
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** dlc:point-lookout · [Confirmed: 2 sources, 1 language]

### Walking With Spirits
- **achievement:** walking-with-spirits
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest (Mother Punga seeds, return to the cathedral); the platform lists spell the name "Walking With Spirits" (TrueAchievements) or "Walking with Spirits" (StrategyWiki)
- **missable:** no for the achievement (Sydney as a companion breaks the sequence, `sections/missables.md` M69) · **ponr-window:** none · **prereqs:** The Local Flavor
- **vector-binding:** `sections/dlc_point_lookout.md` (Quest 2)
- **source:** P3-research 2026-12-16, refs p3:601,608,9
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** dlc:point-lookout · [Confirmed: 2 sources, 1 language]

### Not of This World
- **achievement:** not-of-this-world
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest by reaching the engineering core
- **missable:** no · **ponr-window:** none · **prereqs:** Mothership Zeta installed; reach the crash site
- **vector-binding:** `sections/dlc_mothership_zeta.md` (Quest 1)
- **source:** P3-research 2026-12-16, refs p3:801,802
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** dlc:mothership-zeta · [Single source -- verify · class:community-wiki]

### This Galaxy Ain't Big Enough...
- **achievement:** this-galaxy-aint-big-enough
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 40 points. Complete the final quest, destroy the attacking ship. The TrueAchievements list prints the name with the single-character ellipsis "…"; this entry keeps the stub's three-dot spelling
- **missable:** no for the achievement (entering the bridge commits you, `sections/missables.md` M75) · **ponr-window:** none · **prereqs:** Among the Stars
- **vector-binding:** `sections/dlc_mothership_zeta.md` (Quest 3)
- **source:** P3-research 2026-12-16, refs p3:801,803
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:mothership-zeta · [Single source -- verify · class:community-wiki]

### Free Labor
- **achievement:** free-labor
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 40 points. Complete Free Labor, any ending (side with Ashur, side with Wernher, or return the baby)
- **endings:** the three endings exclude each other, but every ending awards this achievement, so it is `progression`, not `branch`
- **missable:** no · **ponr-window:** none · **prereqs:** Unsafe Working Conditions
- **vector-binding:** `sections/dlc_the_pitt.md` (Quest 3)
- **source:** P3-research 2026-12-16, refs p3:202,210,217
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:the-pitt · [Confirmed: 3 sources, 2 languages]

### Who Dares Wins
- **achievement:** who-dares-wins
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 30 points. Complete the quest (orbital strike on Adams AFB or the Citadel); the choice is made at the final terminal, and destroying the Citadel makes the Brotherhood hostile
- **endings:** both targets award the achievement, though the two outcomes exclude each other
- **missable:** yes (the target choice is final, `sections/missables.md` M66) · **ponr-window:** before pressing Fire Payload · **prereqs:** Shock Value
- **vector-binding:** `sections/dlc_broken_steel.md` (Quest 3)
- **source:** P3-research 2026-12-16, refs p3:404,405,406
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** dlc:broken-steel · [Confirmed: 2 sources, 1 language]

### A Meeting of the Minds
- **achievement:** a-meeting-of-the-minds
- **achievement-hidden:** unknown
- **trigger_type:** progression · **genre:** mission
- **trigger:** 20 points. Complete the quest; the choice of whom to kill (Desmond or Calvert) does not matter: both give it
- **endings:** both choices award the achievement
- **missable:** no for the achievement (the final choice is final, `sections/missables.md` M71) · **ponr-window:** none · **prereqs:** Thought Control (quest text not read)
- **vector-binding:** `sections/dlc_point_lookout.md` (Quest 5)
- **source:** P3-research 2026-12-16, refs p3:601,609
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 3 · **puzzle-tier:** 3 · **spoiler:** dlc:point-lookout · [Single source -- verify · class:community-wiki]

## Branch

### The G.O.A.T. Whisperer
- **achievement:** goat-whisperer
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** in Future Imperfect, take the G.O.A.T. test from Mr. Brotch in the classroom (the dialogue that skips the test forfeits it)
- **missable:** scenario-locked · **ponr-window:** the classroom scene of Future Imperfect · **prereqs:** none
- **vector-binding:** `sections/missables.md` M2
- **source:** P1-research 2026-12-09, refs 306,309,326
- **capture-method:** web_fetch · **confidence:** low · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Contradicted across sources -- see notes]
- **notes:** GamePressure says "complete Future Imperfect"; TrueAchievements and the PlayStation trophy guide say the test must be taken ("Do Not Skip It!"). Classed `branch` because it needs the non-default choice of taking the test.

### Reaver
- **achievement:** reaver
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 8 with bad karma (a karma title is awarded at the level-up)
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 8; excludes Mercenary and Protector on that level-up · **prereqs:** save before level 7-8
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Mercenary
- **achievement:** mercenary
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 8 with neutral karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 8; do a few bad acts to neutralize · **prereqs:** save before level 7-8
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Protector
- **achievement:** protector
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 8 with good karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 8 · **prereqs:** save before level 7-8
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Harbinger of War
- **achievement:** harbinger-of-war
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 14 with bad karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 14 · **prereqs:** save before level 13-14
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Pinnacle of Survival
- **achievement:** pinnacle-of-survival
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 14 with neutral karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 14 · **prereqs:** save before level 13-14
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Ambassador of Peace
- **achievement:** ambassador-of-peace
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 14 with good karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 14 · **prereqs:** save before level 13-14
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Scourge of Humanity
- **achievement:** scourge-of-humanity
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 20 with bad karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 20 · **prereqs:** save before level 19-20
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Paradigm of Humanity
- **achievement:** paradigm-of-humanity
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 20 with neutral karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 20 · **prereqs:** save before level 19-20
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Last, Best Hope of Humanity
- **achievement:** last-best-hope-of-humanity
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** reach level 20 with good karma
- **missable:** scenario-locked · **ponr-window:** the level-up that reaches 20 · **prereqs:** save before level 19-20
- **vector-binding:** `mechanics.md` (Karma)
- **source:** P1-research 2026-12-09, refs 107,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

(Karma branch note: a trophy guide advises saving at levels 7, 13 and 19, taking the good title, reloading, then stealing, looting or murdering to reach neutral and then bad. Every Level title is a `branch` achievement because each excludes the other two at that level-up.)

### Devil
- **achievement:** devil
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** 20 points. Reach level 30 with Bad Karma; needs 66,700 XP (`items/upgrades.md`); set Karma first (the Devil's Highway perk at level 24, or play evil)
- **missable:** scenario-locked (Karma at the moment level 30 is reached; the guides disagree on when to use the karma perks, `sections/missables.md` M67) · **ponr-window:** the level-up to 30 · **prereqs:** Broken Steel installed; save before level 29
- **vector-binding:** `items/abilities.md` (Add-on perks), `items/upgrades.md`
- **source:** P3-research 2026-12-16, refs p3:404,405,407
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:broken-steel · [Confirmed: 3 sources, 1 language]

### True Mortal
- **achievement:** true-mortal
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** 20 points. Reach level 30 with Neutral Karma; the Karmic Rebalance perk at level 24 sets it
- **missable:** scenario-locked (as Devil) · **ponr-window:** the level-up to 30 · **prereqs:** Broken Steel installed; save before level 29
- **vector-binding:** `items/abilities.md` (Add-on perks), `items/upgrades.md`
- **source:** P3-research 2026-12-16, refs p3:404,405,407
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:broken-steel · [Confirmed: 3 sources, 1 language]

### Messiah
- **achievement:** messiah
- **achievement-hidden:** unknown
- **trigger_type:** branch
- **trigger:** 20 points. Reach level 30 with Good Karma; the Escalator to Heaven perk at level 24 sets it
- **missable:** scenario-locked (as Devil) · **ponr-window:** the level-up to 30 · **prereqs:** Broken Steel installed; save before level 29
- **vector-binding:** `items/abilities.md` (Add-on perks), `items/upgrades.md`
- **source:** P3-research 2026-12-16, refs p3:404,405,407
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:broken-steel · [Confirmed: 3 sources, 1 language]

Note on the three level-30 titles: one guide advises saving before level 29 and changing alignment with the new perks so all three can be earned; another suggests taking the karma perks at level 30 after saving. The two disagree (contested), and the rule behind it ("Karma at the moment level 30 is reached") rests on the achievement text only. Like the level-20 titles above, each is `branch` because it excludes the other two at that level-up.
_source: P3-research 2026-12-16, refs p3:402,404 · capture: web_fetch · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:broken-steel_ [Contradicted across sources -- see notes]

## Collection

### Yes, I Play with Dolls
- **achievement:** yes-i-play-with-dolls
- **achievement-hidden:** unknown
- **trigger_type:** collection
- **trigger:** collect 10 bobbleheads (the collector's stand is not required; console-added bobbleheads do not count)
- **missable:** no · **ponr-window:** the four missable bobbleheads (Strength, Energy Weapons, Medicine, Repair) set the timing · **prereqs:** none
- **vector-binding:** `items/collectibles.md`
- **source:** P1-research 2026-12-09, refs 300,306,308,309
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]
- **notes:** classed `collection` (finite named set of 20) although only 10 of the set are needed (collection vs threshold boundary call).

### One-Man Scouting Party
- **achievement:** one-man-scouting-party
- **achievement-hidden:** unknown
- **trigger_type:** collection
- **trigger:** discover 100 locations (162 can be counted); the Explorer perk marks the map but each location must still be discovered
- **missable:** no · **ponr-window:** n/a · **prereqs:** none
- **vector-binding:** `nav/architecture.md`
- **source:** P1-research 2026-12-09, refs 106,107,309,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]
- **notes:** `collection` (finite named locations) over `threshold`; interior and unmarked edge cases unread.

### The Bigger They Are...
- **achievement:** the-bigger-they-are
- **achievement-hidden:** unknown
- **trigger_type:** collection
- **trigger:** kill all five super mutant behemoths (GNR approach, Evergreen Mills, Capitol Building, Takoma Industrial, Jury Street station)
- **missable:** scenario-locked (NPC kills of the GNR and Capitol behemoths: credit unverified) · **ponr-window:** Jury Street needs the teddy-bear rescue to spawn · **prereqs:** none
- **vector-binding:** `mechanics.md` (Enemies)
- **source:** P1-research 2026-12-09, refs 306,309,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 0 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]

### Weaponsmith
- **achievement:** weaponsmith
- **achievement-hidden:** unknown
- **trigger_type:** collection
- **trigger:** build one of each of the seven custom weapons from schematics (bottlecap mine, dart gun, deathclaw gauntlet, Nuka-grenade, railway rifle, Rock-It Launcher, Shishkebab)
- **missable:** no · **ponr-window:** none forced · **prereqs:** schematics and junk components
- **vector-binding:** `items/materials.md` (component list and workbench places; seller agreement in `items/merchants.md`; stats of the seven weapons in `items/weapons.md`)
- **source:** P1-research 2026-12-09, refs 303,306,308,309; P4-research 2026-12-16, refs p4:11,12,7,19 (the seven schematic weapons, components, sellers and the Deathclaw gauntlet's "none sold" confirmed against the crafting and workbench pages; no new trigger text)
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 4 sources, 1 language]

### Vault-Tec C.E.O.
- **achievement:** vault-tec-ceo
- **achievement-hidden:** unknown
- **trigger_type:** collection
- **trigger:** find all 20 bobbleheads
- **missable:** yes (four missable: Strength, Energy Weapons, Medicine, Repair) · **ponr-window:** Strength before the Megaton bomb is detonated; Energy Weapons during a late main-quest escape (see `sections/missables.md`); Medicine during Trouble on the Homefront; Repair at the first attempt on the door · **prereqs:** none
- **vector-binding:** `items/collectibles.md`
- **source:** P1-research 2026-12-09, refs 300,306,308,309
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** late-game · [Confirmed: 4 sources, 1 language]

### Mill Worker
- **achievement:** mill-worker
- **achievement-hidden:** unknown
- **trigger_type:** collection · **genre:** mission
- **trigger:** 20 points. Hand all 100 steel ingots to Everett (in tens). The platform lists read at ingestion print "Found All 100 Steel Ingots" (TrueAchievements) and "Found 100 Steel Ingots" (StrategyWiki); Gamepressure's own table says "all 10 ingots" but its body says 100, so the contested threshold is 100
- **missable:** no (the steelyard stays open after Free Labor) · **ponr-window:** none · **prereqs:** Unsafe Working Conditions; any time after Free Labor
- **members:** all 100 ingots at group level in `items/dlc_collectibles.md` (per-ingot container text rests on one site)
- **vector-binding:** `items/dlc_collectibles.md`
- **source:** P3-research 2026-12-16, refs p3:201,202,203,206,213,214,215,216,218,219
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:the-pitt · [Confirmed: 3 sources, 1 language]

## Threshold

### The Nuka-Cola Challenge
- **achievement:** the-nuka-cola-challenge
- **achievement-hidden:** unknown
- **trigger_type:** threshold · **genre:** mission
- **trigger:** deliver 30 Nuka-Cola Quantums to Sierra Petrovita in Girdershade
- **missable:** no (more than 30 carried: she takes all) · **ponr-window:** keep exactly 30 spare · **prereqs:** 30 Quantums (Ronald Laren does not count)
- **vector-binding:** `items/collectibles.md`
- **source:** P1-research 2026-12-09, refs 304,306,326
- **capture-method:** web_fetch · **confidence:** high · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** progression · [Confirmed: 3 sources, 1 language]
- **notes:** `threshold` because vending-machine and encounter supply is unbounded.

### Doesn't Play Well with Others
- **achievement:** doesnt-play-well-with-others
- **achievement-hidden:** unknown
- **trigger_type:** threshold
- **trigger:** kill 300 people; on a normal run kill raiders, or kill everybody in towns on a spare save with autosave off
- **missable:** no (the counter must be reached in a single game; it does not carry over) · **ponr-window:** cumulative within one save lineage · **prereqs:** none
- **vector-binding:** `sections/missables.md` M29
- **source:** P1-research 2026-12-09, refs 307,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 2 sources, 1 language]

### Slayer of Beasts
- **achievement:** slayer-of-beasts
- **achievement-hidden:** unknown
- **trigger_type:** threshold
- **trigger:** kill 300 creatures; ants, deathclaws, dogs, mirelurks, mole rats, radroaches, super mutants and yao guai count
- **missable:** no · **ponr-window:** cumulative · **prereqs:** none
- **vector-binding:** `mechanics.md` (Enemies)
- **source:** P1-research 2026-12-09, refs 306
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 0 · **spoiler:** progression · [Single source -- verify · class:editorial-en]

### Silver-Tongued Devil
- **achievement:** silver-tongued-devil
- **achievement-hidden:** unknown
- **trigger_type:** threshold · **genre:** social
- **trigger:** win 50 speech challenges; invest in Speech early; an exploit: the Big Town Bittercup/Pappy challenge repeats (agree with Bittercup that no one understands her, end the talk, ask Pappy "You came here with Bittercup, right?")
- **missable:** no (the loop vanishes if you lose that challenge once) · **ponr-window:** use the loop only at 100% chance · **prereqs:** Speech
- **vector-binding:** `sections/missables.md` M30
- **source:** P1-research 2026-12-09, refs 307,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 0 · **puzzle-tier:** 3 · **spoiler:** none · [Confirmed: 2 sources, 1 language]

### Data Miner
- **achievement:** data-miner
- **achievement-hidden:** unknown
- **trigger_type:** threshold
- **trigger:** hack 50 terminals (Science); hack every terminal you meet; stay hidden if the owner is near
- **missable:** no · **ponr-window:** cumulative · **prereqs:** Science
- **vector-binding:** `puzzles/terminal_hacking.md`
- **source:** P1-research 2026-12-09, refs 307,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 2 sources, 1 language]

### Keys are for Cowards
- **achievement:** keys-are-for-cowards
- **achievement-hidden:** unknown
- **trigger_type:** threshold
- **trigger:** pick 50 locks (every locked door or container you can open); stay hidden when the owner is present
- **missable:** no · **ponr-window:** cumulative · **prereqs:** Lockpick
- **vector-binding:** `puzzles/lockpicking.md`
- **source:** P1-research 2026-12-09, refs 307,326
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 0 · **puzzle-tier:** 0 · **spoiler:** none · [Confirmed: 2 sources, 1 language]

## Discovery

### Psychotic Prankster
- **achievement:** psychotic-prankster
- **achievement-hidden:** unknown
- **trigger_type:** discovery
- **trigger:** while pickpocketing someone, place a live frag grenade or frag mine in their inventory, then step away (pulse mines and grenades do not work); sneak, light off, no heavy armor suggested
- **missable:** no · **ponr-window:** n/a · **prereqs:** Sneak
- **vector-binding:** `achievements.md`
- **source:** P1-research 2026-12-09, refs 306,307
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 0 · **puzzle-tier:** 3 · **spoiler:** none · [Confirmed: 2 sources, 1 language]

## Unreachable (DLC; three entries)

Three of the 22 add-on achievements could not be resolved because the research run did not read the page that holds the detail. They stay `scaffold` with `deferred-to: limitations`; each is recorded in `limitations.md` ("P3 ingestion log") with what blocked research. P3 is the last phase of this cascade, so nothing remains deferred to a later phase.

### Among the Stars
- **achievement:** among-the-stars
- **achievement-hidden:** unknown
- **trigger_type:** progression
- **trigger:** 20 points. Complete the quest (the add-on page says: the spacesuit from an astronaut in cryo, three generator targets and the spacewalk to the teleporter); the quest page itself was not read
- **deferred-to:** limitations (the Among the Stars quest page was not read)
- **status:** scaffold
- **vector-binding:** `sections/dlc_mothership_zeta.md` (Quest 2)
- **source:** P3-research 2026-12-16, refs p3:801
- **capture-method:** web_fetch · **confidence:** low · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** dlc:mothership-zeta · [Hypothesis -- unverified]

### Alien Archivist
- **achievement:** alien-archivist
- **achievement-hidden:** unknown
- **trigger_type:** collection
- **trigger:** 20 points. Collect all alien captive recordings (TrueAchievements: "Collected all Alien Captive Recordings"); the walkthrough says every earlier one must be held before the death ray hub teleporters, which cannot be reversed until the quest ends. The total and the list of recordings were not read (a collection needs every member as a claim)
- **missable:** yes (latest safe point: before the death ray teleporters, `sections/missables.md` M74) · **ponr-window:** before the death ray teleporters
- **deferred-to:** limitations (the alien captive recorded-log pages were not read)
- **status:** scaffold
- **vector-binding:** `items/dlc_collectibles.md`
- **source:** P3-research 2026-12-16, refs p3:801,803
- **capture-method:** web_fetch · **confidence:** low · **enemy-tier:** 2 · **puzzle-tier:** 2 · **spoiler:** dlc:mothership-zeta · [Hypothesis -- unverified]

### Bog Walker
- **achievement:** bog-walker
- **achievement-hidden:** unknown
- **trigger_type:** collection · **genre:** mission
- **trigger:** 40 points. Discover all locations within Point Lookout (TrueAchievements prints "Discovered all locations within Point Lookout"). The count is assumed to be the 31 marked locations; the location list was not read (a collection needs every member as a claim)
- **missable:** no · **ponr-window:** none (any time) · **prereqs:** Point Lookout installed
- **deferred-to:** limitations (the Point Lookout location list was not read)
- **status:** scaffold
- **vector-binding:** `nav/dlc_point_lookout.md` (Zones), `items/dlc_collectibles.md`
- **source:** P3-research 2026-12-16, refs p3:601,602
- **capture-method:** web_fetch · **confidence:** medium · **enemy-tier:** 1 · **puzzle-tier:** 1 · **spoiler:** dlc:point-lookout · [Single source -- verify · class:community-wiki]

## Genre vocabulary

- `mission` -- quest-completion achievements bound to one named quest (used for the Pip-Boy-listed quests).
- `social` -- speech-driven achievements.

## Sources

- Canonical Steam list (returned no data on 2026-12-09, at the research run and at ingestion): https://steamcommunity.com/stats/22370/achievements
- Mirror used at Stage 0: https://vgtimes.com/games/fallout-3/achievements-and-trophies/xbox-360/ plus the five per-DLC pages beneath it.
- Lists read at P1: https://www.trueachievements.com/game/Fallout-3/achievements ; https://strategywiki.org/wiki/Fallout_3/Achievements_and_trophies ; https://www.gamepressure.com/fallout3/list-of-achievements/z5168f ; https://www.gamerevolution.com/guides/42160-fallout-3-achievements-list ; https://www.playstationlifestyle.net/2009/03/26/trophy-guide-fallout-3 ; walkthrough https://www.trueachievements.com/walkthroughfull.aspx?walkthroughid=99
- Per-achievement sources are in each entry's `source` line (numbers resolve in `sources/p1_references.md`; `refs p3:` numbers in `sources/p3_references.md`).
- Fetched at P3 ingestion (2026-12-16) for the platform recount: https://www.trueachievements.com/game/Fallout-3/achievements (72 names, full list) and https://strategywiki.org/wiki/Fallout_3/Achievements_and_trophies; the Steam stats page again returned no stats.

## Coverage check (P1 ingestion)

Base game: 50 stubs -- 50 resolved at walkthrough grade (one with a source conflict, The G.O.A.T. Whisperer; five counter achievements at tip grade: Doesn't Play Well with Others, Slayer of Beasts, Silver-Tongued Devil, Data Miner, Keys are for Cowards) -- 0 deferred -- 0 unreachable. Coverage line: partially verified; names unverified against the live platform list because no Steam list exists (see header). The mechanical set-completeness receipt is in the build's completeness check.

## Coverage check (P4 ingestion, 2026-12-16)

P4 (core gear) touched one entry: Weaponsmith (the seven schematic weapons, their components and sellers; no change to its trigger). Counts are unchanged: 72 stubs, 69 resolved, 3 unreachable. Set-completeness re-run in the build's completeness check ("P4 re-run"): expected 72, actual 72, missing 0, extra 0, duplicates 0, overlay keys 27, `overlay_without_entry` 0. Recount: all 72 names compared with the TrueAchievements Xbox 360 / Games for Windows LIVE list fetched 2026-12-16 (72 live, 0 missing, 0 extra); the Steam stats page again returned no stats. Coverage line: verified against the platform's equivalent list (72 of 72); unverified against a live Steam list.

## Coverage check (P3 ingestion, 2026-12-16)

Add-ons: 22 stubs -- 19 resolved (Operation: Anchorage 4, The Pitt 4, Broken Steel 6, Point Lookout 3, Mothership Zeta 2) -- 0 deferred to a later phase (P3 is the last) -- 3 unreachable (Among the Stars: the quest page was not read; Alien Archivist: the alien captive recording list was not read; Bog Walker: a collection whose Point Lookout location list was not read), all recorded in `limitations.md` with `deferred-to: limitations`. Resolution grade: quest-completion entries rest on the Fandom wiki and, for most, a second publication (Gamepressure or Gamer Guides); Mill Worker's contested threshold (10 or 100 ingots) is settled at 100 by the platform lists' own text. Coverage line: partially verified against the platform's equivalent list (the Xbox 360 / Games for Windows LIVE names on TrueAchievements, 22 of 22 add-on names, set equal); unverified against a live Steam list (none exists). Mechanical receipt (expected 72, actual 72, missing 0, extra 0, duplicates 0; overlay keys 27, without entry 0): the build's completeness check, section "P3 re-run".
