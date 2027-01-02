# Notes: ch31, "Propositions (XXXIV-XLII)"

PDF pages 446-509 (printed 440-503). From "PROPOSITION XXXIV. PROBLEM XV." partway down
PDF 446 (below the end of Machin's Scholium, ch30) to "terrestrial substances." on PDF 509,
just above "GENERAL SCHOLIUM." (ch32). Nothing on the first and last pages belongs to
neither neighbour, so there is no `left-out.yml`.

## What was done

- Pass 1: `manifest.md`. Every page looked at once for layout; prose checked against
  `./scan pagetext`; every formula, number, fraction, table cell and italic/Greek label
  read on zooms (300 dpi, 600 dpi for single marks).
- Pass 2: `source/entries/ch31.ptx`. 9 propositions (XXXIV-XLII, with their Problem /
  Theorem numbers as titles), 11 lemmas (I-XI), Hypothesis II (`hypothesis`), 24
  corollaries, 2 scholia (`remark` titled Scholium, per conventions.md), 1 example, 5
  `paragraphs` (Lemma V Cases 1-2, Prop. XLII Operations 1-3), 17 figures, 10 tables,
  1 display. Arguments with no printed "Proof" are plain paragraphs. Page comments for
  every printed page 440-503.
- Macros added to `source/main.ptx`: `\aries`, `\taurus`, `\gemini`, `\cancer`, `\leo`,
  `\virgo`, `\libra`, `\scorpio`, `\sagittarius`, `\capricornus`, `\aquarius`, `\pisces`
  (each `\text{<Unicode sign>}`, like the planet macros). Nothing else changed there.
- Pass 3: `./scan validate` clean; every reference has its target. HTML/PDF not built
  (left to the worker/reviewer); the zodiac glyphs need the build's glyph check.

## Conventions to add

1. **Zodiac signs**: macros `\aries` ... `\pisces` as above; the sign is written in math
   before the degrees (`<m>\leo\ 29^\circ\ 30'\ 22''</m>`), or alone in a table cell.
2. **Thirds and fourths**: `33'' 10''' 33^{iv}` written `33''\ 10'''\ 33^{\mathrm{iv}}`
   (and `^{\mathrm{v}}`), matching ch30; hours and days `17^{\mathrm{h}}.\ 2'`,
   `27^{\mathrm{d}}.\ 7^{\mathrm{h}}.`, with the printed full stops kept.
3. **Tables of the comets**: sexagesimal stops kept as printed (conventions.md). Where the
   page shows a space instead of a stop inside a number ("11.06 44"), the stop is
   supplied; each table lists these in a comment. Plus and minus signs in the error
   columns are `<m>+</m>` / `<m>-</m>` before the figures.
4. **Untitled tables** get a supplied `title` taken from the sentence that introduces them,
   with a comment saying so (PreTeXt's `table` requires a title).
5. **Point labels**: capitals plain text; labels mixing capitals with lowercase or Greek
   in `<m>` with `\mathrm` capitals (as ch30).
6. **Quoted passages set in italic** (Saxon Chronicle, Matthew Paris, Aristotle, PDF 500)
   are `<em>`, the upright interpolations left plain, as printed.

## Renumbered divisions

None.

## Judgments for the reviewer

1. **End of the Example** (PDF 479-491): the page prints "EXAMPLE." but no end. The
   `example` is closed after the tail observations ("...till it disappeared", PDF 491);
   the discussion of the nature of comets that follows is chapter-level text. Check.
2. **a or α** (PDF 478, Prop. XLI): the second letter of "ε, a, κ, γ" and the first of
   "aκ", "aφ" have the shape of the italic a of "e, a, c, g" (600 dpi). Written as
   printed, `a`; α may be meant (ε, κ, γ, φ are Greek). Same question for Bayer's "a, β"
   of Sagitta (PDF 491) and the star "a" in Pound's table and on PDF 480 ("a, β, γ, δ").
3. **Bayer's o, n** (PDF 480): the first is a round italic o with no tail (not σ), written
   `o`; the second has the shape of an italic n without a descender (not η), written `n`.
   Bayer's letters for these stars may be ο and ν; check.
4. **Lemma VIII, "EO to XO"** (PDF 475): the letter looks like C but is open like a broken
   O; read O (comment in file).
5. **Cube root** (PDF 507): printed "√³ : 75 × 75" with a vinculum over "75 × 75";
   written `\sqrt[3]{:75 \times 75}` with the colon inside. Check the rendering.
6. **Figure placement**: figures set beside text are placed after the paragraph they stand
   in; the star chart (481) and the orbit figure (490) are printed sideways, cropped as
   they stand (not rotated).
7. **Lemma V scheme of differences** (PDF 472): a display `array`; its half-place stagger
   imitated with empty columns.
8. **Hypothesis II**: `hypothesis` with no title; PreTeXt numbers it. Printed label in the
   comment.
9. **Proposition XLII Operations** and **Lemma V Cases** as `paragraphs` titled as printed
   ("Operation 1", "Oper. 2", "Oper. 3", "Case 1", "Case 2").
10. **Terms**: semi-annual (equation), second semi-annual, semi-annual equation of the
    apogee, second equation of the moon's centre (PDF 452-454), parallax of the comet
    (PDF 467).
11. **Latin** `foreign`: orbis magnus, in antecedentia / in consequentia, cæteris paribus,
    in vacuo, latus rectum, data, coma, Via Lactea, in perihelio, anno, An. Chr., Ann.,
    st. vet., Coma, Capillitium.

## Unreadable

- PDF 503, table of the comet of 1664, last column: the last figure of "10.23.1_",
  "5.27.5_" and "2. 8.2_" is cut off or broken at the right edge of the scan
  (`UNREADABLE` comments). Three other cells there ("2.56. 0", "28.24. 0", "0.53. 0") show
  half a 0 and are read as 0.

## What looks wrong in the original (kept, with "As printed" comments)

- PDF 450: "about 5° 8½" without a minute mark.
- PDF 455: "one Paris foot and 113 1/30 inches"; Cor. 1 of Prop. XXXVII has "11 1/30".
- PDF 457: "0.9830427" with a full stop where the next line has "0,9830427"; a stray full
  stop after "0,7986355S".
- PDF 459: "40.788" with a full stop; Cor. 6 has "40,788".
- PDF 468: "2′ 00" without a second mark. PDF 469: no full stop after "tail" before "If".
- PDF 472-473: no comma after "M" in "H, I, K, L, M N".
- PDF 476: "4Su" (italic u) for "4Sμ"; "Q.E.D" without a full stop.
- PDF 480 (p. 480 end): "1° 20" without a minute mark.
- PDF 483: "61° 20⅓" without a minute mark; "P. M" without a full stop.
- PDF 489: "D the sun DE the axis" without a comma. PDF 490: "♍, 9° 54" no minute mark.
- PDF 491: "Dec 11" without a full stop; "till it disappeared" without a full stop.
- PDF 494: "28 40′" without a degree sign; "cæteris paribus is longer" without a comma.
- PDF 502: "2G − 2C, = mG − ..." with a comma before the equals sign.
- PDF 503 table: computed longitude "27.24.55" for Feb. 7 where the observed is 27. 4.46.
- PDF 504: "26° 59′ 24′" with a minute mark for the seconds. PDF 505: "52,′29″".
- PDF 505: no punctuation after "25° 29′ 30″". PDF 507 table: "Ort." for "Oct.".

## Faint or broken marks kept at their sensible reading (comments in the file)

PDF 447 (the 33‴ 33ⁱᵛ at a line end), 448 ("of", "all"), 450 (comma after "hour"), 455
("20″", "of"), 457 (the 6 of 7986355; comma after "that is"), 460 ("57′"), 464 (ⁱᵛ of
38; d of 27d), 466/468 (th·e, 30″ at margins; "a cloud"), 469 (comma after "time"), 473
(commas after fractions; speck after colon), 476 (the faint ⅓ in Lemma XI), 481
("these", "latitudes"), 483 (comma after "motion"; "to decline"), 487 (comma after "12′"),
488 (5ʰ), 490-491 (commas), 492 (comma after "tail"), 493 ("Capillitium"), 494 ("But
the"; Capricorn sign), 498 (stray mark), 499 ("smallest"; "st. vet."), 502 (stray dot;
blotted comma), 507 (21.6.22), 508 (comma after "lowest").

## Cross-references left as XREF comments

To ch29 (Props. III, XVII, XIX, XX, XXV, XXVIII, XXX, VIII, XII, XIII, IV), ch13 (Prop.
LXVI, Cors. 6, 7-9, 14, 16), ch5 (Prop. XIII Cor. 1; Prop. XVI, Cors. 6, 7, 9; Prop.
XVI), ch6 (Props. XIX, XXI), ch21 (Prop. XXII Cor.). References inside the chapter are
`xref`s.
