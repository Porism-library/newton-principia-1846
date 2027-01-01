# Notes: ch11 (Book I, Section IX), PDF 178-188

## What was done
- Read every page image (PDF 178-188) with `./scan pagetext`; all mathematics read from zooms (300-600 dpi).
- Transcribed the whole section from the heading "SECTION IX." (PDF 178) to just before "SECTION X."
  (PDF 188): Props. XLIII-XLV, Cor. 1-6 of XLIV, Examples 1-3 and Cor. 1-2 of XLV, the closing paragraph.
- Cropped the four diagrams (`assets/ch11-figure-1..4`) and checked each crop.
- `./scan validate`: clean; every reference has its target.
- Nothing left out on the shared pages: the top of PDF 178 is ch10 and the foot of PDF 188 is ch12, so
  there is no `left-out.yml`.

## Markup choices
- The same layout as ch10: `proposition` with the Theorem/Problem numeral as `title`, `corollary` for "Cor. n.",
  `example` for "Example 1." / "Exam. 2." / "Exam. 3.", and demonstrations as plain paragraphs.
- Figures are placed just before the paragraph or corollary they stand beside. Widths are the crop's share of
  the 311-pt text block.
- Displays: only one. On PDF 185 the series of Example 3 fills a whole line and runs on to the next, with
  A³ printed under each part. It is an `md` of two `mrow`s, each a fraction over A³, as the page sets it.
  Every other formula in the section is set inside a line of text and is an `m`. Count: PDF 178-184, 186-188
  have no displays; PDF 185 has 1.
- References: Cor. 3, Prop. XLI → `xref` to `ch10-proposition-41-corollary-3`. References inside this section
  are `xref`s. References still left as XREF comments: Cor. 5, Prop. VI (ch4), Prop. X (ch4), Cor. 2 of the
  Laws of Motion (ch2, Corollary II).

## Looks wrong in the original (kept as printed, each with an "As printed" comment)
- PDF 179: "describe an immovable plane": "in" seems to be missing (compare "describes in an immovable plane" two lines below).
- PDF 179: "of the utmost smallness Let fall": no full stop.
- PDF 180, first line: "vC" (an italic v with no descender) where pC is meant. **Reviewer:** it might be a
  broken p. I kept v, because that is what the glyph shows.
- PDF 181: "we suppose the / the ellipsis": "the" printed twice across the line break.
- PDF 183: "Cor. 3, Prop XLI": no full stop after "Prop".
- PDF 183, Example 1: "as −FFX to 3TTX + 3TXX − X³": no minus before 3TTX.
- PDF 183, Example 1: "as RGG to T²": T³ is needed (with R = T it leads to "GG to TT").
- PDF 184, Example 2: "so FF to nTⁿ⁻": the exponent lacks its 1.
- PDF 185, Example 2: "reciprocally as A 11/4": the exponent is printed full size on the line, not raised.
- PDF 185, Example 3: in the series, no sign between mbXT^(m−1) and ncXT^(n−1) (the comparison that follows has −ncT^(n−1)).
- PDF 185, Example 3: "to mbT^(n−1) + ncT^(n−1)": mbT^(m−1) is meant.
- PDF 188: "b will be equal to 1. m equal to 1": a full stop where a comma is meant.
- PDF 188: "45 min., 44 sec , and": no full stop after "sec".
- PDF 188: "twice as swift": the sentence has no closing full stop.

## Faint or broken marks, read at their sensible reading (comment at each place)
PDF 178 speck after "In"; PDF 179 broken "figure", "that", "quiescent", "by which", "point", "Q.E.F.", and
"made to move", "is" in the statement of Prop. XLIV; PDF 180 "But", "mn", "mr, and"; PDF 181 "orbit"
(the o looks like c); PDF 184 "deg." after 180/√3 and the n in −nT^(n−1); PDF 185 the m of the exponent
of mbXT^(m−1); PDF 188 "performed".

## Judgments for the reviewer
- PDF 185, Example 3 series: after "(mm−m)/2" comes a short rule at the height of the fraction bar, just before b.
  I read it as the bar run long, not as a minus sign (the comparison that follows has "+ (mm−m)/2 bXT^(m−2)").
- PDF 185, Example 3: I took the split series to be a display (see above).
- PDF 181: figure 3 repeats the diagram of PDF 179. It is cropped and included again, because the page prints it again.
- Spellings kept as printed: "moveable" in the title, "movable"/"immovable" in the text.

## Conventions to add
- Old vinculum notation with a closing stroke and an exponent, T−X|ⁿ (PDF 184, 185): written
  `\overline{\mathrm{T}-\mathrm{X}}|^{n}`.
- Exponent fractions as printed (A^(1/64−3), A^(2 4/243)): `\mathrm{A}^{\frac{1}{64}-3}`, `\mathrm{A}^{2\frac{4}{243}}`.

## Renumbered divisions
None.
