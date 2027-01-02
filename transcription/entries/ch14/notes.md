# Notes: ch14 (Book I, Section XII, "Of the attractive forces of sphærical bodies")

Printed pp. 218-233, PDF 224-239. From the heading "SECTION XII." on PDF 224 to the end of
the Scholium on PDF 239, above "SECTION XIII." (ch15). Nothing was left out on the shared
pages other than the neighbours' text, so there is no left-out.yml.

## What was done

- Pass 1: read every page image with `./scan pagetext`; manifest in `manifest.md`.
- Pass 2: prose from the OCR checked against the page images; every formula read from
  zooms (300-900 dpi where dense: PDF 225, 233-238). 15 propositions (LXX-LXXXIV), Lemma
  XXIX, 24 corollaries, 6 cases, 3 examples, 3 scholia, 17 figures.
- Pass 3: `./scan validate` is clean; every reference has its target.

## Markup choices

- Propositions are `proposition` with the printed "Theorem XXX" / "Problem XLI" as title,
  as in ch12. Lemma XXIX is a `lemma` with no title. No "Proof" is printed, so the
  demonstrations are plain paragraphs.
- The six Cases of Prop. LXXVII (PDF 230-231) are `paragraphs` titled "Case 1" ... "Case 6"
  (ids `ch14-proposition-77-case-N`); the Examples of Prop. LXXXI are `example`, as in ch11.
- Capital point labels in prose are plain text, as in ch12; lowercase italic labels are
  `<m>`; capitals in mathematics are `\mathrm{}`. In the italic statements the labels are
  printed upright; I wrote them the same way as in the prose (lowercase as `<m>`).
- Title kept as printed, with æ: "Of the attractive forces of sphærical bodies"
  (job.yml has "spherical"). The text prints "sphærical" throughout; kept.
- "&c." (PDF 228, 229) is written `&amp;c.` (PreTeXt has no ampersand element here).
- Inline fractions stay inline: every formula in the entry except one is set in the line of
  text. The one display is the three areas of Example 3 (PDF 236), each set on its own line
  in a column beside the figure: one `md` with three `mrow`s, "into" and "and" as `\text`.
- The old vinculum over a difference (PDF 236: "into 1/√LA − 1/√LB" with a bar over the
  whole) is `\overline{...}`.
- Terms: in the first Scholium (PDF 227), "By the superficies ... I do not mean ... but orbs
  ..." and "by the points ... are to be understood equal particles" are marked
  `<term>superficies</term>` and `<term>points</term>`. A reviewer may judge these
  explanations, not definitions.
- Cited works: "Elem." (Euclid, PDF 234, 235) and "Sphere and Cylinder" (Archimedes,
  PDF 233, printed roman: "his Book of the Sphere and Cylinder") are `pubtitle`.
- The reader's pencil mark beside Cor. 3 of Prop. LXXVI (PDF 229) is not transcribed.

## Cross-references to other entries (XREF comments)

- Cor. 3, Lem. VII → ch3 (PDF 224, 225, 232); Lem. VIII → ch3 (PDF 232).
- Cor. 2, of the Laws → ch2, Corollary II (PDF 225, 230); Law III → ch2 (PDF 228).
- Cor. 3, Prop. IV → ch4 (PDF 226); Prop. X → ch4 (PDF 231); Prop. LXIV → ch13 (PDF 231).
- "Prop. XII, Book II, Elem." and "Prop. VI, Book II, Elem." are Euclid, outside the book
  (only `pubtitle`).

## Renumbered divisions

None. (Cases keep their printed numbers in their titles; PreTeXt numbers the propositions,
lemma and corollaries 14.x as usual for this book.)

## What looks wrong in the original (kept as printed, with "As printed" comments)

- PDF 224 (p. 218), Prop. LXX: "the distances HP LP", no comma (at a line end).
- PDF 225 (p. 219): "(by Cor. 3, Lem VII)", no full stop after "Lem"; the proof ends
  "Q.E.D" with no full stop.
- PDF 232 (p. 226), Lemma XXIX: "evanscent" for "evanescent" (confirmed at 600 dpi).
- PDF 234 (p. 228), Cor. 3 of Prop. LXXX: "attraeted": the letter after "attra" has the bar
  of an e (compared with the c of "corpuscle" on the same line, which has none).
- PDF 235 (p. 229): "the rectangle PSI, Therefore": a comma where a full stop is expected.
- PDF 235 (p. 229), Example 1: "leaves the area SL × AE", where AB is meant (the area
  SL × AB two lines below). At 600 dpi the letter has the flat arms of an E; it might be a B
  with broken bowls. **Changes the mathematics; for the reviewer.**
- PDF 236 (p. 230), Example 2: "into th length AB" ("the" without its e, at a line end);
  "the perpendiculars Ll Aa Ss, Bb" (no commas after Ll and Aa); "hyberbolic area".
- PDF 236 (p. 230), Example 3: "then √(2PS + LD) for PE": the page clearly prints a plus
  sign under the radical; PE = √(2PS × LD) is meant ("2PS × LD for PE²" in Examples 1 and
  2). **Changes the mathematics; for the reviewer.**
- PDF 237 (p. 231): "reciprocally as PS³ × PI Q.E.I.", no full stop before Q.E.I.

## Faint or broken marks read at their sensible reading (comments in the source)

- PDF 228 and PDF 231: "on all sides", "at all given distances": the second l is broken
  or faint and looks like i.
- PDF 230: "S its centre; P a corpuscle": the mark after "centre" is a faint low dot; read
  as a semicolon like the rest of the list.
- PDF 231: the full stop after "Case 6" and the first full stop of the last "Q.E.D." are
  faint.
- PDF 232: "the like triangles DTE, dTe, DES": a small apostrophe-like mark stands between
  the d and the T of "dTe"; read as a speck or part of the italic d.
- PDF 233: "superficies" with broken fi; "as P, is placed" in Prop. LXXX, whose P has a
  broken bowl and looks like F.
- PDF 235: "Making Ll and LB asymptotes, describe": the mark looks like a full stop; read
  as a comma since the sentence runs on in lower case. The fraction ALB/LD in "the third
  part" has a broken bar, with no minus sign before it.
- PDF 236: "the hyperbolic curve ab" (letters broken); in Example 2 the denominator of the
  first ½ (before SI) is blotted; read as 2 (the same ½SI follows).
- PDF 238: PF^{n−1} is set with n and 1 raised and the minus on the line; written
  `\mathrm{PF}^{n-1}`. A blot between "centripetal" and "forces".

## Radicals

- PDF 236, Example 3: √2SI is printed without a vinculum; it covers 2SI, as the algebra
  requires (DN = DE² × PS × 2AS³ / PE⁵ with PE² = 2PS × LD and AS² = PS × SI). The
  radicals √LD, √LD³, √LA, √LB, √LA³, √LB³ cover the one symbol after them.

## Figures

17 crops, `assets/ch14-figure-1` ... `-17` (PDF 224, 225 ×2, 226, 228, 230, 231, 232, 233,
234, 235 ×2, 236 ×2, 237, 238, 239). The survey lists one diagram on PDF 236; there are
two (the hyperbola of Example 2's construction and the sphere beside Example 3's areas).
The two diagrams side by side on PDF 225 are separate figures (2, 3), as ch12 did. Figures
set inside an example's text are placed after that example. Some crops keep a hairline of
a neighbouring letter at an edge (figures 6, 7, 15, 17), where the text stands close to the
drawing.

## Conventions to add

- "&c." is written `&amp;c.`.
- Cases of a proposition ("Case 1.", small capitals) are `paragraphs` titled "Case N".
- A vinculum over a group in the old style is `\overline{}`.
- Lowercase point labels set upright inside an italic statement are written `<m>` like
  the italic ones in the prose.
