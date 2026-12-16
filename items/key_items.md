# Fallout 3 -- Key items (quest items and the keys that open gates)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**research_run:** P2 2026-12-09 (resumed 2026-12-15; named quest items and special keys with holders and locations)

Lucky 8 ball, the five Keller family transcripts, Ted Strayer's, Dukov's and Dave's special keys and other gate keys, the Soil Stradivarius and the Ink container. The full lock-and-key table is in `nav/architecture.md` (Locks and Keys).

> **Zipper note (role split, kept by design)** -- `items/collectibles.md` carries a one-paragraph P1 summary of the same key items (totals and overview); the per-item holders and locations are owned here. The same lineage appears in both, so count it once.

**Rows with two or more publications** (3 rows)

| Item (Form ID) | Container-level location; how it is obtained | Missable / latest safe point | tier |
|---|---|---|---|
| Keller family transcript 1 of 5 | "Pylon shack": a fenced shelter at the last electric tower, north of the VAPL-58 Power Station (itself south-west of Arefu); bottom shelf of the bookcase; also a mini nuke and a pre-War book there. Does not carry a digit of the code. | No (but see bug note below) | none |
| Keller family transcript 2 of 5 | Hallowed Moors Cemetery, north of Big Town: inside the church, on the podium or lectern just inside the church entrance; super mutants guard it and a captive is inside | No | progression |
| Soil Stradivarius (quest item, value 0) | Vault 92 (3.01, 08 / 27) sound-testing block: a wooden table in the recording studio, the southernmost room there; entry needs the studio computer on the other side of the hallway. Quest: Agatha's Song (give it to Agatha; or sell it to Abraham Washington in Rivet City or Ahzrukhal in Underworld, and optionally recover it afterwards) | Not missable in the sources read; selling it is reversible | progression |

_source: P2-research 2026-12-09, refs p2:72,73,74,79,94 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: progression_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify)** (5 rows)

| Item (Form ID) | Container-level location; how it is obtained | Missable / latest safe point | tier |
|---|---|---|---|
| Ted Strayer's special key (MS14TedsKey; 0002B8DA) | Opens the basement door inside the CO Quarters at Fort Constantine (to the Launch Control Bunker). Held by Ted Strayer in Rivet City; obtain by payment, a Speech threat, or Strength 6 or the Toughness perk; or loot his body | Quest You Gotta Shoot 'Em in the Head; Ted must be alive or dead with key in his inventory | progression |
| Dukov's special key (MS14DukovsKey; 0002B8DB) | Opens a door in the Fort Constantine Launch Control Bunker (leading to bomb storage). Held by Dukov at Dukov's Place, or by Cherry; obtain by payment, by a very hard Speech check, by the Black Widow perk, or through Cherry (take her to Rivet City) | As above | progression |
| Dave's special key (MS14DavesKey; 0002BF5A) | Opens Dave's safe in the Republic of Dave and the door in Fort Constantine bomb storage to the T-51b power armor. Held by Dave (3.03, 19 / 27); obtained through a Speech check ("Wasteland Ambassador") or from his body in Old Olney after the unmarked quest Election Day | Quest-bound | progression |
| Warhead storage key (LDFortCWarheadStorageKEY; 0004CFDA) | On Tara's body at Fort Constantine bomb storage; opens the basement warhead door and both Very Hard locked doors topside | No | progression |
| Paradise Falls box key (PFallsSlavePenKey; 00031748) | Opens the slave pens and the Box at Paradise Falls (2.08, -09 / 16). Held by Eulogy Jones, Forty, the slaver guard in Eulogy's Pad, and also lies on a table in Eulogy's Pad. Quest: Rescue from Paradise | Quest-bound | progression |

_source: P2-research 2026-12-09, refs p2:77,78 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

**Rows where the sources disagree (see the notes under the table)** (3 rows)

| Item (Form ID) | Container-level location; how it is obtained | Missable / latest safe point | tier |
|---|---|---|---|
| Lucky 8 ball (quest item; +1 Luck while carried) | Big Town: given by the healed Timebomb in Red's Clinic after the super mutant attack on Big Town is repelled, in Big Town 5.10, -04 / 03. The Gamer Guides walkthrough says Shorty hands it over after the defence; the wiki and the FAQ say Timebomb. | Quest-bound (Big Trouble in Big Town); dropping it removes the bonus until picked up again; it counts as a permanent stat boost for perk checks | progression |
| Keller family transcript 5 of 5 | Super mutant camp north of the Anchorage Memorial across the river: a semi-truck and a tent; on the table beside the ham radio, with a wasteland captive; the wiki gives north-north-east on and north-north-west on | No | progression |
| What the transcripts open | National Guard Depot (6.11) armory bunker: the "Bunker Access Terminal" asks for a four-digit code; "no hacking". The switch that opens the doors to the armory is on the top level of the depot offices. Reward inside: Experimental MIRV, five mini nukes, a Flamethrower Recipes copy, a Nuka-Cola Quantum, a Glowing One guard | Ludo.guide and Gamer Guides say all five are needed; the wiki says tape 1 carries no digit and only four are needed, or the bunker can be opened by a glitch without tapes.. The order in which the four digits are typed is not given by any page read. `[key: unknown]` for the order | progression |

_source: P2-research 2026-12-09, refs p2:71,72,73,74,75,94,125 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: progression_ [Contradicted across sources -- see notes]

**Rows with two or more publications -- can be lost** (1 row)

| Item (Form ID) | Container-level location; how it is obtained | Missable / latest safe point | tier |
|---|---|---|---|
| Ink container (quest item) | Arlington Public Library, Media Archive: a metal box marked "Restoration Supplies" on a table at the back of the fortified room; quest Stealing Independence (give to Button Gwinnett to make the second Declaration of Independence). Gamer Guides places the "Restoration Supplies" box in the same room, with a turret and a printing press | Cannot be dropped until the quest ends; if Button is killed, karma -100 | progression |

_source: P2-research 2026-12-09, refs p2:80,123 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes_ [Confirmed: 2 sources, 1 language]

**Rows with a single publication (verify) -- can be lost** (1 row)

| Item (Form ID) | Container-level location; how it is obtained | Missable / latest safe point | tier |
|---|---|---|---|
| Keller family transcript 3 of 5 | Grisly Diner (north-east; about one map square north of the Temple of the Union, or two squares east and a little south of the Greener Pastures Disposal Site): outside, at the back, on a metal desk; mines and a ceiling trap in the diner | Bug: tape 3 or 4 sometimes fails to appear on the desk and the quest becomes impossible | progression |

_source: P2-research 2026-12-09, refs p2:72,73,74,75 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: progression · missable: yes_ [Single source -- verify · class:editorial-en]

**Rows that are unverified -- can be lost** (1 row)

| Item (Form ID) | Container-level location; how it is obtained | Missable / latest safe point | tier |
|---|---|---|---|
| Keller family transcript 4 of 5 | "Sniper shack"/Abandoned Shack on a cliff west and a little north of Rockbreaker's Last Gas (not map-marked); reach it by going round the south-west side of the cliff; on the workbench inside (the FAQ lists an Abandoned Shack at 4.E, -23 / 08 "north of the Rockbreaker's Gas Station" holding the Victory Rifle; the same shack also holds a Dean's Electronics copy and a Guns and Bullets copy, see 5.2) | Bug as for tape 3 | progression |

_source: P2-research 2026-12-09, refs p2:72,73,74,94 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: progression · missable: yes_ [Hypothesis -- unverified]

The Keller family code is four digits: transcript 2 carries digit 5, transcript 3 carries digit 7, transcript 4 carries digit 4 and transcript 5 carries digit 6 (so the digits are 4, 5, 6 and 7); no page read gives the order they are typed.
_source: P2-research 2026-12-09, refs p2:71,72,73,74,75,94,125 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: progression_ [Contradicted across sources -- see notes]

Other keys on the wiki's key table that matter for locks (full table: section 3): Front gate key (RDGateKey; Republic of Dave gate), Temple of the Union key and Storeroom key (Hannibal Hamlin and others), Agatha's ammo box key, Anchorage stash key (utility closet shelf at the Anchorage Memorial service entrance, with The Tenderizer), Gun locker key (Museum of Technology, Jiggs' Loot; found in a safe in the museum security office), Weapons cache key (Hamilton's hideaway; carried by Three Dog), Research Dept. safe key (Nuka-Cola plant; carried by Milo), Vault 106 master key (Overseer's Office; found by a terminal in the Lab at the very bottom of the Vault), key to the Tenpenny generator room (Chief Gustavo after the player learns about the basement, or Herbert Dashwood). The page lists about 190 base-game keys in four subtables; only the rows relevant to this phase were read (`[location inventory incomplete]` for the rest).
_source: P2-research 2026-12-09, refs p2:78 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: three-dog · entity-status: friendly_ [Single source -- verify · class:community-wiki]
> see npcs/three-dog.md for full summary

Notes (key items).

Fort Constantine layout: the wiki says the doors to the bomb storage (topside) are both Very Hard locks and the bomb storage basement is reachable by an underground path from the CO Quarters cellar; the cellar door needs Ted Strayer's special key, the bunker door onward needs Dukov's, the door beyond Tara's body needs Dave's. One wiki page says "the Fort Constantine bunker door can be opened only with Ted Strayer's special key" and another page assigns Dukov's key to "a door in Fort Constantine Launch Control Bunker": the two descriptions are consistent when read as two doors in sequence (cellar door, then bunker door).
_source: P2-research 2026-12-09, refs p2:76,77,78 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

The Fort Constantine launch codes are in a small safe in the CO Quarters cellar, beside the Big Guns bobblehead; the launch terminal then reports an error.
_source: P2-research 2026-12-09, refs p2:76 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Single source -- verify · class:community-wiki]

The Fort Constantine launch codes are "00000000" per the wiki.
_source: P2-research 2026-12-09, refs p2:76 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: progression_ [Single source -- verify · class:community-wiki]

Mister Crowley: after you give him all three keys he goes to the fort; the wiki says he can be found there within three days of delivery wearing the T-51b armor. Missable-trigger: killing him in Underworld turns the town hostile.
_source: P2-research 2026-12-09, refs p2:76,77 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression · missable: yes_ [Single source -- verify · class:community-wiki]

**Slice gaps (K1).** No video or Reddit source was reached for these items; non-English: only the German gameswelt page (a tool summary of a page that names Lincoln items, not key items); no non-English key-item page. Container-level locations for the Dukov, Dave and Ted Strayer key holders are the holder NPC's place, not a container (the key is carried). Respawn and bug behaviour of each held key was not checked beyond the notes above.
