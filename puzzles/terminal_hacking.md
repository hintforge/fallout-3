# Fallout 3 -- Terminal hacking

**status:** research-integrated <!-- scaffold | research-integrated | live-observed | reconciled -->
**last_reconciled:** 2026-12-24

Puzzle type (tier 1: name the type and core mechanic only): a word-guessing minigame on locked terminals, gated by the Science skill. Hint ladder below is request-based; the Level 3 text is a generic method, not read from a Fallout 3 page.

## What it is

You need Science at least equal to the terminal's tier to attempt it: Very Easy 15, Easy 25, Average 50, Hard 75, Very Hard 100 (one wiki page). A hack shows candidate words; after each try the terminal says how many letters match; bracketed symbol groups can reset tries or remove a wrong word; a terminal locks out after failed tries; save before hacking. The Computer Whiz perk grants four extra tries.
_source: P1-research 2026-12-09, refs 209,200 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: none_ [Single source -- verify · class:community-wiki]

Very Easy terminals need no Science: the game's own lock levels start at 0, which agrees with the reported `fallout.ini` value; the wiki's Science page says 15. Hacking gives 20, 30, 40, 50 or 60 XP by tier.
_source: Data/Fallout3.esm (installed game files), P1-research 2026-12-24, refs 209,423 · capture: web_fetch · confidence: medium · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: none_ [Single source -- verify · class:datamining]

Exceptions: higher Science makes the puzzle easier for the same terminal tier, but a known bug can invert that (very easy terminals with 20-30 words, hard ones with eight long words and few brackets). Hacking an owned (red-text) terminal costs -5 karma per attempt; each hacked terminal gives XP. A solver tool exists that narrows the word list from matching-letter counts (one author page).
_source: P1-research 2026-12-09, refs 209,203,217,222 · capture: web_fetch · confidence: high · enemy-tier: 0 · puzzle-tier: 1 · category: mainline · spoiler: none_ [Confirmed: 2 sources, 1 language]

## Hint ladder (request-based)

- Level 1 nudge: look at the letters, not the meaning; one word is right and the rest are decoys. Save first.
- Level 2 more: pick a word that shares letters in many positions with the others; the "likeness" number tells you how many letters are in the right place. Look for bracket pairs such as ( ) or [ ] in the junk characters: clicking one can remove a wrong word or reset your tries.
_source: P1-research 2026-12-09, refs 209 · capture: web_fetch · confidence: low · enemy-tier: 0 · puzzle-tier: 2 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

- Level 3 step-by-step: try a word that overlaps most of the others; read the likeness number; discard every word whose overlap with your try does not equal that number; repeat. If locked out, reload the quicksave (the terminal re-rolls its words).
_source: P1-research 2026-12-09, refs 209 · capture: derived · confidence: low · enemy-tier: 0 · puzzle-tier: 3 · category: mainline · spoiler: none_ [Hypothesis -- unverified]

(The wiki pages read do not spell out the likeness method; it is the generic widely known method, not cited from a page read.)

## Where it matters

Science checks named in the main quest line and quests: 50 for the Wasteland Survival Guide mainframe and Big Trouble in Big Town robots, 60 for Dr. Lesko in Those!, 75 for a slave collar.
_source: P1-research 2026-12-09, refs 209 · capture: web_fetch · confidence: medium · enemy-tier: 1 · puzzle-tier: 1 · category: mainline · spoiler: progression_ [Single source -- verify · class:community-wiki]

## Sources
- https://fallout.fandom.com/wiki/Science_(Fallout_3) ; https://fallout.fandom.com/wiki/Fallout_3_perks ; https://www.nexusmods.com/fallout3/mods/20611 ; https://stuvel.eu/software/fallout/ ; https://www.gamesradar.com/fallout-3-basic-leveling-guide/4
- Not read: the Fandom "Hacking" page and UHS strategy pages.
