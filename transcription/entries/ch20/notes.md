# Notes: ch20 (Book II, Section IV), PDF 293-298, printed pp. 287-292

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md), the book's conventions.md, and ch19 as the
  model for markup (proposition with the Theorem/Problem number as `title`, corollaries with
  ids `chN-proposition-M-corollary-K`, Scholium as a titled `remark`, figures with empty
  captions).
- Prose from `./scan pagetext`, checked line by line against the page images; all
  mathematics read from zooms (300-600 dpi for the fractions and exponents on PDF 294, 295,
  297).
- Six figures cropped (`assets/ch20-figure-1` ... `-6`), each with a description. Figures 3
  and 5 are the diagram of Prop. XV printed again, as the book does.
- `./scan validate`: clean; every reference has its target.
- Nothing is left out of these pages, so there is no left-out.yml.

## Displays

The original sets no formula on a line of its own in this section: the built-up fractions
on PDF 294, 295, 297 stand in the lines of text. So the file has no `md`; zero on each page.

## Cross-references

- "Lem. X, Book I" (PDF 294) → `<!-- XREF: ch3, Lemma X -->`.
- "Theor. X, Book I" (PDF 295, Cor. 4) → `<!-- XREF: ch9, Theorem X (probably Proposition XXXIV, Theorem X) -->`: the parabola proposition of Book I; reviewer please confirm.
- "Prop. IX, Book I" (PDF 297) → `<!-- XREF: ch4, Proposition IX -->`.
- "the tenth Proposition and second Lemma of this Book" (PDF 298) → xrefs to
  `ch18-proposition-10` and `ch18-lemma-2` (both already in ch18.ptx).
- "foregoing Lemma", "last Lemma", "foregoing Proposition" → xrefs inside this entry.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 293, Lemma III proof: "and, ex æquo perturbatè, to TQ to PQ as PQ to 2PS": the first
  "to" looks superfluous.
- PDF 294, Prop. XV proof: no full stop after "as OS/(OP × SP)" at the line end, before "Let
  the spiral be given".
- PDF 296, Cor. 8: "between every two circles. the motion": full stop followed by lower case;
  a comma seems meant (zoomed at 450 dpi: a full stop).
- PDF 297, Prop. XVI proof: the time "as PQ × PS^{½n}", with PS where the rest writes SP.

## Faint or broken marks (kept at the sensible reading, with comments)

- PDF 293: the semicolon after "2PS" shows only as a raised dot.
- PDF 294: a short stray dash after "lineola Rr;" (left out); the comma in "and, because"
  looks like a semicolon.
- PDF 297: "will he nothing": the b of "be" is broken and looks like h; a stray dot in "to .
  its density" (left out); in Cor. 1 the vinculum starts just after the 1 of "1 − ½n", read as
  over 1 − ½n as in the proof.
- OCR errors corrected silently from the image: "Juet" = Let, "cach" = each, "ın" = in,
  "Book L" = Book I, "immvoveable" = immoveable, etc.

## Judgments for the reviewer

- The vinculum `\overline{1 - \frac{1}{2}n}` (PDF 297, four places) spans "1 − ½n" in the
  print; written so in each place (the bar over the numerator of the third fraction runs a
  little over the ×).
- `SP^{n+1}` (PDF 297): the + is printed full size on the line between the raised n and 1;
  written as the exponent n+1 (typography).
- `PS^{\frac{1}{2}n}` and `SP^{\frac{1}{2}n}`: exponent ½n, zoomed at 400 dpi.
- PDF 295, Cor. 3: the coefficient in (¼VQ × PQ)/SQ is ¼, confirmed at 600 dpi.
- Latin phrases as `foreign xml:lang="la"`: ex æquo perturbatè, vice versa, ad infinitum,
  cæteris paribus.
- Figure 4 is placed before Cor. 7 (it stands beside that corollary's text); figure 3 before
  Cor. 5.
- Figure crops 1 and 5 run close to the text column on their left; the spiral's leftmost
  stroke may be clipped by a point or so.

## Renumbered divisions

None.

## Conventions to add

- The vinculum over a difference multiplied by a quantity (Book II, Prop. XVI: "1 − ½n × OS"
  with a bar over 1 − ½n) is written `\overline{1 - \frac{1}{2}n} \times \mathrm{OS}`.
