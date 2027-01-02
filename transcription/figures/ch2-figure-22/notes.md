# ch2-figure-22: the first conchoid and its normal

- The scan's paper is mid-grey (darker than the ink threshold of 210), so `./fig sample` reports
  the whole page as one run and the overlay in `compare.png` is solid red. Its percentages mean
  nothing. I could not re-init with a lower `--ink` (only `./fig` is allowed, and `init` goes
  through `python3`). Everything was measured from `./fig zoom` images at 4 to 8 pixels per unit,
  and checked by setting the scan and redraw panels side by side. A reviewer would get more from
  re-initialising with something like `--ink 100` and reading a real overlay.
- Measured: C (136,446), D (368,476), B (369.4,292.9), A (371,73), H (138.5,288.8),
  E (233.6,290.6). The ruler runs from (17,287.3) to (676,296.1), rising slightly to the right.
  The line through C runs from (111,566) to G (222,63). The dotted F G runs along x ≈ 222–223,
  from F down to y = 81, so it stops about 18 units above the end of C G, as printed.
- From the text: D B and C E both head towards A. So D–B–A is one straight line, and C–F–E–A is
  another. A is the common lower end of both, and F is where C A meets the dotted vertical
  (223,307). C F (about 164) and C H (about 157) are not quite equal as engraved; I kept the
  measured positions. F G is drawn parallel to D A, as the text says.
- Line styles as printed: C to E is solid, and E to A is dotted. This differs from the
  transcription's description, which calls all of C A dotted. C H and F G are dotted. The
  conchoid and the ruler are the heaviest strokes (about 3.5 units), and the other lines are
  about 2 to 3 units.
- Left out as specks: an isolated dot at about (333,552) above D, and a tiny mark just above
  the conchoid near (624,450).
- Labels are upright capitals in the scan (C, D, B, H, F, E, G, A). They are set upright with
  `\mathrm`, and all eight letters are clear.
