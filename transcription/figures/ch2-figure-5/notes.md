# ch2-figure-5: Descartes's instrument of hinged rulers

**The overlay cannot be used.** The scan's grey paper is darker than the ink threshold of 210, so `./fig sample` reports the whole page as one dark run, and the overlay in `compare.png` is solid red. Setting up again with a lower `--ink` (about 160) would fix this, but the job did not allow that. So every measurement was read by eye from `./fig zoom` images at 2 to 8 px per unit. The only fit checks were side-by-side looks at the scan and `redraw.png`. Expect errors of about 2 to 4 units. The reviewer should compare the scan and the redraw directly, not through the overlay.

## Measured
- **YZ**: a double line. The top line runs from y≈62 at the left to ≈58.5 at the right, and the bottom line from ≈51 to ≈47.5, so the scan is slightly skewed. The left end is rounded, and a small pivot circle sits at (62,71).
- **YX**: two parallel lines, slope ≈0.592, from Y to X (ends ≈ x 975–982).
- **Vertical rulers CD, EF, GH**: each leans a few units to the left going down, as printed. Each right line turns into a foot along YZ at y≈70, with a small hook down at its end.
- **Slanted rulers BC, DE, FG**: slope about −1.69 to −1.73, roughly perpendicular to YX, running off the bottom edge. DE and FG each have a foot along the lower line of YX, with a hook.
- **Points**: D, F and H sit where a curve meets the upper line of YX at the left line of a vertical ruler. B is at the lower line, where BC starts.
- **Curve AB** is drawn as an arc centred at the hinge, radius 365. The text says it is a circle, and the measured points lie within about 1 unit of that arc.
- **Curves AD, AF, AH**: all three rise from Y, not from A as the text's names suggest, and come down again on the right. AD comes down to EF's left line, AF to GH's left line, and AH to YZ at N. All three are traced with splines through points read off the zooms.
- **Dotted lines**: there are three. They leave from just above A, almost vertical, then fan out to the upper right. The printed dots are hidden between the two lines of each ruler they cross, but they are drawn here as continuous dotted curves.

## Corrections after the first review
- The root annotation now says "Four parts", which matches its four groups.
- dots-2 now says what the scan shows: it passes just above and left of F and crosses EF just above F. The line itself was not moved.
- Points have no dots, so each point annotation is a group ref (`pt-B` and so on) holding its label, and each is used only once. The checker will not accept labels that carry text. The repeated leaves under the curves were dropped, and the point and curve texts now say which curve passes through B, D, F, H.
- Curves AD, AF, AH were re-measured at 8 px/unit where they leave Y. All three start together at (58.7, 82.5). At y = 190 they are at x ≈ 87 (AD), 80.6 (AF), 72 (AH). At y = 240 they are at 116, 100, 85, and at y = 300 at 175, 135, 108.7. AH is the steepest and leftmost.
- AH from H to N was re-measured and re-knotted through (1061,443), (1137,342.5), (1172.6,260), (1198,180), (1206.8,110), down to N = (1208.3, 59.5). The bend near (1196,190) is gone.

## Corrections after the second review
- dots-3: the zoom around H (820–960 × 500–620) shows the lowest dotted line running up along the lower edge of YX and crossing the rulers at H. The annotation now says so. The line was not moved.
- curve-AD: the annotation now says it peaks above and to the left of B. The zoom puts the peak near (345, 363.5), while B is at x ≈ 382.
- curve-AD: re-measured at 8 px/unit between x = 100 and 260, and at 6.4 px/unit up to x = 400. It is re-knotted through (160,287.5), (187.5,310), (220,329), (258.7,347.5), (300,358.5), (345,363.5), (400,359.5). The old (243.8,336.9) was about 5 units low. The reviewer read (300,357); I read about 360 there and used 358.5.
- curve-AF right of F: re-measured at 7.3 px/unit. It is re-knotted through (726,386.7), (762.5,356.5), (790,326), (817.5,292), and then the existing (843.8,247). The slope steepens evenly, with no straight run. The old knot (765.6,350) was about 3 units low.
- The overlay still shows solid red (grey paper), so I could only check these changes by eye against `redraw.png` at full-figure scale.

## Not settled
- Two specks just left of C and E (". C", ":E") look like scan dirt and are left out.
- The labels are set much smaller than the heavy capitals in the original.
- Near the bottom, where BC's left line crosses, it has a small break and tick. This is not reproduced.
- Close to the YZ line it is hard to see where the left lines of the vertical rulers stop, so they are ended at YZ's top line.
