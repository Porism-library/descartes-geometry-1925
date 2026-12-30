# Transcription conventions: The Geometry of René Descartes

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/descartes-geometry-1925-glyphs.png`.

## Glyphs

- **u / n (English italic)**: italic u is open at the top with a short tail at the foot of its right stroke; italic n is open at the bottom with an arch at the top. Both occur in the same formulas in Book III (p\sqrt{u} over n^2). The English prints u where the facsimile has v in the same quantity; transcribe what the English prints. Write: `u, n`. (see PDF 245, 257)
- **Cartesian equality sign (facsimile)**: In the 1637 facsimile equality is a sign like an infinity sign open on the left (reversed ae ligature), not '='. Write it as \propto unless the book defines a macro for it; the English translation uses '='. Write: `\propto`. (see PDF 33, 259)
- **facsimile minus '--' and plus**: In the facsimile minus is two short dashes '--' set close together; plus is an ordinary cross. Transcribe '--' as a minus sign. Write: `-, +`. (see PDF 33, 255)
- **asterisk for a missing term (facsimile)**: Descartes writes * in the place of each missing power of an equation; keep the asterisks. Write: `*`. (see PDF 259)
- **Descartes's cube root sqrt C.**: A radical sign over 'C.' followed by the radicand means cube root (Descartes's notation, quoted in the translators' notes). Keep as printed, not as \sqrt[3]. Write: `\sqrt{C.\,a^3-b^3+abb}`. (see PDF 27)
- **old-style 5 / long s (facsimile)**: In the 1637 facsimile the old-style figure 5 has a descender and looks like an italic long s; read it as 5 in coefficients and exponents (15 aay^4, y^5, x^5 on PDF 259), as long s only inside words. Write: `5`. (see PDF 259)
- **z / old-style 3 (facsimile)**: The facsimile italic z is a tailed z shaped like a 3 (or yogh), and old-style 3 also descends (3a, PDF 259; small exponent figures 3 over z, PDF 33). A letter in an unknown is z; a figure in a coefficient or exponent is 3. Write: `z, 3`. (see PDF 33, 259)
- **Points and segments named by capitals**: plain text in prose ("the line AB"); `\mathrm{AB}` inside formulas (`\mathrm{EB}=k+x`). (see PDF 36, 52)
- **Facsimile exponents** printed as small figures over a letter are ordinary superscripts (`z^3`, `a^2`). (see PDF 33)

## Facsimile spelling

- Long s is written s; u/v, i/j, tildes (ẽ, ã, õ) and æ as printed; ct and st ligatures as plain letters; spaces before punctuation are not reproduced. Words the tight setting runs together are separated when they are ordinary words ("ce que", "ce qui"), kept joined when they are compounds of the time ("oubien", "pourceque", "sibienque", "dequoy"). Missing apostrophes are kept where the page clearly prints none. (see PDF 25, 26, 49)
- A capital in the prose naming a quantity the formulas write in lower case ("si on la nomme K", then k+x) is kept as printed: inconsistent notation, not a slip. (see PDF 53)

## Structure

- **English and facsimile** of one Book are two sections of the chapter (translation first, then facsimile with `xml:lang="fr"`), each continuous, with page comments for every printed page and the 1637 page numbers on facsimile pages; they are not interleaved page by page. (see PDF 24-27)
- **Facsimile marginal notes**: a note in roman is the title of a `paragraphs` division that starts at the paragraph it stands beside and runs to the next note; a note in italic is an `aside` with its text in `em`. (see PDF 26, 38)
- **Quotations running over several paragraphs**, opened in each and closed only at the end: `lq` at each opening, `rq` where the page closes them. (see PDF 32, 40-43)
- **Displays inside footnotes** are inline `m` with a comment saying the page displays them (the schema refuses `md` in `fn`); a footnote of several paragraphs is joined into one `fn` with a comment at each join. (see PDF 32, 36, 52)
