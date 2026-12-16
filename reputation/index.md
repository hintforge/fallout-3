# Fallout 3 -- Reputation

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-09
**class:** reputation

## Why this file exists

This file is the corpus's roster for the reputation tracks and alignment surfaces in this game -- the player-facing index of "what reputation systems exist, and where do I read about each one." P1 confirmed karma (a mechanical meter that shifts NPC reactions, companion recruitment, hit squads and endings). Whether a separate per-faction fame/infamy or per-town standing exists: no explicit meter was found in the pages read (three Fallout wiki pages and two guides); the only faction-based mechanics are the hit squads tied to karma and a faction-based "kill penalty" setting. This is a negative claim and is unverified.
_source: P1-research 2026-12-09, refs 101,103,105 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

The reader consults this file when the player asks reputation-shaped questions; per-entity detail lives in `reputation/<entity-id>.md`.

## Roster

| entity-id | display name | entity-status | status | first-encounter zone | missable |
|---|---|---|---|---|---|
| [`karma`](karma.md) | Karma | unspecified | research-integrated | all | no |

## Pointer rules

- Per-entity detail lives in `reputation/<entity-id>.md`. The reader opens those files for entity-shaped questions; this file is the index, not the answer surface.
- Claims about an entity continue to route to their primary-vector destination (per [`ingestion.md`](https://github.com/hintforge/builder/blob/main/ingestion.md) step 4). The entity overlay aggregates the claim into the per-entity file in parallel.
- Hidden entities (`entity-hidden: yes`) keep their full content in the per-entity file; read-time tier gating handles concealment.

## Sources

- Per-entity source citations live in the per-entity files, not here.
