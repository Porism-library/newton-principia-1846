# Notes: ch28, Phænomena, or appearances (PDF 392–395, printed 386–389)

## What was done

- Read the four page images, then zoomed every table, every fraction and every sexagesimal quantity (zooms in `zoom/`). Prose from `./scan pagetext`, checked line by line against the zooms.
- Wrote `source/entries/ch28.ptx`: the chapter title, six Phænomena as `fact` blocks (statement only; the commentary follows as paragraphs, like the book's convention for Definitions), six tables, page comments for pages 386–389.
- Added six macros to `source/main.ptx` (`\saturn \jupiter \mars \earth \venus \mercury`, the names conventions.md gives).
- `./scan validate`: clean; every reference has its target.
- Counts: 6 blocks, 6 tables, 0 displays (the page shows none), 0 figures, 0 footnotes, 0 terms (the entry defines no terms), no references to other entries.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 395, Phænomenon V: "Then the primary planets, by radii drawn to the earth, ..." The statement's "but that the areas ..." and every other Phænomenon show that "That" is meant. Checked on a zoom.
- PDF 395, commentary to Phænomenon V: "This a noted proposition among astronomers". "This is a noted proposition" is meant. Checked on a zoom.

Also kept as printed, not marked as misprints (the page prints them, they may be intended):
- PDF 394, last row of the distance table: "152369" with no full stop, where the rest of the column has one. PDF 395: "38806" and "38585" with no full stop, but "38710." with one.
- PDF 393: the times "1,93. 2,47. ..." and distances "2,1. 2,69. 3,75. 8,7. and 25,35." separated by full stops, as printed.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 392: the final r of "Jupiter" ("diameters of Jupiter") is broken; the "a" of "a less ratio" is blotted; a stray mark above the comma after "rays"; "times in" worn at the line end.
- PDF 393: the punctuation after 37⅛″ has a speck above a comma, so it could be taken for a colon; read as a comma (the sentence runs on with "and from the transit of the third"). The final r of "their" ("their distances") is broken. The 1 of 14″ and the full stop after it (fifth Saturn satellite, first line) are worn. The full stop after "24" in the Saturn distance table is faint.
- PDF 394: "According" is heavily inked (looks like "Aocording").
- PDF 392: in the Jupiter table the fraction after 14 (Cassini by eclipses, column 3) is printed with its bar broken in two, as 2/6 3/0; read as 14 23/60. 25 3/10 in column 4 likewise.

## Judgments for the reviewer

1. **Block class** (all pages): each Phænomenon is a `fact` titled "Phænomenon I" etc., holding only the italic statement. ch27 used `principle` for the Rules; a phenomenon is an observed fact rather than a principle, so I chose `fact`. If the book wants one class for Rules and Phænomena, change it here.
2. **Title** (PDF 392): "Phænomena, or appearances", with the æ the heading prints (job.yml's "Phaenomena" is the survey's spelling without the ligature). Block titles "Phænomenon I" ... likewise.
3. **Jupiter distance table** (PDF 392): the page sets "semi-diameter of Jupiter." once, to the right of a brace that covers the four observation rows. PreTeXt has no row spans or braces, so the words stand in the sixth column of the Borelli row, with a comment. Dot leaders after the row labels ("Borelli . . . . .") are typography and left out, here and in the other tables. The ruled frame and column rules of the printed table are kept with `col right="minor"`.
4. **The times of the satellites** (PDF 392, 393) are set as one-row tables under their italic captions. The Saturn times are printed on two lines (four, then the fifth centred); here one row of five cells.
5. **The mean-distance table runs over two pages** (PDF 394–395): one `table`, with the second block's sign row after the page-389 comment.
6. **Ditto marks** (PDF 394–395): the first column prints “ under "According"; written `<lq/>` (an opening double quote, which is what the page shows), since a typed “ draws a validation warning.
7. **Caption of the periodic-times table** (PDF 394): the page sets the word "revolving" upright in an otherwise italic caption. A caption is styled by PreTeXt, so the word is not marked; noted in a comment.
8. **Italic proper names** (Pound, Cassini, Huygens', May, Kepler, Bullialdus) and "when directly under" are `em`, as ch27 marks italic names. The italic row labels inside the tables ("by the Microm.", "From observations", ...) are `em` too.
9. **Decimal commas** in prose and in table cells are plain text (5,965; 10759,275), kept as printed, rather than `<m>10759{,}275</m>`: they are numbers in running text and cells, not formulas. If the reviewers want them in math, as conventions.md's example writes them, change them.
10. **Sexagesimal quantities** are inline math with primes: `<m>8'\ 16''</m>`, `<m>2'\ 56''\ 47'''</m>`, and `1^{\mathrm{d}}.\ 18^{\mathrm{h}}.` for days and hours.

## Render risk for the worker

The planet-sign macros are `\newcommand{\saturn}{\text{♄}}` and the like, so that MathJax shows the Unicode signs. I could not build. In the PDF they need a font with U+2644, 2643, 2642, 2641, 2640, 263F. If the build reports "Missing character", the LaTeX side needs `wasysym` (whose `\saturn` etc. would then clash with these definitions) or a symbol font. Please check the build's glyph report for PDF 394–395.

## Conventions to add

- Phænomena (Book III): `fact` with title "Phænomenon N", statement only, commentary after (see judgment 1).
- Planet-sign macros as defined in `main.ptx` (above).
- Ditto marks in tables: `<lq/>`.

## Renumbered divisions

None.
