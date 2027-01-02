# Notes: ch27, Rules of reasoning in philosophy (printed 384–385, PDF 390–391)

## What was done
- I read the OCR of PDF 390–391 (`./scan pagetext`) against both page images, and zoomed into
  the rule statements and every doubtful mark.
- I wrote `source/entries/ch27.ptx`: the title, page comments, four `principle` blocks
  (ch27-rule-1 … ch27-rule-4) with `<!-- Original: Rule n -->` comments, and the commentary
  as paragraphs after each block.
- `./scan validate`: clean, and every reference has its target.
- The entry takes up both pages completely, from the heading at the top of PDF 390 to the
  foot of PDF 391. ch28 begins on PDF 392. Nothing was left out, so there is no `left-out.yml`.
- There is no mathematics, figure, footnote or cross-reference.

## Judgments for the reviewer
- **Block class** (PDF 390, 391): the rules are `principle`, titled "Rule I" … "Rule IV".
  ch2 sets the Laws of Motion as `axiom` with the title "Law I", in the same pattern. If the
  book should use one class for all such statements, `axiom` would also serve.
- **Term** (PDF 390, last line): "(which we call the *vires inertiæ*)" names a term, so it
  is `<term><foreign xml:lang="la">vires inertiæ</foreign></term>`. The later uses of
  *vis inertiæ*, *vires inertiæ* and *vis insita* on PDF 391 are `foreign` only.
- **Italic names** (PDF 390, Rule II commentary): *Europe* and *America* are printed in
  italic, and are `em`.
- **Hyphenated words at line ends** are joined: simplicity, reflection, motion, mobility,
  impenetrable, impenetrability, demonstrated, another, undivided, separated, observations,
  universally, experiments. Each of these appears unhyphenated elsewhere in the entry, or
  is a common word that is never hyphenated.

## Looks wrong in the original (kept as printed)
- PDF 391, line 29: "their *vis inertiæ*, This is immutable." The page prints a comma (faint,
  at the right margin) where a full stop is meant. I kept the comma and added an
  `<!-- As printed -->` comment.

## Faint or broken marks (kept at their sensible reading, each with a comment)
- PDF 390: the t of "to" in Rule I; the f of "of" at the end of Rule III's first line (cut
  off); the h of "with".
- PDF 391: the e of "one"; the low comma after "body"; "quantity"; "gravitates"; the e of
  "the" (twice); the f of "of"; the e of "be" (twice); the I of "In" at the start of
  Rule IV.
- PDF 390, beside the heading RULE II: a speck at the right margin. It is not text and is
  left out.

## Conventions to add
- Headings of the form "RULE n." with an italic statement (the same pattern as the Laws):
  a titled axiom-like block, with the commentary as paragraphs after it. I used `principle`
  here; the reviewers may want to fix one class for the book.

## Renumbered divisions
None.
