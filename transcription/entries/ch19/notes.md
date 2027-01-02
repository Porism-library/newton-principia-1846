# Notes: ch19, Book II, Section III (printed pages 279-286, PDF 285-292)

## What was done

- Read every page image, with `./scan pagetext 285 292` as a guide to the words; every
  formula and every doubtful word read on 280-600 dpi zooms (kept in `zoom/`).
- Transcribed the whole section into `source/entries/ch19.ptx`: Props. XI-XIV with their
  corollaries and cases, the two Scholia, and 11 figures cropped from the scan
  (`assets/ch19-figure-1` to `-11`). Markup follows ch18 (proposition titled "Theorem N",
  the argument as plain paragraphs after it with no `proof`, Cases as `paragraphs`,
  Scholium as `remark`, capitals in `\mathrm{}`).
- `./scan validate`: clean, every reference has its target.
- The entry lies wholly on its own pages, so there is no `left-out.yml`.

## Counts

4 propositions, 7 corollaries, 6 cases (`paragraphs`), 2 scholia (`remark`), 11 figures.
No displayed formulas on any page (checked on every page image: every formula is in the
line of text), so no `md`. No defined terms.

## Unreadable / supplied

- PDF 286, Prop. XII, Cor. 2: "And if the point R be assumed": the R has not printed
  (only a speck). Supplied as R, since "by taking GR to GD" in the same sentence needs it;
  `UNREADABLE` comment kept.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 289, Prop. XIV: "as AP² × 2BAP": × where + is meant (the same line goes on
  "AK equal to (AP² + 2BAP)/Z").
- PDF 288, Prop. XIII, Cor.: no full stop after "as the sector and triangle do" at the
  end of the paragraph.
- PDF 290, Prop. XIV, Case 1: no comma after "as AB² + BD²" before "BET being a circle"
  (the exponent is printed heavy, so a comma may have been lost in it).

## Faint or broken marks kept at their sensible reading (commented in the source)

- PDF 285: "C" of "CADd" broken; the "i" of "in a geometrical progression" barely printed.
- PDF 286: "increment" (m broken), "sum of" (f looks like t), "velocity" (o broken),
  "DESR" (S looks like 8), "Cor. 3" (r broken).
- PDF 287: faint comma after "Prop. XII" at the line end.
- PDF 288: the comma after "perpendicular to DF" shows as a full stop.
- PDF 289: the full stop after "other things" (first Scholium) is faint.
- PDF 291: commas shown as full stops after "the length M", "and" ("and, because BD and
  AB are given"), and "in the beginning of the descent"; broken letters in "DET", "are",
  "spaces".

## Stray rules left out

Several fractions are followed by short detached dashes at the height of the fraction
bar: PDF 285 after (CG + GD)/GD²; PDF 291 after (BP × BD × m)/AB (two dashes) and after
(DA² × BD × 2M × m)/(DE² × AB). Other fraction bars on PDF 290-292 run on a little to
the left or right of their fraction. I took all of these for pieces of the printer's
rule and left them out, with a comment at each detached one. A reviewer may wish to
confirm that none is a minus sign (none makes sense as one).

## Judgments for the reviewer

- Minus signs are printed as long dashes (AB² — BD²); written as `-`.
- Formulas that begin a line (e.g. PDF 290, "2BPQ × LO / Z or BPQ × BD³/(2Z × CK × AB).")
  run on in the sentence and are not centred, so they are inline `m`, not displays.
- Figures placed beside the paragraph they stand next to: figure 3 before Case 1 of
  Prop. XIII, figure 4 before Case 2, figure 5 before Case 3; figures 6-8 (set across
  PDF 289 in the middle of a sentence) after the paragraph ending "above the area DET";
  figures 9-11 (the same three diagrams printed again across PDF 290, in the middle of
  Case 2 of Prop. XIV) after Case 2. ch18 likewise kept a repeated diagram.
- The three diagrams of PDF 289 (and of PDF 290) are three figures, not one image, since
  the text speaks of "these three figures" and ch18 crops each drawing separately.
- The page comment at PDF 290 stands just after the `xref` "Lem. II of this Book"; the
  page actually turns between "Lem." and "II".
- References: "Lem. II, Book II" / "Lem. II of this Book" → `ch18-lemma-2`;
  "Prop. VIII and IX" (Scholium) → `ch18-proposition-8`, `ch18-proposition-9`;
  "Prop. XI", "Prop. XIII and XIV" → this entry. "Prop. XII, Book II, Elem." is Euclid
  (outside the book), with `pubtitle`, as ch14 does. "by this Prop." is left as text.

## Renumbered divisions

None.

## Conventions to add

None needed beyond those already in `conventions.md`. (Suggestion only: the long dash
used as a minus sign throughout Book II is written `-`.)
