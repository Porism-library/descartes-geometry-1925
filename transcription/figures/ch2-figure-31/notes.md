# ch2-figure-31: notes

- **The overlay check does not work for this figure.** The scan's paper is a mid grey,
  darker than the ink threshold (210), so `./fig sample` reports every column as one
  286-unit run, and the overlay in `compare.png` is red everywhere. Its "100% of the
  redraw within 3 units of scan ink" figure means nothing. The crop needs setting up
  again with a lower `--ink` (about 120–150) before the overlay can be trusted. I
  could not do that, since I may write only diagram.xml and notes.md. So I measured
  every position by reading coordinates off `./fig zoom` images (left, lens, mid, right)
  and compared redraw.png with the scan by eye.
- Measured points: G (24,147), F (1086,113), H (869,121) on the axis G–F; upper C
  (477,251) and lower C (470,31). A, Y and M are where CAC, CYC and the chord CMC cross
  the axis. The ray from G meets CAC at about (418,199), and from there it runs to F
  through about (840,148). In the scan, that second part has a slight bend or break
  just inside the arc, drawn here as one slightly kinked line (a polygon).
- In the scan, CH and the chord CMC leave from a point a few units below and to the
  right of the apex where GC and CF meet (about (479,245)). The text names them all
  from C, so all of them start at C here. Near the apex, CH may be about 3–4 units off
  the engraving.
- The dotted line runs from the chord at about (481.5,188) to about (822,125.5). It
  stops short of H and does not point exactly at H. It is drawn as measured, with dots
  about 9.4 units apart.
- Labels are all upright capitals: C (twice), G, A, Y, M, H, F. The printed letters
  are about twice the size of the redraw's type.
