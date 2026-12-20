# Notices, Licensing and Provenance

## Origin

*Circuit Dominion — SNES Edition* is an original homebrew game for the Super
Nintendo Entertainment System.

Repository: <https://github.com/VibezZzCoder/Circuit-Dominion-SNES-Edition>

The same address is drawn on the game's title screen and on its About page
(HOW TO PLAY, ABOUT), so a copy of the ROM still says where it came from with
every other file removed.

## Licence

Everything in this package that is this project's to license is released
under **Creative Commons Attribution-NonCommercial-NoDerivatives 4.0
International (CC BY-NC-ND 4.0)**. The complete licence text is in `LICENSE`;
a plain-language summary is at
<https://creativecommons.org/licenses/by-nc-nd/4.0/>. Credit the work by
giving the repository address above.

In short: keep it, play it, and share the whole package with anyone, free and
with credit. Do not sell it and do not publish a modified version.

`PERMISSIONS.md` grants additional permissions on top of that licence, among
them that patching or repackaging the ROM to run it on your own console,
flash cartridge or emulator is fine. Read it before assuming something is
forbidden.

The licence covers copyright. It does not license the *Circuit Dominion* name
or its wordmark.

**This is not the browser game's licence.** *Circuit Dominion* also exists as
a browser game, released separately under the GNU GPL version 3 or later.
This SNES edition is a separate work by the same copyright holder: a new
program written in C and 65C816 assembly for the Super NES, with its own art,
music and sound. It takes the browser game's rules, numbers, names and sound
recipes from the copyright holder's own work and contains no part of the
browser game's code or images. Neither licence governs the other, and the
browser game's licence does not apply to this package.

## What is this project's own work

- All game code: the C sources, the 65C816 assembly routines written for this
  game, the cartridge header and data declarations, and the build.
- In-game graphics: every robot, portrait, board, arena, title and interface
  picture was typed as a pixel grid or drawn by this project's own code. No
  in-game image was traced, scaled down or converted from another picture.
- The font the game draws its text with, typed as pixel grids for this game.
- All music and sound effects: every instrument and effect is synthesised
  from arithmetic by this project's tools. Nothing is recorded or sampled.
- Every on-screen string.

The separate box illustration was created with OpenAI ImageGen using the
game's title screen as its reference. The six screenshots show the game itself.

The game was made with AI coding assistants working under the copyright
holder's direction. This project does not claim more than it holds: the
licence above conveys this project's own rights and no others.

## What is not

The SNES runtime library, PVSnesLib, and the sound driver inside it,
SNESMod. They are compiled and linked into the ROM. The driver in this ROM is
an altered version; `THIRD_PARTY_NOTICES.txt` names both, gives their licence
in full and describes the alteration.

## Non-affiliation

This is an independent, unofficial homebrew project. It is **not** affiliated
with, endorsed by, sponsored by or approved by Nintendo.

"Super Nintendo Entertainment System", "Super NES", "SNES" and "Super NES
Classic Edition" are trademarks of Nintendo. They are used here only to name
the hardware this game runs on.

This package contains no commercial ROM, no console BIOS, no manufacturer SDK
code and no asset copied from any retail game.

## Warranty

None. See sections 5 and 6 of `LICENSE`. This is a homebrew ROM; run it at
your own risk on hardware you are willing to risk.
