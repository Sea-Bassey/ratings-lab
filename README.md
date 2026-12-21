# Ratings Lab

**Reshape how player ratings are spread across your whole game, in your browser.**

Ratings Lab is a free tuning desk for the player database of PES 2021 based games such as SP Football Life. Open your game, drag a few faders, check what it does to every club and player, and save. There is nothing to install and nothing is uploaded: your files are read and written by your own browser.

### [Open Ratings Lab](https://sea-bassey.github.io/ratings-lab/)

![The Mix section: a chart of players at each rating, before and after, beside the shape faders](docs/images/mix.png)

## Why

Every database has a feel. Some have too many players rated 85 and over, some squash everyone into the 70s, some make the gap between a star and a squad player too small to notice. Fixing that by hand means editing thousands of players one at a time. Ratings Lab does it for the whole game at once, keeps players in the same order unless you say otherwise, and shows you the result before anything is written.

## What you can do

| Section | What it is for |
| --- | --- |
| **Mix** | Set the average, the spread (standard deviation), the lowest and the highest rating. A rating equaliser lifts or cuts players by rating band. A seeded shuffle changes the pecking order. Ready-made starting points get you going. |
| **Rules** | Stacked rules that run after the shape. Each one picks players by position, age, current rating, club or league, then moves them, caps them, lifts them or sets them. |
| **Breakdown** | Rating tiers, percentiles, positions, ages, leagues and which abilities moved. |
| **Clubs** | Every club's best 11 and squad average, before and after. Jump to its players or add a rule for it. |
| **Players** | Search and filter, see every ability before and after, lock a player or give him an exact rating. |
| **Save** | Review every change, then write into the game with a backup, or download the file. Also a CSV of every change, and recipes (your settings as text) to keep or share. |

Undo and redo work everywhere. A switch, on by default, leaves classic and legend teams out of every number and never changes them.

![Rules](docs/images/rules.png)
![Clubs](docs/images/clubs.png)
![Players](docs/images/players.png)
![The review shown before anything is saved](docs/images/review.png)

## Quick start

1. Open the site in **Chrome or Edge** on your PC.
2. Close the game.
3. Press **Find my game** and choose the folder the game is installed in. Ratings Lab reads `sider.ini` and opens the database the game really uses.
4. Shape the ratings. Press *Use made-up sample players* first if you only want to look around.
5. Go to **Save**, read the review and confirm.

To keep it as an app, press *Install as an app*. It then opens in its own window and works offline.

Firefox and Safari cannot open folders. There you load the files by hand (pick or drop them together) and download the result.

## Is it safe?

- **Your original is kept.** The first time you save into the game, the original is copied beside it as `Player.bin.before-ratings-lab`. *Put the original Player.bin back* restores it.
- **You see it first.** Nothing is written or downloaded until you have confirmed the review.
- **Only ability values change**, and only for players whose rating you changed. Names, ages, positions, skills, looks and values are not touched.
- **Nothing leaves your computer.** There is no server and no account. The whole app is one page.

Two things to know. A Master League that is already running keeps the ratings it started with, so start a new one to see your changes. Players you edited in the game's Edit mode keep those edits.

## Which games

Built for and tested with **SP Football Life 2027**. It reads the PES 2021 database format, so SP Football Life 2025 and 2026 and PES 2021 itself should work, but they have not been tested yet. If you try one, please [say how it went](https://github.com/Sea-Bassey/ratings-lab/issues).

## How it finds your files

*Find my game* asks for the game folder, then:

1. looks for `sider.ini` in that folder and the folders directly inside it;
2. reads its switched-on `cpk.root` lines in order and notes each one that has a `common/etc/pesdb` folder;
3. opens the first `Player.bin` found, which is the copy the game reads, and lists the others;
4. takes `PlayerAssignment.bin`, `Team.bin`, `Competition.bin` and `CompetitionEntry.bin` each from the first folder that has it, for clubs and leagues (these are only read);
5. with no `sider.ini`, checks every folder under `livecpk`.

A `Player.bin` kept inside a `.cpk` file is not found. Extract it and load it by hand.

## How it works

The game does not store an overall rating. It works one out from a player's abilities at his registered position. Ratings Lab picks a new overall for each player, then moves the abilities that count for his position one point at a time until the game's formula gives that number.

The shape faders bend the whole curve without changing the order of players, so your best player stays your best player.

## Problems and ideas

Open an [issue](https://github.com/Sea-Bassey/ratings-lab/issues). It helps to say which game and database you use, which browser, and the exact message on screen.

## Run it yourself

It is a static site with no build step. Open `index.html`, or serve the folder with any web server (installing as an app and offline use need a server).

`index.html` is the whole app. `manifest.webmanifest` and `icon*` are for installing, `sw.js` is for offline use.

## Credits and licence

MIT, see [LICENSE](LICENSE). The overall formula is the PES 2021 one as ported in [FL27-Toolkit](https://github.com/Sea-Bassey/FL27-Toolkit) from LM AI Director. No game files or game data are included. Not affiliated with Konami or the SP Football Life team.
