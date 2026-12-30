# Notes: Index (printed pp. 245-246, PDF 267-268)

## What was done
- Read the OCR (`./scan pagetext 267 268`) and both page images; every column zoomed at 300 dpi
  (zooms p267a-d, p268a-d) and every heading and page number read from the zooms. The OCR was
  badly garbled in places (e.g. "Axes", "Enriques", "Fibonacci", "Fink", "Harriot", "Heath",
  "Hutton", "Mikami", "Multiplication ... 2, 33", "Spirals ... 44", "Curved lines ... 40",
  "Cissoid"); all of these come from the image.
- Wrote `source/entries/index.ptx`: the introductory sentence as a `p`, then one two-column
  `tabular` (heading | pages) per letter group, 122 rows in all. Page comments for p. 245 (PDF 267)
  and p. 246 (PDF 268); comments mark where each page's second column begins.
- `./scan validate`: clean, every reference has its target.
- Nothing on these pages belongs to neither the index nor a neighbour, so no `left-out.yml`.

## Judgments for the reviewer
- **Layout (PDF 267-268).** The two-column layout, dotted leaders and the line-wrapping of long
  entries are typography. Each letter group is a bare `tabular`; an entry whose numbers run onto
  further lines (Cardan, PDF 267; Equations, transformation of, PDF 267; Pappus, PDF 268; Rabuel,
  three lines, PDF 268) is one row. Columns have widths 50%/50% so the Rabuel row wraps.
- **Column head "PAGE"** (small capitals, over each column of both pages) is given once, as
  "Page" in the header row of the first tabular; the three repetitions are treated as running
  column heads and left out.
- **Page numbers are not linked.** They are folios of this edition (printed = PDF - 22) spread
  over ch1-ch3 and the preface; rule 4's page-reference xrefs would need ~350 targets on pages
  that mostly have no single element. Kept as plain text, with a comment saying so. A reviewer
  may want them linked later.
- **Ranges** "17-22", "124-147", "116-131", "127-136" are printed with a short dash; kept as a
  hyphen as printed (an en dash would also be defensible).
- **"Cantor, M.44"** (PDF 267): the page prints no space after "M."; the tabular separates name
  and numbers, so the missing space is moot.
- **P and Q groups** (PDF 268): printed with no space between "Ptolemy, C." and "Quadratic
  equation", so they are one tabular (comment in the source). Also there is a stray mark above
  "Pappus" on PDF 268 (a speck), ignored.
- **"Equating to zero ... 96"** (PDF 267): the 6 is slightly damaged; read as 96.
- **Apostrophes** in D'Alembert, Alembert ... d', Horner's, L'Hospital are keyboard apostrophes
  (the validator refuses U+2019).

## As printed (not misprints, just noted)
- Duplicate entries as the original has them: "Alembert, J. le R. d'" and "D'Alembert, J. le R."
  (both 40); "Rule of Signs (equations)" and "Signs, Rule of (equations)" (both 160);
  "Equations, transformation of" (163, 164, 166) and "Transformation of roots" (164, 166).
- P and Q groups run together with no space between them, as printed.

## Unreadable
Nothing.

## Renumbered divisions
None.

## Conventions to add
- Index entries: one bare `tabular` per letter group (heading | pages, right-aligned), dotted
  leaders dropped, page numbers unlinked. (PDF 267-268)
- Apostrophe in names (D'Alembert): keyboard `'`, since validation warns on U+2019.
