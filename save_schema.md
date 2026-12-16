# Fallout 3 -- save file schema notes (local tooling file, no status, no claim metadata)

Candidate field mapping for the later save-reader tool, from public documentation only (P1 ingestion, 2026-12-09). No save file was opened or inspected. Every mapping is `candidate` (published by one community wiki, https://falloutmods.fandom.com/wiki/FOS_file_format, ref 427 in `sources/p1_references.md`) unless marked otherwise; nothing is `confirmed` against a real save. Layout notes, guesses and unknowns are in `limitations.md` ("Save file format").

Format: little-endian; a header region that is not compressed per the New Vegas parser (a different game with the same signature; hypothesis for Fallout 3). Saves live in `%USERPROFILE%\Documents\My Games\Fallout3\Saves\` (`.fos`; each manual save, quicksave and autosave is its own file).

| Field (name as published) | Type / size | Published meaning | Mapping |
|---|---|---|---|
| fileId | char[11] | constant "FO3SAVEGAME" | candidate |
| saveHeaderSize | long | size in bytes of the file header, not counting this field | candidate |
| unknown1 | long | "possibly file version number, always 0x30" | candidate (unknown) |
| screenshotWidth, screenshotHeight | long, long | size of the embedded screenshot (minimum 1) | candidate |
| saveIndex | long | save number shown in the save list | candidate |
| pcName | short length + string | player name (length may be 0) | candidate |
| pcKarma | short length + string | karma rank title (for example "Vault Martyr") | candidate |
| pcLevel | long | player level | candidate |
| pcLocation | short length + string | current location name (cannot be empty) | candidate |
| playtime | short length + string "###.##.##" | for example "001.40.12" = 1 h 40 min 12 s | candidate |
| separators | char 0x7C "\|" | fields are generally separated by a 0x7C byte | candidate |
| screenshotData | width x height x 3 bytes | raw interlaced RGB | candidate |
| unknown2 | byte | "always 0x15" (the New Vegas parser says it varies in practice there) | candidate (unknown) |
| pluginStructSize, pluginCount | long, ubyte | size of the plugin structures plus 2; number of active ESM/ESP files | candidate |
| plugins | repeated short length + name | active plugin names (for example Fallout3.esm) | candidate |
| unknown3 | ubyte[114] | "Unknown, important" | candidate (unknown) |
| statStructSize, statNum | long, long | statNum = 26 for Fallout 3 (struct size 0x87) | candidate |
| stat1..stat26 | DWORD each | Quests completed; Locations discovered; People killed; Creatures killed; Locks picked; Computers hacked; Stimpacks Taken; Rad-X Taken; RadAway Taken; Chems Taken; Times Addicted; Mines Disarmed; Speech Successes; Pockets Picked; Pants Exploded; Books Read; Bobbleheads Found; Weapons Created; People Mezzed; Captives Rescued; Sandman Kills; Paralyzing Punches; Robots Disabled; Contracts Completed; Corpses Eaten; Mysterious Stranger Visits | candidate |

Not documented anywhere read: anything after the stats block (change records, FormID array, global data), compression, checksum, and how DLC state appears in the file. The 26 stat names are the Pip-Boy Data > Stats counters. The Xbox 360 `.fxs` format is not interchangeable.
