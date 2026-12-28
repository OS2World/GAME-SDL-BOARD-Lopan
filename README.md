# GAME-SDL-BOARD-Lopan

## 0.9r3 (SDL3)

* **Ctrl+X** quits the game.
* **Alt+Enter** switches between full screen and window.

## 0.9 Release 2 (SDL3)

* This version uses SDL 3 instead of SDL 2. The DLLs it needs are in the release zip; the
  kLIBC runtime (`libcn0`, `libgcc1`) must be installed. Where this file still says SDL2
  below, it describes the earlier release.
* SDL3 for OS/2 is still an alpha port. Building needs the SDL3 tree in `LIBs/LIB-SDL3`
  next to this repository (see the makefile, `SDL3DIR`).
* Tried only in an ArcaOS virtual machine.

Lopan is a game similar to Mahjong. It is a game when you have to unload all the titles to clean up the board.

LICENSE
===============
* 

COMPILE TOOLS
===============
* gcc
 
AUTHORS
===============
* Port by Dave Yeo
* Author: Dave Ashley

LINKS
===============
* https://www.linuxmotors.com/linux/sdllopan/
