# Notes: ch1, Definitions (printed pp. 73–82, PDF 79–88)

## What was done
- Pass 1: read every page image of PDF 79–88 next to `./scan pagetext 79 88`; manifest in
  `manifest.md`. The entry is all prose: 8 definitions, their commentaries, and the
  Scholium on time, space, place and motion. No displays, no figures, no footnotes, no
  cross-references to other entries, no cited works.
- Pass 2: `source/entries/ch1.ptx`. Prose from the OCR, each page checked against its image,
  with zooms wherever OCR and image differed or a mark was doubtful. Line-end hyphens
  joined (all the words joined occur unhyphenated in the entry or are ordinary words);
  mid-line hyphens kept ("load-stone", "before-mentioned"). Running heads, page numbers
  and the signature mark "2" at the foot of PDF 88 left out.
- Pass 3: `./scan validate`: clean, every reference has its target.
- Displays: none on any page; the file has none. Figures: none.

## Structure (reviewer: please check)
- Each "DEFINITION n." is a `definition` with the italic sentence as its `statement`; the
  upright commentary after it is plain paragraphs outside the block. PreTeXt numbers them
  in the chapter's run; the printed Roman numerals are in the `Original` comments.
- The Scholium (PDF 83–88) is a `remark` titled "Scholium", so PreTeXt prints a number and
  "Remark" beside it, which the original lacks. It runs to the end of the entry.
- The general heading "THE MATHEMATICAL PRINCIPLES OF NATURAL PHILOSOPHY." at the top of
  PDF 79 is left out and listed in `left-out.yml`. A comment in the file marks where it was.
- The word "Thus" opening Definition I's commentary is in small capitals: written in
  ordinary case.

## Terms (sentence-based; reviewer: check)
Defined/named terms marked `<term>`: quantity of matter; body; mass; quantity of motion;
vis insita; innate force of matter; vis inertiæ; force of inactivity; impressed force;
centripetal force (Def. V, and again "I call the centripetal force", and "call
centripetal"); absolute / accelerative / motive quantity of a centripetal force;
centripetency; propension; motive, accelerative, absolute forces ("call by the names
of", PDF 82); accelerative, motive ("I likewise call attractions and impulses ...", PDF 83);
in the Scholium: absolute, true, and mathematical time; duration; relative, apparent, and
common time; absolute space; relative space; place; absolute motion; relative motion;
relative place; relative rest; real, absolute rest. Not marked: "three kinds; absolute,
accelerative, and motive" (PDF 81), since those definitions follow as VI–VIII.
Latin phrases (vis insita, vis inertiæ, in infinitum, vice versa) are `<foreign xml:lang="la">`;
"Jupiter" (italic, PDF 85) is `<em>`. In Definition III's italic statement, "vis insita" is
set in roman: a `foreign` inside the `term`.

## Looks wrong in the original (kept as printed, with comments)
- PDF 84: "superfices", for "superficies" (confirmed by zoom).
- PDF 81: Definition VI "the measure of the same proportional", with no comma, where VII and
  VIII print "the same, proportional" (recto page, edge not cut: no comma printed).

## Faint, broken or edge-cut marks read at their sensible reading (commented in the file)
- PDF 80: "earth" at a cut line end, no mark visible: semicolon supplied (parallel to "loadstone;").
- PDF 80: "what-" / "ever": hyphen lost at the edge; written "whatever".
- PDF 80: "origins" followed by a single raised dot: read as a colon.
- PDF 80: broken b in "but". PDF 81: blotted c in "rectilinear". PDF 82: blotted h in "hinder".
- PDF 81: speck after "motion," and before "If": ignored.
- PDF 82: Definition VIII "same," at the line end, mark broken: read as a comma.
- PDF 82: "particles" with the p almost missing (OCR "; articles").
- PDF 84/85: "mo-" / "tions" across the page turn, hyphen lost at the edge.
- PDF 85: a small displaced mark beyond "our regions": read as a comma.
- PDF 88: "tract" at a cut line end, no full stop visible: supplied.
- PDF 79: "I have" printed with a speck between the words (OCR "I-have"): ignored.

## Spellings kept as printed
"shewn" (PDF 79) beside "shown" (PDF 82, 87); "moveable" (PDF 85) beside "movable"; "loadstone"
(PDF 80) beside "load-stone" (PDF 81, 82); "æreal", "phænomenon".

## Unsettled
Nothing unreadable. No Latin/Greek letter questions (no mathematics).

## Renumbered divisions
None.

## Conventions to add
- An unnumbered Scholium is a `remark` titled "Scholium" (the book has many; one choice for all).
- A numbered "DEFINITION n." with an italic statement and an upright commentary: `definition`
  with the statement only; the commentary as paragraphs after the block.
- Latin phrases in the English text (vis insita, in infinitum, vice versa): `<foreign xml:lang="la">`.
