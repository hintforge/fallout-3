# Fallout 3 -- Add-on unique weapons and apparel (container level where the sources gave it)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**research_run:** P3 2026-12-16 (one research run, nothing to compare it against; many rows are incomplete: the result named which locations it could not read; refs resolve in `sources/p3_references.md`)

The add-on rows that the base-game weapon list (`items/weapons.md`: 39 base-game unique weapons) and armor list (`items/armor.md`) leave out. The general weapon, armor and ammunition lists (P4) are in `items/weapons.md`, `items/armor.md` and `items/ammo.md`, where the add-on names the P4 pages list are kept as names only. A `missable` column holds the row's missable overlay. Collectibles (suitcases, ingots, Quantum bottles) are in `items/dlc_collectibles.md`.

## Operation: Anchorage (3 add-on weapon rows, plus armor)

> **Cross-system dependency** -- see `dependencies.md` DEP-021.

Items carried out of the VSS armory (opened by the Secure Access Terminal after the simulation):

| Item | Where | Holder / access | Missable | tier |
|---|---|---|---|---|
| Gauss rifle | VSS armory (Outcast outpost) after the simulation; the simulation copy exists separately and is simulation-only | Secure Access Terminal opens the armory | Outcasts may grab unique items during Sibley's mutiny; latest safe point: before pressing the terminal, save | late-game |
| Trench knife | VSS armory | same | same | late-game |
| Jingwei's shocksword | VSS armory | same | same | late-game |
| Chinese stealth armor | VSS armory | same | same | late-game |
| Winterized T-51b power armor and helmet | VSS armory | taking the armor completes "You Gotta Shoot 'Em in the Head" if not yet complete or not in the log | same | late-game |

_source: P3-research 2026-12-16, refs p3:1,3,5,9 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:operation-anchorage · missable: yes_ [Confirmed: 2 sources, 1 language]

Other apparel and the suit:

| Item | Where | Holder / access | Missable | tier |
|---|---|---|---|---|
| General Jingwei's uniform; winterized combat armor and helmet; General Chase's overcoat; army mechanic jumpsuit; winterized Chinese jumpsuit; winterized Chinese commando hat | simulation only | cannot be taken out except by the Gary-bug trick the Russian guide describes; combat armor, helmet and Chase's overcoat are available in Mothership Zeta | n/a | progression |
| Neural interface suit | Specialist Olin, outpost; from her body if she was killed | | | progression |
| Outcast Scribe robe | listed as accessible outside the simulation; container: `unknown` (gap) | | [location inventory incomplete] | late-game |

_source: P3-research 2026-12-16, refs p3:1,2,11 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:operation-anchorage_ [Single source -- verify · class:community-wiki]

Armory contents named (Fandom): Chinese assault rifle, frag grenade, frag mine, pulse grenade, pulse mine, plasma grenade, plasma mine, 5.56mm rounds, microfusion cells (7), electron charge packs (7), mini nuke, missile launcher, missiles, first aid box, flamer. Gamer Guides gives different stack counts (120 energy cells, 70 electron charge packs, 70 microfusion cells, 25 flamer fuel, 2 missiles). The quantities differ between the two.
_source: P3-research 2026-12-16, refs p3:5,9 · capture: web_fetch · confidence: low · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:operation-anchorage_ [Contradicted across sources -- see notes]

Expected located count for the three unique weapons: 3 of 3; unique armor: 2 of 2 outside the simulation (stealth armor, T-51b); the 22-item add-on armor list is resolved in the sections for the other add-ons.
_source: P3-research 2026-12-16, refs p3:1,5 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:operation-anchorage_ [Single source -- verify · class:community-wiki]

## The Pitt (add-on weapon rows owned by The Pitt)

> **Cross-system dependency** -- see `dependencies.md` DEP-022.

| Item | Location | Holder | Missable | tier |
|---|---|---|---|---|
| Steel knuckles | 30-ingot reward (Everett) | Everett or successor | no, as long as ingots are handed in | progression |
| The Mauler | 80-ingot reward | | no | progression |
| Perforator | 90-ingot reward | | no | progression |
| Metal Blaster | 50-ingot reward with 96 microfusion cells | | no | progression |
| Man Opener | bed in the supply plant's large upstairs room, near ingot 36 | none | no | progression |
| Wild Bill's Sidearm | beside Wild Bill's body on the stairs of the brick factory building (Milly's quest); Gamepressure notes it improves on the camouflaged pistol | | missable only if you never go to the building | progression |
| Infiltrator (assault rifle, scope and suppressor) | dropped by Gruber, third Hole fight | Gruber | missed if you skip the fights | progression |

_source: P3-research 2026-12-16, refs p3:201,203,205,209,216,217 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:the-pitt_ [Single source -- verify · class:editorial-en]

Ashur's power armor: Free Labor reward (optional), on Ashur's body when killed (Ending B); unknown whether it can be taken after siding with Ashur [unlock-chain incomplete -- container/tier unknown].
_source: P3-research 2026-12-16, refs p3:210 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:the-pitt · missable: yes · entity: ashur · entity-status: convertible · entity-hidden: no_ [Single source -- verify · class:community-wiki]
> see npcs/ashur.md for full summary

Unique armor and apparel: Laborer outfit, Filtration helmet, Metal Master armor, Bombshell armor, Leather Rebel, Tribal power armor (ingot rewards, `items/dlc_collectibles.md`); Gamma shield armor (dead guard near ingots 45-47 and a Bear brother in the Hole); Raider iconoclast/commando/throwdown/ordinance/paingiver armor and Supervisor helmet, Welder's mask, Tattered and Worn slave outfit; Hat of the People: location unknown, source not read [location inventory incomplete].
_source: P3-research 2026-12-16, refs p3:201,215,217 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:the-pitt_ [Confirmed: 3 sources, 2 languages]

## Broken Steel (add-on weapon rows owned by Broken Steel) [location inventory incomplete]

Callahan's Magnum: in the Citadel's hidden armory, opened only if you destroy the Citadel in Who Dares Wins; other source: unknown. Missable: yes, tied to the Citadel choice (latest safe point: before pressing Fire Payload).
_source: P3-research 2026-12-16, refs p3:406 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:broken-steel · missable: yes_ [Single source -- verify · class:community-wiki]

| Item | Location found | Missable | tier |
|---|---|---|---|
| Heavy incinerator | reward of the unmarked quest The Sorrowful Suitor (Presidential metro / La Maison Beauregard) | no | late-game |
| Tesla cannon | Resupply Crate in Adams AFB (100% condition) and quest reward; the Scribes' version is the Shock Value payoff | no | late-game |
| Precision Gatling laser, Rapid-torch flamer, Slo-burn flamer, Electro-Suppressor, Colonel Autumn's laser pistol (Broken Steel version) | not located by any read source; `unknown` [unlock-chain incomplete -- container/tier unknown] | | late-game |

_source: P3-research 2026-12-16, refs p3:405,406 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Unique armor and apparel: All-nighter nightwear, Lag-Bolt's combat armor and shades (Sorrowful Suitor); Enclave Hellfire armor, Composite recon helmet, Police hat, Wig, Lab coat listed as Broken Steel items; prototype medic power armor on a dead Brotherhood member in the Olney sewers; Enclave power armor and helmet, Gatling laser, plasma pistol from Protecting the Water Way. Container-level location for most: `unknown`. Weapon schematics: Warmonger replaces them; none located. Themed collections: none stated.
_source: P3-research 2026-12-16, refs p3:405,409 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

## Point Lookout (add-on weapon rows owned by Point Lookout)

> **Cross-system dependency** -- see `dependencies.md` SEQ-014.
> **Cross-system dependency** -- see `dependencies.md` PON-011.

| Item | Where | Missable | missable | tier |
|---|---|---|---|---|
| Fertilizer shovel | from Croatoa at the Ark & Dove Cathedral with the Child at Heart perk or a Speech check about his "secrets"; or from his body (not advised before Walking with Spirits and Hearing Voices are done) | yes if Croatoa is killed before the quests | yes | progression |
| Ritual knife | caves beneath the ritual site, stuck in a skull on the sacrificing table near The Krivbeknih, after starting The Dark Heart of Blackhall | no, but quest-gated | | progression |
| The Dismemberer | reward from Plik after Plik's Safari (Coastal grotto) | no | | progression |
| Backwater rifle | Chinese intelligence bunker under the Calvert Mansion greenhouse; on a shelf next to the door in the downstairs room (Fandom) or the shelf opposite the terminal (Gamer Guides) | no | | progression |
| Toy knife | not read; `unknown` (brief: south of Turtledove Detention Camp) [unlock-chain incomplete -- container/tier unknown] | | | progression |

_source: P3-research 2026-12-16, refs p3:9,603,604,605,606 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

Microwave emitter: reward vault behind Calvert's brain, lab under the lighthouse. Missable: yes, quest end.
_source: P3-research 2026-12-16, refs p3:607 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:point-lookout · missable: yes_ [Single source -- verify · class:community-wiki]

Unique armor and apparel: Pint-Sized Slasher mask (Homestead Motel Room 1K bathtub); Cryptochromatic spectacles (toilet tank in Room 1D after "Extraction Details"); Desmond's eyeglasses (from Desmond's body if sided with Calvert); Handyman jumpsuit, Grifter's Fit, Tribal garb, Workman's coveralls, Confederate hat, Police hat listed as Point Lookout items: container-level locations `unknown` except those above [location inventory incomplete]. Mini nukes: one under the buoy nearest the dock; one on the Recruitment station desk; one in the warehouse shelves; one in the trash-heap safe; one on a shelf in the bunker. Weapon schematics: none. Themed collections: lighthouse bulb in the truck wreckage.
_source: P3-research 2026-12-16, refs p3:9,601,609,610 · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:point-lookout_ [Confirmed: 2 sources, 1 language]

## Mothership Zeta (add-on weapon rows owned by Mothership Zeta) [location inventory incomplete]

| Item | Where | Missable | tier |
|---|---|---|---|
| Captain's Sidearm | dropped by the alien captain on the bridge; also the quest reward | bridge is a one-way commitment | late-game |
| Atomic pulverizer | drone pod room in the weapons lab, to the right of the T-intersection hallway | before the death ray teleporter | late-game |
| Alien atomizer (non-unique) | same pod room | | late-game |

_source: P3-research 2026-12-16, refs p3:803 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:mothership-zeta · missable: yes_ [Single source -- verify · class:community-wiki]

Samurai's sword, Paulson's revolver, Destabilizer, MPLX Novasurge, Drone cannon Ex-B, Electro-Suppressor: listed among add-on weapons; locations not read, `unknown` [unlock-chain incomplete -- container/tier unknown].
_source: P3-research 2026-12-16, refs p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Unique armor and apparel: Spacesuit (astronaut in cryo storage), Samurai armor and helmet, Paulson's outfit, Sheriff's hat, General Chase's overcoat, Winterized medic armor and helmet: container-level locations `unknown` except the spacesuit [location inventory incomplete]. Weapon schematics: none stated.
_source: P3-research 2026-12-16, refs p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]
