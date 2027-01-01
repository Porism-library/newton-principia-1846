# Notes: ch10 (Book I, Section VIII), printed pages 168-172, PDF 174-178

## What was done

- Read the skill (SKILL.md, scans.md, pitfalls.md, figures.md, identifiers.md,
  block-classes.md), `transcription/conventions.md`, and the finished ch1 for house style.
- Pass 1: manifest in `manifest.md`. The entry begins at the top of PDF 174, right under
  the running head (PDF 173 is all ch9), and ends on PDF 178 above the rule before
  "SECTION IX." (ch11). Nothing on these pages belongs to no entry, so there is no
  `left-out.yml`.
- Pass 2: prose from `./scan pagetext`, each paragraph checked against 280-600 dpi zooms;
  all the mathematics read from zooms. Five figure crops (`assets/ch10-figure-1` to `-5`).
- Pass 3: `./scan validate` is clean, and every reference has its target.

## Structure

- Propositions XL-XLII are `proposition` blocks (numbered by PreTeXt, the printed Roman
  number in the `Original` comment). The secondary number ("Theorem XIII", "Problem
  XXVIII", "Problem XXIX") is the block's `title`, so it stays visible.
- No "Proof" is printed: each demonstration is plain paragraphs after its proposition,
  ending with "Q.E.D." / "Q.E.I." as printed. The paragraph "By the same reasoning ...
  Q.E.D." (PDF 175) is a paragraph of its own, as indented on the page.
- The run-in "Cor. 1.", "Cor. 2.", ... are `corollary` blocks. Each corollary's whole
  paragraph, including its reasons ("For by the string ...", "All these things follow
  ..."), is in the statement, since the page gives no break between them.
- Each figure comes right after the statement of the proposition it illustrates (on the
  page they are set beside the demonstration). The original has no captions, so
  `<caption/>` is empty. The two drawings for Cor. 3 of Prop. XLI (PDF 177) are two
  panels in a `sidebyside` under one figure.
- There are no displays in this entry: all the built-up fractions on PDF 176 are set
  within text lines, so they are `<m>`. Count of displays: 0 on each page, 0 in the file.

## Renumbered divisions

- Printed "Section VIII" is the `chapter` `ch10`. PreTeXt numbers it by its place among
  the book's chapters, not VIII. Any reference elsewhere to "Section VIII" should be an
  `xref` to `ch10`.

## Conventions to add

- **Point labels in prose and in mathematics**: a label made only of upright capitals
  stays plain text in prose (the area ABFD, the triangle ICK). A label with italic
  lowercase letters, or any label inside a formula, is `<m>`, with the capitals in
  `\mathrm{}` and the lowercase letters italic (`\mathrm{VIK}k`, `\mathrm{VD}ba`,
  `\mathrm{D}bz\mathrm{E}`, `\mathrm{IT}\times\mathrm{IK}`). The quantities A, P, Q, Z,
  upright in print, are `\mathrm{A}` and so on in formulas.
- **Propositions**: "PROPOSITION XL. THEOREM XIII." is a `proposition` with
  `<title>Theorem XIII</title>` (likewise "Problem n"). "Cor. n." after it is a
  `corollary`. An unheaded demonstration is plain paragraphs after the block.
- **Unnumbered diagrams**: a `figure` with an empty `<caption/>`, the crop, and a
  `description`.

## Kept as printed (misprints)

- PDF 174, end of Prop. XL: "are also equal. and by the same reasoning": a full stop
  followed by lowercase "and" (checked at 286 dpi). Kept, with an "As printed" comment.
- PDF 175: "from whence anothe body": a gap where the r did not print. Kept as "anothe".
- PDF 176: "the foci of the points b and c": a clear f (zoomed at 600 dpi). "loci" is
  meant. Kept.
- PDF 177, Cor. 2: "as KN to IK that is, as Z": no comma after "IK" at the end of the line.
  Kept.
- PDF 177, Cor. 3: "an hyberbola": "hyperbola" is meant, and is spelt so four lines
  further down. Kept.

## Faint or broken marks (read at their sensible reading, with a comment)

- PDF 175: "tne circle": the h is broken. Read as "the".
- PDF 176: "there'o": the t is broken. Read as "thereto".
- PDF 177: a speck between "right" and "line" in "the right line CV". Left out.
- PDF 175, Cor. 2: the exponent of A^{n-1} is printed with the minus sign low, almost on
  the line, and the 1 raised. Read as the exponent n-1, as the text says ("the index of
  which power n - 1").
- PDF 174: the heading's "revolve" looks like "rerolve" in the OCR. The zoom shows the
  italic v, so it is "revolve".

## For the reviewer to check

- PDF 178: "by the construction of Prop. XXVII, and its Cor. 1". Written as printed, with
  XREF comments to ch7, Proposition XXVII. The curve BFg is in fact constructed in Prop.
  XXXIX (ch9), which has a Cor. 1, so the printed "XXVII" may be a misprint for
  "XXXIX". It is kept as printed, with no "As printed" comment, because I could not settle
  it from the page.
- PDF 176: "together with its angle VCI": the sector just named is VCX. Kept as printed
  without a comment, since the reading may be intended.
- PDF 177, Cor. 1 of Prop. XLI: "apsides" is marked `<term>`, where "For the apsides are
  those points in which ..." defines it.
- Figure descriptions (PDF 174, 175, 177) are written from the 150-300 dpi zooms. Some of
  the small labels in the Prop. XLI and XLII diagrams are hard to read, so the
  descriptions stay general there.
- The crop of figure 1 (PDF 174) starts at x = 283 pt, just clear of the text lines, to
  keep the label k. The crop of figure 2 (PDF 175) ends at y = 495 pt, just above the next
  text line, and only just includes the label C.

## Cross-references written

- `Cor. 2<!-- XREF: ch2, Corollary II -->` of the Laws of Motion (PDF 174).
- `Prop. XXXIX<!-- XREF: ch9, Proposition XXXIX -->` twice (PDF 175).
- `Prop. XXVII<!-- XREF: ch7, Proposition XXVII -->`, and its
  `Cor. 1<!-- XREF: ch7, Proposition XXVII, Cor. 1 -->` (PDF 178).
- "Prob. XXVIII" (PDF 178) is an `xref` to `ch10-proposition-41`.
