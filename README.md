# Ratings Lab

A web app that reshapes how overall ratings are spread across the players of a PES 2021 based game (SP Football Life 2025 to 2027, PES 2021). Nothing is uploaded: the files are read and written by your own browser.

## Use it
- **As a site**: open https://sea-bassey.github.io/ratings-lab/
- **As an app**: on the site, press *Install as an app* (Chrome, Edge). It then opens in its own window and works offline.
- **From disk**: open `index.html`. Everything works except installing and offline caching.

## What you can do
- **Mix**: set the average, spread, lowest and highest rating (players keep their order), a rating equaliser by band, a seeded shuffle, and ready-made starting points.
- **Rules**: stacked rules that run after the shape. Each picks players by position, age, current rating, club or league and moves them, caps them, lifts them or sets them.
- **Breakdown**: rating tiers, percentiles, positions (with trims), ages, leagues, and which abilities moved.
- **Leave out classic teams**: a switch (on by default) keeps classic and legend sides, found by name, out of every number and never changes them.
- **Clubs**: every club's best 11 and squad average, before and after. Jump to its players or add a rule for it.
- **Players**: search and filter, see every ability before and after, lock a player or give him an exact rating.
- **Save**: write into the game with a backup, or download; a CSV of every change; recipes (your settings as text) to share or keep. Undo and redo throughout.

## Finding the game's files
*Find my game* (Chrome, Edge) asks for the folder the game is installed in, then:
1. looks for `sider.ini` in that folder and the folders directly inside it;
2. reads its switched-on `cpk.root` lines in order and notes each one that has a `common/etc/pesdb` folder;
3. opens the first `Player.bin` found, the copy the game reads, and lists the others;
4. takes `PlayerAssignment.bin`, `Team.bin`, `Competition.bin` and `CompetitionEntry.bin` each from the first folder that has it, for clubs and leagues (these are only read);
5. with no `sider.ini`, checks every folder under `livecpk`.

Files are looked up by listing folders, never by asking for a name, because Chrome refuses some file names outright.

A `Player.bin` kept inside a `.cpk` file is not found; extract it and load it by hand. Other browsers have no folder access, so there you load the files by hand (pick or drop them together) and download the result.

*Save into the game* writes the new `Player.bin` in place. The first original is kept beside it as `Player.bin.before-ratings-lab`, and *Put the original Player.bin back* restores it. Close the game first.

## What it changes
Only the 25 ability values of players whose overall you changed. The game computes overall from abilities at the registered position; Ratings Lab moves the abilities that count for that position one point at a time until the formula gives the wanted number.

Players edited in the game's Edit mode keep those edits. A Master League already running keeps the ratings it started with.

## Credits and licence
MIT (`LICENSE`). The overall formula is the PES 2021 one as ported in FL2027-Toolkit's transfer module from LM AI Director. No game data is included.

## Files
`index.html` (the whole app), `manifest.webmanifest` and `icon*` (install), `sw.js` (offline).
