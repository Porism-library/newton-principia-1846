# Transcription conventions: Newton's Principia: The Mathematical Principles of Natural Philosophy

One reading of every glyph for the whole book, so that entries transcribed separately agree.
Started from the survey's glyph census; reviewers add rules and settle open ones here.

The places in the scan these rules were read from are pictured in the catalog: `surveys/newton-principia-1846-glyphs.png`.

## Glyphs

- **P / p (point labels)**: Capitals are upright roman with serifs (P, C); the lowercase letter is a smaller sloping italic p with a descender. Both forms of one letter name different points ('VCP' and 'VCp' a line apart), so the case and italic must be kept. Write: `VCP, VCp (write \mathrm{VCP} in math or keep the upright capitals as the book does)`. (see PDF 186)
- **√ surd without vinculum**: The radical sign is printed in front of a built-up fraction or a quantity with no bar over it; its reach is the fraction or term that follows. Write: `\sqrt{\frac{mb+nc}{b+c}}`. (see PDF 186)
- **superscripts on capitals**: Exponents on capital letters are small upright letters or figures sitting high (A^m, A^n, A^3). Write them as ordinary exponents; in LaTeX the roman exponent letter is still the variable m, n. Write: `\frac{bA^m + cA^n}{A^3}`. (see PDF 186)
- **planet signs**: Saturn ♄ (h-like), Jupiter ♃ (4-like), Mars ♂ (circle with arrow), Earth ♁ (circle with cross), Venus ♀, Mercury ☿. They head the columns of the planetary tables. Write: `\saturn \jupiter \mars \earth \venus \mercury (wasysym)`. (see PDF 394, 395)
- **zodiac signs**: Signs of the zodiac stand before degrees of longitude (♌ 29 deg., ♍ 3° 23'). Read each by shape: Leo is the looped ♌, Virgo the m-like ♍. Write: `\leo, \virgo, \aries ... (wasysym)`. (see PDF 485)
- **σ, τ / italic o, t**: Greek letters appear only as Bayer star names, in prose ('which are σ and τ in Bayer'). σ is round with a flat tail to the right, and τ has a flat top bar with no cross-stroke below it. Elsewhere an italic o or t is Latin. Write: `\sigma, \tau`. (see PDF 485)
- **decimal comma**: The decimal separator is a comma, kept as printed: 10759,275 means 10759.275. Write: `10759{,}275`. (see PDF 394)
- **Gemini ♊ / roman II; Cancer ♋ / '69'**: The comet tables also print Cancer (like '69' on its side) and Gemini, which looks exactly like a roman numeral II. Inside a longitude column, before degrees, II is the sign Gemini, not a numeral; in headings and citations it is the numeral. Write: `\gemini, \cancer (wasysym)`. (see PDF 506)
- **full stops in tables (sexagesimal)**: In the comet tables full stops separate days, hours and minutes, or degrees, minutes and seconds ('13.12.55', '13.05.42', '10. 7. 6'); a space stands for a leading zero. They are not decimal points: keep them as printed and never turn them into commas. Write: `13.05.42`. (see PDF 506)

## Structure and markup

- **Numbered definitions**: "DEFINITION n." with its italic statement is a `definition` holding only the statement; the upright commentary after it is ordinary paragraphs after the block. Keep the printed numeral in a comment before it (`<!-- Original: Definition I -->`). (see PDF 79)
- **Unnumbered Scholium**: a `remark` with `<title>Scholium</title>`, the same choice for every scholium in the book; it holds the scholium's paragraphs up to the next printed heading. (see PDF 83)
- **Latin phrases in English text** (vis insita, vis inertiæ, in infinitum, vice versa): `<foreign xml:lang="la">`. Inside a defined term, the `foreign` goes inside the `term`. (see PDF 79, 80, 81)
