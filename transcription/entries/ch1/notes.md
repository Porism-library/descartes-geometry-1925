# Notes: ch1, Book I (printed pages 1-37, PDF 23-59)

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, figures.md, identifiers.md), job.yml,
  survey.yml and conventions.md.
- Read every page image of PDF 23-59 once, then zoomed (278-300 dpi, 600 dpi for single
  marks) into every display, every footnote block and every facsimile page; prose was taken
  from `./scan pagetext` and checked against the zooms.
- Wrote `source/entries/ch1.ptx`: the English translation (section `ch1-translation`) with
  footnotes [1]-[58], and the 1637 facsimile (section `ch1-facsimile`, `xml:lang="fr"`),
  with page comments for all 37 printed pages and the 1637 page numbers on facsimile pages.
- Cropped seven figures (`assets/ch1-figure-1` ... `-7`), each checked on its crop.
- `./scan validate`: clean; every reference has its target.
- No macros added to `main.ptx`.

## Structure: judgments for the reviewer

1. **Two sections instead of the alternating pages** (all pages). English and facsimile
   alternate two pages at a time and each runs on across its own pages mid-sentence, so
   interleaving them page by page would break sentences. Each text is given whole in its own
   section, with page comments. As a result the facsimile figures, which the English text
   refers to ("in the figure"), stand in the facsimile section only.
2. **Section titles.** English: "The Geometry of René Descartes. Book I", from the two
   heading lines on PDF 24 (the full stop is supplied). Facsimile: "La Geometrie. Livre
   premier. Des probleſmes qu'on peut conſtruire ſans y employer que des cercles & des
   lignes droites" (PDF 25; capitals to sentence case, full stops as printed). The chapter
   title is the small-capital English heading with its capitals as printed.
3. **"BOOK FIRST"** (PDF 23, p. 1), the divisional title page, is recorded in a comment only;
   PreTeXt's chapter heading stands in its place. Its two words are therefore not in the text.
4. **Marginal notes of the facsimile** (PDF 25, 26, 29, 30, 34, 38, 45, 50, 57) are
   `paragraphs` titles, each division beginning at the paragraph the note stands beside and
   running to the next note. The italic note on PDF 38 ("Ie cite plutoſt la verſion
   latine...") is an `aside` with its text in `em`.
5. **Footnotes with several paragraphs** are joined into one `fn` (no `p` allowed): [9]
   (PDF 28), [18] (PDF 32), [33] (PDF 43), [42] (PDF 48), [50] (PDF 55). Each join has a
   comment. Multi-paragraph quotations opened in each paragraph and closed only at the end
   (fn [18], fn [33], and the Latin quotation on PDF 40-43 in the text) use `lq`/`rq`, so
   the printed marks are kept as printed.
6. **Unmarked notes at the foot of a page** attached to the footnote they follow: the note
   "In general, the translation runs page for page..." (PDF 24) joined to [2]; "The
   translation covers the first eight lines on the original page 312..." (PDF 52) joined
   to [47].
7. **Displays in footnotes** (fn [24], PDF 36, three displays; fn [47], PDF 52, one display of
   three lines) are inline `m`: the schema refuses `md` inside `fn` (tested). Commented.
8. **Figure in footnote [50]** (PDF 55) is placed as a figure after the paragraph that holds
   the footnote, with a comment in the footnote at its printed place.
9. **Figure on PDF 53** (head of 1637 p. 311, the p. 309 figure printed again) is placed after
   the paragraph it interrupts, so that the paragraph stays whole.
10. **Figures have empty captions**: the originals are unnumbered and uncaptioned; PreTeXt
    will number them.
11. **Facsimile spellings and spacing.** Long s written as s (revision: the first version kept
    ſ, per the skill's scans.md; it was changed under the standing rule "where the glyph has
    several faithful renderings, use the plain, standard one", since ſ is a positional variant
    of s and the word-coverage check could not match ſ against the OCR's "f".
    The 1637 type sets ſ everywhere except at the end of a word and in capitals, so a reviewer
    who prefers ſ could restore it by that rule in section `ch1-facsimile`; the English
    section never had ſ). Recheck at PDF 25 for the rule. u/v and i/j as printed, tildes kept
    (Commẽt, cõme, deuãt, oubiẽ, cuiuſpiã, autẽ, cõfuſion, cõpoſé, Equatiõs), æ kept; ct and st
    ligatures as letters. Words the tight 1637 setting runs together are separated where the
    words are ordinary words ("ce que", "ce qui", "de ces"), and kept joined where they are
    compounds of the time ("oubien", "pourceque", "ſibienque", "enſorte", "dequoy"). Spaces
    before punctuation are not reproduced. Missing apostrophes kept where the page clearly
    prints none ("ſi iay", "De façon que iay", "Puis iay", "lorſqu'il ny a", "pource quelle").
12. **Facsimile exponents** printed as small figures over the letter are written as
    superscripts (`a^2`, `z^3`).
13. **Facsimile numbers in text** (7, 8, 9, 10, 11, 12, 13, 15, 16, 17, 5 in the PDF 57 note)
    are plain figures; the old-style 5 read as 5 per the conventions.
14. **The Greek** in fn [29] (PDF 39) is printed with the smooth breathing as a separate mark
    before the alpha; written ἀναλυόμενος.
15. **Page references** made into `xref`s: fn [5] "page 299, line 9" → `ch1-fac-notation`;
    fn [15] "page 11" → `ch1-fac-equations`; fn [16] "line 20 on the opposite page" →
    `ch1-fac-reduce`; fn [20] "line 14, opposite page" → `ch1-fac-plans`; fn [37] "line 19 on
    the opposite page" and fn [38] "lines 5-10 from the foot of page 23" → `ch1-fac-question`;
    fn [47] "page 32" → `ch1-fac-cd`; fn [54] "pages 13" → `ch1-p-ordinary`; fn [28] "Note
    [9]" → `ch1-fn-9`. fn [56] "page 84" and fn [57] "page 107" point into ch2 and carry
    `XREF` comments; page 107 (PDF 129) treats normals to curves, so the target of fn [57]
    is not evident (perhaps a 1637 page number is meant).
16. **Terms**: "unity" (PDF 24), "equation" (PDF 31), "plane loci", "linear loci" (fn [40],
    PDF 47); in the facsimile "vnité" (PDF 25) and "Equation" (PDF 30).

## What looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 31, fn [15]: "page 11 (original page 302)": page 11 is 1637 page 301.
- PDF 32, fn [18]: "De emendatione acquationum" for "aequationum" (checked at 600 dpi).
- PDF 35, fn [20]: "multiplée" for "multipliée" in the quotation.
- PDF 36, fn [24]: "if R = z" for "MR = z".
- PDF 39, fn [29]: "Aristaci" for "Aristaei".
- PDF 52: "E = −k + x" for "EB = −k + x".
- PDF 52, note after fn [47]: "(page 32 of this edition." without the closing parenthesis.
- PDF 26 (1637 p. 298): "on cubique" for "ou cubique"; "intelligibile".
- PDF 34 (p. 302): "auſſy connue" ends without a full stop.
- PDF 49 (p. 309): "chetché" for "cherché".
- PDF 53 (p. 311): "ſi on la nomme K", capital K, while the formulas use k (no As printed
  comment, a note only; it may be the typeface's K).
- PDF 54 (p. 312): "troſieſme" for "troiſieſme".
- PDF 57 (p. 313): "trounera" for "trouuera".
- PDF 58 (p. 314): "trouuuer" for "trouuer".

## Faint or broken marks kept at their sensible reading (commented in the source)

- PDF 31, fn [14]: a tick-like mark before the dots after x⁴.
- PDF 35: the "z" of "the required line z" is printed upright; PDF 36: the "b" of "LM equal to
  b as before" is upright. Both written as math italics.
- PDF 36, fn [24]: the minus before b² in the MQ formula is a broken double dash.
- PDF 43: a speck like a full stop after "lineam," in the Latin.
- PDF 55, fn [50]: "PL.PN," ends with a comma and a faint mark, where a full stop is expected;
  kept as a comma.
- PDF 29: the exponent over "a" in "comme icy a³ en contient" is faint; read 3 (the English has
  a³).
- PDF 30: a dot after "mutuellement".
- PDF 34: "n'y" with the apostrophe faint; "cete" printed with a broken t ("cere").
- PDF 38: "d'vne" with the apostrophe faint.
- PDF 42: a mark like an accent over "datas".
- PDF 54: "eſt" printed with a broken letter ("efr").
- Several facsimile accents are printed beside rather than over their letter
  ("de´terminée"); written over the letter.

## Look-alike letters

- Italic e and c in the Latin quotations of the English (PDF 39-44) are hard to tell apart in
  this face; read by the Latin ("lineas", "earum", "Brief" in fn [42]).
- No Latin/Greek letter ambiguities in the mathematics.

## Not transcribed (and why)

- Running heads ("FIRST BOOK", "GEOMETRY", "LIVRE PREMIER.", "LA GEOMETRIE."), page numbers,
  the 1637 page numbers (kept in page comments), signatures (Pp, Pp 2, Pp 3, Oq, Qq 2, Qq 3,
  Rr) and catchwords (eſt, Au, tirer, angle, Au, rectis, que, lelepipede, compas, qui, &, CD,
  pro-, cation, l'Equa-, LA).
- The handwritten inscription at the head of PDF 25 (listed in left-out.yml).
- "BOOK FIRST" on PDF 23 (see judgment 3).

## Renumbered divisions

None.

## Conventions to add

- Points and segments named by capitals: plain text in prose ("the line AB"), `\mathrm{AB}`
  inside formulas.
- Facsimile exponents set as small figures over a letter: ordinary superscripts (`z^3`).
- Facsimile spelling: long s written as s; u/v, i/j, tildes (ẽ, ã, õ) and æ as printed; ct/st ligatures as
  letters; spaces before punctuation not reproduced.
- Facsimile marginal notes in roman: titles of `paragraphs` divisions; marginal notes in
  italic: `aside`.
- English and facsimile of one Book given as two sections of the chapter, each continuous.
- Quotations running over several paragraphs: `lq` at each opening, `rq` where the page
  closes them.
- Footnote displays: inline `m` with a comment (no `md` in `fn`).
