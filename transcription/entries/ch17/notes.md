# Notes: ch17, Book II, Section I (printed pages 251-258, PDF 257-264)

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md), `transcription/conventions.md`,
  and the finished neighbour `ch16.ptx` and its review, and followed their markup choices
  (propositions titled "Theorem n"/"Problem n", unnumbered Cor. as `corollary`, Cases as
  titled `paragraphs`, Scholium as a titled `remark`, proofs as plain paragraphs, capital
  point labels as plain text, mixed labels as `\mathrm{..}` with italic lower case).
- Pass 1: manifest in `manifest.md`. Pass 2: every line read from `./scan pagetext` against
  the page images and zooms of each paragraph, fraction and doubtful mark. Pass 3:
  `./scan validate` is clean and every reference has its target.
- Seven figures cropped (`assets/ch17-figure-1` to `-7`), each checked on a zoom of its box.
- Displays: the entry has none. Every fraction is built up inside a line of text (PDF 260,
  261, 262, 263), so all are inline `m`.
- Terms: the entry defines none (checked for "is called", "we say", etc.).

## Boundaries

- Begins at "SECTION I." on PDF 257. The headings above it, "BOOK II." and "OF THE MOTION OF
  BODIES.", are the title of the enclosing part `part-2` (entry_before), already in
  `main.ptx`, so they are not transcribed here and not listed in left-out.yml.
- Ends on PDF 264 with the Scholium's "...this law of resistance.", before the rule and
  "SECTION II." (ch18).

## Kept as printed, with an "As printed" comment (reviewer to decide)

- PDF 258, Case 2 of Prop. II: "(by Prop. 1, Book I)". The argument uses Prop. I of this
  Book II (ch17-proposition-1); written as printed with an XREF comment to ch4,
  Proposition I, noting the doubt. No link made.
- PDF 259, demonstration of Prop. III: "(by Law I)" (checked at 450 dpi). Law II looks meant.
- PDF 259: no comma after "Ll" at a line end ("Kk, Ll Mm, Nn").
- PDF 260, Prop. IV: "as DC is in to CP", clearly printed; "is to" looks meant.
- PDF 262, Cor. 4: "the point A will be given, And hence": a clear comma before a
  sentence-wide space and a capital.
- PDF 259: "O" (a round capital-width O) in "ABED, ABed, O, ABFI", where a velocity of
  nothing is meant; the "0, Ak" a few lines lower is a narrower figure. Kept "O".

## Supplied where the print failed (please check: these change the reading)

- **PDF 262, Cor. 3 of Prop. IV**: the denominator "2DP × QB" of DV²×CK×CP over it has a
  blank space the width of an exponent after "2DP" (zoomed at 600 dpi). Written
  `2\mathrm{DP}^2`, since DR : DC = DV : DP turns 2DC² into 2DP², and the next fraction
  2DP²×QB/(CK×CP) needs it. If the reviewer prefers the page as it is, drop `^2` and make the
  comment "As printed".
- **PDF 263, first line (Cor. 5 of Prop. IV)**: "from the length of the tangent / L there is
  given": the line begins with "L" alone, set in by about the width of an italic r, and
  the tangent of Prop. IV is "rL". Written `r\mathrm{L}` with a comment. Same alternative as above.

## Faint or broken marks kept at their sensible reading (commented in the source)

PDF 258: "beginning" (broken n's), "equal" (broken l), "repeated" (broken e), full stop after
"are equal" not printed (sentence-wide space before "Therefore"). PDF 259: "respectively"
(broken e); comma after "Al" broken to look like a full stop. PDF 260: "be", "the"
(broken letters), "hyperbola" (broken p). PDF 261: "point" (broken o); comma after "that
is" looks like a full stop; "geometrical" (broken l); "motion" (m not printed);
"to" (broken t). PDF 262: "And" (n looks like h); a short stroke after DV²/Vr taken for a
mark of the rule; "both" (broken b); comma after "the motion" shows as a low dot. PDF 263:
"velocity", "augmented" (twice), "that", "by", "bodies", "whatsoever", "difference"
(broken or blotted letters). PDF 264: "quantity" (broken n).

## Judgments

- Unnumbered "Cor." (Prop. I, PDF 257) and "Corol." (Prop. II, PDF 258) are `corollary`
  blocks with ids `ch17-proposition-1-corollary`, `ch17-proposition-2-corollary`. The whole
  corollary text, with its reasoning, is in the statement, as in ch16.
- The printed labels differ: "Cor." on PDF 257, 261-263; "Corol." on PDF 258-260. Kept in
  the Original comments.
- "latus rectum" is `<foreign xml:lang="la">` at every use, as ch16 does; the page sets it in
  roman. "vis insita" (upright inside the italic statement of Prop. II) and "in infinitum"
  (italic) are `foreign` too.
- The figures are placed before the block they stand beside. Figure 5 (top of PDF 262,
  beside the end of Cor. 3) comes after Cor. 3. Figure 6 is the Prop. IV diagram printed
  again beside Cor. 4, and is kept as a separate figure.
- "Lem. 1, Book II" (PDF 258, 259), "Prop. II, Book II" and "Prop. III, Book II" (PDF 261)
  are `xref`s with the printed words as custom text.
- References outside the entry: Law I (PDF 259), Laws Cor. 2 (PDF 261) and Laws II and III
  (PDF 264) point to ch2. "Corol. 3, Lem. VII and VIII, Book I" (PDF 259) points to ch3
  (probably Cor. 3 of each lemma). "Prop. 1, Book I" (PDF 258) is as above.

## Renumbered divisions

None.

## Conventions to add

- Fractions built up inside a line of text (as on PDF 260-263) are inline `m` with `\frac`,
  not displays, because the page does not set them on a line of their own.
- A product of point labels is written `\mathrm{DR} \times \mathrm{AB}`, and a long dash between
  such terms is a minus.
