# Fallout 3 -- Add-on unique weapons and apparel (container level where the sources gave it)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** 2026-12-16 (one research pass; many rows are incomplete; refs resolve in `sources/p3_references.md`)

The add-on rows that the base-game weapon list (`items/weapons.md`: 39 base-game unique weapons) and armor list (`items/armor.md`) leave out. The general weapon, armor and ammunition lists are in `items/weapons.md`, `items/armor.md` and `items/ammo.md`, where the add-on names the P4 pages list are kept as names only. A `missable` column holds the row's missable overlay. Collectibles (suitcases, ingots, Quantum bottles) are in `items/dlc_collectibles.md`.

## Operation: Anchorage (3 add-on weapon rows, plus armor)

> **Cross-system dependency** -- see `dependencies.md` DEP-021.

Items carried out of the VSS armory (opened by the Secure Access Terminal after the simulation):

| Item | Where | Holder / access | Missable | tier |
|---|---|---|---|---|
| Gauss rifle | VSS armory (Outcast outpost) after the simulation; the simulation copy exists separately and is simulation-only | Secure Access Terminal opens the armory | Outcasts may grab unique items during the mutiny; latest safe point: before pressing the terminal, save | late-game |
| Trench knife | VSS armory | same | same | late-game |
| Shocksword | VSS armory | same | same | late-game |
| Chinese stealth armor | VSS armory | same | same | late-game |
| Winterized T-51b power armor and helmet | VSS armory | taking the armor completes "You Gotta Shoot 'Em in the Head" if not yet complete or not in the log | same | late-game |

_source: P3-research 2026-12-16, refs p3:1,3,5,9 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:operation-anchorage · missable: yes_ [Confirmed: 2 sources, 1 language]

Other apparel and the suit:

| Item | Where | Holder / access | Missable | tier |
|---|---|---|---|---|
| General Jingwei's uniform; winterized combat armor and helmet; General Chase's overcoat; army mechanic jumpsuit; winterized Chinese jumpsuit; winterized Chinese commando hat | simulation only | cannot be taken out except by the Gary-bug trick the Russian guide describes; combat armor, helmet and Chase's overcoat are available in Mothership Zeta | n/a | progression |
| Neural interface suit | Specialist Olin, outpost; from her body if she was killed | | | progression |
| Outcast Scribe robe | carried by Specialist Olin at the outpost; the game files hold no other copy | from her body only | yes, if you leave her alive | late-game |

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
| Wild Bill's Sidearm | on or beside Wild Bill's body on the stairs of the brick factory building (Milly's quest); Gamepressure notes it improves on the camouflaged pistol | | missable only if you never go to the building | progression |
| Infiltrator (assault rifle, scope and suppressor) | dropped by Gruber, third Hole fight | Gruber | missed if you skip the fights | progression |

_source: P3-research 2026-12-16, refs p3:201,203,205,209,216,217 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:the-pitt_ [Single source -- verify · class:editorial-en]

Ashur's power armor: only on Ashur himself, so taking it means he is dead; siding with him does not give a copy.
_source: Data/ThePitt.esm (installed game files), P3-research 2026-12-24, refs p3:210 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:the-pitt · missable: yes · entity: ashur · entity-status: convertible · entity-hidden: no_ [Single source -- verify · class:datamining]
> see npcs/ashur.md for full summary

Unique armor and apparel: Laborer outfit, Filtration helmet, Metal Master armor, Bombshell armor, Leather Rebel, Tribal power armor (ingot rewards, `items/dlc_collectibles.md`); Gamma shield armor (dead guard near ingots 45-47 and a Bear brother in the Hole); Raider iconoclast/commando/throwdown/ordinance/paingiver armor and Supervisor helmet, Welder's mask, Tattered and Worn slave outfit; Hat of the People: in a floor safe (Average lock) in the Abandoned apartments.
_source: P3-research 2026-12-16, refs p3:201,215,217 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:the-pitt_ [Confirmed: 3 sources, 2 languages]

## Broken Steel (add-on weapon rows owned by Broken Steel)

Callahan's Magnum: in Callahan's Safe (Hard, Lockpick 75) in the Citadel's hidden armory, which opens only if you destroy the Citadel in Who Dares Wins; there is no other copy. Missable: yes, tied to the Citadel choice (latest safe point: before pressing Fire Payload).
_source: Data/BrokenSteel.esm (installed game files), P3-research 2026-12-24, refs p3:406 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:broken-steel · missable: yes_ [Single source -- verify · class:datamining]

| Item | Location found | Missable | tier |
|---|---|---|---|
| Heavy incinerator | reward of the unmarked quest The Sorrowful Suitor (Presidential metro / La Maison Beauregard) | no | late-game |
| Tesla cannon | Resupply Crate in Adams AFB (100% condition) and quest reward; the Scribes' version is the Shock Value payoff | no | late-game |
| Precision Gatling laser | carried by the Enclave Armory Master in the Launch Platform Base; he stands in the armory between the mainframe and the main deck, near the deck entrance | only during Who Dares Wins | late-game |
| Slo-burn flamer | Launch Platform Base, upper level of the south-east part, on the platform with the caged deathclaws | only during Who Dares Wins | late-game |
| Rapid-torch flamer | on a counter in the storage facility at Adams Air Force Base (the game names the inside "Factory"), a little south of where the mobile base crawler stood; two mini nukes and a Nuka-Cola Quantum lie with it | no: still there after Who Dares Wins | late-game |

_source: Data/BrokenSteel.esm (installed game files) , https://fallout.fandom.com/wiki/Rapid-torch_flamer , https://fallout.fandom.com/wiki/Slo-burn_flamer , https://fallout.fandom.com/wiki/Precision_Gatling_laser 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:broken-steel_ [Confirmed: 2 sources, 1 language]

Apparel:

| Item | Where | tier |
|---|---|---|
| All-Nighter Nightwear | suitcase in the lobby of La Maison Beauregard | late-game |
| Lag-Bolt's combat armor and shades | worn by Lag-Bolt in the same lobby (The Sorrowful Suitor) | late-game |
| Composite recon helmet | worn by the Enclave Armory Master in the Launch Platform Base | late-game |
| Lab coat | worn by the Enclave Doctor in the Launch Platform Base | late-game |
| Wig | a cabinet in the Museum Authority building; also on Griffon (Museum of History entrance) and on a Ghoul Guard in the Museum Authority | late-game |
| Police hat | two in the S. Wilson Building in Old Olney, one in the Presidential metro, one in its sub level | late-game |
| Enclave Hellfire armor and helmet | no fixed copy: worn by Enclave soldiers the game picks at random | late-game |
| Prototype medic power armor | on a dead Brotherhood member in the Olney sewers (base-game item) | late-game |

_source: Data/BrokenSteel.esm (installed game files) 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:broken-steel_ [Single source -- verify · class:datamining]

Warmonger replaces weapon schematics in this add-on; none was found. Enclave power armor and helmet, a Gatling laser and a plasma pistol come from Protecting the Water Way.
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
| Toy knife | directly south of Turtledove Detention Camp near a yellow road sign, on a wooden crate behind a long line of bushes, beside a hockey mask; the wiki reports that it can vanish | no | | progression |

_source: P3-research 2026-12-16, refs p3:9,603,604,605,606 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

Microwave emitter: reward vault behind Calvert's brain, lab under the lighthouse. Missable: yes, quest end.
_source: P3-research 2026-12-16, refs p3:607 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:point-lookout · missable: yes_ [Single source -- verify · class:community-wiki]

Apparel:

| Item | Where | tier |
|---|---|---|
| Pint-Sized Slasher mask | bathtub in Homestead Motel, Room 1K; a second one in Miner's Rest | progression |
| Cryptochromatic spectacles | toilet tank in Homestead Motel, Room 1D, after "Extraction Details" | progression |
| Handyman jumpsuit | worn by Haley in Haley's Hardware | progression |
| Grifter's fit | worn by Tobar the ferryman, on the riverboat | progression |
| Tribal garb | worn by the tribals in the Ark & Dove Cathedral | progression |
| Workman's coveralls | in tool cabinets: a cellar, the Chinese intelligence bunker, the Herzog Mine | progression |
| Confederate hat | eleven in the Sea Cave, each beside a skeleton with a gun; one each in the lighthouse, the medical tent at the Disaster Relief Outpost, Bunkhouse B at Turtledove Detention Camp, the burned-out basement at the ritual site, the recruitment station and Miner's Rest; Jacob Humboldt wears one | progression |
| Police hat | lighthouse, People's Bank of Point Lookout, a run-down shack | progression |

_source: Data/PointLookout.esm (installed game files) , https://fallout.fandom.com/wiki/Confederate_hat , P3-research 2026-12-16, refs p3:9,601,609,610 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:point-lookout_ [Single source -- verify · class:datamining]

Desmond's eyeglasses: from Desmond's body, if you sided with Calvert.
_source: P3-research 2026-12-16, refs p3:9,609 · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 3 · category: easter-egg · spoiler: dlc:point-lookout · missable: yes_ [Confirmed: 2 sources, 1 language]

Mini nukes: one under the buoy nearest the dock; one on the recruitment station desk; one in the warehouse shelves; one in the trash-heap safe; one on a shelf in the bunker. Weapon schematics: none. Themed collections: lighthouse bulb in the truck wreckage.
_source: P3-research 2026-12-16, refs p3:9,601,609,610 · capture: web_fetch · confidence: high · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:point-lookout_ [Confirmed: 2 sources, 1 language]

## Mothership Zeta (add-on weapon rows owned by Mothership Zeta)

| Item | Where | Missable | tier |
|---|---|---|---|
| Captain's Sidearm | dropped by the alien captain on the bridge; also the quest reward | bridge is a one-way commitment | late-game |
| Atomic pulverizer | drone pod room in the weapons lab, to the right of the T-intersection hallway | before the death ray teleporter | late-game |
| Alien atomizer (non-unique) | same pod room | | late-game |

_source: P3-research 2026-12-16, refs p3:803 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:mothership-zeta · missable: yes_ [Single source -- verify · class:community-wiki]

| Item | Where | Missable | tier |
|---|---|---|---|
| Samurai's sword | Waste disposal, in a closet of medical supplies (outer south-west part); once Toshiro Kago has moved on he carries it | yes: Waste disposal is open only during Among the Stars | late-game |
| Electro-Suppressor | Engine room: down the stairs, along the corridor to the big open area, sharp left, first room on the left, on a table at the end of the small corridor | yes, before the space walk | late-game |
| MPLX Novasurge | Underwood's Safe in the Cargo hold; opened by hacking Reid Underwood's terminal (Hard) near the research lab door | yes, before the space walk | late-game |
| Destabilizer | Weapons lab | before the death ray teleporter | late-game |
| Drone cannon Ex-B | dropped by the robot in the Experimentation lab when it is destroyed | before the death ray teleporter | late-game |
| Paulson's revolver | only from Paulson's body; the gun he uses while alive is a different one | yes: he leaves the ship at the end | late-game |
_source: Data/Zeta.esm (installed game files), P3-research 2026-12-24, refs p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:datamining]

Unique armor and apparel: Spacesuit (astronaut in cryo storage), Samurai armor and helmet (worn by Toshiro Kago), Paulson's outfit and Sheriff's hat (worn by Paulson), General Chase's overcoat (Military Footlocker in Waste disposal). Weapon schematics: none stated.
_source: P3-research 2026-12-16, refs p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Winterized medic armor: Elliott Tercorien wears one, and so do two of his squad in the Cryo lab, the sergeant and Private Beckett; only those two have the helmet. To have a chance at the helmet, free Elliott and bring him to the Cryo lab before you clear it: if he has died, or you clear most of the lab first, ordinary captives stand where his squad would have been.
_source: Data/Zeta.esm (installed game files) , https://fallout.fandom.com/wiki/Winterized_medic_armor 2026-12-24 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: easter-egg · spoiler: dlc:mothership-zeta · missable: yes_ [Confirmed: 2 sources, 1 language]
