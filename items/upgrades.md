# Fallout 3 -- Upgrades (level cap, XP, SPECIAL changes, stat sources)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**research_run:** P1 2026-12-09 (XP table is derived and single-source; implants not found); P3 2026-12-16 (Broken Steel level cap 30 and the XP table to level 30, section at the end)

Source numbers resolve in `sources/p1_references.md`. Bobblehead and skill-book locations are in `items/collectibles.md`.

## Level cap, XP and skill points (base game)

| Rule | Value |
|---|---|
| Level cap | 20 (30 with Broken Steel; see "Broken Steel: level cap 30 and XP to level 30") |
| Perks | one perk per level |
| Skill points per level | 10 + Intelligence (+3 with Educated) |
| XP to reach level 2 / 3 / 4 | 200 / 550 / 1,050 |
| XP increment | each level adds 150 to the XP step |
| XP at level 20 | 29,450 |
| Hit points | 90 + 20 x EN + 10 x level |

_source: P1-research 2026-12-09, refs 202,207,211,215,221 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

(Level cap 20 is stated by three publications [202][211][221 = Nukapedia family counts once]: two sources. The XP rows rest on GameBanshee alone [211]; at P3 a second publication (Super Cheats, `refs p3:407`) printed a formula that gives the same level-20 total, 29,450: see "Broken Steel: level cap 30 and XP to level 30".)

A closed form XP(n) = (n-1) x (200 + 75 x (n-2)) reproduces 200, 550, 1,050 and 29,450 exactly (model analysis, 2026-12-09). Derived table, XP needed to reach level n: L2 200; L3 550; L4 1,050; L5 1,700; L6 2,500; L7 3,450; L8 4,550; L9 5,800; L10 7,200; L11 8,750; L12 10,450; L13 12,300; L14 14,300; L15 16,450; L16 18,750; L17 21,200; L18 23,800; L19 26,550; L20 29,450. Not checked against the game's settings (the GECK wiki page was blocked).
_source: model analysis 2026-12-09 from GameBanshee [211] · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

XP levers: the Here and Now perk, Swift Learner (+10% XP per rank), and XP from locks, hacking and discoveries.
_source: P1-research 2026-12-09, refs 200,217 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Changing attributes after creation

Yes: the Intense Training perk (+1 per rank, up to 10 ranks), the seven SPECIAL bobbleheads (+1 each, capped at 10), and the quest perks Ant Might (+1 ST) and Ant Sight (+1 PE). A bobblehead picked up at an attribute already at 10 is wasted; GamesRadar advises not starting any stat at 10 for that reason.
_source: P1-research 2026-12-09, refs 200,202,206,215 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Stat sources

> **Cross-system dependency** -- see `dependencies.md` DEP-013.
> **Cross-system dependency** -- see `dependencies.md` DEP-014.

Implants: no implant system for stat gain was found in base Fallout 3: the SPECIAL and skills pages list permanent stat sources as perks, bobbleheads and quest perks only, and a search for Fallout 3 implants returned only Fallout: New Vegas material. (A negative claim checked against two wiki pages and one search; not proven.)
_source: P1-research 2026-12-09, refs 201,202 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

Bobbleheads (20, each permanent; no effect past the cap of 10 / 100): the seven SPECIAL bobbleheads give +1 to their stat; the thirteen skill bobbleheads give +10 to their skill (Barter, Big Guns, Energy Weapons, Explosives, Lockpick, Medicine, Melee Weapons, Repair, Science, Small Guns, Sneak, Speech, Unarmed). Console-added bobbleheads do not go on the stand and do not count for achievements; a bobblehead spawned with `player.placeatme` can be picked up and counts. Locations and missable flags are in `items/collectibles.md`.
_source: P1-research 2026-12-09, refs 206,300,306,308,309 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none · achievement: yes-i-play-with-dolls, vault-tec-ceo · achievement-hidden: unknown, unknown · trigger_type: collection, collection_ [Confirmed: 4 sources, 1 language]

Skill books: +1 skill point each (+2 with Comprehension); the book is consumed on use; a skill already at 100 wastes the book. Two other sources agree on +1/+2 (a Steam GOTY thread by players on the current build and a Nexus GECK thread saying the value is hard-coded through the perk entry point "Adjust Book Skill Points"). The +3 / +4 figure belongs to Fallout: New Vegas per a search summary (not read); no source read gives any other Fallout 3 value, so the brief's "sources disagree on book values" was not reproduced.
_source: P1-research 2026-12-09, refs 201,205,215,322,323 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Confirmed: 4 sources, 1 language]

Skill-book counts per title differ (see `items/collectibles.md`). The skills page says "most skills have 25 books" while the book page lists 23-25 for some and "25-infinity" for two (respawning source): [Contradicted across sources -- see notes]. Whether Steam 1.7.0.4 changed any book value: no source says so.
_source: P1-research 2026-12-09, refs 201,205,301 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: easter-egg · spoiler: none_ [Contradicted across sources -- see notes]

Respawning-book exploit (documented exception): a Big Guns book can be farmed from a raider with a flamer in Bethesda Offices East and a Science book from an ant researcher in the Shalebridge tunnels; each respawns about 73 hours after death. The wiki's shortcut for "maximum skills" is to train skills to 40, because books and the bobblehead give up to about 60 points.
_source: P1-research 2026-12-09, refs 201,205,322 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Confirmed: 2 sources, 1 language]

## Broken Steel: level cap 30 and XP to level 30

> **Cross-system dependency** -- see `dependencies.md` DEP-006.

Level cap: 20 to 30, in force on install. Experience: the formula 25(3L+2)(L-1) (the page text drops the plus sign; its worked example confirms it); the level-30 total is 66,700, which agrees with the modder figure of about 66,000. The formula reproduces the base-game derived table above (level 20 = 29,450).
_source: P3-research 2026-12-16, refs p3:403,405,407 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:editorial-en]

| Level | XP to reach | Level | XP to reach |
|---|---|---|---|
| 20 | 29,450 | 26 | 50,000 |
| 21 | 32,500 | 27 | 53,950 |
| 22 | 35,700 | 28 | 58,050 |
| 23 | 39,050 | 29 | 62,300 |
| 24 | 42,550 | 30 | 66,700 |
| 25 | 46,200 | | |

_source: P3-research 2026-12-16, refs p3:407 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:editorial-en]

Cadence: every worked build in one guide takes a perk at every level from 2 to 30 (a perk at level 21 and each level after); the Broken Steel perks only appear at levels 22, 24, 26, 28 and 30. Skill points: the same guide computes 551 points from 29 level-ups at Intelligence 9, which implies 19 per level, that is 10 plus Intelligence; no other page read states it. Base-game perk-per-level cadence is not re-researched here.
_source: P3-research 2026-12-16, refs p3:401,402,405 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:editorial-en]

The three karma achievements at level 30 (Devil, True Mortal, Messiah) are in `achievements.md`; the level-30 total above is what they need.
_source: P3-research 2026-12-16, refs p3:404,407 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:editorial-en]
