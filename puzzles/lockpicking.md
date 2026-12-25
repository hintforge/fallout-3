# Fallout 3 -- Lockpicking

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24

Puzzle type (tier 1): a bobby-pin and screwdriver minigame on locked doors and containers, gated by the Lockpick skill.

## What it is

The lock tier needs at least the tier's skill value to attempt the minigame: Very Easy 0 (no skill needed; the wiki's 15 is not in the game files), Easy 25, Average 50, Hard 75, Very Hard 100. You can also try to force a lock at a chance of skill minus the lock requirement plus 10 percent. The Infiltrator perk gives one extra bobby pin on a broken lock.
_source: P1-research 2026-12-09, refs 208,200 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

How the tiers read in the game files: every placed lock carries one of five levels, 0, 25, 50, 75 or 100, and Very Easy locks carry 0. Picking one gives 20, 30, 40, 50 or 60 XP.
_source: Data/Fallout3.esm (installed game files), P1-research 2026-12-24, refs 208 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Picking locks gives XP and may cost karma if the container is owned.
_source: P1-research 2026-12-09, refs 217,203 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 0 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Hint ladder (request-based)

- Level 1 nudge: check the lock's tier word before spending pins; if your skill is too low, find a key or raise Lockpick (or the Thief perk).
- Level 2 more: rotate the pin slowly; you feel resistance when the sweet spot is near; stop turning when it jams. A bobby pin snaps on repeated failed turns.
_source: P1-research 2026-12-09, refs 208 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

- Level 3 step-by-step: save; rotate the pin until the lock catches; turn the screwdriver gently; if it shakes, back off and nudge the pin a small step; repeat.
_source: P1-research 2026-12-09, refs 208 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

(Minigame feel details came from a search summary of a Fallout 4 tip said to match Fallout 3; no Fallout 3 page was read for them.)

## Sources
- https://fallout.fandom.com/wiki/Lockpick_(Fallout_3) ; https://www.gamesradar.com/fallout-3-basic-leveling-guide/4 ; https://fallout.fandom.com/wiki/Karma_(Fallout_3)
