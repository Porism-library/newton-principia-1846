# Notes: ch23 (Book II, Section VII), PDF 329–362

## What was done

- Pass 1: read the OCR text of PDF 329–362 and every page image; manifest in `manifest.md`.
- Pass 2: wrote `source/entries/ch23.ptx` page by page. I took the prose from the OCR and checked it against the page images. Every fraction, number and formula was read on zooms (300–800 dpi). I cropped 11 figure images (`assets/ch23-figure-1` … `-11`) and wrote a description for each. I transcribed four tables.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- The section begins at the head of PDF 329 and ends on PDF 362 above "SECTION VIII." Nothing on these pages belongs to neither neighbour, so there is no `left-out.yml`. The sideways text that the OCR reports on PDF 330 and 358 is only the OCR's misreading of the top of those pages. It is ordinary text of this entry and is transcribed where it stands.
- I left out the running heads, page numbers and the signature marks "22" (PDF 343) and "23" (PDF 359).

## Structure

- Propositions follow ch22: `proposition` with the printed "Theorem n" / "Problem n" as `title`, and the proof as plain paragraphs after it. The Cases are titled `paragraphs`, the Cor.s are `corollary` and the lemmas are `lemma`. Each scholium is a `remark` titled "Scholium", as the conventions require.
- **Judgment (PDF 353–362):** the long Scholium to Prop. XL holds Exper. 1–14. A `remark` cannot hold `paragraphs`, so each run-in head "Exper. n." stays as the first words of its paragraph, and that paragraph carries an `xml:id` (ch23-proposition-40-experiment-n). Three tables (PDF 358, 359, 360) sit inside this remark. The scholium runs to the end of the section, since there is no heading before "SECTION VIII."
- There are no displayed formulas in this section: every formula is set in the line. I counted the displays on each page and found none.
- Term: "are said to be <term>moved among themselves with like motions and in proportional times</term>" (PDF 329). No other definition found.

## Looks wrong in the original (kept as printed, each with an "As printed" comment)

- PDF 330: "if those centres are at rest but if they are moved" has no punctuation after "rest".
- PDF 332: "approach to equality so that" has no punctuation after "equality".
- PDF 336: "may be thus expounded Let AB" has no full stop.
- PDF 344: "uninformly" in the statement of Prop. XXXVII.
- PDF 345: **"the circle FQ"** where the little circle is PQ everywhere else. At 800 dpi the letter looks like F, but it may be a P whose bowl did not print. This is for a reviewer: it changes the sense.
- PDF 356: "29½ 30, 30½ 31" (Exper. 7) and "17¾ 18" (Exper. 10) have no comma after the fraction. "about the time of 52 oscillations" (Exper. 8) has no full stop.
- PDF 357: "after several oscillations Besides" and "bodies falling in water / It remains" have no full stops.
- The decimal separators are mixed in the tables: points where the page prints points (PDF 352: 0.4545405F, 0.7196609F, 4.6186570F, 8.6137964F, 0.36F; PDF 358: 0.75 for the last mercury globe; PDF 359: 5.1 inches; PDF 360: 5.3). Each is recorded in the comment before its table.
- Also worth a look, not marked in the file: PDF 352, the 8G row of the velocity column reads 99999980, while 10⁸·tanh 8 = 99999977. The other rows I checked (5G, 6G, 7G, 9G, 10G, 0,001G, 0,01G) agree. The figure is printed clearly.

## Faint or broken marks kept at their sensible reading (comment in the file; no question raised)

- Several commas whose tails did not print and which show as full stops: PDF 335 "cylinder,"; 338 "horizon,"; 343 "EF, or"; 347 "possible, so"; 348 "possible, is"; 351 "globe, F"; 357 "45, describing"; 358 "pin, a pendulum"; 359 "24″, and"; 360 "rightly, within"; 361 "greater, because"; 362 "quicksilver, in".
- Marks lost at the right margin: full stop after "before" (PDF 338), after "Cor" (PDF 348) and after "Prop" (PDF 351).
- Broken letters: "in" (329, "ir"), "to" (333, "tc"), "hot" (337, "hct"), "parallel", "down" (337), "Galileo's" (338), "figure" (334), "the" (348).
- PDF 354: the last figures of 2,16789 and 12,808, and the fraction 5 1/16, are partly cut off at the right margin. 2,16789 = 8/3 × 0,81296, and 12,808 agrees with 193⅓ × 5 1/16 / 76 5/12.
- PDF 330: "Cor. 1 and 8, Prop. IV., Book 1". The 8 is worn and looks like an S; Cor. 8 of Prop. IV is the one on similar figures. "Book 1" is printed with a figure 1, and I kept it.

## Judgments a reviewer should check

- PDF 336, 361 and elsewhere: "cæteris paribus". At the resolution of the scan, the italic ligature could be æ or œ. I chose æ to match ch22 and the roman "æquo" on PDF 342.
- PDF 357: "15 5/9 oscillations" and "46 oscillations and 5/9": both fractions read 5/9 at 700 dpi (not 5/8). PDF 354: "15 feet and ⅓" reads ⅓ at 800 dpi.
- PDF 353: 156 13/38 and 79 13/38: the 8 of the second denominator is blotted (13/38 agrees with 156 13/38 − 77).
- The table heads on PDF 358, 359 and 360 are badly printed ("Diam ters", "all ng", "heory", "bla ders"). I gave them at their sensible reading and described the damage in the comment before each table.
- The tables split feet and inches into spaced columns under one head. I kept each printed pair ("230 9", "+ 0 7") in one cell, in the order printed.
- The time marks ″ ‴ ⁗ are typed as Unicode characters in text, and as `''` in mathematics after a fraction (e.g. 14¾″).
- "Galileo's", "English", "troy", "St. Paul's", "London", "June", "July" and "Desaguliers" are italic on the page and marked `em`. "Anno", "in vacuo", "in infinitum", "ex æquo perturbatè", "in equilibrio" (roman on the page), "Lemmata" and "cæteris paribus" are marked `foreign xml:lang="la"`.

## Cross-references

- Inside the entry: every reference to a proposition, lemma, corollary, case or scholium of this section is an `xref`.
- The two mentions of the General Scholium of Section VI (PDF 360) are `xref`s to `ch22-scholium-general`.
- References to other entries, as comments: Law I, Law III, Corollary II and Corollary V of the Laws (ch2); Prop. IV Cor. 1 and 8 of Book I (ch4); Prop. V Cor. 1 and 3 and Prop. IX of Book II (ch18); Prop. XIX of Book II (ch21).

## Renumbered divisions

None.

## Conventions to add

- The time marks ″ (seconds), ‴ (thirds), ⁗ (fourths) are typed as Unicode characters in prose and tables, and as `''` after a fraction in mathematics.
- In a table of mixed decimal signs, keep each number's sign as printed and say so in the comment before the table.
- The run-in heads "Exper. n." inside a Scholium stay as words at the start of the paragraph, which carries the `xml:id`, because a `remark` cannot hold `paragraphs`.
