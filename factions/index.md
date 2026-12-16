# Fallout 3 -- Factions

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-09
**class:** factions

## Why this file exists

This file is the corpus's roster for the named entities in this class -- the player-facing index of "who / what is in this class, and where do I read about each one." For `factions/`, the class covers group entities the player has a relationship with.

The reader consults this file when the player asks roster-shaped questions ("what factions are there"); per-entity detail lives in `factions/<entity-id>.md`. The Fallout wiki names 40+ factions and religions; This guide has files for the six that carry gameplay rules.

## Roster

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [`brotherhood-of-steel`](brotherhood-of-steel.md) | Brotherhood of Steel (Lyons') | unspecified | research-integrated | GNR plaza squad; the Citadel | no |
| [`brotherhood-outcasts`](brotherhood-outcasts.md) | Brotherhood Outcasts | unspecified | research-integrated | Outcast outpost | no |
| [`enclave`](enclave.md) | a faction met in the main quest (hidden name) | unspecified | research-integrated | main quest (late) | no |
| [`regulators`](regulators.md) | Regulators | unspecified | research-integrated | hit squads (evil karma); Regulator HQ | no |
| [`super-mutants`](super-mutants.md) | Super mutants | unspecified | research-integrated | Jefferson Memorial area | no |
| [`talon-company`](talon-company.md) | Talon Company | unspecified | research-integrated | hit squads (good karma) | no |

## Other factions named (no per-entity file yet)

Raiders; slavers (Paradise Falls); The Family (Meresti Trainyard); Reilly's Rangers (Ranger compound); Tunnel Snakes (Vault 101); Tenpenny Tower residents; Megaton residents; Church of the Children of Atom; Treeminders (Oasis); Abolitionists (Temple of the Union); Chinese remnants; the ghoul resistance (Warrington); Littlehorn & Associates (Contract Killer perk); the Railroad appears on the wiki's list as a Capital Wasteland faction with no detail read.
_source: P1-research 2026-12-09, refs 105 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

## Pointer rules

- Per-entity detail lives in `factions/<entity-id>.md`. The reader opens those files for entity-shaped questions; this file is the index, not the answer surface.
- Claims about an entity continue to route to their primary-vector destination (per [`ingestion.md`](https://github.com/hintforge/builder/blob/main/ingestion.md) step 4). The entity overlay aggregates the claim into the per-entity file in parallel.
- Hidden entities (`entity-hidden: yes`) keep their full content in the per-entity file; read-time tier gating handles concealment.

## Sources

- Per-entity source citations live in the per-entity files, not here.
