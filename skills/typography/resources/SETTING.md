# Setting text

Rules for text that is meant to be read. The aim throughout is an even color and an unbroken rhythm, so that the reader's eye never has to stop and work out where to go. Sizes are given in points, and the ratios carry to any unit.

## Measure

The measure is the length of the line.

- **45 to 75 characters, counting letters and spaces, with 66 the ideal** for a single column of reading text. A longer line makes the eye lose its place on the way back to the left edge. A shorter one breaks every phrase and, justified, fills with holes.
- **40 to 50 characters** in each column of a multiple-column page.
- **Up to 85 or 90** only for text read in pieces, such as notes and bibliographies, and only with generous leading. For continuous reading, shorten the line once its average passes 75 or 80.
- **Short limits.** Justified text needs about 40 characters a line to space well. Ragged text can run down to about 30, and short patches such as captions and marginal notes down to 12 or 15.
- **From the type size.** A measure of about 30 times the type size is the usual result, and 20 to 40 times is the working range. Text at 12 pt takes about 360 pt, or 30 picas.
- **The measure belongs to the text and not to the window.** A wide screen gets wider margins or more columns, never longer lines. Set it on the text column (`max-inline-size` in `ch` or `em`). A `ch` is the width of the zero, usually wider than the average character, so count the characters in a real line.

## Leading

Leading is the distance from one baseline to the next (`line-height`).

- **Book text runs 9/11, 10/12, 11/13, 12/15,** which is the size plus about a fifth to a quarter. Give any text read at length some added lead, since few typefaces read well when set solid, without it.
- **Add lead for** a longer measure, a darker typeface, a large x-height, a typeface with a rigid vertical axis and strong contrast, a sans serif, and text with many capitals, superscripts, or mathematical expressions. Each of these makes the lines harder to tell apart. Screen text usually meets several at once, which is why it commonly sits near 1.4 or 1.5 times the size.
- **Measure and leading move together.** Shorten the line and the leading can come down. Lengthen it and the leading must go up.
- **Large type takes less.** A short title can be set with negative leading, as at 30/25, provided no descender touches an ascender below it. In practice headings and display lines sit near 1.0 to 1.2 times their size.
- **Keep it constant inside a block.** A superscript, an inline code span, or an icon that pushes two lines apart breaks the rhythm for the whole paragraph. Give the intruder no leading of its own, or use the font's real superscripts (`font-variant-position`).
- Set it without a unit, per role, so it follows the size of the type it belongs to.

## Vertical space

- **Count vertical space in lines.** A heading, a block quotation, a list, or a figure interrupts the text, and the space it takes, above and below together, should come to a whole number of text lines. Take text at 12/16 and a subhead on the same leading. With 20 pt above it and 12 below, the added space is 32 pt, or two lines. With 30 above and 18 below it is 48 pt, or three lines. Either way the text after the subhead stays on the same line grid as the text before it.
- **How far the reason reaches.** Lines must align where they can be seen side by side: across columns, across facing pages, and through the paper of a leaf printed on both sides. There the multiples must be exact. A single scrolling column has nothing beside the text to fall out of step with. There the rule comes down to its core, which is to take every vertical space from a short set of values built on the line height (`lh`, `rlh`, or a spacing variable) and never from a number chosen for the occasion.
- **Never less space above a heading than below it.** A white line above and below is the plain form, and more above than below ties the heading closer to its text. The reverse attaches it to the wrong paragraph.

## Word space and letterspacing

- **A word space of about a quarter of an em** suits most text typefaces. In justified text allow it to move between a fifth and a half, and prefer a third as the ceiling. A loosely fitted typeface or a small size wants a little more. A large size wants less, along with a tighter letterfit.
- **One space between sentences.** Two is a typewriter habit that puts a hole in the line.
- **Close up initials.** In a name such as E.M. Forster, put a hair space or nothing between the initials and an ordinary word space before the surname.
- **Open up words set in capitals or small capitals, and long runs of digits.** Add 5 to 10 percent of the type size (`letter-spacing: 0.05em` to `0.1em`). A font spaces its capitals to work in front of lower case letters, so a word made only of capitals comes out too tight. Titles in capitals often want more. No single value suits every word, and what counts is that the gaps look equal. TA and WAY may need nothing added, while the upright strokes in IN and MINI crowd together and need more. Lines of letterspaced capitals need more space between them too.
- **Keep lower case at the spacing it was drawn with.** The letters are designed to sit close enough to form words, and added space makes those words harder to recognize. Where that harm does not arise, the rule does not apply. A bold condensed sans serif in a heading can gain from about 10 percent, and so can strings read letter by letter, such as a web address, an acronym, or a serial number.
- **Use the font's kerning and leave it on** (`font-kerning: normal`). At display sizes look at the pairs that open up, such as To, Ty, VA, and WA, and close them by eye. Keep the adjustments small and give every similar pair the same one, since one pair fixed among many alike reads as a new fault. If you cannot do that, leave the pairs as the font has them.
- **Never change the width or shape of letters to make copy fit.** That means no condensing or expanding by software, no negative tracking on body text, and no squeezed word spaces. Rewrite, resize, or re-break.

## Alignment

- **Ragged right is the safe default** (`text-align: start`). It keeps the word space even, which is where color comes from. It is the right choice for narrow measures, for most sans serif text, and for everything on screens where the engine justifies one line at a time. Monospaced type is always set ragged.
- **Justify only when the measure is long enough, hyphenation is on, and the engine is good.** Good justification balances a whole paragraph at once. Line-at-a-time justification without hyphenation leaves rivers. If justified lines can be evenly spaced only by hyphenating often, accept the hyphens. Ragged setting avoids both problems and is better still.
- **Use a hard rag.** Fix the word spaces and let each line end after the last word that fits, with no hyphens except those the words already have. The result is better than the edge software makes by hyphenating and adjusting. Only a very narrow measure needs hyphenation, because without it the line lengths vary too much. Step in by hand where the edge distracts: a line far shorter than its neighbors, an accidental shape, a short word stranded at a line end, a single word as the last line (`text-wrap: pretty` where supported).
- **Break headings by sense.** In a heading or other short text, turn hyphenation off, balance the lines (`text-wrap: balance`), keep an article or preposition with the word it serves, and never leave one word alone on the last line.
- **Centered text is for short things:** a title, an invitation, a few lines. Reading text centered loses the left edge the eye returns to.
- **Keep paired items close together.** In a contents list or a price list, a title at the left is hard to match with a number far away at the right, even when a row of dots joins them. Set the number next to its title, or keep the measure short enough that the two sit close.

## Hyphenation and breaks

Where hyphenation is on, as in justified text or a very narrow column, it needs the text's language declared (`lang`, with `hyphens: auto`), since the break points are the language's. An engine that exposes the limits below should be told them (`hyphenate-limit-chars` and its relatives where supported).

- **Words and numbers.** A divided word needs two or more characters before the hyphen and three or more on the next line. Divide a proper name only when every other fix has failed. Keep short numerical expressions together: 40 km, table 7, 5 × 8, a range of figures. Use no-break spaces, and where there is no space to replace, as in a close-set range, forbid the break (`white-space: nowrap`).
- **Lines in a paragraph.** Stop at three hyphenated lines in succession, and at two successive lines that open with the same word. The last line must hold more than the tail of a divided word or a single word shorter than four letters.
- **Page and column breaks.** A paragraph's closing line must never be stranded at the top of a page or column (`widows`), though its opening line may stand alone at the foot of a page. Never leave a heading at the foot of a page or column with none of its text beneath it (`break-after: avoid`). Keep words whole where something interrupts the text, such as a figure on the next page. When facing pages come out uneven, shift one line at a time between them. Do not fill the gap with extra lead or wider word spaces, which makes the text worse to read.

Treat these limits as defaults. Where keeping one would make a passage read worse, drop it.

## Paragraphs

- **The first paragraph after a heading starts flush left.** An indent separates a paragraph from the one before it, and after a heading there is no such paragraph.
- **Mark later paragraphs one way.** In continuous text, such as an article, an essay, or a book, indent the first line: one em or one line height is usual, half an em the least, and more than three ems makes the left edge look broken (`p + p { text-indent: 1em }`). In short or broken text, such as a letter, a memo, documentation, or interface copy, block paragraphs separated by a white line look clear and orderly. In a long text they interrupt the reading too often.
- **One or the other.** Either an indent or a white line marks a new paragraph, so using both is redundant.

## Quotations and verse

- **Set a block quotation apart in one way:** an indent, a smaller size, or italic. Combining them adds nothing. If you indent, use the paragraph indent where that is modest, and keep the text leading where you can.
- **Space before and after it,** a white line or half-line, sized so the text returns to its rhythm.
- **Verse keeps its own lines.** Set it flush left and ragged right, then indent the whole or center the block on its longest line. Never center each line, and never re-break a poet's lines to fit the measure.

## Lists

- **Show the list by its layout.** Hang the bullet or number in the margin, or indent the items, so the text of every item aligns. A reader can then see that it is a list, so leave off extra periods or parentheses around the markers.
- **Use a real marker:** a bullet, a midpoint, a numeral, or a true dash where the house style prefers one. A hyphen or an asterisk typed in front of the item is a typewriter substitute.

## Tables

Edit a table's contents before choosing type for it. People read it as they read a paragraph, and when its rows and columns are badly organized, no typesetting will make it clear.

- **All text horizontal,** column heads included.
- **No small or condensed type to make it fit.** Use type suited to reading. Cut columns, shorten heads, or split the table instead.
- **Separate with white space first.** Space between columns and rows does most of the work, and software adds far more rules, boxes, and tints than a table needs. Keep only the ones it cannot be read without. Where a guide helps, run it in the reading direction, which is along the rows in most tables. Leave off a rule at the table's outer edge, since there is no column or row beyond it to separate.
- **Align for comparison.** A column of words aligns flush left, and the columns of figures after it flush right or on the decimal point, with tabular figures (`font-variant-numeric: tabular-nums`). A list of pairs, such as a contents list, reads best with the two columns set against each other, the left flush right and the right flush left. A table whose many columns are all aligned differently is hard to follow, so when alignments multiply set them all one way.
- **On a narrow screen** a table that cannot lose a column scrolls sideways inside its own container. That keeps its type at reading size, where shrinking the type would not.

## Figures

Figures here are numerals. A complete font carries several sets.

- **Text figures everywhere except among full capitals** (`font-variant-numeric: oldstyle-nums`). They have ascenders and descenders like lower case and sit in a sentence as words do. Use them for dates, prices, addresses, and most other numbers. Titling figures stand as tall as capitals and are too prominent in the middle of a line.
- **Titling figures with full capitals** (`lining-nums`), so that a number in a line of capitals matches its neighbors.
- **Tabular figures in columns, proportional figures in text.** Tabular figures share one width so that columns align, and in a sentence the same widths leave gaps around every 1. On screens, use tabular figures also for numbers that change in place, such as timers and counters, so the layout does not shake.
- **With small capitals, use text figures.**
- When the font has no text figures, use the figures it has.

## Capitals and small capitals

- **Abbreviations and acronyms in running text go in letterspaced small capitals** (`font-variant-caps: all-small-caps` with letterspacing), so that terms such as NATO and HTML do not make dark spots all over a page that has many of them. Two-letter geographical abbreviations and initials standing for a person's name stay in full capitals.
- **Only true small capitals.** They are drawn for the purpose, with the weight of the lower case. Capitals shrunk by software come out thin and cramped beside the text. If the font has none, leave the capitals at full size (`font-synthesis: none` stops the browser faking them). In a sturdy typeface with a large x-height, full capitals disturb the line much less in any case.
- **Words made from acronyms go in lower case** once the language has absorbed them, as with laser and radar.

## Ligatures

- **Keep the standard ligatures on** where the typeface needs them, as where f would otherwise collide with i or l. They are on by default in most engines.
- **Leave ornamental ligatures off.** Discretionary and historical ligatures stay off unless the text is of the period and kind that calls for them.
- **Turn ligatures off in letterspaced text,** where a fused pair among spaced letters reads as an error (`font-variant-ligatures: none`).

## Notes

- **Choose the form by use.** Sidenotes take the least effort to find and read, because they sit beside the text they explain. Footnotes suit a few short notes. Endnotes can be as long as you like, but the reader has to keep a place in two parts of the document. On screen the same choice is between margin notes, notes that open in place, and a list at the end.
- **Sizes.** As a rule 8 or 9 pt is large enough for footnotes, and 9 or 10 for endnotes. Text at 10 pt with footnotes at 8 is a typical pairing. Sidenotes may run up to the text size.
- **Make note numbers small where they interrupt and large where they are looked up.** In a sentence, use a superscript that the reader can pass over. At the note itself, the reader is searching by number, so set it at the note's full size, hung in the margin if possible.
- **Number so no one has to hunt:** one sequence through the document where possible.

## Screens

- **The reader shares control.** People set their own default size, zoom, and sometimes typeface. Define sizes and spacing in relative units (`rem`, `em`) from the reader's default, so the system scales whole and its proportions survive. Fixing the root size in pixels overrides a setting the reader chose because they needed it.
- **Name fallbacks that keep the proportions,** and look at the page in them. A fallback font with a different x-height changes the apparent size and the line breaks (`font-size-adjust` and `size-adjust` narrow the gap). Small caps, text figures, and other features vanish with the font that had them, so a role that depends on one needs a form that survives without it.
- **Size, measure, and leading stay the typographer's job** whatever the reader changes, so check the page at the narrowest and widest widths it will meet.
