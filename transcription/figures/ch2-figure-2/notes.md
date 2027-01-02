# ch2-figure-2 (Van Schooten's second instrument), notes

- The crop's paper is mid-grey, darker than the ink threshold of 210. So `./fig sample` reads every
  column as one dark run, and the overlay in `compare.png` is red all over. The setup could not be
  redone with a lower `--ink`, because only diagram.xml and notes.md are writable here. All
  positions were therefore read by eye from `./fig zoom` views (zoom/all, zoom/top, zoom/curve,
  zoom/bottom, at 6 to 8 pixels per unit), so they may be off by about 1 unit. The overlay's
  percentages mean nothing for this figure.
- Measured: the baseline runs from x 19.5 to 219.4, falling slightly from y 47.2 to y 45.6.
  A = (71.3, 47.1), apex B = (124.4, 143.6), D = (178.3, 46.5). E = (141.6, 113.8), where the arc
  crosses BD. The arc meets the baseline at K = (208.3, 46.1). Strokes are about 2.2 units wide.
- BD seems to bow slightly outward: at y = 80 it passes about 1.5 units right of the chord BD. So it
  is drawn as a spline through B, E, (161.2, 80) and D, not as a straight segment. This is within
  what I could measure by eye, and the printed ruler may really be straight.
- The arc starts at about (87, 124), left of AB, with a small downward hook at its left end. It is
  fairly flat as far as E, then bends down steeply to K. I traced it as printed, not from an ellipse
  formula.
- Labels A, B, D, E and K are bold sans capitals in the scan. They are set as upright roman
  (`\mathrm`), to match the text. The text says D moves "along LK", but no L is printed; only K
  appears, at the right end of the line.
