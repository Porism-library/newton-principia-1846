# Notes: ch29, Propositions (I–XXXIII), Book III

PDF pages 396–443 (printed 390–437). From the heading "PROPOSITIONS." to the end of the
Scholium after Prop. XXXIII, just above the printed rule and "OF THE MOTION OF THE MOON'S
NODES." (ch30). Nothing on the first or last page belongs to neither neighbour, so there is no
`left-out.yml`.

## What was done

- Pass 1: manifest (`manifest.md`): 33 propositions, 30 corollaries, 5 scholia, Hypothesis I,
  2 tables, 11 figures, no displays.
- Pass 2: prose from `./scan pagetext` read against each page image; every number, fraction,
  angle and formula read from zooms (300–600 dpi). Markup follows the sibling entries (ch17–ch24):
  `proposition` titled "Theorem N" / "Problem N", `corollary` with `statement`, Scholium as
  `remark` titled "Scholium" (conventions file), Hypothesis I as `hypothesis`.
- Eleven figures cropped to `assets/ch29-figure-1` … `-11` (PDF and SVG), each with a
  `description`; none redrawn.
- Pass 3: `./scan validate` clean, every reference has its target.

## References

- Within the book, with an `xref`: Phæn. I, II, IV, V, VI (ch28), Rules I–IV (ch27), Laws I,
  III and Cors. II, IV of the Laws (ch2), Book I Props. LXX, LXXII–LXXVI (ch14), Prop. XLV
  Cors. 1–2 (ch11), Book II Prop. XXIV Cors. 1, 6 (ch22), Scholium of Prop. XL Book II (ch23),
  and the entry's own propositions, corollaries and figures.
- `<!-- XREF: ... -->` comments, for entries not yet transcribed: Book I Props. I–IV (ch4),
  XI, XIII, XV (ch5), XVIII (ch6), XXXVI (ch9), LX, LXV, LXVI (many corollaries), LXVII, LXIX
  (ch13), XCI Cors. 2, 3 (ch15), Lemma X (ch3), and Book II Prop. XXII Scholium (ch21, which
  has no id for the scholium).
- "see Fig. Prop. XXV" (PDF 429) → `ch29-figure-4`; "in the preceding Fig." (PDF 442) →
  `ch29-figure-10`.

## Looks wrong in the original (kept as printed, with an "As printed" comment)

- PDF 398: "15 1/12 Paris feet. or more accurately" — full stop for a comma.
- PDF 403 (Cor. 4, Prop. VI): no full stop after "granted" at the foot of the page.
- PDF 411/412: "8 degrees, and 31 11 5/6''" — no minute mark after 31.
- PDF 413: "and 100 to 101 … 126 to 125 1/2." — full stop for a comma.
- PDF 413: "only 1/289 part of the height" — the rule of proportion gives 1/229 (as the
  sentence's own conclusion 230 to 229 shows). Zoomed at 600 dpi: the page prints 289.
- PDF 417: "Gaudaloupe" beside "Guadaloupe" a page earlier; "14° 40''" with a double prime
  where minutes are meant.
- PDF 422: "aproaches".
- PDF 423: "in any places RT," — no comma between R and T.
- PDF 428: "27d. 7h. 43" with no minute mark; "29d. 12h. 41'" where PDF 430 has 44'
  (the second figure may be a broken 4; recorded as printed, 41').
- PDF 434: "the perpendiculars PK Mk" — no comma.
- PDF 436: no full stop after "double the quantity of the former sum" (foot of page); Prop.
  XXXI's statement has no closing full stop.
- PDF 437: "as fy to cY" — lowercase y for the point Y.
- PDF 440: "the abbreviation of the time Since" — no full stop.

## Faint or broken marks kept at their sensible reading (comment in the source)

- PDF 400: "motions" broken at the line end. PDF 401: "fifth" broken.
- PDF 404: the superscript d after the first 16 (Jupiter's satellite, 16d. 16 8/15h.) is a speck.
- PDF 405: the mark after "planets" in Prop. IX's statement, read as a comma.
- PDF 410: "10' 53 '" — one stroke of the double prime lost; read 53''.
- PDF 410: prime after 9h. 56 faint.
- PDF 411: last figure of Norwood's 905751 broken.
- PDF 416: the table's 56958 has a broken last figure.
- PDF 416: the year "1 72" — the third figure is missing from the page (blank); supplied
  as 1672, the year of Richer's voyage. **Reviewer: please confirm this supply** (it is a
  figure the mathematics does not force).
- PDF 430: the sign before the second 16824/100000 looks like ÷ (broken +); read +. A stray
  dot after AT³ before the minus.
- PDF 432: "N. n the nodes" — the low dot read as a comma.
- PDF 435: exponent in "AZ² conjunctly" broken, could be a 3; read 2.
- PDF 437: the c of ce and cp in ce × fp / cp broken.
- PDF 440: broken degree sign in 39° 38'; raised dot after AT², read as a semicolon.
- PDF 442: "0° 31' 2'' 32'''" — degree sign and the 3 broken.

## Unreadable

- PDF 441: "nearly as 795 to 6." — after the 6 stands a worn mark that may be a second figure
  (0 or 3) or nothing. Written "795 to 6" with an `UNREADABLE` comment. (Other editions
  print a different ratio here; not used.)

## Judgments for a reviewer

- Title "Propositions" (the printed heading "PROPOSITIONS."); the survey's title adds "(I–XXXIII)".
- Corollaries of Book III are upright on the page, not italic statements; each is still a
  `corollary` with a `statement` (PreTeXt italicizes them), as ch24 does.
- Figures: the diagram of Prop. XIX is printed again at Prop. XX (figures 1 and 2 are both kept).
  Figure 7 (PDF 432) sits at the foot of the page below the opening of Prop. XXX; it is placed
  right after the statement.
- "cæteris paribus": the italic ligature read as æ on PDF 405 (two places) and as œ on PDF 439;
  each kept as read. A reviewer may want one reading.
- Terms marked: bodies of the same density (PDF 403), gravity (PDF 400, "we shall hereafter
  call it gravity"), libration in longitude / in latitude (PDF 410), hours of the lunar day
  (PDF 421), northern / southern floods (PDF 423), variation (PDF 420), semi-menstrual
  equation of the motion of the nodes (PDF 442).
- Proper names in italic (Ptolemy, Paris, Huygens …) are `<em>`, following ch23/ch24.
- Pound's table (PDF 414) and the pendulum table (PDF 416) keep the decimal comma as plain
  text in cells, as ch28 does; the pendulum table's abbreviated latitudes 1–4, 6–9 (for 41–44,
  46–49) are kept as printed.
- "11334,00000 and 20000" (PDF 415) kept as printed: two versed sines run together by the
  comma, not a decimal.
- In Prop. III (PDF 396) the exponent is read D^{2 4/243} and the exponent 2 4/243.

## Renumbered divisions

None (the entry has no divisions).

## Conventions to add

- Sexagesimal units beyond seconds: thirds as `'''`, fourths and fifths as
  `^{\mathrm{iv}}`, `^{\mathrm{v}}`, with the printed full stops: `33''\ 10'''\ 33^{\mathrm{iv}}.\ 12^{\mathrm{v}}.`
- Days and hours: `27^{\mathrm{d}}.\ 7^{\mathrm{h}}.\ 43'`, as ch28.
- Mixed labels: upright capitals and italic lowercase in one label, `\mathrm{AC}ca`,
  `\mathrm{PD}d\mathrm{M}`.
- Latin phrases in `foreign`: in consequentia, in antecedentia, orbis magnus, à priori, in
  vacuo, vis motrix, vis insita, vires inertiæ, cæteris/cœteris paribus.
