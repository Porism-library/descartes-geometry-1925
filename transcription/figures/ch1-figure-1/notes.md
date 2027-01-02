# ch1-figure-1 (multiplication / division by lines)

- The crop's paper is mid-grey (about 150 of 255), darker than the ink threshold (210), so
  `./fig sample` reports every column as one long run and the build overlay is solid red
  (scan-ink coverage 7%). Neither could be used. The figure should be set up again with
  `--ink` around 100 (I can't write `.fig.json`). I took all the measurements from `./fig zoom`
  (8 px per unit) and checked the fit by laying `redraw.png` beside `grid.png`.
- Measured (units, y up): the horizontal line runs from (22.3, 46) to B (637.5, 55.6) and
  rises slightly to the right, as printed; it is about 3.5 units thick. The slanting line runs from (142, 396.3)
  to B and is straight: its measured crossings at E and C lie within 1 unit of the chord.
  DE runs from (212, 54.5) to E (246.3, 324.4) on the slanting line. AC runs from A (363.6, 53),
  which is on the horizontal line, to (387.8, 222.5).
- As drawn, DE stops about 3 units above the horizontal line, and AC stops about 3–4 units
  below the slanting line. I kept both gaps. The text requires DE ∥ CA; the measured
  directions are 7.2° and 8.1° from vertical. I kept them as engraved, not made parallel.
- Labels: upright capitals D, A, B, E, C, confirmed by zoom, set as `\mathrm{}` and
  centred on the printed letters. The printed letters are larger and bolder than the redraw's type.
- I left out a small speck at (401, 19), to the right of the A label. It looks like a stray
  mark or a printer's full stop, not part of the figure.
