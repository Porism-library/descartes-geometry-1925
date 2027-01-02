# ch2-figure-8 (Pappus in four lines, 1637 p. 325)

- The scan's paper is mid-grey, darker than the ink threshold, so `./fig sample` read every
  column as one solid run, and the overlay in `compare.png` is red all over. I could not
  change the threshold: no re-init is possible in this sandbox. So every coordinate came from
  `./fig zoom` crops (F, D, E, T/S, G/H, C, M, N, the centre, the top and right of the oval),
  read off by pixel scale, and the redraw was checked against the scan side by side, not by
  overlay. If the worker can re-init with a lower `--ink` (about 100), the overlay will be usable.
- Solid lines: AB from (165,506) to (1129,494.5), tilted slightly down to the right as printed;
  AD from the bottom edge to R; EF from (16,301) to S; GH from T to (1188.5,372). E, A, G, and
  D, F, H are set on these lines. Stroke about 3 units.
- Dotted lines: CB is drawn from the top of the figure (497,877) through T, S, B to C. T and S
  sit on it within about 2 units, and it bends very slightly at B, so it is a two-segment
  polygon. CD, CF, CH, the short line through I and K, the line N to M, and I to B are also
  dotted. The dots are about 3 to 4 units across, about 10 apart (`dash="3 7"`).
- The transcription calls the curve a circle through C, G and S. As printed, it is close to a
  circle (x 625 to 1008, y 330 to 712) but not exact, and it misses G (about 14 units right of
  G) and S (about 35 units right of S). I traced it as printed: a closed spline through C and I, crossing AB
  next to A. The heavy dot at (855,435), about 18 units across, is not at the oval's centre
  as drawn (the oval's centre is nearer (815,520)). I drew it where it is.
- The line N–M passes about 2 to 3 units from I. I drew it straight between its measured
  ends instead of forcing it through I.
- Not settled: L's label sits between the crossing of N–M with CB and K, so which point it
  names is unclear. I annotated it as "near where N–M crosses CB, as drawn". The specks right
  of B, right of H, and at the top right of the crop, and the page text cut off at the top
  edge, are left out.
- Labels are upright capitals (`\mathrm{}`), centred where the printed letters are.
