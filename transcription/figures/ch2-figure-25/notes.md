# ch2-figure-25: the third oval (A 3 Y)

**Measuring tool problem.** The scan's paper is mid-grey, darker than the ink threshold (grey 210). So
`./fig sample` counts the whole crop as ink, and the overlay in `compare.png` is solid red. It cannot
show misplacement, and the 11% / 96% figures mean nothing. So I measured everything from `./fig zoom`
images by reading pixel positions, and checked the fit by comparing the scan and redraw panels by eye.
If the setup is run again with a lower `--ink` (about 120–160), a reviewer will get a real overlay.

**Measured** (units, y up):
- The axis runs from (19.5, 463.8) to (1206, 461.4), so it drops about 2 units from left to right.
- The slanting line runs from (174, 9) through A (790.5, 461.7) to (1209.4, 766.9). It bends very
  slightly at A: slope 0.739 below A and 0.720 above. I drew it as a broken line through A.
- The angle points are 6 = (855, 506) and 8 = (913.5, 546.5). The line from 6 stops at (913, 468.7),
  a little short of 5 = (926.7, 461.6), as printed. The line from 8 reaches 7 = (1051.5, 461.6).
- I fitted the circles from three or more points each:
  - about F (698.3, 462): r 228.4, which passes through 5;
  - about F: r 351, the heavier one, which passes through 7;
  - about H (638, 463): r 232.5, which matches S6 = AS + A6 ≈ 155 + 78;
  - centre (645, 461): r 294, taken as the circle of radius S8. Its fitted centre is about 8 units
    right of H, and its radius is about 10 short of S8 measured on the drawing.
- All four circles are arcs open to the left, with their ends measured.
- The S6 arc fits its circle to within about 10 units at its two left ends, where the print runs a
  little inside the circle.
- The dotted oval is a spline through about 70 dot positions, drawn as a dash pattern, thickness 5.

**What the text fixed.** F and the circles through 5 and 7; H and the radii S6 and S8; AS = AH. S has no
dot, so I put it on the line at distance AH from A, and the label S sits beside it where printed.

**Not settled.**
- Near 5 there is a small mark above the "5", like a second, reversed 5 or an ink blot. I left it out.
- The "8" looks like a large loop over a smaller one that is broken, near (917, 582). I read it as a
  single 8.
- The upper-left "3" is worn, but it reads as 3.
- The S8 circle's ends stop on the oval at (447, 682) and (455, 235). That is about 70 units from the
  left points 3, where the circle through 7 ends. So the drawing does not show the S8 circle meeting
  the circle through 7 at a 3, although the text says that is where it cuts. I kept the drawing as
  printed and said so in the annotation.
- Two specks in the lower right, at about (998, 165) and (1045, 135), are left out as dirt.
