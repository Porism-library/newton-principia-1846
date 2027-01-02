# Notes: ch3 (Book I, Section I: Of the method of first and last ratios), PDF 101-109

## What was done

- Read PDF 101-109 from the OCR text (`./scan pagetext`) against the page images and zooms; all
  mathematics and every point label read from zooms (600-1200 dpi for the exponents on PDF 108).
- Wrote `source/entries/ch3.ptx`: Lemmas I-XI (`lemma`), their corollaries (`corollary`), the
  demonstrations as plain paragraphs after each lemma (no "Proof" is printed), Cases 1-3 of
  Lemma XI as titled `paragraphs` (as other entries of the book do), two Scholia as `remark`
  titled "Scholium" (conventions.md), nine figures cropped from the scan.
- Page comments for printed pages 95-103. `./scan validate`: clean, every reference has its target.
- Left out: the part heading "BOOK I. OF THE MOTION OF BODIES." on PDF 101 (left-out.yml).

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 104, Lemma VIII: "to coincide. the angle" — full stop for a comma.
- PDF 104, Lemma IX: "If a right line AE. and a curve line" — full stop for a comma.
- PDF 105, Lemma IX: "cut the ordinates DB, EC, db ec," — no comma between db and ec.
- PDF 106, Lemma XI Case 1: "and of Bd to bd" — BD is meant (checked at 600 dpi).
- PDF 107, Lemma XI Cor. 5: "as of the chords and arcs AB, AB" — AB, Ab meant (checked at 600 dpi).
- PDF 107, Scholium: "if DB be made successfully as" — "successively" meant.
- PDF 108, Scholium: "AD^{6/5}" at a line end with no comma after it.
- PDF 108, Scholium: the term after AD^{6/5} shows the exponent 7 only (numerator height, no bar or
  denominator visible at 1200 dpi); the series calls for 7/6. Written `\mathrm{AD}^7`. **Reviewer:
  check whether a denominator has simply worn away; if so it is a broken figure and 7/6 could be
  supplied.**

## Unreadable / supplied

- PDF 108: in "AD^{13/6}" the denominator is broken to a speck under the bar; 6 supplied (the series
  13/6, 11/5, 9/4, 7/3, 5/2, 8/3, 11/4, 14/5, 17/6 forces it), with an UNREADABLE comment.

## Faint or broken marks read at their sensible reading (comment in the source)

- PDF 102: "limi's" (broken t) read "limits"; a speck between "diminished" and "in infinitum".
- PDF 104: a faint speck above the comma after "RAD" (Lemma VIII) — comma.
- PDF 106: "the ul-timate", "angle", "before" with broken letters; the mark after "before" a dot,
  read as the comma the lower-case "and" requires; "Q.E.D" faint.
- PDF 108: exponent 5/4 with a damaged 4; "is none ▯ ut the answer" — a gap and a broken B, read
  "is none. But"; a speck after "velocity" ("velocity. is meant") ignored.
- PDF 101: a blot above "suppose" in Lemma I's demonstration; PDF 102: a blot in
  "figure comprehended" (Cor. 2). Not marks of the text.

## Judgments for the reviewer

- Point labels with lower-case letters are set in `<m>` with upright capitals
  (`<m>\mathrm{A}ac\mathrm{E}</m>`), following ch14; in the italic lemma statements the printer sets
  these labels upright roman throughout (e.g. "AacE", "aKbl"), so the lower-case letters there are
  upright in print but italic math here. PDF 101-102.
- Terms marked: "directly", "inversely" (Scholium, PDF 106); "sesquiplicate ratio" (Lemma XI Cor. 4,
  PDF 107); "ultimate velocity", "ultimate ratio", "first ratio", "first or last sum" (Scholium,
  PDF 108-109).
- "Euclid" (italic in print) is `<em>`; "Elements" (upright) is `<pubtitle>`. PDF 109.
- "the preceding Lemma" (PDF 103) is an xref to Lemma VI; "Lem. I" etc. are xrefs with the printed
  text.
- Figures 2, 6, 9 are repetitions of figures 1, 4, 8 and are cropped separately, as printed.
  Figure 3 (PDF 102) holds both figures of Lemma IV (PprT above AacE) in one crop. The survey lists
  one figure on PDF 104; there are two (Lemma VII Cor. 1 and Lemma VIII), both cropped.
- The figure of Lemma VII Cor. 1 is placed before that corollary; the others after the statement
  they stand beside.
- The letter J (GJ, AJ, PDF 106-107) is printed as a capital J, kept.

## Renumbered divisions

None.

## Conventions to add

- Lower-case point labels inside italic statements (printed upright roman): written as math like
  every other lower-case point label (`<m>\mathrm{A}ac\mathrm{E}</m>`).
- Fractional exponents on point labels: `\mathrm{AD}^{\frac{3}{2}}`.
