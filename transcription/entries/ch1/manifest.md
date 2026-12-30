# Manifest: ch1, Book I (printed pages 1-37, PDF 23-59)

## 1. Front matter

None for the entry. PDF 23 (p. 1) is the divisional title "BOOK FIRST". PDF 24 (p. 2) heads
the English text with "The Geometry of René Descartes / BOOK I / Problems the Construction of
Which Requires Only Straight Lines and Circles" (the last line in small capitals). PDF 25
(p. 3) heads the facsimile "LA GEOMETRIE. LIVRE PREMIER. Des problesmes qu'on peut construire
sans y employer que des cercles & des lignes droites." No byline.

## 2. Divisions

The English translation and the 1637 facsimile alternate, two pages at a time:

| printed | PDF | content |
|---|---|---|
| 1 | 23 | divisional title |
| 2 | 24 | English |
| 3-4 | 25-26 | facsimile 297-298 |
| 5-6 | 27-28 | English |
| 7-8 | 29-30 | facsimile 299-300 |
| 9-10 | 31-32 | English |
| 11-12 | 33-34 | facsimile 301-302 |
| 13-14 | 35-36 | English |
| 15-16 | 37-38 | facsimile 303-304 |
| 17-18 | 39-40 | English |
| 19-20 | 41-42 | facsimile 305-306 |
| 21-22 | 43-44 | English |
| 23-24 | 45-46 | facsimile 307-308 |
| 25-26 | 47-48 | English |
| 27-28 | 49-50 | facsimile 309-310 |
| 29-30 | 51-52 | English |
| 31-32 | 53-54 | facsimile 311-312 |
| 33-34 | 55-56 | English |
| 35-36 | 57-58 | facsimile 313-314 |
| 37 | 59 | English |

Both texts run on across their own page breaks (sentences continue from English p. 2 to p. 5,
from facsimile p. 4 to p. 7), so each is kept continuous in a section of its own:

- `ch1-translation`: section titled "The Geometry of René Descartes. Book I" (the English heading).
- `ch1-facsimile` (`xml:lang="fr"`): section titled with the facsimile heading.

The English has no subheadings. The facsimile's thirteen marginal notes in roman (the section
titles of the 1637 table of contents) become `paragraphs` titles:
`ch1-fac-arithmetique`, `-multiplication`, `-division`, `-racine`, `-chiffres`,
`-equations-heading`, `-plans-heading`, `-resoluent`, `-pappus`, `-reponse`, `-termes`,
`-plan-cinq`. One italic marginal note (PDF 38, "Ie cite plutost la version latine...") is an
aside, not a heading: `aside`.

## 3. Numbered items

No numbered theorems, articles or equations. Footnotes [1]-[58], numbered through the volume
(publication: footnotes level 0, so the build numbers them 1-58 as printed): `ch1-fn-1` ...
`ch1-fn-58`. Paragraphs given ids as targets of page references: `ch1-p-unity`,
`ch1-p-ordinary`, `ch1-fac-notation` (p. 299 line 9), `ch1-fac-equations` (p. 11),
`ch1-fac-reduce` (p. 11 line 20), `ch1-fac-plans` (p. 12 line 14), `ch1-fac-question`
(p. 23), `ch1-fac-cd` (p. 32).

Displays: English p. 9 (1, four lines), p. 13 (1), p. 14 (5); footnote displays in [24] (3)
and [47] (1) are inline (no `md` in `fn`). Facsimile p. 300 (1, three lines), p. 301 (1, four
lines), p. 302 (1), p. 303 (2).

## 4. Numbering

Book numbering, chapter 1. Footnotes run unbroken through the book (level 0) and agree with the
printed [1]-[58]. Figures are unnumbered in the original; PreTeXt will number them.

## 5. Macros and notation

No new macros. Points and segments upright: `\mathrm{AB}` in formulas, plain text in prose.
Facsimile equality sign `\propto`, facsimile minus "--" as `-` (conventions). Facsimile
exponents (small figures over the letter) as superscripts. Descartes's cube root
`\sqrt{C.\,...}` (conventions).

## 6. Bibliography

None; cited works in `pubtitle` inside footnotes.

## 7. Figures

| file | PDF | box (pt) | what |
|---|---|---|---|
| ch1-figure-1 | 26 | 82 163 161 101 | multiplication (D, A, B, E, C) |
| ch1-figure-2 | 26 | 94 324 130 70 | square root (F, G, K, H, I) |
| ch1-figure-3 | 34 | 90 350 163 108 | triangle NLM, circle, O, P |
| ch1-figure-4 | 37 | 50 232 95 146 | N, L, M, Q, R |
| ch1-figure-5 | 49 | 33 218 292 212 | Pappus problem |
| ch1-figure-6 | 53 | 43 62 280 212 | Pappus problem again |
| ch1-figure-7 | 55 | 136 372 76 50 | figure in footnote [50] |

## 8. Render risks

Long s (ſ), ẽ, ã, õ, ũ-type tildes, æ, Greek ἀναλυόμενος, ſ inside `\text{}` in two
facsimile displays (PDF 30, 33).

## 9. Unreadable

Nothing unreadable.

## 10-11. See notes.md.
