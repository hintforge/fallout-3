# Nav -- z06 Eastern Hills and D.C. Outskirts

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-15
**research_run:** P2 2026-12-09 (resumed 2026-12-15; sources are StrategyWiki zone pages, a 2008 text FAQ and the Fallout wiki key table; gate order is thin where the pages are stubs) [location inventory incomplete]

**Type:** polygon (open-world region)
**Linear?:** no (open region; an order is given only where a Sequential gates entry says so)
**Chapter:** side content (National Guard Depot, Vault 108, Bethesda Ruins)

Edges named here are place-to-place pairs. The cross-zone graph and the main-quest edges are in `architecture.md`; edges first written at P2 are in its second edge table. Locks and keys for this zone are rows of the Locks and Keys tables in `architecture.md` (row numbers are listed at the bottom of this file).

## Places

Places: 6.01 AntAgonizer's Lair; 6.02 Canterbury Commons; 6.03 Scrapyard; 6.04 Wheaton Armory; 6.05 Corvega Factory; 6.06 Vault 108; 6.07 Bethesda Ruins; 6.08 Chryslus Building; 6.09 Rock Creek Caverns; 6.10 Friendship Heights Metro Station; 6.11 National Guard Depot; secondary 6.G, 6.P, 6.AA, E6.07 (Enclave camp on a bridge). (The brief's earlier-phase note puts Vault 108 at 6.06, Bethesda Ruins at 6.07 and the Depot at 6.11, consistent.)
_source: P2-research 2026-12-09, refs p2:94 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

## Entry and exit edges

Edges: (Canterbury Commons, AntAgonizer's Lair) optional (The Superhuman Gambit); (Friendship Heights Metro Station, Tenleytown/Friendship Station) fast-travel / story-gate to the interior zone 10.
_source: P2-research 2026-12-09, refs p2:132,149 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

Dogmeat is first met at the Scrapyard (6.03); Contract Killer ears are traded there.
_source: P2-research 2026-12-09, refs p2:132 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: dogmeat · entity-status: party_ [Contradicted across sources -- see notes]
> see npcs/dogmeat.md for full summary

## Sequential gates

Gates (National Guard Depot, in order): (1) robot sentries patrol the outside; (2) the armory door is locked "Very Hard" but "activated elsewhere" (cannot be picked); (3) go through the offices, then a second level, and out to the 2nd/3rd floor; (4) the switch beside the desk (named floor feature) opens the armory; (5) the Bunker Access Terminal inside needs the Keller code (4, 5, 6, 7). Bethesda Ruins: Safe key from the raider leader (Offices East); Chryslus Building master key from a leveled super mutant; AntAgonizer's lair: the sewer grate needs the AntAgonizer Lair key.
_source: P2-research 2026-12-09, refs p2:73,75,132,156 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 3 · category: easter-egg · spoiler: progression_ [Confirmed: 3 sources, 1 language]

## Map data: printed coordinates

Pairs are the 2008 FAQ's `Lat/Lon` (first number runs west to east, second south to north; system in `architecture.md`, Map data). `GP` is gamepressure's sector number. Fast travel to a place needs it to be discovered first.

| Id | Place | Lat/Lon | GP | Fast-travel unlock; special | tier |
|---|---|---|---|---|---|
| 6.01 | AntAgonizer's Lair | 17/12 | 6 | discovery | progression |
| 6.02 | Canterbury Commons | 18/11 | 6 | discovery | none |
| 6.06 | Vault 108 | 18/06 | 6 | discovery | none |
| 6.07 | Bethesda Ruins | 05/03 | 6 | discovery | none |
| 6.11 | National Guard Depot | 18/-03 | 10 (sic) | discovery | none |
| G; P; AA | Radio Mast Yankee Bravo; jackknifed truck under monorail; Super Mutant Bonfire | 16/07; 16/02; 11/-03 | not listed | unmarked | none |

_source: P2-research 2026-12-09, refs p2:94 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:editorial-en]

## Rest, saving and fast travel

Saving works anywhere (no save rooms); the general rules are in `architecture.md`, Support Topology.

| Zone | Rest/bed places read | Fast-travel notes | Gaps | tier |
|---|---|---|---|---|
| z06 | none named | normal | beds | none |

_source: P2-research 2026-12-09, refs p2:132 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Entry tips

Not written: the sources read for this zone are place lists and short notes, and no source gives a feature-anchored arrival route. [location inventory incomplete]

## Locks and keys in this zone

Rows in `architecture.md` (Locks and Keys): A30, A31, A32, A33, A34, B11 (A = item- or condition-keyed table, B = skill-gated table).

## Sources

- https://fallout.fandom.com/wiki/Keller_family_transcript
- https://www.gamerguides.com/fallout-3/guide/fallout-3-walkthrough/unfinished-business/national-guard-armory
- https://www.gamerevolution.com/guides/42324-fallout-3-skillequipmentcollectible-guide-2
- https://strategywiki.org/wiki/Fallout_3/Zone_6_Eastern_Hills_and_D.C._Outskirts
- https://www.uhs-hints.com/uhsweb/hints/fallout3/1026
- https://fallout.fandom.com/wiki/Fallout_3_keys

Reference numbers resolve in `sources/p2_references.md`.
