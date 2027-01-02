# Notes: ch18 (Book II, Section II), PDF 264-284

## What was done

- Read the job, the skill (SKILL.md, scans.md, pitfalls.md, block-classes.md), the book's
  conventions.md, and ch17 (the finished Section I), whose markup this entry follows:
  `proposition` titled "Theorem n"/"Problem n", `corollary` with the whole text in the
  statement, "Case n." as `paragraphs`, Scholium as a `remark`, unnumbered diagrams as
  untitled `figure`s with a `description`.
- Pass 1: OCR of all 21 pages, each page image, then zooms of every paragraph holding
  mathematics (300-600 dpi where dense). Manifest in `manifest.md`.
- Pass 2: `source/entries/ch18.ptx`, from the heading on PDF 264 to the last words on
  PDF 284 ("through which the projectile will pass."). The text above the heading on PDF 264
  is the end of ch17's Scholium and is left to ch17, so no `left-out.yml` is needed. A page
  comment stands at each printed page from 259 to 278; page 258 is noted at the top.
- 18 figures cropped (`assets/ch18-figure-1` ... `-18`), each box checked on a 150-dpi
  preview zoom. None is redrawn.
- Pass 3: `./scan validate`: clean, every reference has a target.

## Counts

- Propositions 6 (V-X), lemma 1 (II), corollaries 25, examples 4, remarks (Scholia) 2,
  `paragraphs` (Cases) 8, figures 18, Rules 8 (as `p` with ids).
- Displays: none on any page. Every formula, even the large ones on PDF 279-281, is set
  within a line of text, so all are `<m>`.

## Could not settle / for the reviewer (with PDF pages)

1. PDF 271: "iC" in "the absolute forces AC, iC, kC, lC": the C has a blot inside and
   looks like a G. Transcribed as iC (the same list a line below prints iC), with a comment.
2. PDF 280: in the density formula of Example 4 the e under "2dnbb" is worn and looks like
   an epsilon; the same expression a line below has a plain italic e. Transcribed e.
3. PDF 275: the first root "o√(1 + QQ)" has its radical bar printed low, at the height of the
   fraction bar next to it, so it looks like a fraction with an empty numerator.
   Transcribed `o\sqrt{1+QQ}`, with a comment.
4. PDF 281: in the power of HT/AC the fraction bar between HT and AC has not printed.
   Transcribed as a fraction, with a comment.
5. PDF 269: in "½aA — ½." the exponent "−½" is printed on the line, not raised.
   Transcribed as an exponent.

## Looks wrong in the original (kept as printed, with a comment)

- PDF 265: no comma after "the line Kk" at the end of the line.
- PDF 276: no comma after "meet any ordinate AF in T" before the fraction HT/AC.
- PDF 276: no full stop after the fraction S/(R√(1+QQ)) before "Q.E.I." (end of line).
- PDF 283: no comma after "the asymptotes AK, KF" (a speck between "AK," and "KF").
- PDF 284: no full stop after "the right line AK" at the end of the paragraph.
- PDF 280: the numerators "+ nn + n" and "+ n³ + 3nn + 2n" in the series for GD begin with
  a "+" sign. This is as printed, and no comment was added since it is harmless.
- PDF 265: "Cor 2." is printed with no full stop after "Cor" (noted in the Original comment).

Faint or broken marks kept at their sensible reading, each with a comment: broken commas
that look like full stops (PDF 265, 267, 279, 281, 284), the comma with a speck above it on
PDF 264, missing full stops after "&c" (265), after "AB" (265) and after "Q.E.D" (268),
and broken letters in "any", "resistance", "Hudden's", "are", "commodiously", "points",
"length", "parabolas", "ABnk", "L", "to".

## Judgments

- Figures are placed where their text begins, inside the `example` or `remark` that
  holds them (validation accepts this). Figure 8 stands between two paragraphs of
  Example 1. Figures 15 and 16 are printed side by side across the page within Rule 7 and
  follow its paragraph.
- Rules 1-8 of the second Scholium are printed as run-in small-capital heads inside the
  Scholium. They stay there as paragraphs beginning "Rule n.", each with an id, so that
  "by Rule 6" and "by Rule 4" can be `xref`s. The conventions put everything up to the next
  printed heading inside the Scholium, and there is no such heading before the end.
- Proposition X's four Examples are `example` blocks holding their paragraphs directly.
  The first paragraph of each is the printed statement ("Let the line ... to find the
  density ...").
- Terms: genitum (Latin, `foreign` inside `term`), moments, motions, mutations, fluxions,
  co-efficient (PDF 267-268); first term, second, third, fourth (PDF 276).
- Latin in `foreign xml:lang="la"`: vice versa, cæteris paribus, genitum, de Maximis &
  Minimis, ex æquo, in infinitum, ad infinitum, in vacuo, latus rectum. "lineola" and
  "lineolæ" are left plain, as Motte's English technical word, printed in roman.
- In the Scholium after Lemma II the letter to Collins is quoted in italic (`em`). The words
  the page sets upright inside it ("Hudden's", "de Maximis & Minimis)") are left out of the
  `em`.
- In the statement of Lemma II "genitum" is printed upright in the italic text. It is a
  `foreign` there, with a comment.
- A radical printed short before a fraction covers the fraction (conventions), PDF 275
  √((R+3So)/R), 281 √(GT²/GV) and √(AH²/AI).

## References

- PDF 270 "Law II": `<!-- XREF: ch2, Law II -->`.
- PDF 272 "Cor. 1, Lem. II, of this Book": xref ch18-lemma-2-corollary-1.
- PDF 273 "Corol. 2 and 3, Theor. VI, of this Book": xrefs to ch18-proposition-8-corollary-2
  and -3 (Theorem VI is Proposition VIII).
- PDF 270 "the preceding Lemma": xref ch18-lemma-2. PDF 268/269 "Case 1", "Case 3": xrefs.
- PDF 280 "Cor. 1": xref ch18-proposition-10-corollary-1. PDF 283 "Rule 6", "Rule 4": xrefs.

## Renumbered divisions

None.

## Conventions to add

- Negative and compound exponents: "A — ¹", "A — ½", "Aⁿ + ¹" (the sign or the added
  figure printed at or near the line after the letter) are written `A^{-1}`,
  `A^{-\frac{1}{2}}`, `A^{n+1}`.
- The vinculum (a bar over a sum used as a bracket) is `\overline{a - o}`. The power
  notation "vinculum with an upright stroke and index" is `\overline{\mathrm{A} - \mathrm{O}}|^{n}`,
  and over a fraction it is `\left.\overline{\frac{\mathrm{AC}}{\mathrm{HT}}}\right|^{n-1}`.
- Run-in "Rule n." heads inside a Scholium are paragraphs with an id beginning "Rule n.".
- "Example n." after a proposition is an `example` holding its paragraphs directly.
