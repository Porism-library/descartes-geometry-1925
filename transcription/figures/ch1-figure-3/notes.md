# ch1-figure-3 (triangle NLM with a dotted circle about N)

**The measuring tools did not work on this scan.** The scan's paper is mid-grey (about
150/255), darker than the ink threshold of 210, so `./fig sample` reads every column as
one solid run. The overlay in `compare.png` is red all over, and the "11% / 100%" ink
figures mean nothing. I could not re-run `init` with a lower `--ink` from this sandbox.
Everything was measured from `./fig zoom` crops and `grid.png`, and the redraw was
checked against the scan by eye. A setup with `--ink 110` or so would give a usable
overlay.

Measured (units, y up):
- N = (221.5, 242): the top of the vertical LN, on the hypotenuse.
- L = (221.5, 57): the right-angle corner.
- M = (651, 58): the acute corner, where the hypotenuse meets LM.
- LM has a small break in the engraving at x ≈ 600.5–604.5. I kept it, as two segments
  grouped as `LM`.
- Line widths: about 3 to 4.
- Circle dots: pitch about 10.5, dots 5–8 across.
- Points on the engraved circle: left (45.5, 240), right (408, 242), top (237.5, 417.5),
  lower left (113.75, 98), foot about (215, 60). It crosses MN at about (394, 167).

What the text fixed: the circle has centre N, and O and P are where line MN meets it
(NO = NP = NL).

What I could not settle:
- **The engraved circle is not centred on N.** Its best-fit centre is about (226.5, 239),
  with radius about 181, so about 5 units right of N. Its distance from N ranges from
  176 to 188.
  - I followed the text: the circle is centred on N with radius 181, which fits the
    dots at the foot near L. NL itself measures 185, so the circle passes about 4 units
    above L, which is where the engraved dots end.
  - As a result, the redrawn circle sits about 5 units left of the engraved one at the
    left, top and right. O, computed on the circle, is about 8 units left of and 4 units
    above where the printed hypotenuse stops (about (60, 308)).
- The labels are bold roman capitals in the scan. They are set as `\mathrm{}`, which is
  smaller and lighter.
