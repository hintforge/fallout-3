# Fallout 3 -- Consumables (chems, radiation items, Quantum)

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**research_run:** P1 2026-12-09 (addiction rules, radiation items); P4 2026-12-16 (food, drink, alcohol, chem and medical item tables, addiction numbers row by row, cures; source numbers resolve in `sources/p4_references.md`)

What this file covers: the addiction and withdrawal rules and the radiation items. System rules are in `mechanics.md`; Nuka-Cola Quantum details in `items/collectibles.md`. Source numbers resolve in `sources/p1_references.md`.

## Withdrawal table (Fallout 3)

| Chem | Withdrawal penalty |
|---|---|
| Buffout | -1 EN, -1 ST |
| Jet | -1 AG, -1 CH |
| Ultrajet | -2 AG, -1 PE, -1 ST |
| Mentats | -1 IN, -1 PE (plain only; flavored Mentats are not addictive) |
| Psycho | -1 EN, -1 PE |
| Med-X | -1 AG, -1 IN |
| Ant nectar | -2 ST (plain only) |
| Nuka-Cola Quantum | -1 CH and -15 radiation resistance |
| Alcohol | -1 AG, -1 CH |

_source: P1-research 2026-12-09, refs 210 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

(The table is almost identical to the same page's Fallout: New Vegas table and was not checked against Fallout 3 game files; no second publication was found, so the exact numbers are a hypothesis. The page's two columns were compared row by row: 11 of 12 shared rows are identical, Ultrajet differs (Strength penalty -1 for Fallout 3, -2 for New Vegas, which matches the row above), and the Quantum row exists only for Fallout 3; the wiki is still the only publication for the numbers. The full numbers are under "Addiction numbers row by row (P4)" below.)

Addiction is permanent until cured (doctor in Megaton, or the "My First Laboratory" house improvement); Chem Resistant halves the chance; Chemist doubles chem duration. One source (an Unofficial Patch changelog, third-party territory) says plain Mentats had a 0% addiction chance in vanilla; P4 found that neither the wiki's addiction page (plain Mentats: 5% risk, 30 accumulated points) nor SuperCheats supports it, so the 0% claim is open.
_source: P1-research 2026-12-09, refs 200,210,413 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]

## Radiation items

> **Cross-system dependency** -- see `dependencies.md` DEP-011.
> **Cross-system dependency** -- see `dependencies.md` DEP-012.

RadAway lowers accumulated radiation by a Medicine-scaled amount (page maximum 150 rads); Rad-X grants resistance scaled by Medicine, does not stack and applies to all sources; neither is addictive. A doctor removes all rads for 100 caps. See the staging table in `mechanics.md`.
_source: P1-research 2026-12-09, refs 210,220,223 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Chems, medical items, food and drink (P4)

Source: the wiki's "Fallout 3 consumables" page (entry 3 in `sources/p4_references.md`; columns Name | Weight | Value | Effect | Addiction | Form ID; "items in italics are only available through add-ons"), with SuperCheats' items page (entry 18) as the second publication. HP and radiation numbers are as printed. The chem table assumes a Medicine skill of 100, and "effectiveness will be lower than stated numbers for most drugs" below it; which skill or perk scales each effect is not stated unless a line says so. The wiki page has 49 food rows, 14 drink rows, 18 chem rows and 2 miscellaneous rows (83); 12 are add-on rows (listed at the end), so 71 base rows are expected and 71 are listed. SuperCheats lists 5 alcohol, 14 chem and 52 food and drink rows; its totals differ because it files drinks, nectar and Quantum under "Food" and omits Sweetroll, Slop-type and add-on items; no row of the wiki's base list is missing from it. Vendors: see `items/merchants.md` (most merchants stock several stimpaks; Doc Hoff's caravan and the doctors sell chems; hunters sell food); where each item is first sold or found is unknown. Rows are split by how the two publications compare; the table in "Where the wiki and SuperCheats disagree" below names each differing field.
_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Food sanitizer: +20% to HP values, radiation unchanged; it has a weight of 7 and must be kept in the player's inventory to work; it is the reward of the quest The Wasteland Survival Guide. (The page prints the sanitizer values in parentheses; the tables below carry the base numbers.)
_source: P4-research 2026-12-16, refs p4:3 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Chem durations: "4 min" is the page's number; the Action Points page says the AP chems' durations are doubled with the Chemist perk. The wiki table names the addiction type per chem; the chance numbers are in the addiction table below.
_source: P4-research 2026-12-16, refs p4:3,14 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

### Chems (12 base rows; the four other base rows of the page's chem list are in "Medical and aid")

Chems, confirmed rows (6; the checked fields agree with SuperCheats):

| Name | Effect (page, Medicine 100) | Duration | Addiction (page) | Wt | Value | Form ID |
|---|---|---|---|---|---|---|
| Jet | +30 AP | 4 min | Jet addiction | 0 | 20 | 00015164 |
| Ultrajet | +40 AP | 4 min | Ultrajet addiction | 0 | 50 | 000C9CF4 |
| Mentats | +5 INT, +5 PER | 4 min | Mentats addiction | 0 | 20 | 00015165 |
| Med-X | +25 Damage Resistance | 4 min | Med-X addiction | 0 | 20 | 00050F8F |
| Psycho | +25% damage | 4 min | Psycho addiction | 0 | 20 | 00015166 |
| Ant nectar | -2 INT, -2 CHR, +4 STR | 4 min | Ant nectar addiction | 0.25 | 20 | 00031020 |

_source: P4-research 2026-12-16, refs p4:3,14,18 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Chems, sources disagree (6 rows): Buffout's HP bonus is 60 on the wiki and 30 on SuperCheats; Berry, Grape and Orange Mentats have no addiction on the wiki and are listed addictive by SuperCheats (Grape Mentats also raises Barter by 2 to 10 per the Barter page); Fire ant nectar is 4 minutes with no addiction on the wiki and 2 minutes, addictive on SuperCheats; Ant queen pheromones' Intelligence is -3 on the wiki and -1 on SuperCheats.

| Name | Effect (page, Medicine 100) | Duration | Addiction (page) | Wt | Value | Form ID |
|---|---|---|---|---|---|---|
| Buffout | +60 HP, +3 END, +2 STR | 4 min | Buffout addiction | 0 | 20 | 00015163 |
| Berry Mentats | +5 INT | 4 min | none | 0 | 20 | 000BF7C6 |
| Grape Mentats | +5 CHR | 4 min | none | 0 | 20 | 000BF7C5 |
| Orange Mentats | +5 PER | 4 min | none | 0 | 20 | 000BF7C7 |
| Fire ant nectar | +25 Fire Resistance, -3 INT, +4 AGL | 4 min | none | 1 | 20 | 00085ABB |
| Ant queen pheromones | -3 PER, -3 INT, +3 CHR | 4 min | none | 1 | 75 | 00033068 |

_source: P4-research 2026-12-16, refs p4:3,10,18 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

### Medical and aid (5 base rows)

Medical items, confirmed rows (2): Blood pack heals +1 HP, or +20 HP with the Hematophage perk (weight 1, value 5, Form ID 00034051). The Stealth Boy gives +100 Sneak and +75 Stealth Field for 2 minutes (weight 1, value 100, Form ID 00043E94); the page treats it as an item "treated as [edible] in Fallout 3 in terms of gameplay mechanics".
_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Medical items, sources disagree (3 rows): the wiki gives the Medicine-100 values; SuperCheats gives lower figures, consistent with Medicine scaling (an unverified reading).

| Name | Effect (page, Medicine 100) | Duration | Addiction | Wt | Value | Scales with | Form ID | SuperCheats |
|---|---|---|---|---|---|---|---|---|
| Stimpak | +90 HP | instant | none | 0 | 25 | Medicine; Fast Metabolism +20% (P1 rule) | 00015169 | Health 30 |
| RadAway | -150 radiation | instant | none | 0 | 20 | Medicine (P1 rule) | 00015167 | "Removes 50 Rads" |
| Rad-X | +75% Radiation Resistance | 4 min | none | 0 | 20 | Medicine (P1 rule) | 00015168 | Radiation Resistance 25% (4 mins) |

_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

RadAway's cap is unsettled: the wiki table says -150 at Medicine 100, SuperCheats says "Removes 50 Rads" with no Medicine statement, and an earlier search snippet said 60 to 110. The wiki's note that its table assumes Medicine 100 makes 150 the maximum at 100 and the other figures lower-skill values, but no page states the scaling formula. Stimpak and Rad-X differ in the same direction (90 versus 30; 75% versus 25%).
_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

### Food (base rows; the add-on rows are at the end)

Food, confirmed rows (HP gained and radiation added as printed; "-" before Rad means radiation removed; all weigh 1; no addiction and no duration unless shown):

| Name | Value | Effect | Form ID |
|---|---|---|---|
| Ant meat | 4 | +3 Rad, +5 HP | 0003C345 |
| BlamCo Mac & Cheese | 5 | +3 Rad, +5 HP | 0008C556 |
| Bloatfly meat | 4 | +3 Rad, +5 HP | 0007C10D |
| Brahmin steak | 5 | +3 Rad, +5 HP | 00015198 |
| Bubblegum | 1 | +1 Rad, +1 HP | 0008C560 |
| Cave fungus | 50 | -10 Rad, +5 HP | 00038E0C |
| Cram | 5 | +3 Rad, +5 HP | 0008C552 |
| Crispy squirrel bits | 5 | +3 Rad, +5 HP | 00031948 |
| Crunchy mutfruit | 5 | +3 Rad, +5 HP | 0001519C |
| Dandy Boy Apples | 5 | +3 Rad, +5 HP | 0008C554 |
| Dog meat | 4 | +3 Rad, +5 HP | 00034050 |
| Fancy Lad Snack Cakes | 5 | +3 Rad, +5 HP | 0008C55A |
| Fresh apple | 5 | +10 HP | 00015196 |
| Fresh carrot | 5 | +10 HP | 00015199 |
| Fresh pear | 5 | +10 HP | 0001519F |
| Fresh potato | 5 | +10 HP | 000151A0 |
| Gum drops | 2 | +1 Rad, +1 HP | 0008C564 |
| Hatchling mirelurk meat | 4 | +3 Rad, +5 HP | 00065175 |
| Human flesh | 0 | +10 Rad, +25 HP | 0003404F |
| Iguana bits | 5 | +3 Rad, +5 HP | 0001519A |
| Iguana-on-a-stick | 5 | +3 Rad, +5 HP | 0001519B |
| InstaMash | 5 | +3 Rad, +5 HP | 0008C558 |
| Junk food | 5 | +3 Rad, +5 HP | 0003359C |
| Mirelurk cakes | 5 | +3 Rad, +5 HP | 0003404D |
| Mississippi Quantum pie | 20 | +5 Rad, +20 max AP, -1 INT, +1 STR (4 minutes on SuperCheats) | 00049076 |
| Mole rat meat | 4 | +3 Rad, +5 HP | 0003404C |
| Mutfruit | 5 | +3 Rad, +5 HP | 00034049 |
| Noodles | 5 | +3 Rad, +5 HP | 0001519D |
| Nukalurk meat | 7 | +5 Rad, +10 AP, +20 HP | 00095F48 |
| Pork n' Beans | 5 | +3 Rad, +5 HP | 0008C55E |
| Potato Crisps | 5 | +3 Rad, +5 HP | 0008C562 |
| Salisbury Steak | 5 | +3 Rad, +5 HP | 000293A9 |
| Squirrel stew | 5 | +3 Rad, +5 HP | 0003194A |
| Strange meat | 2 | +3 Rad, +5 HP | 0002E376 |
| Strange meat pie | 2 | +3 Rad, +5 HP | 0007E173 |
| Sugar Bombs | 5 | +3 Rad, +5 HP | 0008C551 |
| YumYum Deviled Eggs | 5 | +3 Rad, +5 HP | 0008C55C |

_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Food, sources disagree (6 rows; all weigh 1): Mirelurk meat's radiation is 2 on the wiki and 3 on SuperCheats; Mole rat wonder meat's value is 20 and 5; Radroach meat's radiation 3 and 2; Squirrel on a stick's radiation 2 and 3; Softshell mirelurk meat's HP 30 and 5; Yao guai meat's value 30 and 5 (SuperCheats gives its damage bonus as 10% for 2 minutes).

| Name | Value | Effect | Form ID |
|---|---|---|---|
| Mirelurk meat | 20 | +2 Rad, +20 HP | 0003404E |
| Mole rat wonder meat | 20 | +3 Rad, +20 HP | 000ABD17 |
| Radroach meat | 4 | +3 Rad, +5 HP | 0009C957 |
| Squirrel on a stick | 5 | +2 Rad, +5 HP | 00031949 |
| Softshell mirelurk meat | 30 | +3 Rad, +30 HP | 000552CE |
| Yao guai meat | 30 | +10% damage, +10 Rad, +10 HP | 0003404B |

_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

Sweetroll (weight 1, value 5, +5 HP, Form ID 00030A23) is on the wiki page and not on SuperCheats'.
_source: P4-research 2026-12-16, refs p4:3 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

### Drinks, alcohol and Nuka-Cola

Drinks (2 base rows, weight 1): Dirty water (value 10, +6 Rad, +10 HP, Form ID 000151A4) and Purified water (value 20, +20 HP, Form ID 000151A3).
_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Alcohol (5 base rows, all weight 1, all with one shared "Alcohol addiction"; each gives +1 CHR, -1 INT, +1 STR for 4 minutes): Beer (value 2, Form ID 00015197), Scotch (10, 000151A1), Vodka (20, 00032C74), Whiskey (10, 00032C75), Wine (10, 0003404A).
_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

Nuka-Cola drinks, sources disagree (3 rows; all weigh 1): Nuka-Cola is value 20, +2 Rad, +10 HP, no addiction (SuperCheats: 3 Rad); Ice cold Nuka-Cola is value 20, +3 Rad, +20 HP, +1 bottle cap (SuperCheats: value 2); Nuka-Cola Quantum is value 30, +6 Rad, +20 AP, with its own "Nuka-Cola Quantum addiction" (SuperCheats: 10 Rad, addictive, value 30). The wiki's Quantum AP duration is 4 minutes, doubled with Chemist. The only other base-game items made from a Quantum are the Nuka-grenade (`items/weapons.md`) and the Mississippi Quantum pie (food table above; `items/collectibles.md`).
_source: P4-research 2026-12-16, refs p4:3,14,18 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

### Addiction numbers row by row (P4)

Source: the wiki's "Addiction" page, Fallout 3 section, against its own New Vegas table on the same page (entry 4; one publication; the held withdrawal table above was not opened). How the page defines the numbers: "Risk is a base chance of addiction per use, and only applies to alcohol items in Fallout 3. UMON is an accumulating chance of addiction. Duration is the length of time required to pass without consuming the drug for the accumulated UMON value to be reduced." "An accumulated value of 75 seems to equate to +1% addiction chance (added, not multiplied), whereas a value of 175 seems to be equivalent to a +100% chance" (the page's own hedge, "seems"). "Items not listed in this table are not addictive in Fallout 3; this includes Rad-X, RadAway, and some other substances."
_source: P4-research 2026-12-16, refs p4:4 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

| Item (class) | Fallout 3 page: risk / duration / UMON / withdrawal | New Vegas page: same fields | Same? |
|---|---|---|---|
| Buffout (chem) | 10% / 30 h / 30 / -1 END, -1 STR | identical | yes |
| Jet (chem) | 20% / 30 h / 30 / -1 AGL, -1 CHR | identical | yes |
| Ultrajet (chem) | 20% / 48 mins / 12 / -2 AGL, -1 PER, -1 STR | 20% / 0.8 h (48 min) / 12 / -2 AGL, -1 PER, -2 STR | no: STR penalty -1 (Fallout 3) versus -2 (New Vegas) |
| Mentats, plain (chem) | 5% / 30 h / 30 / -1 INT, -1 PER; footnote: only plain Mentats, the Berry, Orange and Grape variants are nonaddictive | identical row | yes |
| Beer (alcohol) | 5% / n/a / n/a / -1 AGL, -1 CHR | identical | yes |
| Vodka | 10% / n/a / n/a / -1 AGL, -1 CHR | identical | yes |
| Wine | 5% / n/a / n/a / -1 AGL, -1 CHR | identical | yes |
| Scotch | 10% / n/a / n/a / -1 AGL, -1 CHR | identical | yes |
| Whiskey | 10% / n/a / n/a / -1 AGL, -1 CHR | identical | yes |
| Psycho (chem) | 10% / 30 h / 30 / -1 END, -1 PER | identical | yes |
| Med-X (chem) | 10% / 30 h / 30 / -1 AGL, -1 INT | identical | yes |
| Ant nectar, plain (chem) | 5% / 1 hour / 20 / -2 STR; footnote: only plain ant nectar, Fire ant nectar is nonaddictive | identical (New Vegas also lists Fire ant nectar as 5% with no addiction type) | yes |
| Nuka-Cola Quantum (class: food) | 10% / 48 mins / 12 / -1 CHR, -15 Radiation Resistance | not in the New Vegas table | Fallout 3 only |

_source: P4-research 2026-12-16, refs p4:4 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Result: the Fallout 3 column matches the New Vegas column on 11 of 12 shared rows; Ultrajet differs in the Strength penalty, and the Quantum row exists only for Fallout 3. That the two games' numbers are identical is also what a copy would produce, so the match does not prove independence. SuperCheats' items page gives only yes or no and contradicts the wiki on four rows (Berry, Grape and Orange Mentats and Fire ant nectar listed addictive); it gives no chances or withdrawals. Both pages list plain Mentats as addictive, so the patch-changelog claim of a 0% chance is not supported by either.
_source: P4-research 2026-12-16, refs p4:4,18 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

Cures and rules: addiction in Fallout 3 "is permanent"; a doctor cures it for caps (50 caps): Doc Church (Megaton), Doctor Preston (Rivet City), Doctor Barrows (Underworld), Cutter (Paradise Falls), Doctor Banfield (Tenpenny Tower), Red (Big Town), Lucy (Little Lamplight) and the random wasteland doctor; Sawbones (Citadel) also, for 50 caps; Butcher (Ranger compound) cannot. Doctors cure radiation for 100 caps (same list, without Sawbones). House improvement: "Owning a house in either Megaton or Tenpenny Tower enables no-cost addiction removal if the My First Laboratory house improvement is installed".
_source: P4-research 2026-12-16, refs p4:4,9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Mothership Zeta's healing archways also remove addictions.
_source: P4-research 2026-12-16, refs p4:4 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Stacking and replacement: no page says whether chem effects stack or replace; the AP table lists separate stacking sources (Jet, Ultrajet, Nuka-Cola Quantum, Nukalurk meat and Mississippi Quantum pie all add to a stated 280 AP maximum), which shows those AP effects stack with each other. Shared addictions: all five alcohols share "Alcohol addiction"; Buffout, Jet, Ultrajet, Mentats, Psycho, Med-X, Ant nectar and Nuka-Cola Quantum each have their own named addiction. The doctor's fee for healing hit points and limbs is not on any page read.
_source: P4-research 2026-12-16, refs p4:3,14 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

### Add-on consumable rows seen (names only, not researched)

The wiki consumables page lists add-on rows without saying which add-on; each is placed here by the add-on's own item list read at P3. Mothership Zeta: Alien squid food, Alien worm food, Adapted biogel, Alien biogel, Alien epoxy.
_source: P4-research 2026-12-16, refs p4:3 and p3:801 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

Point Lookout: Refined punga fruit, Wild punga fruit and Moonshine. The Punga Power! perk raises the radiation reduction of punga fruit (Wild punga -1 to -5; Refined punga -2 to -15).
_source: P4-research 2026-12-16, refs p4:3 and p3:601 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:community-wiki]

The Pitt: Slop.
_source: P4-research 2026-12-16, refs p4:3 and p3:201 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Broken Steel: Aqua Cura, Aqua Pura, Holy water.
_source: P4-research 2026-12-16, refs p4:3 and p3:405 · capture: web_fetch · confidence: medium · enemy-tier: 2 · puzzle-tier: 2 · category: mainline · spoiler: dlc:broken-steel_ [Single source -- verify · class:community-wiki]

### Where the wiki and SuperCheats disagree (consumables)

The differing fields are in the "sources disagree" tables above and are not repeated here.
_source: P4-research 2026-12-16, refs p4:3,18 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Contradicted across sources -- see notes]

## Other

Blood packs heal 1 HP unless the Hematophage perk is learned (20 HP). Fast Metabolism gives +20% HP from stimpaks; stimpaks cannot be used on Dogmeat (the player heals him in dialogue). Cannibal heals 25 HP per corpse eaten at -1 karma each.
_source: P1-research 2026-12-09, refs 200,218 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]
