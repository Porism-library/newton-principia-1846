# Notes: ch24 (Book II, Section VIII, "Of motion propagated through fluids"), PDF 362–376

## What was done

- Pass 1: read the OCR text of PDF 362–376 and looked at every page image. Manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch24.ptx`. I took the prose from the OCR and checked it against zooms, and read every italic label, Greek letter, fraction and formula on zooms of 300–900 dpi. I cropped 10 figure images (`assets/ch24-figure-1` … `-10`), each with a description.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Limits: the entry begins at "SECTION VIII." on PDF 362 and ends on PDF 376 above "SECTION IX." Everything else on those two pages belongs to ch23 or ch25, so there is no `left-out.yml`. I left out the running heads, the page numbers and the signature mark "24" (PDF 375). The sideways text that the OCR reports on PDF 363 and 376 is its misreading of figure hatching and other marks, not text.

## Structure

- The markup follows ch22/ch23. Each proposition is a `proposition` with "Theorem n" / "Problem n" as its `title`, and its proof is plain paragraphs after it. Cases are titled `paragraphs`, the Cor.s are `corollary`, and the Scholium after Prop. L is a `remark` titled "Scholium" that runs to the end of the section.
- Cor. of Prop. XLI (PDF 362): I took the statement to be the first sentence only ("If any part … behind the obstacle."). "This may be demonstrated also after the following manner …" is a paragraph after the corollary, since it is the corollary's proof.
- Prop. XLVI and XLIX (Problems): the statement is the italic line only. The roman construction after it ("Let a pendulum be constructed …", "Suppose the medium …") is a paragraph after the block.
- **Displays: none.** Every formula is set in the line, including the built-up fractions on PDF 370. I counted on each page: 0 displays, and the file has 0.
- Terms: <term>pulses</term> (PDF 365, "The parts so going … are pulses"), <term>breadth of the waves</term> (PDF 368, "That which I call the breadth of the waves is …"), and <term>physical lineolæ</term> / <term>linear parts of the medium</term> (PDF 369). **Judgment:** the last is "EF, FG physical lineolæ, or linear parts of the medium". I read it as glossing the word, so I marked both names as terms. A reviewer may prefer to treat it as an assignment of labels.
- The page prints two figures twice. The diagram of Prop. XLI is repeated for Prop. XLII (PDF 363), and the circle and strip of Prop. XLVII are repeated on PDF 373. I cropped each printing as its own figure.
- Figure 8 (the strip on PDF 369) is placed before the paragraph that begins on PDF 368, because a figure cannot sit inside that paragraph. It therefore comes before figure 7 in the file. The numbers in the image file names follow the order in which I cropped them.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 362: "it will deflect again on each hand  and this it will do": no punctuation after "hand", only a wide space.
- PDF 363: "into the spaces NO, KL this way and that way": no comma after KL (zoomed at 600 dpi).
- PDF 363: "divided from each other by as any intermediate valleys": "as many" may be meant.
- PDF 369: "acccording", with three c's (zoomed at 600 dpi).
- PDF 371: the statement of Prop. XLVIII ends "to its condensation" with no full stop.

## Faint or broken marks kept at their sensible reading (comment in the file; no question raised)

- Commas whose tails did not print and which show as full stops: PDF 366 "any part, the medium"; PDF 371 "elastic force, all the pulses"; PDF 375 "and, on the other hand".
- Broken or missing letters: "superficies" (363, "sr-"); "corner" (364, "ccrner"); "in" (365, ".n"); "height" (367, "neight": the h has lost its ascender, and it looks like an n at 800 dpi); "ascend" (367); "several" (368, "se eral": the v did not print); "circumference" (369); "ratio", "subduplicate" (371, at the margin); "gravities" (374, "gravitics"); "to" (374, "tc"); "sound" (375, "sourd"); "100" (375); "And", "phænomena" (376).
- Specks that are not text: PDF 362 between "if" and "it"; PDF 364 "and, if"; PDF 373 "produced by the impulse".
- PDF 370: the fraction bar of (HL − KN)/(VV − V × HL − V × KN + HL × KN) is printed in several short pieces. I read it as one bar over the whole denominator.

## Judgments a reviewer should check

- PDF 367 "neight" → "height": kept as a broken letter, not a misprint. At 800 dpi the letter is n-shaped with no ascender. If the reviewer reads it as a wrong sort (n for h), it becomes a misprint.
- Fractions, all read at 800–900 dpi: 6 1/9 and 3 1/18 (PDF 367), 3 1/18 and 183 1/3 (PDF 368), 13 2/3, 39 1/5, 190 3/4 (PDF 374), 979/9 and 10 7/10 (PDF 375). The other numbers on PDF 374–375 (870, 11890, 356700, 29725, 186768, 979, 1088, 1142, 1070) were read on the zooms. 29725 × 12 = 356700 and 979/9 ≈ 109 agree.
- Greek on PDF 369–370: ε is written `\varepsilon` (the printed glyph is the open ε), φ is `\phi`, and γ and Ω as printed. "the places εφ, φγ" (PDF 369): the first ε is small and a little broken, but it has the same shape as the others.
- "Ωφ" is printed twice on PDF 370 ("as Ωφ", "is as Ωφ"), and I kept it both times.
- Notation: capital point labels are plain text in prose and `\mathrm{}` in mathematics. Lowercase italic labels are math italic (`\mathrm{E}e`, `\mathrm{PHS}h`, `\mathrm{P}l`). The long printed minus "—" is `-`.
- "above-mentioned" (PDF 370) is hyphenated at a line end, and the entry has no other instance. I kept the hyphen.
- Italic words: "French", "English", "Paris" and "Sauveur" are `em`. "in infinitum" and "ex æquo" are `foreign xml:lang="la"`. "lineola(æ)" is printed in roman type and left plain.
- "Case" heads: Prop. XLIII prints "Case. 1." with a full stop after "Case", and Prop. XLII prints "Case 3" with no full stop. Each is recorded in the comment before its `paragraphs`. Case 2 of Prop. XLIII is in roman type rather than small capitals.

## Cross-references

- Inside the entry: Prop. XLI, XLII (the "foregoing Proposition" on PDF 365), XLIII, XLIV, XLVI (the "following Proposition" on PDF 367), XLVII, XLVII's Corollary, and XLIX (the "following Problem" on PDF 372 and the "foregoing Proposition" on PDF 374) are all `xref`s.
- To other entries, as `xref`s: third Law → `ch2-law-3`; Case 6, Prop. XIX → `ch21-proposition-19-case-6`; Cor. Prop. LI (Book I) → `ch12-proposition-51-corollary`.
- As a comment only: "Prop. XXXVIII, Book I" (PDF 370) → `<!-- XREF: ch9, Prop. XXXVIII -->`. ch9 is not transcribed yet.

## Renumbered divisions

None.

## Conventions to add

- Lowercase italic labels joined to capital point labels (Ee, PHSh, Pl) are written `\mathrm{E}e`, `\mathrm{PHS}h`, `\mathrm{P}l`. Greek ε in this book is the open form, `\varepsilon`, and φ is `\phi`.
- A figure that the page prints twice (for two propositions) is cropped and included at each place where it is printed.
