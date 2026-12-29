# Jikkyou World Soccer 2: Fighting Eleven (SNES) – English translation

> [!WARNING]
> This patch is for the **(Rev 1) (NP)** ROM, the Nintendo Power version. **It does not work on the other Japanese
> versions of the game.** Check the CRC32 below.
> Don't load save states made with the Japanese game or with an older version of the patch. Start the game from power on.

Fan patch (**v1.0**) that translates **Jikkyou World Soccer 2: Fighting Eleven** (Konami, 1995, Super Famicom) into
American English, with **subtitles for the Japanese announcer**.

| Title | Main menu |
|---|---|
| ![Title](screenshots/01_title.png) | ![Main menu](screenshots/02_menu.png) |

## Features

- Menus, messages, training and scenario briefings, player names, team names, endings, credits and the title logo are in
  English.
- **Small English subtitles for the announcer**, drawn by the game itself: coin toss, plays, goals, penalties and the
  stadium's big screen. No special emulator is needed.

Note: the voices are still in Japanese.

## The subtitles in action

| Before the match | Goal |
|---|---|
| ![Here in U.S.A. at the stadium.](screenshots/03_sub_stadium.png) | ![Goooooal!](screenshots/04_sub_goal.png) |
| **Celebration** | **Penalties** |
| ![England strikes first!](screenshots/05_sub_celebration.png) | ![Taking it: number 2.](screenshots/06_sub_penalty.png) |

## Quality of life

Small extras that the original game does not have:

- **Subtitles ON/OFF**: Commentary in OPTIONS. *Subs* is voice and subtitles, *On* is voice only, *Off* is neither. The
  battery save remembers whether you want subtitles.
- **Secret codes are saved**: enter each one only once. In the original they are lost when you turn the console off.
- **A message on the title screen** says which code went in, and entering a code again turns it off.
- **ALL STARS stay unlocked** once you reach the Special Game of the World Series.

![Options](screenshots/07_options.png)

## Download and patching

Download the zip from [Releases](../../releases/latest) or take the files from the `patches` folder. No game is provided.

1. You need `Jikkyou World Soccer 2 - Fighting Eleven (Japan) (Rev 1) (NP).sfc` (no copier header).
2. Apply `fighting11_en_v1.0.bps` with Floating IPS (flips), beat or Rom Patcher JS. Always patch the original Japanese
   ROM, not one already patched.
3. Use an accurate emulator, such as Mesen or bsnes.

| ROM | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| Before (Japanese, Rev 1, NP) | 3,145,728 | D9C47B04 | 0938e286d17bad969fe6da0ab7a6c516 | 8eb7cf2902be0d6a43051fe8680c6ef5d6fa611e |
| After (English v1.0) | 4,194,304 | DEC7A86F | 342b53689ba8ce365ceb5426cf2b9a80 | 8ea00e74bacc6a5775c0a7d24e6811a1f908ea43 |

If your patched ROM has a new file name, rename the .srm to match it.

## Secret codes

All three codes are the original game's own. Enter them with **controller 2** on the title screen, at PRESS START, before
pressing Start. Enter a code again to turn it off.

| Code (controller 2) | Effect |
|---|---|
| Up, Up, Down, Down, Left, Right, Left, Right, B, A | The referee and linesmen are dogs |
| R, Up, Down, L, X, B, Left, A, Right, Y | Six ALL STARS teams in Open Game (press L at EUROPE 1) |
| Left, Right, Left, Right, B, A, B, A, X, Y | 999 points per team to raise your players in Stats, before a match. Turning it off keeps the players you already raised |

| A code goes in | 999 points for the All Stars |
|---|---|
| ![Dog referee on](screenshots/12_code.png) | ![Stats](screenshots/13_stats.png) |

## What changed since v0.9 beta

- Fixed garbage graphics in Trial Mode after Training, and over a scorer's name in the goal list.
- Fixed flicker in the Trial records and torn frames in rain matches.
- Fixed help text drawn over the Training list after breaking records.
- Fixed letters that showed wrong for an instant on the save screens and in the Scenario stage list.
- Fixed the World Series endings and Championship title, the International Cup tables and the credits names.
- Subtitles: they stay still before the match, they now show on the VICTORY screen, and winning the Special Game no longer turns them off.
- Save screens: "Ending the game." and "Don't save. OK?" now say what the game really does.
- ALL STARS stay unlocked once you reach the Special Game, and the secret code messages have a new look.
- Many small fixes to text position, labels and digits.

## Known issues

- **Not tested on a real console.** If you try it on one, please open an [issue](../../issues) and say how it went.
- The final build was tested by playing 41 routes in an emulator, with many scores forced to save time. That covers every
  game mode, but not every team, stadium, option and line of commentary.
- The subtitles on the big screen for own goals, comebacks and hat tricks were checked by opening those screens directly,
  not after a real play.
- The subtitles come from an automatic transcription of the voices, so some lines may be wrong.

If you find a mistake, please open an [issue](../../issues) with a screenshot.

## How it was made

* The texts were taken out of the game, translated and put back, with new letters. The title and the pictures with words
  were drawn again in English.
* The subtitles are a new small program inside the game. It knows which phrase the announcer is saying and draws the line.
* Made with the help of **AI** (Claude, by Anthropic): translation, changes to the program and tools. No Japanese speaker
  has checked the translation, so there may be mistakes.
* The final build was tested in Mesen. Earlier builds were also played in the Mesen-S core of RetroArch.

## More screenshots

| | |
|---|---|
| ![Team select](screenshots/08_team.png) | ![Scenario mode](screenshots/09_scenario.png) |
| ![International Cup](screenshots/10_cup.png) | ![Training mode](screenshots/11_training.png) |

The original Japanese title screen:

![Japanese title](screenshots/00_title_japanese.png)

## See also

The first game, by the same author: [Perfect Eleven in English](https://github.com/IvanFerrel/perfect-eleven-english).

## Credits

- **Ivan Ferrel**: idea, direction and playtesting.
- Made with the help of AI (Claude, by Anthropic): translation, hacking and tools.

## Legal

Unofficial, free, non-commercial fan patch, not affiliated with Konami. Jikkyou World Soccer 2: Fighting Eleven is (c)
Konami. The game is not included: you need your own copy. Please don't sell this patch and don't share patched ROMs.
