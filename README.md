# Perfect Sear - MHP3rd (PPSSPP)

A CWCheat mod for Monster Hunter Portable 3rd (PSP `ULJM05800` and HD Ver. `NPJB40001`) that adds a cooking bar while you grill meat at the BBQ, so you can lift it at the right moment.

Made by blue with the help of Muse Spark (AI). Built from scratch for PPSSPP.

## What it does

- While the meat is on the spit, a bar appears at the bottom-center of the screen. It fills as the meat cooks.
- The fill turns **yellow** while the meat is Rare, **green** while it is Well-Done, and **red** once it is Burnt. Lift the meat while the fill is green.
- The green Well-Done window is short, about a third of a second, so watch the fill as it approaches the green band. The band is marked on the bar.
- The bar is full exactly when the game stops the cooking by itself (the meat is Burnt by then).

The timing was measured from the game itself: Rare below 260, Well-Done from 260 to 269, Burnt from 270, on a scale of 0 to 330 frames.

## Install

1. Download the `.ini` for your version (PSP or HD Ver.).
2. Copy it into PPSSPP's Cheats folder, replacing the old file if there is one. Keep the exact filename (`ULJM05800.ini` or `NPJB40001.ini`) - do not rename it.
3. Enable "Perfect Sear" in PPSSPP's cheat menu.
4. Start the game fresh. Do not load an old savestate.

Please do not toggle cheats in the middle of a quest. Toggle them at the title screen or after saving.

## Notes

- The cooking bar only appears for BBQ cooking. Smithing (forging) is a menu and has no timing to show.
- The bar is deliberately plain: a dark frame with one fill. No extra decoration, so your eyes stay on the timing.
- Includes built-in FOV 21:9, same as the other mods by blue.
- This is a CWCheat file for PPSSPP. It is not an mhp3reload mod.

## Credits

Made by blue with the help of Muse Spark (AI).

## Source & license

Source code is included in this repo. Licensed under the GNU General Public License v3.0 (see `LICENSE`).
