==============================================================================
 GS (Ghost Sweeper) Mikami - PC Engine Super CD-ROM2
 English translation of the whole game, v1.0.4                     2026-12-27
 By Ivan Ferrel, made with the help of AI (Claude)
 https://github.com/IvanFerrel/gs-mikami-english
==============================================================================

FILES IN THIS PACKAGE
  GS Mikami - English (Track 02).xdelta     the patch
  README.txt                                this file: how to apply it
  How to play the cards.png                 guide to the card fights
  GS Mikami - bug fixes and secrets.txt     bugs fixed, QoL, chapter select, tricks

The game itself is NOT included. You need your own copy of the disc.


------------------------------------------------------------------------------
 1. WHAT YOU NEED
------------------------------------------------------------------------------

  - The REDUMP version of the Japanese disc:
        GS (Ghost Sweeper) Mikami (Japan)
    It is one .cue and 18 .bin files, one per track. Other versions of the
    disc (one single .bin, .iso + .wav, .chd...) will not work with this patch
    as they are. Only Track 02 is patched. Its data is in section 7.
  - A program for xdelta patches, such as Delta Patcher (it has a window) or
    xdelta3 (command line).
  - An emulator that plays PC Engine CD games, and the Super CD-ROM2
    System Card 3.0, like the original game. It also works on a
    real console with a Turbo Everdrive Pro (see section 9).


------------------------------------------------------------------------------
 2. HOW TO APPLY THE PATCH
------------------------------------------------------------------------------

  1. Copy the whole folder of the game. Work only on the copy, so that your
     original disc stays as it is.

  2. In the copy, find the file whose name ends in "(Track 02).bin".

  3a. With Delta Patcher:
        Original file : the "(Track 02).bin" of the copy
        XDelta patch  : GS Mikami - English (Track 02).xdelta
        Press "Apply patch".

  3b. Or with xdelta3 on the command line (one single line):
        xdelta3 -d -s "Track 02 original.bin" "GS Mikami - English (Track 02).xdelta" "Track 02 english.bin"
        (write the real names of your files)

  4. The patched file must have EXACTLY the same name as the original Track 02
     file and be in the same folder as the .cue and the other tracks. If your
     program made a new file, delete the Track 02 of the copy and give its name
     to the new file.

  5. Open the .cue in your emulator. Do not open the .bin.

  To check the files:

     Track 02 BEFORE the patch (Redump)      Size  44304624 bytes
        CRC32  D8ED75CF
        MD5    94581d123168a43c4e39a3a06753fca6
        SHA-1  4a78d56ee058b785aa420f2a6f4819599236081f

     Track 02 AFTER the patch (English)      Size  44304624 bytes
        CRC32  3F2DDBDC
        MD5    36ccb917ae46ed9e8a42a04b4357c1ee
        SHA-1  60116c27ef78bb49dc502625d5ac575f3cfc29d4


------------------------------------------------------------------------------
 3. IF SOMETHING GOES WRONG
------------------------------------------------------------------------------

  "Checksum mismatch" or a similar error
     Your Track 02 is not the Redump one, or it was already patched. Compare
     its data with "BEFORE the patch" above.

  The game is still in Japanese
     The emulator is opening the original. Check that you opened the .cue of
     the copy, and that the patched file has the name of Track 02.

  Strange text or a freeze after loading a savestate
     Do not use savestates made with the Japanese disc or with an older patch.
     They bring the old program back. Saves made inside the game are fine.


------------------------------------------------------------------------------
 4. WHAT IS IN ENGLISH
------------------------------------------------------------------------------

  - All the text balloons of the three chapters.
  - The menus, look/talk buttons, cards, names, signs in the fights, character
    select screen, save questions, title logo, chapter cards, expense reports
    and the bonus menu.
  - Subtitles drawn by the game for voices without a balloon: narration, gate
    scene, scenes after the first fights, Okinu in the main
    menu, expense report, last scene, the Card Battle quotes, what the
    fighters shout when they attack or use a special, and in the bonus menu the
    three chapter previews and the wrong-version screen (new in v1.0.1).
  - The staff credits. No source was found for how these names are read, so
    they may be wrong: Akira Takahashi, Kimiaki Kawahara,
    Keinosuke Akachi, Akira Hashino, Koji Yamada, Mari Maruyama, Yoshiaki
    Kadowaki, Madoka Sato.

  - The signs drawn in the scenery that can be read: department store, public
    bath, talisman shop, Banpresto, Dr. Chaos's home and the karaoke television
    (new in v1.0.4). What the karaoke television says is our own caption, not
    the words of the song.

  Still in Japanese: a few scribbles in the scenery, too small to read. The warnings
  about the memory for saves are in English since v1.0.2. The opening song,
  and the ending song in the bonus art, have their title and authors, not their lyrics.


------------------------------------------------------------------------------
 5. QUALITY OF LIFE (QOL) IMPROVEMENTS
------------------------------------------------------------------------------

  - Town map: red arrows mark the 12 buildings that can be entered. The original
    game does not have them. This patch adds them. Since v1.0.4 each one also has
    a small sign with the name of the place.
  - The code of the hidden bonus menu is typed only once (new in v1.0.4).
  - Subtitles for voices that had no text at all, not even in Japanese: scenes
    without a balloon, scenes on a black background, and the card fights, with
    what the fighters shout. The game itself draws them. More about it, and the
    few voices left out, in "GS Mikami - bug fixes and secrets.txt".


------------------------------------------------------------------------------
 6. THE CARD FIGHTS
------------------------------------------------------------------------------

  LEFT / RIGHT chooses a card and button I plays it.
  Open "How to play the cards.png" to see what each card does.


------------------------------------------------------------------------------
 7. DATA OF THE ORIGINAL DISC (REDUMP VERSION)
------------------------------------------------------------------------------

  Name    GS (Ghost Sweeper) Mikami (Japan)
  System  PC Engine Super CD-ROM2
  Tracks  18 (Track 02 is data, the others are audio)
  Size    243036864 bytes in all the .bin files

  Track      Size      CRC32     MD5
   01    12968928   AEF67026  716d7bd8e2876e0d954fdf01b618457a
   02    44304624   D8ED75CF  94581d123168a43c4e39a3a06753fca6
   03    16626288   F9467EB3  a6994a915c83944371c51f8f264dee15
   04    31968384   D051494E  b9f2c6cdc8ec9f21defeca9334d15acc
   05    25857888   3D44658B  c4e20476f6e853879100c30322d73e25
   06    25495680   B338328A  f258bc6eb3ed505de41d201a87b0a6e6
   07    22640352   2229C795  42ee6718622c642196aafd4c0302aa46
   08    19479264   34038D99  b33ba143b9e9b266575d106693e2f957
   09     1267728   62CBC1EF  08fca9e0b2a699a6ce5ff96c3341ddb7
   10     2678928   11450C01  bc4dca067d0760fbe1a216ee2a13d356
   11     1331232   634C67A8  a1d93aa13190cf9ea2ac84fa6d7755e3
   12    16816800   CF8485E6  37977f8fb7f74924ccaf7adb9f777041
   13     2462544   A61B3609  238dcadc5da016ddd0ea6f660fea2044
   14     4297104   1294F05C  a4e87066859e2b65f35cf2ce80220038
   15     4532304   8364AB64  2fe75ab4367642e9665044cf57958f20
   16     4880400   9A4EB997  394ad80304216e6dc82eb1ced2668709
   17     4553472   85070FA2  7578e47c46ca5aaeb75a50219ce3c971
   18      874944   666AC6FA  36f37f9ad3d23bdb1379c7de9723a652
   .cue      1964   2F5EB192  78d26a635cc98f17495370804ae940b7


------------------------------------------------------------------------------
 8. CREDITS, USE OF AI AND LEGAL NOTICE
------------------------------------------------------------------------------

  Credits
     Ivan Ferrel : idea, direction and playtesting of the whole game.
     MUV Ville (smurfbert) : testing on a real console (Turbo Everdrive Pro).
     Claude (AI) : translation, hacking and tools.

  Project page (newest version, and the place to report mistakes)
     https://github.com/IvanFerrel/gs-mikami-english

  Use of AI
     This patch was made with the help of AI (Claude, by Anthropic): the
     translation, the changes to the program and the tools. The text of the
     voices without a balloon comes from an automatic transcription. No Japanese
     speaker has checked the translation, so there may be mistakes.

  Legal notice
     This is an unofficial fan project, free and non-commercial. It has no
     relation with the owners of the game or of Ghost Sweeper Mikami (Takashi
     Shiina, Shogakukan, ADK, Toei Animation, Banpresto). All names and
     trademarks belong to their owners.
     The game is NOT included: you need your own copy of the disc. Please do not
     sell this patch, and do not share discs that are already patched.
     It comes with no guarantee. Use it at your own risk, on a copy.


------------------------------------------------------------------------------
 9. WHAT IS NEW IN V1.0.4, AND THE REAL CONSOLE
------------------------------------------------------------------------------

  New in v1.0.4
    - Town map: a sign with the name of the place over each of the 12 buildings.
    - Signs in the scenery in English (see section 4).
    - Subtitles for the shouts in the last fights of chapter 1 (the three
      Mikamis and the horse demon), and for Okinu when she hits Yokoshima in
      chapter 2.
    - Bonus menu: type the code once. The game keeps it in its save data, and
      from then on the menu opens by itself after the ending.
    - Ending: a strip of the picture no longer shows at the top of the screen.
    Tested in the Beetle PCE core of RetroArch. v1.0.4 was NOT tested on a real
    console yet. What follows is about v1.0.3.

  The problem : in v1.0.2 and older, on a real console, a line of bad pixels
                showed for an instant when a subtitle appeared. Emulators do
                not show it. It came from this patch, not from the original
                game: the subtitles sent their colors to the video chip while
                the screen was being drawn.
  The fix     : the colors are now sent between one picture and the next.
                The translation did not change.
  Confirmed   : by MUV Ville on a real console with a Turbo Everdrive Pro:
                intro movie, start of the story, three card fights and part of
                the story after them, with no glitches.
  Not tested  : the rest of the game on a real console. It was tested in the
                Beetle PCE core of RetroArch.

==============================================================================
