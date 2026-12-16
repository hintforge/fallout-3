# Fallout 3 -- Mechanics Reference

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**research_run:** P1 2026-12-09 (single-wiki heavy; DLC mechanics are in the P3 files `sections/dlc_*.md` and `items/abilities.md`; item tables live in `items/`); P4 2026-12-16 (V.A.T.S., repair and difficulty gap-fill, economy additions)

Core rules, system by system. Source numbers resolve in `sources/p1_references.md`. Enemy (non-boss) notes are in the last section. Perks, skills and the full tables are in `items/abilities.md`; bobblehead, skill-book and level-cap data in `items/upgrades.md`.

## S.P.E.C.I.A.L.

Seven attributes, each 1 to 10 regardless of gear, chems or ailments. Every attribute starts at 5 and the player has 5 extra points to distribute (35 base plus 5 free = 40 total; one wiki page's "40 points, 33 allocatable" wording does not fit that arithmetic).
_source: P1-research 2026-12-09, refs 202 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| Attribute | Governs (skills) | Other effects (derived) | Label |
|---|---|---|---|
| Strength (ST) | Melee Weapons | Carry Weight = 150 + 10 x ST; melee damage bonus about ST/2 | Single source -- verify |
| Perception (PE) | Energy Weapons, Explosives, Lockpick | compass enemy-detection distance (value unknown) | Single source -- verify |
| Endurance (EN) | Big Guns, Unarmed | HP = 90 + 20 x EN + 10 x Level; Radiation Resistance (EN-1) x 2%; Poison Resistance (EN-1) x 5% | Single source -- verify |
| Charisma (CH) | Barter, Speech | NPC disposition (about CH x 5 on the skill scale) | Single source -- verify |
| Intelligence (IN) | Medicine, Repair, Science | skill points per level = 10 + IN | Confirmed: 2 sources |
| Agility (AG) | Small Guns, Sneak | Action Points = 65 + 2 x AG (AG1 = 67, AG10 = 85) | Confirmed: 2 sources |
| Luck (LK) | all 13 skills slightly (half a point per LK, rounded up) | critical chance = LK percent | Single source -- verify |

_source: P1-research 2026-12-09, refs 201,202,207,215 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

(Row detail: the Endurance, Intelligence, Agility and Luck rows also appear on GamesRadar [215] for HP, skill points, AP and critical chance, which makes those four rows two-publication facts; the table tag carries the lowest count.)

The attribute choice is made in Vault 101 via the book "You're S.P.E.C.I.A.L.!"; tag skills are decided by the G.O.A.T. exam or by dialogue with Mr. Brotch; everything chosen can be changed when leaving Vault 101. GamesRadar advises saving just before leaving the Vault so the character can be redone.
_source: P1-research 2026-12-09, refs 202,216 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Luck's skill bonus is disputed: the English wiki gives +ceil(LK/2) to every skill (initial skill = 2 + 2 x stat + ceil(LK/2)); the German wiki mirror says +1 point per Luck; GamesRadar says Luck raises all skills "a little bit". The English formula is the most specific and is used here.
_source: P1-research 2026-12-09, refs 201,208,209,215,221 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

HP sources agree once reconciled: GameBanshee says "10 HP per level", the wiki formula gives 90 + 20 x EN + 10 x Level, and GamesRadar's table (level 1: 120 at EN 1 up to 300 at EN 10) equals the formula.
_source: P1-research 2026-12-09, refs 207,211,215 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

## Skills

Thirteen skills. Initial value of every skill = 2 + (2 x governing attribute) + ceil(Luck / 2) (example: EN 5, LK 5 gives Unarmed 15); later changes to the attribute change the skill. The table of skills, effects, perks and books is in `items/abilities.md`. Tag skills: three of 13 get +15 at creation. Level-up points: 10 + IN per level (+3 with Educated). Skill books give +1 point each (+2 with Comprehension). Skill bobbleheads +10. Cap 100 per skill; the game tracks points above 100 internally so temporary penalties do not drop a skill below 100.
_source: P1-research 2026-12-09, refs 201,205,206,207,208,209,215 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Leveling, perks and traits

Level cap 20 in the base game (30 with Broken Steel; XP to level 30 in `items/upgrades.md`); one perk per level; Fallout 3 has no traits. XP and the per-level table are in `items/upgrades.md`; the perk tables are in `items/abilities.md`.
_source: P1-research 2026-12-09, refs 200,202,211 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## V.A.T.S. and Action Points

V.A.T.S. pauses real-time combat; actions cost AP; AP = 65 + 2 x AG (AG1 67, AG10 85).
_source: P1-research 2026-12-09, refs 204,207,215 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Humanoid targets: head, torso, both arms, held weapon, both legs; hit chance is capped at 95%; melee, unarmed and explosives target the whole body. In V.A.T.S. the player takes only 10% of normal damage, critical chance is +15 percent, and weapons degrade at 4x the normal rate. V.A.T.S. only slows time, it does not halt it; allies and targets can move; a queued sequence cannot be cancelled once accepted. Exceptions: mines cannot be targeted; shotgun spread can collapse to a single pellet's damage; grenades are hit in flight; invisible enemies show 0%. A known PC bug can freeze or close the game during a V.A.T.S. attack: save often. (The Fallout: New Vegas section on the same wiki page differs: 75% damage taken, +5% crit; do not mix.)
_source: P1-research 2026-12-09, refs 204 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Crippling (a player-side mechanic): a head cripple lowers target Perception by 4 and accuracy; a torso cripple makes flinching frequent; an arm cripple reduces accuracy and melee damage (-10% one-handed, -5% per arm two-handed).
_source: P1-research 2026-12-09, refs 204 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Related perks: Action Boy/Girl, Commando, Concentrated Fire, Grim Reaper's Sprint, Gunslinger, Mysterious Stranger, Paralyzing Palm, Sniper, Wired Reflexes.
_source: P1-research 2026-12-09, refs 200,204 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

V.A.T.S. gap-fill (P4; wiki pages on V.A.T.S., Action Points and Critical Hit, entries 13 to 15 in `sources/p4_references.md`, plus a 2012 blog post, entry 16; the G.E.C.K. wiki page for the V.A.T.S. settings was blocked).

The player takes only 10% of normal damage in V.A.T.S.: the wiki's V.A.T.S. page and the blog agree; a search snippet of the G.E.C.K. wiki's "VATS Settings" page (not opened) lists a default of 0.1 for the same setting. The shown hit chance falls with distance on both pages ("the chance to hit in VATS goes down very quickly over range, making sniping useless").
_source: P4-research 2026-12-16, refs p4:13,16 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

AP pool: 65 + 2 x Agility; base cap 85; no-chem maximum 148; chems and items 280 (matches the P1 rule). AP regeneration in Fallout 3 is not stated: the Action Points page says only that the meter "is regenerated over time, with perks influencing the rate". The 16.66-second full-bar figure (a 0.060 restore rate, independent of total AP, with Nerves of Steel cutting it by 20% to 13.33 s) sits in the page's New Vegas section, and the page calls the two games' AP "mechanically identical" apart from the Agility multiplier, so the figure is a carry-over from New Vegas and unverified for Fallout 3. The Broken Steel perk Nerves of Steel is described as regenerating AP "extremely slowly".
_source: P4-research 2026-12-16, refs p4:14 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

Hit chance: the page gives no formula. The shown percentage is "based on distance from the target, visibility of the targeted body part, and combat skill", capped at 95% (footnote: "this essentially equates to 100%... the 5% difference is never actually accounted for"); invisible enemies and mines show 0%. Weapon spread, target size and cover as separate terms are not stated.
_source: P4-research 2026-12-16, refs p4:13 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

AP cost per weapon class: no rule page was read; the per-weapon costs are in `items/weapons.md`. Ranges from those tables (computed here, not stated by a page): Small Guns 17 to 38; Big Guns direct 30 to 50, area 55 to 65; Energy 17 to 25 (Alien blaster 20); Melee 17 to 38 with 65 for the heavy two-handed Ripper; Unarmed 18 to 28; thrown explosives 24; mines 35. The wiki says "each weapon has its own cost per use, shown on the weapons page". The 10 AP reload cost is stated for New Vegas only.
_source: P4-research 2026-12-16, refs p4:1,14 · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_

Critical hits: the player's base critical chance comes from Luck and the perks Finesse, Survival Expert and Ninja (maximum base 18% ranged and 33% unarmed or melee); the base is "modified by a weapon's critical multiplier to obtain the final chance"; V.A.T.S. adds +15 percentage points. Critical damage: each weapon has a predefined critical damage added on a critical hit; Better Criticals adds +50% (Wazer Wifle example: 28 becomes 42; 71 on a normal critical, 142 on a sneak critical). A Sneak Attack Critical is a guaranteed critical from hidden that "doubles or quintuples critical damage with ranged or melee/unarmed, respectively" (Lincoln's repeater example: 50 base + 50 critical = 100, sneak 200). That a Luck 10 character has a 10% base before the weapon multiplier is consistent with the page but not stated exactly; that the weapon multiplier multiplies the base is implied by the table values and unverified.
_source: P4-research 2026-12-16, refs p4:15 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Body-part damage multipliers are not on any page read. The page gives which parts can be targeted (head, torso, both arms, held weapon, both legs; extra points on non-humanoids) and the crippling effects already above; the New Vegas section's cuts (+5 critical, no extra weapon wear) are statements about the other game, and the P1 4x-wear rule for Fallout 3 stays one publication.
_source: P4-research 2026-12-16, refs p4:13,15 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Other V.A.T.S. rules: melee, unarmed and explosives target the whole body (no body-part choice); children cannot be targeted, nor can eyes or groin; automatic weapons always fire bursts; a queued sequence cannot be cancelled once accepted unless the target dies; V.A.T.S. slows time rather than halting it; melee V.A.T.S. moves the player into range; shotguns in V.A.T.S. can do only the single-pellet base damage ("a gamble"). V.A.T.S. is introduced on the 10th birthday with the BB gun. Melee damage is doubled in V.A.T.S., and so is unarmed weapon damage (additional Unarmed Damage is not unless a bare fist is used).
_source: P4-research 2026-12-16, refs p4:1,13,16 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Damage resistance, weapon condition and repair

Damage resistance: each point reduces incoming damage by 1 percent, capped at 85 percent (the cap has one source only); fire, poison and radiation resistance are separate percentages. Fallout 3 uses percent DR, not a flat damage threshold.
_source: P1-research 2026-12-09, refs 207,211 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Condition: gear loses durability; weapon damage falls as condition falls; a 0% weapon is unusable; broken armor gives no DR. Low condition also lowers accuracy, critical chance and armor DR, and raises jams. Companions' weapons and armor never degrade.
_source: P1-research 2026-12-09, refs 219,224,218 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Repair: maximum repairable condition = 40 + 3 x Repair / 5 percent (Repair 50 gives 70%). Merging two copies: result = 5 + target condition + 0.05 x repair-item condition + 0.15 x Repair skill, capped at the maximum (the wiki marks the general formula as needing confirmation; worked examples: 20% + 10% gives 27% at Repair 10 and 33% at Repair 50). Which of two items is repaired does not matter; "similar" items count, so rare unique weapons can be lost as fodder. Merchants repair for caps and typically stop around 50-55% condition.
_source: P1-research 2026-12-09, refs 224,219,217 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 3 sources, 1 language]

Repair skill checks in quests: 75 for the Reilly's Rangers elevator, 60 for the Stealing Independence turret generator, 40 to free the children in Rescue from Paradise, 85 for the Raven Rock tripwires in The American Dream.
_source: P1-research 2026-12-09, refs 224 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Repair gap-fill (P4; the wiki's Repair, merchants and crafting pages, entries 7, 8 and 11 in `sources/p4_references.md`; all one publication, no datamined second source because the G.E.C.K. wiki was blocked): the maximum-condition formula (40 + 3 x Repair / 5 percent) and the merge formula above are restated by the Repair page with the same worked examples. The merchants page's stated limits equal the formula at the Repair skills the Repair page lists (Bannon 15 or 16 gives 49%, Donovan 12 or 13 gives 47%, Durga 17 or 18 gives 50%, Pronto 19 gives 51%, Moira Brown at 54 gives 72%, Crazy Wolfgang at 75 gives 85%, Crow and Doc Hoff at 65 give 79%, Lucky Harith at 70 gives 82%), so the ordinary merchants stop between 47% and 54% and the four caravan merchants reach 79% to 85% after full investment; this is agreement inside one publication. The Repair page adds: the order of the two merged items does not matter, the HP of the two items may differ ("the item condition percentages are taken into account, not HP"), "the player character's Repair skill is the determining factor, the item used for repairs contributing 5% max", and broken (0%) items are still useful as repair fodder. A merchant may repair past the player's own cap (it uses its own Repair skill with the same formula). Low condition lowers damage, accuracy and critical chance, raises jams for ranged weapons and lowers armor DR; a broken item is unusable until repaired. Gun Nut adds +5 Repair per rank (three ranks). The per-merchant table is in `items/merchants.md`. The doctor fee for healing hit points and limbs is not on any page read, and the Repair page's compatibility ("similar item") lists are not on any page read [deferred to later research].
_source: P4-research 2026-12-16, refs p4:7,8,11 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Radiation

1,000 rads is lethal; lower amounts reduce Endurance, Agility and Strength. Radiation never lowers HP directly: max HP drops because Endurance falls. Doctor: 100 caps removes all rads. At over 1000 rads the Pip-Boy warns "fatal" but death happens only when you leave the menu without lowering rads. NPCs are immune.
_source: P1-research 2026-12-09, refs 220,223 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

| Rads | Stage | Penalty |
|---|---|---|
| 0-199 | none | none |
| 200-399 | Minor Radiation Poisoning | -1 EN |
| 400-599 | Advanced | -2 EN, -1 AG |
| 600-799 | Critical | -3 EN, -2 AG, -1 ST |
| 800-999 | Deadly | -3 EN, -2 AG, -2 ST |
| 1000+ | Fatal | death |

_source: P1-research 2026-12-09, refs 223 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Radiation resistance = (EN - 1) x 2 percent; the Rad Resistance perk adds 25 percent; Lead Belly halves rads from food and water. RadAway removes a Medicine-scaled amount (page maximum -150 rads; a search snippet gave -60 at skill 10 up to -110 at 60, so the cap is disputed); Rad-X grants resistance scaled by Medicine, does not stack and applies to all sources; neither is addictive in Fallout 3.
_source: P1-research 2026-12-09, refs 200,207,210,220,223 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## Chems and addiction

Addiction is permanent until cured: pay a doctor (Megaton), or use the house improvement "My First Laboratory" in a Megaton or Tenpenny home. Addiction uses accumulated use for chems and a flat risk for alcohol (75 accumulated points is about +1 percentage point, 175 about +100 percent). Chem Resistant halves the addiction chance; Chemist doubles chem duration. The withdrawal table is in `items/consumables.md`.
_source: P1-research 2026-12-09, refs 200,210 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

## Karma

> **Cross-system dependency** -- see `dependencies.md` DEP-002.
> **Cross-system dependency** -- see `dependencies.md` DEP-004.
> **Cross-system dependency** -- see `dependencies.md` DEP-005.
> **Cross-system dependency** -- see `dependencies.md` DEP-008.
> **Cross-system dependency** -- see `dependencies.md` DEP-026.

Range -1000 to +1000, starting at 0. Levels: Very Good +750 to +1000; Good +250 to +749; Neutral -249 to +249; Evil -250 to -749; Very Evil -750 to -1000.
_source: P1-research 2026-12-09, refs 101,203 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · entity: karma · entity-status: unspecified_ [Single source -- verify · class:community-wiki]
> see reputation/karma.md for full summary

Titles change with player level; the achievement-linked titles are Protector / Mercenary / Reaver (level 8), Ambassador of Peace / Pinnacle of Survival / Harbinger of War (level 14) and Last, Best Hope of Humanity / Paradigm of Humanity / Scourge of Humanity (level 20). Titles above level 20 need Broken Steel.
_source: P1-research 2026-12-09, refs 101,107,203 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · entity: karma · entity-status: unspecified_ [Single source -- verify · class:community-wiki]
> see reputation/karma.md for full summary

Gains (examples): donating caps to a church +1 per cap; fingers to Sonora Cruz +10 each (Lawbringer); scrap to Walter +10; purified water to beggars +50 (if Project Impurity is not completed); killing a Very Evil character +100; disarming the Megaton bomb without asking payment +200; hacking is -5 per attempt on an owned terminal; stealing from non-evil -5 each.
_source: P1-research 2026-12-09, refs 101,203 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: karma · entity-status: unspecified_ [Single source -- verify · class:community-wiki]
> see reputation/karma.md for full summary

Story-tier gains and losses: Tranquility Lane fail-safe +300; activating Project Purity yourself +600; killing a non-evil NPC -100 (companion kills avoid it); giving Psycho to Paulie Cantelli -100; Mesmetron enslavement -100; burning Harold -200; bringing Bryan Wilks to Paradise Falls -400; Mister Lopez's suicide -500; letting feral ghouls into Tenpenny Tower -600; blowing up Megaton -1000; infecting Purity with modified FEV -1000; the Devil's Highway perk -2000 and Escalator to Heaven +2000; Karmic Rebalance resets karma to 0.
_source: P1-research 2026-12-09, refs 101,203 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 3 · category: mainline · spoiler: story · entity: karma · entity-status: unspecified_ [Single source -- verify · class:community-wiki]
> see reputation/karma.md for full summary

The kill rule contradicts itself on one page: a flat "-100 for killing a non-evil NPC" row against the statement that by default no karma is lost for killing Good or Very Good characters unless their faction penalizes it. Shooting once and letting a follower kill avoids the loss.
_source: P1-research 2026-12-09, refs 101,203 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · entity: karma · entity-status: unspecified_ [Contradicted across sources -- see notes]
> see reputation/karma.md for full summary

Effects: Good karma attracts Talon Company hit squads and unlocks Fawkes and Star Paladin Cross; neutral karma enables the Impartial Mediation perk, Sergeant RL-3 and Butch, and prevents hit squads; evil karma attracts Regulator hit squads, unlocks Clover and Jericho, and lets Grouse reward slave captures. Lawbringer and Contract Killer stop only the scripted hit squads, not random ones.
_source: P1-research 2026-12-09, refs 101,203,218 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: karma, talon-company, regulators · entity-status: unspecified, unspecified, unspecified_ [Single source -- verify · class:community-wiki]
> see reputation/karma.md for full summary
> see factions/talon-company.md for full summary
> see factions/regulators.md for full summary

On PC the console command `player.getav karma` shows the exact value. Save before levels 8, 14 and 20 to get all three karma-title achievements in one playthrough.
_source: P1-research 2026-12-09, refs 101,203,107,306,326 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · entity: karma · entity-status: unspecified_ [Confirmed: 3 sources, 1 language]
> see reputation/karma.md for full summary

## Companions

> **Cross-system dependency** -- see `dependencies.md` DEP-001.
> **Cross-system dependency** -- see `dependencies.md` DEP-025.

Eight permanent companions; the party is Dogmeat plus one other. Companions level with the player (no own XP); the player gets full XP only if they deal at least 30% of the damage needed for a kill; they can die permanently, are not essential, are immune to radiation, and heal fully after combat; Dogmeat cannot use stimpaks (the player heals him in dialogue); Sergeant RL-3 repairs himself; a companion turns hostile after being damaged four times in a row; a rehired karma-gated companion does not leave if karma shifts, but Fawkes and Cross refuse to follow while karma is not good. Karma gates: Star Paladin Cross Good; Fawkes Good; Butch DeLoria Neutral; Sergeant RL-3 Neutral; Clover Evil (rehire any karma); Jericho Evil; Dogmeat and Charon any. One datamining claim says only half of the karma-gated companions hold that karma themselves in game files; unconfirmed. Per-companion detail and rehire places are in `npcs/`.
_source: P1-research 2026-12-09, refs 103,203,218 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: dogmeat, charon, sergeant-rl-3, clover, jericho, star-paladin-cross, fawkes, butch-deloria · entity-status: party, party, party, party, party, party, party, convertible_ [Single source -- verify · class:community-wiki]
> see npcs/dogmeat.md for full summary
> see npcs/charon.md for full summary
> see npcs/sergeant-rl-3.md for full summary
> see npcs/clover.md for full summary
> see npcs/jericho.md for full summary
> see npcs/star-paladin-cross.md for full summary
> see npcs/fawkes.md for full summary
> see npcs/butch-deloria.md for full summary

Temporary (quest-bound) companions: Initiate Pek, Bumble, Cherry, Shorty, Rory Maclaren, Doctor Li, Red, Sarah Lyons, Sticky, Sydney, Paladin Hoss.
_source: P1-research 2026-12-09, refs 103,218 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

## Economy: barter, caps, repair

Items are sold to merchants who have limited caps; selling to several merchants avoids running them dry; ammunition is weightless; the carry limit is about 150 + 10 x ST. Master Trader gives -25% prices.
_source: P1-research 2026-12-09, refs 200,207,219 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Barter formula (second-hand: the wiki cites the GECK wiki, which was blocked): sale value = item value x (0.45 + Barter/100 x 0.45) x modifier; buy value = item value x (1.55 - Barter/100 x 0.45) x modifier, rounded to the nearest integer; NPC Barter does not offset yours. Examples: Barter 0 sells at 45% and buys at 155%; 20: 54/146; 40: 63/137; 80: 81/119; 100: 90/110. Named discounts: Master Trader -25%; Craterside Supply -30% (after Dream Crusher); Moriarty's Saloon -10% (Gob treated well); Rivet City merchants -10% (history research); Lock and Load -20% (Economics of Violence); Federalist Lounge 10% or 50% by hacking a terminal. Barter checks: 50 for Charon's contract (2,000 to 1,000 caps) and Clover (1,000 to 500); 70 for Sergeant RL-3 (500 instead of 1,000).
_source: P1-research 2026-12-09, refs 225 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Not obtained: wiki-versus-datamined comparison (GECK pages blocked) and the doctor fee formula. [category coverage incomplete] Merchant stock, restock times, caravans, doctors' fees and the discount list are in `items/merchants.md`.

## Difficulty slider

Five levels: Very Easy, Easy, Normal, Hard, Very Hard. The setting affects only the damage multipliers in combat and the XP from combat kills (a Universal Hint System entry and a mod author's table agree).
_source: P1-research 2026-12-09, refs 434,435 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 2 languages]

| Difficulty | Player damage dealt | Damage taken by player | Player XP (combat kills) |
|---|---|---|---|
| Very Easy | 200% | 50% | 50% |
| Easy | 150% | 75% | 75% |
| Normal | 100% | 100% | 100% |
| Hard | 75% | 150% | 125% |
| Very Hard | 50% | 200% | 150% |

_source: P1-research 2026-12-09, refs 434; P4-research 2026-12-16, refs p4:16 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Second publication (P4): a 2012 blog post on Fallout 3 combat and difficulty gives the same five rows (Very Easy: enemy damage 50%, player damage 200%, XP 50%; Easy 75%, 150%, 75%; Normal 100%, 100%, 100%; Hard 150%, 75%, 125%; Very Hard 200%, 50%, 150%), where its "enemy damage" is damage the player takes and its "player damage" is damage the player deals. The row-by-row comparison with the table above was made at ingestion and every row agrees. The blog does not say whether Normal is preselected, whether the setting can be changed mid-game, or whether anything besides these multipliers (loot, enemy level) changes; it describes enemy strength as following the player's level and the level recorded when an area is first entered. It states the level cap as 20 (30 with Broken Steel). A search snippet (not opened) quoted `fDiffMultHPByPCE` = 2.25 and `fDiffMultHPToPCH` = 3 from a mod post without explanation; they are not mapped to any difficulty level here.
_source: P4-research 2026-12-16, refs p4:16 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:editorial-en]

Per the table author's testing, lowering the player-damage multiplier also lowers companion damage but raises the damage companions take; the XP multiplier seems to affect only monsters, not quests, lockpicking or hacking. The game settings behind it are `fDiffMultHPByPCVH`, `fDiffMultHPToPCVH` and `fDiffMultXPVH` (the Very Hard versions). Whether the shipped default slider position is Normal is not confirmed.
_source: P1-research 2026-12-09, refs 434 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

## Enemies (non-boss patterns)

Existence and tactics of enemy types are tagged `progression` (enemy tier 1): the persona holds them back at enemy tier 0.

Base game has 43 creatures and 63 variants. Creatures fight each other unless they share a faction (deathclaws attack mirelurks; feral ghouls do not attack glowing ghouls). The Animal Friend perk does not calm deathclaws or mirelurks (abominations). The Ghoul mask makes feral ghouls neutral.
_source: P1-research 2026-12-09, refs 305,314,328 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Confirmed: 2 sources, 1 language]

| Family | Notes (weaknesses, tactics, where met) | tier |
|---|---|---|
| Raiders | self-made spiked armor; melee and small guns, some frag grenades, flamers and missile launchers; found at most raider camps and ruins | progression |
| Talon Company mercs | come after you with good karma, or are sent by Mister Burke if you disarm the Megaton bomb; assault and laser rifles, some combat shotguns and laser pistols; camps at the Sewer waystation, south of Arlington Library and the Capitol Building | progression |
| Regulators | bounty hunters; hunt you with bad karma; Lawbringer lets you sell evil characters' fingers at Regulator HQ | progression |
| Enclave | toughest humans; energy weapons and heavier arms; camps and Vertibird drops after The Waters of Life | story |
| Super mutants | classes Super Mutant, Brute, Master (grow into Behemoths); hunting rifles, assault rifles, nail boards or sledges; at about 20 yards enter V.A.T.S. and hit the head three times; Brutes with miniguns need cover and explosives; Masters carry super sledges; hierarchy Grunt, Brute, Master, Behemoth; centaurs accompany them | progression |
| Behemoths | five in the base game, they do not respawn, about 15 ft, some wield fire hydrants; keep moving and back up while firing; a Fat Man plus 2-3 mini nukes kills one fast | progression |
| Feral ghouls | groups sprint at you; close range (combat shotgun) works; Roamers tougher; Glowing Ones irradiate you and heal nearby ferals (kill them first) | progression |
| Mirelurks | thick shell, hit the face; melee is useless without a very strong weapon; Dart Gun damage over time; Nukalurks at the Nuka-Cola plant; Hunters stronger; Kings have a softer shell and a ranged attack that can cripple the head | progression |
| Radscorpions | fast; solo ones retreat to join another; larger variants | progression |
| Yao guai | black-bear mutants that rush you, usually solo or pairs; shotguns effective, or long range if spotted early; meat gives +10% damage | progression |
| Deathclaws | level 12, 500 health, melee, fast and powerful, few areas; crippling a leg slows one and removes its leap; the hand is a gauntlet component; areas: the sanctuary, Old Olney, F. Scott Key campground, west of Canterbury Commons, Raven Rock, Mason Dixon west, Dunwich, Wheaton Armory (not the Metro); melee/unarmed parry, Paralyzing Palm at level 18+, mid to high small guns plus explosives at minimum | progression |
| Radroaches, mole rats, dogs, bloatflies | radroaches weak; dogs aggressive in groups of about three; bloatflies hard to hit, use V.A.T.S. | progression |
| Robots | Protectron: laser weapon, resistant to bullets, energy damage works; Robobrain: mind-ray cripples the head; turrets: a terminal can disable or retarget them; Mister Gutsy: plasma weapon and flamer, fight at about level 10+; Robotics Expert disables robots you sneak up on; pulse grenades disable them | progression |

_source: P1-research 2026-12-09, refs 314,315,316,328,306,301,305 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 0 · category: mainline · spoiler: story_ [Single source -- verify · class:community-wiki]

Enclave deathclaws wear control units: cripple the unit to frenzy them; the caged deathclaw at Raven Rock opens with Lockpick 50 and attacks everything.
_source: P1-research 2026-12-09, refs 315,328 · capture: web_fetch · confidence: high · enemy-tier: 3 · puzzle-tier: 1 · category: mainline · spoiler: story · entity: enclave · entity-status: unspecified_ [Confirmed: 2 sources, 1 language]
> see factions/enclave.md for full summary

Behemoth locations (achievement The Bigger They Are...): the Galaxy News Radio approach (it breaks a wall outside the building during the GNR quest), the Evergreen Mills raider camp (held in an electric enclosure beside the train tracks; destroy the generator and it escapes), the Capitol Building main room (with Talon Company mercs already fighting it), Takoma Industrial north of the factory (use the artillery button), and Jury Street station (rescue the teddy bear from its shopping-cart prison to make it spawn). The GNR behemoth can be killed by the Brotherhood of Steel ("your freebie"). Sources differ on exact positions at Takoma and Jury Street.
_source: P1-research 2026-12-09, refs 306,309,326 · capture: web_fetch · confidence: high · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · achievement: the-bigger-they-are · achievement-hidden: unknown · trigger_type: collection_ [Confirmed: 3 sources, 1 language]

Super mutants: only Fawkes and Uncle Leo are non-hostile; they kidnap humans to infect at Vault 87 (story-tier origin).
_source: P1-research 2026-12-09, refs 316 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 0 · category: lore · spoiler: story · entity: super-mutants · entity-status: unspecified_ [Single source -- verify · class:community-wiki]
> see factions/super-mutants.md for full summary

Slayer of Beasts counts ants, deathclaws, dogs, mirelurks, mole rats, radroaches, super mutants and yao guai (the achievement text says "creatures" but the TrueAchievements list includes super mutants).
_source: P1-research 2026-12-09, refs 306 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · achievement: slayer-of-beasts · achievement-hidden: unknown · trigger_type: threshold_ [Single source -- verify · class:editorial-en]

Named fights found in the sources: Colonel Autumn (a 10mm pistol in The Waters of Life, a laser pistol in the Jefferson Memorial rotunda with several gatling-laser Enclave soldiers; no weaknesses stated), Commander Jabsco (Occam's Razor, Fort Bannister), Smiling Jack (The Terrible Shotgun), the AntAgonizer and the Mechanist (choice fights), Mirelurk kings and the ant queen (Those!). Liberty Prime is not an enemy: walk behind him and he clears the route. President Eden has no combat. Gaps: no centaur, giant-ant, fire-ant, Sentry bot or Outcast data; no tactics page for Eden or Liberty Prime.
_source: P1-research 2026-12-09, refs 302,306,329 · capture: web_fetch · confidence: medium · enemy-tier: 3 · puzzle-tier: 0 · category: mainline · spoiler: story · entity: colonel-autumn, president-eden · entity-status: hostile, hostile_ [Single source -- verify · class:community-wiki]
> see npcs/colonel-autumn.md for full summary
> see npcs/president-eden.md for full summary

## Patch awareness

Player-supplied version: 1.7.0.4 (Steam GOTY, build 14365463). Unofficial community patches and their changes are a separate stand-alone topic (see `settings.md`).
