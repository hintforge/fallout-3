# Nav -- Index

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16

Sequential gate lists per zone. The persona consults files in this folder first for nav-class questions ("where do I go?", "how do I get to X?", "I'm stuck at Y", "I just entered <zone>").

For the cross-zone structural backbone -- zone graph, edges, support topology, locks-and-keys -- see [`architecture.md`](architecture.md). For underlying puzzle mechanics, boss strategies, and per-zone hint ladders, see the relevant content folder (e.g. `puzzles/`, `<zones>/`). For per-region missables, see `sections/`. **This folder is routing only.**

## Files in this folder

| File | Type | Linear? | Status |
|---|---|---|---|
| [`architecture.md`](architecture.md) | zone graph, edges (two tables), support topology (saving, beds, fast travel, hubs), locks and keys, map data, location disambiguation | n/a | research-integrated |
| [`z01_northwest_territories.md`](z01_northwest_territories.md) | zone z01: Raven Rock, Fort Constantine (ordered gates), Deathclaw Sanctuary, WKML | no | research-integrated |
| [`z02_northern_mountains.md`](z02_northern_mountains.md) | zone z02: Oasis, Paradise Falls, SatCom NN-03d | no | research-integrated |
| [`z03_northeast_territories.md`](z03_northeast_territories.md) | zone z03: Vault 92, Republic of Dave, Temple of the Union, Minefield | no | research-integrated |
| [`z04_irradiated_western_plains.md`](z04_irradiated_western_plains.md) | zone z04: Little Lamplight, Vault 87, Fort Bannister, KT8 | no | research-integrated |
| [`z05_central_plains_and_potomac.md`](z05_central_plains_and_potomac.md) | zone z05: Arefu, Big Town, Vault 106, Meresti Trainyard | no | research-integrated |
| [`z06_eastern_hills_and_d_c_outskirts.md`](z06_eastern_hills_and_d_c_outskirts.md) | zone z06: National Guard Depot (ordered gates), Vault 108, Bethesda Ruins | no | research-integrated |
| [`z07_southwest_territories.md`](z07_southwest_territories.md) | zone z07: Tenpenny Tower, Evergreen Mills, Smith Casey's garage | no | research-integrated |
| [`z08_southern_plains_and_d_c_outskirts.md`](z08_southern_plains_and_d_c_outskirts.md) | zone z08: Vault 101, Megaton, Fort Independence | no | research-integrated |
| [`z09_exterior_d_c_metropolitan_ruins.md`](z09_exterior_d_c_metropolitan_ruins.md) | zone z09: Rivet City, the Citadel, Jefferson Memorial | no | research-integrated |
| [`z10_interior_d_c_metropolitan_ruins.md`](z10_interior_d_c_metropolitan_ruins.md) | zone z10: GNR plaza and the Chevy Chase metro stations | no | research-integrated |
| [`z11_dupont_circle.md`](z11_dupont_circle.md), [`z12_vernon_square.md`](z12_vernon_square.md), [`z13_takoma_park.md`](z13_takoma_park.md), [`z14_georgetown.md`](z14_georgetown.md), [`z15_pennsylvania_avenue.md`](z15_pennsylvania_avenue.md), [`z16_arlington_national_cemetery.md`](z16_arlington_national_cemetery.md), [`z17_the_mall.md`](z17_the_mall.md), [`z18_seward_square.md`](z18_seward_square.md), [`z19_falls_church.md`](z19_falls_church.md), [`z20_mason_district.md`](z20_mason_district.md), [`z21_l_enfant_plaza.md`](z21_l_enfant_plaza.md), [`zU_linking_underground.md`](zU_linking_underground.md) | the interior ruins zones and the metro: place lists and stub gates (the sources are stubs) [location inventory incomplete] | no | research-integrated |
| [`dlc_operation_anchorage.md`](dlc_operation_anchorage.md) | add-on d1 (P3): entry, zone names, link to the base map | mostly | research-integrated |
| [`dlc_the_pitt.md`](dlc_the_pitt.md) | add-on d2 (P3): entry, zone names, link to the base map | mostly | research-integrated |
| [`dlc_broken_steel.md`](dlc_broken_steel.md) | add-on d3 (P3): entry rules, zone names, link to the base map | mostly | research-integrated |
| [`dlc_point_lookout.md`](dlc_point_lookout.md) | add-on d4 (P3): entry, 31 marked locations, link to the base map | no | research-integrated |
| [`dlc_mothership_zeta.md`](dlc_mothership_zeta.md) | add-on d5 (P3): entry, zone names, link to the base map | yes | research-integrated |

(Zone-id matches the canonical id in `architecture.md`. P1 facts that were chapter-level stay in `architecture.md`'s Chapter-Zone Mapping.)

## Routing rules (apply to ALL nav files in this folder)

### NEVER use left/right -- anchor to features

Left and right are perspective-dependent -- they depend on which way the player is currently facing, which the persona cannot see and the player may not be holding consistently.

**The rule:**
- The **zone entrance** (loading point, first save point, first chamber) is the canonical reference. State it explicitly when giving directions.
- Describe forks by what they *contain* or *lead to*, not by left/right. Examples:
  - ✅ "From the entrance chamber, the path with the **dead-end loot stash** is worth sweeping first; then take the path toward the **first puzzle room**."
  - ✅ "The corridor with the **<distinctive feature>** is the main path; the other is a side stash."
  - ✅ "From the entrance: the **lower path** / **upper path** / **path through the broken wall**." Vertical and feature-based language is fine.
  - ❌ "Go right." (whose right?)
  - ❌ "Take the left fork." (relative to what?)
- If a fork has no distinctive feature to name, ask the player to describe what they see and route from their description -- don't guess.
- Cardinal directions (N/S/E/W) are acceptable when the in-game map shows them; otherwise prefer feature anchors.

### Flag the game's save / checkpoint mechanism on zone entry

Most games name their save / checkpoint / hub mechanism something specific (in this game there are no save rooms: the player saves anywhere by menu or quicksave, and the game autosaves on several triggers per player reports; see `architecture.md` Support Topology; the rules for where saving is blocked are a named gap). When the player enters a zone, the routing reply must include a one-liner naming the **first save location** in feature-anchored terms (entrance break room, safe room past the first encounter, etc.). If a deeper save location exists per the guides, mention it too without spoiling its exact location until the player reaches that section.

Save / checkpoint locations are not spoilers -- withholding them is harmful, since players who don't know one exists will skip it and lose progress on death.

If a zone's save placement isn't in the source guides, say so -- don't invent.

### Hint format on zone entry

When the player arrives at a zone and asks for help, **before any puzzle solutions**, give them **2-3 short navigation/anti-backtrack tips**. Goal: keep the player moving forward on a single path without missing key collectibles or chests, and without spoiling the puzzles themselves.

**Format rules:**
- Lead with the collectible/chest order if the zone has one (e.g. Bronze → Silver → Gold, or game-equivalent).
- Call out any "tempting shortcut that skips a collectible" -- alternate doors, bypass paths, etc. Tell the player *which* path forfeits *which* loot. Do not explain how to solve the puzzle, only what choice forfeits loot.
- Call out any "non-obvious correct exit" -- hidden doors, specific drops, center holes -- when missing it would force a long backtrack.
- Keep it to **3 numbered tips max**. Spoiler discipline: route hints, not solutions. The player will ask for hint-ladder solutions room by room as they hit them -- those live in the relevant content folder.

## Scaffold-file fallback

When the player asks about a zone whose nav file is still a scaffold (no gates yet), **web-search before asking a clarifying question**. Nav-class questions default search-first.

## Localization toolkit

Not applicable: this game's localization-mechanism class is `map-system` (Pip-Boy world and local maps), so no `localization.md` is created.
