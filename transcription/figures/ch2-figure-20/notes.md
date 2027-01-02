# ch2-figure-20 (the figure of page 343, printed again on page 349)

- The scan's paper is mid grey, darker than the ink threshold, so `./fig sample` reports one
  run over the whole crop and the overlay in compare.png is solid red: the match figures
  (10% / 99%) mean nothing here. I took every position from `./fig zoom` views
  (C, G, PG, MA, KL, lower, upper, B) and checked the redraw against the scan side by side.
- I measured: base line A P at y ≈ 61.5, from P (22.5) to A (581.5); the vertical at x ≈ 581.5
  up to K (604); C ≈ (416, 307); L ≈ (577, 491.5); the foot of the curve at (476.8, 65); the
  dotted C B at y = 309.5 (dots about 9 units apart) and the dotted C M at x = 419.
- The text only lists the parts, in the transcription's description. So G, C and L sit on
  one line as measured (the line G–L passes within about 1.5 units of the measured C). The
  line from P stops at C.
- Crossing at C (fixed after review): the zoom at C shows two smooth strokes crossing in an
  X. One curve runs from A P near E up through C and on to the upper left, ending at about
  (374, 361). The other comes down from K through C and ends just below it, at about
  (409, 283). Each is now a single spline through C (`curve-EC`, `curve-KC`), and the
  annotations follow that. The transcription's "the curve through E and C to K" reads the
  other way, but the ink does not.
- Stroke of the curve E C (second review): a zoom from y 80 to 270 shows the stroke thickening
  gradually toward A P, from about 4 units near y 250 to about 5 to 6 near the foot.
  `curve-EC` is now a group of three splines on the same knots: 5 units from the foot to
  y ≈ 241, 4 units to y ≈ 261, 3 units from there through C to the end. The steps imitate
  the taper and are not exact. The root annotation now says "Five parts", to match its five
  children.
- Things I could not settle: a blob just right of C at (435, 311), larger than the dots of
  C B. I drew it as a small dot. It could instead be the first dot of C B printed heavier.
  A small dot is printed after "G" at about (220, 37), off every line. It is probably a
  period or a stray mark. After review I drew it as a small dot, with no meaning given to it.
  I left out a speck after "K", which looks like dirt. The scan's labels are upright
  capitals, so I set them in \mathrm.
