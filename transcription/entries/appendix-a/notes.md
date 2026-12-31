# Notes: appendix-a, Contents of the System of the World (PDF 579-580)

## What was done

- Read both page images; checked every line of prose and every page number on 300-dpi zooms
  (600 dpi for damaged spots), with the Tesseract and library text layers as guides.
- Transcribed the whole entry, from the heading on PDF 579 to the last item on PDF 580
  ("The problem resolved, 570"); the index begins on the next page, so nothing was left out
  and no `left-out.yml` is needed.
- 83 list items (39 on PDF 579, 44 on PDF 580). No displays, footnotes, figures or terms.
- `./scan validate`: clean, every reference has its target.

## Structure

- Title: the scan's capitals "CONTENTS OF THE SYSTEM OF THE WORLD." set as
  "Contents of the System of the World" (reviewer: the placeholder had sentence case
  "Contents of the system of the world"; change back if the book prefers that).
- A `p` holding a `ul marker=""`, one `li` per item; the dot leaders are replaced by a
  space before the page number.
- Each page number points into ch33 (not yet transcribed), so it is plain text followed by
  `<!-- XREF: ch33, page N (PDF N+6), the passage this item names -->`; the last two say
  "the Lemmas" and "the Problem". A linker could make each an `xref` to the paragraph of
  ch33 that begins on that page.

## Unreadable / supplied (reviewer to check)

- PDF 579, items "That from the surfaces of the planets, reckoning outward ..." and
  "The quantities of the forces and of the motions ...": the page numbers' last figures are
  broken ("52" and a speck). 529 supplied for both, since they lie between 528 and 529;
  528 is possible. `UNREADABLE` comments in the file. Checking ch33's page 528-529 would settle it.
- PDF 580, last item: "57C", the 0 broken at the edge of the print; read 570.

## Looks wrong in the original (kept as printed)

- PDF 580, item "That the greatest tides happen ...": "Bat that out of the syzygies" for
  "But"; on a 600-dpi zoom the letter is an a with a speck before it. `As printed` comment.
  (It could be a broken u; reviewer may judge.)

## Broken type read at its sensible reading (comment at each place; no question)

- PDF 579: "Wh.t" → What; "p.anets" → planets; "ci:cum-solar" → circum-solar; "Jf" → Of;
  broken t in "third" (last item); faint s in "supposed", broken t in "tending",
  damaged "reckoning" (no comments for these three, the letters are legible).
- PDF 580: "planet ·," → planets (the remains of an s before the comma); "menstı ual" →
  menstrual; "motio s" → motions; "of isla ds" → of islands; "o ten" → often (no ink for
  the f); "Fke"/"'1 hat" for The/That (broken capitals, no comments).

## Other

- Space before semicolons ("duplicate ;", "rarity ;", "diminished ;") treated as typography.
- Line-end hyphens joined: "plan-/ets" → planets, "quan-/tity" → quantity. "circum-solar"
  and "circum-terrestrial" are hyphenated mid-line and keep their hyphens.
- Reader's pencil marks in the left margins of both pages (and the edge of a slip at the right
  of PDF 580) are not the book's; not transcribed.

## Renumbered divisions

None.

## Conventions to add

- None strictly; used the existing rule for Latin phrases (`foreign xml:lang="la"`) for
  "cæteris paribus" and "orbis magnus".
