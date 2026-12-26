# Jikkyou World Soccer 2: Fighting Eleven (SNES) – English translation (beta)

> [!IMPORTANT]
> **This is a beta (v0.9).** The game is in English from start to finish, but it is still being playtested. If you find
> a mistake, please open an [issue](../../issues) with a screenshot.

> [!WARNING]
> This patch is for the **(Rev 1) (NP)** ROM, the Nintendo Power version. **It does not work on the other Japanese
> versions of the game.** Check the CRC32 below.
> Don't load save states made with the Japanese game. Start the game from power on.

Fan patch that translates **Jikkyou World Soccer 2: Fighting Eleven** (Konami, 1995, Super Famicom) into American
English, with **subtitles for the Japanese announcer**.

| Title | Main menu |
|---|---|
| ![Title](screenshots/01_title.png) | ![Main menu](screenshots/02_menu.png) |

## Features

- Menus, messages, training and scenario briefings, player names, team names and the title logo are in English.
- **Small English subtitles for the announcer**, drawn by the game itself: coin toss, plays, goals, penalties and the
  stadium's big screen. No special emulator is needed.

Note: the voices are still in Japanese.

## The subtitles in action

| Coin toss | Goal |
|---|---|
| ![The conditions are perfect.](screenshots/03_sub_toss.png) | ![A fine goooooal!](screenshots/04_sub_goal.png) |
| **Celebration** | **Penalties** |
| ![Bravo!](screenshots/05_sub_bravo.png) | ![Taking it: number 9.](screenshots/06_sub_penalty.png) |

## Quality of life

Small extras that the original game does not have:

- **Subtitles ON/OFF**: Commentary in OPTIONS. *Subs* is voice and subtitles, *On* is voice only, *Off* is neither. The
  battery save remembers whether you want subtitles.
- **Secret codes are saved**: enter each one only once. In the original they are lost when you turn the console off.
- **A message on the title screen** says which code went in, and entering a code again turns it off.

![Options](screenshots/07_options.png)

## Download and patching

Download the zip from [Releases](../../releases) or take the files from the `patches` folder. No game is provided.

1. You need `Jikkyou World Soccer 2 - Fighting Eleven (Japan) (Rev 1) (NP).sfc` (no copier header).
2. Apply `fighting11_en_v0.9-beta.bps` with Floating IPS (flips), beat or Rom Patcher JS. Always patch the original
   Japanese ROM, not one already patched.
3. Use an accurate emulator, such as Mesen or bsnes.

| ROM | Size | CRC32 | MD5 | SHA-1 |
|---|---|---|---|---|
| Before (Japanese, Rev 1, NP) | 3,145,728 | D9C47B04 | 0938e286d17bad969fe6da0ab7a6c516 | 8eb7cf2902be0d6a43051fe8680c6ef5d6fa611e |
| After (English) | 4,194,304 | 2EB61487 | 7e85a3d72b07a431863d6dcdd9ef688b | 78c4e8082ea76e3522bae82ef3c5268057f5f60a |

If your patched ROM has a new file name, rename the .srm to match it.

## Secret codes

All three codes are the original game's own. Enter them with **controller 2** on the title screen, at PRESS START, before
pressing Start.

| Code (controller 2) | Effect |
|---|---|
| Up, Up, Down, Down, Left, Right, Left, Right, B, A | The referee and linesmen are dogs |
| R, Up, Down, L, X, B, Left, A, Right, Y | Six ALL STARS teams in Open Game (press L at EUROPE 1) |
| Left, Right, Left, Right, B, A, B, A, X, Y | 999 points per team to raise your players in Stats, before a match. Turning it off keeps the players you already raised |

## Known issues

- **Not tested on a real console.** If you try it on one, please open an [issue](../../issues) and say how it went.
- The subtitles on the big screen for own goals, comebacks and hat tricks were checked by opening those screens directly,
  not after a real play.
- The subtitles come from an automatic transcription of the voices, so some lines may be wrong.

## How it was made

* The texts were taken out of the game, translated and put back, with new letters. The title and the pictures with words
  were drawn again in English.
* The subtitles are a new small program inside the game. It knows which phrase the announcer is saying and draws the line.
* Made with the help of **AI** (Claude, by Anthropic): translation, changes to the program and tools. No Japanese speaker
  has checked the translation, so there may be mistakes.
* Tested in Mesen and in the Mesen-S core of RetroArch.

## More screenshots

| | |
|---|---|
| ![Team select](screenshots/08_team.png) | ![Scenario mode](screenshots/09_scenario.png) |
| ![International Cup](screenshots/10_cup.png) | ![Trial mode](screenshots/11_trial.png) |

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
