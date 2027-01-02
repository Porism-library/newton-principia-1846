# Notes: ch15, Section XIII (printed pp. 233-243, PDF 239-249)

## What was done

- Read every page image (PDF 239-249) beside `./scan pagetext`, and zoomed each paragraph with mathematics, each italic statement and each doubtful word. The prose comes from the OCR, checked against the image; every formula was read from zooms (300-500 dpi).
- Wrote `source/entries/ch15.ptx`: the section heading as the title, then Props. LXXXV-XCIII with their corollaries, the two Cases of Prop. XCIII, and the closing Scholium. It stops before "SECTION XIV." on PDF 249. Markup follows ch14: `proposition` titled "Theorem XLII", "Problem XLIV", and so on; `corollary` for each Cor.; `paragraphs` for the Cases; `remark` titled Scholium (conventions.md); the demonstrations are plain paragraphs ending "Q.E.D." / "Q.E.I.".
- Cropped the 8 figures (`assets/ch15-figure-1` ... `-8`), each with an empty caption (none is printed) and a description.
- `./scan validate`: clean, and every reference has its target.
- Nothing was left out, so there is no left-out.yml: the pages hold only this entry and its neighbours ch14 (PDF 239 top) and ch16 (PDF 249 bottom).

## Counts

Propositions 9, corollaries 13, Cases 2 (paragraphs), scholium 1, figures 8, displays 0. Every formula on these pages is set within the line, and none on its own line. I checked this page by page.

## References

- To ch14 (its file holds the targets, so these are `xref`s): Prop. LXXIV, Prop. LXX, Problem XLI (= Prop. LXXXI), its second and third Examples, Theorem XLI (= Prop. LXXXII), Cor. 3, Prop. LXXII, Prop. LXXX, LXXXI.
- To entries not yet transcribed (XREF comments): Cor. 2 of the Laws (ch2, Corollary II; twice, PDF 242 and 248, worded like ch14's comment), Prop. XXXIX (ch9, PDF 248), "the third Problem" (ch4, probably Prop. VIII, Problem III, PDF 248).
- Inside the entry: xrefs to Prop. XC, Cor. 1 and Cor. 3 of Prop. XC, Prop. XCI, Case 1, "the second Corollary" (Cor. 2 of Prop. XCIII), and "the foregoing Proposition" (Prop. LXXXVIII).

## What looks wrong in the original (kept as printed)

- PDF 245, Prop. XCI Cor. 2: "spheriod" for "spheroid" (clear on the zoom).
- PDF 246, Prop. XCI Cor. 3: the spheroid "AGOF" (PDF 245) is called "AGOD" at the end.
- PDF 244, Prop. XC Cor. 1: no full stop after the last fraction AH/PH.

## Faint or broken marks, kept at their sensible reading (comment in the source)

- PDF 240: "the" blotted ("exhibited in the second"); "adding" with broken dd.
- PDF 242: "under" with a broken n.
- PDF 243: statement of Prop. XC: "several" (damaged v that looks like r) and "centripetal" (the final l has not printed and left a gap). I read both as damaged type, not misprints; a reviewer may prefer to call "centripeta" a misprint. Also "curve" and "erect" with broken letters, and "AE" with a blotted E.
- PDF 244, Cor. 2 of Prop. XC: a faint mark after 1/Dⁿ, read as a comma.
- PDF 247: "GL" with a broken L ("parallel to GL"); the faint n in the exponents of CH^{n-2} (second time) and CI^{n-2}; "the" broken in "Let the corpuscle"; "planes" with a broken n.
- PDF 248: "curve" (v looks like r); a short vertical stroke between the vinculum of A + O and its exponent m/n, and a stray apostrophe-like mark after "m − 2n" in the exponent of the last term. Both are treated as specks, not symbols.
- PDF 249: the exponent of 2B⁰ is printed like a degree sign. I read it as a 0, since m = 2 and n = 1 make (m − 2n)/m = 0.

## Judgments for the reviewer

- Title: kept as printed with the æ ("sphærical"), without the final full stop, as ch14 did. The survey's spelling is "spherical".
- Vincula: "A + B × GZ" (PDF 242) and "1 into PE − AD" etc. (PDF 245) carry an overline, written `\overline{...}`. The expressions "AB − PE + PD" on PDF 244 and at the end of Cor. 1 on PDF 245 have no overline on the page, and none was added.
- In Cor. 1 of Prop. XCI (PDF 244-245) the fraction PF/PR is read with R in the denominator (clear on a 450-dpi zoom). R is the top point of the circle RFS in the figure.
- In the Scholium, "m being = 0 − 1" (PDF 249) is transcribed as printed.
- "2A⁻³" (PDF 249): the minus stands at the height of the exponent, so it is read as part of the exponent.
- Exponents such as n − 1 and n − 2 on PDF 244 and 247 are set with n and the figure raised and the minus sign on the line. They are written as ordinary exponents `^{n-1}`, as ch14 did.
- Capital letters standing for quantities (A, B, O in Prop. LXXXVII Cor. 1, Prop. LXXXVIII, the Scholium) are upright in print and written `\mathrm{A}` in mathematics, following the conventions' rule for capitals.
- Galileo (PDF 249) is in italic, marked `<em>` like ch14's *Archimedes*.
- No `term`: the entry defines no terms.

## Renumbered divisions

None.

## Conventions to add

- A vinculum over a sum or difference (Ā + B̄ × GZ, 1 into P̄Ē − ĀD̄) is written `\overline{...}` around the terms it covers, with a following exponent attached to the overline (`\overline{\mathrm{A}+\mathrm{O}}^{\frac{m}{n}}`).
