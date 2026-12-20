# Circuit Dominion — SNES Edition (1.0)

A homebrew strategy and arena-combat game for the Super Nintendo
Entertainment System, for one player against the console or two players on
one screen.

<img src="circuit-dominion-snes-box-front.png" width="350" alt="Solar and Void commanders facing off above the board">

Two robot armies, Solar Protocol and Void Core, take turns moving across a
board. You win by destroying the enemy commander or by holding all five power
nodes at the end of your turn. When a robot moves onto an enemy the two fight
it out in a real-time arena duel, and the winner keeps the square.

Open HOW TO PLAY from the main menu or the pause menu for the rules, a
guide to every robot and the controls.

| | |
|---|---|
| ![Main menu](media/2-main-menu.png) | ![The board at the start of a match](media/3-board.png) |
| ![Duel Practice robot select](media/4-robot-select.png) | ![A duel in progress](media/6-duel.png) |
| ![HOW TO PLAY, controls](media/5-how-to-play.png) | ![Title screen](media/1-title.png) |

## Modes

- In **1 PLAYER** you command Solar Protocol against the Void Core CPU on
  EASY, STANDARD or HARD.
- In **2 PLAYERS** you share one screen. Controller 1 plays Solar and
  controller 2 plays Void.
- In **DUEL PRACTICE** you choose the robots, ground and opponent for a
  single arena duel.

## Controls

### Board

| Button | Action |
|---|---|
| A | Select, move, attack |
| B | Cancel |
| X | Robot ability |
| Y | Command menu |
| D-pad | Move the cursor |
| L / R | Jump between robots |
| SELECT | Robot card |
| START | Pause |

At the start of each turn, the green cursor returns to your commander's
starting square. Solar starts at the bottom and Void at the top. Arrows in
the mover's colour mark the last move.

Select a robot to give it gold or pink corners. White dots show where it
can move. A red X marks an opponent you can attack. If you confirm a move
while the game is saving, the dot changes to a check mark. The move will
finish on its own.

**Power nodes** are the five blue sockets with lightning bolts. Move onto
one to hold it. The blue rim stays visible and the bolts take your colour.
The NODES totals show how many each side holds. If the other side is one
node from winning, block the fifth node or take one of theirs.

Holding five nodes takes five robots. With fewer than five left, defeat
the enemy commander to win. Nodes still give you repairs and points.

- End your turn on a node to repair 12% of that robot's maximum HP.
- At the start of each round, one or two nodes earn you one command point.
  Three or more earn two. You can store three points.
- Press Y to spend points on powers while your commander is alive.

During the CPU's turn only START works.

### Duel

| Button | Action |
|---|---|
| D-pad | Move |
| B or R | Fire (hold) |
| Y or L | Special, when its meter is full |
| START | Pause during countdown or combat |
| A | Advance a board duel result after the knockout |

With MANUAL aim (set in OPTIONS), holding fire locks your aim. Release fire
to aim again.

At the end of a board duel, the defeated robot breaks apart. Look for
**P1 WINS**, **P2 WINS**, **CPU WINS** or **DRAW**. The line below tells
you whether the attacker took the square, the defender held it or both
robots were destroyed. Press A to move on once the result has settled.

In menus, A selects and B goes back. At the Quit and Restart prompts,
choose NO or YES with Left or Right and press A. B cancels.

In OPTIONS, press Y for MATCH RECORDS. Press B or Y to return to the
same option.

## Saving

One match is saved automatically at the beginning of each turn in 1 PLAYER
and 2 PLAYERS.

- **Take a break.** Press START, choose QUIT TO MENU and confirm YES. To
  resume, select CONTINUE and press A. You return to the start of the turn,
  even if you left during a duel.
- **Start over.** RESTART MATCH replaces your match. Choosing a new game
  with a match saved asks REPLACE SAVED MATCH? Leave NO selected or press B
  to keep the save. YES starts the new match.
- **Abandon a match.** Highlight CONTINUE, press X and confirm YES to
  remove just the match. Your settings and records stay.
- **Clear everything.** ERASE SAVE DATA in the main menu's OPTIONS clears
  the match, settings and records.

DUEL PRACTICE leaves your saved match and records alone. MATCH RECORDS
shows one-player wins and losses by difficulty, two-player wins by side
and total draws. Each count stops at 99.

## Play it

`circuit-dominion-snes.sfc` is an ordinary headerless NTSC Super NES ROM: 1024 KB,
LoROM, with 2 KB of battery-backed save memory and no enhancement chip.

- **Emulator:** open the file in a Super NES emulator. The battery save is
  kept by the emulator, usually as a `.srm` file next to the ROM.
- **Flash cartridge:** copy the file to the card as you would any other ROM.
  Save handling depends on the cartridge.
- **Super NES Classic Edition (SNES Mini):** add the ROM with your usual
  homebrew tool. Set the game to two players so controller 2 works.

After updating the game, boot the new ROM and choose CONTINUE. Keep the
same battery save associated with it. An emulator save state made with
an older ROM can cause problems.

## Known limits

- Two players means two controllers on one console. There is no online or
  link play, and no multitap support.
- The CPU can take a few seconds to think on HARD.
- Automated tests ran this ROM in Mesen and ares. The author played the
  previous release candidate in ares and tested two controllers on an
  earlier build. The author also played 1.0 on a Super NES Classic Mini
  with the supplied controller and CRT filter enabled. The controls felt
  good and the author noticed no graphics or sound issues. Original Super
  NES hardware, flash cartridges and PAL consoles remain untested.

## Verify your download

```sh
shasum -a 256 -c SHA256SUMS.txt
```

Run it inside this folder. Every file should report `OK`. The ROM's SHA-256
is `9c7f7758a7d43d4dac74b08a58e0243ca4114fd1b35c914964a8e0a75839a0f9`.

## What is in this package

| File | |
|---|---|
| `circuit-dominion-snes.sfc` | The game |
| `circuit-dominion-snes-box-front.png` | Front cover |
| `media/` | Screenshots shown on this page |
| `SHA256SUMS.txt` | Checksums for every file |
| `LICENSE` | CC BY-NC-ND 4.0, in full |
| `PERMISSIONS.md` | Extra permissions granted on top of it |
| `NOTICE.md` | Origin, provenance and non-affiliation |
| `THIRD_PARTY_NOTICES.txt` | PVSnesLib and its SNESMod sound driver |

There are no other builds. A file with `debug`, `test`, `stress` or
`control` in its name is a development diagnostic, not this game.

## Licence

Released under
[CC BY-NC-ND 4.0](https://creativecommons.org/licenses/by-nc-nd/4.0/): keep
it, play it, and share the whole package free with credit. Do not sell it and
do not publish a modified version. `PERMISSIONS.md` allows more than the
licence alone, including patching or repackaging the ROM to run it on your
own console, and streaming or monetising video of the game. Full terms in
`LICENSE`; origin and provenance in `NOTICE.md`.

An independent, unofficial homebrew project, not affiliated with or endorsed
by Nintendo. "Super Nintendo Entertainment System", "Super NES" and "SNES"
are Nintendo's trademarks, used only to name the hardware.

---

<https://github.com/VibezZzCoder/Circuit-Dominion-SNES-Edition>
