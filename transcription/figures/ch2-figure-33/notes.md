# ch2-figure-33: notes

- **Overlay was no use for checking.** The scan's paper is mid-grey (darker than the default ink threshold of 210), so `./fig sample` reports one run filling every column and the overlay in compare.png is solid red. The "12% / 99%" match figures mean nothing for this figure. I couldn't change `scan_ink` (`.fig.json` is outside the files I may write), so every position came from `./fig zoom` views read by eye, at 4–8 pixels per unit. Expect errors of 1–3 units. To check with the overlay, run init again with `--ink 100` or so.
- **Base line F A M P G:** almost level from F (11,71) to P (395,71), then slopes down to G (802,58). It's drawn as a spline through F, A, M, P and G.
- **Line F C:** straight from F to C (325,194). Past C it runs a little flatter, to its end at (630,306.5). It's drawn as a polygon with a slight bend at C and at (420,230.6), as measured.
- **Curve C E:** leaves A almost vertically and bends over. From about x=272 to C it runs merged with line F C. It crosses to just above F C at C, with a gap of about 8 units near x=420. It meets F C again at about x=470–515 and ends below it, nearly level, at (639,270).
- **Breaks left out:** the engraving has a short break in the curve at x≈585 and one in line F C at x≈453. I took both for printing faults and didn't draw them.
- **Which stroke is which past C:** I settled this from the two ends. The straight upper end lies on F C extended; the flattening lower end is the curve.
- **Lines C G and C P:** straight, from C to G and from C to P.
- **Dotted lines:** C M is large dots. It is not quite vertical (x 322 at the top, 317 at M) and stops short of C. From P there are two more. One is finely dotted and rises toward C, stopping at (353.5,171). It doesn't point exactly at C, and I drew it as printed. The other has medium dots and runs to line C G under the label N, at (427,163).
- **Dots:** all drawn as dashes. PreFigure has no round dots, so short dashes of the measured size and spacing stand in for them.
- **Labels:** all upright capitals: F, A, M, P, G, E, C, Q, N. Q clearly has a tail. The nearby text doesn't mention Q or N, so their roles aren't fixed. Q sits above the curve just past C.
