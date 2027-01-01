# Characters

A typewriter had about ninety characters and made each stand in for several. A font has the real ones. Putting them in is the cheapest improvement in typography. Leaving them out makes the work look careless, and a double hyphen used as a dash is the most obvious case.

Characters are given here by name and code point with no sample glyph, because several of them cannot be told apart in a monospaced editor.

## Where this applies

- **Typeset output:** rendered pages, interface copy, PDFs, slides, print, images of text. In HTML either the literal character or its entity will do, so follow the file's habit.
- **Not plain-text sources.** Markdown and text files read as source, commit messages, configuration, logs, and terminal output keep their ASCII characters unless the project says otherwise.
- **Never code.** Code shown in typeset output is literal, so a straight quote or a hyphen in a code sample stays exactly as typed. The same holds for web addresses, file paths, identifiers, and anything a reader may copy and run.
- **House rules win.** Where a project or publication has its own rule for quotation marks or dashes, follow it.
- **Typesetting, not editing.** Replacing a typewriter character with the one the writer meant is typesetting and yours to do. Anything that adds, removes, or rewords is editing. Those cases are gathered in the last section, to propose and not to make.

## Quotation marks and apostrophes

| Name | Code point | HTML entity | Use |
| --- | --- | --- | --- |
| Left double quotation mark | U+201C | `&ldquo;` | Opens a quotation |
| Right double quotation mark | U+201D | `&rdquo;` | Closes a quotation |
| Left single quotation mark | U+2018 | `&lsquo;` | Opens a quotation inside a quotation |
| Right single quotation mark | U+2019 | `&rsquo;` | Closes one, and is the apostrophe |
| Prime | U+2032 | `&prime;` | Feet, minutes of arc |
| Double prime | U+2033 | `&Prime;` | Inches, seconds of arc |

- **Do not set the straight quotes, U+0022 and U+0027, in typeset text.** Replace each one with the mark the writer meant.
- **The apostrophe is the right single quotation mark, wherever it falls.** Automatic converters get it wrong at the start of a word and produce a left mark, so check words and numbers that begin with an apostrophe, such as a shortened year.
- **Measurements take primes,** which are neither straight quotes nor curly ones.
- **Follow the convention of the text's language.** American practice puts double marks outside and single inside, and British practice the reverse. French and Italian use guillemets pointing out (U+00AB and U+00BB), and German uses low-high marks (U+201E and U+201C) or guillemets pointing in. Declare the language (`lang`) and the `q` element picks the marks.

## Hyphens and dashes

| Name | Code point | HTML entity | Use |
| --- | --- | --- | --- |
| Hyphen-minus | U+002D | none | Joins compound words and marks a word broken at a line end |
| Non-breaking hyphen | U+2011 | `&#x2011;` | A hyphen that must not end a line |
| Soft hyphen | U+00AD | `&shy;` | An invisible place where a long word may break |
| En dash | U+2013 | `&ndash;` | Ranges of numbers, and with spaces, setting off a phrase |
| Em dash | U+2014 | `&mdash;` | The longer dash many style guides prescribe for phrases |
| Minus sign | U+2212 | `&minus;` | Subtraction and negative numbers |

- **Ranges.** Between figures the en dash is set close, with no spaces, and stands for the word "to", as in a span of days, pages, or times. The hyphen is too short for this.
- **Phrases.** To set off a phrase, prefer an en dash with a word space on each side. In good text typefaces a close-set em dash looks too long. Which dash a text uses, and whether it uses phrase dashes at all, is the writer's or the house's choice. The typesetter's part is that the dash be a real one. Replace a double hyphen, or a spaced hyphen doing a dash's work, with the dash the house style names, and with a spaced en dash where there is no house style. Leave the writer's own dashes as they are.
- **Keep a spaced dash off the start of a line** by putting a no-break space before it.
- **Negative numbers and subtraction take the minus sign.** The hyphen is the shortest of the dashes and too slight to read as a sign.
- **The hyphens in words are the writer's.** Whether a compound takes one is a matter of meaning and house style, so leave them as given.

## Signs and measurement

| Name | Code point | HTML entity | Use |
| --- | --- | --- | --- |
| Multiplication sign | U+00D7 | `&times;` | Multiplication and dimensions |
| Plus-minus sign | U+00B1 | `&plusmn;` | Tolerances |
| Degree sign | U+00B0 | `&deg;` | Temperatures and angles |
| Fraction slash | U+2044 | `&frasl;` | Building a fraction from figures |
| Vulgar fractions | U+00BC to U+00BE | `&frac14;` `&frac12;` `&frac34;` | Quarter, half, three quarters ready made |
| Rightwards arrow | U+2192 | `&rarr;` | Direction, in place of a hyphen and a greater-than sign |
| Not equal, less or equal, greater or equal | U+2260, U+2264, U+2265 | `&ne;` `&le;` `&ge;` | Comparisons in text, in place of pairs of keyboard characters |

- **Dimensions take the multiplication sign,** with a no-break space on each side, and never the letter x.
- **The degree sign is its own character.** It is not the masculine ordinal indicator (U+00BA), a superscript letter o, or the ring accent.
- **Fractions.** Use a ready-made fraction, or figures around a fraction slash with the font's fraction feature on (`font-variant-numeric: diagonal-fractions`). Full-size figures around a slash are a typewriter fraction.
- **Units.** Put a no-break space between a number and its unit.

## Dots

| Name | Code point | HTML entity | Use |
| --- | --- | --- | --- |
| Horizontal ellipsis | U+2026 | `&hellip;` | An omission or a trailing off |
| Middle dot | U+00B7 | `&middot;` | Separating items set in a line |
| Bullet | U+2022 | `&bull;` | Flagging items in a list |

- **Check how the ellipsis looks in the typeface you are using.** Use the font's ellipsis character where it looks right. Where it is too tight or too wide, set three periods with thin no-break spaces between them. Style manuals ask for wider gaps between the dots, which leave too much white in most text. Where the writer ended a sentence with an ellipsis and a period, four dots in all, keep the period and close the space before the ellipsis. Otherwise it takes a word space before and after.
- **List markers are bullets or midpoints,** hung in the margin. A hyphen or an asterisk used as a bullet is a typewriter habit.

## Spaces

| Name | Code point | HTML entity | Use |
| --- | --- | --- | --- |
| No-break space | U+00A0 | `&nbsp;` | A word space where the line must not break |
| Narrow no-break space | U+202F | `&#x202F;` | A thin space where the line must not break |
| Thin space | U+2009 | `&thinsp;` | About a fifth of an em |
| Hair space | U+200A | `&hairsp;` | The thinnest space |
| Figure space | U+2007 | `&numsp;` | The width of one tabular figure |

- **No-break spaces hold together** what reads as one thing: a number and its unit, "page" and its number, the parts of a dimension, a title and the name it belongs to.
- **Thin and hair spaces separate without opening a gap:** inside a string of initials, between guillemets and the words they enclose, between the dots of a built ellipsis.
- **The figure space pads a column of numbers** where a figure is missing, so the rest still align.
- **Never use spaces to position text.** A run of spaces that pushes a word to the right is the typewriter's tab. Alignment belongs to the layout.

## Symbols and letters

- **The copyright sign (U+00A9) sits on the baseline** and is not a superscript. The registered sign (U+00AE) and the trademark sign (U+2122) are superscripts. None of them is a letter in parentheses.
- **Compare the family's ampersands before setting one in a heading or title,** and pick the most handsome. It is often the italic one.
- **Keep parentheses and brackets upright,** including around italic text. They have no italic form of their own.
- **Names and borrowed words keep their own letters.** Before setting, check that the font has every accented letter the text needs, since one that it lacks will be drawn from a different font and show.

## Keyboard characters with no place in text

Each of these is a typewriter or programming character. In typeset text it is either standing in for one of the characters above or does not belong: the straight double and single quotes, the backtick used as a quotation mark, the double hyphen, three periods typed in a row, the letter x between numbers, a letter in parentheses for a symbol, the asterisk or hyphen as a bullet, the asterisk or underscore for emphasis, the backslash, the pipe, the caret, and pairs such as a hyphen with a greater-than sign.

When reviewing typeset text, search for them: `"`, `'`, `--`, `...`, a spaced hyphen, a hyphen between figures, `x` between figures, `(c)`, `(r)`, `(tm)`, `1/2`, `->`, `<=`, `!=`, `+/-`, and two spaces in a row.

## Editing, to propose

These are part of the typographer's work, but they change the writer's text, so name them and let the user decide.

- **Dashes in running prose.** Where a dash joins two phrases that have spaces of their own, such as two full dates, it is easily misread, and the word "to" is better.
- **Plurals of numerals take no apostrophe,** as in 1930s.
- **Periods that do no work.** A metric unit takes none, and neither does an abbreviation set in capitals.
- **Quotation marks used for emphasis.** Keep only the ones that carry information.
- **Names that seem to have lost their accents.** A name without them is misspelled, and the right spelling is not yours to guess, so ask.
