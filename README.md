# Arcadian

A console arcade for Windows written in C++. Six classic games, one program, and a console renderer that draws in 24-bit colour with smooth animation, particles and mouse support, all without any external library.

This version was enhanced with AI assistance (Claude, by Anthropic). It grew out of a plain text-menu console game collection and was rebuilt with a custom renderer, a CPU opponent, difficulty levels and persistent records.

## The games

| Game | What it is | Levels |
|---|---|---|
| Breakout | Real-time brick breaker with power-ups, combos, screen shake and a ball trail | Easy, Normal, Hard (lives, ball speed, paddle size, drop rate) |
| Connect Four | Shaded discs that drop with a bounce, a glowing win line, two players or against the computer | Two Players, CPU Easy, CPU Normal, CPU Hard |
| Guess the Flag | Flags start pixelated and sharpen until you name them, with hints and a timer on Hard | Easy, Medium, Hard |
| Guess the Number | Range bar and heat meter that show how close you are | 1-50, 1-100, 1-1000 |
| Hangman | Swinging pixel gallows, letter tiles, on-screen keyboard you can click, hints | Easy, Medium, Hard (word length and hints) |
| Minesweeper | Mouse or keyboard, chording, safe first click, chain explosion | 5x5, 7x7, 9x9 |

## Features

- 24-bit colour and half-block pixels (twice the vertical resolution of the console), drawn with a diff-based renderer so it does not flicker
- Animated intro, shutter transitions between screens, particles, confetti and screen shake
- Keyboard and mouse control throughout
- Three colour themes (Sunset, Candy, Aurora), switched with T in the menu
- Sound effects, with M to mute
- Connect Four computer opponent using minimax search with alpha-beta pruning; the difficulty sets how many moves ahead it looks (1, 3 or 6) and how often it errs
- Hall of Fame with a separate record for every game and every difficulty, kept between sessions

## Controls

| Key | Action |
|---|---|
| Arrow keys / mouse | Move and select |
| ENTER / click | Confirm |
| ESC | Back (or quit from the main menu) |
| T | Change theme (main menu) |
| M | Mute or unmute |
| P | Pause (Breakout) |

Each game shows its own controls on screen.

## Requirements

- Windows 10 or newer (it uses the Windows console API)
- A console window of at least 112 x 36 characters; 120 x 40 or larger is better. Windows Terminal may ignore the automatic resize, so enlarge the window by hand if you see the "please enlarge" message.
- A C++14 compiler to build it

## Build

Visual Studio: create a Console App project, replace the main source file with `Arcadian.cpp`, and build. Default settings work.

MinGW-w64 / g++:

```
g++ -std=c++14 -O2 -o Arcadian.exe Arcadian.cpp -static
```

## Files

```
Arcadian.cpp        the full arcade (menu with all six games)
games/
  Breakout.cpp
  ConnectFour.cpp
  GuessTheFlag.cpp
  GuessTheNumber.cpp
  Hangman.cpp
  Minesweeper.cpp   each one is a complete standalone program
```

Each file in `games/` includes its own copy of the engine, so it builds on its own with the same command as above.

## Saved records

Records are stored in `%APPDATA%\Arcadian\highscores.txt`, so they are the same wherever the program is launched from. All the programs in this repository share that file. The Hall of Fame screen shows the exact path.

## Notes

The code compiles cleanly with MinGW-w64 and has been run against randomised input under a memory checker. Bug reports from real Windows consoles are welcome.
