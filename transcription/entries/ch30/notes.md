# Notes: ch30, "Of the motion of the moon's nodes"

PDF pages 443-446 (printed 437-440). From the heading "OF THE MOTION OF THE MOON'S NODES."
(about half-way down PDF 443, below Newton's Scholium to Prop. XXXIII, which is ch29) to
just before "PROPOSITION XXXIV. PROBLEM XV." (PDF 446, ch31). Nothing on these pages falls
outside ch29, ch30 and ch31, so there is no `left-out.yml`.

## What was done

- Pass 1: manifest (`manifest.md`). Pages read on the images, prose checked against both
  OCR layers (`pagetext` and `library`), every line with letters or numbers zoomed.
- Pass 2: `source/entries/ch30.ptx`: Proposition I (`proposition`, no Theorem/Problem
  label printed), its argument as plain paragraphs (no "Proof" printed), figure 1,
  Proposition II, its argument, figure 2, the Corollary (`corollary`), the Scholium
  (`remark` titled Scholium, as conventions.md says). Page comments for pp. 437-440.
- Figures cropped: `assets/ch30-figure-1` (PDF 444, box 82 44 200 192 pt) and
  `assets/ch30-figure-2` (PDF 445, box 82 370 196 192 pt), the same diagram printed twice.
  Both crops checked: no text cut, no text from the page inside.
- Pass 3: `./scan validate` clean; every reference has its target.
- Counts: 2 propositions, 1 corollary, 1 remark, 2 figures, 0 displays (none printed on
  PDF 443-446), 0 footnotes.

## Judgments for the reviewer

1. **Quotation marks** (PDF 443-446). Machin's paper is quoted: each paragraph (and each
   proposition statement) opens with “, and only the last one closes, after "57″." on
   PDF 446. They are `<lq/>` at the start of each paragraph and `<rq/>` at the end. The
   quotation marks printed before the headings "PROPOSITION I.", "PROPOSITION II.",
   "COR." and "SCHOLIUM." cannot go in a PreTeXt title; each is recorded in the
   `Original` comment before the block.
2. **Worn quotation mark** (PDF 443): the one before the statement of Prop. I shows as a
   single stroke; written as `<lq/>`.
3. **Figure placement** (PDF 444, 445): figure 1 is printed at the top of p. 438 in the middle
   of the paragraph "For let there be described..."; it is placed just before that paragraph.
   Figure 2 is printed at the foot of p. 439 in the middle of "Let the angle A..."; it is
   placed after that paragraph.
4. **Point labels**: capitals as plain text (as ch24 does); labels with an italic lowercase
   or Greek letter in `<m>` with the capitals `\mathrm` (<m>\mathrm{AB}ba</m>,
   <m>\mathrm{AB}\beta</m>, <m>\mathrm{N}n</m>). β (PDF 444, 445) is clearly Greek, matching
   the β of the figure.
5. "the <xref>last Proportion</xref>" (PDF 446) is linked to Proposition I, the
   proposition it means.
6. "Cor. Prop. XXXI, of this Book" (PDF 444): `<!-- XREF: ch29, Prop. XXXI, Cor. -->`.
7. No byline printed and none in `job.yml`; no `author` added (a comment says so). Newton's
   Scholium just before, in ch29, names Machin as the author of the paper.
8. No defined terms found.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 445: no full stop after "BG²" (end of line) before "But the ratio". Confirmed on a zoom.
- PDF 446: "the last Propor-tion", for "Proposition".
- PDF 446: "37ⁱᵛ. 42ᵛ. that is": full stop before a lowercase word.
- PDF 446: "19° 20′ 31″ 58‴. and TH": full stop before a lowercase word.

## Faint or broken marks (kept at the sensible reading, with a comment)

- PDF 445: "ratio of BG": the o of "of" is broken.
- PDF 445: "will be as the sun's": the t of "the" is broken.
- OCR errors, not the print's: "juiescent" (quiescent), "thoſe"/"thost" (those, broken e),
  "scen", "ts", "wish" and the like; the page prints the right words.

## Conventions to add

- Sexagesimal quantities in prose in math, as ch28 writes them: `16''\ 16'''\ 37^{\mathrm{iv}}.\ 42^{\mathrm{v}}.`,
  `39^\circ\ 38'\ 7''\ 50'''`, fractions of a unit `23\tfrac{2}{3}'''`.
- A quoted text of several paragraphs (a paper quoted in full): `<lq/>` at the start of each
  paragraph that prints “, `<rq/>` where ” is printed; marks before headings go in the
  `Original` comment.

## Renumbered divisions

None.
