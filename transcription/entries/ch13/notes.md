# Notes: ch13, Section XI (printed pp. 194-218, PDF 200-224)

## What was done

- Read the OCR text of PDF 200-224 (`./scan pagetext`), looked at every page image, and zoomed
  wherever a word, a mark or a label was in doubt. Positions for zooms and crops were taken from
  `./scan lines` (points; 150-dpi pixels = points × 2.083). My eye estimates of position on the page
  images were unreliable, so every crop after the first two was placed from `lines` and checked on a zoom.
- Wrote `source/entries/ch13.ptx`: the introduction, Props. LVII-LXIX (13 propositions), 6 Cases,
  32 corollaries (3 + 3 + 22 + 1 + 3), the Scholium, 11 figures cropped from the scan.
- `./scan validate`: clean; every reference has its target.
- No displayed formulas occur in the entry (checked on each page), so there are no `md`.
- Nothing left out: the top of PDF 200 is ch12's end, the foot of PDF 224 is ch14's start; no
  `left-out.yml` is needed.

## Markup choices (reviewer please check)

- **Cases** ("CASE 1.", small capitals, run in) are `paragraphs` titled "Case 1", "Case 2", with ids
  `ch13-proposition-NN-case-K`, so that "In the second Case" (Prop. LXV, Cor. 1, PDF 207) can be an
  `xref`. Case 1 of Prop. LXVI (PDF 208-210) holds the diagram and several paragraphs.
- Corollaries are `corollary` blocks with the whole corollary in the statement, as in ch12; a figure
  printed inside a corollary (Cor. 5, 7, 10, 17, 20 of Prop. LXVI) is placed inside its statement
  where the page prints it.
- The unheaded reasoning after Prop. LXI ("And because there is given the ratio ...", PDF 204) and the
  paragraphs after Prop. LXIV's Q.E.I. are plain paragraphs after the block.
- **Terms**: in the Scholium (PDF 223), "I here use the word attraction in general for any endeavour
  ..." and "In the same general sense I use the word impulse" are read as definitions: `<term>`. The
  page sets both words in roman.
- Latin phrases as `foreign xml:lang="la"`: vice versa, in infinitum, cæteris paribus, in consequentia,
  in antecedentia, ex æquo, vis insita. "compages" (PDF 218) is roman on the page and left plain.
- "Q.E.O." (PDF 207, twice) is printed so and kept.
- The ligature æ is kept where printed (cæteris, præcession, sphærical, phænomena, æther, ex æquo);
  "spherical" is not printed in this entry except as "sphærical".

## Faint, broken or edge-cut marks read at their sensible reading (each has a comment)

- PDF 202: right edge of the page cut; "tending", "become", "to", "times." (stop lost), "but", "p,",
  "in", "that" partly lost.
- PDF 205: "required" in Prop. LXIV's statement, the e worn to look like o ("ro-quired").
- PDF 208: "Hence" at the start of Cor. 3, H broken (numeral of "Cor. 3" broken too).
- PDF 210: "remaining" (i broken), "much" (broken).
- PDF 212: a small stray mark between "more" and "than" ("more-than"); read "more than".
- PDF 215: "are" printed with a worn e ("arc").
- PDF 216: "effects" broken ("ef ts"); the commas after "given" and "may" have lost their tails and
  look like full stops (Cor. 16).
- PDF 217: "increase" broken.
- PDF 218: "itself" (e broken), "revolving" (i broken).
- PDF 219: "reclination" (first one; e worn to look like o); "than" at the line end (n cut).
- PDF 220: tailless commas after "poles" and "before" (Cor. 22); "evagation" (n cut at the edge).
- PDF 221: "either" (th lost in a flaw), "centre," in Prop. LXVII's statement (letters damaged),
  tailless comma after "attracted" in Prop. LXVIII's statement.
- PDF 222: right edge cut: no stop visible after "Prop" (before LVIII) or after "LXV" (sentence end);
  both supplied. Tailless comma after "that is" in the Cor.
- PDF 223: comma after "whatsoever" blotted.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 201: no full stop after "mutually" before "But" (Prop. LVII).
- PDF 202: "Q.E.D" with no final stop (end of Case 1, Prop. LVIII).
- PDF 203: "the ody S": the b of "body" is missing, a blank in its place (Prop. LIX).
- PDF 204: no full stop after "to the first" before "Therefore".
- PDF 205: "The remaining accelerative forces SD and DL": the two remaining forces are both SD (the
  motive forces SD × T and SD × L follow), so "SD and SD" is probably meant. Confirmed on a zoom.
- PDF 211: no comma after "P" in "several less bodies P S, R, &c." (Cor. 1 of Prop. LXVI; P at a line end).
- PDF 212: "diminshed" for "diminished" (Cor. 6).
- PDF 215: no full stop after "syzygies" before "In" (Cor. 10); "corrollaries" (Cor. 12).
- PDF 216: no full stop after "Prop" in "Cor. 2 and 6, Prop IV" (Cor. 14).
- PDF 222: "acccording" (Prop. LXVIII).

## References to check

- PDF 223, Prop. LXIX, Cor. 3: "This appears from Cor. of Prop. XLVIII" (zoomed: XLVIII, clear).
  Prop. XLVIII in ch12 (the wheel on a globe) has no corollary there, so the target is doubtful; written
  as printed with `<!-- XREF: ch12, Proposition XLVIII, Cor. (uncertain ...) -->`. Possibly a
  misprint for another proposition; not decided.
- Problem numbers cited across entries are written as printed with XREF comments naming the
  Problem: "Prob. XXV" (PDF 204, ch9), "Prob. IX" (PDF 205, ch5), "Prob. XXVI" (PDF 205, ch9),
  "Prob. V" (PDF 205, ch4). Their entries were not yet transcribed; the chapters are inferred from
  the survey's proposition ranges (Prob. V = Prop. X; Prob. IX = Prop. XVII; Probs. XXV, XXVI
  between Props. XXXII and XXXIX).
- "Cor. 1, and 8, Prop. IV" (PDF 205): the numeral read as 8 on a zoom.
- Laws of Motion and their corollaries point to ch2 ("Corollary IV" etc.), as in ch10-ch12.
- Own-entry references ("Theor. XX", "Cor. 1, Theor. XXI", "Cor. 9", "Cor. 14", "Cor. 20", "Cor. 21",
  "the last Proposition/Theorem", "the second Case", "the preceding Corollary") are `xref`s.
- "the 2d, 7th, and 8th Definition" (PDF 223) are `xref`s to ch1-definition-2/7/8; "the Definitions"
  (PDF 224) to ch1; "Cor. 1, Prop. XLV" (PDF 212) to ch11-proposition-45-corollary-1.

## Figures

11 crops (see manifest). The diagram of Prop. LXVI is printed six times (PDF 209, 211, 213, 215,
217, 219) and that of Prop. LXVII twice (PDF 221, 222); each printing is cropped and placed where
the page has it. On PDF 213 the upper E of the arc through S is not printed; on PDF 215 it is faint.

## Renumbered divisions

None.

## Conventions to add

- A run-in "CASE n." is a `paragraphs` with `<title>Case n</title>` (id `...-case-n`), holding the
  case's paragraphs and any figure printed within it.
- In this printing many commas have lost their tails and look like full stops; where the sentence
  runs on in lower case they are read as commas, with a comment.
- The æ ligature is kept as printed in English words (præcession, sphærical, phænomena, æther).
