# GS (Ghost Sweeper) Mikami (PC Engine CD) – English translation

> [!WARNING]
> **Don't load save states made with the Japanese disc or with an older patch.** They bring the old
> program back, with strange text or a freeze. Saves made inside the game are fine.

Fan patch that translates **GS (Ghost Sweeper) Mikami** (Banpresto, 1994, PC Engine Super CD-ROM²) into
English: the whole game, all three chapters.

| Title | Card fight |
|---|---|
| ![Title](screenshots/01_title.png) | ![Card fight](screenshots/05_card_fight.png) |

## Features

- All the text balloons of the three chapters are in English.
- Menus, buttons, cards, names, fight signs, title logo, chapter titles, expense reports, bonus menu
  and staff credits are in English.
- **Subtitles for voices that had no text at all**, not even in Japanese: narration, talks before the
  fights, card fights and the main menu. The game itself draws them, no special emulator is needed.
- Five bugs of the original game are fixed (see below).
- New: on the town map, a red arrow and a **sign with the name of the place** mark the 12 buildings that can be entered.
- New: the code of the hidden bonus menu is typed only once.

Notes:
- Everything you see in a normal game is in English, also the signs in the scenery, except a few scribbles too small to read.
- What the karaoke television says is our own caption, not the words of the song.
- The lyrics of the two songs are not translated, out of respect for their copyright. The opening song
  shows its title and authors once, and so does the ending song in the bonus art. During the ending
  itself nothing extra is shown, because the staff credits are on the screen.

## What's new

**v1.0.4**

**This looks like the final version: there are no known problems left to fix.** If you find one, please open an [issue](../../issues).

- **Town map**: a sign with the name of the place over each of the 12 buildings you can enter.
- **Signs in the scenery** in English: department store, public bath, talisman shop, Banpresto, Dr. Chaos's home and
  the karaoke television.
- **New subtitles**: the shouts in the last fights of chapter 1 (the three Mikamis and the horse demon), and Okinu
  hitting Yokoshima in chapter 2.
- **Bonus menu**: you type the code only once. The game keeps it in its save data, and the menu opens by itself after
  the ending.
- Fixed: a strip of the picture showed at the top of the screen in the ending.
- Tested in the Beetle PCE core of RetroArch. Not tested on a real console yet.

| | |
|---|---|
| ![Names on the town map](screenshots/09_town_map.png) | ![More names on the town map](screenshots/16_map_names.png) |
| ![Karaoke television](screenshots/17_karaoke.png) | ![Sign in the store](screenshots/18_store.png) |
| ![Glass case of the store](screenshots/19_store_case.png) | ![Public bath](screenshots/20_bath.png) |
| ![Okinu hits Yokoshima](screenshots/21_okinu_hits.png) | ![Last fight of chapter 1](screenshots/22_last_fight.png) |

**v1.0.3**

- **Now works without glitches on real hardware**, confirmed by **MUV Ville** with a Turbo Everdrive Pro (intro movie,
  start of the story, three card fights and part of the story after them).
- What was wrong: on a real console, a line of bad pixels showed for an instant when a subtitle appeared. The
  subtitles sent their colors to the video chip while the screen was being drawn. Now they are sent between one
  picture and the next. Emulators do not show this glitch, and the original game does not have it.
- The translation did not change.

**v1.0.2**

- The three warnings shown when the console's save memory is full or damaged are in English.
- Nothing else in the game changed.

**v1.0.1**

- The hidden bonus menu is now complete in English: subtitles for the three chapter previews, the
  wrong-version screen and the shopkeeper's voice, and an English background.
- The song of the bonus art shows its title and authors.
- The story did not change.

## Download and patching

Download the zip from [Releases](../../releases) or take the files from the `patches` folder. No game
is provided.

1. You need the Redump version of the disc: one .cue and 18 .bin files. Work on a copy of the folder.
2. Apply the patch to the file `(Track 02).bin` of the copy with Delta Patcher or
   [xdelta3](https://github.com/jmacd/xdelta-gpl/releases).
3. Keep the original file name, and open the .cue in your emulator with the Super CD-ROM² System Card 3.0.

| Patch | Disc (Redump) | File to patch |
|---|---|---|
| `GS Mikami - English (Track 02).xdelta` | GS (Ghost Sweeper) Mikami (Japan) | Track 02 (.bin), 44,304,624 bytes |

| Track 02 | CRC32 | MD5 | SHA-1 |
|---|---|---|---|
| Before (Japanese) | D8ED75CF | 94581d123168a43c4e39a3a06753fca6 | 4a78d56ee058b785aa420f2a6f4819599236081f |
| After (English) | 3F2DDBDC | 36ccb917ae46ed9e8a42a04b4357c1ee | 60116c27ef78bb49dc502625d5ac575f3cfc29d4 |

More help, and the data of the 18 tracks: [README.txt](patches/README.txt).

## Bugs of the original game, fixed

| Bug | Fix |
|---|---|
| Freeze after the opening song if you let it finish (seen in Beetle PCE, not in Mesen) | A sprite list said 11 parts but has 10 |
| Black screen if you press a button just after the voice of the expense report begins | The game waits 45 frames before it reads the buttons |
| Garbage at the bottom of the town map | The map stops at its last line |
| Four balloons that are on the disc but were never shown (chapters 1 and 3) | They are shown |
| A strip of the picture at the top of the screen in the ending (not compared with the Japanese disc) | The scroll is set before the screen begins |

## Guides

- [How to play the cards](patches/How%20to%20play%20the%20cards.png): what each card does.
- [Bug fixes and secrets](patches/GS%20Mikami%20-%20bug%20fixes%20and%20secrets.txt) (**spoilers**): chapter
  select, bonus menu, all the fighters, and how to fill Yokoshima's "lust" meter in every chapter.

## Technical details

- Only Track 02 (data) changes. The audio tracks are the same.
- The error correction codes (EDC/ECC) of every changed sector were made again, so the image is still valid.

| Code change | Offset in the Track 02 .bin | Bytes |
|---|---|---|
| Opening sprite list, 11 to 10 parts | 0x8FAB2 | 0B → 0A |
| Wait after the expense report voice | 0x693BD6 | 13 bytes |

## How it was made

* The texts were taken out of the disc, translated and put back. The letters, the pictures with words and
  the title were drawn again in English.
* The subtitles are a new small program inside the game, kept in empty parts of the disc. It knows which
  voice is playing and draws the balloon.
* The text of the voices without a balloon comes from an automatic transcription.
* Made with the help of **AI** (Claude, by Anthropic): translation, changes to the program and tools. No
  Japanese speaker has checked the translation, so there may be mistakes. If you find one, please open an
  [issue](../../issues) with a screenshot.
* The whole game was tested in the Beetle PCE core of RetroArch.
* On a real console (Turbo Everdrive Pro), MUV Ville tested v1.0.3 in the intro movie, the start of the story, three
  card fights and part of the story after them, with no glitches. The rest of the game has not been tested on a console. If you see something wrong
  there, please open an [issue](../../issues).

## More screenshots

| | |
|---|---|
| ![Menu](screenshots/02_menu.png) | ![Story](screenshots/03_story.png) |
| ![Talk at the gate](screenshots/04_gate_talk.png) | ![Card fight](screenshots/06_card_fight_2.png) |
| ![Balloon](screenshots/07_balloon.png) | ![Buttons](screenshots/08_buttons.png) |

### The warnings about the save memory

| | |
|---|---|
| ![Memory full](screenshots/14_memory_full.png) | ![Memory damaged](screenshots/15_memory_damaged.png) |

### The hidden bonus menu (small spoilers)

| | |
|---|---|
| ![Bonus menu](screenshots/10_bonus_menu.png) | ![Preview of chapter 1](screenshots/11_preview_1.png) |
| ![Preview of chapter 2](screenshots/12_preview_2.png) | ![Wrong-version screen](screenshots/13_wrong_version.png) |

How to open it: [Bug fixes and secrets](patches/GS%20Mikami%20-%20bug%20fixes%20and%20secrets.txt).

## Credits

- **Ivan Ferrel**: idea, direction and playtesting of the whole game.
- **MUV Ville** (smurfbert): testing on a real console (Turbo Everdrive Pro).
- **Claude** (AI): translation, hacking and tools.

## Legal

Unofficial fan patch, free and non-commercial, not affiliated with the owners of the game or of *Ghost Sweeper
Mikami* (Takashi Shiina, Shogakukan, ADK, Toei Animation, Banpresto). All names and trademarks belong to their owners.
No game is included: you need your own copy of the disc. Please don't sell this patch and don't share patched discs.
