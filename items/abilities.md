# Fallout 3 -- Abilities (skills, perks, traits)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**research_run:** P1 2026-12-09 (base game); P3 2026-12-16 (the 14 Broken Steel perks at levels 22-30 and the add-on quest perks, section "Add-on perks" at the end; refs `p3:` resolve in `sources/p3_references.md`)

Complete skill and perk tables for a later character planner. Source numbers resolve in `sources/p1_references.md`. Nearly all rows rest on one wiki (Fallout wiki / Nukapedia, ref 200 for perks, 201 for skills); a few rows have a second publication (GamesRadar, GamePressure, GameBanshee) and are called out. Formulas for attributes and skill starts are in `mechanics.md`.

## Skills

Thirteen skills. Initial value = 2 + (2 x governing attribute) + ceil(Luck / 2).
_source: P1-research 2026-12-09, refs 201,208,209,215 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

| Skill | Governing attribute | Effect | Raised by (beyond level-up points) | Skill book |
|---|---|---|---|---|
| Barter | CH | buy and sell prices | Scoundrel +5/rank, Master Trader, bobblehead +10 | Tales of a Junktown Jerky Vendor |
| Big Guns | EN | miniguns, flamers, Fat Man and similar | Size Matters +15 (3 ranks), bobblehead | U.S. Army: 30 Handy Flamethrower Recipes |
| Energy Weapons | PE | laser and plasma weapons | Cyborg +10, bobblehead | Nikola Tesla and You |
| Explosives | PE | grenades, mines, rockets; disarming mines | Little Leaguer +5/rank, bobblehead | Duck and Cover! |
| Lockpick | PE | maximum lock tier for the minigame; force-lock chance | Thief +5/rank, Infiltrator, bobblehead | Tumblers Today |
| Medicine | IN | stimpak and RadAway potency, doctor bag | Daddy's Boy/Girl +5/rank, Survival Expert, bobblehead | D.C. Journal of Internal Medicine |
| Melee Weapons | ST | melee damage | Little Leaguer +5/rank, bobblehead | Grognak the Barbarian |
| Repair | IN | how far item condition can be restored | Gun Nut +5/rank, bobblehead | Dean's Electronics |
| Science | IN | terminal hacking tiers, dialogue checks | Daddy's Boy/Girl +5/rank, Survival Expert, bobblehead | Big Book of Science |
| Small Guns | AG | pistols, rifles, shotguns, SMGs | Gun Nut +5/rank, bobblehead | Guns and Bullets |
| Sneak | AG | detection, pickpocket, sneak attacks | Thief +5/rank, Silent Running +10, bobblehead | Chinese Army: Special Ops Training Manual |
| Speech | CH | persuasion checks | Scoundrel +5/rank, Impartial Mediation +30 at neutral karma, bobblehead, Yew's bear charm +10 | Lying, Congressional Style; Paradise Lost |
| Unarmed | EN | fists and fist weapons | Iron Fist (+5 unarmed damage per rank, not skill), bobblehead | Pugilism Illustrated |

_source: P1-research 2026-12-09, refs 200,201,205 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Exception: the Yew's bear charm (+10 Speech) is an Oasis reward (spoiler: progression).
_source: P1-research 2026-12-09, refs 201,227,228 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Confirmed: 2 sources, 2 languages]

## Perks

> **Cross-system dependency** -- see `dependencies.md` DEP-002.
> **Cross-system dependency** -- see `dependencies.md` DEP-003.
> **Cross-system dependency** -- see `dependencies.md` DEP-006.
> **Cross-system dependency** -- see `dependencies.md` DEP-007.
> **Cross-system dependency** -- see `dependencies.md` DEP-009.
> **Cross-system dependency** -- see `dependencies.md` DEP-010.
> **Cross-system dependency** -- see `dependencies.md` DEP-011.
> **Cross-system dependency** -- see `dependencies.md` DEP-012.
> **Cross-system dependency** -- see `dependencies.md` DEP-013.
> **Cross-system dependency** -- see `dependencies.md` DEP-014.
> **Cross-system dependency** -- see `dependencies.md` DEP-016.
> **Cross-system dependency** -- see `dependencies.md` DEP-018.

Rules: one perk per level, levels 2-20 (19 picks in the base game). Perks are chosen from those whose requirements are met; the "Min level" column is the minimum level at which a perk becomes eligible. SPECIAL requirements cannot be met by gear or chems except the Lucky 8 ball. The wiki says one perk per level while its level column implies every other level; GamesRadar describes choosing a perk at level 3 and 4 (Educated "opens up" at 4), so a perk is chosen every level and the eligible list grows at the listed minimum levels. The wiki's own counts (58 regular, 5 special, 7 quest) are internally inconsistent with its row lists (58 regular, 3 special, 6 quest rows listed).
_source: P1-research 2026-12-09, refs 200,202,217 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

### Regular perks (58)

| Perk | Min level | Requirements | Ranks | Effect (paraphrased) | tier |
|---|---|---|---|---|---|
| Black Widow (female) / Lady Killer (male) | 2 | none | 1 | +10% damage to the opposite sex; extra dialogue options | none |
| Daddy's Boy / Daddy's Girl | 2 | IN 4 | 3 | +5 Science and +5 Medicine per rank | none |
| Gun Nut | 2 | IN 4, AG 4 | 3 | +5 Small Guns and +5 Repair per rank | none |
| Little Leaguer | 2 | ST 4 | 3 | +5 Melee Weapons and +5 Explosives per rank | none |
| Thief | 2 | PE 4, AG 4 (GamePressure says AG 4, LK 4: disputed) | 3 | +5 Lockpick and +5 Sneak per rank | none |
| Swift Learner | 2 | IN 4 | 3 | +10% XP per rank | none |
| Intense Training | 2 | none | 10 | +1 to any one SPECIAL stat per rank | none |
| Child at Heart | 4 | CH 4 | 1 | extra dialogue with children | none |
| Comprehension | 4 | IN 4 | 1 | skill books give +1 extra point | none |
| Educated | 4 | IN 4 | 1 | +3 skill points per level | none |
| Entomologist | 4 | IN 4, Science 40 | 1 | +50% damage against insects | none |
| Scoundrel | 4 | CH 4 | 3 | +5 Speech and +5 Barter per rank | none |
| Iron Fist | 4 | ST 4 | 3 | +5 unarmed damage per rank | none |
| Bloody Mess | 6 | none | 1 | +5% damage; gorier deaths | none |
| Lead Belly | 6 | EN 5 | 1 | -50% radiation from food and water | none |
| Toughness | 6 | EN 5 | 1 | +10% damage resistance | none |
| Fortune Finder | 6 | LK 5 | 1 | more caps in containers | none |
| Gunslinger | 6 | none | 1 | +25% V.A.T.S. accuracy with one-handed weapons | none |
| Demolition Expert | 6 | Explosives 50 | 3 | +20% explosive damage per rank | none |
| Commando | 8 | none | 1 | +25% V.A.T.S. accuracy with two-handed weapons | none |
| Rad Resistance | 8 | EN 5 | 1 | +25% radiation resistance | none |
| Scrounger | 8 | LK 5 | 1 | more ammo in containers | none |
| Size Matters | 8 | EN 5 | 3 | +15 Big Guns per rank | none |
| Strong Back | 8 | ST 5, EN 5 | 1 | +50 carry weight | none |
| Impartial Mediation | 8 | CH 5 | 1 | +30 Speech while karma is neutral | none |
| Animal Friend | 10 | CH 6 | 2 | rank 1: animals are non-hostile; rank 2: they help you | none |
| Finesse | 10 | none | 1 | +5% critical chance | none |
| Mister Sandman | 10 | Sneak 60 | 1 | instantly kill sleeping NPCs; bonus XP | none |
| Mysterious Stranger | 10 | LK 6 | 1 | a chance the Stranger appears to finish a V.A.T.S. target | none |
| Nerd Rage! | 10 | IN 5, Science 50 | 1 | at 20% HP or lower: +50% damage resistance and ST becomes 10 | none |
| Night Person | 10 | none | 1 | +2 IN and +2 PE from 18:00 to 06:00 | none |
| Here and Now | 10 | none | 1 | instantly gain one level | none |
| Pyromaniac | 12 | Explosives 60 | 1 | +50% fire damage | none |
| Cannibal | 12 | none | 1 | eat corpses to heal 25 HP; -1 karma each | none |
| Life Giver | 12 | EN 6 | 1 | +30 max HP | none |
| Robotics Expert | 12 | Science 50 | 1 | +25% damage to robots; shut robots down by sneaking | none |
| Sniper | 12 | PE 6, AG 6 | 1 | +25% head hit chance in V.A.T.S. | none |
| Silent Running | 12 | AG 6, Sneak 50 | 1 | +10 Sneak; fast movement and heavy armor no longer hurt sneaking | none |
| Fast Metabolism | 12 | none | 1 | +20% HP from stimpaks | none |
| Lawbringer | 14 | none | 1 | sell fingers to Sonora Cruz for karma; scripted Regulator hit squads stop spawning | progression |
| Chemist | 14 | Medicine 60 | 1 | chems last twice as long | none |
| Contract Killer | 14 | none | 1 | sell ears to Daniel Littlehorn; scripted Talon Company hit squads stop spawning | progression |
| Cyborg | 14 | Medicine 60, Science 60 | 1 | +10 Energy Weapons; +10% radiation, poison and damage resistance | none |
| Light Step | 14 | PE 6, AG 6 | 1 | floor traps and mines do not trigger | none |
| Master Trader | 14 | CH 6, Barter 60 | 1 | all items cost 25% less | none |
| Adamantium Skeleton | 14 | none | 1 | -50% limb damage | none |
| Tag! | 16 | none | 1 | a fourth tag skill (+15) | none |
| Better Criticals | 16 | PE 6, LK 6 | 1 | +50% critical-hit damage | none |
| Action Boy / Action Girl | 16 | AG 6 | 1 | +25 Action Points | none |
| Chem Resistant | 16 | Medicine 60 | 1 | half the addiction chance | none |
| Infiltrator | 18 | PE 7, Lockpick 70 | 1 | one extra bobby pin on a broken lock | none |
| Computer Whiz | 18 | IN 7, Science 70 | 1 | four extra hacking tries on a locked terminal | none |
| Concentrated Fire | 18 | Energy Weapons 60, Small Guns 60 | 1 | +5% V.A.T.S. accuracy per attack queued on the same part | none |
| Paralyzing Palm | 18 | Unarmed 70 | 1 | 30% chance to paralyze for 30 s with an unarmed V.A.T.S. attack | none |
| Solar Powered | 20 | EN 7 | 1 | +2 ST and +1 HP per 10 s outdoors from 06:00 to 18:00 | none |
| Ninja | 20 | Melee 80, Sneak 80 | 1 | +15% melee and unarmed critical chance; +25% sneak-attack critical damage | none |
| Grim Reaper's Sprint | 20 | none | 1 | a V.A.T.S. kill refills all AP | none |
| Explorer | 20 | none | 1 | all locations are marked on the map | none |

_source: P1-research 2026-12-09, refs 200,203,204,208,209,212,215,220,226 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Rows with a second publication (Intense Training, Comprehension, Educated, Lead Belly: GamesRadar/GamePressure/GameBanshee agree on level, ranks and effect; Daddy's Boy/Girl, Gun Nut, Little Leaguer, Swift Learner, Child at Heart, Entomologist, Lady Killer/Black Widow: GamePressure agrees) are confirmed by two publications. The other rows are single-source. GamePressure perk parts 2-5 were not fetched. The Lawbringer and Contract Killer rows are `progression` because they name the Regulator and Talon Company hit squads (enemy existence). Lawbringer and Contract Killer stop only scripted hit squads; random Regulator and Talon encounters still occur; companion kills do not drop fingers or ears.
_source: P1-research 2026-12-09, refs 200,203,215,218,226 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

### Special and quest perks (base game)

| Perk | How obtained | Condition | Effect | tier |
|---|---|---|---|---|
| Power Armor Training | Paladin Gunny in the Citadel (or granted at the end of Operation: Anchorage!, see "Add-on perks") | story access to the Citadel | wear power armor | progression |
| Dream Crusher | quest Wasteland Survival Guide | talk Moira Brown out of writing the Guide (speech); negative karma | -50% enemy critical chance against you; 30% discount at Craterside Supply; +30 to Moira's Repair | progression |
| Hematophage | quest Blood Ties | talk to Vance about learning the ways of a vampire | blood packs heal 20 HP instead of 1 | progression |
| Ant Might | quest Those! | finish without killing the fire ant queen, or kill her and persuade Dr. Lesko (speech) | +1 ST, +25% fire resistance | progression |
| Ant Sight | quest Those! | same condition | +1 PE, +25% fire resistance | progression |
| Barkskin | quest Oasis | destroy Harold's heart | +5 damage resistance permanently | progression |
| Rad Regeneration | quest Wasteland Survival Guide | help Moira by gaining 600 rads when she asks | crippled limbs regenerate with Advanced Radiation Poisoning | progression |
| Survival Expert (variants Junior Survivor / Survival Guru) | quest Wasteland Survival Guide | finish the final chapter | +6% poison and radiation resistance plus a variable bonus (critical %, DR, HP, or +2/4/6 to Medicine and Science, or to Sneak and Speech) | progression |
| Wired Reflexes | quest The Replicated Man | side with Dr. Zimmer | +10% V.A.T.S. accuracy | progression |

_source: P1-research 2026-12-09, refs 200,203,209 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: easter-egg · spoiler: progression_ [Single source -- verify · class:community-wiki]

Dream Crusher and Hematophage are alternatives to completing the quest fully. The wiki warns that console codes for the special perks crash the game if added before the action (modding note). No perk is hard-gated by karma level; Impartial Mediation only works at neutral karma.
_source: P1-research 2026-12-09, refs 200,203 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Power Armor Training is learned from Paladin Gunny after The Waters of Life (story access to the Citadel).
_source: P1-research 2026-12-09, refs 109,200 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

## Traits

Fallout 3 has no traits. Traits (for example Gifted) were removed entirely; a few earlier traits became perks (Bloody Mess).
_source: P1-research 2026-12-09, refs 200,202,221 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Add-on perks

Broken Steel adds 14 regular perks (levels 22 to 30) and raises the level cap from 20 to 30 (cap and XP table in `items/upgrades.md`); the other four add-ons add quest perks only. The add-on's own spoiler flag is on each `_source:` line (`dlc:<name>`); the numeric tiers are the tier of the content. No add-on adds traits or implants in any page read (negative claims, unverified).
_source: P3-research 2026-12-16, refs p3:401,402,405 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Confirmed: 3 sources, 1 language]

### Operation: Anchorage

| Perk | Level | Requirements | Ranks | Effect | Quest condition | tier |
|---|---|---|---|---|---|---|
| Covert Ops (xx00BF70) | none stated | none | 1 | +3 to Lockpick, Science and Small Guns (Russian text: "3%" on each, nine points total) | collect all 10 intel suitcases in the simulation; the first four must be collected before leaving The Guns of Anchorage | progression |

_source: P3-research 2026-12-16, refs p3:1,6,11 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:operation-anchorage · missable: yes_ [Confirmed: 2 sources, 2 languages]

| Perk | Level | Requirements | Ranks | Effect | Quest condition | tier |
|---|---|---|---|---|---|---|
| Power Armor Training | none | none | 1 | wear all power armor | granted at completion of Operation: Anchorage! if not already owned | late-game |

_source: P3-research 2026-12-16, refs p3:1,5 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:operation-anchorage_ [Single source -- verify · class:community-wiki]

No new traits, implants, attribute changes or experience-curve changes are stated for this add-on in any source read (negative claim, unverified).
_source: P3-research 2026-12-16, refs p3:1,5,11 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:operation-anchorage_ [Hypothesis -- unverified]

### The Pitt

| Perk | Level | Requirements | Ranks | Effect | Quest condition | tier |
|---|---|---|---|---|---|---|
| Auto Axpert (xx0073E8) | none | none | 1 | +25% damage with steel saw, auto axe, Man Opener, The Mauler | collect 10 steel ingots in the steelyard (the German page and the wiki say ten; Gamepressure says all 100) | progression |
| Pitt Fighter (xx0073EA) | none | none | 1 | +3% radiation resistance and +3% damage resistance | win the three Hole fights | progression |
| Booster Shot (xx007354) | none | none | 1 | +10% radiation resistance | complete Free Labor, either side | late-game |

_source: P3-research 2026-12-16, refs p3:201,205,210 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Auto Axpert's trigger and spelling are contested: Gamepressure calls it "Auto Expert" and ties it to all 100 ingots; Fandom and the German guide tie it to the tenth ingot [translated from: German].
_source: P3-research 2026-12-16, refs p3:201,202,217 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Contradicted across sources -- see notes]

No new traits, implants, skills, attributes or experience changes are stated for this add-on in any source read (negative claim, unverified).
_source: P3-research 2026-12-16, refs p3:201 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Hypothesis -- unverified]

### Broken Steel (14 perks, one rank each, levels 22 to 30)

Rows read in at least two publications:

| Perk | Level | Requirements | Effect | tier |
|---|---|---|---|---|
| Deep Sleep | 22 | none | "Well Rested" +10% XP for eight hours in any bed | progression |
| Puppies! | 22 | none (Dogmeat need not have been met, but he must die for it to act) | new dog waits outside Vault 101 after Dogmeat dies | progression |
| No Weaknesses (called "No Weakness" in the guides) | 24 | none | every SPECIAL stat below 5 becomes 5 | progression |
| Nerves of Steel | 26 | Agility 7 | faster Action Point regeneration; a reader comment says it only gives 1 AP per 10 seconds without a patch | progression |
| Rad Tolerance | 26 | Endurance 7 | no effect from minor radiation poisoning | progression |
| Warmonger | 26 | Intelligence 7 | all custom weapon types become available without the schematics (one guide says the schematics are added to your inventory) | progression |
| Party Boy / Party Girl | 28 | none | no alcohol withdrawal | progression |
| Rad Absorption | 28 | Endurance 7 | radiation drains slowly | progression |
| Almost Perfect | 30 | none | every SPECIAL stat becomes 9 (does not lower a stat already at 10; take the Lucky 8 Ball off first) | progression |
| Nuclear Anomaly | 30 | none | at about 20 health you explode, damaging allies too; one guide says the blast heals you and cannot kill you | progression |

_source: P3-research 2026-12-16, refs p3:401,402,405 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Confirmed: 2 sources, 1 language]

Rows read in one publication, or with a detail from one publication:

| Perk | Level | Requirements | Effect | tier |
|---|---|---|---|---|
| Quantum Chemist | 22 | Science 70 (Fandom only); Gamepressure and Super Cheats state none or unknown | every 10 non-ice-cold Nuka-Colas become 1 Nuka-Cola Quantum automatically | progression |
| Devil's Highway | 24 | Karma not Very Evil | Karma set to Very Evil | progression |
| Escalator to Heaven | 24 | Karma not Very Good | Karma set to Very Good | progression |
| Karmic Rebalance | 24 | Karma not Neutral | Karma set to Neutral | progression |

_source: P3-research 2026-12-16, refs p3:401,402,405 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Quantum Chemist converts Nuka-Cola to Quantum (Fandom, Super Cheats and Gamepressure agree) and is a Broken Steel perk; this settles the P1 contested item of its origin.
_source: P3-research 2026-12-16, refs p3:401,402,405 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Confirmed: 3 sources, 1 language]

The Science 70 requirement of Quantum Chemist is on the Fandom page only.
_source: P3-research 2026-12-16, refs p3:405 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

Warmonger needs no schematics (Fandom and Gamepressure agree); Super Cheats gives a different description.
_source: P3-research 2026-12-16, refs p3:401,402,405 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Contradicted across sources -- see notes]

Almost Perfect lifts all stats to 9, and Nerves of Steel is a level 26 perk (Fandom, Gamepressure and Super Cheats agree).
_source: P3-research 2026-12-16, refs p3:401,402,405 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:broken-steel_ [Confirmed: 3 sources, 1 language]

No new traits or implants are listed on any page read (negative claim, unverified). No change to skills, attributes or the base experience curve beyond extending it to level 30.
_source: P3-research 2026-12-16, refs p3:405 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:broken-steel_ [Hypothesis -- unverified]

### Point Lookout

| Perk | Level | Requirements | Ranks | Effect | Quest condition | tier |
|---|---|---|---|---|---|---|
| Superior Defender (xx00D1FA) | none | none | 1 | +5 damage and +10 armor when standing still | complete The Local Flavor | progression |
| Punga Power! (xx011096) | none | none | 1 | boosts radiation recovery from eating punga fruit | complete Walking with Spirits | progression |
| Ghoul Ecology (xx00D1FE) | none | read Plik's journal in the coastal grotto | 1 | +5 damage vs ghouls (the wiki says it actually affects all damage) | Plik's journal | progression |

_source: P3-research 2026-12-16, refs p3:601 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

Cut perks (console-only on PC): Mirelurk Ecology xx00FC2E, Gray Matters xx00D1FD, Swing for the Fences xx00D1FB. No traits, implants or XP changes stated.
_source: P3-research 2026-12-16, refs p3:601 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

### Mothership Zeta

| Perk | Level | Requirements | Ranks | Effect | Quest condition | tier |
|---|---|---|---|---|---|---|
| Xenotech Expert (xx00ABB0) | none | complete the raider firing range where you obtain the Destabilizer | 1 | +20% damage with alien weapons | must be taken before leaving the weapons lab | late-game |

_source: P3-research 2026-12-16, refs p3:801,803 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:mothership-zeta · missable: yes_ [Single source -- verify · class:community-wiki]

No traits, implants, skill or XP changes stated.
_source: P3-research 2026-12-16, refs p3:801 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:mothership-zeta_ [Hypothesis -- unverified]
