# Miscellaneous

This page contains some things that don't really fit on any other page.

---

## Sideflipping

Sideflipping is performed by inputting a horizontal direction, inputting the other direction, then jumping. The jump input must be performed after the direction switch.

Sideflipping gives a vertical boost of at least 160 px/sec after switching directions and jumping, and mutliplies horizontal speed by 0.6x in the new direction.

The vertical boost increases depending on your horizontal speed, with the formula `90 + 130 * max(0, (|speed.X| - 90) / 130)` determining your new Y speed.

Sideflipping has 6 frames of leniency between switching directions, and 6 frames of leniency between when you switch and when you jump.

To enable sideflipping in your map, set the `ScugHelper.AllowSideflipping` session flag.