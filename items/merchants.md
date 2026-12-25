# Fallout 3 -- Merchants, caravans, repairers and doctors

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24
**research_run:** P4 2026-12-16 (one wiki page set plus SuperCheats' trade-caravans page; source numbers resolve in `sources/p4_references.md`)

Who sells, repairs and heals, where, when, and at what price rules. Source: the wiki's "Fallout 3 merchants" page (entry 7; rendered text plus its wikitext for the stock columns), with the Repair, doctors and Barter pages (8, 9, 10) from the same wiki (one publication) and SuperCheats' trade-caravans page (19), which also lists the four caravans. Every row is one publication except the four caravan rows. Caps on hand come from the game files (below); the page itself says only that investing raises a caravan's caps. The page does not claim to be complete: its text says "The content is not described in full detail on this page". It names 50 individual merchants (45 base-game, 5 add-on rows marked by add-on icons), 4 caravan merchants and 4 random-encounter groups; the source states 45 base-game named merchants listed, but a count of the rows written gives 44 (43 table rows and Moira Brown as her own line; one named merchant is missing or the count is off by one, not resolved), plus the 4 caravans and the 4 groups. Where each item sold is first found is covered in `items/weapons.md`, `items/armor.md`, `items/ammo.md` and `items/consumables.md` (mostly unknown).
_source: P4-research 2026-12-16, refs p4:7,19 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Rules that apply to every merchant

> **Cross-system dependency** -- see `dependencies.md` DEP-010.
> **Cross-system dependency** -- see `dependencies.md` DEP-011.
> **Cross-system dependency** -- see `dependencies.md` DEP-012.
> **Cross-system dependency** -- see `dependencies.md` DEP-015.
> **Cross-system dependency** -- see `dependencies.md` DEP-019.

Caps on hand follow the player's level, in three sizes (the "Caps" column below). Small: 50 from level 1, 75 from 5, 100 from 10, 150 from 16. Medium: 150, 200 from 5, 250 from 10, 300 from 15. Large: 250, 350 from 5, 400 from 10, 450 from 15. A random 11 to 99 caps come on top. Two people who share a shop share one purse. "unknown" = no such list was found for that merchant.
_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Restock: "Merchants will have a new inventory at 12:00 AM every Sunday and Wednesday. This does not apply to merchants who offer only services." Items sold to a merchant stay in its inventory until the restock; most specialist merchants (doctors) do not show items outside their specialty, so an item sold to one in error cannot be bought back. The stock categories on the page are Aid (which includes food, drink and chems), Ammo, Apparel, Misc (not defined on the page) and Weapons. Prices are the same in every shop, modified by Barter and the discounts below. Inventories scale with the player's level, "although certain advanced items such as power armor and plasma weapons will not normally be available". The vast majority of merchants "will stock several stimpaks". Hunters (a random encounter) sell food; Grouse sells Mesmetron power cells only.
_source: P4-research 2026-12-16, refs p4:7,10 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Named merchants (base game)

Columns are the page's: Place, Hours, Medical (a doctor), Rents (a room), "Repairs to" (the highest condition the merchant restores), Stock (the five categories ticked on the page's wikitext) and the page's loss or safe-point notes. "unknown" = the page says nothing. The `missable` column is yes where the page says the merchant can be lost; the tier column carries the strictest tier of anything the row names (the merchant's place, a quest or an NPC).

| Name | Place | Hours | Medical | Rents | Repairs to | Stock | Caps | Lost / safe-point (page) | missable | tier |
|---|---|---|---|---|---|---|---|---|---|---|
| Ahzrukhal | The Ninth Circle | 8am-8pm | no | no | no | Aid | small | unknown | no | none |
| Angela Staley | Gary's Galley | 8am-8pm | no | no | no | Aid | small | unknown | no | none |
| Anthony Ling | New Urban Apparel | 8am-8pm | no | no | no | Apparel | large | unknown | no | none |
| Bannon | Potomac Attire | 8am-8pm | no | no | 49% | Apparel | medium | unknown | no | none |
| Barrows | The Chop Shop (Underworld) | 8am-8pm | yes | no | no | Aid | small | unknown | no | none |
| Belle Bonny | The Muddy Rudder | 8am-8pm | no | no | no | none ticked | small | unknown | no | none |
| Bessie Lynn | New Urban Apparel | 8am-8pm | no | no | no | Apparel | large | unknown | no | none |
| Mister Buckingham | Weatherly Hotel | 24h | no | yes | no | Aid | small | unknown | no | none |
| Butcher | Ranger compound (starts at the Statesman Hotel) | 24h | yes (page icon) | no | no | none shown (cells inconsistent) | unknown | does not provide services unless rescued (Reilly's Rangers) | no | progression |
| Carol | Carol's Place | 8am-8pm | no | yes | no | none ticked | unknown | unknown | no | none |
| Doc Church | Megaton clinic | 24h | yes | no | no | Aid | small | unknown | no | none |
| Cindy Cantelli | A Quick Fix | 8am-8pm | no | no | no | Aid | small | unknown | no | none |
| Cutter | Cutter's clinic (Paradise Falls) | 24h | yes | no | no | Aid | small | entry to Paradise Falls needed | no | none |
| Donovan | Ranger compound (starts at the Statesman Hotel) | 24h | no | no | 47% | cells inconsistent (icons "no", sort values 1) | unknown | does not provide services unless rescued | no | progression |
| Durga (Knight Captain) | The Citadel | 24h | no | no | 50% | Ammo, Apparel, Weapons | large | Citadel reached after The Waters of Life | no | progression |
| Eclair | Spelunkers | 8am-8pm | no | no | no | Aid | small | unknown | no | none |
| Flak | Flak 'N Shrapnel's | 8am-8pm | no | no | 49% | Ammo, Apparel, Weapons | large | unknown | no | none |
| Gary Staley | Gary's Galley | 8am-8pm | no | no | no | Aid | small | unknown | no | none |
| Gob | Moriarty's Saloon | 8am-8pm | no | no | no | Aid | small | 10% discount if treated nicely | no | none |
| Greta | Carol's Place | 8am-8pm | no | yes | no | Aid | small | unknown | no | none |
| Grouse | Paradise Falls | 8am-8pm | no | no | no | Ammo: Mesmetron power cells only | unknown | killed in some quest outcomes (the unique-weapon page: the Mesmetron can be obtained by killing him) | yes | progression |
| Gustavo | Tenpenny Tower | 24h | no | no | no | Ammo, Weapons | medium | unknown | no | none |
| Jenny Stahl | The Brass Lantern | 8am-8pm | no | no | no | Aid | small | unknown | no | none |
| Joe Porter | Porter's Cafe | 24h | no | no | no | Aid | medium | unknown | no | none |
| Julius Banfield | Tenpenny Tower | 24h | yes | no | no | Aid | small | unknown | no | none |
| Karl | Meresti Metro station | 8am-8pm | no | no | no | Ammo, Misc, Weapons | medium | unknown | no | none |
| Knick Knack | Souvenir shop (Little Lamplight) | 8am-8pm | no | no | no (Repair skill 15 per the Repair page, but the merchants page shows no repair) | Misc | medium | unknown | no | none |
| Leo Stahl | Megaton | 8am-8pm | no | no | no | Aid | small | unknown; what happens to Megaton's merchants if the bomb is detonated is not stated on the page read | no | none |
| Lucy | Little Lamplight office building | 8am-8pm | yes | no | no | none ticked | unknown | Little Lamplight access needed | no | none |
| Lydia Montenegro | Boutique Le Chic (Tenpenny Tower) | 8am-8pm | no | no | no | Aid, Misc | large | unknown | no | none |
| Margaret Primrose | Cafe Beau Monde | 8am-8pm | no | no | no | Aid | small | unknown | no | none |
| Michael Masters | Boutique Le Chic | 8am-8pm | no | no | no | Aid, Ammo, Apparel, Misc, Weapons | large | unknown | no | none |
| Preston | Rivet City clinic | 8am-8pm | yes | no | no | Aid | small | unknown | no | none |
| Pronto | Lock and Load (Paradise Falls) | 24h | no | no | 51% | Ammo, Weapons | unknown | 20% discount after Economics of Violence | no | progression |
| Red | Red's clinic (Big Town) | 24h | yes | no | no | Misc | small | rescue needed (Big Trouble in Big Town) | no | progression |
| Sawbones | The Citadel | 24h | yes | no | no | none ticked | unknown | a robot; must be repaired first | no | progression |
| Seagrave Holmes | Rivet City Supply | 8am-8pm | no | no | no | Ammo, Apparel, Misc, Weapons | medium | 10% discount depends on the Council Seat choice | no | progression |
| Shakes | Federalist Lounge | 24h | no | no | no | Aid | small | 10% or 50% discount by hacking the terminal | no | none |
| Shrapnel | Flak 'N Shrapnel's | 8am-8pm | no | no | 49% | Ammo, Apparel, Weapons | large | unknown | no | none |
| Smiling Jack | Evergreen Mills | 24h | no | no | 49% | Ammo, Weapons | large | carries The Terrible Shotgun | no | progression |
| Grandma Sparkle | Wilhelm's Wharf | 8am-8pm | no | no | no | Aid, Misc, Weapons | unknown | unknown | no | none |
| Sydney | The Ninth Circle | 24h | no | no | no | Ammo, Weapons | large | carries Sydney's 10mm "Ultra" SMG; may die in Stealing Independence | yes | progression |
| Tulip | Underworld Outfitters (Underworld) | 8am-8pm | no | no | no | Aid, Ammo, Apparel, Weapons | large | sells the Railway rifle schematic | no | none |
| Vera Weatherly | Weatherly Hotel | 8am-8pm | no | yes | no | Aid | small | unknown | no | none |

_source: P4-research 2026-12-16, refs p4:7,8,9,6,10,11 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Single source -- verify · class:community-wiki]

The Stock column is the wiki's, and the shop lists in the game files go further: Knick Knack and Lydia Montenegro also sell weapons and armor, and Gustavo, Pronto, Smiling Jack and Karl also sell armor. Grandma Sparkle is ticked for weapons above but is not among the sellers on those lists (`items/weapons.md`, `items/armor.md`).
_source: Data/Fallout3.esm (installed game files), P4-research 2026-12-24, refs p4:7 · capture: web_fetch · confidence: low · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Contradicted across sources -- see notes]

Moira Brown (Craterside Supply in Megaton; the Repair page also lists her under Underworld): hours 8am-8pm, not a doctor, no rooms, repairs to 72% (her Repair skill runs from 24 to 54), stock Aid, Ammo, Apparel, Misc and Weapons; 30% discount after the Dream Crusher perk.
_source: P4-research 2026-12-16, refs p4:7,8,10 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · entity: moira-brown · entity-status: friendly_ [Single source -- verify · class:community-wiki]
> see npcs/moira-brown.md for full summary

## Caravan merchants (4)

Goods, schematics, route, investment cost and structure agree between the wiki and SuperCheats. Repair skill runs from the base value to the value after full investment; "repairs up to" is the page's limit after full investment; "present" is what SuperCheats lists as the item you receive for 700 caps of investment in total.

| Name | Goods | Schematic sold | Repair skill base / full investment | Repairs up to | SuperCheats "present" | Status |
|---|---|---|---|---|---|---|
| Doc Hoff | Chems | Nuka-grenade | 15 / 65 | 79% | Stimpak x5 | can die on the route |
| Crazy Wolfgang | Junk | Rock-It Launcher | 15 / 75 | 85% | Stealth Boy x5 | can die |
| Crow | Armor | none | 15 / 65 | 79% | Crow's Eyebot helmet | can die |
| Lucky Harith | Weapons and ammunition | Shishkebab | 20 / 70 (both include +5 from the outfit) | 82% | Mini nuke | can die |

_source: P4-research 2026-12-16, refs p4:7,19 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · missable: yes_ [Confirmed: 2 sources, 1 language]

Route, in the same order on both pages: Canterbury Commons; Temple of the Union; Agatha's house; Paradise Falls; Arefu; Evergreen Mills; Megaton; Rivet City. Travel order: Doc Hoff, then Crazy Wolfgang, Crow, Lucky Harith. Investment: Uncle Roe at Canterbury Commons, two investments per merchant, 200 then 500 caps (100 then 250 with Master Trader); investing widens stock quality and caps and raises Repair. Attacking any caravan merchant makes all four refuse to trade.
_source: P4-research 2026-12-16, refs p4:7,19 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · missable: yes_ [Confirmed: 2 sources, 1 language]

Death: the caravan merchants can be killed on their route (deathclaws, yao guai, Enclave, raiders, super mutants).
_source: P4-research 2026-12-16, refs p4:7 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression · missable: yes_ [Single source -- verify · class:community-wiki]

A dead merchant's stock never restocks on the brahmin; ask Uncle Roe to invest as a check (not possible if the merchant is dead). The safe point is not a day but "early in the game": the page calls the caravans "a temporary system of bartering meant to be used early in the game". Known bug: after patch 1.4 on a new PC game the merchants may appear without guard or brahmin.
_source: P4-research 2026-12-16, refs p4:7 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · missable: yes_ [Single source -- verify · class:community-wiki]

Schematic sellers: Bottlecap mine, Knick Knack; Dart gun, Michael Masters or Lydia Montenegro (Boutique Le Chic); Nuka-grenade, Doc Hoff; Railway rifle, Tulip (Underworld Outfitters); Rock-It Launcher, Crazy Wolfgang and Moira Brown (Craterside Supply); Shishkebab, Lucky Harith; Deathclaw gauntlet, none sold. The caravan page agrees on Doc Hoff and the Nuka-grenade, Crazy Wolfgang and the Rock-It Launcher, Lucky Harith and the Shishkebab, and that Crow sells no schematic. These agree with the sellers in `items/materials.md`. The seven schematic weapons are the Weaponsmith set.
_source: P4-research 2026-12-16, refs p4:11,7,19 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none · achievement: weaponsmith · achievement-hidden: unknown · trigger_type: collection_ [Confirmed: 2 sources, 1 language]

## Random-encounter and scavenger vendors (4 groups)

| Group | Stock | Notes |
|---|---|---|
| Wasteland doctors | Medical, Aid | random encounter; heal and cure for the standard fees |
| Wasteland junkies | Aid; other categories unknown (the page marks "?") | random encounter |
| Wasteland scavengers | Repair (no percentage given), Aid, Ammo, Apparel, Misc, Weapons | carry inventory on their person; may have pets and heavy weapons and be dangerous at low level |
| Hunters | Aid, Misc (cells malformed) | food vendors, random encounter |

_source: P4-research 2026-12-16, refs p4:7,9 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Repair: who repairs and how far (all repairers named on the merchants and Repair pages)

The Repair page gives each repairer's Repair skill; the merchants page gives "Repairs to"; the formula (40 + 3 x Repair / 5) is in `mechanics.md`. Repair prices: no page gives a formula; the only thing in the game files is a cost setting of 2, so save first and compare what two merchants ask. The skill-to-limit pairs in the first rows agree with the formula; the last row's limits are computed from the formula, not stated by a page.

| Repairer | Place | Repair skill (Repair page) | Repairs to (merchants page) | tier |
|---|---|---|---|---|
| Bannon | Potomac Attire | 15 or 16 | 49% | none |
| Donovan | Ranger compound (Statesman Hotel before rescue) | 12 or 13 | 47% | progression |
| Knight Captain Durga | Citadel | 17 or 18 | 50% | progression |
| Flak and Shrapnel | Flak 'N Shrapnel's | Shrapnel 15 or 16 | 49% | none |
| Pronto | Lock and Load | 19 | 51% | none |
| Smiling Jack | Evergreen Mills | 15 or 16 | 49% | none |
| Crazy Wolfgang / Crow / Doc Hoff / Lucky Harith | caravans | 15-75 / 15-65 / 15-65 / 20-70 (base to full investment) | 85% / 79% / 79% / 82% after full investment | none |
| Uncle Roe; Ken Ewers; Knick Knack; Specialist Olin; Pappy; Scribe Peabody; Winthrop | Canterbury Commons; Arefu; Little Lamplight; Outcast outpost; Big Town; Citadel; Underworld | 17; 15 or 16; 15; 24; 14; 19; 24 | not given on the merchants page (the formula gives 51%, 49%, 49%, 54%, 48%, 51%, 54%) | progression |
| Friday | The Pitt Downtown | 12 or 13 | 47% | dlc:the-pitt |
| Haley | Haley's Hardware | 16 (100 with a bug) | 100% (glitched, per the merchants page) | dlc:point-lookout |
| Madame Panada | House of Wares | 19 | 41% on the merchants page; the formula at 19 gives 51% | dlc:point-lookout |
| Somah | Mothership Zeta | 100 | not given (the formula gives 100%) | dlc:mothership-zeta |

_source: P4-research 2026-12-16, refs p4:7,8 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Madame Panada's 41% on the merchants page against 51% from the formula at Repair 19 is a disagreement inside one publication, probably a typo and unverified; Panada is an add-on row, so the question stays open for Point Lookout.
_source: P4-research 2026-12-16, refs p4:7,8 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: dlc:point-lookout_ [Contradicted across sources -- see notes]

A merchant's limit is set by the merchant's own Repair skill with the same formula; the caravan merchants after full investment reach 79% to 85% and "restore the player character's equipment to near perfect condition".
_source: P4-research 2026-12-16, refs p4:7,8 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

## Doctors and their fees

| Service | Fee | Notes | tier |
|---|---|---|---|
| Cure radiation | 100 caps | Doc Church, Doctor Preston, Doctor Barrows, Cutter, Doctor Banfield, Red, Lucy, the wasteland doctor; not Butcher or Sawbones | none |
| Cure addictions | 50 caps | the same list plus Sawbones; not Butcher | progression |
| Heal hit points and limbs | 50, 75 or 100 caps | the worse you are hurt, the more it costs: 100 with a third of your health or less, 75 up to two thirds, 50 above that; it always heals you completely | none |

_source: P4-research 2026-12-16, refs p4:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

The healing prices are the same at Doc Church, Doctor Banfield, Cutter and Lucy; the shared lines the other doctors use have the same prices, but one of those lines asks that you carry 25 to 50 caps more than the price. The game's own names for the three steps are 33, 66 and 99 percent. Curing addictions costs 50 caps in the same files.
_source: Data/Fallout3.esm (installed game files) 2026-12-24 · capture: derived · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:datamining]

Red heals for free if the player helped defend Big Town and healed Timebomb (quest-tied). Sawbones also gives temporary stat bonuses.
_source: P4-research 2026-12-16, refs p4:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Doctor Adami is an add-on doctor (names only; the doctors page says he is only available in Operation: Anchorage).
_source: P4-research 2026-12-16, refs p4:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:operation-anchorage_ [Single source -- verify · class:community-wiki]

Elliott Tercorien is an add-on doctor (names only; the doctors page lists him at Mothership Zeta).
_source: P4-research 2026-12-16, refs p4:9 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:mothership-zeta_ [Single source -- verify · class:community-wiki]

## Discounts and price changes tied to a quest or perk

Master Trader takes 25% off at every trader.
_source: P4-research 2026-12-16, refs p4:10 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Craterside Supply 30% after receiving the Dream Crusher perk; Moriarty's Saloon (Gob) 10% if treated nicely when first met; Rivet City merchants 10% after completing research into the city's history; Rivet City Supply 10% depending on the Council Seat choice; Potomac Attire 10% depending on the Council Seat choice; Lock and Load 20% after Economics of Violence; Federalist Lounge 10% or 50% by hacking the nearby terminal. All of this matches the P1 list in `mechanics.md`; no new discount was found. The Barter page also states the P1 formula (sale value = item value x (0.45 + Barter/100 x 0.45); buy value = item value x (1.55 - Barter/100 x 0.45); an NPC's Barter skill does not offset the player's) and cites the G.E.C.K. wiki's "Barter System Formula" page, which could not be opened.
_source: P4-research 2026-12-16, refs p4:10 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

Add-on merchants seen (names only, not researched): The Pitt Downtown has Friday and Harris.
_source: P4-research 2026-12-16, refs p4:7 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:the-pitt_ [Single source -- verify · class:community-wiki]

Point Lookout has Haley (Haley's Hardware), Panada (House of Wares) and Tobar (Pilgrim's Landing); all three carry the medium purse.
_source: Data/PointLookout.esm (installed game files), P4-research 2026-12-24, refs p4:7 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: dlc:point-lookout_ [Single source -- verify · class:datamining]
