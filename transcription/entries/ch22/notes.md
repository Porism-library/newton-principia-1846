# Notes: ch22, Book II Section VI, "Of the motion and resistance of funependulous bodies"

PDF pages 309-328 (printed 303-322). Model: claude-opus-5-5.

## What was done

- Read `job.yml`, the skill (SKILL.md, scans.md, pitfalls.md, figures.md, identifiers.md),
  `transcription/conventions.md`, and ch21 (the entry before) to match its markup: a
  proposition is `proposition` titled "Theorem N" / "Problem N", its demonstration plain
  paragraphs after it, each "Cor." a `corollary`; the Scholium a `remark` (here titled
  "General Scholium", as printed).
- Words from `./scan pagetext`, checked line by line against the page images; every formula,
  fraction and table entry read from zooms (300-600 dpi). The many small fractions of the
  General Scholium were also checked by arithmetic against one another (e.g. 1/656 = ¼ ÷ 164,
  119 5/29 = 120 − 24/29, 64 3/14 = 449½ ÷ 7, 61 12/17 = 13 6/11 + 48 9/56, the coefficients
  0,0000583 = 7/11 × 0,0000916, etc.). All agree with the readings; none was changed from the
  print because of arithmetic.
- The entry starts at the heading "SECTION VI." on PDF 309 (the text above it is the end of
  ch21's Scholium) and ends at the foot of the text on PDF 328 (rest of the page blank). No
  `left-out.yml` is needed.
- Nine figures cropped by hand with `./scan crop` and checked on the crop PDFs; edges
  adjusted to exclude neighbouring text. The two drawings of Prop. XXIX (PDF 313) and
  their repetition (PDF 315) are each one `figure` with a `sidebyside` of two images.
- `./scan validate`: clean; every reference has its target.

## Counts (from the file)

- 8 propositions (XXIV-XXXI), 22 corollaries, 1 remark (General Scholium), 7 figures
  holding 9 images, 5 tables (`tabular`), 0 displays, 1 `term` (isochronal).
- Displays on each page: none (every formula sits in a line of text, including the tall
  fractions on PDF 314-316, 320-323 and 325).

## Cross-references

- "second Law of Motion" (PDF 309) → `ch2-law-2`.
- "Lem. II" (PDF 315) → `ch18-lemma-2`.
- "Prop. LII, Book I" (PDF 316) → `ch12-proposition-52`.
- Internal: "the last Prop." (312) → Prop. XXVI; "Prop. XXV" (313); "Prop. XXVIII" (317);
  "foregoing Proposition" (318) → Prop. XXX; "Cor. 2, Prop. XXXI" (320); "Cor. Prop. XXX" (320).
- "as was shewn above" (Cor. 6, PDF 310) is left as text: it points to no one place.

## Renumbered divisions

None.

## Conventions to add

- **Bare tables.** The book's tables of experiments without a caption are set as a bare
  `tabular` (which may not carry an `xml:id`), not a `table`, so that no title or number is
  added. The leader dots after the row labels and the full stops that separate entries in a
  row (PDF 324, 326) are typography and are not transcribed; the labels' italic is not kept.
- **Numbers in prose.** A lone number with a decimal comma in prose is plain text
  ("0,56752"); in mathematics `0{,}0000916`. Mixed numbers `<m>57\frac{7}{22}</m>`.
- **The General Scholium** of a section is a `remark` titled "General Scholium".

## Judgments for the reviewer

1. **Table on PDF 324 (pendulum in water): column placement of the last two rows.** The page
   sets the rows "number of the oscillations in water" (7 entries) and "in air" (3 entries)
   from the left, under no particular columns (the water row visually starts under "2", the air
   row under "64"). The text on PDF 325 says "In the experiments of the 4th column there were
   equal motions lost in 535 oscillations made in the air, and 1⅕ in water"; so I put the air
   row (85½, 287, 535) under columns 2-4 and the water row (29/60 ... 13⅓) under columns 3-9,
   the last value under the last column. Recorded in a comment before the table.
2. **"isochronal"** (PDF 311, "are isochronal, or are performed in equal times") marked as
   `term`, since the sentence explains the word. Its later use (PDF 312, Cor. 2) is plain.
3. **Demonstration after Cor. of Prop. XXX** (PDF 317-318, "For if the resistance DK be
   uniform ...", "If the resistance be as the velocity ...", "Now if ...", "And I take these
   conclusions ..."): set as plain paragraphs after the corollary, not inside it, since they are
   its argument and no "Proof" is printed. Cor. 6 of Prop. XXIV, whose "For ..." runs on in the
   same paragraph, keeps it inside the corollary (as ch18 does).
4. **Figure placement.** The Prop. XXIX drawings interrupt a sentence on PDF 313 ("C the
   lowest point / of the cycloid") and a paragraph on PDF 315; each figure is placed before the
   paragraph it interrupts.
5. **"Be"** (PDF 311, "BE, Be"): the e looks nearly upright in the scan; read as the point
   <m>e</m>, written `\mathrm{B}e` like "Bd" beside it.
6. **"CN be taken equal to Cg"** (PDF 317): the page prints Cg (the OCR read "Ca"); kept.
7. **"Cor. 1" of Prop. XXIX** (PDF 316) prints OP/OQ IEF, not OR/OQ: checked on a zoom, kept.
8. **Last entry of the first table on PDF 322** is read 22⅓ at the page's right edge (the
   numerator is a 1, partly at the edge of the type area).

## Looks wrong in the original (kept as printed, each with an `As printed` comment)

- PDF 312: "that is, as, AA to BB": a comma after "as" (possibly a speck).
- PDF 314: "aysmptotes" for "asymptotes".
- PDF 323: "0.4475" with a point on the line, two lines after "0,4475" with a comma.
- PDF 324: "0,56752 to 0,61675", where pp. 314-315 (PDF 320-321) give the whole resistance as
  0,61705.
- PDF 325: "that is as, the density of water" for "that is, as the density".

## Faint or broken marks kept at their sensible reading (comments in the file)

- PDF 310 "directly" (broken i); 311 "will" (broken l); 313 "ratio" (broken o at line end);
  314 "in" (broken n); 315 "be" (broken b), stray mark after "PIGR − Z.", speck after "area";
  317 no full stop after "area BKVTa" before "Q.E.D." (none supplied); 318 "an", "let" (broken
  at line end), "and" (broken d); 320 "whole arcs, that is": the mark after "arcs" looks like
  a full stop and is read as a broken comma; 324 speck on "to"; 325 "immersed," (broken
  comma); 327 "places," (faint comma); 327 full stops not printed after "experiment" and after
  "box" (wide space left; supplied).

## Left out

Running heads, page numbers, signature marks "20" (PDF 311) and "21" (PDF 327).
