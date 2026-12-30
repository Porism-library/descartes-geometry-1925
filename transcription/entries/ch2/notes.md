# Notes: ch2, Book II (printed pages 39-149, PDF 61-171)

## What was done

- Read job.yml, the skill (SKILL.md, scans.md, pitfalls.md, figures.md, identifiers.md),
  survey.yml, conventions.md, and the finished Book I (ch1.ptx, its notes and review) to follow
  its structure.
- Read every page of PDF 61-171; prose from `./scan pagetext` checked against zooms (200-300 dpi,
  600 dpi for single marks); every formula and every facsimile page from zooms.
- Wrote `source/entries/ch2.ptx`: English (`ch2-translation`, footnotes [59]-[178]) and the
  1637 facsimile (`ch2-facsimile`, `xml:lang="fr"`, 18 marginal-note divisions), page comments
  for all printed pages from 40 to 149 (with 1637 page numbers on facsimile pages).
- Cropped 33 figures (`assets/ch2-figure-1` ... `-33`; 33 is the figure of 1637 p. 344, PDF
  120, missing from the survey's list); spot-checked crops 1-4, 13, 15, 16, 19, 22, 30, 33
  (1, 4 and 19 re-cropped). The others were cropped from page-image measurements and not
  each opened: a reviewer should look at the contact of 5-12, 14, 17-18, 20-21, 23-29, 31-32. No macros added.
- `./scan validate`: clean; every reference has its target.

## Structure: judgments for the reviewer

1. **Two sections**, English then facsimile, as conventions.md fixes; section titles
   "Geometry. Book II" (PDF 62) and "La Geometrie. Livre second. De la nature des lignes
   courbes" (PDF 63). "BOOK SECOND" (PDF 61) is in a comment only.
2. **Chapter title** in title case, "On the Nature of Curved Lines" (small capitals on PDF 62),
   following ch1.
3. **Footnotes with several paragraphs** joined with a comment at each join: [61], [86],
   [89], [111], [160], [168]. **Displays in footnotes** set inline with a comment: [75] (four
   displays, PDF 69), [101] (PDF 86), [111] (two, PDF 90), [158] (PDF 133),
   [160] (three, PDF 134), [168] (PDF 146), [173] (three, PDF 157).
4. **Figures in footnotes** [86] (PDF 77) and [160] (PDF 134): placed after the paragraph
   holding the footnote, each pair a `sidebyside`; comment at their printed place.
5. **Facsimile figures** placed after the paragraph they interrupt (or before, when at a
   page head before a new paragraph). Figures referred to by the English ("page 46", "page
   114", "page 121" ...) link to the facsimile figure on that page.
6. **Marginal-note divisions**: a division begins at the paragraph the note stands beside.
   Two notes stand mid-paragraph: "Quelles sont les lignes courbes qu'on descrit en trouuant
   plusieurs de leurs poins..." (PDF 112) stands beside the first line of 1637 p. 340, in the
   middle of a sentence begun on p. 339; the paragraph is split there. "Suite de l'explication..."
   (PDF 79) and others begin at a new paragraph.
7. **English paragraph breaks**: the numbered conditions (1)-(3) on PDF 105 are separate
   paragraphs as printed. Sideways OCR of PDF 66, 67, 71, 78, 94, 98, 110, 114, 115, 134,
   141, 154 was only a reading aid; text was taken from the images.
8. **Page references** (all `xref` with `text="custom"`): "page 46" → `ch2-figure-instrument`;
   "notes 59 and 70" → fns; "note 108", "note 113" → fns; "page 97" (fn [142]) →
   `ch2-figure-normal-ellipse`; "page 96" (fn [152]) → `ch2-p-ellipse-equation`; "page 99"
   (fn [155]) → `ch2-p-parabola-equation`; "page 113" → `ch2-figure-conchoid`; "p. 114",
   "page 114" → `ch2-figure-first-oval`; "page 118" (×2) → `ch2-figure-second-oval`;
   "page 121" → `ch2-figure-ovals-third`, "the second figure on page 121" →
   `ch2-figure-ovals-fourth`; "page 98" (fn [168]) → `ch2-figure-curve-fga` (the figure of the curve related to F, G, A
   on p. 98 = 1637 p. 344, PDF 120); "page 115"
   (fn [171]) → `ch2-p-conchoid-normal`; "pages 137 and 138" → the two lens figures; fn [166]
   "pages 10, 55, 112" → `ch1-fn-18`, `ch2-fn-86`, `ch2-fn-160`. **Not linked**: "see pages
   47, et seq." (PDF 118): p. 47 is the instrument of rulers, while the curve described by a
   moving parabola is on p. 84 (PDF 106); target not evident. Reviewer: please check fn [171]
   (p. 115 holds the conchoid normal, not the method for the ovals, which is on pp. 99-100).
9. **Terms**: English: plane, solid, linear (problems; also in fn [59]), mechanical,
   transcendental (fn [61]), geometric (p. 48), order, degree, class (fn [79]), plane locus,
   solid locus, supersolid locus (p. 80), principal parameter (p. 84), burning points (p.
   128), ellipsis (Latin, fn [144]). Facsimile: lieu plan, lieu solide, lieu sursolide (p. 335),
   poins bruslans (p. 359).

## What looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 82: "dckz²" in the big equation (dekz² meant; PDF 85 has dekz²). Checked at 600 dpi.
- PDF 89, fn [105]: Rabuel's French quoted with "and" for "et".
- PDF 90, fn [111]: "IK² = LK² + IC²" (IL meant); the equation of the curve printed
  "y = m − n/z + x√(m² + oz − p/m x²)" (vs. −(n/z)x + √(m² + ox + ...) on PDF 85).
- PDF 94, fn [118]: "+nx" and "n²" where the text uses o (an italic n, clearly).
- PDF 97: first term of the square of NL has denominator "2²" (z² meant), at 600 dpi.
- PDF 98: "quanties" (quan-/ties across the line).
- PDF 101, fn [124]: last term under the radical "p/m x" (x² meant by the cases that follow).
- PDF 126: "y² − 2cy + e²" (2ey meant).
- PDF 129: "+c²" in the coefficient of y⁴ of the product (e² meant). **Reviewer**: the letter
  may be a worn e; I read c at 600 dpi.
- PDF 138: "as little nearer" for "a little".
- PDF 146: "Athough".
- Facsimile: PDF 67 "monuemens" (mouuemens); PDF 84 denominator "e ³ − cgzz" with the z
  missing; PDF 99 "vent" (veut); PDF 107 "y − 2ayy − aay + 2a" with exponents missing (the same
  expression a few lines above has y³ and 2a³); PDF 108 "endroir"; PDF 119 "d'on" (d'où);
  PDF 120 "y − byy ..." with the exponent of y missing, and "remetrant"; PDF 132 "d'où ou
  connoist" (on); PDF 140 "eeluy" (celuy); PDF 147 "retouruent" (retournent); PDF 160
  "troune" (trouue); PDF 164 "preuant" (prenant); PDF 171 "taut" (faut).

## Faint or broken marks kept at their sensible reading (commented in the source)

- PDF 66 fn [68]: broken p in "p. 263". PDF 85: last z of "bcgz" flattened. PDF 86: "to"
  broken like "tu". PDF 101: c of "circle" broken. PDF 106: speck after "ED,". PDF 153: speck
  after PQ. PDF 64, 71: dots before commas. PDF 75: accent-like mark over "cete". PDF 79:
  faint stop after "simple". PDF 80: faint apostrophe "n'y". PDF 96: broken t in "est". PDF
  99: numerator of 3/2 CR cut short by the bar (read 3, as the English). PDF 111: accent-like
  mark over C. PDF 112: "quelque" with the l raised. PDF 119: letter before + in "v + √(ss−xx)"
  damaged (read v). PDF 123: tilde-like mark over zz. PDF 131: exponent of 2y³ printed low.
  PDF 148: tilde over the i of "miroir". PDF 155: "bdezz", "cdezz" damaged. PDF 159: "celuycy"
  with a broken l. PDF 171: raised point after "droits".
- Catchwords at the foot of 1637 pp. 332 and 367 that repeat the formula at the head of the
  next page are left out.

## Look-alike letters

- c / e in the English italic (Book II formulas are full of both): read on 600-dpi zooms at
  PDF 82, 85, 126, 129, 161, 162. PDF 162: the three "2ce + eh" read with e (bar visible).
- No Greek except φ in fn [112] (PDF 90), read as \phi.

## Not transcribed

Running heads, folios, 1637 page numbers (in page comments), signatures (Rr 2, Rr 3, Ss, Vv,
Vv 2, Vv 3, Xx, Xx 2, Xx 3, Yy, Yy 2, Yy 3, Zz, Zz 2, Zz 3), catchwords, "BOOK SECOND".
No left-out text on the entry's pages (no left-out.yml needed).

## Renumbered divisions

None.

## Conventions to add

- Facsimile coefficient columns joined by a brace: `\left.\begin{matrix}a\\b\end{matrix}\right\}`
  before the power they multiply (PDF 83, 120, 128).
- A facsimile fraction whose numerator begins with a sign after a term ("yy +qry.../q−r")
  is written as the term followed by a thin space and the fraction with its sign inside the
  numerator, as printed.
- "facon" without cedilla in marginal notes kept as printed.
