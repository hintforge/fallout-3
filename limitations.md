# Fallout 3 -- Limitations & Blocked Sources

Sources I found that look useful but couldn't fully fetch -- paywalls, Cloudflare, age gates, video-only content, etc. URLs preserved so the player (or another contributor) can open them in a real browser. Updated at P1 ingestion (2026-12-09), P2 ingestion (2026-12-15; see the P2 ingestion log) and P3 ingestion (2026-12-16; see the P3 ingestion log).

## Scope limits of this guide

- **Original 2008 game only.** A remaster of Fallout 3 has been announced with no release date. This guide covers the original game; nothing about the remaster is covered, assumed or promised.
- **Vanilla, unmodded PC game** (Game of the Year Edition on Steam, `Fallout3.exe` 1.7.0.4, Steam build 14365463; exe FileVersion read from the installed file on 2026-12-09). Mod-added content and mod-changed behavior are out of scope. The one exception is the stand-alone PC stability topic in `settings.md`; no other topic in the guide depends on it.
- **Installed-file check came back `packed`.** The game's data lives in binary `.esm` plugins and `.bsa` archives; nothing was extracted, so exact item, perk and skill names come from web research, not from the game's own files.
- **Save files:** the game had never been launched at setup, so no save existed to inspect. No save file was opened or inspected by any research.

## How to read this file
- Each entry: topic, URL, block type, what I could glean, best alternative I did get to.
- Each per-topic file (in `puzzles/`, `[areas]/`, `items/`, `sections/`) also lists its own blocked sources at the bottom -- the player rarely needs to come hunting here.
- This file is the catch-all for sources that didn't fit a specific topic.

## Block types
- **paywall** -- content gated behind a subscription or article limit
- **cloudflare** -- Cloudflare bot challenge / 403 / 503 from WebFetch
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

Access checked 2026-12-09 by the P1 research run (one combined earlier search plus direct page checks; this does not prove no other tools exist). Unread coverage is not confirmed game data. Merged by canonical URL.

### Fallout 3 Interactive Flash Map (fan-made) -- ModDB listing
- Source: https://www.moddb.com/games/fallout-3/addons/fallout-3-flash-map
- Block type: none for the listing (read through the local browser fetch, verdict ok); the tool itself is Flash-based and was not run
- What I could glean: file `Fallout_3_Flash_Map.rar`, 296 KB, uploaded by GameWatcher on Nov 6th 2008, 264 downloads; description "interactive world map by Zazoum. By hovering over them, you see all map markers and their names." Only marker names are documented; no per-item collectible data on the page.
- How to use: a person could download it, but Flash is not runnable in current browsers. Wider-spoiler warning: map markers may reveal late-game areas.

### Fallout 3 Interactive Flash Map -- FileFlanet / FilePlanet listing
- Source: https://www.fileplanet.com/archive/p-19012/Fallout-3-Interactive-Flash-Map
- Block type: cloudflare (WebFetch 403; the local browser was redirected to a Cloudflare challenge, verdict "blocked"); not bypassed.
- Why I think it has the answer: the search snippet said special items, stations, skill books and Enclave camps, with 6 of 13 skill-book groups added.

### Gamer Guides maps and collectible pages
- Source: https://gamerguides.com/fallout-3/maps (landing page) and https://www.gamerguides.com/fallout-3/guide/miscellaneous/bobbleheads/skill-bobbleheads
- The maps page was read: it shows "0 Map 0 Markers", "Coming Soon!" and a premium "Map Explorer" upsell, so no data is usable; the brief's claim that it covers bobbleheads, skill books and schematics is NOT supported by the page as read. The skill-bobblehead page was read (WebFetch summary): 12 of 13 skill bobbleheads (Barter not in the summary) at container level; the page has ad and subscribe pop-ups but is free to view.

### Nexus Mods (three pages; mods, not vanilla ground truth)
- https://www.nexusmods.com/fallout3/mods/26304 = "Stats Calculator and Checklists" (a Google-Sheet/Excel spreadsheet by KintsugiAura, v1.0, 2024-06-23, tracking SPECIAL, skills, bobbleheads, skill books and perks; Comprehension +2 per book; the spreadsheet itself was not opened).
- https://www.nexusmods.com/fallout3/mods/17230 = "Bobblehead Run" (MOVES 15 of 20 bobbleheads, so its locations are NOT vanilla; read truncated at 6,000 characters).
- https://www.nexusmods.com/fallout3/mods/14774 = "Bobblehead - Collectors Book" (a King Shelby mod adding an in-game book with all 20 bobblehead locations, map and compass markers; a mod).

### Readable location-organized inventories (text)
- StrategyWiki Bobbleheads https://strategywiki.org/wiki/Fallout_3/Bobbleheads (read: 20 bobbleheads, room level, missables flagged; last edited 17 July 2014).
- Prima Games https://primagames.com/games/fallout-3/tips/fallout-3-bobblehead-locations-science-luck-and-more (read: 20 bobbleheads with zone ids and latitude/longitude, dated Oct 8 2015).
- GameRevolution comprehensive guide https://www.gamerevolution.com/guides/42324-fallout-3-skillequipmentcollectible-guide-2 (partly read: about 195,000 characters, only the first 40,000 read; the zone and collectibles parts were not reached).
- GamePressure bonuses https://www.gamepressure.com/fallout3/bonuses/z016a8 (WebFetch summary only; the page has a no-copying notice).
- ludo.guide skill-book pages https://www.ludo.guide/guide/fallout-3/miscellaneous/skill-books (two titles read in full; the other 11 titles' pages exist and are a P2 target).
- Found, not read: GRYOnline.pl atlas by sectors 1-10 and bobblehead list pages (Polish); Nukapedia "Fallout 3 world map". Recalled, access NOT checked: Map Genie / IGN-style interactive maps for Fallout 3 (existence unverified). Not applicable: a Game8 collectible map exists for Fallout: New Vegas only.

### Re-checked and added at P2 (2026-12-15; none run or installed)

Discovery was a handful of searches, which does not prove no other tools exist.
- Fallout wiki "Fallout 3 world map" interactive map, named by the wiki's World map page: https://fallout.fandom.com/wiki/World_map -- not fetched; marker coverage unverified.
- gamepressure.com "Maps of the world" (ten sector maps and an alphabetical location list with sector numbers): https://www.gamepressure.com/fallout3/alphabetical-list-of-primary-locations/zc1650 -- the list was read; map images were not viewed; an "Interactive Maps" menu was not checked.
- UHS Hints "Eastern Ruins Map" and interior-region summary: https://www.uhs-hints.com/uhsweb/hints/fallout3/1026 -- text read, image not viewed; the UHS Reader program is paid, the web pages are free.
- ModDB tutorial "capital wasteland google map": https://www.moddb.com/games/fallout-3/tutorials/capital-wasteland-google-map -- a fan map with unique weapons and locations per a search snippet; not read.
- Nexus Mods "Missing unique armor": https://nexusmods.com/fallout3/mods/2072 -- adds 31 unused unique apparel pieces per a snippet; a mod, relevant only to the cut-item list in `items/armor.md`.
- CASM autosave-management mod: named by Steam forum posters, no address found; a mod.
- Map Genie: no Fallout 3 page found, existence unverified. GRYOnline.pl atlas: world map and sectors list places only.
- Cyberly bobblehead FAQ and Carl's Guides: see the P2 ingestion log below (blocked or timed out).

### Re-checked and added at P3 (2026-12-16; none run or installed)

The P3 run did not re-open the base-game tools; it checked the add-on coverage of the ones it met. One search proves nothing about other tools. Merged by canonical URL.
- Fandom add-on map pages (each add-on page links one: "Operation: Anchorage map", "The Pitt map", "Point Lookout local map"): https://fallout.fandom.com/wiki/Operation:_Anchorage_(add-on), https://fallout.fandom.com/wiki/The_Pitt_(add-on), https://fallout.fandom.com/wiki/Point_Lookout_(add-on) -- the add-on pages were read; the map images were not viewed.
- gamepressure add-on guides: a "Map of the World" page for Operation: Anchorage (https://www.gamepressure.com/fallout3operationanchorage/appendix/z61876) and a "Maps" page for The Pitt (named in the Pitt guide's menu next to https://www.gamepressure.com/fallout3thepitt/list-of-achievements/zd1af5; its own address was not noted) -- not viewed.
- Super Cheats guide (https://www.supercheats.com/guides/fallout-3/broken-steel): a "Point Lookout Map" page and per-add-on exclusive-equipment pages; the Broken Steel weapons page returned no body text -- not viewed.
- Gamer Guides maps (https://www.gamerguides.com/fallout-3/maps), the Fallout 3 Interactive Flash Map (fileplanet, moddb) and Nexus mods 26304, 17230 and 14774: not re-checked at P3; add-on coverage unknown. Gamer Guides' add-on walkthrough pages were readable (Paving the Way read).

### Re-checked and added at P4 (2026-12-16; none run or installed)

Three searches do not prove no other tools exist. Merged by canonical URL; unread coverage is not confirmed game data.
- Fallout wiki gear pages (weapons, armor and clothing, consumables, ammunition, unique weapons, merchants, doctors, crafting, workbench; https://fallout.fandom.com/wiki/Fallout_3_weapons and the sibling pages in `sources/p4_references.md`): item tables with Form IDs "derived directly from the G.E.C.K."; readable through the local browser fetch tool (WebFetch is blocked for the Fandom host); read at P4. Human use: item look-up by name.
- SuperCheats guides (https://www.supercheats.com/guides/fallout-3/weapons, /items, /trade-caravans): about 80 weapon rows, 70 consumable rows and the caravan table; user-submitted, undated; read at P4 as the second publication. Its armor page (https://www.supercheats.com/guides/fallout-3/armor-and-clothes) is empty.
- GameRevolution equipment guide (https://www.gamerevolution.com/guides/42324-fallout-3-skillequipmentcollectible-guide-2): about 195,000 characters, equipment part unread; search result only.
- G.E.C.K. wiki and xEdit (https://geck.uesp.net/wiki/VATS_Settings): exact game settings and records; the wiki is blocked by a Cloudflare check, xEdit was not tried. Human use: open the settings pages in a browser.
- A character planner or gear-comparison page: none found by three searches; absence is not evidence none exists.

## Entries

### Steam Community achievements stats page -- platform achievement names
- Source: https://steamcommunity.com/stats/22370/achievements
- Block type: empty (the page returns "No stats are available at this time." on 2026-12-09, at the P1 research run and again at ingestion).
- Best alternative I did get to: the Xbox 360 list on StrategyWiki, TrueAchievements, GamePressure and GameRevolution; see `achievements.md`.
- Re-fetched at P3 ingestion (2026-12-16) for the platform recount: the same message, "No stats are available at this time."; the add-on names were compared with the TrueAchievements Xbox 360 / Games for Windows LIVE list instead (receipt in the build's completeness check).

### Steam store page for Fallout 3 GOTY
- Source: https://store.steampowered.com/app/22370/Fallout_3_Game_of_the_Year_Edition/
- Block type: age-gate (not bypassed). Would settle whether a "Steam Achievements" feature tag exists.

### SteamDB patch notes for update 1.7.0.4
- Source: https://steamdb.info/patchnotes/7447090 -- Cloudflare block; the block page also carried text telling automated clients to stop, which was not acted on as an instruction and no further SteamDB requests were made. The Steam news item https://store.steampowered.com/news/app/22300/view/3025467466253590517 is a JavaScript shell only. The patch-note wording is second-hand (PC Gamer, NME, GIGA, GamesRadar).

### UESP Oblivion / Skyrim save-file format pages
- Source: https://en.uesp.net/wiki/Oblivion_Mod:Save_File_Format -- cloudflare (both fetch tools); not read. Closest public relative of the `.fos` layout.

### Other blocked or unread pages
- TweakGuides Fallout 3 guide https://www.tweakguides.com/Fallout3_1.html -- connection refused; best known source for launcher and in-game option names.
- fallout.wiki mirror pages, geck.uesp.net (GECK wiki), Destructoid GFWL report, GameStar collectibles guide https://www.gamestar.de/spieletipps/guide,16451.html (German; game not confirmed) -- Cloudflare blocks.
- Search-lead pages never opened: NME/CBR/TechSpot/GameSpot/Neowin/TheGamer/KitGuru/gHacks GFWL articles; GIGA, PC Games, StopGame.ru and DTF.ru walkthroughs; GRYOnline per-quest pages; UHS Hints build page https://www.uhs-hints.com/uhsweb/hints/fallout3/51131; Nexus skill-book value mods (e.g. https://www.nexusmods.com/fallout3/mods/26550).
- Video: no transcript tool was available. Found but not read: a YouTube FOSE-after-1.7.0.4 fix video linked in a Steam thread, ModDB setup videos, one TrueAchievements-embedded walkthrough, behemoth and bobblehead walkthroughs.
- Reddit (r/fallout3, r/Fallout, r/fo3): the reddit reader returned "unavailable" and old.reddit.com showed a login wall; no thread was read. [Reddit source unreachable -- canonical URL: reddit.com/r/fo3/search?q=missable]

## Save file format (`.fos`)

One community wiki (falloutmods.fandom.com "FOS file format", https://falloutmods.fandom.com/wiki/FOS_file_format) publishes the Fallout 3 header: fileId "FO3SAVEGAME" (char[11]); saveHeaderSize; unknown1 ("possibly file version number, always 0x30"); screenshot width and height; saveIndex; pcName; pcKarma (karma rank title); pcLevel; pcLocation; playtime ("###.##.##"); fields separated by a 0x7C byte; raw interlaced RGB screenshot (width x height x 3); unknown2 (always 0x15); plugin structure size and count; the plugin list (names such as Fallout3.esm); unknown3 (114 bytes, "Unknown, important"); a stat block of 26 DWORDs (Quests completed; Locations discovered; People killed; Creatures killed; Locks picked; Computers hacked; Stimpacks Taken; Rad-X Taken; RadAway Taken; Chems Taken; Times Addicted; Mines Disarmed; Speech Successes; Pockets Picked; Pants Exploded; Books Read; Bobbleheads Found; Weapons Created; People Mezzed; Captives Rescued; Sandman Kills; Paralyzing Punches; Robots Disabled; Contracts Completed; Corpses Eaten; Mysterious Stranger Visits). The Xbox 360 `.fxs` format closely resembles the PC format from offset 0000D000 on but is not interchangeable. The same page says unknown fields are unknown. Nothing is documented after the stats block (change records, FormID array, global data), nor any compression or checksum.

What is only a guess: a New Vegas parser (https://github.com/gavmor/fnv-save-explorer) documents a New Vegas layout (uncompressed little-endian header; a 64-byte language field after the version that Fallout 3 omits; a File Location Table of absolute offsets after the plugin list, then global data, change forms and a FormID array) and says the signature is shared with Fallout 3. That the Fallout 3 body follows the New Vegas layout, and whether any part of the Fallout 3 file is compressed, are hypotheses (the one zlib statement found concerns BSA archives and plugin records). Not documented: how the Steam 1.7.0.4 build differs. The byte table is community reverse-engineering from the Oblivion era, not an official specification. Public tools: Nexus-Mods node-gamebryo-savegames (https://github.com/Nexus-Mods/node-gamebryo-savegames; parses Fallout 3, New Vegas, Fallout 4, Oblivion, Skyrim; README gives build steps only); FNV Save Explorer (New Vegas only); two forum mentions of unnamed personal tools. Not a save parser: MattMS ESM_reader (plugin files).
(Source: one community wiki for the header table [ref 427, single source, community-wiki class, medium confidence]; the other pages in refs 401-406, 428, 429 document no Fallout 3 fields. This note carries no claim metadata by design; the field-by-field mapping is `save_schema.md`.)

## Gaps and unresolved conflicts (P1 ingestion log)

Conflicts kept in the corpus with `[Contradicted across sources -- see notes]` and where:
- Rescue from Paradise placement in the quest order -- `nav/architecture.md` (Chapter List).
- Luck's skill bonus (ceil(LK/2) vs +1 per Luck) -- `mechanics.md`.
- Lockpick and Science Very Easy threshold (15 vs 0) -- `puzzles/lockpicking.md`, `puzzles/terminal_hacking.md`.
- Thief perk requirements (PE 4 + AG 4 vs AG 4 + LK 4) -- `items/abilities.md`.
- RadAway removal cap (150 vs 60-110 from a snippet) -- `mechanics.md`.
- Karma kill rule (flat -100 vs no loss unless the faction penalizes) -- `mechanics.md`.
- Skill-book copy counts (23-25, "25-infinity", Flamethrower 25 vs 30) -- `items/collectibles.md`, `items/upgrades.md`.
- Nuka-Cola Quantum total (94 placed vs "90 to find"); Quantum Chemist perk origin (settled at P3: a Broken Steel perk) -- `items/collectibles.md`.
- Missable bobblehead count (3 vs 4) -- `sections/missables.md`.
- G.O.A.T. Whisperer trigger -- `achievements.md`.
- Games for Windows LIVE end year (2013 vs 2014); achievements after the removal -- `settings.md`, `achievements.md`.
- Builds: Speech and Big Guns advice, Agility, Comprehension -- `items/builds.md`.
- Threaded-AI ini file, FOV edits, controls key labels -- `settings.md`, `controls.md`.
- Ordinal wording of the main quests on the wiki vs its own table -- `nav/architecture.md`.

Open gaps after P1 (the first three items and the z04 / z10 coverage were filled at P2, see the P2 ingestion log below): per-copy skill-book locations for 11 of 13 titles (filled); the other Quantum rows (filled); unique armor list (filled as a 42-row union list); zone-to-id coverage for zones z04 and z10 (filled); player-visible Settings tab names and slider labels; subtitle and dead-zone options; the vanilla world FOV default; Fallout 3 save body layout; implants (none found); per-faction standing (none found, unverified); New Game Plus (none stated, unverified); the addiction withdrawal numbers (possibly copied from New Vegas); the doctor repair fee; centaur, giant-ant, Sentry bot and Outcast enemy data; non-English floor: Russian, Japanese and French editorial content not read; no video transcribed and no Reddit thread read.

## P2 ingestion log (2026-12-15)

Companion tools re-checked or added at P2 were merged by canonical URL into the Companion tools section above (sub-heading "Re-checked and added at P2").

Sources found but not read at P2 (block type; how a person could use each): Cyberly bobblehead FAQ https://www.cyberly.org/game-cheats/pc-walkthroughs/fallout-3-bobblehead-faq.html (cloudflare-style robot check; settles the Japanese-version Strength note); Carl's Guides https://carlsguides.com/fallout3/bobbleheadlocations.php (timed out); GameFAQs list of every Quantum bottle https://gamefaqs.gamespot.com/boards/939933-fallout-3/46362672 (cloudflare; may give full coordinates and settle the "90" figure); PlayStationTrophies https://www.playstationtrophies.org/forum/topic/16204-nuka-cola-challenge-bottle-locations/ and XboxAchievements https://www.xboxachievements.com/forum/topic/91594-nuka-quantum-locations-check-it-out-if-you-need-some/ (cloudflare, second bottle lists); the fallout.wiki mirror https://fallout.wiki/wiki/Nuka-Cola_Quantum_(Fallout_3) (cloudflare); GameStar collectibles guide (German, cloudflare); the GameFAQs, Steam and Gematsu autosave threads named in the result (search snippets only); UHS "Guided Tours" pages for the metro areas (not located); Reddit r/fallout3 (reddit-reader unavailable, old.reddit.com login page): [Reddit source unreachable -- canonical URL: https://www.reddit.com/r/fallout3/]; video walkthroughs of any topic (no transcript tool).

Conflicts kept at P2 with `[Contradicted across sources -- see notes]` and where:
- Very Easy lock threshold (wiki 15 versus the game ini 0) -- `nav/architecture.md` (Locks and Keys); still unresolved.
- Paradise Falls entry rules and bribe amount (StrategyWiki, Gamer Guides, gamepressure, a Korean-blog repost) -- `nav/z02_northern_mountains.md`.
- Fast-travel time cost (wiki: one hour; Russian travel article: proportional to distance) -- `nav/architecture.md` (Support Topology).
- Autosave triggers (fixed versus optional, forum reports) -- `nav/architecture.md` (Support Topology).
- Grid and FAQ id slips (UHS, Prima, gamepressure ids; the FAQ files the National Archives under 7.11) -- `nav/architecture.md` (Location disambiguation).
- Bobblehead coordinates (Super Cheats differs from Prima and the FAQ on four rows; Luck has a pair in one source only) and the Medicine window count -- `items/bobblehead_locations.md`.
- Missable bobblehead count (3 versus 4): settled as a counting-rule difference, four can be lost; Repair's mechanism is one source -- `items/bobblehead_locations.md`, `sections/missables.md`.
- Skill-book anchors that differ by source (Big Book of Science row 7 and 13, Chinese Army rows 2, 17, 19, 25, Duck and Cover! rows 8, 10, 23, D.C. Journal rows 3, 8, 23, Dean's Electronics row 4, Pugilism rows 2, 9, 19, 21, 23, Tales rows 5, 7, 14, 16, 20, Tesla rows 7, 18, Grognak row 7 and 11, Guns and Bullets rows 4 and 19) and the +3 or +10 percent reward values ludo.guide prints for several titles (the wiki and UHS say +1) -- `items/skill_books_noncombat.md`, `items/skill_books_combat.md`.
- Flamethrower title "all 30" versus 25: settled as 25 fixed plus one respawning copy; the respawn interval differs (72 or 73 hours versus 3 to 5 days) -- `items/skill_books_combat.md`.
- Unique weapons: Stabhappy (fixed raider versus random drop), Ol' Painless (safe versus carried), a named unique pistol (two sources disagree on where it is obtained), The Tenderizer (door component versus a stash key); the P1 count of 43 versus 39 -- `items/weapons.md`.
- Unique armor total (43 category pages, 47 highlighted rows, 40 FAQ "Outfit" entries), Ranger battle armor (Limit 5 versus unique), Dad's wasteland outfit, makeshift gas mask -- `items/armor.md`.
- Schematic effect (P1: 75% / 100% / 125% of Repair; a 2008 FAQ: 50% / 100% / 125%), Rivet City longitude sign, Meresti longitude, Moira's Bottlecap mine (reward versus buy), the Vault 101 Rock-It spot -- `items/materials.md`.
- Nuka-Cola Quantum: Chaste Acres, Chryslus and Minefield bottle counts differ by one between the wiki and the 2009 list; Old Olney underground and Presidential metro rows (base game or add-on; settled at P3 as Broken Steel add-on rows); a German-only Capitol row -- `items/nuka_cola_quantum.md`.
- Lucky 8 ball giver (Timebomb versus Shorty), Keller transcripts (five versus four needed; a glitch route), the Keller digit order (not found) -- `items/key_items.md`.
- Dogmeat's first meeting place (Scrapyard on StrategyWiki versus the P1 line near Vault 101) -- `npcs/dogmeat.md`.
- Lincoln diary and coin-collection positions -- `items/lincoln_memorabilia.md`.
- Pre-War Books (98 versus 111), Fat Men and mini nukes (reader comments) -- `items/tracked_sets.md`.

Not covered at P2 (base-game gaps; the P3 brief carries only the DLC ones): ordered gates for zones 2 to 5, 7 to 9 and every zone from 11 on (the sources are stubs); where saving is blocked, the exact autosave options, the per-zone bed list, fast travel inside Vault 101 and the Citadel; shop-inventory and room keys (about 90 on the wiki key page, not itemised), a census of every lock, the Keller digit order; coordinates for zones 10 to 21 and the underground, and the interactive-map resources (named, not read); a second source for most unique-armor rows and five wiki category pages without a location; Pre-War Books per copy; fast-travel and rest rules not found in the sources read; a video, Reddit or non-English page for most topics (only Russian, German and German-table sources were read); the first recruitment place of Butch DeLoria (not stated by any page read); the general weapon, armor, ammunition and consumable lists (no brief asked for them at P2; P4 researched them, see "P4 ingestion log"). [location inventory incomplete]

Counting rules used for source counts at P2: ludo.guide and GamerGuides count as one source; Prima and Pro Game Guides count as one lineage; every Fallout wiki page in any language, its archive and the Nerdburglars restatement count as one. Table rows whose label cell carried a qualified sub-claim (ownership, key, anchor) were filed under the weakest label, per the weakest-detail rule.

## P3 ingestion log (2026-12-16)

One research run (claude-sonnet-5-5, single agent, no second tool to compare; stopped 2026-12-15 and finished 2026-12-16). No video segment for any add-on; no non-English page for Broken Steel, Point Lookout or Mothership Zeta (a Russian page for Operation: Anchorage and a German page for The Pitt were read). The classification was run by a separate agent before this session.

Sources found but not read at P3 (block type; how a person could use each):
- tcrf.net Fallout 3 / Operation: Anchorage https://tcrf.net/Fallout_3/Operation:_Anchorage (beta content: Beta Gauss rifle, smoke grenades, signal flare) -- cloudflare (verdict blocked, status 403); open it in a browser. The Broken Steel tcrf page was not fetched (same block expected).
- fallout.wiki Broken Steel page -- cloudflare on 2026-12-15, not bypassed. Super Cheats "BS - Exclusive Weapons" page -- the fetch returned only the site frame (javascript-dependent or empty); read it in a browser for the five Broken Steel weapon locations still unknown.
- Fandom per-ingot text on the Steel ingot page (https://fallout.fandom.com/wiki/Steel_ingot) -- collapsed on the page, text not returned by the fetch; a person can expand the sections in a browser (it would give a second source for the 100 ingot locations).
- Fandom pages not fetched: Strike team, Quartermaster (Fallout 3), Covert Ops, Take it Back!, Callahan's Magnum, Precision Gatling laser, Rapid-torch flamer, Slo-burn flamer, Electro-Suppressor, Quantum Chemist, the ending slides, Ashur's power armor, Tribal power armor, Hat of the People, Perforator, Mauler, Metal Blaster, Steel knuckles, Wild Bill's Sidearm, Hearing Voices, Thought Control, Tailing the Tomboy, Plik's Safari, The Dark Heart of Blackhall, Toy knife (timed out twice), Schmault-Tec bubblehead, one Point Lookout character page, the Bog Walker location list, Among the Stars, the alien captive recorded-log pages, Samurai's sword, Paulson's revolver, Destabilizer, Drone cannon Ex-B, MPLX Novasurge, Zeta.
- Gamer Guides first two Anchorage chapters and The Steelyard page, Gamepressure Guns of Anchorage parts, a German GameWelt Anchorage solution page, UHS Hints (https://www.uhs-hints.com/uhsweb/hints/fallout3-addons/367 and /380), Super Cheats Unsafe Working Conditions, Free Labor and Point Lookout walkthrough pages, a Spanish elite-guias page -- search hits only.
- Steam community discussions and the change.org petition on achievements, PC Gamer, NME, Destructoid, CBR and Overclock3D articles on the 1.7.0.4 update, SteamDB patch notes (https://steamdb.info/patchnotes/7447090, cloudflare block as at P1), Nexus mod 8216 (an achievement mod) -- surfaced by search, not fetched; a person can read them to confirm the Steam achievement status (the guide's statement rests on search snippets, `achievements.md`).
- Video: no transcript tool was used; the video-segment self-check is unmet for every add-on.

Achievements left unresolved (`achievements.md`, kept `scaffold`, `deferred-to: limitations`): Among the Stars (Mothership Zeta; the quest page was not read), Alien Archivist (the alien captive recording list and total were not read) and Bog Walker (Point Lookout; a collection of every location there, and the location list was not read). Blocked by: pages not fetched by the run, not by an access wall.

Conflicts kept at P3 with `[Contradicted across sources -- see notes]` and where:
- Intel suitcase numbering (Gamer Guides, Fandom and the Russian guide number the Camp Delta and depot cases differently; the ten places agree) -- `items/dlc_collectibles.md`.
- Armory stack counts (Fandom 7 microfusion cells and 7 electron charge packs versus Gamer Guides 70 and 70, 120 energy cells, 25 flamer fuel) -- `items/dlc_unique_gear.md`.
- Auto Axpert trigger (tenth ingot versus all 100) and spelling ("Auto Expert") -- `items/abilities.md`. The Mill Worker threshold is settled at 100 by the platform lists' own text (TrueAchievements and StrategyWiki, fetched at ingestion); the Gamepressure table that says "all 10 ingots" is the outlier.
- Warmonger's description (Fandom and Gamepressure versus Super Cheats) -- `items/abilities.md`.
- Add-on Quantum bottle total (the Fandom page's headline "14 additional" versus 16 table rows) -- `items/dlc_collectibles.md`.
- When to set Karma before level 30 for the three Broken Steel achievements -- `achievements.md`.
- Unique weapon rows: P3 names 32 add-on weapon rows against the 28 the P2 count removed; Electro-Suppressor is listed under both Broken Steel and Zeta -- `items/weapons.md`, `items/dlc_unique_gear.md`.

Not covered at P3 (the run's own list): the save-file item (H) for the add-ons, gap-fill of base-game single-source labels (I; no flag list was supplied), video transcripts, non-English sources for Broken Steel, Point Lookout and Mothership Zeta; Operation: Anchorage beta content; The Pitt: the Hat of the People location and one armor's access after one of the quest's two sides; Broken Steel: the ending slides, the locations of five weapons; Point Lookout: Hearing Voices, Thought Control, the Toy knife, the per-location Bog Walker list and most apparel containers; Mothership Zeta: Among the Stars, the captive-log list, six weapon locations and most apparel; the base-game questions the P3 brief listed (the Thief perk requirements, the Very Easy lock threshold, the karma kill rule, the RadAway cap, the addiction table) were not reached and stay open as at P2.

Counting rules used for source counts at P3: every Fandom page (and the archived Fandom copy) counts as one source; gamepressure, Super Cheats, Gamer Guides, StopGame (Russian) and gameswelt (German) are one source each. Every `_source:` label was recomputed from the cited references by publication counting, not copied from the result: the result's own labels counted Fandom pages one by one and so overstated several lines (for example "Confirmed: 3 sources" for three Fandom pages). A table's label is the lowest count among its rows.

## P4 ingestion log (2026-12-16)

One research run (claude-sonnet-5-5, single agent, no second tool to compare; started 2026-12-15, stopped, finished 2026-12-16). Sources actually read: the Fallout wiki (15 pages, counted as ONE publication), SuperCheats (weapons, items and trade-caravans pages, one publication, undated, 2010-era) and one 2012 blog post. No video segment, no Reddit or forum thread, no non-English page, no datamined (G.E.C.K.) page in any topic; no second publication for armor and apparel, ammunition, merchants other than the four caravans, crafting, repair or workbenches. The classification was run by a separate agent before this session.

Add-on content the P4 wiki pages listed without an add-on: the add-on for each name was found from the P3 add-on item lists (and the doctors page for Doctor Adami and Elliott Tercorien) and each name now carries its add-on flag in `items/weapons.md`, `items/armor.md`, `items/ammo.md`, `items/consumables.md`, `items/merchants.md` and `items/builds.md`. Add-on items for which no add-on was found, each written at its content tier and never as base game: the Electro-Suppressor and the trench knife schematic (`items/weapons.md`); Gen. Chase's overcoat (NPC-only), General Chase's overcoat, Enclave Hellfire helmet, Chinese general hat and Police hat (`items/armor.md`); the Scoped Gauss rifle (`items/ammo.md`). Reason in each line: two add-on pages list the same item, or no page placed it.

Counts the result stated that do not match the rows it wrote (kept as written, not resolved): clothing "61/61" with 60 rows written (`items/armor.md`); named base-game merchants "45" with 44 rows written (`items/merchants.md`).

Sources found but not read at P4 (block type; how a person could use each):
- geck.uesp.net V.A.T.S. settings (https://geck.uesp.net/wiki/VATS_Settings) and the Settings pages -- cloudflare (verdict blocked; WebFetch HTTP 403), not bypassed; open in a browser for the V.A.T.S. and difficulty game-setting values (`fVATSPlayerDamageMult`, `fDiffMult*`).
- GameRevolution "Fallout 3 Skill/Equipment/Collectible Guide" (https://www.gamerevolution.com/guides/42324-fallout-3-skillequipmentcollectible-guide-2) -- about 195,000 characters; the equipment part was never read; not opened (size and budget). A next run should read it in parts.
- UHS Hints (https://www.uhs-hints.com/uhsweb/hints/fallout3/181), stepmodifications.org topic 8957 (default ini values), Nexus Mods pages 24485, 8323, 1191 and 22581, the Chinese edition of the wiki's weapon page, SuperCheats' "Creating Custom Weapons", "Custom Weapon Locations" and "Followers" pages, four YouTube explainers -- search hits only; no transcript tool was used. The SuperCheats "Armor and Clothes" page was opened and had no body.
- Reddit r/fallout: `[Reddit source unreachable -- canonical URL: none surfaced]`; the reader search returned unavailable and old.reddit.com showed a login wall.
- GameBanshee, StrategyWiki (Fallout 3), gamepressure, GameFAQs, PlayStationTrophies, Cyberly FAQ and a fallout.wiki mirror -- named by the brief; not opened this run.

Conflicts kept at P4 with `[Contradicted across sources -- see notes]` and where:
- The one-copy schematic build condition: the wiki crafting page says 75% of Repair, the 2008 FAQ says 50% (the FAQ could not be re-read) -- `items/materials.md`, `items/weapons.md`.
- RadAway's removal (150 at Medicine 100 on the wiki, "Removes 50 Rads" on SuperCheats), Stimpak (90 versus 30) and Rad-X (75% versus 25%), consistent with Medicine scaling that no page states -- `items/consumables.md`.
- Addiction: SuperCheats lists Berry, Grape and Orange Mentats and Fire ant nectar as addictive, the wiki says they are not; the P1 claim that plain Mentats had a 0% chance is supported by neither page -- `items/consumables.md`.
- Nuka-Cola Quantum's radiation (6 on the wiki, 10 on SuperCheats and in the P1 note) -- `items/consumables.md`, `items/collectibles.md`.
- The weapon, food and chem fields where the wiki and SuperCheats differ (weights, values, crit fields, small radiation and HP differences) -- the "sources disagree" tables in `items/weapons.md` and `items/consumables.md`.
- Madame Panada's repair limit (41% on the merchants page, 51% by the formula) -- `items/merchants.md`.
- Warmonger's effect on schematics worded differently across pages (P1 and P3 records versus the crafting page) -- `items/weapons.md`, `items/abilities.md`.
- Toy knife counted as an add-on row (its Form ID is malformed); if base-game the melee unique count would be 14, not 13 -- `items/weapons.md`.

Hypotheses (low confidence): that Energy cell is the weapon page's "SEC"; that the weapon Strength minimum does not exist; the Fallout 3 AP regeneration figure (a New Vegas carry-over); the origin of the energy-ammunition workbench recycling (base game or add-on); whether the weapon multiplier multiplies the base critical chance.

Not covered at P4 (the run's own list, plus what the brief asked for): weapon repair-compatibility lists, first-sold merchant and other found places for ordinary weapons, leveled-list entry levels and item health; a second publication for armor, and the unique-versus-generic split (the bold marking was lost); where ammunition is sold; Scrounger or other perk effects on ammunition; skill and perk scaling of consumables beyond what is stated, stacking and replacement rules, the doctors' fee for healing hit points and limbs; the finding place of the 28 junk components, workbench access conditions, merchant repair prices; merchants' caps on hand, stock detail beyond the five categories, loss and safe-point detail, Megaton destruction effects on merchants; the Fallout 3 AP regeneration rate, the hit-chance formula, body-part damage multipliers, the shipped default difficulty and whether it can be changed mid-game. Self-check items 2 (non-English source), 3 (video segment) and 7 (second-publication spot-check for armor, ammunition, merchants, crafting, workbenches) are unmet.

Counting rules used for source counts at P4: every Fandom page counts as one source (the wiki), SuperCheats one, the 2012 blog one. Every `_source:` label was recomputed from those publications, not copied; a table whose rows differ in label is split so each table carries one label.

## Always-blocked categories

- **Developer-authored achievement descriptions** are publisher text; the guide records achievement names verbatim and paraphrases trigger conditions.
- **Save-file field meanings:** the header table above describes the format in general, not any particular save's current state.
