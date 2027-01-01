# Setting text

Rules for text that is meant to be read. The aim throughout is an even color and an unbroken rhythm, so that the reader's eye never has to stop and work out where to go. Sizes are given in points, and the ratios carry to any unit.

## Measure

The measure is the length of the line.

- **45 to 75 characters, counting letters and spaces, with 66 the ideal** for a single column of reading text. A longer line makes the eye lose its place on the way back to the left edge. A shorter one breaks every phrase and, justified, fills with holes.
- **40 to 50 characters** in each column of a multiple-column page.
- **Up to 85 or 90** only for text read in pieces, such as notes and bibliographies, and only with generous leading. A line that averages more than 75 or 80 is too long for continuous reading.
- **Short limits.** Justified text needs about 40 characters a line to space well. Ragged text can run down to about 30, and short patches such as captions and marginal notes down to 12 or 15.
- **From the type size.** A measure of about 30 times the type size is the usual result, and 20 to 40 times is the working range. Text at 10 pt takes about 300 pt, or 25 picas.
- **The measure belongs to the text and not to the window.** A wide screen gets wider margins or more columns, never longer lines. Set it on the text column (`max-inline-size` in `ch` or `em`). A `ch` is the width of the zero, usually wider than the average character, so count the characters in a real line.

## Leading

Leading is the distance from one baseline to the next (`line-height`).

- **Book text runs 9/11, 10/12, 11/13, 12/15,** which is the size plus about a fifth to a quarter. Continuous text set solid, with no added lead, rarely reads well.
- **Add lead for** a longer measure, a darker typeface, a large x-height, a typeface with a rigid vertical axis and strong contrast, a sans serif, and text thick with capitals, superscripts, or mathematics. Each of these makes the lines harder to tell apart. Screen text usually meets several at once, which is why it commonly sits near 1.4 or 1.5 times the size.
- **Measure and leading move together.** Shorten the line and the leading can come down. Lengthen it and the leading must go up.
- **Large type takes less.** A short title can be set with negative leading, as at 18/15, so long as the descenders of one line clear the ascenders of the next. In practice headings and display lines sit near 1.0 to 1.2 times their size.
- **Keep it constant inside a block.** A superscript, an inline code span, or an icon that pushes two lines apart breaks the rhythm for the whole paragraph. Give the intruder no leading of its own, or use the font's real superscripts (`font-variant-position`).
- Set it without a unit, per role, so it follows the size of the type it belongs to.

## Vertical space

- **Add space in measured intervals.** A heading, a block quotation, a list, or a figure interrupts the text, and the space it takes, above and below together, should come to a whole number of text lines. Text at 11/13 can carry a subhead with 13 pt above and 13 below, with 8 above and 5 below, or with 26 above and 13 below. In each case the text resumes on the beat.
- **How far the reason reaches.** Lines must align where they can be seen side by side: across columns, across facing pages, and through the paper of a leaf printed on both sides. There the multiples must be exact. A single scrolling column has nothing beside the text to fall out of step with. There the rule comes down to its core, which is to take every vertical space from a short set of values built on the line height (`lh`, `rlh`, or a spacing variable) and never from a number chosen for the occasion.
- **Never less space above a heading than below it.** A white line above and below is the plain form, and more above than below ties the heading closer to its text. The reverse attaches it to the wrong paragraph.

## Word space and letterspacing

- **A word space of about a quarter of an em** suits most text typefaces. In justified text allow it to move between a fifth and a half, and prefer a third as the ceiling. A loosely fitted typeface or a small size wants a little more. A large size wants less, along with a tighter letterfit.
- **One space between sentences.** Two is a typewriter habit that puts a hole in the line.
- **Little or no space inside initials.** W.B. Yeats takes a hair space or none between the initials and a normal word space after them.
- **Letterspace capitals, small capitals, and long strings of digits** by 5 to 10 percent of the type size (`letter-spacing: 0.05em` to `0.1em`). Capitals are fitted to stand before lower case, and set in a row at that fit they clot. Titles in capitals often want more. There is no best value, and the balance between letters matters more than the amount: LA and AVA may need none while NN and HIH need prying open. Lines of letterspaced capitals need more space between them too.
- **Do not letterspace lower case.** It hampers reading by pulling apart forms that were drawn to join. The rule reaches as far as that reason. A bold condensed sans serif in a heading can gain from about 10 percent, and so can strings read letter by letter, such as a web address, an acronym, or a serial number.
- **Use the font's kerning and leave it on** (`font-kerning: normal`). At display sizes look at the pairs that open up, such as To, Ty, VA, and WA, and close them by eye. Kern consistently and modestly or not at all, since one pair fixed among many alike reads as a new fault.
- **Never change the width or shape of letters to make copy fit.** That means no condensing or expanding by software, no negative tracking on body text, and no squeezed word spaces. Rewrite, resize, or re-break.

## Alignment

- **Ragged right is the safe default** (`text-align: start`). It keeps the word space even, which is where color comes from. It is the right choice for narrow measures, for most sans serif text, and for everything on screens where the engine justifies one line at a time. Monospaced type is always set ragged.
- **Justify only when the measure is long enough, hyphenation is on, and the engine is good.** Good justification balances a whole paragraph at once. Line-at-a-time justification without hyphenation leaves rivers. Given the choice between sloppy spacing and frequent hyphens, take the hyphens, and take ragged over both.
- **Let the rag be a rag.** In ragged text the word spaces are fixed and the lines end where they end. This hard rag, with no hyphenation beyond the hyphens the words already have, is better than the mechanical ripple software makes by hyphenating and adjusting. Only a very narrow measure needs hyphenation to keep the edge from tearing. Step in by hand where the edge distracts: a line far shorter than its neighbors, an accidental shape, a short word stranded at a line end, a single word as the last line (`text-wrap: pretty` where supported).
- **Break headings by sense.** In a heading or other short text, turn hyphenation off, balance the lines (`text-wrap: balance`), keep an article or preposition with the word it serves, and never leave one word alone on the last line.
- **Centered text is for short things:** a title, an invitation, a few lines. Reading text centered loses the left edge the eye returns to.
- **Do not stretch space to reach an edge.** In a contents list or a price list, a title at the left and its number far away at the right, joined by a row of dots, makes the eye travel for nothing. Set the number next to its title, or keep the measure short enough that the two sit close.

## Hyphenation and breaks

Where hyphenation is on, as in justified text or a very narrow column, it needs the text's language declared (`lang`, with `hyphens: auto`), since the break points are the language's. An engine that exposes the limits below should be told them (`hyphenate-limit-chars` and its relatives where supported).

- Leave at least two characters behind and take at least three forward.
- Do not leave the stub of a hyphenated word, or any word of fewer than four letters, as a paragraph's last line.
- No more than three hyphenated lines in a row.
- Hyphenate a proper name only as a last resort.
- Keep short numerical expressions together: 6.2 mm, page 3, 4 × 4, a range of figures. Use no-break spaces, and where there is no space to replace, as in a close-set range, forbid the break (`white-space: nowrap`).
- No more than two lines in a row beginning with the same word.
- Never start a page or column with the last line of a paragraph (`widows`). A first line alone at the foot of a page is acceptable.
- Do not break a word where the text is interrupted, as at the foot of a page before a figure.
- Balance facing pages by moving single lines from one to the other. Adding lead or stretching word space to fill a page damages the text to save the layout.
- Never leave a heading at the foot of a page or column with none of its text beneath it (`break-after: avoid`).

Any of these gives way when keeping it would make the text read worse.

## Paragraphs

- **The first paragraph after a heading starts flush left.** An indent marks a pause between paragraphs, and after a heading there is nothing to pause from.
- **Mark later paragraphs one way.** In continuous text, such as an article, an essay, or a book, indent the first line: one em or one line height is usual, half an em the least, and more than three ems tatters the edge (`p + p { text-indent: 1em }`). In short or broken text, such as a letter, a memo, documentation, or interface copy, block paragraphs separated by a white line read as crisp. In a long text they turn it into fragments.
- **One or the other.** An indent and a white line together say one thing twice, and as with block quotations one device is enough.

## Quotations and verse

- **A block quotation needs one distinguishing device:** an indent, a smaller size, or italic. One is enough. Use the paragraph indent for it where that is modest, and keep the text leading where you can.
- **Space before and after it,** a white line or half-line, sized so the text returns to its rhythm.
- **Verse keeps its own lines.** Set it flush left and ragged right, then indent the whole or center the block on its longest line. Never center each line, and never re-break a poet's lines to fit the measure.

## Lists

- **Let position do the work.** Hang the bullet or number in the margin, or indent the items, so the text of every item aligns. Position already says "list", so the markers need no extra periods or parentheses.
- **Use a real marker:** a bullet, a midpoint, a numeral, or a true dash where the house style prefers one. A hyphen or an asterisk typed in front of the item is a typewriter substitute.

## Tables

A table is text to be read. Edit it before setting it, since a table that was not planned to be readable cannot be rescued by its type.

- **All text horizontal,** column heads included.
- **No small or condensed type to make it fit.** A table is set in type made for reading. Cut columns, shorten heads, or split the table instead.
- **As little furniture as possible.** Rules, boxes, and tints are needed far less often than software supplies them. Where a guide helps, run it in the reading direction, which is along the rows in most tables. A rule at the outer edge of a table separates the table from nothing. White space between columns and rows does most of the work.
- **Align for comparison.** A column of words aligns flush left, and the columns of figures after it flush right or on the decimal point, with tabular figures (`font-variant-numeric: tabular-nums`). A list of pairs, such as a contents list, reads best with the two columns set against each other, the left flush right and the right flush left. Many columns in many alignments make chaos, so when they multiply set them all one way.
- **On a narrow screen** a table that cannot lose a column scrolls sideways inside its own container. That keeps its type at reading size, where shrinking the type would not.

## Figures

Figures here are numerals. A complete font carries several sets.

- **Text figures everywhere except among full capitals** (`font-variant-numeric: oldstyle-nums`). They have ascenders and descenders like lower case and sit in a sentence as words do. They suit dates, prices, addresses, and almost everything else. Titling figures stand as tall as capitals and shout in the middle of a line.
- **Titling figures with full capitals** (`lining-nums`), so that a number in a line of capitals matches its neighbors.
- **Tabular figures in columns, proportional figures in text.** Tabular figures share one width so that columns align, and in a sentence the same widths leave gaps around every 1. On screens, use tabular figures also for numbers that change in place, such as timers and counters, so the layout does not shake.
- **With small capitals, use text figures.**
- When the font has no text figures, use the figures it has.

## Capitals and small capitals

- **Abbreviations and acronyms in running text go in letterspaced small capitals** (`font-variant-caps: all-small-caps` with letterspacing), so that a page full of NATO and HTML does not look pocked. Two-letter geographical abbreviations and initials standing for a person's name stay in full capitals.
- **Only true small capitals.** They are drawn for the purpose, with the weight of the lower case. Capitals shrunk by software come out thin and cramped beside the text. If the font has none, leave the capitals at full size (`font-synthesis: none` stops the browser faking them). In a sturdy typeface with a large x-height, full capitals disturb the line much less in any case.
- **Words made from acronyms go in lower case** once the language has absorbed them, as with laser and radar.

## Ligatures

- **Keep the standard ligatures on** where the typeface needs them, as where f would otherwise collide with i or l. They are on by default in most engines.
- **Ornamental ligatures are a costume.** Leave discretionary and historical ligatures off unless the text is of the period and kind that calls for them.
- **Turn ligatures off in letterspaced text,** where a fused pair among spaced letters reads as an error (`font-variant-ligatures: none`).

## Notes

- **Choose the form by use.** Sidenotes are the easiest to find and read. Footnotes work when short and few. Endnotes can run to any length and cost the reader two bookmarks. On screen the same choice is between margin notes, notes that open in place, and a list at the end.
- **Sizes.** Footnotes rarely need more than 8 or 9 pt, and endnotes 9 or 10. Text at 10 pt with footnotes at 8 is a typical pairing. Sidenotes may run up to the text size.
- **A superscript in the text, a full-size number in the note.** In the text the reference is an aside. In the note it is what the reader is looking for, so set it at the note's size, hung in the margin if possible.
- **Number so no one has to hunt:** one sequence through the document where possible.

## Screens

- **The reader shares control.** People set their own default size, zoom, and sometimes typeface. Define sizes and spacing in relative units (`rem`, `em`) from the reader's default, so the system scales whole and its proportions survive. Fixing the root size in pixels overrides a setting the reader chose because they needed it.
- **Name fallbacks that keep the proportions,** and look at the page in them. A fallback font with a different x-height changes the apparent size and the line breaks (`font-size-adjust` and `size-adjust` narrow the gap). Small caps, text figures, and other features vanish with the font that had them, so a role that depends on one needs a form that survives without it.
- **Size, measure, and leading stay the typographer's job** whatever the reader changes, so check the page at the narrowest and widest widths it will meet.
