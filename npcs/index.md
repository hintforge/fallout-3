# Fallout 3 -- NPCs

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-16
**class:** npcs

## Why this file exists

This file is the corpus's roster for the named entities in this class -- the player-facing index of "who / what is in this class, and where do I read about each one." For `npcs/`, the class covers any named individual NPC regardless of `entity-status` (hostile, friendly, convertible, party, neutral); hostility is a state, not a class identity. Companions are filed here with `entity-status: party`.

The reader consults this file when the player asks roster-shaped questions ("who can I recruit," "what NPCs are there"); per-entity detail lives in `npcs/<entity-id>.md`. Per-entity files cover the main-quest cast, the eight permanent companions, Moira Brown, Lucas Simms, Harold and 14 add-on NPCs; nine names are hidden and listed in the second table. Other named NPCs are listed under the roster for later per-entity files.

## Roster

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [`amata`](amata.md) | Amata | friendly | research-integrated | vault_101 | no |
| [`butch-deloria`](butch-deloria.md) | Butch DeLoria | convertible | research-integrated | vault_101 | no |
| [`charon`](charon.md) | Charon | party | research-integrated | The Ninth Circle, Underworld | no |
| [`colonel-autumn`](colonel-autumn.md) | Colonel Autumn | hostile | research-integrated | main quest (late) | no |
| [`dogmeat`](dogmeat.md) | Dogmeat | party | research-integrated | near Vault 101 | no |
| [`harold`](harold.md) | Harold | friendly | research-integrated | Oasis | no |
| [`james`](james.md) | James (Dad) | friendly | research-integrated | vault_101 | no |
| [`lucas-simms`](lucas-simms.md) | Lucas Simms | friendly | research-integrated | Megaton | yes (Megaton detonation) |
| [`madison-li`](madison-li.md) | Dr. Madison Li | friendly | research-integrated | Rivet City science lab | no |
| [`moira-brown`](moira-brown.md) | Moira Brown | friendly | research-integrated | Megaton (Craterside Supply) | yes (Megaton detonation) |
| [`overseer`](overseer.md) | The Overseer | hostile | research-integrated | vault_101 | no |
| [`owyn-lyons`](owyn-lyons.md) | Elder Owyn Lyons | friendly | research-integrated | the Citadel | no |
| [`sarah-lyons`](sarah-lyons.md) | Sarah Lyons (Sentinel Lyons) | friendly | research-integrated | the Citadel | no |
| [`sergeant-rl-3`](sergeant-rl-3.md) | Sergeant RL-3 | party | research-integrated | Canterbury Commons | no |
| [`star-paladin-cross`](star-paladin-cross.md) | Star Paladin Cross | party | research-integrated | the Citadel | yes (before Take it Back!) |
| [`three-dog`](three-dog.md) | Three Dog | friendly | research-integrated | GNR building | no |
| [`ashur`](ashur.md) | Ashur (The Pitt) | convertible | research-integrated | The Pitt (Uptown and Haven) | yes (the side taken in Free Labor) |
| [`defender-morrill`](defender-morrill.md) | Defender Morrill (Operation: Anchorage) | friendly | research-integrated | Bailey's Crossroads | no |
| [`desmond-lockheart`](desmond-lockheart.md) | Desmond Lockheart (Point Lookout) | convertible | research-integrated | Calvert Mansion | yes (the final choice) |
| [`general-chase`](general-chase.md) | General Chase (Operation: Anchorage) | friendly | research-integrated | the simulation, army field headquarters | no |
| [`midea`](midea.md) | Midea (The Pitt) | friendly | research-integrated | The Pitt, Downtown | no |
| [`protector-mcgraw`](protector-mcgraw.md) | Protector McGraw (Operation: Anchorage) | friendly | research-integrated | the Outcast outpost | no |
| [`sally`](sally.md) | Sally (Mothership Zeta) | friendly | research-integrated | Zeta holding cells | no |
| [`sergeant-montgomery`](sergeant-montgomery.md) | Sergeant Montgomery (Operation: Anchorage) | party | research-integrated | the simulation, cave outpost | no |
| [`somah`](somah.md) | Somah (Mothership Zeta) | friendly | research-integrated | Zeta holding cells | yes (do not kill her in the brawl) |
| [`sydney`](sydney.md) | Sydney (Stealing Independence companion; Point Lookout) | party | research-integrated | National Archives | yes (Sacred bog) |
| [`wernher`](wernher.md) | Wernher (The Pitt) | convertible | research-integrated | The Pitt (radio tower) | yes (the side taken in Free Labor) |

## Characters whose names are hidden

Their names are plot reveals, so they sit apart from the roster above. They show only at the story dial; the add-on characters also need their add-on enabled.

| entity-id | display name | entity-status | status | first-encounter zone | missable | tier |
|---|---|---|---|---|---|---|
| [`betty`](betty.md) | Betty | hostile | research-integrated | Vault 112 (Tranquility Lane) | no | story |
| [`clover`](clover.md) | Clover | party | research-integrated | Paradise Falls | yes (karma) | story |
| [`fawkes`](fawkes.md) | Fawkes | party | research-integrated | Vault 87 | yes (karma, before leaving Vault 87) | story |
| [`jericho`](jericho.md) | Jericho | party | research-integrated | Megaton (Moriarty's Saloon) | yes (karma) | story |
| [`president-eden`](president-eden.md) | President John Henry Eden | hostile | research-integrated | Raven Rock | no | story |
| [`stanislaus-braun`](stanislaus-braun.md) | Dr. Stanislaus Braun | hostile | research-integrated | Vault 112 | no | story |

_source: derived from the claims in this guide's other files · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: lore · spoiler: story_

Operation: Anchorage characters (story dial and the add-on):

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [`general-jingwei`](general-jingwei.md) | General Jingwei (Operation: Anchorage; hidden) | hostile | research-integrated | the simulation, refinery | no |
| [`sibley`](sibley.md) | Sibley (Operation: Anchorage; hidden) | friendly | research-integrated | the Outcast outpost elevator | yes (the mutiny) |

_source: derived from the claims in this guide's other files · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: lore · spoiler: dlc:operation-anchorage_

Point Lookout characters (story dial and the add-on):

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [`professor-calvert`](professor-calvert.md) | Professor Calvert (Point Lookout; hidden) | hostile | research-integrated | the lab under the lighthouse | yes (the final choice) |

_source: derived from the claims in this guide's other files · capture: derived · confidence: low · enemy-tier: 3 · puzzle-tier: 3 · category: lore · spoiler: dlc:point-lookout_

## Named NPCs without a per-entity file yet

Named here with too little detail for a file of their own. First encounter in brackets: Scribe Rothchild (Citadel laboratory), Mayor MacCready (Little Lamplight), Colin Moriarty (Megaton, Moriarty's Saloon), Eulogy Jones and Grouse (Paradise Falls), Mister Burke (Megaton), Allistair Tenpenny (Tenpenny Tower), Agatha (Meresti Trainyard), Sierra Petrovita and Ronald Laren (Girdershade), Dr. Zimmer, Harkness and Abraham Washington (Rivet City), Hannibal Hamlin (Underworld area), Sonora Cruz (Regulator HQ), Daniel Littlehorn (Littlehorn & Associates), Red (Big Town), Sydney (National Archives), the AntAgonizer and the Mechanist (Canterbury Commons), Evan King (Arefu), Dr. Lesko, Vance, Susan Lancaster, Leroy Walker, Tulip, Ellen DeLoria, Officer Gomez, Garza, Paladin Gunny. Temporary companions: Initiate Pek, Bumble, Cherry, Shorty, Rory Maclaren, Doctor Li, Red, Sarah Lyons, Sticky, Sydney, Paladin Hoss.

## Pointer rules

- Per-entity detail lives in `npcs/<entity-id>.md`. The reader opens those files for entity-shaped questions; this file is the index, not the answer surface.
- Claims about an entity continue to route to their primary-vector destination (per [`ingestion.md`](https://github.com/hintforge/builder/blob/main/ingestion.md) step 4). The entity overlay aggregates the claim into the per-entity file in parallel.
- Hidden entities (`entity-hidden: yes`) keep their full content in the per-entity file; read-time tier gating handles concealment.

## Sources

- Per-entity source citations live in the per-entity files, not here.
