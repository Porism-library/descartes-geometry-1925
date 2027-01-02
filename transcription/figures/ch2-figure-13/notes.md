# ch2-figure-13 (problem of five lines) — notes

**The automatic comparison did not work for this figure.** The scan's paper is mid-grey,
darker than the ink threshold (grey 210), so `./fig sample` reads every column as one
long run of ink. The overlay in `compare.png` is red all over, and the "14% / 99%" figures
mean nothing. The figure would need to be set up again with `--ink` of about 140–160, but
I was not allowed to run setup, so I could not. Everything below was measured from
`./fig zoom` crops, and checked by comparing `redraw.png` with the scan by eye. A new
setup with a lower `--ink` would make the overlay useful for the review.

What I measured (in figure units, y upward):
- The four parallels lean slightly, as engraved: GF (196,19)–(205,1170), ED
  (340.5,26)–(349,1172), AB (481.5,25)–(488,1172). IH is slightly bent: at y=480–600 it
  sits at x≈620 and passes through the crossing of the slanting lines on GA. I drew it as
  two pieces, (621.8,24.5)–I–(631,1176), so all four lines meet at I. GA runs
  from (67.5,548) to (764,537), falling slightly to the right.
- G, where the curve branches, the ruler and GA cross, is at (193.8,546.3). That is about
  6 units left of the line GF as engraved. I kept both where they are printed and did not
  move G onto GF; the annotation says so.
- C = (385.6,689), on the ruler and the parabola. The dotted line through C runs from
  x=69 to the slanting line near H. It sits about 1 unit higher on the left than on the
  right.
- The two slanting lines meet at I (619.3,538.3). The line from the upper left has
  different slopes above and below I (−7.8 and −5.3), so I drew each line as two straight
  pieces meeting at I. The line from the upper right passes through N.
- The upper arch of the loop G–E leaves G along the ruler and separates from it at about
  x=255. Its first part is drawn by the ruler itself.
- The branch from E up to C is almost straight. I measured it at (345.5,555), (357.5,590),
  (369.5,625), (378.7,655) and ran the spline through those points.
- Below G the ruler is full thickness down to a small blob at about (144.5,507.5). The zoom
  shows a thin, faint solid stroke carrying on from the blob to about (112.5,486), and the
  dots start just beyond that, at (108,484). A reviewer read this part as a gap. I drew the
  thin stroke thinner (1.8) and did not leave it out. It should be checked.

What I could not settle:
- The top-right letter beside IH looks like an italic "b" with an open bowl. The
  transcription reads "b", but I set it as *h*, since F, D, B, H are paired with f, d, b, h.
  It should be checked.
- The top letter over ED is the old italic d (∂-shaped); I set it as *d*.
- There is a small character like "ʒ" between K and I. I could not read it, so I set it as
  *z* and the annotation says the reading is uncertain.
- The lettering of the lines through I (o above left, o below left, n below right) is as
  printed. Which line each letter belongs to is my reading.
- I left out three very small marks: a small thin loop and tick beside E on the lower arch,
  a tick just left of A on GA, and a speck below the branch going down from E.
