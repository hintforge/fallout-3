# Fallout 3 -- Limitations & Blocked Sources

Sources I found that look useful but couldn't fully fetch -- paywalls, Cloudflare, age gates, video-only content, etc. URLs preserved so the player (or another contributor) can open them in a real browser. Updated 2026-12-09, 2026-12-15 and 2026-12-16.

## Scope limits of this guide

- **Original 2008 game only.** A remaster of Fallout 3 has been announced with no release date. This guide covers the original game; nothing about the remaster is covered, assumed or promised.
- **Vanilla, unmodded PC game** (Game of the Year Edition on Steam, `Fallout3.exe` 1.7.0.4, Steam build 14365463). Mod-added content and mod-changed behavior are out of scope. The one exception is the stand-alone PC stability topic in `settings.md`; no other topic in the guide depends on it.
- **Game files not extracted.** The game's data lives in binary `.esm` plugins and `.bsa` archives; nothing was extracted, so exact item, perk and skill names come from web research, not from the game's own files.
- **Save files:** no save file was opened or inspected.

## How to read this file
- Each entry: topic, URL, block type, what I could glean, best alternative I did get to.
- Each per-topic file (in `puzzles/`, `[areas]/`, `items/`, `sections/`) also lists its own blocked sources at the bottom -- the player rarely needs to come hunting here.
- This file is the catch-all for sources that didn't fit a specific topic.

## Block types
- **paywall** -- content gated behind a subscription or article limit
- **cloudflare** -- Cloudflare bot challenge / 403 / 503 from a plain fetch
- **video-only** -- YouTube or other video where the answer is shown visually; no readable text equivalent
- **age-gate** -- content blocked behind age verification
- **cookie-wall** -- popup or consent flow that broke the fetch
- **search-snippet-only** -- search engine returned a snippet but the page itself wasn't reachable
- **dead-link** -- URL was in another source but no longer resolves

- **robots-restriction** -- the external research runtime reports a robots access restriction
- **terms-restriction** -- a stated retrieval restriction was reported; preserve the actual evidence
- **javascript-dependent** -- useful content requires page execution the available tool did not perform
- **login-required** -- a signed-in session is required
- **access-not-checked** -- no content/access check was performed; never call this robots-blocked

## Companion tools

Access checked 2026-12-09 by the first research pass (one combined earlier search plus direct page checks; this does not prove no other tools exist). Unread coverage is not confirmed game data. Merged by canonical URL.

### Fallout 3 Interactive Flash Map (fan-made) -- ModDB listing
- Source: https://www.moddb.com/games/fallout-3/addons/fallout-3-flash-map
- Block type: none for the listing (read in full); the tool itself is Flash-based and was not run
- What I could glean: file `Fallout_3_Flash_Map.rar`, 296 KB, uploaded by GameWatcher on Nov 6th 2008, 264 downloads; description "interactive world map by Zazoum. By hovering over them, you see all map markers and their names." Only marker names are documented; no per-item collectible data on the page.
- How to use: a person could download it, but Flash is not runnable in current browsers. Wider-spoiler warning: map markers may reveal late-game areas.

### Fallout 3 Interactive Flash Map -- FileFlanet / FilePlanet listing
- Source: https://www.fileplanet.com/archive/p-19012/Fallout-3-Interactive-Flash-Map
- Block type: cloudflare (blocked by a Cloudflare challenge); not bypassed.
- Why I think it has the answer: the search snippet said special items, stations, skill books and Enclave camps, with 6 of 13 skill-book groups added.

### Gamer Guides maps and collectible pages
- Source: https://gamerguides.com/fallout-3/maps (landing page) and https://www.gamerguides.com/fallout-3/guide/miscellaneous/bobbleheads/skill-bobbleheads
- The maps page was read: it shows "0 Map 0 Markers", "Coming Soon!" and a premium "Map Explorer" upsell, so no data is usable; a claim that it covers bobbleheads, skill books and schematics is NOT supported by the page as read. The skill-bobblehead page was read (a summary of the page, not its text): 12 of 13 skill bobbleheads (Barter not in the summary) at container level; the page has ad and subscribe pop-ups but is free to view.

### Nexus Mods (three pages; mods, not vanilla ground truth)
- https://www.nexusmods.com/fallout3/mods/26304 = "Stats Calculator and Checklists" (a Google-Sheet/Excel spreadsheet by KintsugiAura, v1.0, 2024-06-23, tracking SPECIAL, skills, bobbleheads, skill books and perks; Comprehension +2 per book; the spreadsheet itself was not opened).
- https://www.nexusmods.com/fallout3/mods/17230 = "Bobblehead Run" (MOVES 15 of 20 bobbleheads, so its locations are NOT vanilla; read truncated at 6,000 characters).
- https://www.nexusmods.com/fallout3/mods/14774 = "Bobblehead - Collectors Book" (a King Shelby mod adding an in-game book with all 20 bobblehead locations, map and compass markers; a mod).

### Readable location-organized inventories (text)
- StrategyWiki Bobbleheads https://strategywiki.org/wiki/Fallout_3/Bobbleheads (read: 20 bobbleheads, room level, missables flagged; last edited 17 July 2014).
- Prima Games https://primagames.com/games/fallout-3/tips/fallout-3-bobblehead-locations-science-luck-and-more (read: 20 bobbleheads with zone ids and latitude/longitude, dated Oct 8 2015).
- GameRevolution comprehensive guide https://www.gamerevolution.com/guides/42324-fallout-3-skillequipmentcollectible-guide-2 (partly read: about 195,000 characters, only the first 40,000 read; the zone and collectibles parts were not reached).
- GamePressure bonuses https://www.gamepressure.com/fallout3/bonuses/z016a8 (a summary of the page only, not its text; the page has a no-copying notice).
- ludo.guide skill-book pages https://www.ludo.guide/guide/fallout-3/miscellaneous/skill-books (two titles read in full; the other 11 titles' pages exist and are a later reading target).
- Found, not read: GRYOnline.pl atlas by sectors 1-10 and bobblehead list pages (Polish); Nukapedia "Fallout 3 world map". Recalled, access NOT checked: Map Genie / IGN-style interactive maps for Fallout 3 (existence unverified). Not applicable: a Game8 collectible map exists for Fallout: New Vegas only.

### Re-checked and added in the second pass (2026-12-15; none run or installed)

Discovery was a handful of searches, which does not prove no other tools exist.
- Fallout wiki "Fallout 3 world map" interactive map, named by the wiki's World map page: https://fallout.fandom.com/wiki/World_map -- not fetched; marker coverage unverified.
- gamepressure.com "Maps of the world" (ten sector maps and an alphabetical location list with sector numbers): https://www.gamepressure.com/fallout3/alphabetical-list-of-primary-locations/zc1650 -- the list was read; map images were not viewed; an "Interactive Maps" menu was not checked.
- UHS Hints "Eastern Ruins Map" and interior-region summary: https://www.uhs-hints.com/uhsweb/hints/fallout3/1026 -- text read, image not viewed; the UHS Reader program is paid, the web pages are free.
- ModDB tutorial "capital wasteland google map": https://www.moddb.com/games/fallout-3/tutorials/capital-wasteland-google-map -- a fan map with unique weapons and locations per a search snippet; not read.
- Nexus Mods "Missing unique armor": https://nexusmods.com/fallout3/mods/2072 -- adds 31 unused unique apparel pieces per a snippet; a mod, relevant only to the cut-item list in `items/armor.md`.
- CASM autosave-management mod: named by Steam forum posters, no address found; a mod.
- Map Genie: no Fallout 3 page found, existence unverified. GRYOnline.pl atlas: world map and sectors list places only.
- Cyberly bobblehead FAQ and Carl's Guides: see "Known gaps and open conflicts (second pass, 2026-12-15)" below (blocked or timed out).

### Re-checked and added in the add-on pass (2026-12-16; none run or installed)

The add-on pass did not re-open the base-game tools; it checked the add-on coverage of the ones it met. One search proves nothing about other tools. Merged by canonical URL.
- Fandom add-on map pages (each add-on page links one: "Operation: Anchorage map", "The Pitt map", "Point Lookout local map"): https://fallout.fandom.com/wiki/Operation:_Anchorage_(add-on), https://fallout.fandom.com/wiki/The_Pitt_(add-on), https://fallout.fandom.com/wiki/Point_Lookout_(add-on) -- the add-on pages were read; the map images were not viewed.
- gamepressure add-on guides: a "Map of the World" page for Operation: Anchorage (https://www.gamepressure.com/fallout3operationanchorage/appendix/z61876) and a "Maps" page for The Pitt (named in the Pitt guide's menu next to https://www.gamepressure.com/fallout3thepitt/list-of-achievements/zd1af5; its own address was not noted) -- not viewed.
- Super Cheats guide (https://www.supercheats.com/guides/fallout-3/broken-steel): a "Point Lookout Map" page and per-add-on exclusive-equipment pages; the Broken Steel weapons page returned no body text -- not viewed.
- Gamer Guides maps (https://www.gamerguides.com/fallout-3/maps), the Fallout 3 Interactive Flash Map (fileplanet, moddb) and Nexus mods 26304, 17230 and 14774: not re-checked in the add-on pass; add-on coverage unknown. Gamer Guides' add-on walkthrough pages were readable (Paving the Way read).

### Re-checked and added in the gear pass (2026-12-16; none run or installed)

Three searches do not prove no other tools exist. Merged by canonical URL; unread coverage is not confirmed game data.
- Fallout wiki gear pages (weapons, armor and clothing, consumables, ammunition, unique weapons, merchants, doctors, crafting, workbench; https://fallout.fandom.com/wiki/Fallout_3_weapons and the sibling pages in `sources/p4_references.md`): item tables with Form IDs "derived directly from the G.E.C.K."; readable in a real browser (a plain fetch is blocked for the Fandom host). Human use: item look-up by name.
- SuperCheats guides (https://www.supercheats.com/guides/fallout-3/weapons, /items, /trade-caravans): about 80 weapon rows, 70 consumable rows and the caravan table; user-submitted, undated; read in the gear pass as the second publication. Its armor page (https://www.supercheats.com/guides/fallout-3/armor-and-clothes) is empty.
- GameRevolution equipment guide (https://www.gamerevolution.com/guides/42324-fallout-3-skillequipmentcollectible-guide-2): about 195,000 characters, equipment part unread; search result only.
- G.E.C.K. wiki and xEdit (https://geck.uesp.net/wiki/VATS_Settings): exact game settings and records; the wiki is blocked by a Cloudflare check, xEdit was not tried. Human use: open the settings pages in a browser.
- A character planner or gear-comparison page: none found by three searches; absence is not evidence none exists.

## Entries

### Steam Community achievements stats page -- platform achievement names
- Source: https://steamcommunity.com/stats/22370/achievements
- Block type: empty (the page returns "No stats are available at this time." on 2026-12-09).
- Best alternative I did get to: the Xbox 360 list on StrategyWiki, TrueAchievements, GamePressure and GameRevolution; see `achievements.md`.
- Re-fetched on 2026-12-16 for the platform recount: the same message, "No stats are available at this time."; the add-on names were compared with the TrueAchievements Xbox 360 / Games for Windows LIVE list instead.

### Steam store page for Fallout 3 GOTY
- Source: https://store.steampowered.com/app/22370/Fallout_3_Game_of_the_Year_Edition/
- Block type: age-gate (not bypassed). Would settle whether a "Steam Achievements" feature tag exists.

### SteamDB patch notes for update 1.7.0.4
- Source: https://steamdb.info/patchnotes/7447090 -- Cloudflare block. The Steam news item https://store.steampowered.com/news/app/22300/view/3025467466253590517 is a JavaScript shell only. The patch-note wording is second-hand (PC Gamer, NME, GIGA, GamesRadar).

### UESP Oblivion / Skyrim save-file format pages
- Source: https://en.uesp.net/wiki/Oblivion_Mod:Save_File_Format -- cloudflare; not read. Closest public relative of the `.fos` layout.

### Other blocked or unread pages
- TweakGuides Fallout 3 guide https://www.tweakguides.com/Fallout3_1.html -- connection refused; best known source for launcher and in-game option names.
- fallout.wiki mirror pages, geck.uesp.net (GECK wiki), Destructoid GFWL report, GameStar collectibles guide https://www.gamestar.de/spieletipps/guide,16451.html (German; game not confirmed) -- Cloudflare blocks.
- Search-lead pages never opened: NME/CBR/TechSpot/GameSpot/Neowin/TheGamer/KitGuru/gHacks GFWL articles; GIGA, PC Games, StopGame.ru and DTF.ru walkthroughs; GRYOnline per-quest pages; UHS Hints build page https://www.uhs-hints.com/uhsweb/hints/fallout3/51131; Nexus skill-book value mods (e.g. https://www.nexusmods.com/fallout3/mods/26550).
- Video: no transcript tool was available. Found but not read: a YouTube FOSE-after-1.7.0.4 fix video linked in a Steam thread, ModDB setup videos, one TrueAchievements-embedded walkthrough, behemoth and bobblehead walkthroughs.
- Reddit (r/fallout3, r/Fallout, r/fo3): Reddit could not be read without a login (old.reddit.com showed a login wall); no thread was read. [Reddit source unreachable -- canonical URL: reddit.com/r/fo3/search?q=missable]

## Save file format (`.fos`)

One community wiki (falloutmods.fandom.com "FOS file format", https://falloutmods.fandom.com/wiki/FOS_file_format) publishes the Fallout 3 header: fileId "FO3SAVEGAME" (char[11]); saveHeaderSize; unknown1 ("possibly file version number, always 0x30"); screenshot width and height; saveIndex; pcName; pcKarma (karma rank title); pcLevel; pcLocation; playtime ("###.##.##"); fields separated by a 0x7C byte; raw interlaced RGB screenshot (width x height x 3); unknown2 (always 0x15); plugin structure size and count; the plugin list (names such as Fallout3.esm); unknown3 (114 bytes, "Unknown, important"); a stat block of 26 DWORDs (Quests completed; Locations discovered; People killed; Creatures killed; Locks picked; Computers hacked; Stimpacks Taken; Rad-X Taken; RadAway Taken; Chems Taken; Times Addicted; Mines Disarmed; Speech Successes; Pockets Picked; Pants Exploded; Books Read; Bobbleheads Found; Weapons Created; People Mezzed; Captives Rescued; Sandman Kills; Paralyzing Punches; Robots Disabled; Contracts Completed; Corpses Eaten; Mysterious Stranger Visits). The Xbox 360 `.fxs` format closely resembles the PC format from offset 0000D000 on but is not interchangeable. The same page says unknown fields are unknown. Nothing is documented after the stats block (change records, FormID array, global data), nor any compression or checksum.

What is only a guess: a New Vegas parser (https://github.com/gavmor/fnv-save-explorer) documents a New Vegas layout (uncompressed little-endian header; a 64-byte language field after the version that Fallout 3 omits; a File Location Table of absolute offsets after the plugin list, then global data, change forms and a FormID array) and says the signature is shared with Fallout 3. That the Fallout 3 body follows the New Vegas layout, and whether any part of the Fallout 3 file is compressed, are hypotheses (the one zlib statement found concerns BSA archives and plugin records). Not documented: how the Steam 1.7.0.4 build differs. The byte table is community reverse-engineering from the Oblivion era, not an official specification. Public tools: Nexus-Mods node-gamebryo-savegames (https://github.com/Nexus-Mods/node-gamebryo-savegames; parses Fallout 3, New Vegas, Fallout 4, Oblivion, Skyrim; README gives build steps only); FNV Save Explorer (New Vegas only); two forum mentions of unnamed personal tools. Not a save parser: MattMS ESM_reader (plugin files).
(Source: one community wiki for the header table [ref 427, single source, community-wiki class, medium confidence]; the other pages in refs 401-406, 428, 429 document no Fallout 3 fields. This note carries no claim metadata by design.)

## Known gaps and open conflicts (first pass, 2026-12-09)

On 2026-12-24 the installed game (the PC version's .esm data files, read directly) and the wiki pages that opened settled a good part of the four lists below; those entries were taken out and the answer stands in the page itself. What the data files cannot show is how the engine behaves in play.

Conflicts kept in the corpus with `[Contradicted across sources -- see notes]` and where:
- Rescue from Paradise placement in the quest order -- `nav/architecture.md` (Chapter List).
- Luck's skill bonus (ceil(LK/2) vs +1 per Luck) -- `mechanics.md`.
- Karma kill rule (flat -100 vs no loss unless the faction penalizes) -- `mechanics.md`.
- Skill-book copy counts (23-25, "25-infinity", Flamethrower 25 vs 30) -- `items/collectibles.md`, `items/upgrades.md`.
- Missable bobblehead count (3 vs 4) -- `sections/missables.md`.
- Games for Windows LIVE end year (2013 vs 2014); achievements after the removal -- `settings.md`, `achievements.md`.
- Builds: Speech and Big Guns advice, Agility, Comprehension -- `items/builds.md`.
- Threaded-AI ini file, FOV edits, controls key labels -- `settings.md`, `controls.md`.
- Ordinal wording of the main quests on the wiki vs its own table -- `nav/architecture.md`.

Open gaps after the first pass (the first three items and the z04 / z10 coverage were filled in the second pass, see "Known gaps and open conflicts (second pass, 2026-12-15)" below): per-copy skill-book locations for 11 of 13 titles (filled); the other Quantum rows (filled); unique armor list (filled as a 42-row union list); zone-to-id coverage for zones z04 and z10 (filled); player-visible Settings tab names and slider labels; subtitle and dead-zone options; the vanilla world FOV default; Fallout 3 save body layout; implants (none found); per-faction standing (none found, unverified); New Game Plus (none stated, unverified); the addiction withdrawal numbers (possibly copied from New Vegas); the doctor repair fee; centaur, giant-ant, Sentry bot and Outcast enemy data; non-English floor: Russian, Japanese and French editorial content not read; no video transcribed and no Reddit thread read.

## Known gaps and open conflicts (second pass, 2026-12-15)

Companion tools re-checked or added in the second pass were merged by canonical URL into the Companion tools section above (sub-heading "Re-checked and added in the second pass").

Sources found but not read in the second pass (tried once more on 2026-12-24): GameFAQs list of every Quantum bottle https://gamefaqs.gamespot.com/boards/939933-fallout-3/46362672 (timed out); PlayStationTrophies https://www.playstationtrophies.org/forum/topic/16204-nuka-cola-challenge-bottle-locations/ and XboxAchievements https://www.xboxachievements.com/forum/topic/91594-nuka-quantum-locations-check-it-out-if-you-need-some/ (cloudflare, second bottle lists); the fallout.wiki mirror (cloudflare); UHS area pages (timed out); the GameFAQs, Steam and Gematsu autosave threads named in the search results (snippets only); Reddit r/fallout3 (login wall): [Reddit source unreachable -- canonical URL: https://www.reddit.com/r/fallout3/]; video walkthroughs of any topic (no transcript tool). Opened that day: the Cyberly and Carl's Guides bobblehead pages, the GameStar collectibles guide (German) and the rest of the GameRevolution guide.

Conflicts kept in the second pass with `[Contradicted across sources -- see notes]` and where:
- Paradise Falls entry rules and bribe amount (StrategyWiki, Gamer Guides, gamepressure, a Korean-blog repost) -- `nav/z02_northern_mountains.md`.
- Fast-travel time cost (wiki: one hour; Russian travel article: proportional to distance) -- `nav/architecture.md` (Support Topology).
- Autosave triggers (fixed versus optional, forum reports) -- `nav/architecture.md` (Support Topology).
- Grid and FAQ id slips (UHS, Prima, gamepressure ids; the FAQ files the National Archives under 7.11) -- `nav/architecture.md` (Location disambiguation).
- Bobblehead coordinates (Super Cheats differs from Prima and the FAQ on four rows; Luck has a pair in one source only) and the Medicine window count -- `items/bobblehead_locations.md`.
- Missable bobblehead count (3 versus 4): settled as a counting-rule difference, four can be lost; Repair's mechanism is one source -- `items/bobblehead_locations.md`, `sections/missables.md`.
- Skill-book anchors that differ by source (Big Book of Science row 7 and 13, Chinese Army rows 2, 17, 19, 25, Duck and Cover! rows 8, 10, 23, D.C. Journal rows 3, 8, 23, Dean's Electronics row 4, Pugilism rows 2, 9, 19, 21, 23, Tales rows 5, 7, 14, 16, 20, Tesla rows 7, 18, Grognak row 7 and 11, Guns and Bullets rows 4 and 19) and the +3 or +10 percent reward values ludo.guide prints for several titles (the wiki and UHS say +1) -- `items/skill_books_noncombat.md`, `items/skill_books_combat.md`.
- Flamethrower title "all 30" versus 25: settled as 25 fixed plus one respawning copy; the respawn interval differs (72 or 73 hours versus 3 to 5 days) -- `items/skill_books_combat.md`.
- Unique weapons: Colonel Autumn's pistols (two sources disagree on where one is obtained and on the other's damage), The Tenderizer (door component versus a stash key) -- `items/weapons.md`.
- Unique armor total (43 category pages, 47 highlighted rows, 40 FAQ "Outfit" entries), Ranger battle armor (Limit 5 versus unique), Dad's wasteland outfit, makeshift gas mask -- `items/armor.md`.
- Moira's Bottlecap mine (reward versus buy), the Vault 101 Rock-It spot -- `items/materials.md`.
- Lincoln diary and coin-collection positions -- `items/lincoln_memorabilia.md`.
- Fat Men and mini nukes (reader comments) -- `items/tracked_sets.md`.

Not covered (base-game gaps): ordered gates for zones 2 to 5, 7 to 9 and every zone from 11 on (the sources are stubs); where saving is blocked, the exact autosave options, the per-zone bed list, fast travel inside Vault 101 and the Citadel; shop-inventory and room keys (about 90 on the wiki key page, not itemised), a census of every lock, the Keller digit order; coordinates for zones 10 to 21 and the underground, and the interactive-map resources (named, not read); a second source for most unique-armor rows and five wiki category pages without a location; Pre-War Books per copy; fast-travel and rest rules not found in the sources read; a video, Reddit or non-English page for most topics (only Russian, German and German-table sources were read); the first recruitment place of Butch DeLoria (not stated by any page read); the general weapon, armor, ammunition and consumable lists (researched later, see "Known gaps and open conflicts (gear pass, 2026-12-16)"). [location inventory incomplete]

Counting rules used for source counts in the second pass: ludo.guide and GamerGuides count as one source; Prima and Pro Game Guides count as one lineage; every Fallout wiki page in any language, its archive and the Nerdburglars restatement count as one. Table rows whose label cell carried a qualified sub-claim (ownership, key, anchor) were filed under the weakest label, per the weakest-detail rule.

## Known gaps and open conflicts (add-on pass, 2026-12-16)

One research pass (2026-12-15 to 2026-12-16). No video segment for any add-on; no non-English page for Broken Steel, Point Lookout or Mothership Zeta (a Russian page for Operation: Anchorage and a German page for The Pitt were read).

Sources found but not read in the add-on pass (block type; how a person could use each):
- tcrf.net Fallout 3 / Operation: Anchorage https://tcrf.net/Fallout_3/Operation:_Anchorage (beta content: Beta Gauss rifle, smoke grenades, signal flare) -- blocked by Cloudflare (HTTP 403); open it in a browser. The Broken Steel tcrf page was not fetched (same block expected).
- fallout.wiki Broken Steel page -- cloudflare on 2026-12-15, not bypassed.
- Read on 2026-12-24 through the wiki's API: Steel ingot, and the location sections of Precision Gatling laser, Rapid-torch flamer, Slo-burn flamer, Electro-Suppressor, Tribal power armor, Winterized medic armor and four apparel pages. Take it Back! and the endings page were read the same day for what Broken Steel changes (`sections/dlc_broken_steel.md`). Saved the same day but not compared with this guide: Strike team, Quartermaster, Covert Ops, Quantum Chemist, Schmault-Tec bubblehead.
- Gamer Guides first two Anchorage chapters and The Steelyard page, Gamepressure Guns of Anchorage parts, a German GameWelt Anchorage solution page, UHS Hints (https://www.uhs-hints.com/uhsweb/hints/fallout3-addons/367 and /380), Super Cheats Unsafe Working Conditions, Free Labor and Point Lookout walkthrough pages, a Spanish elite-guias page -- search hits only.
- Steam community discussions and the change.org petition on achievements, PC Gamer, NME, Destructoid, CBR and Overclock3D articles on the 1.7.0.4 update, SteamDB patch notes (https://steamdb.info/patchnotes/7447090, cloudflare block as in the first pass), Nexus mod 8216 (an achievement mod) -- surfaced by search, not fetched; a person can read them to confirm the Steam achievement status (the guide's statement rests on search snippets, `achievements.md`).
- Video: no transcript tool was used; no video segment was checked for any add-on.

Achievements left unresolved: none since 2026-12-24.

Conflicts kept in the add-on pass with `[Contradicted across sources -- see notes]` and where:
- Intel suitcase numbering (Gamer Guides, Fandom and the Russian guide number the Camp Delta and depot cases differently; the ten places agree) -- `items/dlc_collectibles.md`.
- Armory stack counts (Fandom 7 microfusion cells and 7 electron charge packs versus Gamer Guides 70 and 70, 120 energy cells, 25 flamer fuel) -- `items/dlc_unique_gear.md`.
- The Mill Worker threshold is settled at 100 by the platform lists' own text (TrueAchievements and StrategyWiki); the Gamepressure table that says "all 10 ingots" is the outlier.
- Whether a Karma change after level 30 still gives the other titles: it fits the game's script but was not tried in play -- `achievements.md`.
- Unique weapon rows: the add-on pass names 32 add-on weapon rows against the 28 the second-pass count removed -- `items/weapons.md`, `items/dlc_unique_gear.md`.

Not covered for the add-ons: a save-file check, a second source for base-game single-source labels, video transcripts, non-English sources for Broken Steel, Point Lookout and Mothership Zeta; Operation: Anchorage beta content; the karma kill rule.

Counting rules used for source counts: every Fandom page (and the archived Fandom copy) counts as one source; gamepressure, Super Cheats, Gamer Guides, StopGame (Russian) and gameswelt (German) are one source each. Every `_source:` label was computed from the cited references by publication counting (three Fandom pages count as one source, not as "Confirmed: 3 sources"). A table's label is the lowest count among its rows.

## Known gaps and open conflicts (gear pass, 2026-12-16)

One research pass (2026-12-15 to 2026-12-16). Sources actually read: the Fallout wiki (15 pages, counted as ONE publication), SuperCheats (weapons, items and trade-caravans pages, one publication, undated, 2010-era) and one 2012 blog post. No video segment, no Reddit or forum thread, no non-English page, no datamined (G.E.C.K.) page in any topic; no second publication for armor and apparel, ammunition, merchants other than the four caravans, crafting, repair or workbenches.

Add-on content the gear-pass wiki pages listed without an add-on: each name now carries its add-on flag in `items/weapons.md`, `items/armor.md`, `items/ammo.md`, `items/consumables.md`, `items/merchants.md` and `items/builds.md`. The last eight were placed from the game files on 2026-12-24 (`items/weapons.md`, `items/armor.md`); a Scoped Gauss rifle does not exist in the installed game (`items/ammo.md`).

Counts the research result stated that do not match the rows written (the source pages state no counts; kept as written, not resolved): clothing "61/61" with 60 rows written (`items/armor.md`); named base-game merchants "45" with 44 rows written (`items/merchants.md`).

Sources found but not read in the gear pass (block type; how a person could use each):
- geck.uesp.net settings pages -- cloudflare, blocked again on 2026-12-24. The V.A.T.S. damage value was read in the game files instead (the player takes 10%), and difficulty XP is x1.25 on Hard and x1.5 on Very Hard there; AP comes back at the setting value 4.
- GameRevolution "Fallout 3 Skill/Equipment/Collectible Guide" (https://www.gamerevolution.com/guides/42324-fallout-3-skillequipmentcollectible-guide-2) -- fetched whole on 2026-12-24. Its weapon and armor numbers were not compared row by row, because the tables were checked against the game's own records instead.
- UHS Hints (https://www.uhs-hints.com/uhsweb/hints/fallout3/181), stepmodifications.org topic 8957 (default ini values), Nexus Mods pages 24485, 8323, 1191 and 22581, the Chinese edition of the wiki's weapon page, SuperCheats' "Creating Custom Weapons", "Custom Weapon Locations" and "Followers" pages, four YouTube explainers -- search hits only; no transcript tool was used. The SuperCheats "Armor and Clothes" page was opened and had no body.
- Reddit r/fallout: `[Reddit source unreachable -- canonical URL: none surfaced]`; Reddit could not be read without a login (old.reddit.com showed a login wall).
- GameBanshee, StrategyWiki (Fallout 3), gamepressure, GameFAQs, PlayStationTrophies, Cyberly FAQ and a fallout.wiki mirror -- not opened.

Conflicts kept in the gear pass with `[Contradicted across sources -- see notes]` and where:
- The food and chem fields where the wiki and SuperCheats differ in small ways (radiation, weights) -- `items/consumables.md`. The weapon fields are settled.
- Madame Panada's repair limit (41% on the merchants page, 51% by the formula) -- `items/merchants.md`.

Hypotheses (low confidence): that Energy cell is the weapon page's "SEC"; that the weapon Strength minimum does not exist; the origin of the energy-ammunition workbench recycling (base game or add-on); whether the weapon multiplier multiplies the base critical chance. The V.A.T.S. damage rule is settled: the game's own setting lets the player take 10% of normal damage in V.A.T.S.

Not covered: other found places for ordinary weapons; a second publication for armor, and the unique-versus-generic split (the bold marking was lost); where ammunition is sold; Scrounger or other perk effects on ammunition; skill and perk scaling of consumables beyond what is stated, stacking and replacement rules; workbench access conditions, the merchant repair price formula; stock detail beyond the five categories, loss and safe-point detail, Megaton destruction effects on merchants; the Fallout 3 AP regeneration rate, the hit-chance formula, body-part damage multipliers, the shipped default difficulty and whether it can be changed mid-game. No non-English source and no video segment were read, and no second publication was checked for armor, ammunition, merchants, crafting or workbenches.

Counting rules used for source counts in the gear pass: every Fandom page counts as one source (the wiki), SuperCheats one, the 2012 blog one. Every `_source:` label was recomputed from those publications, not copied; a table whose rows differ in label is split so each table carries one label.

## Community sweep (2026-12-24)

- Reddit: only the first page of the r/fo3 top lists (all time, year, month; about 55 titles) opened, nearly all pictures and jokes. Reddit's search answered with a challenge page and the thread reader found nothing, so no thread was read. A person can search r/fo3 in a browser.
- Steam community: 15 guides were fetched, each with its first page of comments. Pictures in them were not read (two guides are mostly pictures), and the long starter walkthrough was read only up to Springvale. What was new is in `settings.md` (starting problems), `items/builds.md` and `achievements.md`. Raw text: `archive/research_raw/2026-12-24_steam_community/`.

## Always-blocked categories

- **Developer-authored achievement descriptions** are publisher text; the guide records achievement names verbatim and paraphrases trigger conditions.
- **Save-file field meanings:** the header table above describes the format in general, not any particular save's current state.
