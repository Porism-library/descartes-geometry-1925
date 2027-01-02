# ch2-figure-1: notes

- The scan's paper is mid-grey, darker than the ink threshold (210), so `./fig sample` read every
  column as one long run and the overlay in `compare.png` is red all over. It could not be set up
  again with a lower `--ink` from here. So I measured everything from `./fig zoom` images at
  8 px per unit, and checked the redraw by eye against the scan side by side. It was **not**
  checked by the overlay, and the 19% / 99% figures from `build` mean nothing for this figure.
  If the reviewer can, redo `init` with `--ink 160` and check the overlay.
- Measured: D (60.5,33), G (93,33.5), A (302.5,34), F apex (225,313.8), H (38.5,111.5), the
  horizontal H–B at y ≈ 111.5, K (262.9,176.2), N–L at y ≈ 136.9, C (230.5,111.5).
  The base line rises about 1 unit from left to right.
- Fixed by construction, as the text and the drawing agree: K, L and B are put on F A.
  N is on C K. C is on H B, on G L and on the curve. I is where D F meets H B. D H is
  parallel to A F to within half a degree as measured, so I used the measured points.
  As drawn, D F is not exactly parallel to C K, and I left it as measured.
- The base line is broken in the print: solid from D to x ≈ 78, a short fragment at x ≈ 100–106,
  and solid again from x ≈ 117 to A. I redrew these gaps as printed. They are probably wear.
- The curve is a spline through G, (128,78), (165,118), the top near (196,134.4), C, (250,78.8)
  and E. I traced it from zooms only.
- The top of the F label is cut off by the crop. The labels are bold, worn capitals. D, G, E, A,
  F, H, I, B, C, K, N and L are all legible.
