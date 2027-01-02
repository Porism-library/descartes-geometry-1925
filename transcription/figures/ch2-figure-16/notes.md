# ch2-figure-16: the normal to an ellipse

- **The scan's paper is mid-grey, darker than the ink threshold.** So `./fig sample` reports
  every column as one solid run, and the overlay in `compare.png` is red all over. Its
  match figures (15% / 100%) mean nothing. I could not set the figure up again with a
  lower `--ink`, because only `diagram.xml` and `notes.md` may be written. The reviewer
  should compare `redraw.png` with the scan side by side, or the worker should
  set the figure up again with `--ink 100` or so and rebuild.
- All positions were read from `./fig zoom` images at 5 to 8 pixels per unit, not from
  `sample`. Expect errors of about 1 unit.
- GA is the baseline, y about 45 to 46, from x 17.5 to 575 (it rises slightly to the
  right). C is at (458, 187). CM is vertical to M (458.5). CP's lower end stops at about
  (395.6, 50), just above GA, as printed. P is labelled at about x 390.
- The curve was traced at about 15 points, from the zooms `left`, `leftarc`, `top` and
  `right`. It peaks at about (280 to 297, 220). PreFigure's spline wobbled when the knots
  were closely and unevenly spaced, so the final spline uses knots about 45 to 60 units
  apart.
- The dotted lines (C to B level at y 188, B down to A at x 570 to 571.5) are drawn as
  dashed lines of thick short dashes, period about 8.5 units. The scan's dots are round
  and blotchy.
- Labels G, P, M, A, C, B, E are all upright capitals. E is a region label inside the arc,
  not a point on it. The scan prints no dots at any point.
- The text (PA = v, PM = v − y, right triangle PMC with base s, MA the segment of the
  diameter with CM its ordinate) is used in the annotations only. It fixes no positions
  beyond those measured.
