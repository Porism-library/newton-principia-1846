# Notes: ch2, Axioms, or laws of motion (PDF 89-100, printed 83-94)

## What was done

- Pass 1: read all twelve page images beside `./scan pagetext 89 100`; manifest in
  `manifest.md`.
- Pass 2: wrote `source/entries/ch2.ptx` from the OCR text, checked line by line against the
  page images, with zooms on every doubtful word, mark, and italic letter label. Five diagrams
  cropped (`assets/ch2-figure-1` … `-5`).
- Pass 3: `./scan validate`: clean; every reference has its target.

The entry starts at the heading at the top of PDF 89 and ends with the Scholium's last
line on PDF 100. Nothing on these pages belongs to another entry, so there is no
`left-out.yml`. No macros were added to `main.ptx`.

## Structure (reviewer, please check)

- Laws I-III: `axiom` titled "Law I" etc., since the chapter calls them Axioms. The
  italic statement is the block; the upright commentary follows as paragraphs. PreTeXt
  prints "Axiom 2.1 (Law I)".
- Corollaries I-VI: `corollary`, no title (as ch10 and ch12 do). PreTeXt numbers them
  2.4-2.9 on the shared counter, where the page prints "COROLLARY I." … "VI.". The
  printed label is in each block's `Original` comment. The demonstrations follow as plain
  paragraphs (no "Proof" is printed).
- Scholium (PDF 95-100): `remark` titled "Scholium" (the book's convention). It runs to
  the end of the chapter.
- No displays on any page (0 in the file too). No defined terms found, in plain type or in
  italic.
- Figures: none is captioned or numbered. Each is a `figure` with an empty caption,
  placed before the paragraph it stands beside. The pendulum figure (PDF 96) stands in the
  middle of the Scholium's long first paragraph, so it and the parabola figure come before
  that paragraph. The survey lists one figure on PDF 96; there are two (parabola and
  pendulums), so the entry has five figures, not four.
- Figure 1 (PDF 90, Cor. I) is very faintly printed. Only broken pieces of the lines show,
  and of the labels only D and perhaps C. The crop shows what the page shows.

## Kept as printed (with "As printed" comments)

- PDF 89, Law I commentary: no punctuation after "by the force of gravity" at the line end,
  before "A top" (zoomed: nothing there).
- PDF 93, Cor. IV: "moving uniformly in a right line because at that centre": no mark after
  "line", only a wider space. The parallel sentences have "; because".
- PDF 96: "paralello-gram" (one l after "ra"; zoomed). "parallelogram" on PDF 90.
- PDF 96: "RS may be to ST as 3 to 2" then "then will ST": no mark at the line end.
- PDF 99: "equal to the part EFG" where the same part is elsewhere "EGF" (same letters, so
  arguably not an error). Kept, with a comment.

## Faint or broken marks, read at their sensible reading (comments in the file)

- PDF 91, last line: "forces" and "wedge" have broken letters ("f rces", "v edge").
- PDF 92: the i of "mechan-/ics"; the plus of "15+1"; the m of "motions".
- PDF 92-93: the differences "17—1" and "18—2" print a dash as the minus sign, written
  `17-1`, `18-2`.
- PDF 93: "bodies" with a broken o ("b dies"). The comma after "concourse" is set off by a
  space; kept as a comma.
- PDF 94, second paragraph of Cor. IV: the left edge of many lines is damaged (since,
  either, at, notwithstanding, persevere, line, pressed, takes, regard, progressive, is,
  and "a", "between", "two", "common" inside lines). Every word is clear from what remains.
- PDF 99: "axis of" shows as "oi"; PDF 100: "Law of" shows as "ot"; "To move" shows as "T."
  at the line's right edge. The word "To" begins the italic problem.

## References

- In this entry (xref, custom text): the next scholium; the second law; Law I, II, III;
  this Corollary (Cor. II); Corol. II; the first two Laws and the first two Corollaries
  (xref ranges); the third Law; the first Law.
- To another entry: "Lem. XXIII" → `<!-- XREF: ch7, Lemma XXIII -->` and "its Corol." →
  `<!-- XREF: ch7, Corollary of Lemma XXIII -->` (Section V, Lemmas XVII-XXVII, per the
  survey).
- Other entries cite this one as "Cor. 2 of the Laws" and the like (e.g. ch10:
  `<!-- XREF: ch2, Corollary II -->`). The targets are `ch2-corollary-1` … `-6` and
  `ch2-law-1` … `-3`.

## Renumbered divisions

None. (No divisions inside the entry. The corollaries are blocks numbered 2.4-2.9 by PreTeXt;
see above.)

## Conventions to add

- The Laws of Motion: `axiom` with `<title>Law I</title>` etc., ids `ch2-law-N`.
- Roman-numbered corollaries standing alone (not under a proposition): `corollary` without
  title, the printed label in the `Original` comment, ids `ch2-corollary-N`.
- Latin phrases "in equilibrio", "in vacuo", "in infinitum": `<foreign xml:lang="la">`
  (the existing rule), including where the print sets them in roman ("in equilibrio", PDF 91,
  98).
- An italic statement set inside the prose (the problem "To move a given weight with a
  given power", PDF 100): `<em>`.
