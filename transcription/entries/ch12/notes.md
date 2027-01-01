# Notes: ch12, Section X (printed pp. 182-194, PDF 188-200)

## What was done

- Read every page image. Took the prose from `./scan pagetext` and checked it against zooms of
  every paragraph, at 300 dpi, and at 450-600 dpi where a mark was in doubt. Read the mathematics
  from zooms only.
- Started at "SECTION X." on PDF 188 and stopped after "Q.E.I." of Prop. LVI on PDF 200, above
  "SECTION XI.". No text on my first or last page belongs to neither neighbour, so there is no
  `left-out.yml`.
- Structure follows ch11: each proposition is a `proposition` whose statement is the italic
  enunciation, titled "Problem N" / "Theorem N", with the printed number in the `Original` comment.
  The demonstration is plain paragraphs after the block, since the book prints no "Proof". Each "Cor."
  is a `corollary`. The Scholium is a `remark` titled "Scholium", as conventions.md says.
- Cropped 12 diagrams (`assets/ch12-figure-1` … `-12`). Each has an empty caption, as printed, and a `description`.
- `./scan validate`: clean; every reference has its target.

## Counts

21 numbered or titled blocks: 11 propositions, 9 corollaries and 1 scholium. 12 figures and 1 display (PDF 196).
I counted the displays page by page: PDF 196 has one, the other pages none. Each formula on PDF 195 is
set inside its line of text, so it is inline.

## Kept as printed (with an "As printed" comment)

- PDF 194, end of the Cor. of Prop. LI: no full stop after "SR or QR".
- PDF 195: no full stop after "√GH × CO × V", though "Whence" starts a new sentence.
- PDF 195, last line of Prop. LII: no full stop after "inversely also", before "Q.E.I.".
- PDF 196, Cor. 1 of Prop. LII: no full stop after "quadrant", before "For".
- PDF 197, Prop. LIII: no full stop after "in the curve STRQ", before "Wherefore".
- PDF 199, Prop. LV: "by Prop. 1" has an arabic figure where the book writes Prop. I elsewhere.
  It points to Prop. I (ch4).
- PDF 199, Prop. LVI: "in the plane BDO". The diagram has no point D, and the projection is said to
  lie in the plane AOP. This may be a misprint (for BLO or AOP?), but I have not settled it. It is
  kept as printed, for the reviewer.

## Faint or broken marks, kept at their sensible reading (each with a comment in the file)

- PDF 189: broken letters in "attracting", "of", "therefore", "ST". "several" in the statement of
  Prop. XLVII looks like "severul" (a worn italic a). After "the point C" stands a faint mark that
  could be a comma or a full stop. I read it as a comma, since the sentence runs on ("as they would do").
- PDF 190: "and" (broken n), "ellipses" (broken), "insisting" (broken i).
- PDF 191: "of" (broken), "will be" (the last word is broken).
- PDF 192: "length" (broken g), "diameter" (broken a). In Cor. 2 of Prop. XLIX, "2CE" has a worn lower
  bar on the E, so it looks like "2CF"; 2CE is the ratio used throughout.
- PDF 197: "motion" (broken o).
- PDF 199: the mark after "velocity" in the statement of Prop. LVI is read as a comma.
- PDF 195: the raised dot after the last √(AR/(AC × V)) is transcribed as a full stop.

## Judgments for the reviewer

- **Title**: the page prints a comma after "superficies"; the placeholder (from the survey) had a
  semicolon. I used the comma (PDF 188). I left the comment before the root element unchanged.
- **Display on PDF 196**: √(AR/AC) stands alone at the left margin, on the line after "as 1 to". I
  think it fell there because the line was full, but the standing rule says a formula on its own line is a display, so it is an
  `md`.
- **Terms**: "cycloid" and "epicycloid" (PDF 190, statement of Prop. XLVIII, "which curvilinear path we
  may call …") and "cycloid without the globe" and "cycloid within the globe" (PDF 192, "we shall name …").
- **Italic personal names** (Christopher Wren, Huygens, PDF 196) are `<em>`, following the rule that
  other italic words are `em`. See "Conventions to add".
- **"è contra"** (PDF 189) is `<foreign xml:lang="la">`.
- **The demonstration shared by Props. XLVIII and XLIX** (PDF 190-192) follows XLIX, as on the page.
  Cor. 1 and Cor. 2 after "The line AP …" are taken as corollaries of Prop. XLIX, because the text
  later cites them as "Cor. 1, Prop. XLIX" and "Cor. 2, Prop. XLIX" (PDF 193, 194).
- **The paragraph "The propositions here demonstrated …"** (PDF 196) stands after Cor. 2 of Prop. LII
  as a plain paragraph, outside the corollary.
- **"(by Case 2)"** (PDF 196): the book prints no "Case 2". It probably means the second part of
  Prop. LII's solution ("Let now any pendulous bodies …"). I left the words plain, with no link.
- **Figures**: the survey lists one diagram on PDF 197 and two on PDF 198. The page shows two on PDF 197
  (Prop. LIII and its Cor. 1) and, on PDF 198, one for Prop. LIV and one for Prop. LV. The two on
  PDF 191 are cropped as separate figures (the wheel outside, for XLVIII, and the wheel inside, for XLIX). The crop of
  figure 9 clips the edge of the label Q slightly; it stays readable. A label stands hard against
  the text column there.

## References

- In this entry (xref): the foregoing Proposition, the former/latter Proposition, Cor. 1 and Cor. 2 of
  Prop. XLIX, and Cor. Prop. L.
- Other entries, by xref (their targets exist): Prop. XLII → `ch10-proposition-42`; Prop. XLI, with its
  2d Cor. → `ch10-proposition-41`, `ch10-proposition-41-corollary-2`; "the third book" → `part-3`.
- Other entries, by XREF comment: Cor. 2 of the Laws of Motion (ch2, Corollary II, three times);
  Cor. 2, Prop. X (ch4); Cor. 2, Prop. XXXVIII (ch9); Prop. XXXVIII (ch9); Prop. XXXIX (ch9);
  Cor. Lem. IV (ch3); Prop. 1 (ch4, Proposition I).

## Renumbered divisions

None.

## Conventions to add

- Personal names set in italic in the prose (Sir *Christopher Wren*, M. *Huygens*): `<em>`, the
  title ("Sir", "M.") outside it. The book should settle this once; plain text would also be defensible.
- Capital point labels alone are plain text; a label with an italic lowercase letter, or an expression
  with an operator, is `<m>` with `\mathrm{}` on the capitals (`<m>\mathrm{ST}t\mathrm{R}</m>`,
  `<m>\mathrm{BV}-\mathrm{VP}</m>`). This is what ch11 does.
- "½BP" and the like: `<m>\frac{1}{2}\mathrm{BP}</m>`.
