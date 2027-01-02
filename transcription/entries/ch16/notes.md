# Notes: ch16, Section XIV (printed pp. 243-248, PDF 249-254)

## What was done

- Read each page image (PDF 249-254) beside `./scan pagetext`, and checked every paragraph on zooms (about 280 dpi), with 600-dpi zooms for the italic labels and doubtful marks. The prose comes from the OCR, corrected against the image; the few formulas were read from the zooms.
- Wrote `source/entries/ch16.ptx`: starts at "SECTION XIV." on PDF 249, below the end of ch15's Scholium, and runs to the end of the Scholium on PDF 254 (Book II begins on PDF 255). Markup follows ch15: `proposition` titled "Theorem XLVIII", "Problem XLVII" and so on; `paragraphs` for Case 1 and Case 2; `corollary` for each Cor.; `remark` titled Scholium (conventions.md); the demonstrations are plain paragraphs ending "Q.E.D." / "Q.E.I." / "Q.E.F.".
- Cropped 8 figures (`assets/ch16-figure-1` ... `-8`; boxes in manifest.md), each with an empty caption (none is printed) and a description. Figure 5 is inside the first Scholium, after its paragraph (the page sets it in the middle of the paragraph, between "or any" and "kind of wedge").
- `./scan validate`: clean, and every reference has its target.
- Nothing was left out, so there is no left-out.yml.

## Counts

Propositions 5 (XCIV-XCVIII), Cases 2, corollaries 2, scholia 2, figures 8, displays 0. No formula on these pages is set on its own line (checked page by page).

## References

- Cor. 2 of the Laws of Motion (PDF 250): `<!-- XREF: ch2, Corollary II -->`, as ch15 wrote it.
- "Cor. 2, Prop. XCVII" and "Cor. 2, Prop XCVII" (PDF 254): xrefs to `ch16-proposition-97-corollary-2`.
- Cartesius's "Optics and Geometry" (PDF 253, Cor. 1 of Prop. XCVII): printed in roman, marked `<pubtitle>Optics</pubtitle>` and `<pubtitle>Geometry</pubtitle>` under the rule for cited works. A reviewer may prefer plain words, since the page does not set them as titles.

## What looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 252, Scholium: the ray "fnunf" (clear u on a 600-dpi zoom), while its arc is "nvn". The other rays repeat their arcs' letters (gowog/owo, emtme/mtm, dlsld/lsl), so "fnvnf" is probably meant.
- PDF 253, Prop. XCVII: no full stop after "emergence" before "Therefore" (600-dpi zoom).
- PDF 254: "Prop XCVII" without its full stop (the second citation).
- PDF 251, first line: "&c," without the abbreviation's full stop.

## Faint or broken marks, kept at their sensible reading (comment in the source)

- PDF 250: "LO" with a faint L; the exponent of ML² faint ("ML '"); "ML" with a broken L; "of" with a faint o; the D of Q.E.D. blotted; "AabB" with the bowl of the italic b broken, so that it looks like an h (the pattern BbcC and the planes Aa, Bb settle it); "incidence" with "de" broken.
- PDF 251: "along" with a broken n.
- PDF 252: "rays of light": the o of "of" has not printed; "following": the n has not printed; "biyb": the dot of the i is faint.
- PDF 254: a speck over the A of "AG".

## Judgments for the reviewer

- Title: kept as printed, without its final full stop. The placeholder already had it.
- PDF 249, Case 1: "the curve HI (by what Galileo has demonstrated) be a parabola": "be" is printed (the OCR read "he"), kept though the sentence has no "will". Also "let fall the perpendicular LO, MO, OR will be equal", kept as printed.
- Minus signs printed as long dashes (M — N, PH — PD — FB, CE — FS, ML²— LI²) are written as `-` in mathematics.
- Point labels mixing capitals and lowercase italic letters (Aa, Bb, AabB, DdeE, QRq, Id, dK, Tv, vH, Rd, AsB) are written like ch15's `\mathrm{LG}l`: the capitals upright, the lowercase italic. Labels of capitals only stay plain text, as in ch15. Rays and arcs of the Scholium (gowog, owo, ckzc, ...) are italic math.
- Italic names (Galileo, Snellius, Des Cartes, Jupiter's, Grimaldus, Cartesius) are `<em>`, as ch14/ch15 did for Galileo and Archimedes.
- Latin in English text marked `<foreign xml:lang="la">`: "in infinitum" (twice), "è contra" (the accent is a grave, 600-dpi zoom), and "latus rectum" (twice, PDF 250; printed in roman). The last is a technical term a reviewer may prefer unmarked.
- "sphærical" (PDF 254, three times) is printed with æ and kept. "object" is broken at a line end both times ("ob-ject glasses"). The entry never prints it whole, so it is written as one word, "object glasses", without a hyphen.
- No `term`: the entry defines no terms.
- Figures 2, 3 and 7 sit beside the text of a Case, a demonstration or a corollary. They are placed before that block, as ch15 did.

## Renumbered divisions

None.

## Conventions to add

- Mixed point labels (a capital with lowercase italic letters, "Aa", "DdeE") in math as `\mathrm{A}a`, `\mathrm{D}de\mathrm{E}` (ch15's practice, not yet in conventions.md).
- Whether "latus rectum" counts as a Latin phrase for `<foreign>`.
