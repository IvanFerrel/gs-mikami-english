# GS (Ghost Sweeper) Mikami - English translation (PC Engine Super CD-ROM2)

An English translation patch for the 1994 Banpresto adventure game, all three chapters. It is a patch only: **the game is not included**. You need your own copy of the Japanese disc.

**[Download the patch](https://github.com/IvanFerrel/gs-mikami-english/releases/latest)**

| ![title](screenshots/01_title.png) | ![menu](screenshots/02_menu.png) | ![story](screenshots/03_story.png) |
|---|---|---|
| ![gate talk](screenshots/04_gate_talk.png) | ![card fight](screenshots/05_card_fight.png) | ![card fight 2](screenshots/06_card_fight_2.png) |
| ![balloon](screenshots/07_balloon.png) | ![buttons](screenshots/08_buttons.png) | ![town map](screenshots/09_town_map.png) |

## What is in English

- All the text balloons of the three chapters.
- Menus, buttons, cards, names, fight signs, title logo, chapter titles, expense reports, bonus menu and staff credits.
- Subtitles drawn by the game itself for voices that had no text at all in the original: narration, talks before the fights, card fights and the main menu.

Everything you see in a normal game is in English, except a few signs drawn in the scenery. Three things you will probably never meet are still in Japanese: the voices of the previews in the hidden bonus menu, the wrong System Card screen, and the warnings shown when the console's save memory has a problem.

The game has two songs, and their lyrics are not translated, out of respect for their copyright. The opening song shows its title and authors once. The ending song shows nothing extra, because the staff credits are on the screen.

## Also in the patch

- Fixes for bugs of the original game: the freeze after the opening song (seen in the Beetle PCE emulator), the black screen after the expense report, garbage at the bottom of the town map, and spoken lines whose balloon never appeared.
- Red arrows on the town map over the buildings you can enter (not in the original).
- Full list, hidden functions and the guide to Yokoshima's "lust" meter: [bug fixes and secrets](patch/GS%20Mikami%20-%20bug%20fixes%20and%20secrets.txt) (contains spoilers).

## How to install

1. You need the Redump version of the disc, `GS (Ghost Sweeper) Mikami (Japan)`: one .cue and 18 .bin files.
2. Make a copy of the folder. Apply `GS Mikami - English (Track 02).xdelta` to the file `(Track 02).bin` of the copy, with Delta Patcher or xdelta3.
3. Keep the original file name, and open the .cue in your emulator with the Super CD-ROM2 System Card 3.0.

| Track 02 | CRC32 | MD5 |
|---|---|---|
| Before (Redump) | `D8ED75CF` | `94581d123168a43c4e39a3a06753fca6` |
| After (English) | `4536B12D` | `64c37771df02476253a776e41c93cbed` |

More help: [patch/README.txt](patch/README.txt). How the card fights work: [guide](patch/How%20to%20play%20the%20cards.png).

Do not load savestates made with the Japanese disc. Saves made inside the game are fine.

## Tested and not tested

Tested in the Beetle PCE core (RetroArch). Not tested on a real console. The text of the voices without balloons comes from an automatic transcription and was not checked by a Japanese speaker, so there may be mistakes. If you find one, please open an issue with a screenshot.

## Credits

- **Ivan Ferrel**: idea, direction and playtesting of the whole game.
- **Claude (AI, by Anthropic)**: translation, hacking and tools.

## Use of AI

This patch was made with the help of AI: the translation, the changes to the program and the tools. No Japanese speaker has checked the translation, so there may be mistakes.

## Legal

Unofficial fan patch, free and non-commercial, not affiliated with the owners of the game or of *Ghost Sweeper Mikami* (Takashi Shiina, Shogakukan, ADK, Toei Animation, Banpresto). All names and trademarks belong to their owners.
No game is included: you need your own copy of the disc. Please don't sell this patch and don't share patched discs.
