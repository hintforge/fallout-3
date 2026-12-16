# Fallout 3 -- Architecture

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**research_run:** P4 2026-12-16 (content-category table rows only: weapons, ammunition, consumables); P3 2026-12-16 (add-on areas, edges added at P3, 3C add-on locks and keys; the five add-ons' files are `nav/dlc_*.md` and `sections/dlc_*.md`); P1 2026-12-09 (zone graph, chapters, optional content); P2 2026-12-09 resumed 2026-12-15 (support topology, locks-and-keys, map data, location disambiguation, second edge table; per-zone gate lists are in `nav/z01_*.md` to `nav/zU_*.md`)

Cross-zone structural primitives. The persona reads this file for all cross-zone reasoning -- lookahead warnings (Rule 2), backtrack queries (Rule 3), reachability checks (Rule 4), locks-and-keys notifications (Rule 5). Per-zone gate lists are in `nav/<zone>.md` (one file per zone id below, written at P2) and reference this file's graph. Drift between this file and per-zone files is a bug; run a consistency pass after each ingestion. Source numbers (`refs`) resolve in `sources/p1_references.md` (P1 lines, bare numbers) and `sources/p2_references.md` (P2 lines, `refs p2:` numbers).

## Hintforge manifest

<!-- Read by the reader at session start (see docs/corpus-format.md §3). Bump corpus-core-version only when a change to docs/corpus-format.md would break an older reader; see the Versioning subsection in that doc. game-version-* fields describe the game build the corpus was authored against (player-supplied at setup; required as of v3); they are orthogonal to corpus-core-version (which is the schema axis). -->

```
corpus-core-version: 6
game-version: "1.7.0.4 (Steam GOTY, build 14365463)"
game-version-platform: "PC / Steam"
game-version-as-of: 2026-12-09
vector-extensions: puzzles, npcs, factions, reputation, optional_zones
```

## Vector extensions

<!-- Wizard populates from Step 7 conditional-creation decisions. One entry per extension created. Reader uses this list to route topical questions to the right folder. Semantics are one line each; folders may be absent if the game does not need them. -->

- `puzzles/` -- discrete puzzle files with hint ladders (terminal hacking, lockpicking, quest riddles), indexed by `puzzles/index.md`
- `npcs/` -- named individual NPCs (any `entity-status`: hostile, friendly, convertible, party, neutral), indexed by `npcs/index.md`. Hostility is a state via `entity-status: hostile`, not a class identity. Generic-mob combat content continues to route via the `enemy` vector to `mechanics.md` (no folder needed for that).
- `factions/` -- group entities the player has a relationship with, indexed by `factions/index.md`
- `reputation/` -- reputation tracks / alignment surfaces (karma; no per-faction standing meter was found at P1, see `reputation/index.md`), indexed by `reputation/index.md`
- `optional_zones/` -- side content keyed to parent zone IDs from the zone graph

## Zone Graph

**Game-type label:** open-world-with-distinct-dungeons
**Localization-mechanism class:** map-system
**Entry node:** vault_101 (the player's home Vault; the prologue ends with the Escape! quest)
**Hub nodes:** Megaton, Rivet City, the Citadel, GNR plaza (the four settlements the main quest keeps returning to)
**Source-language set:** English (developer), plus German and Polish with real content read at P1; Russian, Japanese and French not reached (see `limitations.md`)

> Game-type label confirmed: 163 marked locations on one seamless wasteland map reachable by fast travel, plus loading-screen interiors (Vaults, Metro, Raven Rock), and a mostly linear main-quest spine that can be partly skipped. Localization class confirmed: Pip-Boy world map and local map with compass quest markers; Prima gives official zone numbers with latitude and longitude.
> _source: P1-research 2026-12-09, refs 106,100,123,125,126 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 4 sources, 3 languages]

> Location counts: 163 marked locations in the base game with the Lawbringer perk taken (162 without; the Regulator HQ marker appears only with that perk); the "locations discovered" counter caps at 162 because the Vault 101 marker is not counted.
> _source: P1-research 2026-12-09, refs 106,107 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

**Nodes (zone ids; the grid is the 21 numbered StrategyWiki zones plus the underground link; sub-ids "zone.sub" are Prima's official-guide numbers):**

| Zone-id | Name | Evidenced contents | tier |
|---|---|---|---|
| z01 | Northwest Territories | 1.01 Raven Rock, 1.04 Fort Constantine, 1.07 Deathclaw Sanctuary, 1.11 WKML Broadcast Station | none |
| z02 | Northern Mountains | 2.08 Paradise Falls | none |
| z03 | Northeast Territories | 3.03 Republic of Dave, 3.06 Greener Pastures Disposal Site | none |
| z04 | Irradiated Western Plains | 4.01-4.11 (P2): Shalebridge, Five Axles Rest Stop, MDPL Mass Relay Station, Broadcast Tower KT8, Rockbreaker's Last Gas, Vault 87 (4.06), Everglow National Campground, Little Lamplight (4.08), Jalbert Brothers Waste Disposal, VAPL-58 Power Station, Fort Bannister | progression |
| z05 | Central Plains and Potomac | 5.07 Arefu, 5.12 Vault 106 | none |
| z06 | Eastern Hills and D.C. Outskirts | 6.06 Vault 108, 6.07 Bethesda Ruins, 6.11 National Guard Depot | none |
| z07 | Southwest Territories | 7.01 Yao Guai Tunnels, 7.04 Evergreen Mills, 7.11 Dunwich Building, 7.C Rockopolis (cache marker) | progression |
| z08 | Southern Plains and D.C. Outskirts | 8.01 Vault 101, 8.03 Megaton | none |
| z09 | Exterior D.C. Metropolitan Ruins | 9.15 Rivet City | none |
| z10 | Interior D.C. Metropolitan Ruins | 10.01 Tenleytown/Friendship Station (Chevy Chase North), 10.02 Metro Junction (Chevy Chase East), 10.03 Galaxy News Radio (GNR plaza) (P2) | progression |
| z11 | Dupont Circle | Metro and Dupont Circle station region | none |
| z12 | Vernon Square | Vault-Tec HQ, Statesman Hotel, Abernathy Metro | none |
| z13 | Takoma Park | Takoma Industrial and motor service | none |
| z14 | Georgetown | C&O Canal, Radiation King, La Maison Beauregard | none |
| z15 | Pennsylvania Avenue | White House region | none |
| z16 | Arlington National Cemetery | 16.03 Arlington House | none |
| z17 | The Mall | Museum of History (with Underworld), Museum of Technology, Lincoln Memorial, Washington Monument, National Archives, Capitol Building | none |
| z18 | Seward Square | Ranger Compound, Capitol Building | none |
| z19 | Falls Church | L.O.B. Enterprises | none |
| z20 | Mason District | Hubris Comics | none |
| z21 | L'Enfant Plaza | L'Enfant Cafe, Capitol Post, Madame Jealle's | none |
| zU | Linking Underground (Metro) | the Metro network | none |

_source: P1-research 2026-12-09, refs 104,106,123,125 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

The numbering grid is from StrategyWiki [104], district names from the Fallout wiki [106], sub-ids from Prima [123]; the placement of settlements beyond those listed is not evidenced (GameRevolution's zone-by-zone list was only partly read [122]). Zone rows z07 carry creature-lair names, so the table tag is `progression`; the `tier` column marks each row.

Settlements and interiors named on the Fallout wiki location list: Andale; Arefu; Big Town; Canterbury Commons; the Citadel (A ring, B ring, bailey, laboratory, armory); Evergreen Mills; Girdershade; Grayditch; Little Lamplight; Megaton (Moriarty's Saloon, Craterside Supply, Brass Lantern, water processing plant, Church of Atom); Oasis; Paradise Falls (Eulogy's pad, slaver barracks); Raven Rock; Reilly's Rangers compound; Republic of Dave; Rivet City (bow, market, science lab, Weatherly Hotel, The Muddy Rudder, Saint Monica's Church); Temple of the Union; Tenpenny Tower; Underworld (inside the Museum of History); Vault 101; Vault 112 / Tranquility Lane; Warrington station; Wilhelm's Wharf.
_source: P1-research 2026-12-09, refs 106 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

**Do-not-merge notes** (names that are easy to confuse; keep strictly separate):

> Six numbered Vaults are marked on the base-game map: Vault 101 (start; zone 8.01), Vault 112 (hidden entrance in Smith Casey's garage; not marked by the Vault locations computer), Vault 87 (back door through the Little Lamplight caverns or front via Murder Pass), Vault 106 (zone 5.12, near Vault 101), Vault 108 (zone 6.06) and Vault 92 (near Old Olney; the Agatha's Song destination). Never merge facts between Vaults.
> _source: P1-research 2026-12-09, refs 106,110,111,118,123,125,126 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

> Downtown places are separate: the Mall district (Museum of History, Museum of Technology, Lincoln Memorial, Washington Monument, National Archives), the Anacostia district (Jefferson Memorial, which is not the Lincoln Memorial or Washington Monument; its map marker is removed after The Waters of Life until Take it Back!), and Arlington (Arlington Library and Arlington House, which is not the Lincoln Memorial). The GNR building plaza (Chevy Chase district) is not inside the Museum of Technology: Three Dog broadcasts from the GNR building, and the antenna pieces are in the Museum of Technology and the Washington Monument. Many Metro stations have near-identical names (Farragut West, Friendship Heights, Chevy Chase North, Dupont Circle, Metro Central, Museum station, Jury Street, Meresti, Marigold, Warrington, Northwest Seneca, Penn. Ave / Seward Sq., Vernon East / Takoma Park, Arlington / Falls Church): separate by exact name.
> _source: P1-research 2026-12-09, refs 106,109,125 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 2 languages] [translated from: German]

> Brotherhood of Steel (Lyons') holds the Citadel (Pentagon), Arlington Library, the GNR plaza squad, the Washington Monument and (after Take it Back!) the Jefferson Memorial. The Brotherhood Outcasts (Outcast outpost, Fort Independence) are a separate faction. Raven Rock, Fort Constantine, Fort Bannister (Talon Company base), the National Guard Depot and the SatCom arrays are military or Enclave ruins, not Brotherhood sites.
> _source: P1-research 2026-12-09, refs 105,106 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: lore · spoiler: progression_ [Single source -- verify · class:community-wiki]

Kept apart from this grid, and covered at P3 in the "Add-on areas (added at P3)" section below: the five DLC areas (an Alaska-set simulation, a Pittsburgh area, a Maryland coastal area, an alien ship), the Adams Air Force Base and the Presidential metro that Broken Steel adds.

**Edges** (main-quest spine and its branches; every settlement-to-settlement link is also a fast-travel edge once both are discovered, see Support Topology):

| From | To | Type | Direction | Condition | Point of no return | Notes | tier |
|---|---|---|---|---|---|---|---|
| Vault 101 | Capital Wasteland (Megaton region) | story-gate | one-way (re-enterable only inside Trouble on the Homefront) | Finish Escape! | permanent (re-entry only via Trouble on the Homefront) | Escape! ends the prologue; the Medicine bobblehead window closes after Trouble on the Homefront | progression |
| Capital Wasteland | Megaton | optional | bidirectional | open by day only; gates are closed at night | none | quest hub (The Power of the Atom, Wasteland Survival Guide, Blood Ties) | none |
| Megaton | GNR plaza | hub-spoke | bidirectional | Metro or surface route via Farragut West | none | the surface route runs east past the Super-Duper Mart | none |
| GNR plaza | Museum of Technology | story-gate | bidirectional | Galaxy News Radio quest | chapter-bound | Dupont Circle, Metro Central, Museum station | progression |
| Museum of Technology | Washington Monument | story-gate | bidirectional | Galaxy News Radio quest | chapter-bound | repair the transmitter at the top | progression |
| GNR plaza | Rivet City | conditional | bidirectional | speech check with Three Dog, or head to Rivet City directly | missable-trigger | Galaxy News Radio can be skipped and done later as a side quest | progression |
| Rivet City | Jefferson Memorial | story-gate | bidirectional until The Waters of Life | Dr. Li at the science lab | chapter-bound | the Memorial's map marker is removed after The Waters of Life until Take it Back! | progression |
| Smith Casey's garage | Vault 112 | story-gate | bidirectional until the simulation exit | flip the switch in the second room; suit from the Robobrain | chapter-bound | Vault 112 can be entered right after Escape! (skips quests up to Tranquility Lane) | progression |
| Vault 112 | Tranquility Lane simulation | story-gate | one-way | sit in the pod | permanent (cannot re-enter after exit) | the Pip-Boy is replaced by a watch inside | story |
| Jefferson Memorial | Taft Tunnel to the Citadel | story-gate | one-way | scripted Enclave attack; Dr. Li leads | point-of-divergence (the Garza escort choice) | killing Garza with a gun blocks the quest | story |
| Citadel | Little Lamplight | optional | bidirectional | Picking Up the Trail | none | the gate needs Speech, Child at Heart, or Rescue from Paradise | progression |
| Little Lamplight | Vault 87 | conditional | bidirectional | Murder Pass gate opened by MacCready, or Joseph restores the terminal at the back door | missable-trigger | if the quest advances before these dialogues, the vault access is lost | progression |
| Vault 87 | Raven Rock | story-gate | one-way | G.E.C.K. retrieved; Colonel Autumn's ambush | permanent | after capture there is no return to Raven Rock | story |
| Raven Rock | Citadel | story-gate | one-way | escape the base or have Eden self-destruct | permanent | the Energy Weapons bobblehead is lost if the player leaves level 2 | story |
| Citadel | Jefferson Memorial (Take it Back!) | story-gate | one-way | say yes to Sarah Lyons | permanent (the final quest; no free play after the ending without Broken Steel) | last chance to recruit Star Paladin Cross and finish side quests | story |
| Citadel | Paradise Falls | optional | bidirectional | open world | none | slaver town; entry needs a speech or karma check for Eulogy's pad | progression |
| Museum of History | Underworld | hub-spoke | bidirectional | open world | none | Fawkes's rehire point if he is fired | progression |

_source: P1-research 2026-12-09, refs 100,103,106,108,109,110,111,112,113,117,118,125 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

The Metro chain and the Smith Casey rows are also stated by GameStar (German) [125]; the Wiki's ordinal wording for the main quests ("seventh" ... "twelfth") counts the tutorial entries differently from the quest table, so the table order is used (see Chapter list).

**Edge types:**
- `story-gate` -- passing this edge advances the story; usually one-way at time of passing
- `one-way` -- direction is permanently fixed
- `optional` -- player's choice; access is permanent
- `hub-spoke` -- connection between hub node and a dungeon/zone; usually bidirectional
- `fast-travel` -- fast-travel network edge
- `conditional` -- access depends on a flag (item, story progress, NG+)

**Point-of-no-return subtypes:**
- `permanent` -- passing locks out the source zone forever
- `chapter-bound` -- access ends at chapter transition, may resume later
- `missable-trigger` -- passing locks out a missable item or quest in another zone
- `point-of-divergence` -- choice gate; alternative branch becomes unreachable

## Chapter List

The main quest is a prologue (four tutorial quests) plus a spine of main quests; the base game has 81 quests (4 tutorial, 11 main, 17 side, 32 unmarked, 17 repeatable). Every Pip-Boy-listed quest awards an achievement; unmarked and repeatable quests do not. The wiki's own ordinal wording ("seventh" for Tranquility Lane through "twelfth" for Take it Back!) counts the tutorials differently from its table: use the table order.
_source: P1-research 2026-12-09, refs 100 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| # | Canonical name | Location(s) | Given by | Outcome | Skippable? | tier |
|---|---|---|---|---|---|---|
| T1 | Baby Steps | Vault 101 | Dad | set SPECIAL | no | none |
| T2 | Growing Up Fast | Vault 101 | the Overseer | Pip-Boy 3000, Grognak the Barbarian, BB gun | no | none |
| T3 | Future Imperfect | Vault 101 | Dad | tag three skills (G.O.A.T.) | no | none |
| T4 | Escape! | Vault 101 | Amata | access to the Wasteland | no | progression |
| 1 | Following in His Footsteps | Megaton | after Escape! | clue to Dad | no | progression |
| 2 | Galaxy News Radio (GNR) | GNR plaza; Museum of Technology; Washington Monument | Three Dog | clue to Dad or weapons-stash key | yes: speech check with Three Dog, or go straight to Rivet City | progression |
| 3 | Scientific Pursuits | Rivet City | Three Dog; Dr. Li | clue to Dad | no (Vault 112 can be entered after Escape! and skips quests up to Tranquility Lane) | progression |
| 4 | Tranquility Lane | Vault 112 | Robobrain | reunion with Dad | skippable via Vault 112 entry | progression |
| 5 | The Waters of Life | Jefferson Memorial | Dad | access to the Citadel; Power Armor Training | no | story |
| 6 | Picking Up the Trail | Citadel; Little Lamplight | Elder Lyons | location of all Vaults | no | progression |
| 7 | Rescue from Paradise | Little Lamplight; Paradise Falls | Mayor MacCready | access to Little Lamplight | yes: speech check or Child at Heart perk | progression |
| 8 | Finding the Garden of Eden | Vault 87; Raven Rock | Scribe Rothchild | G.E.C.K. retrieved; ends in capture | no | story |
| 9 | The American Dream | Raven Rock; Citadel | President Eden | power armor or recon armor | no | story |
| 10 | Take it Back! (final base-game quest) | Citadel; Jefferson Memorial | Elder Lyons | ends the game unless Broken Steel is installed | no | story |
| 10b | Project Impurity (optional branch within #10) | Jefferson Memorial | President Eden | ends the game; -1000 karma | optional | story |

_source: P1-research 2026-12-09, refs 100,108,109,110,112,125 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

Order of the spine, checked across three languages: the GameStar guide (German) and the GRYOnline guide (Polish) list the same sequence as the wiki table.
_source: P1-research 2026-12-09, refs 100,125,126 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 3 sources, 3 languages] [translated from: German, Polish]

Rescue from Paradise is listed between Picking Up the Trail and Finding the Garden of Eden in the wiki table, but the German and Polish guides treat it as the Little Lamplight entry condition, so its true position is conditional: it is required only if the player cannot or does not talk past MacCready.
_source: P1-research 2026-12-09, refs 100,125 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]

Editor IDs MQ04 to MQ11 may reflect internal ordering (MQ04 Tranquility Lane, MQ05 The Waters of Life, MQ06 Picking Up the Trail, MQ08 Finding the Garden of Eden, MQ09 The American Dream, MQ11 Take it Back!); MQ07 is inferred to be Rescue from Paradise and MQ10 is unknown.
_source: P1-research 2026-12-09, refs 108,109,110,111,112,113 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Hypothesis -- unverified]

Chapter alias set in the other languages seen: German (Baby Steps, Growing Up Fast, Future Imperfect, Escape!, Following in His Footsteps, Galaxy News, Scientific Pursuits, Tranquility Lane, Waters of Life, Picking up the Trail, Finding the Garden of Eden, American Dream, Take it Back) and Polish (Kroki dziecka, Szybkie dorastanie, Niedoskonala przyszlosc, Ucieczka!, Idac jego sladami, Radio Galaxy News, Cele naukowe, Tranquility Lane, Woda zycia, Podjecie sladu, Poszukiwania rajskiego ogrodu, Amerykanski sen, Zabierac to!, Zakonczenia).
_source: P1-research 2026-12-09, refs 125,126 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 2 languages] [translated from: German, Polish]

## Chapter ↔ Zone Mapping

| Chapter | Zones | Notes | tier |
|---|---|---|---|
| Baby Steps to Escape! | Vault 101 interior (z08, 8.01) | the only chapter set in the Vault | none |
| Following in His Footsteps | Megaton (z08, 8.03); optionally Springvale school and Moriarty's Saloon | | none |
| Galaxy News Radio | z08, Metro (zU: Farragut West, Friendship Heights, Chevy Chase), GNR plaza, Dupont Circle (z11), Metro Central, Museum station, Museum of Technology (z17), Washington Monument (z17) | the Metro chain is confirmed by GameStar | progression |
| Scientific Pursuits | Rivet City (z09, 9.15), Jefferson Memorial (Anacostia district), Vault 112 via Smith Casey's garage (z08 region) | | progression |
| Tranquility Lane | Vault 112 interior and the simulation | | progression |
| The Waters of Life | Rivet City science lab, Jefferson Memorial (Project Purity), Taft Tunnel, the Citadel | | story |
| Picking Up the Trail | the Citadel, Little Lamplight caverns (and the Murder Pass option) | | progression |
| Rescue from Paradise | Little Lamplight, Paradise Falls (z02, 2.08) | | progression |
| Finding the Garden of Eden | Little Lamplight or Murder Pass, Vault 87, ambush, Raven Rock (z01, 1.01) | | story |
| The American Dream | Raven Rock levels 1-2, exterior, the Citadel | | story |
| Take it Back! | Citadel bailey, bridge, Jefferson Memorial gift shop, rotunda, control room | | story |

_source: P1-research 2026-12-09, refs 108,109,110,111,112,113,125 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

## Optional Content

| Name | Unlock condition | Access window | Parent zone | Recommended chapter | Failure mode | tier |
|---|---|---|---|---|---|---|
| Strength bobblehead | lock (average) or key, or kill Simms | before Megaton is destroyed | Megaton (Lucas Simms' house) | early | missable | progression |
| Energy Weapons bobblehead | during The American Dream | only while in Raven Rock level 2 | Raven Rock level 2 (Colonel Autumn's room) | The American Dream | missable-trigger | late-game |
| Medicine bobblehead | three windows: before the G.O.A.T. exam, during Escape!, during Trouble on the Homefront | closes after Trouble on the Homefront | Vault 101 (Dad's desk) | prologue | missable | progression |
| Star Paladin Cross as companion | good karma, after The Waters of Life | last chance before Take it Back! | Citadel | after The Waters of Life | missable | story |
| Nuka-Cola Quantum, Nikola Tesla and You in Taft Tunnel | during The Waters of Life escort | limited traverse | Taft Tunnel | The Waters of Life | missable-trigger | story |
| Fawkes (companion) | Science 50-75 to hack terminals or the fire alarm in Vault 87 | before leaving Vault 87 | Vault 87 | Finding the Garden of Eden | optional (without the alarm there is no Fawkes cutscene) | story |
| Wasteland Survival Guide side quest | talk to Moira Brown | always available (the base game has no New Game Plus per this guide's reading; unverified) | Megaton | any | always-available | progression |

_source: P1-research 2026-12-09, refs 100,109,111,113,118 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]

No New Game Plus: no page read states it; the base game simply ends after Take it Back! unless Broken Steel is installed.
_source: P1-research 2026-12-09, refs 108 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

## Location disambiguation (added at P2)

Names that share words or are easily confused, kept apart. Ids are Prima's `zone.sub` ids; where a source prints a different id the Prima id is kept (see the last paragraph).

**Numbered Vaults (six marked on the map, plus one not marked).** Vault 101 (8.01, the player's home; leave it and the prologue ends); Vault 112 (Tranquility Lane simulation, entered from Smith Casey's garage; not marked by the Vault locations computer; earlier phase) (earlier phase); Vault 87 (4.06, the super-mutant vault; Finding the Garden of Eden; StrategyWiki says its front door cannot be opened and it "can only be accessed from Lamplight Caverns"); Vault 106 (5.12, hallucinogen vault); Vault 108 (6.06, cloning vault); Vault 92 (3.01, music vault, Agatha's Song). The wiki armor table also lists cut jumpsuits for Vault 87 and Vault 92 that are not in play. The "Vault-Tec Headquarters" (Vernon Square, zone 12) is a corporate building, not a Vault.-; Vault 112's status is an earlier-phase fact (earlier phase).
_source: P2-research 2026-12-09, refs p2:94,105,127,129,130,131,132,134,138,147 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

**Monuments and museums.** Jefferson Memorial (9.14, in the exterior ruins zone; the final base-game location, point of no return when entered in Take it Back!)(earlier phase) versus Lincoln Memorial (zone 17, entered through the "Lincoln Memorial Maintenance Room"; held by slavers; the Head of State quest) versus Washington Monument (zone 17). Museum of History (17.07 in the FAQ, which gives Underworld the same id; two entrances listed on the StrategyWiki zone 17 page as 1707A and 1707B; Lincoln artifacts, 5.7) versus Museum of Technology (zone 17, Copernicus Planetarium; Jiggs' Loot; the earlier-phase edge from the GNR plaza). The National Archives (zone 17, front and rear entrances; Button Gwinnett; the FAQ prints 17.11 for its sub-basement in the mini-nuke list and 7.11 in the unique-items list, see 5.4) and the Arlington Public Library (9.18; Scribe Yearling; the Ink container; not the National Archives). Capitol Building has two entrances in two zones (west entrance in The Mall, FAQ 17.14; east entrance in Seward Square). The "White House" is a crater and a utility tunnel (FAQ 15.02 "White House Utility Tunnel"), not a building to enter by the front.
_source: P2-research 2026-12-09, refs p2:78,85,94,123,135,141,143,144 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Confirmed: 4 sources, 1 language]

**Metro stations and underground names.** Many station names repeat across zones; the underground is zone U ("Linking Underground"), with the stations' surface mouths listed in the surface zones. Examples kept apart (ids only where the FAQ or a page order gives one; "page order" = the StrategyWiki list position, which matches the FAQ in zones 9, 10, 12, 16 and 19 and is shifted by one in places in zones 13, 14, 15, 17 and 18): Farragut West Metro Station (9.02), Tenleytown/Friendship Station (page order 10.01, "Chevy Chase North"), Metro Junction (page order 10.02 Chevy Chase East; other junction listings in the Dupont Circle and Vernon Square zones), Museum Station (two listings in zone 17), Metro Central (zone 15 exterior), Freedom Street Station (zone 15 and a second listing in zone 12), Dupont Circle Station and Foggy Bottom Station (Dupont West) in zone 11, Foggy Bottom Station (exterior) in zone 14, Anacostia Crossing Station (9.16, and "Seward Sq Southeast" in zone 18), Falls Church/Mason District Metro (zones 19 and 20), Arlington/Falls Church Metro (zone 16 South and zone 19 North), Marigold Station (9.10, and "Falls Church Metro" 19.01), Franklin Station (zone 20), Jury Street Metro Station (5.13, a surface settlement in the wasteland, not a D.C. metro)-. Warrington Station (7.13, reached from the Tenpenny Tower generator room) versus Warrington Trainyard (7.12); Meresti Trainyard (5.05, with a metro station inside) versus Northwest Seneca Station (5.02, a ruined train station with an underground passage to the Meresti Trainyard); Friendship Heights Metro Station (6.10) versus the National Guard Depot (6.11, "a little bit to the east"). "Flooded Metro" appears twice (9.05 and 9.17) and "Irradiated Metro" twice (9.12 and L'Enfant South 21.04). Sewers: Sewer Waystation (9.03), Tepid Sewers (9.07), County Sewer Mainline (a separate area) and Dry Sewer (11.07) are different places.
_source: P2-research 2026-12-09, refs p2:78,94,131,132,133,135,136,137,147,149 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 4 sources, 1 language]

**Brotherhood of Steel sites versus nearby military ruins.** The Citadel (9.11) is the Brotherhood's headquarters (the Pentagon ruin); the Pennsylvania Avenue "Hotel" (zone 15) is used by the Brotherhood as another stop point; Fort Independence (8.04) belongs to the Brotherhood Outcasts (access key held by Protector Casdin and two defenders); the Brotherhood Outcast Shack (1.B) is a secondary location in zone 1 and holds the Shishkebab schematic. Not Brotherhood: Fort Constantine (1.04, a U.S. military base guarded by robots; Outcasts fight there); the National Guard Depot (6.11, military ruin, Keller armory); Fort Bannister (4.11, held by Talon Company); Wheaton Armory (6.04, raiders); Reilly's Rangers Compound (18.05, a mercenary group); Evergreen Mills (7.04, raiders). Several Enclave sites are in the wasteland as well: Raven Rock (1.01) is the Enclave base, SatCom Array NW-07c (1.05) is Enclave-held.
_source: P2-research 2026-12-09, refs p2:77,94,127,130,132,133,134,135,141,144,156 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: brotherhood-of-steel, brotherhood-outcasts, talon-company · entity-status: unspecified, unspecified, unspecified_ [Confirmed: 3 sources, 1 language]
> see factions/brotherhood-of-steel.md for full summary
> see factions/brotherhood-outcasts.md for full summary
> see factions/talon-company.md for full summary

**Base-game versus same-theme DLC areas (out of scope, named only).** The Anchorage Memorial (9.06, a base-game memorial building) is unrelated to the DLC Operation: Anchorage. The Citadel's later destruction (a Broken Steel choice) and the Pitt, Point Lookout and Mothership Zeta areas are DLC, researched at P3 (`nav/dlc_*.md`). The Point Lookout and Broken Steel mentions in StrategyWiki's Dunwich Building text are DLC; the P3 wiki page says "Dunwich" in its design notes is a revisit of that building's theme and not a Point Lookout place.
_source: P2-research 2026-12-09, refs p2:133 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:operation-anchorage,dlc:the-pitt,dlc:point-lookout,dlc:mothership-zeta,dlc:broken-steel_ [Single source -- verify · class:community-wiki]

**Places that share words.** Springvale (8.02, a ruined village with a water tower and a ranch) versus Springvale School (5.14, "Springvale Elementary", a raider-held school with an ant tunnel to Vault 101's outside). Greener Pastures Disposal Site (3.06), Jalbert Brothers Waste Disposal (4.09), Hazmat Disposal Site L5 (zone 17; StrategyWiki's zone 21 page prints "Hazmat Disposal Site 15" for L'Enfant Plaza, a probable typo) are three different waste sites. Mason Dixon Salvage (1.09) versus the Mason District (zone 20). The power stations: MDPL-05 (1.02), MDPL-21 (2.03), MDPL-13 (2.09), MDPL-16 (3.05), MDPL Mass Relay Station (4.03), VAPL-58 (4.10), VAPL-66 (7.06), VAPL-84 (7.08). Radio towers: KB5 (1.06), WKML (1.11), LP8 (2.06), KX-B8-11 (3.08), KT8 (4.04), Yankee Bravo (6.G), Papa November (7.A), Sierra Victor (7.L), Oscar Tango (8.B). Hotels: Weatherly Hotel (Rivet City), The Statesman Hotel (12.08), the Pennsylvania Avenue "Hotel" (zone 15), La Maison Beauregard (14.08 in the FAQ, Georgetown). Two "Dave" places: the Republic of Dave (3.03) and Dukov's Place (9.08) are separate.
_source: P2-research 2026-12-09, refs p2:94,127,129,130,131,134,138,140,141,143,146,147 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Edges added at P2

> **Cross-system dependency** -- see `dependencies.md` DEP-008.
> **Cross-system dependency** -- see `dependencies.md` DEP-009.
> **Cross-system dependency** -- see `dependencies.md` DEP-017.
> **Cross-system dependency** -- see `dependencies.md` DEP-020.
> **Cross-system dependency** -- see `dependencies.md` PON-002.
> **Cross-system dependency** -- see `dependencies.md` PON-004.
> **Cross-system dependency** -- see `dependencies.md` PON-005.
> **Cross-system dependency** -- see `dependencies.md` PON-013.
> **Cross-system dependency** -- see `dependencies.md` PON-014.
> **Cross-system dependency** -- see `dependencies.md` SEQ-006.
> **Cross-system dependency** -- see `dependencies.md` SEQ-009.
> **Cross-system dependency** -- see `dependencies.md` SEQ-010.

Place-to-place edges the P2 zone files carry that the first edge table (P1, main-quest spine) does not. Main-quest edges are in that first table; every edge in a `nav/<zone>.md` file appears in one of the two tables.

| From | To | Type | Direction | Condition | Point of no return | Notes | tier |
|---|---|---|---|---|---|---|---|
| Fort Constantine CO Quarters cellar | Launch Control Bunker | story-gate | bidirectional | Ted Strayer's special key | none | quest You Gotta Shoot 'Em in the Head; `nav/z01_northwest_territories.md` | progression |
| Launch Control Bunker | Bomb Storage | story-gate | bidirectional | Dukov's special key | none | Tara's body carries the warhead storage key | progression |
| Bomb Storage | T-51b power armor chamber | story-gate | bidirectional | Dave's special key; stasis field switched off at the R&D terminal | missable-trigger | giving Mister Crowley the three keys sends him to take the armor | progression |
| Republic of Dave | Fort Constantine | conditional | bidirectional | Dave's special key (key chain, not a path) | none | the key opens Dave's safe and the last Fort Constantine door | progression |
| Paradise Falls | Little Lamplight | conditional | bidirectional | Rescue from Paradise, skipped by a speech check or the Child at Heart perk | none | same gate as the Citadel to Little Lamplight edge | progression |
| Temple of the Union | Lincoln Memorial | story-gate | one-way | Head of State | point-of-divergence | slavers versus freed slaves; residents move to the Memorial; no fast travel out of the Temple | progression |
| Big Town | Germantown Police Headquarters | optional | bidirectional | Big Trouble in Big Town | none |  | progression |
| Arefu | Meresti Trainyard | optional | bidirectional | Blood Ties | point-of-divergence | selling blood packs to Vance | progression |
| Canterbury Commons | AntAgonizer's Lair | optional | bidirectional | The Superhuman Gambit | point-of-divergence | the two costume outcomes are exclusive | progression |
| Friendship Heights Metro Station (6.10) | Tenleytown/Friendship Station (z10) | fast-travel | bidirectional | discover one marker in the region | none | mouth of the interior ruins from zone 6 | none |
| Murder Pass | Vault 87 | story-gate | bidirectional | Finding the Garden of Eden route (the other way in is Little Lamplight) | missable-trigger | same Vault 87 access as the P1 Little Lamplight row | progression |
| GNR plaza | Washington Monument | optional | bidirectional | open world | none | the P1 table has the story route through the Museum of Technology | none |
| Tenpenny Tower | Warrington Station | optional | bidirectional | key to the Tenpenny generator room | none | from the tower exterior | progression |
| Farragut West Metro Station (9.02) | Tenleytown/Friendship Station, then Chevy Chase North | hub-spoke | bidirectional | none | none | the other exterior mouths are Anacostia Crossing, Irradiated Metro and Tepid Sewers | none |
| Anacostia Crossing (9.16) | Anacostia Crossing Station, then Seward Square Southeast or Museum Station | hub-spoke | bidirectional | none | none |  | none |
| Irradiated Metro (9.12) | L'Enfant South | hub-spoke | bidirectional | none | none |  | none |
| Tepid Sewers (9.07) | Georgetown West | hub-spoke | bidirectional | none | none |  | none |
| Vernon Square East | Takoma Park (Vernon East/Takoma Park Metro) | hub-spoke | bidirectional | none | none | the only way into Takoma Park | none |
| Chevy Chase East (Metro Junction) | Vernon Square North or Dupont Northeast | hub-spoke | bidirectional | none | none |  | none |
| Georgetown South | Mall Northwest (Georgetown/The Mall Metro) | hub-spoke | bidirectional | none | none |  | none |
| Seward Square North Metro | Penn Ave East | hub-spoke | bidirectional | none | none |  | none |
| L'Enfant Plaza | Mall Southwest (through Hazmat Disposal Site L5) | hub-spoke | bidirectional | none | none |  | none |
| Marigold Metro | Falls Church Metro, then Arlington/Falls Church Metro | hub-spoke | bidirectional | none | none | route to Arlington House | none |

_source: P2-research 2026-12-09, refs p2:53,55,75,78,85,128,129,131,132,133,149,156 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

## Add-on areas (added at P3)

The five add-ons are not rows of the zone grid above; each has its own entry point into the base map, its own place names and (except Broken Steel) its own map. Per-add-on entry, zone names and the link to the base map are in `nav/dlc_<name>.md`; quests in `sections/dlc_<name>.md`. Counted by publication the Fandom family is one source, so these rows are single-source at most.

| Id | Add-on | Link to the base map | Evidenced contents | tier |
|---|---|---|---|---|
| d1 | Operation: Anchorage | Bailey's Crossroads Metro, just northeast of the Red Racer factory; no fast travel inside the simulation | Bailey's Crossroads, the Outcast outpost and VSS armory; the simulation (cliffs, army HQ, Camp Delta, mining town, listening post, trenches, pulse field, refinery) | late-game |
| d2 | The Pitt | a radio tower, train tunnel and slaver camp in the far north wasteland, then a hand cart to the Pitt's own map | train yard, bridge, Downtown, The Mill and The Hole, steelyard, supply plant, Uptown and Haven, the underground | progression |
| d3 | Broken Steel | the Citadel, Old Olney and White House Plaza | Rockland car tunnel, satellite relay station, Olney Powerworks, Presidential metro, Adams Air Force Base, Mobile base crawler | late-game |
| d4 | Point Lookout | the riverboat Duchess Gambit at Riverboat Landing, east of Arlington Library | the pier, Calvert Mansion, Ark & Dove Cathedral, Sacred bog, Homestead Motel, Turtledove Detention Camp, the lighthouse and lab (31 marked locations) | progression |
| d5 | Mothership Zeta | an alien crash site in the far north wasteland (and a homing beacon near the Theta crash site afterwards) | holding cells, steamworks, engineering core, cryo, hangar, space walk, observation deck, weapons and experimentation labs, death ray, bridge | late-game |

_source: P3-research 2026-12-16, refs p3:1,2,8,201,204,405,406,409,601,602,608,610,801,802 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:operation-anchorage,dlc:the-pitt,dlc:broken-steel,dlc:point-lookout,dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

## Edges added at P3

> **Cross-system dependency** -- see `dependencies.md` DEP-021.
> **Cross-system dependency** -- see `dependencies.md` DEP-022.
> **Cross-system dependency** -- see `dependencies.md` DEP-025.
> **Cross-system dependency** -- see `dependencies.md` PON-006.
> **Cross-system dependency** -- see `dependencies.md` PON-007.
> **Cross-system dependency** -- see `dependencies.md` PON-008.
> **Cross-system dependency** -- see `dependencies.md` PON-009.
> **Cross-system dependency** -- see `dependencies.md` PON-010.
> **Cross-system dependency** -- see `dependencies.md` PON-011.
> **Cross-system dependency** -- see `dependencies.md` PON-012.

Place-to-place edges inside each add-on and to the base map. Every edge named in a `nav/dlc_<name>.md` file is in these tables. A `missable` column holds the row's missable overlay (`yes`); a point of no return is also in `sections/missables.md` (M54 to M75). Rows with an entity or a solution step are written as separate lines below their add-on's table so that their own tags apply.

### Operation: Anchorage

| From | To | Type | Direction | Condition | Point of no return | Notes | missable | tier |
|---|---|---|---|---|---|---|---|---|
| Capital Wasteland (Red Racer factory) | Bailey's Crossroads Metro | optional | one-way entry, walk back out | radio signal received | none | metro is plain tunnel with feral ghouls | | progression |
| Bailey's Crossroads Metro | Bailey's Crossroads | story-gate | two-way | none | none | super mutants fight Outcasts in the big ruined building; Morrill's party often dies at higher levels | | progression |
| Bailey's Crossroads | Outcast outpost | story-gate | two-way (elevator) | outposts guarded by mark IV turrets; hostile if you attack the Outcasts | none until simulation | companions will not descend and wait outside | | progression |
| Outcast outpost | Anchorage simulation (cliffs) | story-gate | one-way in | talk to McGraw, take neural interface suit from Specialist Olin, put it on, open pod | inventory removed on entry | cannot be re-entered after completion | yes | progression |
| Anchorage cliffs / cave outpost / artillery overlook | U.S. Army field HQ | one-way | forced teleport | destroy all three artillery guns | the Guns of Anchorage area cannot be re-entered; its four suitcases are lost for Covert Ops unless the camera exploit is used | | yes | progression |
| U.S. Army field HQ | Chimera armor depot (via Camp Delta) | optional | return by forced teleport | any order; sub-goals can be done in either order | teleported back to HQ when fuel tanks blown | | | progression |
| U.S. Army field HQ | Listening post (via mining town) | optional | return by forced teleport | any order | teleported back when post cleared | | | progression |
| U.S. Army field HQ | Battlefield trenches -> pulse field | story-gate | one-way | both Paving the Way goals done; approaching the pulse field early gets you killed by artillery | | | | late-game |
| Pulse field | Chinese refinery (Jingwei) | story-gate | one-way | press the field's deactivation switch; power-armored soldiers then blow the gate | | | | late-game |
| Simulation end | Outcast outpost (pod room, armory) | story-gate | one-way | defeat or talk down Jingwei; report to Chase | the simulation is closed for the rest of the game | | yes | late-game |
| Outcast outpost | Capital Wasteland | hub-spoke | two-way | elevator back up | none | leaving via elevator also clears a stuck Geiger-counter bug | | late-game |

_source: P3-research 2026-12-16, refs p3:2,3,4,5,6,7,8,9 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:operation-anchorage_ [Single source -- verify · class:community-wiki]

### The Pitt

| From | To | Type | Direction | Condition | Point of no return | Notes | missable | tier |
|---|---|---|---|---|---|---|---|---|
| Capital Wasteland | Radio tower | optional | one-way walk | radio signal received | none | Pitt raiders attack Wernher on arrival | | none |
| Radio tower | Train tunnel (slaver camp) | story-gate | two-way | Wernher sends you west for a slave outfit | none | two outfits at the camp: a dead slave and Prosper | | progression |
| Train tunnel | Pitt train yard (hand cart) | story-gate | one-way for now | wear or carry slave outfit; companions are left behind and go back to their hire places | the way back to the wasteland is the hand cart at the Pitt train yard after the story ends | | yes | progression |
| Pitt train yard | The Pitt bridge | story-gate | two-way until the gate | firefight with raiders at the yard | | frag mines every few metres; sniper in the arch | | progression |
| Pitt bridge | Downtown (gate, Mex) | story-gate | one-way | talk to Mex | the gate closes behind you; inventory confiscated and replaced by tattered slave outfit; entering Downtown completes Into The Pitt | exploit: avoid the forced talk and keep gear | yes | progression |
| Downtown | The Mill | hub-spoke | two-way | corner where Adan welds | | | | progression |
| The Mill | Abandoned area | story-gate | two-way | Everett escorts you | | | | progression |
| Abandoned area | Pitt steelyard | story-gate | two-way | door | | the hole in the fence after leaving opens 3 more ingots | | progression |
| Steelyard | Supply plant | optional | two-way | small door; a locked door inside (Force Lock failure can softlock) | | 18 ingots, Man Opener | | progression |
| The Mill | The Hole (arena) | story-gate | two-way until three fights are done | sign up with Faydra after Ashur's speech | gear footlocker must be emptied before closing it | | yes | progression |
| The Mill / Downtown | Uptown and Haven | story-gate | two-way | after the three Hole fights | attacking Downtown raiders before talking to Ashur turns Uptown raiders hostile | | | late-game |
| The Pitt | Capital Wasteland | fast-travel | two-way | after Free Labor; hand cart at the train yard | none after ending; steel ingots, ammo press and teddy-bear quest stay open | | | late-game |

_source: P3-research 2026-12-16, refs p3:201,203,204,205,209,210,217 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Steelyard train yard to Pitt underground (optional; one-way effect): the manhole at the end of the tracks, only needed when siding with Wernher; the key to the underground is on the table in Wernher's hideout (side with Ashur, Wernher leaves) or on Ashur's body; the floodlight terminal is gone if you sided with Ashur.
_source: P3-research 2026-12-16, refs p3:210 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:the-pitt · entity: wernher · entity-status: convertible · entity-hidden: no_ [Single source -- verify · class:community-wiki]
> see npcs/wernher.md for full summary

### Broken Steel

| From | To | Type | Direction | Condition | Point of no return | Notes | missable | tier |
|---|---|---|---|---|---|---|---|---|
| Citadel clinic | Citadel (Rothchild, Lyons) | story-gate | two-way | wake after Take it Back! | none | | | story |
| Citadel | Rockland car tunnel | story-gate | two-way | Rothchild's briefing; Tristan meets you | none | locked-door bug: re-talk to Rothchild | | late-game |
| Rockland car tunnel | Satellite relay station | one-way | forward with Liberty Prime assault | Prime destroyed by orbital strike | Liberty Prime is permanently lost | | yes | story |
| Citadel | Old Olney (outdoor) | optional | two-way | Tristan; optional Vallincourt scrambler | none | Enclave camp southeast of Old Olney tests the scrambler | | late-game |
| Old Olney sewer | Old Olney underground | story-gate | two-way until quest done | ladder in the sewer; the manhole to the north street is exit only until the quest is complete | none | ghouls Wint and Kidd | | late-game |
| Old Olney underground | S. Wilson Building -> Olney Powerworks | story-gate | one-way | door to the second floor | none | sentry bots; Tesla coil chamber | | late-game |
| White House Plaza | Presidential metro | story-gate | two-way | tunnel connection added by the DLC | none | M.A.R.Go.T. and robots; Senate employee ID or Speech/Science makes her friendly | | late-game |
| Adams AFB runway | Air control tower | optional | two-way | terminal "Lower Access Ramp" | | Vertibird missile strike on the tower; cover on stairs | | late-game |
| Adams AFB runway | Mobile base crawler | story-gate | one-way | ramp lowered | everything left in the crawler is lost on the strike | | yes | late-game |
| Crawler satellite tower | Brotherhood Vertibird | story-gate | one-way | Fire Payload: Adams AFB Platform or Citadel | the target choice is final | | yes | story |
| Capital Wasteland | Adams AFB (again) | fast-travel | two-way | after Who Dares Wins | none | eight Tesla cannons in four crates | | late-game |

_source: P3-research 2026-12-16, refs p3:406,408,409 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Presidential metro to Adams Air Force Base (story-gate; one-way): the train needs the main fuse (the security-breach side task, or the fuse from the Sentinel body plus Repair).
_source: P3-research 2026-12-16, refs p3:406 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 3 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

### Point Lookout

| From | To | Type | Direction | Condition | Point of no return | Notes | missable | tier |
|---|---|---|---|---|---|---|---|---|
| Capital Wasteland (Riverboat Landing) | Duchess Gambit | story-gate | two-way | ticket from Tobar | none | cost rises; companions fired | | none |
| Duchess Gambit | Point Lookout pier | hub-spoke | two-way | rest on the cot | none | | | none |
| Pier | Pilgrim's Landing / House of Wares (Panada) | hub-spoke | two-way | none | none | most non-unique Point Lookout gear sold here | | none |
| Pier | Calvert Mansion | story-gate | two-way until the mansion is destroyed | The Local Flavor; mines advised for the last assault | the mansion explodes after Thought Control; only the panic room hatch remains | | yes | story |
| Pier | Homestead Motel (Room 1D) | optional | two-way | Velvet Curtain start | | | | progression |
| Motel / bank / recruitment station | Turtledove Detention Camp (morgue, septic tunnel) -> Trash heap | optional | one-way via septic tunnel | morgue "Remove the Self-Destruct Codes" | | | | progression |
| Pier (swim) | Sub recovery site (SSN-37-1A) | optional | two-way | swim south-east; blow the sub | | | | progression |
| Ark & Dove Cathedral | Sacred bog | story-gate | two-way | Walking with Spirits | hallucination and Mother Punga seeds; scar and no headwear until Nadine removes it | | | progression |

_source: P3-research 2026-12-16, refs p3:9,608,609,610 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

| From | To | Type | Direction | Condition | Point of no return | Notes | tier |
|---|---|---|---|---|---|---|---|
| Calvert Mansion greenhouse | Chinese intelligence bunker | optional | one-way hatch | solve the greenhouse pedestal puzzle (answer on its own line below, puzzle tier 3) | bunker floods with radiation, door seals until you act | | progression |

_source: P3-research 2026-12-16, refs p3:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: mainline · spoiler: dlc:point-lookout · missable: no_ [Single source -- verify · class:editorial-en]

The pedestal sequence 1,3,2,3,4,4,2 with spectacles; password "Seraphim Descending".
_source: P3-research 2026-12-16, refs p3:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:editorial-en]

Lighthouse to Calvert's underground lab, the St. Aubin Medical Facility (story-gate; one-way): the floor slides away. Point of no return: the final choice (kill Desmond or Calvert).
_source: P3-research 2026-12-16, refs p3:609 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:point-lookout · missable: yes · entity: professor-calvert · entity-status: hostile · entity-hidden: yes_ [Single source -- verify · class:community-wiki]
> see npcs/professor-calvert.md for full summary

### Mothership Zeta

| From | To | Type | Direction | Condition | Point of no return | Notes | missable | tier |
|---|---|---|---|---|---|---|---|---|
| Crash site (north wasteland) | Holding cells | story-gate | one-way | reach the wreck; probe cutscene | all gear removed | quest items stay (e.g. repellent stick) | yes | none |
| Engineering core | Cryo labs / Robotics factory / Hangar (generators) | optional-branch | one-way each | abductees Elliott (cryo), Somah (robot), Paulson (hangar) help | | Among the Stars quest page not read | | progression |
| Space walk | Observation deck | story-gate | one-way | airlock, repressurise, remove suit | | teleporter to the observation deck brings survivors | | late-game |
| Observation deck | Weapons lab -> Experimentation lab -> Biological research | story-gate | one-way | defeat aliens; destroy the force-field generator | | | | late-game |
| Biological research | Death ray hub | story-gate | one-way | teleporters | cannot go back until the quest ends | | | late-game |

_source: P3-research 2026-12-16, refs p3:801,802,803 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Holding cells to Steamworks and Engineering core (story-gate; one-way): fistfight with Somah; free Sally by overloading three cylinders. Point of no return: killing Somah in the brawl breaks the door.
_source: P3-research 2026-12-16, refs p3:802 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: mainline · spoiler: dlc:mothership-zeta · entity: somah · entity-status: friendly_ [Single source -- verify · class:community-wiki]
> see npcs/somah.md for full summary

Cryo storage to Space walk (story-gate; one-way): the spacesuit from the astronaut in a cryo tube.
_source: P3-research 2026-12-16, refs p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 2 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Death ray control to Living quarters and the Bridge teleporter (story-gate; one-way): destroy the four generators. Point of no return: entering the bridge commits you; most of the ship becomes inaccessible.
_source: P3-research 2026-12-16, refs p3:803 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 3 · category: mainline · spoiler: dlc:mothership-zeta · missable: yes_ [Single source -- verify · class:community-wiki]

Bridge to Capital Wasteland via the homing beacon (fast-travel; two-way after the quest): the quest ends; the bridge, engineering core, holding cells and steamworks remain usable; Somah and Paulson are removed.
_source: P3-research 2026-12-16, refs p3:803 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:mothership-zeta · entity: somah · entity-status: friendly_ [Single source -- verify · class:community-wiki]
> see npcs/somah.md for full summary

## Support Topology

Saving, resting, fast travel and hub access. Written at P2 from the Fallout wiki fast-travel and bed pages, UHS Hints, a Russian travel article and two forum threads; the save-blocking rules were not found. [location inventory incomplete]

### 2.1 How saving works

**Three kinds of save are in play: manual saves, quicksave (F5) and autosaves.** Players describe quicksave as "a simple F5 and you save in a few seconds without accessing any menus", with quickload to return. A second poster warns that quicksaves "can crash the game and possibly eventually lead to save-file corruption" and recommends the CASM mod, which saves at a set interval. (CASM is a mod; this guide covers vanilla; named only as the source's advice.)
_source: P2-research 2026-12-09, refs p2:154 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

**Autosave triggers (player reports, not an official list).** "The game autosaves when you enter a new area"; another poster sets autosaves "every time I rest / sleep / fast travel / or load into a new area" and says "I've never had any problems". on whether the triggers are fixed or optional: one poster says "there's nothing you can do except turn it off", the other describes four separate triggers that can be set. Search snippets (pages not read, see Sources found but not read) add a separate autosave when leaving Vault 101 for the first time, a toggle for fast-travel autosaves, and an autosave file that is separate from manual slots; none of those pages was read this run, so these are.
_source: P2-research 2026-12-09, refs p2:153 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

**Practical advice that recurs:** "letting the game overwrite saves is a bad idea"; keep a manual save as the return point; autosave "can screw you over by saving you right next to a deathclaw". each.
_source: P2-research 2026-12-09, refs p2:153,154 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:forum]

**Per-zone save points: none are fixed.** The game has no save rooms or save objects in the pages read; saving is anywhere. In-zone locations are therefore the rest spots in 2.2. Not applicable per zone.
_source: P2-research 2026-12-09, derived from earlier-phase corpus (no page address) · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

### 2.2 Beds and resting

Rule: "One is unable to rest if there are enemies nearby, the area is exposed to radiation, or if the bed is owned by someone else." Sleeping restores full health and heals all limbs, but not radiation; many un-owned beds exist in the open wasteland.
_source: P2-research 2026-12-09, refs p2:151 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Well Rested: sleeping an hour or more in an owned bed (the Megaton house, the Tenpenny Tower suite, or a rented room) gives +10 percent experience for 12 hours; queen-sized clean beds "will always give a Well Rested bonus", one in the Tenpenny suite. StrategyWiki: the Megaton house gives "a 10% exp bonus" and has a lab to make chems, an owned bed, storage and a robot butler.
_source: P2-research 2026-12-09, refs p2:134,151 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Rentable beds (120 caps each): Megaton, Moriarty's Saloon (Nova); Rivet City, Weatherly Hotel; Underworld, Carol's Place. Places named as resting spots by StrategyWiki: Five Axles Rest Stop (after clearing three raiders), MDPL Mass Relay Station (once the raider and Torcher are dead; three clean beds are in its raider base), Rockbreaker's Last Gas (after killing Jitters and Fluffy), Grisly Diner (after clearing raiders; mines around), Mason Dixon Salvage (after the super mutants and the captive), Mount Mabel Campground, The Silver Lining Drive-In. each; the per-zone beds not named in those pages are `[location inventory incomplete]`.
_source: P2-research 2026-12-09, refs p2:127,129,130,151 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Hub rest: Megaton house (z08), Tenpenny suite (z07; exists only on the bomb-detonated branch, 5.2), Rivet City and Underworld rented rooms (z09 and z17 Underworld).
_source: P2-research 2026-12-09, refs p2:134,151 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

### 2.3 Fast travel

**Unlock.** A location can be fast-traveled to only after it is "formally discovered": reaching or entering it marks it on the Pip-Boy world map with a pictogram; a location only "mentioned" (grey marker) cannot be fast-traveled to; the Explorer perk (level 20) reveals all markers but does not make them travel destinations. for the playground.ru statements ("Вы еще не нашли эту локацию").
_source: P2-research 2026-12-09, refs p2:148,150,152 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 2 languages] [translated from: Russian]

**Restrictions.** Not inside a location, not in the air (mid-fall), not while overencumbered, not near or fighting enemies; playground.ru adds: if enemies are near the hero (or their marks are on the compass) travel fails, and a loading-screen interior (a house, hut, metro) blocks travel until you step outside, with exceptions such as Megaton itself. Exception noted by StrategyWiki: from the Temple of the Union "you can't use Fast travel to leave the area".
_source: P2-research 2026-12-09, refs p2:129,148,150 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 2 languages] [translated from: Russian]

**Cost.** The Fallout wiki says any fast travel, "from Raven Rock to Rivet City, or from Vault 101 to Megaton", takes one game hour; playground.ru says the time that passes is proportional to the length of the trip.
_source: P2-research 2026-12-09, refs p2:148,150 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes] [translated from: Russian]

**When the world map first works.** It is first accessible when the Pip-Boy 3000 is received on the character's 10th birthday (a prologue event, spoiler: none).
_source: P2-research 2026-12-09, refs p2:152 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

**Interior destinations that exist as fast-travel targets inside the D.C. ruins.** UHS lists 9 regions and about 40 named targets (Chevy Chase North/East, GNR Building Plaza, Dupont West/Northeast/East/Station, Georgetown West/North/South/East, Mall Northwest/Lincoln Memorial/Mall Southwest/Museum of History/Washington Monument/Museum of Technology/National Archives/Mall Northeast/Capitol Building, L'Enfant Plaza/South, White House/Penn Ave NW/N/S/East/Metro Central, Seward Sq NW/North Metro/Ranger Compound/SE, Takoma Industrial/Takoma Park, Vernon Square North/East/Station, Vault-Tec HQ, Statesman Hotel, Our Lady of Hope Hospital). UHS numbers each target on its Zone 9 map (Chevy Chase North is "13 in Zone 6"; the rest run 21 to 63). To open the network "all you need to do is use the above information to discover one fast-travel location within each interior region".
_source: P2-research 2026-12-09, refs p2:149 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

**Network shape (map-system class).** Surface hubs by discovery: Vault 101, Megaton, Rivet City, the Citadel, the GNR plaza, with the metro exterior mouths as the entry points to the interior (z09/z06 per 1). Returns to hubs are by fast travel to any discovered hub marker; no teleport or vehicle was found in the pages read.
_source: P2-research 2026-12-09, derived from earlier-phase corpus (no page address) · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_

### 2.4 Hubs and access

**Rows with two or more publications** (1 row)

| Hub | Zone | How reached / rejoined | Rest | tier |
|---|---|---|---|---|
| Megaton | z08 (8.03) | fast travel after first visit; overland from Vault 101 | owned bed in the player house, rentable bed at Moriarty's Saloon (120 caps) | none |

_source: P2-research 2026-12-09, refs p2:134,151 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify)** (5 rows)

| Hub | Zone | How reached / rejoined | Rest | tier |
|---|---|---|---|---|
| Rivet City | z09 (9.15) | fast travel | Weatherly Hotel room (120 caps) | none |
| The Citadel | z09 (9.11) | fast travel after the main-quest visit; entered from the Jefferson Memorial or Raven Rock path | `[location inventory incomplete]` | late-game |
| GNR plaza | z10 (10.03) | metro from Farragut West or the surface route | `[location inventory incomplete]` | none |
| Underworld | z17 (Museum of History) | from the Museum of History (earlier phase edge) | Carol's Place (120 caps) | none |
| Little Lamplight | z04 (4.08) | story-gate (earlier phase) | `[location inventory incomplete]` | progression |

_source: P2-research 2026-12-09, refs p2:149,151 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

### 2.5 Per-zone support summary

**Rows with two or more publications** (1 row)

| Zone | Rest/bed places read | Fast-travel notes | Gaps | tier |
|---|---|---|---|---|
| z08 | Megaton house (owned), Moriarty's (rent) | normal | Vault 101 beds (prologue) | none |

_source: P2-research 2026-12-09, refs p2:134,151 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify)** (8 rows)

| Zone | Rest/bed places read | Fast-travel notes | Gaps | tier |
|---|---|---|---|---|
| z02 | none named | Oasis: single approach | beds | none |
| z03 | Grisly Diner (after clearing) | no fast travel out of the Temple of the Union | beds | none |
| z04 | Five Axles, MDPL Mass Relay, Rockbreaker's | Vault 87 only via Lamplight (earlier phase) | Little Lamplight beds | progression |
| z05 | none named | normal | beds | none |
| z06 | none named | normal | beds | none |
| z07 | Tenpenny suite (queen bed) | normal | beds elsewhere | none |
| z09 | Rivet City Weatherly Hotel (rent) | normal | Citadel beds | none |
| z10-z21, zU | none named | region-based discovery, UHS | `[location inventory incomplete]` | none |

_source: P2-research 2026-12-09, refs p2:129,130,149,151 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

**Rows with a single publication (verify) -- can be lost** (1 row)

| Zone | Rest/bed places read | Fast-travel notes | Gaps | tier |
|---|---|---|---|---|
| z01 | Mason Dixon Salvage, Mount Mabel Campground, Silver Lining Drive-In | normal; Raven Rock not re-enterable | other beds | late-game |

_source: P2-research 2026-12-09, refs p2:127 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game · missable: yes_ [Single source -- verify · class:community-wiki]

**Slice gaps (S2).** The official rule for where saving is blocked, exact autosave options in the PC settings screen, fast-travel behavior in Vault 101 and inside the Citadel, and bed lists per zone were not found. No video or Reddit source. Non-English: one Russian page.

## Locks and Keys

Every item-keyed or condition-keyed gate the P2 sources name (60 rows) and the skill- or check-gated locks (17 rows). Every row names its key or unlock condition, or says `key: unknown`. Merchant stock keys, personal containers and about 90 room keys on the wiki key page are not itemised. Source numbers resolve in `sources/p2_references.md`. [location inventory incomplete]

**Lock-difficulty scale and the Very Easy threshold.** The wiki states: "The skill must be at least the lock rating to try, and locks are rated at increments: Very Easy - 15%, Easy - 25%, Average - 50%, Hard - 75%, and Very Hard - 100%"; forcing a lock succeeds with chance (skill minus the lock rating plus 10 percent). The brief's earlier phase had a game ini file and a search snippet saying Very Easy 0. This run reached no ini file; the Very Easy threshold is therefore (wiki 15, brief's earlier read 0) and stays unresolved. Affects only Very Easy rows, such as the Museum of History prison door and the Depot's locked cabinet. Also: the "force lock" mechanic named by The Enclave Wiki for the Repair bobblehead (5.1) is a real game mechanic described on the Lockpick page, so the Repair-bobblehead mechanism is no longer a lone claim in kind, only in the specific door.
_source: P2-research 2026-12-09, refs p2:75,83,99,157 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

### 3A. Item-keyed and condition-keyed gates

**Rows with two or more publications** (17 rows)

| # | Lock location (zone; description) | Key / condition required | Key source (zone; container or holder) | Visible before the key? | Notes | tier |
|---|---|---|---|---|---|---|
| 4 | z01, bomb storage basement door and the two topside Very Hard doors | Warhead storage key (0004CFDA) or Lockpick 100 | z01, Fort Constantine: Tara's body in bomb storage | topside doors yes | the topside doors are Very Hard locks per the page and StrategyWiki says Lockpick 100 | progression |
| 5 | z03, Republic of Dave: main gate | Front gate key (RDGateKey, 0003178E) or speak to the child at the gate / use the southern side entrance | z03, Republic of Dave: Derek Pacion, Flower, Mary, Rachael, Ralph | yes (gate) |  | none |
| 7 | z03, Temple of the Union: front gate | Temple of the Union key (00035E05) or the guard lets you in | z03: Alejandra Torres, Bill Seward, Caleb Smith, Hannibal Hamlin, Simone Cameron | yes | Hannibal gives it for a promise to protect the Temple | progression |
| 8 | z03, Temple of the Union: storeroom | Storeroom key (00035E06) or lockpick Average (the guide calls the storeroom [Average]) | z03: Caleb Smith, Hannibal Hamlin | yes |  | none |
| 15 | z01, MDPL-05 Power Station: fence gates | MDPL-05 Power Station key (PS05key) or Lockpick 75 or the collapsed fence | z01, MDPL-05: a toolbox inside the fenced area | yes | the key is inside the fence | none |
| 16 | z01, Roosevelt Academy: library | Roosevelt Library key (00030097) or Lockpick 100 | z01: a super mutant inside the library | yes |  | none |
| 18 | z04, Broadcast Tower KT8 drainage chamber: secure hatch | Encryption key (00039265) used at the terminal | z04, the chamber: on a desk | yes |  | none |
| 24 | z05, Hamilton's Hideaway: jail door to weapons cache | Weapons cache key (00071F01) | z05 / z10: Three Dog (Galaxy News Radio) | yes | needs the Galaxy News Radio quest progress | progression |
| 27 | z05, Meresti Trainyard: Vance's sword cabinet | Vance's sword cabinet key (0007087B) | z05: Vance | yes | holds Vampire's Edge (FAQ) | none |
| 30 | z06, National Guard Depot: Bunker Access Terminal (Keller bunker) | the four-digit Keller code (digits are on the transcripts; see items/key_items.md) | z02..z09: five transcripts (5.6) | yes | glitch alternative on the wiki page | progression |
| 31 | z06, National Guard Depot: armory utility door | switch on the upper level of the depot offices | z06 | yes | cannot be picked ("activated elsewhere") | none |
| 36 | z07, Evergreen Mills: the behemoth's electrified gate | switch off the generator outside the door | z07, Evergreen Mills | yes |  | progression |
| 41 | z08, Megaton: Simms' house and the armory | Housekey - Lucas Simms (000430CC) or an Average lock | z08: Lucas Simms | yes | the Strength bobblehead is upstairs (5.1) | none |
| 44 | z08, Fort Independence: front doors and fence gate; storage | Fort Independence access (00072C2A) from Protector Casdin, Defender Morgan or Defender Rockfowl; Fort Ind. storage key (000B2C44, a footlocker on the lower level); the weapons room is a Hard door | z08, Fort Independence | yes |  | none |
| 49 | z09, Anchorage Memorial: cellar stash behind the refrigerator | Anchorage stash key (000AC37A) | z09: utility closet shelf at the service entrance | yes | same closet holds The Tenderizer (FAQ) | none |
| 51 | z09, Rivet City: Broken Bow door (Pinkerton) | Lockpick 100 on the starboard door, or the underwater door | z09 | yes | switch on the inside of the Very Hard exit door | progression |
| 57 | z17, Capitol Building: Hall of Columns locked supply room | Lockpick Hard 75, key: unknown (5.2) | z17 | yes |  | progression |

_source: P2-research 2026-12-09, refs p2:23,25,26,28,53,72,73,74,75,76,94,103,120,121,122,127,129,130,131,132,156 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 3 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify)** (41 rows)

| # | Lock location (zone; description) | Key / condition required | Key source (zone; container or holder) | Visible before the key? | Notes | tier |
|---|---|---|---|---|---|---|
| 1 | z01, Fort Constantine CO Quarters cellar: door to the Launch Control Bunker | Ted Strayer's special key (MS14TedsKey, 0002B8DA) | z09, Rivet City: Ted Strayer (payment, Speech threat, Strength 6 or Toughness, or loot) | yes (door in the cellar named by) | quest You Gotta Shoot 'Em in the Head | progression |
| 2 | z01, Fort Constantine Launch Control Bunker: door onward to bomb storage | Dukov's special key (0002B8DB) | z09, Dukov's Place: Dukov or Cherry | yes | Speech very hard, payment, Black Widow perk, or Cherry trade | progression |
| 3 | z01, Fort Constantine bomb storage: door beyond Tara's body to the T-51b chamber | Dave's special key (0002BF5A) | z03, Republic of Dave: Dave, or his body at Old Olney after Election Day | yes | stasis field must also be shut off | progression |
| 6 | z03, Republic of Dave: Dave's safe | Dave's special key | as row 3 | not stated |  | progression |
| 9 | z03, Minefield: Benson, Gibson, Gillian and Zane houses | Ridgefield gate key (0006B5B3) | z03, Minefield: Arkansas | yes | mines in the village | none |
| 10 | z03, Vault 92: Data Storage door | Key code to data storage (00093746) | z03, Vault 92 Living Quarters: next to Jon Adiglio's body in the male dorm closet | yes |  | none |
| 11 | z03, Vault 92: sound-testing recording studio (Soil Stradivarius) | the studio computer on the opposite side of the hallway | z03, Vault 92 | yes |  | none |
| 12 | z02, Paradise Falls: slave pens and the Box | Paradise Falls box key (00031748) | z02, Paradise Falls: Eulogy Jones, Forty, a guard, or a table in Eulogy's Pad | yes | Rescue from Paradise | progression |
| 13 | z02, Oasis: door from the wasteland and the door to Harold's area | Key to Oasis (MS10OasisMasterKey) | z02, Oasis: Tree Father Birch | yes |  | none |
| 14 | z02, Oasis: door from Harold's area to Damp Caves and from Oasis to Oasis Caverns | Key to Oasis Caves (MS10CavesKey) | z02, Oasis: Branchtender Cypress | yes | quest Oasis | none |
| 17 | z01, Broadcast Tower KB5: underground room first door | Lockpick 50 | skill | yes (grate) |  | none |
| 19 | z04, Fort Bannister: Jabsco's footlocker, safe and storage room | Jabsco's key (000B25B4) or an Average lock on the Fort Bannister Main storage room (5.2 row, Fat Man locker) | z04, Fort Bannister: Commander Jabsco | yes |  | none |
| 20 | z04, Little Lamplight gate | Speech check, the Child at Heart perk, or completing Rescue from Paradise (earlier phase); no item key | z02 (Paradise Falls) for the quest route | yes |  | progression |
| 21 | z04, Vault 87 back door | MacCready or Joseph as escort, or via Murder Pass (earlier phase) | z04 | yes | StrategyWiki: "can only be accessed from Lamplight Caverns" | progression |
| 23 | z05, Germantown Police HQ: Red's cell | Germantown jailors key (00044533) | z05: a super mutant inside | yes | Big Trouble in Big Town | none |
| 25 | z05, Vault 106: Overseer's Office doors | Vault 106 master key (00074D55) | z05: beside a terminal in the Lab at the very bottom of the Vault | yes |  | none |
| 26 | z05, Springvale School: library and basement (ant tunnels) | Springvale library key (00088328) and Springvale basement key (00088326) | z05: raider miniboss in the library; raider leader on the top level | yes |  | none |
| 28 | z05, Agatha's House: ammo box | Agatha's ammo box key (0004F7C6) | z05: Agatha | yes | Agatha's Song | none |
| 29 | z05, Northwest Seneca Station: Murphy's footlocker and first aid box | Murphy's footlocker key (000C9CF7) | z05: Barrett, Murphy | yes |  | none |
| 32 | z06, Bethesda Offices East: safe | Safe key (000CB55D) | z06: the raider leader | yes |  | none |
| 33 | z06, Chryslus Building: various doors | Chryslus Building master key (0009CFE8) | z06: leveled super mutant, Lower Offices | yes |  | none |
| 34 | z06, AntAgonizer's lair: the sewer grate | AntAgonizer Lair key (000A35DB) | z06: the AntAgonizer | yes | The Superhuman Gambit | progression |
| 35 | z07, Evergreen Mills: slave pen, Foundry storage room, brothel cell and safe | Evergreen Mills slave pen key (0001B1BE; a raider, and a north-east guard-house locker); Storage room key (000AAFA0; desk on the Foundry's top floor); Madame's key (000AD826) | z07, Evergreen Mills | yes |  | none |
| 37 | z07, Tenpenny Tower: Warrington Station door from the tower exterior | Key to Tenpenny generator room (00022643) | z07: Chief Gustavo or Herbert Dashwood, after you learn about the basement | not stated | quest Tenpenny Tower | progression |
| 38 | z07, Tenpenny Tower: Dashwood's safe | Dashwood's safe key (000BD6B0) | z07: Herbert Dashwood | yes | A Manhandled Manservant | none |
| 39 | z07, Tenpenny Tower: Tenpenny's suite | Allistair Tenpenny's suite key (000747D4) | z07: Tenpenny, a guard, Gustavo, a table in the penthouse | yes |  | none |
| 40 | z07, Smith Casey's garage to Vault 112 | the switch in the second room (earlier phase) | z07 | not stated |  | progression |
| 42 | z08, Vault 101: Overseer's Office | Overseer's Office key (0002E0B4) | z08: the Overseer; the Overseer's/Amata's apartment | yes | Escape! | progression |
| 43 | z08, Vault 101: the room where Stanley Armstrong and Andy are met | Vault 101 utility key (0005688C) | z08: Stanley Armstrong during Escape! | yes |  | progression |
| 45 | z08, Andale: basement and garden shed | Andale basement key (0002E375, Jack Smith); Andale shed key (0001A335, Bill Wilson) | z08, Andale | yes | Our Little Secret | none |
| 46 | z08, Red Racer Factory: two CEO safes and Stefan's cage | The Surgeon's key (000C71E2) | z08: the Surgeon | yes |  | progression |
| 47 | z08, Nuka-Cola Plant: Research Department safe | Research Dept. safe key (000CADD9) | z08: Milo | yes | The Nuka-Cola Challenge | none |
| 48 | z09, Super-Duper Mart: pharmacy door | Super-Duper pharmacy key (0004BDAC) | z09: inside a metal crate in the Mart | yes | The Wasteland Survival Guide | none |
| 50 | z09, Marigold Station: Grady's safe | Grady's safe key (000C8E0B) | z09: a special firehose box "Grady's Fire Hose Box" | yes | Grady's Package | none |
| 52 | z09, Rivet City: marketplace doors at night; armory; rooms | Hangar key (000ABEBA, security); Armory key (00080C26); the many room keys | z09, Rivet City: security, Harkness, Lana Danvers, Smiling Jack | yes |  | none |
| 53 | z09, the Citadel: armory and lab armament locker | Durga's supply key (000B9D9D) | z09: Knight Captain Durga | yes |  | none |
| 55 | z10, Farragut West Metro: two utility doors | Metro Utility gate key (00054E9E) | z10 / z09: a first aid kit near one of its doors | yes |  | none |
| 56 | z17, Museum of Technology: Copernicus Planetarium gun cabinet; a custodian door | Gun locker key (000C8592; safe in the security office); Custodian key (00062072; a desk in the museum) | z17 | yes | Jiggs' Loot | none |
| 58 | z19, L.O.B. Enterprises East Wing: CEO office safe | LOB Enterprises CEO key (0001CF8A) | z19: the CEO office | yes |  | none |
| 59 | z01, Raven Rock: cell locker and caged deathclaw | Lockpick 50 (earlier phase); the Enclave's deathclaw cage key (000BCC4C) is carried by certain Enclave officers | z01: Enclave officers | yes |  | late-game |
| 60 | z09, Jefferson Memorial: entry in Take it Back! | main-quest story-gate; no key (earlier phase) | z09 | yes | base-game point of no return | late-game |

_source: P2-research 2026-12-09, refs p2:76,77,79,127,130,156 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

**Rows with two or more publications -- can be lost** (1 row)

| # | Lock location (zone; description) | Key / condition required | Key source (zone; container or holder) | Visible before the key? | Notes | tier |
|---|---|---|---|---|---|---|
| 22 | z05, Evan King's house, Arefu | Lockpick 50 (Average); never force-lock (5.1) | skill | yes | holds the Repair bobblehead | none |

_source: P2-research 2026-12-09, refs p2:53,56,98,99,127 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · missable: yes_ [Confirmed: 5 sources, 1 language]

### 3B. Skill-gated, check-gated and Strength-gated locks (no item key)

**Rows with two or more publications** (4 rows)

| # | Lock location | Skill check | Result and notes | tier |
|---|---|---|---|---|
| 6 | Skill-book containers (5.2): Springvale School ant tunnels (Very Hard), Capitol Hall of Columns (Hard), Corvega truck footlocker (Very Hard, key: driver's key), Reclining Groves barn footlocker (Very Hard, key: Scavenger's key), Fort Bannister Main (Average), Rivet City Broken Bow (Lockpick 100), Vernon Square East sewer door (Average) | as stated | the Driver's key (0001DD0F) lies under a whiskey bottle and milk crate by a skeleton north-east of the truck; the Scavenger's key (0004589B) under the wrecked bus behind the barn | none |
| 9 | z17 Museum of History: Action Abe door | Very Hard (100); a wall hole bypasses | 5.7 | none |
| 12 | z02 Paradise Falls entrance; z03 Republic of Dave; z04 Little Lamplight; z02 Eulogy's Pad | Speech / karma / caps gates (sections 1 and 5.1) | entry choices, no item key | progression |
| 14 | z09 Rivet City Broken Bow underwater route | Swim | alternative to Lockpick 100 | progression |

_source: P2-research 2026-12-09, refs p2:23,24,25,26,53,81,85,94,98,120,128,156 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify)** (12 rows)

| # | Lock location | Skill check | Result and notes | tier |
|---|---|---|---|---|
| 1 | z01 MDPL-05 fence; KB5 first door; Fort Constantine topside bomb-storage doors; Roosevelt library | Lockpick 75; 50; 100; 100 | rows 15-17 and 4 above | none |
| 2 | z02 SatCom NN-03d north-west tower; MDPL-21 scoped .44 safe | skill 75 (Lockpick 75, or Science 75 for the MDPL-21 terminal safe) | StrategyWiki | none |
| 3 | z04 MDPL Mass Relay Station safe; Rockbreaker's shack Victory Rifle | Lockpick or Science 100; Lockpick 100 |  | none |
| 5 | z01 Fort Constantine personnel offices: Hard-locked storage room on the ground floor, east side | Lockpick 75 (Hard) | Grognak the Barbarian copy | none |
| 7 | z03 Old Olney generator-room closet door | Very Hard (100) | holds mini-nukes (5.8) | none |
| 8 | z17 National Archives sub-basement gate | Very Hard | one mini-nuke (FAQ) | none |
| 10 | z17 Museum of History: prison door to the display case | Very Easy (threshold unresolved, see above) | 5.7 | none |
| 11 | z06 National Guard Depot: a locked cabinet (Very Easy) and a wall safe (Average); the terminal for the turret (Average) | as stated |  | none |
| 13 | z04 Vault 87 rad barrier | none: StrategyWiki says the front door cannot be opened | "can only be accessed from Lamplight Caverns" | progression |
| 15 | z01 Raven Rock (optional destruction) | Speech or Science | StrategyWiki only | late-game |
| 16 | z02 SatCom NN-03d north-east tower | no ground access: through the satellite dish or the north-west basement | route gate | none |
| 17 | You Gotta Shoot 'Em in the Head key collection (Ted Strayer in z09, Dukov in z09, Dave in z03) | Strength 6 or the Toughness perk (Ted); Speech (Ted, Dave, Dukov) | quest options, no item key at the check | progression |

_source: P2-research 2026-12-09, refs p2:75,76,77,83,94,127,128,130 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

**Rows with two or more publications -- can be lost** (1 row)

| # | Lock location | Skill check | Result and notes | tier |
|---|---|---|---|---|
| 4 | z05 Arefu, Evan King's house | Lockpick 50 | karma-free to pick; force-lock risk (5.1) | none |

_source: P2-research 2026-12-09, refs p2:53,56,98,99,127 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · missable: yes_ [Confirmed: 5 sources, 1 language]

### 3C. Add-on locks and keys (added at P3)

Locks, keys and checks the five add-on sources name. Every row names its key or unlock condition, or says `key: unknown`; the lists are not complete (the result named the pages it could not read). Source numbers resolve in `sources/p3_references.md`. [location inventory incomplete]

**Operation: Anchorage**

| Lock | Key or unlock condition | tier |
|---|---|---|
| Doors to intel-suitcase rooms (most) | Very Easy or Easy lockpick, or simply forced open; the Russian guide says even force opens them [translated from: Russian] | progression |
| Locked terminal near suitcase 4 | Very Easy hack | progression |
| Turret Control System terminal near the pulse field | Average hack, or shoot everything in the bunker | late-game |
| Simulation pod | neural interface suit (from Specialist Olin, or her corpse) plus the player's Pip-Boy as the external interface | progression |

_source: P3-research 2026-12-16, refs p3:2,3,6,7,9,11 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:operation-anchorage_ [Single source -- verify · class:community-wiki]

VSS armory blast door: complete the simulation, then use the Secure Access Terminal on the floor opposite the pod room.
_source: P3-research 2026-12-16, refs p3:5,9 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 3 · category: mainline · spoiler: dlc:operation-anchorage_ [Confirmed: 2 sources, 1 language]

Doors and cases marked "blue forcefield" once left: key: unknown; the wiki describes a camera exploit to re-enter exited doorways.
_source: P3-research 2026-12-16, refs p3:6 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:operation-anchorage · missable: yes_ [Single source -- verify · class:community-wiki]

**The Pitt**

| Lock | Key or unlock condition | tier |
|---|---|---|
| Supply-plant locked room | Hard; no key exists; Force Lock failure softlocks; the Infiltrator perk or console is the way out | progression |
| Ramsey's slave-pen gate | key on Ramsey; or jump in from above the rocks; or buy slaves with Speech | progression |
| Haven side door | a Hard-style locked gate beside the scaffolding opened with a bobby pin per the German guide [translated from: German] | late-game |
| Turret control terminal in the steelyard tower | Science 50 | progression |
| Mex's safe at the Downtown gate | key: unknown (the wiki says "requires key", holder unspecified) | progression |

_source: P3-research 2026-12-16, refs p3:203,204,214,217 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Ashur's safe: the diary; lockpicking it costs Karma.
_source: P3-research 2026-12-16, refs p3:210 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Pitt-underground door: key from Wernher's table or Ashur.
_source: P3-research 2026-12-16, refs p3:210 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:the-pitt · entity: wernher · entity-status: convertible · entity-hidden: no_ [Single source -- verify · class:community-wiki]
> see npcs/wernher.md for full summary

**Broken Steel**

| Lock | Key or unlock condition | tier |
|---|---|---|
| Rockland tunnel gate | key: none exists; the bug re-clears on a second talk to Rothchild | late-game |
| Powerworks short route terminal and power-shutoff terminal | Very Hard and Hard | late-game |
| High Clearance doors; robot terminal; door-control terminal | keycard from any Enclave officer; Hard; unlocked | late-game |
| Enclave camp deathclaw cage | key on the officer | late-game |

_source: P3-research 2026-12-16, refs p3:406,408,409 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Mobile-crawler repulsion field: Science 80, or an Explosives 50 charge, or smash it.
_source: P3-research 2026-12-16, refs p3:406 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 3 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Presidential metro fuse box: Repair; the fuse is on the Sentinel unit.
_source: P3-research 2026-12-16, refs p3:406 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 3 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

**Point Lookout**

| Lock | Key or unlock condition | tier |
|---|---|---|
| Rooms 1G and 1K at the Homestead Motel and the Administration office safe | Average locks; room keys in the Administration office | progression |
| Recruitment station safe | Average | progression |
| Marguerite's still; the Toy knife and Ofie Clan Plot doors | the still needs Repair 44; key: unknown for the Toy knife and Ofie Clan Plot doors (pages not read) | progression |
| Lab doors (Calvert's lab) | Level Beta security badge (or hack) | story |

_source: P3-research 2026-12-16, refs p3:9,609 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

People's Bank safes (Average, Hard) and boxes 1207 and 1191 via the holotape "Spy's Audio Password" and the note "Box 1191 - Password Backup".
_source: P3-research 2026-12-16, refs p3:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:point-lookout_ [Single source -- verify · class:editorial-en]

Calvert Mansion bunker: Cryptochromatic spectacles (toilet tank, Room 1D) show the stripes; the vent needs Repair 30; the circuit boxes need Science 71, or climb to the runoff pipe.
_source: P3-research 2026-12-16, refs p3:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:editorial-en]

**Mothership Zeta**

Sally opens ducts and doors by crawling; the spacesuit is required for the space walk; the force-field generator in the experimentation lab; the shielded door in the biological research bridge (switch on the right); the death ray teleporters (one-way).
_source: P3-research 2026-12-16, refs p3:801,803 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Four generator buttons in the death ray control: press the cylinder button four times, then repeat to overload.
_source: P3-research 2026-12-16, refs p3:803 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 3 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Samurai and Paulson sections: key: unknown (pages not read).
_source: P3-research 2026-12-16, refs p3:801,803 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

## Map data

Coordinates and map resources for a later interactive map. Per-place pairs are in each `nav/<zone>.md` file (section Map data). Places in zones 10 to 21 and the underground have `[coordinates unknown]`.

### 4.1 Coordinate system

The in-game world map is a square: "the Capital Wasteland was constructed to be a perfect square, so the map border and the playable area match almost exactly" (Joshua Sawyer, Formspring, 13 October 2011). (a developer's forum reply, quoted by the wiki).
_source: P2-research 2026-12-09, refs p2:152 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

The FAQ states the printed grid: "there are 51 ticks on each end, going from -30 to 20 for the Latitude, and -20 to 30 for the Longitude" and uses pairs written "Lat/Lon" (for example Megaton -01/-06, Rivet City 18/-17). Prima's page prints the same pairs as zone id plus "latitude N and longitude M" (5.1). Both are one lineage (5.1). The map is 50 units on each side (ticks -30 to 20 and -20 to 30 give 51 tick marks).
_source: P2-research 2026-12-09, refs p2:51,94 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

**Axis meaning (upgraded from the 5.1 hypothesis).** The first number runs west to east and the second runs south to north. Evidence from three independent descriptions that are not printed coordinates: (1) the Fallout wiki says the Keller tape 1 pylon shack is reached by "following the electric towers" north of the VAPL-58 Power Station and that VAPL-58 is "directly southwest of Arefu"; the FAQ's pairs are VAPL-58 -14/03, the Wastelander Pylon -14/05 and Arefu -11/06, which put the pylon 2 units north of VAPL-58 and Arefu 3 units east and 3 north of it; (2) the wiki says the Hallowed Moors Cemetery is "north of Big Town": 5.04 is -04/09 and Big Town 5.10 is -04/03, the same first number and a larger second number; (3) the wiki says the Grisly Diner is "two squares east and slightly south of Greener Pastures disposal site": the pairs are 3.07 13/20 and 3.06 07/21, six units east and one unit south, matching about 3 units per "square". (two wiki pages are one site; Gamer Guides' and ludo.guide's text agrees on the pylon) that the first number is the east-west axis (larger = east) and the second the north-south axis (larger = north). This replaces the of 5.1; model analysis -- 2026-12-15.
_source: P2-research 2026-12-09, refs p2:72,73,74,94 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Scale: about 3 map units per "square" in the wiki's distance wording. The origin is not at the map corner: x runs -30 to 20 and y runs -20 to 30, so the point (0, 0) lies 30 units from the west edge and 20 from the south edge.
_source: P2-research 2026-12-09, refs p2:74,94,102 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

Defects found in the FAQ's printed pairs: Old Olney's generator-room mini-nuke prints "10/-26" where its Fat Man row prints 10/26; Fort Independence prints -06/-13 in the mini-nuke list and "-03-13" (missing slash) in the unique-weapons list.; this table uses 10/26 and -06/-13.
_source: P2-research 2026-12-09, refs p2:94 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

Nuka-Cola, bobblehead and key-item locations carry the same pairs in 5.1, 5.4, 5.6 and 5.8; the zone ids in 4.2 above are from the FAQ's lists. Relative positions in words (for places without pairs): Grisly Diner is "just over a square north of the Temple of the Union"; the Alien crash site lies "west of Greener Pastures and north of MDPL-13"; Fort Constantine lies between SatCom NW-05a and NN-03d; Deathclaw Sanctuary lies between Broadcast Tower KB5 and Dickerson Tabernacle Chapel. each.
_source: P2-research 2026-12-09, refs p2:74,76,94,97,129 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

### Published map resources (names and URLs only)

| Resource | URL | Apparent content | Read? |
|---|---|---|---|
| Fallout wiki, Fallout 3 world map (interactive map linked from the World map page) | https://fallout.fandom.com/wiki/Fallout_3_world_map (page named by; the older host fallout.gamepedia.com/Fallout_3_map was seen in a search result) | marked locations on the wiki's map | not fetched; only the World map overview was read |
| gamepressure.com, Maps of the world | https://www.gamepressure.com/fallout3/main-maps/z01645; sectors: https://www.gamepressure.com/fallout3/guide/z11646 (1-2), https://www.gamepressure.com/fallout3/sector-3-sector-4/z31648, https://www.gamepressure.com/fallout3/sector-5-sector-6/zc164a, https://www.gamepressure.com/fallout3/sector-9-sector-10/z0164e (7-8 not seen); location list: https://www.gamepressure.com/fallout3/alphabetical-list-of-primary-locations/zc1650 | ten sector maps and an alphabetical list with sector numbers | list read; map pages not read |
| UHS Eastern Ruins Map | https://www.uhs-hints.com/uhsweb/hints/fallout3/1026 | image of the interior regions' interconnections | text read; image not viewed |
| Fallout Wiki talk page "Fallout 3 world map" (map with mouse-overs mentioned) | https://fallout.fandom.com/wiki/Talk:Fallout_3_world_map | named in a search result | not read |
| ModDB tutorial "capital wasteland google map" | https://www.moddb.com/games/fallout-3/tutorials/capital-wasteland-google-map | a fan map with unique weapons, locations, easter eggs marked (per search snippet) | not read |
| Nexus Mods image "Real-Life Fallout 3 Map" | https://nexusmods.com/fallout3/images/28583 | overlay image | not read |
| The Vault archive wiki, Fallout 3 locations | https://fallout-archive.fandom.com/wiki/Fallout_3_locations | location list with a link to the interactive map | not read |
| ShadowsDieAway's FAQ map (the author's own map referenced for the lat/lon) | not given by the FAQ text | the map the printed pairs belong to | not seen |
| Interactive Flash Map (ModDB) and Gamer Guides maps | https://www.moddb.com/games/fallout-3/addons/fallout-3-flash-map; https://gamerguides.com/fallout-3/maps | see Known companion tools | per the earlier phase |
| GRYOnline.pl atlas (sectors) | not re-fetched; the 5.2 gap note says the world map and sectors 7 and 8 list places only | place lists by sector | per the earlier phase |

### 4.4 Fast-travel unlock conditions (summary)

Discovery of the place (entering or reaching its marker) is the rule for every place in 4.2; mentioned-only places are grey and not selectable; Explorer (level 20) reveals markers but not travel. Special cases found: Temple of the Union (no fast travel out); Vault 101 re-entry only in Trouble on the Homefront (earlier phase); Little Lamplight and Vault 87 behind story gates (earlier phase); interior D.C. regions each need one discovered marker, with Takoma Park only through Vernon Square; unmarked secondary locations (letters A-P and similar) have no marker. The 163 marked-location count and the 162 versus 163 Lawbringer detail are from the earlier phase and not re-checked here.
_source: P2-research 2026-12-09, refs p2:129,148,149,150,152 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Hypothesis -- unverified] [translated from: Russian]

**Slice gaps (M1).** The FAQ author's map and the wiki's interactive map were not viewed; no source gives coordinates for zones 10 to 21; gamepressure's sector partition could not be tied to the Prima grid; the grid origin is inferred from tick ranges. No video source. Non-English: none for coordinates (the Polish publisher's English edition only).

## DLC list

- Operation: Anchorage -- covered at P3: `nav/dlc_operation_anchorage.md`, `sections/dlc_operation_anchorage.md`.
- The Pitt -- covered at P3: `nav/dlc_the_pitt.md`, `sections/dlc_the_pitt.md`.
- Broken Steel -- covered at P3: `nav/dlc_broken_steel.md`, `sections/dlc_broken_steel.md`.
- Point Lookout -- covered at P3: `nav/dlc_point_lookout.md`, `sections/dlc_point_lookout.md`.
- Mothership Zeta -- covered at P3: `nav/dlc_mothership_zeta.md`, `sections/dlc_mothership_zeta.md`.

Edges are under "Edges added at P3" and locks under "3C. Add-on locks and keys" in this file. Optional add-on content (the intel suitcases, steel ingots, alien recordings, Bog Walker, the add-on perks and the one-shot choices) is listed with its window in `sections/missables.md` (M54 to M75).

Broken Steel changes the main-quest ending and raises the level cap beyond the base-game cap of 20 (to 30; `items/upgrades.md`).
_source: P1-research 2026-12-09, refs 101,102,108 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

## Content-category inventory (confirmed at P1)

| Category | Verdict | Rationale / coverage |
|---|---|---|
| weapons | present | 13 skills incl. Small Guns, Big Guns, Energy Weapons, Melee, Unarmed; unique weapons are quest rewards or fixed finds; 39 base-game unique entries at container level (P2 settled the P1 tally of 43, which included add-on weapons), see `items/weapons.md`; add-on unique weapons and apparel at container level where read, see `items/dlc_unique_gear.md`; the general weapon list by skill class with stats (P4) is in `items/weapons.md`, the general armor and apparel list (P4, one publication) in `items/armor.md` |
| cartridges/ammo | present | ammunition is weightless; the 18 base-game ammunition types and the weapons that use them were researched at P4 (one wiki page), see `items/ammo.md`; vendors per type are unknown |
| consumables | present | stimpaks, RadAway, Rad-X, chems, food, alcohol, Nuka-Cola Quantum; P4 tables of the 71 base-game rows, addiction numbers and doctors' cures, see `items/consumables.md` and `items/merchants.md` |
| crafting_materials | present, light | seven schematic kinds built from junk components (Weaponsmith) |
| abilities | present | 13 skills and 59+ perks; traits do not exist in Fallout 3 |
| upgrades | present | SPECIAL +1 and skill +10 bobbleheads (20), skill books (permanent); no implants found |
| support_items | present, light | Stealth Boy, Mesmetron, mines and grenades are filed under weapons and consumables |
| builds | present | three archetype families with perk orders |
| controls | present | PC defaults, V.A.T.S. keys, controller from the Xbox 360 guide |
| settings | present | launcher, ini tweaks, difficulty table, PC fixes |
| armor | present | power armor; 42-row union list of unique apparel (`items/armor.md`; the three source lists do not agree on a total) |
| collectibles | present | 20 bobbleheads, 13 skill-book titles with per-copy locations (`items/skill_books_*.md`), 39 unique weapons, 23 schematic copies of 7 kinds, 94 placed Nuka-Cola Quantum (95 with the Lawbringer perk), 9 Lincoln artifacts, other sets in `items/tracked_sets.md` |

_source: P1-research 2026-12-09, refs 100,200,201,202,206,301,302,303,304,305 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Named-entity classes confirmed: named NPCs (with eight permanent companions and many temporary ones), factions (40+ named on the wiki; religions include the Church of the Children of Atom, Saint Monica's Church and the Treeminders) and reputation (karma, a mechanical meter from -1000 to +1000 in five levels; no per-faction or per-town standing meter was found in the pages read, which is an unverified negative claim).
_source: P1-research 2026-12-09, refs 101,103,105 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]
