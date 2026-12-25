# Fallout 3 -- Weapon schematics and junk components

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P1 2026-12-09; P2 2026-12-09 resumed 2026-12-15 (23 schematic copies by location, near the end of this file); P4 2026-12-16 (workbench places, the component list restated and sellers confirmed, at the end of this file)

Crafting is light: seven base-game schematic kinds ("custom weapons") built at workbenches from junk components. The Weaponsmith achievement needs one of each built. The trench knife schematic exists only in the Anchorage DLC files and is non-functional. Broken Steel's Warmonger perk (level 26, Intelligence 7) makes all custom weapon types available without the schematics per two publications (one guide says the schematics are added to your inventory instead): `items/abilities.md`. Source numbers resolve in `sources/p1_references.md`.
_source: P1-research 2026-12-09, refs 303,306,308,309 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none · achievement: weaponsmith · achievement-hidden: unknown · trigger_type: collection_ [Confirmed: 4 sources, 1 language]

Mechanic: one schematic copy builds the weapon at 75% of your Repair skill, two copies 100%, three copies 125% (maximum 100% condition); copies beyond three do nothing. For the bottlecap mine and the Nuka-grenade, extra schematics produce more items per component set instead. A trophy guide says each schematic gives at least 2 chances, some 4.
_source: P1-research 2026-12-09, refs 303,306,326 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Checked in the game files: one copy builds at 75% of Repair, two at 100% and three at 125% (never above 100% condition). The 50% for one copy in a 2008 text FAQ is wrong.
_source: Data/Fallout3.esm (installed game files), P2-research 2026-12-24, refs p2:94,88 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

| Schematic | Junk components | Sources (container level) |
|---|---|---|
| Bottlecap mine | 10 bottle caps, 1 cherry bomb, 1 lunchbox, 1 sensor module | Moira Brown (Wasteland Survival Guide, optional Minefield mine objective); Jocko's Pop & Gas Stop; Knick Knack in Little Lamplight; Herbert Dashwood (quest reward "A Manhandled Manservant" / telling him Argyle's fate, or his safe in Tenpenny Tower) |
| Dart gun | paint gun, radscorpion poison gland, surgical tubing, toy car | MDPL-05 power station beside a dead engineer; Hannibal Hamlin (Head of State reward); Michael Masters or Lydia Montenegro, Boutique Le Chic (Tenpenny Tower) |
| Deathclaw gauntlet | deathclaw hand, leather belt, medical brace, wonderglue | F. Scott Key Trail and Campground trailer guarded by a deathclaw; the Wounded Deathclaw random encounter; Bannon (Rivet City council seat branch) |
| Nuka-grenade | Abraxo cleaner, Nuka-Cola Quantum, tin can, turpentine | Yao guai cave via Cliffside cavern (among skeletons); Sierra Petrovita (The Nuka-Cola Challenge reward); caravan merchant Doc Hoff |
| Railway rifle | crutch, fission battery, pressure cooker, steam gauge assembly | Tulip, Underworld Outfitters; MDPL-13 power substation workbench; Abraham Washington (Stealing Independence reward) |
| Rock-It Launcher | conductor, firehose nozzle, leaf blower, vacuum cleaner | Moira Brown (Craterside Supply); Rivet City armory; caravan merchant Crazy Wolfgang; Vault 101 clinic, inside the framed Revelation 21:6 quote |
| Shishkebab | lawn mower blade, motorcycle gas tank, motorcycle handbrake, pilot light | Vance (Blood Ties reward); caravan merchant Lucky Harith; unmarked Brotherhood Outcast shack west of SatCom Array NN-03d near a workbench |

_source: P1-research 2026-12-09, refs 303,306 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Confirmed: 2 sources, 1 language]

(TrueAchievements copies part of the wiki's text.)

No schematic is forced missable (each has a world or merchant source), but merchant sources depend on caravan travel and are not fixed addresses. The Vault 101 clinic Rock-It copy is lost once Vault 101 is sealed after Trouble on the Homefront.
_source: P1-research 2026-12-09, refs 303,306 · capture: derived · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes_ [Hypothesis -- unverified]

## Schematic copies by location

> **Cross-system dependency** -- see `dependencies.md` DEP-015.
> **Cross-system dependency** -- see `dependencies.md` SEQ-007.
> **Cross-system dependency** -- see `dependencies.md` PON-014.

**Result: 23 of 23 schematic copies located at container level (7 kinds: Rock-It Launcher 4, Bottlecap mine 4, Dart gun 3, Deathclaw gauntlet 3, Nuka-grenade 3, Railway rifle 3, Shishkebab 3). Four independent English publications give the same total of 23 and the same kind-by-kind counts: gamepressure, GamerGuides (one source), Super Cheats, and the 2008 GameRevolution FAQ.**
_source: P2-research 2026-12-09, refs p2:88,89,90,91,92,93,94 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none · achievement: weaponsmith · achievement-hidden: unknown · trigger_type: collection_ [Confirmed: 4 sources, 1 language]

What the copies do (FAQ, single source): 1 schematic gives a weapon whose condition is 50% of your Repair skill (wrong: the game files say 75%); 2 schematics: equal to Repair; 3 schematics: 125% of Repair, capped at 100%. Gamepressure gives the part lists (identical to the FAQ's) and says "at least two schematics" are recommended.
_source: P2-research 2026-12-09, refs p2:88,94 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none · achievement: weaponsmith · achievement-hidden: unknown · trigger_type: collection_ [Single source -- verify · class:editorial-en]

Coordinates. Two sources print them: the FAQ as Lat/Lon (Latitude -30 to 20, Longitude -20 to 30) and Super Cheats as LAT/LON; they agree for 12 of the 14 places that both give. The two disagreements are flagged in the rows. Wandering-trader copies, the Wounded Deathclaw encounter and the Museum of History have none.
_source: P2-research 2026-12-09, refs p2:90,94 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Confirmed: 2 sources, 1 language]

Question asked: is a copy also sold or found loose? Answer from the four sources: yes for six kinds. Sold by a trader: Rock-It 2 (Crazy Wolfgang, Moira Brown), Nuka-grenade 1 (Doc Hoff), Shishkebab 1 (Lucky Harith), Bottlecap mine 1 (Knick-Knack), Dart gun 1 (Lydia Montenegro), Railway rifle 1 (Tulip). Found loose on a workbench, table, floor or body: Bottlecap mine (Jocko's), Dart gun (MDPL-05), Railway rifle (MDPL-13), Shishkebab (Outcast shack), Nuka-grenade (Cliffside Cavern), Deathclaw gauntlet (F. Scott Key campground; wounded Wastelander). Quest rewards: Bottlecap mine (Moira), Dart gun (Head of State), Deathclaw gauntlet (Rivet City), Nuka-grenade (Girdershade), Railway rifle (Rivet City), Shishkebab (Meresti). No source lists a 24th copy, and none lists a copy that is both sold and loose. The only disputed copy is Moira's Bottlecap mine (reward in three sources, "buy it" in GamerGuides).
_source: P2-research 2026-12-09, derived from other claims in this guide (no page address) · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none · achievement: weaponsmith · achievement-hidden: unknown · trigger_type: collection · entity: moira-brown · entity-status: friendly_
> see npcs/moira-brown.md for full summary

**Rows with two or more publications** (15 rows)

| # | Weapon and copy | Zone id, place, building or interior | Container or holder | Access and conditions | Missable? latest safe point | Lat/Lon [94] | LAT/LON [90] | tier |
|---|---|---|---|---|---|---|---|---|
| 1 | Rock-It 1 | Wandering trader caravan, random encounter (zone 0.00) | Sold by Crazy Wolfgang | Find his caravan; no fixed place | Random but recurring; no safe-point | N/A | "Crazy Wolfgang Trader" | none |
| 2 | Rock-It 2 | 8.03 Megaton, Craterside Supply | Sold by Moira Brown | none | No | -01/-06 | -01/-06 | none |
| 5 | Bottlecap mine 1 | 7.07 Jocko's Pop & Gas Stop, shack east of Girdershade and north of VAPL-66 power station | Work bench inside the shack | none | No | -22/-12 | -22/-12 | none |
| 6 | Bottlecap mine 2 | 4.08 Little Lamplight | Sold by Knick-Knack | Little Lamplight must be entered | No | -26/02 | -26/02 | none |
| 7 | Bottlecap mine 3 | 7.14 Tenpenny Tower, Dashwood's suite, north-western room | Herbert Dashwood's safe; the safe key comes from quest A Manhandled Manservant (tell him where Argyle is, found in Rockopolis) | Key from the quest | Quest-bound; not stated further | -16/-17 | -16/-17 | progression |
| 9 | Dart gun 1 | 1.02 MDPL-05 power station, far north-west of the map | On the ground near a skeleton and a Dean's Electronics skill book | Hard lock (GamerGuides) | No | -27/25 | -27/25 | none |
| 11 | Dart gun 3 | 7.14 Tenpenny Tower, lobby, Boutique Le Chic | Sold by Lydia Montenegro | none | No | -16/-17 | -16/-17 | none |
| 13 | Deathclaw gauntlet 2 | 7.09 F. Scott Key Trail and Campground, far south-west, north-west of the Dunwich Building | Floor of one of the trailers (FAQ: in the caravan, in the picnic area), near a dead Wastelander | none | No | -27/-15 | -27/-15 | none |
| 15 | Nuka-grenade 1 | Wandering trader (zone 0.00) | Sold by Doc Hoff (GamerGuides: wait outside Megaton for him to appear) | Find his caravan | Random but recurring | N/A | "Doc Hoff Trader" | none |
| 16 | Nuka-grenade 2 | 7.05 Girdershade, Sierra Petrovita's home | Reward for The Nuka-Cola Challenge (bring 30 Quantums, GamerGuides) | Quest completion | Quest-bound | -26/-11 | -26/-11 | none |
| 17 | Nuka-grenade 3 | 8.06 Cliffside Cavern, Yao Guai caves reached through a Raider Outpost door near the Overlook Drive-In (south of Fort Independence, west of Andale) | Lying on a rock surrounded by skeletons | follow the cave to the rock | No | -10/-17 | -10/-17 | progression |
| 18 | Railway rifle 1 | 2.09 MDPL-13 power station, power substation, north of Minefield | Work bench | none | No | 02/17 | 02/17 | none |
| 20 | Railway rifle 3 | 17.07 Museum of History entrance, Underworld Outfitters (Underworld concourse) | Sold by Tulip | Underworld reachable | No | N/A | "Museum of History/Underworld" | progression |
| 21 | Shishkebab 1 | Wandering trader (zone 0.00) | Sold by Lucky Harith | Find his caravan | Random but recurring | N/A | "Lucky Harith Trader" | none |
| 22 | Shishkebab 2 | 1.B Brotherhood Outcast shack, west and slightly south of SatCom Array NN-03d (gamepressure: a small campsite between Fort Constantine and the antenna) | On a table near a work bench; Outcasts present | none | No | -14/25 | -14/25 | progression |

_source: P2-research 2026-12-09, refs p2:88,89,90,91,92,93,94 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Confirmed: 4 sources, 1 language]

**Rows where the sources disagree (see the notes under the table)** (2 rows)

| # | Weapon and copy | Zone id, place, building or interior | Container or holder | Access and conditions | Missable? latest safe point | Lat/Lon [94] | LAT/LON [90] | tier |
|---|---|---|---|---|---|---|---|---|
| 4 | Rock-It 4 | 9.15 Rivet City, Bridge Tower, third-floor armory | Shelf inside | Door locked Very Hard; disable the Private Jones robot and kill the turret without alerting Rivet City security | No | 18/-17 | 18/17 | progression |
| 8 | Bottlecap mine 4 | 8.03 Megaton, Craterside Supply | Reward from Moira Brown for The Wasteland Survival Guide (FAQ, Super Cheats, gamepressure); GamerGuides says buy it from her | Quest completion | Quest-bound; not stated further | -01/-06 | -01/-06 | none |

_source: P2-research 2026-12-09, refs p2:88,89,90,93,94 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Contradicted across sources -- see notes]

**Rows with two or more publications -- can be lost** (2 rows)

| # | Weapon and copy | Zone id, place, building or interior | Container or holder | Access and conditions | Missable? latest safe point | Lat/Lon [94] | LAT/LON [90] | tier |
|---|---|---|---|---|---|---|---|---|
| 10 | Dart gun 2 | 3.10 Temple of the Union (reward usually given at the Lincoln Memorial, 17.01) | Reward from Hannibal Hamlin for Head of State, for bringing a Lincoln Memorial picture and clearing the slavers | Resolve the quest the good way | Yes, quest-bound. Latest safe point: before resolving Head of State | 13/15 | 13/15 | progression |
| 12 | Deathclaw gauntlet 1 | 0.13 Wounded Deathclaw random encounter (Super Cheats code EXP-1.16) | On the dead Wasteland settler ("Wastelander") that a deathclaw stands over | Random encounter, fight or sneak | Yes, random; not guaranteed in a playthrough | N/A | N/A | progression |

_source: P2-research 2026-12-09, refs p2:88,89,90,94 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes_ [Confirmed: 4 sources, 1 language]

**Rows where the sources disagree (see the notes under the table) -- can be lost** (4 rows)

| # | Weapon and copy | Zone id, place, building or interior | Container or holder | Access and conditions | Missable? latest safe point | Lat/Lon [94] | LAT/LON [90] | tier |
|---|---|---|---|---|---|---|---|---|
| 3 | Rock-It 3 | 8.01 Vault 101 | Behind the framed Bible verse plaque (Revelation 21:6) in the player's home; gamepressure says "hidden stash in the clinic" | Locked at Average; reachable only once Trouble on the Homefront has started (vault re-entry window) | Yes. Latest safe point: before completing Trouble on the Homefront | -04/-04 | -04/-04 | progression |
| 14 | Deathclaw gauntlet 3 | 9.15 Rivet City, market | Reward from Bannon after the freeform quest the FAQ and Super Cheats call Council Seat (GamerGuides: find the holotape under Seagrave Holmes' bed, do not give Bannon away, report to Commander Danvers, return to Bannon) | Quest-bound; sneak into Holmes' room | Yes, quest-bound. Latest safe point: before the final conversation with Bannon | 18/-17 | 18/17 | progression |
| 19 | Railway rifle 2 | 9.15 Rivet City, midship deck, Capital Preservation Society | Reward from Abraham Washington for Stealing Independence (haggle for the reward; GamerGuides names him "Abraham Lincoln", a slip) | Bring back the Declaration of Independence | Yes, reward-bound. Latest safe point: before taking the reward | 18/-17 | 18/17 | progression |
| 23 | Shishkebab 3 | 5.05 Meresti trainyard | Reward from Vance for Blood Ties, if you convince Ian West to leave the Family | Quest completion | Yes, quest-bound. Latest safe point: before the Blood Ties resolution | -01/07 | -01/07 (the FAQ's -01/-11 is wrong) | progression |

_source: P2-research 2026-12-09, refs p2:88,90,91,92,93,94 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes_ [Contradicted across sources -- see notes]

Rivet City longitude: the FAQ prints 18/-17 for Rivet City (and 13/-17 for Jefferson Memorial, 08/-14 for the Citadel); Super Cheats prints LAT 18, LON 17. One of the two has a sign error. The FAQ's value puts Rivet City 5 latitude ticks from the Jefferson Memorial (13/-17); Super Cheats' value puts it 4 longitude ticks from the Temple of the Union (13/15 in both sources). Unverified: that the FAQ is right.
_source: P2-research 2026-12-09, refs p2:90,94 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Hypothesis -- unverified]

Meresti trainyard longitude: FAQ 07 (matching its Agatha's house 01/08 and Vance's items at -01/07); Super Cheats -11. Unverified: that Super Cheats has a typo.
_source: P2-research 2026-12-09, refs p2:90,94 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Hypothesis -- unverified]

Vault 101 copy: GamerGuides, Super Cheats and the FAQ say the Bible verse plaque; gamepressure says "hidden stash in the clinic" (Vault 101 has a clinic). Treated as a wording error in one source.
_source: P2-research 2026-12-09, refs p2:88,90,93,94 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Hypothesis -- unverified]

Moira's Bottlecap mine: GamerGuides says buy; FAQ, Super Cheats, gamepressure say reward of The Wasteland Survival Guide. All four agree that Moira sells the Rock-It copy.
_source: P2-research 2026-12-09, refs p2:88,89,90,94 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none · entity: moira-brown · entity-status: friendly_ [Confirmed: 4 sources, 1 language]
> see npcs/moira-brown.md for full summary

Deathclaw gauntlet Rivet City quest: FAQ and Super Cheats name a freeform quest "Council Seat"; GamerGuides describes it as Bannon's side quest without a name; gamepressure "solving Bannon's problem". Same copy.
_source: P2-research 2026-12-09, refs p2:88,90,92,94 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Confirmed: 4 sources, 1 language]

Gaps: no video, Reddit or non-English page read (gamepressure is a Polish publisher but the page read is the English edition); Fandom per-weapon schematic pages not read; wandering-trader copies have no fixed coordinates by nature; the Wounded Deathclaw encounter zone id differs between sources (FAQ 0.13, Super Cheats EXP-1.16) and the FAQ's own coordinates for it are N/A. [location inventory incomplete] for coordinates only: the four random-encounter or traveling-trader entries (rows 1, 12, 15, 21) and the Museum of History row (20) have no coordinates in any source; every copy has a container-level location.

## Workbenches, components and sellers

Source: the wiki's Workbench and Crafting pages (entries 12 and 11 in `sources/p4_references.md`; one publication; SuperCheats' custom-weapon pages were named in its index and not opened). The Workbench page states workbenches "are used to create custom weapons, with those found in the Wasteland also allowing the crafting of additional items and the recycling and conversion of Energy Weapons ammunition"; "a schematic of the weapon or explosive one is trying to create is required, in addition to whatever items are required for its production". Whether any other station can build schematics is not stated. Access conditions are not stated per place except where the table notes one; "unknown" means the page says nothing. The page states no count: 39 base-game place entries are listed below (41 benches, since two entries hold two benches each).
_source: P4-research 2026-12-16, refs p4:11,12 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| # | Place | Building or room as the page words it | Access note from the page | tier |
|---|---|---|---|---|
| 1 | Megaton house / Tenpenny Tower suite | in the house or suite | after buying the My First Workbench item from Moira Brown (Megaton) or Lydia Montenegro (Tenpenny); owned, purchased | none |
| 2 | Anchorage Memorial facility | second floor, against the south wall | unknown | none |
| 3 | Arlington Cemetery | basement of Arlington House | unknown | none |
| 4 | Northwest of the Arlington Library | top floor of a destroyed raider-occupied building | raider-occupied | none |
| 5 | Talon Company recon camp, southeast of Arlington Library | basement | unknown | none |
| 6 | Bethesda ruins | 3rd floor of Bethesda East building | unknown | none |
| 7 | Canterbury Commons | Dominic and Machete's house | unknown | none |
| 8 | Evergreen Mills bazaar | Smiling Jack's store, northeast alcove | unknown | none |
| 9 | Evergreen Mills foundry | southeast room, upper level | unknown | none |
| 10 | Evergreen Mills northern shack | first floor, backroom | unknown | none |
| 11 | Falls Church metro | Franklin Metro utility room | unknown | none |
| 12 | Fort Independence | lower level, all the way down, left door in the hall | unknown | progression |
| 13 | Greener Pastures disposal site | south wall of the office building | unknown | none |
| 14 | Hamilton's hideaway | east room | unknown | none |
| 15 | Jalbert Brothers waste disposal | just inside the door of the northeast office | unknown | none |
| 16 | Jocko's Pop & Gas stop (northwest of Tenpenny Tower) | the shack | unknown | none |
| 17 | Jury Street Metro station | inside, protected by three raiders | raider-occupied | none |
| 18 | Little Lamplight | the great chamber | unknown | none |
| 19 | Megaton | inside Craterside Supply | unknown | none |
| 20 | Meresti Metro station | the Family's hideout | unknown | progression |
| 21 | MDPL-13 power station | substation shack | unknown | none |
| 22 | MDPL-16 power station | substation shack | unknown | none |
| 23 | MDPL-21 power station | substation garage | unknown | none |
| 24 | National Guard depot | one level below the entrance, by a desk; a second on the entrance level, past the stairs, stay left around the hole | two benches | progression |
| 25 | Old Olney | the sewer | unknown | none |
| 26 | Paradise Falls | inside Lock and Load, left side on entry | unknown | none |
| 27 | Red Racer factory | bottom floor of the big central room | unknown | none |
| 28 | Rivet City | in the market, and another in the Capitol Preservation Society | two benches | none |
| 29 | Rivet City bow | where Pinkerton is, second floor | unknown | none |
| 30 | RobCo facility | southeast area of the factory floor | unknown | none |
| 31 | Robot repair center | Mechanist's lair | unknown | progression |
| 32 | West of Rockbreaker's Last Gas | the sniper's shack on top of the hill | unknown | none |
| 33 | West of SatCom Array NN-03d | the destroyed corrugated steel shack that is the Outcasts' outpost | unknown | progression |
| 34 | SatCom Array NW-05a | upper levels of the facility | unknown | none |
| 35 | Taft Tunnel (Jefferson Memorial to the Citadel) | side passage | area radioactive | late-game |
| 36 | Tepid sewers | room in the northeast part | unknown | none |
| 37 | The Citadel laboratory | wall in the Smithy's room | Citadel reached after The Waters of Life | progression |
| 38 | Underworld | Underworld Outfitters (Tulip), main concourse of the Museum of History | unknown | none |
| 39 | VAPL-58 power station | the power substation (building) | unknown | none |

_source: P4-research 2026-12-16, refs p4:12,9 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:community-wiki]

The Anchorage Memorial row is a Capital Wasteland location (the unique Tenderizer is found there), not the Operation: Anchorage simulation. Zone files in `nav/` hold the zones these places sit in; the table here is the crafting home and is not duplicated there.
_source: P4-research 2026-12-16, refs p4:12,6 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Add-on workbenches (names only, not researched): Jury Street Metro (Hank's Electrical Supply) and the Mobile base crawler.
_source: P4-research 2026-12-16, refs p4:12 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

The Chinese intelligence bunker under the aviary, the Trapper's shack cellar, St. Aubin Medical Facility and Haley's Hardware.
_source: P4-research 2026-12-16, refs p4:12 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

The Pitt underground.
_source: P4-research 2026-12-16, refs p4:12 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

The Mothership Zeta bridge captain's quarters and engineering core.
_source: P4-research 2026-12-16, refs p4:12 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Junk components, per schematic (28 entries, 7 x 4; the crafting page's list agrees with the table above): Bottlecap mine: bottle cap (x10), Cherry bomb, Lunchbox, Sensor module. Dart gun: Paint gun, Radscorpion poison gland, Surgical tubing, Toy car. Deathclaw gauntlet: Deathclaw hand, Leather belt, Medical brace, Wonderglue. Nuka-grenade: Abraxo cleaner, Nuka-Cola Quantum, Tin can, Turpentine. Railway rifle: Crutch, Fission battery, Pressure cooker, Steam gauge assembly. Rock-It Launcher: Conductor, Firehose nozzle, Leaf blower, Vacuum cleaner. Shishkebab: Lawn mower blade, Motorcycle gas tank, Motorcycle handbrake, Pilot light. Where they lie is in the next table; Crazy Wolfgang's caravan is the "Junk" trader (`items/merchants.md`). The weapon stats and built condition are in `items/weapons.md`; sellers are in `items/merchants.md` and agree with the list above (no seller conflict). The wiki's crafting page repeats the 75%, 100% and 125% build-condition rule held above; the game files hold the same three steps, so the 2008 FAQ's 50% for one copy is wrong.
_source: P4-research 2026-12-16, refs p4:11,7 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none · achievement: weaponsmith · achievement-hidden: unknown · trigger_type: collection_ [Single source -- verify · class:community-wiki]

Where the junk parts lie. The number is how many lie loose in the base game; the places hold several at once. If you want one stop, take the Franklin Metro utility: it has eleven of these parts.

| Part | Loose copies | Good places | tier |
|---|---|---|---|
| Abraxo cleaner | 430 | Gold Ribbon Grocers; Meresti Metro station | none |
| Tin can | 3623 | everywhere; Museum station has the most | none |
| Turpentine | 373 | Franklin Metro utility; L.O.B. Enterprises | none |
| Cherry bomb | 112 | Roosevelt Academy; Warrington station | none |
| Lunchbox | 120 | Vault-Tec headquarters, administration; Franklin Metro utility | none |
| Sensor module | 122 | Franklin Metro utility; Robot repair center | none |
| Paint gun | 104 | Franklin Metro utility; Warrington station | none |
| Surgical tubing | 113 | Our Lady of Hope Hospital; Anchorage Memorial | none |
| Toy car | 119 | National Guard Depot | none |
| Leather belt | 101 | Our Lady of Hope Hospital; Anchorage Memorial | none |
| Medical brace | 108 | Our Lady of Hope Hospital | none |
| Wonderglue | 125 | Franklin Metro utility; Jury Street tunnels | none |
| Crutch | 113 | Our Lady of Hope Hospital; Anchorage Memorial | none |
| Fission battery | 151 | Franklin Metro utility; Broken Bow | none |
| Pressure cooker | 106 | Warrington station; Yao guai tunnels | none |
| Steam gauge assembly | 117 | Franklin Metro utility; Tenleytown/Friendship station | none |
| Conductor | 145 | Franklin Metro utility; Broken Bow | none |
| Firehose nozzle | 32 | Franklin Metro utility; Mama Dolce's | none |
| Leaf blower | 88 | the houses in Minefield; Franklin Metro utility | none |
| Vacuum cleaner | 102 | Vault 108; L.O.B. Enterprises, archives | none |
| Lawn mower blade | 63 | Hubris Comics | none |
| Motorcycle gas tank | 93 | the Scrapyard; raider camps | none |
| Motorcycle handbrake | 105 | raider camps | none |
| Pilot light | 69 | Broken Bow; Robot repair center | none |

_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Single source -- verify · class:datamining]

Two parts hardly lie around at all: radscorpion poison glands and deathclaw hands come off the dead creatures. Nuka-Cola Quantum has its own list in `items/collectibles.md`.
_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Single source -- verify · class:datamining]
