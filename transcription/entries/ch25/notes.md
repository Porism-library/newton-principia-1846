# Notes: ch25, Section IX of Book II. Of the circular motion of fluids

Printed pages 370-379, PDF 376-385.

## What was done

- Read `job.yml`, the skill (SKILL.md, scans.md, pitfalls.md, identifiers.md, figures.md,
  block-classes.md), `transcription/conventions.md`, and ch24 with its review. I followed
  ch24's markup: `proposition` titled "Theorem N", corollaries as `corollary`, the argument
  as plain paragraphs (no "Proof" is printed), cases as titled `paragraphs`, and
  scholia as `remark` titled "Scholium".
- Pass 1: looked at every page image beside `./scan pagetext 376 385`. Manifest in
  `manifest.md`.
- Pass 2: took the prose from the OCR and checked it against the page images, with zooms
  at every doubtful place (PDF 376 statement and lower paragraph, 377 top and middle, 380
  top, 382 "vessel,to", 383 Jupiter lines and "obser-tion", 384 "equilibrio", 385 the
  aphelion lines). Three figures cropped (`assets/ch25-figure-1..3`), each with a
  description and an empty caption, since the print gives none.
- Pass 3: `./scan validate` is clean, and every reference has its target.
- Nothing left out: PDF 376 begins with the end of ch24 (the entry before). PDF 385 holds
  nothing after the section. The OCR's "[set sideways on the page: as 7 Me]" on PDF 376
  is noise from the binding.

## Counts

Hypothesis 1; propositions 3 (LI, LII, LIII); corollaries 19 (6 + 11 + 2); cases 3; scholia
2; figures 3; displays 0 (the section prints no displayed formula on any page).

## Looks wrong in the original (kept as printed, with "As printed" comments)

- PDF 377, proof of Prop. LI: "perpendicular to the several parts of he infinite right
  line". The t has not printed and a space stands where it should be; "the" is meant. I kept
  "he", following the review's decision on ch24's dropped "m" ("as any", PDF 363). A
  reviewer may think it better read as an un-inked letter.
- PDF 383, Scholium of Prop. LII: "astronomical obser-" / "tion." Letters are missing, and
  "observation" is meant. Transcribed as "obsertion".

## Faint or broken marks kept at their sensible reading (commented in the file)

- PDF 376: the broken h of "each" (with a comma-like trace under it).
- PDF 377: the broken i of "directly"; the faint comma after "particle as D"; the broken u
  of "outward". "re" / "ciprocally" is split across lines with no hyphen, and is joined as
  "reciprocally".
- PDF 378: the broken c of "cease".
- PDF 380: "at the poles. there must be": the mark looks like a full stop, but a small
  "there" follows, so it is read as a comma whose tail has not printed.
- PDF 380: the broken t of "this globe". PDF 382: the broken p of "place" and the comma
  set tight in "vessel,to". PDF 384: the broken o of "no longer".

## Judgments for the reviewer

- The Hypothesis (PDF 376) is a `hypothesis` block, as the axiom class allows. "by the
  Hypothesis" (PDF 376) is an `xref` to it. I did not link "an Hypothesis" in the Scholium
  (PDF 383), because it describes the hypothesis rather than citing it.
- The closing sentence of Prop. LI's corollaries, "All these things will be found true by
  making the experiment in deep standing water." (PDF 378), is a paragraph of its own after
  Cor. 6. The page sets it as a new indented paragraph.
- References: "Cor. 4", "Cor. 3 and 4", "Cor. 8, 9, 10", "Cor. 6 of this Proposition", "the
  last Corollary" and "Case 1" link to this entry's own blocks. "the first Book" links to
  `part-1` and "the following Book" to `part-3` (PDF 385).
- Latin is marked `foreign`: "cæteris paribus" (set upright inside the italic statement),
  "in infinitum", "vis insita", and "in equilibrio" (upright, PDF 384). "conatus" (PDF 383)
  is left as an ordinary English word, upright as printed.
- "Copernican" is italic (`em`). Jupiter, Mars, Venus, Virgo and Pisces are upright, as
  printed.
- Point labels follow ch24: upright capitals are plain text (AFL, SABCDEQ). Mixed labels
  with italic lowercase are math: `\mathrm{A}a`, `\mathrm{A}a\mathrm{Q}`. The c of "Cc" is
  taken as the italic c, like its neighbours, although upright and italic c look almost
  the same at this size (PDF 377, 379).
- Figure 2 (PDF 378) is the same drawing as Figure 1, printed again for the sphere. Both
  are kept, as the print has them.
- In Figure 3 (PDF 385) the sun's label at the centre is broken and looks like §. The text
  names it S.
- No defined terms: I found no "is called", "we mean" or the like in the section.

## Renumbered divisions

None.

## Conventions to add

- Latin phrases set upright inside an italic statement ("cæteris paribus", PDF 376), or
  upright in roman text ("in equilibrio", PDF 384), are still `foreign`.
