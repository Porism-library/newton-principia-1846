# Notes: ch21 (Book II, Section V), PDF 299-309

## What was done

- Read all eleven pages from the page images, with the OCR text as a guide; every
  formula, label and doubtful word zoomed (zooms in `zoom/`).
- Wrote `source/entries/ch21.ptx`: the unnumbered Definition of a fluid, Props. XIX-XXIII
  with their Cases, Corollaries and two Scholia, six figures cropped
  (`assets/ch21-figure-1` ... `-6`) with descriptions. Markup follows ch20 / ch14 (titles
  "Theorem XIV" etc., Cases as titled `paragraphs`, Scholium as `remark`).
- `./scan validate`: clean; every reference has its target.
- No text on these pages belongs to neither this entry nor ch22, so no `left-out.yml`.

## Cross-references

- Law III → `ch2-law-3` (PDF 299, 300).
- "Lem. 1 of this Book" → `ch17-lemma-1` (Book II, Lemma I; PDF 304).
- "Theor. XV" → `ch21-proposition-20` (PDF 304); "Prop. XIX", "Case n", "Cor. Prop. XIX",
  "Definition of fluidity", "definition of a fluid" → their ids in this entry.

## Looks wrong in the original (kept as printed)

- PDF 301: "the upper superficies AE" at a line end; the superficies is AEI on PDF 300 and
  in the figure. Kept "AE", with an "As printed" comment.
- PDF 304: "asypmtote" for "asymptote". Kept.
- PDF 306: "Suppose several of these terms. and the sum ..." — a full stop where a comma
  is meant. Kept.

## Damaged print, read at the sensible reading (comments in the file)

- PDF 300 last line: B of "BFK" and L of "CGL" broken (read from the figure and PDF 301).
- PDF 302: closing bracket of "(by Case 5, Prop. XIX)" broken; colon after "twofold
  gravity" worn; last two lines blotted: "lig[ht]," "[t]hey", "bodies [wh]ich" supplied.
- PDF 305: "of th[e]" broken at a line end; the bar of the third fraction CK/SC invisible;
  the a of "Aa" (in "as th to Aa") broken, like a c.
- PDF 308: D of "DB" broken at line start.

## Judgments for the reviewer

- PDF 304, Cor. of Prop. XXI: "the given area EeuA" — the italic letter looks like a *u*
  (top of the bowl missing) and the A is broken. Read as "EeaA", which the next sentence
  prints clearly and the figure labels (a on AH). Please confirm.
- PDF 302, Cor. 6: `term` on "Absolute gravity", "relative and vulgar gravity" (kept as one
  term, since the sentence names one thing by the pair of adjectives), and "light" ("those
  things are called light").
- PDF 306, Scholium: "Dr. *Halley*" — the name is italic; set as `em`.
- PDF 299: the definition reads "impressed on it, by yielding, are easily moved" (no
  "and"); this is what the page prints, so no comment.
- PDF 305: "SA, SB, SC, SD, SE, the distances in geometrical progression" is as printed
  (the proposition speaks of harmonic progression; the argument starts from geometrical
  steps). Not marked.
- PDF 308: "E^n + ^2" printed with the plus sign on the line between two raised figures;
  written `\mathrm{E}^{n+2}`, with a comment.
- Figure 3 (PDF 304): the text column comes within a few pixels of the label H; the crop
  stops at the text and may clip the right edge of the H.
- Figure count: the survey lists one diagram on PDF 304; there are two (ch21-figure-3,
  ch21-figure-4).

## Renumbered divisions

None.

## Conventions to add

- Bare capital point labels in prose are plain text (AH, SA); a label mixing capitals and
  italic lower case, or any formula, is `<m>` with `\mathrm{}` on the capitals
  (`\mathrm{A}a`, `\mathrm{Y}mt\mathrm{Z}`), following ch20.
- A printed long dash used as a minus between labels (Aa — Bb) is `-` in mathematics.
