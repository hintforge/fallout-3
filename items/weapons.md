# Fallout 3 -- Weapons (unique and named)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P2 2026-12-09 (resumed 2026-12-15; 39 base-game unique and named weapons at container level, with printed coordinates; rewrites the P1 list, which counted 43 because it mixed DLC rows); P4 2026-12-16 (general weapon stat tables by class, unique-weapon stats, add-on names; source numbers resolve in `sources/p4_references.md`)

Unique weapons ('weapons of which only one exists in the game world'): found in specific places, carried by named characters, or given as quest rewards. The base-game count is 39 (Fallout wiki list minus the 28 add-on rows), not the 43 an earlier tally gave; the four extra rows were add-on weapons (Fertilizer shovel, The Dismemberer, Toy knife, Electro-Suppressor) and are in `items/dlc_unique_gear.md`. The general weapon list by skill class (stats, damage, ammunition) was researched at P4 and sits below the unique-weapon location tables; the P4 stats for the 39 are in the table "Unique weapons: stats", keyed by the same names. [category totals incomplete]

**Confirmed base-game count: 39 unique and named weapons on the Fallout wiki list; 37 of them are also in an independent 2008 text FAQ; the other 2 are quest-bound items (Repellent stick, Slasher knife). An earlier tally of 43 is not reproduced.**
_source: P2-research 2026-12-09, refs p2:87,94 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Contradicted across sources -- see notes]

How the count was reached. The wiki page "Fallout 3 unique weapons" has 67 rows (4 unarmed, 23 melee, 16 small guns, 9 big guns, 15 energy). 28 rows belong to DLC (dropped from this base-game list; the P3 phase lists the add-on weapon rows it could read in `items/dlc_unique_gear.md`, 32 named rows of which Electro-Suppressor appears under both Broken Steel and Zeta, and some, such as the Tesla cannon, are not unique weapons, so the two counts are not reconciled). 67 minus 28 leaves 39 base-game rows: 3 unarmed, 13 melee, 11 small guns, 5 big guns, 7 energy. The 2008 FAQ (published before the first add-on) tags 36 items "Weapon" plus Sydney's SMG as "Other" = 37 base weapons; exactly the wiki's 39 minus Repellent stick and Slasher knife, which the FAQ does not list. The 37 names match one for one (FAQ spelling variants: "Ant's Stink Knife" = Ant's Sting, "Protection's Gaze" = Protectron's Gaze, "Colonel Autum's" = Colonel Autumn's). Caveat: the wiki page mixes DLC and base rows in one list with no DLC column, and carries no "base game" tag except on the Colonel Autumn laser pistol row.
_source: P2-research 2026-12-09, refs p2:87,94 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Confirmed: 2 sources, 1 language]

Coordinates. Only the FAQ gives them: "Lat/Lon" read off the Pip-Boy world map, which the FAQ describes as 51 ticks per axis, Latitude -30 to 20 and Longitude -20 to 30. Zone ids ("2.08") are the same Prima style zone.sub ids used in the zone list above. 28 of 39 rows have Lat/Lon; 9 are "N/A" in the source (random encounters, the Metro, zones 16 to 19, and the Museum of History/National Archives interiors); the Repellent stick and Slasher knife are not in the FAQ. Format below is Lat/Lon as printed. Miss Launcher is printed "-03-13" (missing slash; read as -03/-13).
_source: P2-research 2026-12-09, refs p2:94 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Hypothesis -- unverified]

**Rows with two or more publications** (23 rows)

| # | Weapon (variant of) | Zone id, area, named building or interior | Holder or container | Access conditions | Missable? latest safe point | Lat/Lon [94] | tier |
|---|---|---|---|---|---|---|---|
| 1 | Fisto! (power fist) | 2.09 MDPL-13 power station, northwest of Minefield; upper area of the derelict plant, foreman's office | Desk next to a computer | none stated (wiki says "found next to a computer on a desk"; FAQ says "foreman's office") | No (world pickup) | 02/17 | none |
| 3 | The Shocker (power fist) | U19 Flooded Metro (Linking Underground), end of the flooded section west of Arlington Library, opposite a large traffic pile-up | Storage chamber at the end (FAQ: "trap-filled storage chamber"); comes with holotaped instructions | trap-filled chamber; no lock stated | No | N/A | none |
| 5 | Board of Education (nail board) | 2.04 Clifftop shacks, inside the smaller of two sheds | In the hand of a skeleton under the bed (FAQ: next to a nightstand, skeleton arm outstretched) | none stated | No | 00/26 | none |
| 7 | Fawkes' super sledge (super sledge) | 4.06 Vault 87 | Carried by Fawkes; ask him to trade while he leads you to the G.E.C.K. | Fawkes must be met in Vault 87 (story point) | Not stated | -28/06 | story |
| 8 | Highwayman's Friend (tire iron) | 6.02 Canterbury Commons, Dominic and Machete's house | Shelf in a back room (wiki) / "in the garage" (FAQ) | none stated | No | 18/11 | none |
| 9 | Jack (ripper) | 1.07 Deathclaw Sanctuary, southern area of the cave | On the body of the second dead Enclave officer (FAQ: "dead Enclave Soldier"); appears after The Waters of Life | main quest The Waters of Life must be finished | No | -22/20 | story |
| 10 | Occam's Razor (combat knife) | 4.11 Fort Bannister, Talon Company base | Taken from Commander Jabsco | kill or loot Jabsco | No | -18/-01 | progression |
| 14 | The Break (pool cue) | 2.08 Paradise Falls, centre of the compound, next to the roasting brahmin near the entrance to Eulogy's pad | On a pool table | enter Paradise Falls | No | -09/16 | none |
| 16 | Vampire's Edge (Chinese officer's sword) | 5.05 Meresti Metro station / Meresti trainyard, Vance's room | Locked sword cabinet (Hard) | Hard lock; FAQ ties it to quest Blood Ties | Not stated | -01/07 | progression |
| 19 | Lincoln's repeater (lever-action rifle) | 17.07 Museum of History, Offices (from Lower Halls via the office stairs), big room with a turret, upstairs through a wall hole | Display case beside a dead raider (FAQ: rear archives area, display case) | prison door locked at "Very Easy" (no Lockpick skill needed) | No | N/A | progression |
| 21 | Reservist's rifle (sniper rifle) | 1.08 Dickerson Tabernacle Chapel | Carried by the Drifter | kill or loot the Drifter | No | -19/19 | progression |
| 23 | The Kneecapper (sawed-off shotgun) | 7.05 Girdershade | Carried by Ronald Laren | kill Laren or take it from his body | No | -26/-11 | progression |
| 24 | The Terrible Shotgun (combat shotgun) | 7.04 Evergreen Mills, bazaar | Carried by Smiling Jack, the raider merchant | Evergreen Mills is raider-held | No | -18/-07 | progression |
| 25 | Victory rifle (sniper rifle) | 4.E abandoned sniper shack on a hill west of (wiki) or north of (FAQ) Rockbreaker's Last Gas | Locker, Very Hard lock | Very Hard lock | No | -23/08 | none |
| 27 | Zhu-Rong v418 Chinese pistol (Chinese pistol) | 19.06 L.O.B. Enterprises, East Wing, CEO's office | Case on the CEO's desk (key for the case inside the desk); the office door is Very Hard | Very Hard door lock plus case key | No | N/A | none |
| 29 | Burnmaster (flamer) | U17.B Franklin Metro utility beneath Falls Church/Mason District Metro, end of a hallway of radioactive barrels | Irradiated gutted subway car (FAQ) | swim a flooded tunnel section (wiki) | No | N/A | none |
| 30 | Experimental MIRV (Fat Man) | 6.11 National Guard Depot, armory bunker | On a table with Mini-Nukes | Unmarked quest Keller Family Refuge completed (wiki); armory door codes (Keller transcripts, recorded elsewhere in this guide) | Not stated | 18/-03 | progression |
| 31 | Miss Launcher (missile launcher) | 8.04 Fort Independence, lower levels, weapons storage room (FAQ: small southwest room adjacent to the high galley area) | Storage room | none stated | No | -03-13 as printed | none |
| 32 | Vengeance (Gatling laser) | 1.07 Deathclaw Sanctuary, southeast corner, in or near a blood pool beside Broadcast tower KB5 (FAQ: innermost chamber, blood grotto) | Floor | deathclaw cave | No | -22/20 | progression |
| 34 | Colonel Autumn's laser pistol, base-game version | 9.14 Jefferson Memorial Rotunda, Take it Back! | Autumn | final quest, point of no return | No (last fight) | 13/-17 | story |
| 36 | Mesmetron (unique) | 2.08 Paradise Falls | From Grouse for the quest Strictly Business, or kill Grouse | quest or hostile | Not stated | -09/16 | progression |
| 38 | Smuggler's End (laser pistol) | 9.11 The Citadel, B-ring | Elder Lyons' safe, Very Hard lock | Very Hard lock; Lyons' quarters | No | 08/-14 | progression |
| 39 | Wazer Wifle (laser rifle) | 4.08 Little Lamplight | Biwwy: buy it, or use the Child at Heart perk (FAQ: freeform quest Biwwy's Wazer Wifle) | Little Lamplight must be entered | Perk or purchase | -26/02 | none |

_source: P2-research 2026-12-09, refs p2:87,94 · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify)** (3 rows)

| # | Weapon (variant of) | Zone id, area, named building or interior | Holder or container | Access conditions | Missable? latest safe point | Lat/Lon [94] | tier |
|---|---|---|---|---|---|---|---|
| 2 | Plunkett's Valid Points (spiked knuckles) | 16.03 Arlington House, Arlington Cemetery | Carried by Junders Plunkett | Lawbringer perk required to get it (wiki) | Perk-gated: not obtainable without Lawbringer; no timer stated | N/A | progression |
| 11 | Repellent stick (unique club) | 8.03 Megaton, Craterside Supply, upstairs | From Moira Brown in The Wasteland Survival Guide; Moira sells it if she takes it back; also in a Hard-locked upstairs desk | Keep it only if the optional "use on seven more mole rats" objective is done | No (buyable afterward); picked-up copies may be flagged quest items | not in FAQ (Megaton is -01/-06, derived) | none |
| 26 | Xuanlong assault rifle (Chinese assault rifle) | 5.13 diner near Jury Street Metro station | Body of Prime | Prime does not spawn until the unmarked quest Jiggs' Loot is complete | Gated by a quest; not stated beyond that | -10/-03 | progression |

_source: P2-research 2026-12-09, refs p2:87,94,95 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Single source -- verify · class:community-wiki]

**Rows where the sources disagree (see the notes under the table)** (4 rows)

| # | Weapon (variant of) | Zone id, area, named building or interior | Holder or container | Access conditions | Missable? latest safe point | Lat/Lon [94] | tier |
|---|---|---|---|---|---|---|---|
| 13 | Stabhappy (combat knife) | The Raid Shack, a short distance east of Bethesda ruins (z06) | One fixed raider there | none stated | Unclear | N/A (FAQ zone 0.21 random) | none |
| 15 | The Tenderizer (sledgehammer) | 9.06 Anchorage Memorial, Memorial Service Entrance on the east side; utility room with a broken door, second door past the junction | Utility room | Wiki: repair the door with the door component at Repair 35 or more, or Repair 95 without it. FAQ: "Repair or use Anchorage Stash Key" | No | 10/-07 | none |
| 18 | Colonel Autumn's 10mm pistol (10mm pistol) | Wiki: carried by Autumn during The Waters of Life; FAQ: 9.14 Jefferson Memorial Rotunda during the final attack | Autumn | Autumn lootable only in the base-game finale | Final-quest item; base game ends after Take it Back! | 13/-17 | story |
| 20 | Ol' Painless (hunting rifle) | 3.03 Republic of Dave, Dave's office in the capitol building | Safe next to Dave's chair, needs Dave's special key (pickpocket Dave, quest Election Day, or dialogue in You Gotta Shoot 'Em in the Head) | Dave's special key | Not stated | 19/27 | none |

_source: P2-research 2026-12-09, refs p2:87,94 · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Contradicted across sources -- see notes]

**Rows with two or more publications -- can be lost** (8 rows)

| # | Weapon (variant of) | Zone id, area, named building or interior | Holder or container | Access conditions | Missable? latest safe point | Lat/Lon [94] | tier |
|---|---|---|---|---|---|---|---|
| 4 | Ant's Sting (knife) | 6.01 AntAgonizer's Lair (quest The Superhuman Gambit); the matching costume swap is staged in Canterbury Commons 6.02 | Quest reward | Side with the AntAgonizer and give her the Mechanist's costume | Yes, exclusive with Protectron's Gaze (row 37). Latest safe point: before handing over either costume | 17/12 | progression |
| 6 | Butch's Toothpick (switchblade) | 8.01 Vault 101 | Carried by Butch DeLoria during Trouble on the Homefront (FAQ: on the body of Butch) | Vault 101 is re-enterable only while that side quest runs | Yes, time-limited. Latest safe point: before finishing Trouble on the Homefront (vault re-sealed) | -04/-04 | progression |
| 17 | Blackhawk (scoped .44 Magnum) | 5.06 Agatha's house | Reward from Agatha for Agatha's Song, bringing her a sheet music book | Pick reward dialogue "Yes, anything that you can afford." | Yes, reward-choice at turn-in. Latest safe point: before taking the quest reward | 01/08 | progression |
| 22 | Sydney's 10mm "Ultra" SMG (10mm SMG) | 7.11 National Archives (quest Stealing Independence) | Carried by Sydney | Kill her, let her die, or finish the quest and then give her "A note from Little Moonbeam's father" | Quest-bound; not stated further | N/A (FAQ types it "Other") | progression |
| 28 | Eugene (minigun) | 18.05 Reilly's Rangers compound / Statesman Hotel | Reward of Reilly's Rangers (ask for it), or pick-pocket or kill Brick | Quest reward choice (the other reward is Ranger battle armor) | Reward choice. Latest safe point: before the quest turn-in | N/A | progression |
| 33 | A3-21's plasma rifle (plasma rifle) | 9.15 Rivet City | Reward from Harkness, only in two of the endings of The Replicated Man | quest ending choice | Yes. Latest safe point: before the final conversation with Harkness | 18/-17 | progression |
| 35 | Firelance (alien blaster) | Random encounter "Unidentified Flying Debris"; FAQ zone 0.17 | Falls from the sky after an unknown explosion | once per playthrough | Yes, random; one chance per playthrough | N/A | none |
| 37 | Protectron's Gaze (laser pistol) | 6.02 Canterbury Commons (The Superhuman Gambit) | Reward after giving the AntAgonizer's armor to the Mechanist | Side with the Mechanist | Yes, exclusive with Ant's Sting (row 4) | 18/11 | progression |

_source: P2-research 2026-12-09, refs p2:87,94 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify) -- can be lost** (1 row)

| # | Weapon (variant of) | Zone id, area, named building or interior | Holder or container | Access conditions | Missable? latest safe point | Lat/Lon [94] | tier |
|---|---|---|---|---|---|---|---|
| 12 | Slasher knife (knife) | Tranquility Lane simulation inside Vault 112 (main quest Tranquility Lane), doghouse beside the abandoned house | Doghouse; only if you help Betty kill all residents; the Pint-Sized Slasher mask comes with it | Auto-equipped on receipt; removed from inventory at the end of the quest or on leaving the simulation (quest item) | Not keepable; not a collectible | N/A | story |

_source: P2-research 2026-12-09, refs p2:87,94,96 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story · missable: yes_ [Single source -- verify · class:community-wiki]

Mixed row: Colonel Autumn's laser pistol is listed twice by the wiki (base game, and "if the Broken Steel add-on is installed"); only the base-game row is kept. The Broken Steel row also differs in stats on the Chinese wiki table (the same Form ID, two stat lines) [not read as a source for facts].
_source: P2-research 2026-12-09, refs p2:87 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story · entity: colonel-autumn · entity-status: hostile_ [Single source -- verify · class:community-wiki]
> see npcs/colonel-autumn.md for full summary

Stabhappy (row 13): carried by one named raider at the Raid Shack, a short distance east of the Bethesda ruins; it is not a random drop.
_source: Data/Fallout3.esm (installed game files), P2-research 2026-12-24, refs p2:87,94 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Single source -- verify · class:datamining]

Ol' Painless (row 20): in Dave's safe in the capitol building of the Republic of Dave, which needs Dave's special key; Dave does not carry it. Pickpocketing him for the key is the wiki's first route.
_source: Data/Fallout3.esm (installed game files), P2-research 2026-12-24, refs p2:87,94 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Single source -- verify · class:datamining]

Colonel Autumn's 10mm pistol (row 18): wiki ties it to The Waters of Life; FAQ puts it in the Jefferson Memorial Rotunda in the Take it Back! finale. Not resolved.
_source: P2-research 2026-12-09, refs p2:87,94 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: late-game · entity: colonel-autumn · entity-status: hostile_ [Confirmed: 2 sources, 1 language]
> see npcs/colonel-autumn.md for full summary

The Tenderizer (row 15): wiki gives a door component (Repair 35) or Repair 95; the FAQ says "Repair or use Anchorage Stash Key". The key item name appears only in the FAQ. Not resolved.
_source: P2-research 2026-12-09, refs p2:94 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Single source -- verify · class:editorial-en]

Lock tier "Very Easy": Lincoln's repeater's prison door is rated Very Easy by the wiki, and a Very Easy lock needs no Lockpick skill: the game files store that level as 0, and the wiki's 15 is not in them.
_source: Data/Fallout3.esm (installed game files), P2-research 2026-12-24, refs p2:87 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Single source -- verify · class:datamining]

Repellent stick and Slasher knife are the only two of the 39 that are tied to scripted quests and can be removed: the Slasher knife is taken away when the simulation ends; the Repellent stick may be a locked-in quest item. Both are absent from the 2008 FAQ.
_source: P2-research 2026-12-09, refs p2:94,95,96 · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story · missable: yes_ [Confirmed: 2 sources, 1 language]

Gaps: no per-weapon page from a second non-English publication; no video walkthrough or Reddit thread read for these weapons; coordinates are from one source only and 9 rows have none; Prima's lat/lon table (used for the bobbleheads) was not cross-checked for weapons; the individual Fandom item pages for most weapons (which hold bug and missability notes) were not opened beyond Repellent stick and Slasher knife. [location inventory incomplete] for coordinates and for non-English confirmation only; all 39 base-game weapons have a container-level location.

## General weapon list by skill class

Source: the wiki weapon list (entry 1 in `sources/p4_references.md`; the page says "all information and values are derived directly from the G.E.C.K.") with SuperCheats' weapon page (entry 17) as the second publication, spot-checked on 60+ rows. Columns on the wiki page: Damage, DPS, attacks per second, crit chance multiplier, crit damage, AP cost, damage per AP, spread, ammo, magazine, durability (shots until broken), weight, value (caps), value per weight, Form ID. Rows are split by how the two publications compare: "confirmed" tables are rows where every checked field agrees; "sources disagree" tables name the field that differs (all of them are repeated in "Where the wiki and SuperCheats differ, settled in the game files" below). Ammunition names are the ammunition page's: see `items/ammo.md`.

Damage is the page's base value from the game data, before skill and condition scaling (the V.A.T.S. indicator also shows damage "if the combat skill were at 100"); `(N x 9)`-style entries on shotguns are damage per pellet times pellet count.
_source: P4-research 2026-12-16, refs p4:1,13 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

DPS is the page's own column; how it is computed is not stated. Value is the base caps value; the actual buy or sell price scales with Barter (`items/merchants.md`). Durability is the page's "shots until broken"; the item-health value for weapons is not on any page read.
_source: P4-research 2026-12-16, refs p4:1,10 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Strength or skill minimum for weapons: none is stated by either page (neither lists a requirement column); that the game has no weapon Strength minimum is unverified.
_source: P4-research 2026-12-16, refs p4:1,17 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

Merchant inventories scale with the player's level, "although certain advanced items such as power armor and plasma weapons will not normally be available". The level at which any single weapon can first appear is unknown (no page states one).
_source: P4-research 2026-12-16, refs p4:7 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

### What repairs what, and from which level shops carry it

A unique weapon is repaired with the ordinary weapon it is a version of. It works the other way round too, so check the list before you confirm: most uniques can be used up as spare parts for a common gun.

| Weapon | Spare parts | tier |
|---|---|---|
| .32 pistol | .32 pistol | none |
| 10mm pistol, silenced 10mm pistol | either of the two | none |
| Chinese pistol | Chinese pistol | none |
| Scoped .44 Magnum | Scoped .44 Magnum | none |
| Hunting rifle, Lincoln's repeater | Hunting rifle | none |
| Assault rifle | Assault rifle (not the Chinese one) | none |
| Chinese assault rifle | Chinese assault rifle | none |
| Sniper rifle | Sniper rifle | none |
| Combat shotgun | Combat shotgun | none |
| Sawed-off shotgun | Sawed-off shotgun | none |
| 10mm submachine gun | 10mm submachine gun | none |
| BB gun | BB gun | none |
| Laser pistol | Laser pistol | none |
| Laser rifle | Laser rifle | none |
| Plasma pistol | Plasma pistol | none |
| Plasma rifle | Plasma rifle | none |
| Gatling laser | Gatling laser | none |
| Alien blaster | Alien blaster, Firelance | none |
| Minigun | Minigun | none |
| Missile launcher | Missile launcher | none |
| Flamer | Flamer | none |
| Fat Man | Fat Man | none |
| Baseball bat, knife, combat knife, lead pipe, nail board, police baton, pool cue, ripper, rolling pin, sledgehammer, super sledge, switchblade, tire iron, Chinese officer's sword | a second one of the same kind | none |
| Brass knuckles, spiked knuckles | either of the two | none |
| Power fist | Power fist | none |
| Dart gun, Railway rifle, Rock-It Launcher, Shishkebab | only another one you built or found | none |
| Deathclaw gauntlet | nothing: only a merchant can repair it | none |

_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Every general weapon seller draws on the same list, so where you shop changes little; your level decides. A weapon can turn up from the level shown, not on every visit.

| From level | Weapons | tier |
|---|---|---|
| 1 | .32 pistol, 10mm pistol, Chinese pistol, BB gun, hunting rifle, sawed-off shotgun, laser pistol, missile launcher, frag grenade, frag mine, baseball bat, brass and spiked knuckles, knife, lead pipe, pool cue, sledgehammer, switchblade, tire iron | none |
| 3 | police baton | none |
| 4 | assault rifle, combat knife | none |
| 5 | silenced 10mm pistol, flamer, pulse grenade, pulse mine | none |
| 6 | 10mm submachine gun, combat shotgun, laser rifle, ripper | none |
| 7 | Scoped .44 Magnum, minigun | none |
| 8 | Chinese assault rifle, power fist | none |
| 9 | sniper rifle | none |

_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Sellers on that list: Moira Brown, Flak and Shrapnel, Seagrave Holmes, Gustavo, Lydia Montenegro, Michael Masters, Karl, Knick Knack, Tulip, Sydney, Pronto, Smiling Jack, Knight Captain Durga, and the caravans of Lucky Harith and Crazy Wolfgang. The wiki's stock column in `items/merchants.md` differs for a few of them; the note under that table says where.
_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:datamining]

No shop stocks plasma weapons, the Gatling laser, the Fat Man, the super sledge, the Chinese officer's sword, the nail board or the rolling pin. Those have to be found.
_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

### Small Guns (13 listed, 13 expected; the schematic-built Dart gun and Railway rifle are in the schematic table)

Format: Name (type) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Spread | Ammo / magazine | Durability (shots) | Wt | Value | Form ID.

| Name (type) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Spread | Ammo / mag | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| .32 pistol (pistol) | 6 | 18 | 3 | x1 | 6 | 20 | 0.5 | .32 caliber / 5 | 556 | 2 | 110 | 0000080A |
| 10mm pistol (pistol) | 9 | 54 | 6 | x1 | 9 | 17 | 0.5 | 10mm round / 12 | 556 | 3 | 225 | 0000434F |
| Silenced 10mm pistol (pistol, silenced) | 8 | 48 | 6 | x2 | 5 | 21 | 0.5 | 10mm round / 12 | 333 | 3 | 250 | 00004350 |
| Chinese pistol (pistol) | 4 | 24 | 6 | x1 | 4 | 17 | 1.0 | 10mm round / 10 | 1250 | 2 | 190 | 00004325 |
| Scoped .44 Magnum (pistol, scoped) | 35 | 78.8 | 2.25 | x2 | 35 | 32 | 0.3 | .44 Magnum round / 6 | 229 | 4 | 300 | 0000434D |
| Assault rifle (rifle) | 8 | 64 | 8 | x0.125 | 8 | 23 | 1.5 | 5.56mm round / 24 | 1250 | 7 | 300 | 0001FFEC |
| BB gun (rifle; the page tags it silenced) | 4 | 3 | 0.8 | x1 | 4 | 28 | 0.5 | BB / 100 | 417 | 2 | 36 | 00004323 |
| Chinese assault rifle (rifle) | 11 | 88 | 8 | x0.125 | 10 | 23 | 1.5 | 5.56mm round / 24 | 1212 | 7 | 500 | 0000080B |
| Hunting rifle (rifle) | 25 | 18.75 | 0.75 | x1 | 25 | 25 | 0.3 | .32 caliber / 5 | 667 | 6 | 150 | 00004333 |
| Sniper rifle (rifle, scoped) | 40 | 42.85 | 1.07 | x5 | 40 | 38 | 0 | .308 caliber / 5 | 83 | 10 | 300 | 00004353 |
| Combat shotgun (shotgun) | 55 (6.1 x 9 pellets) | 82.5 | 1.5 | x1 | 243 (27 x 9) | 27 | 3 | 12 gauge / 12 | 145 | 7 | 200 | 00004327 |
| 10mm SMG (submachine gun) | 7 | 70 | 10 | x0.1 | 7 | 20 | 1.5 | 10mm round / 30 | 1190 | 5 | 330 | 00004321 |

_source: P4-research 2026-12-16, refs p4:1,17 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

The 10mm SMG's crit multiplier is stored as 1 and reads x0.1 on the wiki, which divides it by the ten shots per second; the assault rifles' x0.125 is the same calculation. Every other checked field agrees.
_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Small Guns, one row the two lists print differently: the Sawed-off shotgun weighs 4 and is worth 150 in the game files (the wiki prints 6 and 190).

| Name (type) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Spread | Ammo / mag | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Sawed-off shotgun (shotgun) | 50 (5.6 x 9) | 112.5 | 2.25 | x0 | 0 | 37 | 7 | 12 gauge / 2 | 167 | 4 | 150 | 0000434C |

_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Perk notes (page footers): pistols, submachine guns and sawed-off shotguns are affected by Gunslinger; rifles and the other shotguns by Commando.
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

### Big Guns (5 listed, 5 expected; the Rock-It Launcher is in the schematic table)

Direct fire (3 rows) and area of effect (2 rows). The page's area-of-effect table drops the crit columns; its text says "Area-of-Effect weapons have a Crit % Modifier of 0, which eliminates any chance to critically hit with them".
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

The Heavy incinerator, a Broken Steel weapon row on the same page, is the one exception to that crit-multiplier rule.
_source: P4-research 2026-12-16, refs p4:1 and p3:405 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

| Name (type) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Spread | Ammo / mag | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fat Man (area) | 10 + 1600 | 443.1 | 1.58 | crit 0 | n/a | 65 | 2.0 | Mini nuke / 1 | 167 | 30 | 1000 | 0000432C |
| Missile launcher (area) | 20 + 150 | 36 | 1.6 | crit 0 | n/a | 55 | 0.5 | Missile / 1 | 83 | 20 | 500 | 00004340 |

_source: P4-research 2026-12-16, refs p4:1,17 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Big Guns, the crit fields: the wiki divides the critical multiplier of an automatic weapon by its shots per second, SuperCheats prints the stored one. Stored multiplier: Flamer 4, Gatling laser 1, Minigun 0. The tables here keep the wiki's per-shot figures.

| Name (type) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Spread | Ammo / mag | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Flamer (direct) | 16 + 2 per 5 s | 130 | 8 | x0.5 | 1 + 2 per 5 s | 50 | 0.5 | Flamer fuel / 60 | 208 | 15 | 500 | 0000432D |
| Gatling laser (direct) | 8 | 160 | 20 | x0.05 | 6 | 30 | 0.5 | ECP / 240 | 3125 | 18 | 2000 | 0000432E |
| Minigun (direct) | 5 | 100 | 20 | x0 | 0 | 30 | 2.0 | 5mm round / 240 | 3333 | 18 | 1000 | 0000433F |

_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

### Energy Weapons (5 listed, 5 expected)

Ammunition shorthand on the weapon page: SEC = small energy cell (the ammunition page calls it "Energy cell"; that match is unverified, the weapon lists agree on which weapons use each), MFC = microfusion cell, ECP = electron charge pack. The Alien blaster's Form ID is a base-game record but no page says where it is obtained; it is the base of the unique Firelance. Energy pistols are affected by Gunslinger, energy rifles by Commando.
_source: P4-research 2026-12-16, refs p4:1,5,6 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

The Tesla cannon, a Broken Steel energy rifle row, is the one energy rifle Commando does not affect.
_source: P4-research 2026-12-16, refs p4:1 and p3:405 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

| Name (type) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Spread | Ammo / mag | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Plasma pistol (pistol) | 25 | 75 | 3 | x2 | 25 | 21 | 0.5 | SEC / 16 | 400 | 3 | 360 | 00004343 |
| Laser rifle (rifle) | 23 | 47 | 2.05 | x1.5 | 22 | 17 | 0 | MFC / 24 | 1087 | 8 | 1000 | 00004336 |
| Plasma rifle (rifle) | 45 | 180 | 4.0 | x2 | 44 | 25 | 0.2 | MFC / 12 | 500 | 8 | 1800 | 00004344 |

_source: P4-research 2026-12-16, refs p4:1,17 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

The Plasma rifle's value is 1800 in the game files (1799 on the wiki).
_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Energy Weapons, two rows the lists print differently: the Alien blaster's crit multiplier and damage are x100 / 100, and the Laser pistol weighs 3. The wiki's values are the game's.

| Name (type) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Spread | Ammo / mag | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Alien blaster (pistol) | 100 | 300 | 3 | x100 | 100 | 20 | 0 | Alien power cell / 10 | 125 | 2 | 500 | 00004322 |
| Laser pistol (pistol) | 12 | 72 | 6 | x1.5 | 12 | 17 | 0 | SEC / 30 | 729 | 3 | 320 | 00004335 |

_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

### Melee Weapons (14 expected plus 1 simulation-only row, 15 listed)

Melee damage is doubled in V.A.T.S. (page footer). Columns: Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Durability | Wt | Value | Form ID.
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| Name (class) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|
| Chinese officer's sword (bladed) | 10 | 23.1 | 2.31 | x2 | 15 | 28 | 1000 | 3 | 75 | 0002B3CB |
| Combat knife (bladed) | 7 | 21 | 3 | x3 | 13 | 17 | 1286 | 1 | 50 | 00004326 |
| Knife (bladed) | 4 | 12 | 3 | x1 | 4 | 20 | 500 | 1 | 20 | 00004334 |
| Ripper (bladed) | 30 | 30 | 1.0 | x0 | 0 | 65 | 400 | 6 | 100 | 00004349 |
| Switchblade (bladed) | 5 | 15 | 3 | x2 | 9 | 18 | 400 | 1 | 35 | 000289C3 |
| Baseball bat (blunt) | 9 | 12.9 | 1.4 | x1 | 9 | 25 | 889 | 3 | 55 | 0000421C |
| Lead pipe (blunt) | 9 | 20.8 | 2.3 | x1 | 18 | 24 | 667 | 3 | 75 | 00004337 |
| Nail board (blunt) | 8 | 11.4 | 1.43 | x0 | 0 | 27 | 150 | 4 | 30 | 000A01DD |
| Pool cue (blunt) | 3 | 4.3 | 1.43 | x0 | 0 | 27 | 333 | 1 | 15 | 00004346 |
| Rolling pin (blunt) | 3 | 5.2 | 1.7 | x0 | 8 | 24 | 667 | 1 | 10 | 000B2943 |
| Sledgehammer (blunt) | 20 | 28.6 | 1.43 | x1 | 10 | 38 | 500 | 12 | 130 | 00004351 |
| Super sledge (blunt) | 25 | 35.7 | 1.43 | x1 | 25 | 38 | 600 | 20 | 180 | 00004352 |
| Tire iron (blunt) | 6 | 13.8 | 2.31 | x1 | 6 | 27 | 667 | 3 | 40 | 00004328 |

_source: P4-research 2026-12-16, refs p4:1,17 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Melee, one row the lists print differently: the Police baton is worth 70 in the game files (the wiki prints 25).

| Name (class) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|
| Police baton (blunt) | 4 | 9.2 | 2.3 | x1 | 4 | 25 | 1250 | 2 | 70 | 00004345 |

_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Rolling pin (simulation), a simulation-only row (blunt): Dmg 20, DPS 46, 2.3 att/s, crit x0, crit dmg 0, AP 24, durability 100, weight 2, value 10, Form ID 00029769. The source never names the simulation; the row carries the story tier because it belongs with the Tranquility Lane items.
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

### Unarmed (3 expected plus the bare fist, 4 listed)

The page states its unarmed list "does not incorporate the Unarmed Damage bonus (which is +1 to +6, meaning the +0 in the table below is impossible, and it also does not double in VATS)"; unarmed weapon damage is doubled in V.A.T.S., additional Unarmed Damage is not unless a bare fist is used.
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| Name | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|
| Brass knuckles | 6 | 9.47 | 1.58 | 1 | 6 | 18 | 667 | 1 | 20 | 00004324 |
| Power fist | 20 | 21.82 | 1.09 | 1 | 20 | 28 | 500 | 6 | 100 | 00004347 |

_source: P4-research 2026-12-16, refs p4:1,17 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Bare fist (no item): Dmg 1, crit x1, crit dmg 3, AP 22, durability infinite, weight 0, value 0; DPS and attacks per second unknown; no Form ID given.
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Unarmed, one row the lists print differently: Spiked knuckles' crit damage is 9 (SuperCheats prints 20).

| Name | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Dur | Wt | Value | Form ID |
|---|---|---|---|---|---|---|---|---|---|---|
| Spiked knuckles | 9 | 14.21 | 1.58 | 1 | 9 | 19 | 667 | 1 | 25 | 00004354 |

_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

### Explosives (6 listed, 6 expected)

Mines cannot be used in V.A.T.S. (0% to hit); melee, unarmed and explosives target the whole body in V.A.T.S. Mines and grenades have no ammunition or magazine (one is carried per item).
_source: P4-research 2026-12-16, refs p4:13 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| Name (sub-table) | Dmg | DPS | Rate | AP | Wt | Value | Form ID | Notes |
|---|---|---|---|---|---|---|---|---|
| Frag mine (placed) | 1 + 100 | 47 | 0.47 | 35 | 0.5 | 25 | 0000433C | |
| Plasma mine (placed) | 1 + 150 | 71 | 0.47 | 35 | 0.5 | 50 | 0000433D | |
| Pulse mine (placed) | 1 + 10 | 5.17 | 0.47 | 35 | 0.5 | 40 | 0000433E | +200 to robots |
| Frag grenade (thrown) | 1 + 100 | 65.6 | 0.65 | 24 | 0.5 | 25 | 00004330 | |
| Plasma grenade (thrown) | 1 + 150 | 98.5 | 0.65 | 24 | 0.5 | 50 | 00004332 | |
| Pulse grenade (thrown) | 1 + 10 | 7.17 | 0.65 | 24 | 0.5 | 40 | 00004331 | +200 to robots |

_source: P4-research 2026-12-16, refs p4:1,17 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

### Schematic-built weapons (7 listed, 7 expected)

Components, Form IDs of weapon and schematic, and where the schematics are sold are on the crafting page; the schematic-by-schematic list of copies by location is in `items/materials.md`. Weapon ID / schematic ID: the Railway rifle's weapon ID is 00004348 in both the rifle table and the custom-built table of the page (no conflict).
_source: P4-research 2026-12-16, refs p4:1,11 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| Weapon (skill) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Ammo / mag | Dur | Wt | Value | Weapon ID / schematic ID | Components |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Bottlecap mine (Explosives, placed) | 1 + 500 | 155 | 0.31 | n/a | n/a | 35 | none | 256 | 0.5 | 75 | 0000433A / 000BAFFB | 10 bottle caps, Cherry bomb, Lunchbox, Sensor module |
| Dart gun (Small Guns, pistol, silenced) | 6 + 8 per 8 s (poison) | 44 | 6 (SuperCheats rate 8.33) | x2.5 | 12 | 25 | Dart / 1 | 883 | 3 | 500 | 0000432A / 000BAFFA | Paint gun, Radscorpion poison gland, Surgical tubing, Toy car |
| Deathclaw gauntlet (Unarmed; ignores Damage Resistance) | 20 | 31.58 | 1.58 | 5 | 30 | 26 | none | 600 | 10 | 150 | 0000432B / 000BAFFC | Deathclaw hand, Leather belt, Medical brace, Wonderglue |
| Nuka-grenade (Explosives, thrown) | 1 + 500 + 2 per 5 s | 275 | 0.65 | n/a | n/a | 24 | none | 328 | 0.5 | 50 | 00004342 / 000BAFFD | Abraxo cleaner, Nuka-Cola Quantum, Tin can, Turpentine |
| Railway rifle (Small Guns, rifle) | 30 | 60 | 2.0 | x3 | 30 | 24 | Railway spikes / 8 | 222 | 9 | 200 | 00004348 / 000BAFFE | Crutch, Fission battery, Pressure cooker, Steam gauge assembly |
| Shishkebab (Melee) | 35 + 2 per 5 s | 80.8 | 2.3 | x2 | 24 | 28 | none | 429 | 3 | 200 | 0000434E / 000BB000 | Lawn mower blade, Motorcycle gas tank, Motorcycle handbrake, Pilot light |

_source: P4-research 2026-12-16, refs p4:1,11,17 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Schematic-built, one row the lists print differently: the Rock-It Launcher holds 12 pieces of junk per load ("N/A" on the wiki).

| Weapon (skill) | Dmg | DPS | Att/s | Crit x | Crit dmg | AP | Ammo / mag | Dur | Wt | Value | Weapon ID / schematic ID | Components |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Rock-It Launcher (Big Guns) | 50 | 167 | 3.3 | x1 | 25 | 32 | Junk / 12 | 100 | 8 | 200 | 0000434B / 000BAFFF | Conductor, Firehose nozzle, Leaf blower, Vacuum cleaner |

_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,11,17 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Built condition by schematic count and Repair skill: one copy gives 75% of the player's Repair skill, two copies 100% of Repair, three copies 125% of Repair, but "a weapon cannot be built with a higher starting condition than 100%". The bottlecap mine and the Nuka-grenade are always built at maximum condition; extra copies of those two schematics give one more item per set of components. More than three copies add nothing. The game files hold these three steps, so a 2008 FAQ's 50% for one copy is wrong.
_source: P4-research 2026-12-16, refs p4:11 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

With the Broken Steel add-on the Warmonger perk unlocks all three schematics of every custom weapon (the wiki crafting page's wording; `items/materials.md` and `items/abilities.md` record two publications that say the weapons need no schematics at all and one that says the schematics are added to the inventory, so the effect is worded differently in the sources and stays open).
_source: P4-research 2026-12-16, refs p4:11 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

The seven schematic-built weapons are the set the Weaponsmith achievement counts: Bottlecap mine, Dart gun, Deathclaw gauntlet, Nuka-grenade, Railway rifle, Rock-It Launcher and Shishkebab.
_source: P4-research 2026-12-16, refs p4:11 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: weaponsmith · achievement-hidden: unknown · trigger_type: collection_ [Single source -- verify · class:community-wiki]

### Unique weapons: stats

Stats only, for the 39 base-game unique and named weapons whose locations are in the tables above (no locations here). The wiki's unique-weapon list names base-game and add-on uniques together; a row was kept as base-game when the weapon page's Form ID starts with "00" and its location text is in the Capital Wasteland (3 unarmed, 13 melee, 11 small guns, 5 big guns, 7 energy). The "variant of" column is the base weapon. Tiers in the `tier` column are the tiers of the places and people that hold each weapon in the tables above. Colonel Autumn's laser pistol has two rows (base game and Broken Steel), so the list is 40 lines for 39 weapons.
_source: P4-research 2026-12-16, refs p4:1,6 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Single source -- verify · class:community-wiki]

Unique weapons, confirmed rows (32 rows; every checked field agrees with SuperCheats):

| Name (class) | Variant of | Dmg | DPS | Crit x | Crit dmg | AP | Ammo / mag | Wt | Value | Dur | Difference from base | tier |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Fisto! (unarmed) | Power fist | 25 | 27.27 | 1.5 | 25 | 25 | none | 6 | 100 | 480 | +5 dmg, -3 AP, crit 1.5 vs 1 | none |
| The Shocker (unarmed) | Power fist | 20 (+25 vs robots) | 21.82 (49.09 vs robots) | 1 | 20 | 25 | none | 6 | 150 | 400 | -3 AP, extra damage to robots | none |
| Plunkett's Valid Points (unarmed) | Spiked knuckles | 12 | 18.95 | 2 | 12 | 15 | none | 1 | 30 | 333 | +3 dmg, -4 AP, crit 2 | progression |
| Ant's Sting (melee) | Knife | 4 (+4 per 10 s poison) | 16 | 1 | 4 | 20 | none | 1 | 30 | 1250 | poison, durability 1250 vs 500 | progression |
| Board of Education (melee) | Nail board | 12 | 17.1 | 1 | 12 | 27 | none | 4 | 60 | 250 | +4 dmg, crit x1 vs x0 | none |
| Fawkes' super sledge (melee) | Super sledge | 32 | 45.7 | 1 | 32 | 38 | none | 18 | 300 | 625 | +7 dmg, wt 18 vs 20 | story |
| Highwayman's Friend (melee) | Tire iron | 10 | 23.1 | 1 | 10 | 27 | none | 5 | 75 | 1000 | +4 dmg, wt 5 vs 3 | none |
| Jack (melee) | Ripper | 30 | 30 | 1 | 15 | 65 | none | 6 | 200 | 533 | crit x1 vs x0 | story |
| Occam's Razor (melee) | Combat knife | 10 | 30 | 3 | 13 | 17 | none | 1 | 65 | 1200 | +3 dmg | progression |
| Stabhappy (melee) | Combat knife | 10 | 30 | 4 | 15 | 17 | none | 1 | 65 | 1200 | +3 dmg, crit x4 | none |
| The Break (melee) | Pool cue | 6 | 8.6 | 1 | 6 | 27 | none | 1 | 50 | 667 | +3 dmg, crit x1 vs x0 | none |
| The Tenderizer (melee) | Sledgehammer | 30 | 42.9 | 1 | 15 | 38 | none | 12 | 230 | 500 | +10 dmg | none |
| Colonel Autumn's 10mm pistol (small guns) | 10mm pistol | 13 | 78 | 1 | 13 | 17 | 10mm round / 12 | 3 | 325 | 577 | +4 dmg | story |
| Zhu-Rong v418 Chinese pistol (small guns) | Chinese pistol | 4 (+2 per 5 s fire) | 20 | 2 | 4 | 17 | 10mm round / 10 | 2 | 290 | 1667 | crit x2, 4.5 att/s | none |
| Blackhawk (small guns) | Scoped .44 Magnum | 55 | 123.8 | 2 | 45 | 32 | .44 Magnum round / 6 | 4 | 500 | 218 | +20 dmg | progression |
| Lincoln's repeater (small guns) | Lever-action rifle (an add-on weapon row, not in the base-game list) | 50 | 37.5 | 2 | 50 | 25 | .44 Magnum round / 15 | 5 | 500 | 400 | none (the base weapon is not a base-game row) | progression |
| Ol' Painless (small guns) | Hunting rifle | 30 | 33.75 | 1 | 30 | 23 | .32 caliber / 5 | 6 | 250 | 556 | +5 dmg, spread 0 | none |
| Reservist's rifle (small guns) | Sniper rifle | 40 | 64.28 | 5 | 40 | 32 | .308 caliber / 3 | 10 | 500 | 125 | AP 32 vs 38, mag 3 vs 5 | progression |
| Sydney's 10mm "Ultra" SMG (small guns) | 10mm SMG | 9 | 90 | 0.1 | 9 | 20 | 10mm round / 50 | 5 | 430 | 926 | +2 dmg, mag 50 vs 30 | progression |
| The Kneecapper (small guns) | Sawed-off shotgun | 75 (8.3 x 9) | 140.62 | 0 | 0 | 37 | 12 gauge / 2 | 5 | 350 | 111 | +25 dmg | progression |
| The Terrible Shotgun (small guns) | Combat shotgun | 80 (8.9 x 9) | 120 | 1 | 360 (40 x 9) | 27 | 12 gauge / 12 | 10 | 250 | 146 | +25 dmg | progression |
| Victory rifle (small guns) | Sniper rifle | 40 | 42.85 | 3 | 40 | 38 | .308 caliber / 5 | 10 | 450 | 250 | crit x3 vs x5 | none |
| Xuanlong assault rifle (small guns) | Chinese assault rifle | 12 | 96 | 0.125 | 12 | 23 | 5.56mm round / 36 | 7 | 400 | 1111 | mag 36 vs 24 | progression |
| Burnmaster (big guns) | Flamer | 24 + 2 per 5 s | 194 | 0.5 | 1 + 2 per 5 s | 50 | Flamer fuel / 60 | 15 | 500 | 139 | +8 dmg | none |
| Vengeance (big guns) | Gatling laser | 11 | 220 | 0.05 | 12 | 30 | ECP / 240 | 18 | 2400 | 3030 | +3 dmg | progression |
| Experimental MIRV (big guns) | Fat Man | 80 (10 x 8) + 12800 | 3545 | crit 0 | n/a | 65 | Mini nuke / 8 | 30 | 2500 | 63 | fires 8 mini nukes; spread 13 vs 2 | progression |
| Miss Launcher (big guns) | Missile launcher | 20 + 200 | 47 | crit 0 | n/a | 55 | Missile / 1 | 15 | 400 | 83 | +50 splash dmg, wt 15 vs 20 | none |
| A3-21's plasma rifle (energy) | Plasma rifle | 50 | 200 | 2.5 | 50 | 25 | MFC / 12 | 8 | 2200 | 600 | +5 dmg | progression |
| Mesmetron (energy) | none (unique base) | 1 | 1 | 1 | 0 | 65 | Mesmetron power cell / 5 | 2 | 500 | 2500 | AP 65 | progression |
| Protectron's Gaze (energy) | Laser pistol | 24 (4.9 x 5) | 72 | 1 | 120 (24 x 5) | 17 | SEC / 20 | 3 | 320 | 521 | 5-pellet spread 2.5 | progression |
| Smuggler's End (energy) | Laser pistol | 18 | 108 | 1.5 | 18 | 17 | SEC / 30 | 2 | 450 | 694 | +6 dmg | progression |
| Wazer Wifle (energy) | Laser rifle | 28 | 57.4 | 1.5 | 28 | 17 | MFC / 30 | 8 | 900 | 1552 | +5 dmg, mag 30 vs 24 | none |

_source: P4-research 2026-12-16, refs p4:1,6,17 · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Confirmed: 2 sources, 1 language]

Unique weapons where the wiki and SuperCheats differ (6 rows). The game files settle five, and the table carries their values. SuperCheats is right on two: Butch's Toothpick weighs 1 (the wiki prints 5) and the Repellent stick does 1 damage (the wiki prints 5). The wiki is right on three: Vampire's Edge is worth 100 (SuperCheats prints 400), the Firelance's crit damage and multiplier are 80 / x100 (40 / 3), and Eugene's crit multiplier and crit damage are x0 / 0 (1 / 7). Still open: Colonel Autumn's laser pistol (base-game row), damage 10 / crit 0.08 on the wiki and 12 / 1 on SuperCheats.

| Name (class) | Variant of | Dmg | DPS | Crit x | Crit dmg | AP | Ammo / mag | Wt | Value | Dur | Difference from base | tier |
|---|---|---|---|---|---|---|---|---|---|---|---|---|
| Butch's Toothpick (melee) | Switchblade | 10 | 30 | 2.5 | 13 | 18 | none | 1 | 50 | 300 | +5 dmg | progression |
| Repellent stick (melee) | none (unique base) | 1 | 11.5 | 0 | 0 | 40 | none | 3 | 120 | 2000 | the wiki prints damage 5 | none |
| Vampire's Edge (melee) | Chinese officer's sword | 15 | 34.6 | 3 | 20 | 28 | none | 1 | 100 | 1000 | +5 dmg, crit x3, wt 1 vs 3 | progression |
| Colonel Autumn's laser pistol, base-game row (energy) | Laser pistol | 10 | 120 | 0.08 | 22 | 17 | SEC / 30 | 2 | 420 | 1250 | 12 att/s, low per-hit | story |
| Firelance (energy) | Alien blaster | 80 (+2 per 5 s) | 242 | 100 | 80 | 20 | Alien power cell / 10 | 2 | 750 | 63 | burn, -20 dmg | none |
| Eugene (big guns) | Minigun | 7 | 140 | 0 (1 on SuperCheats) | 0 (7 on SuperCheats) | 30 | 5mm round / 240 | 18 | 1500 | 3571 | +2 dmg | progression |

_source: P4-research 2026-12-16, refs p4:1,6,17 · capture: web_fetch · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Contradicted across sources -- see notes]

Slasher knife (melee, variant of Knife; a Tranquility Lane item): Dmg 50, DPS 115.4, crit x0, crit dmg 0, AP 0, weight 1, value 50, durability 400; 0 AP. One publication.
_source: P4-research 2026-12-16, refs p4:1,6 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: story_ [Single source -- verify · class:community-wiki]

Colonel Autumn's laser pistol, Broken Steel row (same Form ID 000ABBE4; a DLC-aware row on the same page): variant of Laser pistol, Dmg 18, DPS 108, crit x1.5, crit dmg 18, AP 17, ammo SEC / 30, weight 3, value 420, durability 694. One publication.
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Repair compatibility for uniques: common variants can be repaired with unique weapons, which uses the unique up. The full list of partners is under "What repairs what" above.
_source: P4-research 2026-12-16, refs p4:8 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Single source -- verify · class:community-wiki]

### Where the wiki and SuperCheats differ, settled in the game files

The base-game weapon tables above were compared with the installed game's weapon records: damage, weight, value and critical fields. The wiki's figures hold apart from these, which now carry the game's value: Sawed-off shotgun weight 4 and value 150, Police baton value 70, Butch's Toothpick weight 1, Repellent stick damage 1, Rolling pin crit damage 8, Plasma rifle value 1800, Experimental MIRV value 2500, Rock-It Launcher magazine 12. For automatic weapons the wiki prints the critical multiplier per shot (the stored number divided by shots per second). Colonel Autumn's laser pistol was not settled: the game file read holds a version with damage 18 and crit damage 18, which matches neither list.
_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:1,17 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: late-game_ [Single source -- verify · class:datamining]

### Add-on weapon rows seen (names only, not researched)

The wiki weapon page also lists add-on weapons without saying which add-on (names only). The add-on for each name below comes from that add-on's own item list, and from the unique-weapon page lines further down; the names are also in `items/dlc_unique_gear.md`.
_source: P4-research 2026-12-16, refs p4:1,11 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

The Pitt weapons on that list: Infiltrator, Auto axe, Steel saw.
_source: P4-research 2026-12-16, refs p4:1,11 and p3:201 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Point Lookout weapons on that list: Lever-action rifle, Double-barrel shotgun, Bio-gas canister, Axe, Shovel, Toy knife.
_source: P4-research 2026-12-16, refs p4:1,11 and p3:601 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

Mothership Zeta weapons on that list: Alien disintegrator, Drone cannon, Cryo mine, Cryo grenade, Shock baton.
_source: P4-research 2026-12-16, refs p4:1,11 and p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Mothership Zeta weapon on that list: Alien atomizer.
_source: P4-research 2026-12-16, refs p4:1,11 and p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Broken Steel weapons on that list: Heavy incinerator, Tesla cannon, Tri-beam laser rifle.
_source: P4-research 2026-12-16, refs p4:1,11 and p3:405 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Broken Steel weapon on that list: Callahan's Magnum.
_source: P4-research 2026-12-16, refs p4:1,11 and p3:405 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Also on that list: the Electro-Suppressor (Mothership Zeta) and the trench knife schematic (Operation: Anchorage); the game files hold each in that add-on only.
_source: Data/Zeta.esm + Data/Anchorage.esm (installed game files), P4-research 2026-12-24, refs p4:1,11 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel,dlc:mothership-zeta,dlc:operation-anchorage_ [Single source -- verify · class:datamining]

The unique-weapon page places these in add-ons: The Pitt (Man Opener, The Mauler, Metal Blaster, Wild Bill's Sidearm, Perforator, Steel knuckles).
_source: P4-research 2026-12-16, refs p4:6 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Operation: Anchorage (shocksword, Trench knife, Gauss rifle).
_source: P4-research 2026-12-16, refs p4:6 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:operation-anchorage_ [Single source -- verify · class:community-wiki]

Point Lookout (Ritual knife, The Dismemberer, Backwater rifle, Microwave emitter, Fertilizer shovel).
_source: P4-research 2026-12-16, refs p4:6 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

Mothership Zeta (Samurai's sword, Paulson's revolver, Atomic pulverizer, Captain's Sidearm, Destabilizer, MPLX Novasurge, Drone cannon Ex-B).
_source: P4-research 2026-12-16, refs p4:6 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Broken Steel (Precision Gatling laser, Rapid-torch flamer, Slo-burn flamer).
_source: P4-research 2026-12-16, refs p4:6 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

The weapon page's base damages "may change due to special add-on perks" (three are named, one per add-on, in the next lines); the stats above are the base-game record values (the page's only DLC-aware weapon row is a unique laser pistol).
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

The weapon page names the Pitt Fighter perk (The Pitt) among the add-on perks that change base weapon damage.
_source: P4-research 2026-12-16, refs p4:1 and p3:201 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

The weapon page names the Superior Defender perk (Point Lookout) among the add-on perks that change base weapon damage.
_source: P4-research 2026-12-16, refs p4:1 and p3:601 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

The weapon page names the Xenotech Expert perk (Mothership Zeta) among the add-on perks that change base weapon damage.
_source: P4-research 2026-12-16, refs p4:1 and p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Toy knife: a Point Lookout weapon, directly south of Turtledove Detention Camp near a yellow road sign, on a wooden crate behind a long line of bushes, beside a hockey mask. The game files hold it in that add-on only, so it is not a base-game row.
_source: Data/PointLookout.esm (installed game files), P4-research 2026-12-24, refs p4:1,6 and p3:601 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:datamining]

The wiki's cut-content list (not researched, not in the game): .22 pistol, Black Bart's Bane, Breaker, Clover's Cleaver, Curse Breaker, Discharge hammer, Excalibat, Gauss rifle (Beta), Katana, Law Dog, Love Tap, Mirelurk bait grenade, O'Grady's Peacemaker, Pa's Fishing Aid, Signal flare, Smoke grenade, Spanner, Tesla cannon (Beta), Test gun, Wanda; the schematic-built Cryolator was cut from the game.
_source: P4-research 2026-12-16, refs p4:1 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Related weapon rules

> **Cross-system dependency** -- see `dependencies.md` DEP-017.
> **Cross-system dependency** -- see `dependencies.md` DEP-018.
> **Cross-system dependency** -- see `dependencies.md` DEP-019.
> **Cross-system dependency** -- see `dependencies.md` DEP-024.
> **Cross-system dependency** -- see `dependencies.md` DEP-026.

Weapon schematics ("custom weapons") are in `items/materials.md`. Weapon condition and repair rules are in `mechanics.md`; merchants, caravans and discounts in `items/merchants.md`.
