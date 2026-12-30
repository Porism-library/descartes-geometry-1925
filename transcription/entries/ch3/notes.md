# Notes: ch3, Book III (printed pages 151-241, PDF 173-263)

## What was done

- Read job.yml, the skill (SKILL.md, scans.md, pitfalls.md), survey.yml, conventions.md, and the
  finished ch1/ch2 (structure, footnote style, facsimile divisions) and the ch2 review file.
- Read every page of PDF 173-263 as a page image, then in zooms (250-300 dpi for prose, 400-900
  dpi for dense formulas and single marks). The OCR (`./scan pagetext`) was used as a guide only;
  many English pages came out of the OCR partly "sideways" and every facsimile page is poor.
- Wrote `source/entries/ch3.ptx`: English section (`ch3-translation`, footnotes [179]-[251]) and
  the 1637 facsimile (`ch3-facsimile`, `xml:lang="fr"`, 31 marginal-note divisions), with a page
  comment at every printed page 152-241 (1637 page numbers on the facsimile ones).
- Cropped 16 figures (`assets/ch3-figure-1` ... `-16`), each crop opened and checked; 1, 3, 4, 5,
  6, 8, 9, 11, 12, 13, 15 re-cropped after the first look.
- `./scan validate`: clean; every reference has its target. No macros added; no left-out text
  (PDF 173 "BOOK THIRD" belongs to the entry and is kept in a comment), so no left-out.yml.

## Structure: judgments for the reviewer

1. Two sections, English then facsimile, as conventions.md fixes and as ch1/ch2 do. Section titles
   "Geometry. Book II" style: "Geometry. Book III" (PDF 174) and the facsimile heading (PDF 175).
   Chapter title in title case, following ch1/ch2 (small capitals on PDF 174).
2. Facsimile divisions begin at the paragraph the marginal note stands beside. Special cases:
   "Cõment on peut examiner si quelque quantité..." (PDF 183) stands beside the continuation of a
   paragraph that begins on the last line of PDF 180; the division starts with that paragraph.
   "Cõment on reduist les nombres rompus..." (PDF 195) stands mid-paragraph; the paragraph is split.
   "Facon generale pour construire tous les problesmes reduits a ... six dimensions" runs over
   PDF 240 and 243; given as one title. The table of contents (PDF 21) lists a last note,
   "L'inuention de quatre moyenes proportionelles" (p. 411), which is not printed in the margin of
   PDF 259 (checked): no division made for it.
3. Facsimile figures printed inside a sentence are placed after the paragraph (or before, when
   that keeps the sentence whole), with a comment at their printed place: PDF 176, 211, 216, 219,
   220 (two, as a sidebyside), 224, 227, 228 (two, sidebyside), 235 (both repeated figures in one
   crop), 244, 248, 252, 256.
4. Synthetic sums and divisions (PDF 185-193, 198-201) are `array`s in one `mrow`, with a comment
   describing the printed rules and braces. Columns of coefficients joined by a brace are
   `\left.\begin{matrix}...\end{matrix}\right\}` before the power (as ch2's convention).
5. Footnotes with displays set inline with a comment ([199] mark moved from after a display,
   [221], [226], [231], [235], [237]); footnotes of several paragraphs joined ([236]); footnote
   [232] is printed as a column of short lines, joined into one run.
6. Footnote marks that stand after a display ([199], [221], [237]) are placed right after the `md`.
7. Page references: "page 46" (fn [180]) → `ch2-figure-instrument`; "page 175" (fn [205]) →
   `ch3-p-irrational`; "page 163" (fn [206]) → `ch3-fn-199`; "page 13" (fn [214]) →
   `ch1-p-ordinary`; "pages 194-198" (p. 196) → `ch3-figure-parabola-cubic`; "page 222" (fn [246])
   → `ch3-figure-sixth-degree`; "page 226" (p. 228) → `ch3-figure-acn-points`. Not linked: "See
   page 84" (fn [244]) → XREF comment, ch2 page 84 (PDF 106) has no id (the curve described by a
   moving parabola and a ruler).
8. Terms: false, less than nothing (PDF 181), imaginary (PDF 197), Descartes's Rule of Signs (fn
   [196]), irreducible case (fn [239]); facsimile: fausses, moindres que rien (PDF 180),
   imaginaires (PDF 196).
9. English "[The End]" and facsimile "FIN." kept as paragraphs with a comment.

## What looks wrong in the original (kept, with an "As printed" comment)

English:
- PDF 178, fn [181]: "z² = ay" (x² meant), 600-dpi zoom.
- PDF 186: "and so on. so that" (full stop, lower-case so).
- PDF 189: "y⁴ − 16y³ + 71y² ..." (+16y³ elsewhere).
- PDF 190: "to remove the second terms of".
- PDF 194: "Let y = √3" (x√3 meant; the vinculum runs on with nothing under it).
- PDF 197, fn [206]: "x * − bbx + c³ ∝ 0" with no exponent on x.
- PDF 205: "−5/16 a⁴" in the restated quartic (+5/16 on p. 168) — kept without "As printed" since
  it is consistent with "4r = −5/4 a⁴ + ..." two lines below; reviewer may wish to look.
- PDF 214 "sucessful"; PDF 238 "constuction".
- PDF 249, fn [246]: "the circle IPL, of which the diameter is t" (LI is the diameter).
- PDF 233, fn [236] Latin: "Nocolaus", "tradidisser", "diffcillimum" as printed.

Facsimile:
- PDF 187: first term of the sum "y₄" (4 set low); PDF 188 "y₄"; PDF 200 "y₆"; PDF 207 "x₄".
- PDF 192: five rows of −7776n⁶ (six needed); "x⁵ * * * * −6 ∝ 0" (b meant; 600 dpi, a clear 6).
- PDF 200: "−aa cc" with no sign in the row of remainders.
- PDF 203 "on" for "ou"; PDF 215 "on" twice for "ou"; PDF 207 "antres"; PDF 223 "antre";
  PDF 232 "iuscrite"; PDF 248 "queloues"; PDF 260 "perdendiculaires"; PDF 244 "a ligne" for "la".
- PDF 204: "y" with no exponent after the first brace (y⁴ meant).
- PDF 207: "−20x −20x" (20x twice).
- PDF 208: "−124yy + 64 ∝ 0" (−64 meant; 700 dpi, a plus).
- PDF 223: "z⁴ − pz + qz ..." (−pzz meant).
- PDF 232: second Cardan root printed without its radical sign before "C." and with 1/4 q for 1/2 q.
- PDF 235: "l'inscrite NP soit 3p/q" (3q/p meant).
- PDF 236: "1/27 ³" with no p; "z³ ∝ * + q − p" with no z.
- PDF 255: IL = √(mm/n⁴ + tt/(2n√v)) (tt/(4nnv) meant).
- PDF 260: last fraction of HI has denominator "nn√(aa+ab)" (English 2n²); kept, comment only.

## Unreadable or worn, supplied with a comment (UNREADABLE where the reading matters)

- PDF 191: numerator of the fraction before a³z in the second row (worn to a question-mark shape),
  supplied 3; numerator of −1/4 aacc worn, read 1.
- PDF 208: numerators of the three fractions before aa (3/4) worn to a hook; supplied 3 from the
  English. **Reviewer, please look at 800 dpi.**
- PDF 232: the sign between the two radicals of Cardan's first rule and the sign after the second
  "C." are damaged (star-like); supplied as minus. The English footnote [237] (PDF 233) prints
  Descartes's form with "+" between the radicals and no sign after the second C. — so the reading
  of the facsimile here is a genuine question. **Reviewer, please decide.**
- PDF 260: exponent of 10a³ is a blot (900 dpi), read 3.
- Faint marks kept at their sensible reading (comments in the source): specks and accent-like marks
  on PDF 176, 179, 180, 183, 184, 187, 191, 196, 211, 223, 224, 247 (the sign in s ± p√v read +),
  259 (a⁴b with a broken 4).

## Look-alike letters

- u / v: English prints u, facsimile v, in the sixth-degree construction (PDF 245-261), as the
  conventions say; kept.
- k, g, m lower-case italic points (PDF 228-231, footnote [235]) kept distinct from K, G, M.
- No Greek letters in the entry.

## Displays

Displays counted page by page while writing; English pages with arrays (185, 186, 189, 190, 193,
198, 201) and footnote displays set inline are the places to check first.

## Renumbered divisions

None.

## Conventions to add

- Facsimile running "y₄" (exponent set low) kept as a subscript with an "As printed" comment when
  the old-style figure clearly sits on the baseline; read as an exponent when it only descends
  (old-style 3, 5).
- Synthetic sums written as `array` with a `\hline` for the printed rule.
- "Cõment", "Equatiõ", "moyẽnes" etc. in marginal notes kept with their tildes.
