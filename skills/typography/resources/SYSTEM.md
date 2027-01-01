# The type system

A type scale is the list of sizes on offer. A type system is the few sizes chosen from it and the role each plays, together with the typeface, weight, and spacing of every role. The system is the design, and the scale is only where its sizes came from.

## Typefaces

- **Start with one family.** Most pages and most whole documents can be set well in a single family with an upright and an italic, a couple of weights, and with luck small caps and both kinds of figures. One family gives variety and unity together.
- **Add a second only for a job the first cannot do.** A display typeface against a text typeface, a sans serif for labels and tables beside a serif for reading, a monospace for code. Each typeface has one job and keeps to it. Two is the working limit and three the outside, for a deliberate art direction. Handed five brand typefaces, use the best one or two.
- **Count every font.** Each weight, width, and style in use is a font, and each has to be needed. Bold is no default. It flags a headword, a list label, or a small heading, and used freely it shouts.
- **Choose in this order.** First a good typeface: well drawn, evenly fitted, complete. Second one good for the task, since long reading, small interface text, and display make different demands. Third one sympathetic to the subject. Never a costume: a typeface with bicycle spokes in its O makes a book about cycling slower to read. A typeface chosen for novelty is being asked to supply the interest the design lacks. Aim to be good before aiming to be original.
- **Prefer a workhorse with all its parts** to a library of partial typefaces. Before committing, check that the family has what this text needs: a true italic, the weights the roles call for, text and titling figures, tabular figures if there are tables, small caps if the text is full of acronyms, and every accented letter and symbol in the text's languages and names. A glyph the font lacks arrives from a fallback font and makes a patchwork. Where no tool lists a font's features, render a line with the feature switched on and off and compare.
- **Suit the conditions.** At small sizes and on coarse screens, typefaces with low contrast, a large x-height, open counters, and sturdy serifs or none survive. Delicate high-contrast typefaces such as Bodoni and Didot do not. Where a family comes in optical sizes, use the cut made for the size in hand: the text cut at reading sizes, and the display cut only at true display sizes, since at anything less it turns spindly.
- **Mind what the typeface carries.** A typeface brings its period and culture with it. Check that they do not contradict the text. Where a text is tied to a time, a place, or a tradition, prefer a typeface with a real connection to it over one with a matching name.
- **Use what there is, well.** When the only typeface available is a plain default, do not dress it as something else. Set it plainly and set it superbly: modest sizes (one, ideally), capitals well spaced, lines well leaded, the measure right, the proportions exact, so that the quality of the setting carries the page. Offered several unrelated defaults, choose one and ignore the rest.

## Pairing

- **Contrast on the surface, kinship underneath.** Two typefaces on a page must differ at a glance: serif against sans serif, text against display, light against heavy. Near-twins, such as two humanist sans serifs or two similar old-style serifs, look like one typeface gone slightly wrong, so make the contrast as plain as you can. Under the contrast the two should share a skeleton, an inner structure. Contrast without that kinship is only a quarrel. Four typefaces found everywhere (Baskerville, Helvetica, Palatino, Times) make poor company for one another, because each rests on a different idea of what a letter is.
- **Read the skeleton in four marks.** Axis: extend the thick strokes of an o or e into a line. A tilted axis means a humanist typeface, written with a broad pen, and an upright axis means a rationalist one, drawn. Aperture: how open the c, e, a, and s are. Contrast: how far the thick and thin strokes differ. Proportion: the x-height against the capitals and the length of ascenders and descenders. Good pairs share a lineage: Syntax, a sans serif built on Renaissance forms, with Garamond, Sabon, or Minion; Futura with a Bodoni, since both seek geometric purity; Helvetica with Clarendon; Frutiger with Méridien, by the same designer. A family designed with matching serif and sans serif, or two typefaces by one designer, starts ahead.
- **Display reinforces text.** A titling typeface should echo or exaggerate the text typeface and never contradict it. Bodoni over Baskerville works, because Bodoni exaggerates what Baskerville already is. Over Garamond or Bembo, whose contrast is low and whose structure comes from the pen, it has little promise. The less closely two typefaces are combined, the more structural difference they can bear, which is why a bold borrowed from another family can work as an occasional flag.
- **Match by eye when typefaces share a line.** The closer two typefaces sit, the closer they must agree in color and x-height. Adjust the size of the visitor until its x-height matches by eye. A monospace inside body text is the everyday case, and `font-size-adjust` makes the match by rule. The goal is an optical match and the numbers will not be equal.
- **Keep a family whole, and a word.** The upright of one family set with the italic of another rarely succeeds, and small caps borrowed from a second typeface more rarely still. The famous exceptions were redrawn to fit. Never let one word draw its letters from two typefaces.

## Sizes

- **Start from the reading size** and set it for the medium and the reader. Every other size is defined in relation to it.
- **Three to five sizes for the whole work.** A product of more than a hundred screens can run on five. Start with one size and add others slowly, each distinct from the rest and related to them.
- **Take them from one scale, and skip steps.** The sizes should be related, so draw them from one series: the traditional 6 7 8 9 10 11 12 14 16 18 21 24 36 48 60 72, a golden-section series such as 8 13 21 34 55, which is enough alone for many tasks, or the two-stranded series that weaves it with its double, 6 8 10 13 16 21 26 34 42 55 68. Then use few of its steps. A size in use should be unmistakably larger than the one below it, as 14, 36, and 114 px are. As a working guide the golden-section step, about 1.6 times, is the least between ranks, and display sizes go much further.
- **Merge what is close.** A level that moves up by a pixel, or from 20 to 23, did not need a size. Return it to the size below and distinguish it another way or not at all.
- **One small size is the exception.** Text set apart by its place, such as a note, a caption, or a label, may sit one modest step under the reading size, as footnotes at 8 pt sit under 10 pt text. That is one more size and not the bottom of a ladder. A 12 px label in capitals beside 14 px body text is the same move, since capitals look larger than mixed case at the same size and the step down makes the two look equal.
- **Large type is set differently.** As the size goes up, the weight should come down slightly, the letterfit and word spaces tighten, and the leading tightens, even below the type size for a short title, so long as ascenders and descenders do not collide. Small type wants the reverse: a looser fit and wider word spaces.

An illustration, not a prescription. Four sizes from the doubled series carry five roles:

| Role | Size | Set as |
| --- | --- | --- |
| Small: captions, notes, labels | 13 | regular; labels in letterspaced capitals |
| Text | 16 | regular, with italic for emphasis |
| Subhead | 16 | bold, more space above than below |
| Heading | 26 | regular |
| Display | 68 | light, tight leading, one to five words |

## Hierarchy

- **As many levels as the text has, no more and no fewer.** Count them in the content before designing them.
- **Change one parameter at a time.** The next level differs from the text font in one thing. Weight: bold in upper and lower case at the text size. Style: italic. Case: letterspaced small caps, or letterspaced capitals, at the text weight and size. Size: the text typeface larger, in the text weight. Position: centered, flush left, in the margin, or run into the first line. Six levels can be built from one family by these means. A compound jump, straight from regular lower case to large bold italic capitals, spends the whole range on one step and leaves nothing for the next.
- **Size comes last.** Try the other parameters first and keep size for the top of the hierarchy, where the jump can be large. Lower levels are made at the reading size.
- **Space and position rank too.** A heading belongs to what follows, so it never takes less space above than below. Set headings all centered or all flush left. Mixing the two at random confuses the order, and if both appear the odd one goes at the top or the bottom of the hierarchy. A heading set in the margin gains prominence without size.
- **Do not let titles oppress the text.** When a title is larger than the text, lighten it with a light weight, a titling cut, or a tint. Poise matters more than size, and poise is made of white space.
- **Mark where the text begins.** After a heading, starting flush left is enough. Where the text opens with no heading, or on a busy page, it needs a flag: a large initial, or a first phrase in small caps or bold.
- **Keep emphasis in the background.** Italic is the normal emphasis inside a sentence and bold is a flag for scanning. Punctuation after a bold word stays in the text weight, and punctuation with italic is italic. Use one device at a time.

## Display

Display type is meant to be seen before it is read: a hero line, a cover, a poster, a section opener. These rules hold there and nowhere else.

- **One to five words.** Set large, a title of a dozen words turns into texture, loses its rank, and goes unread. Put one to five words at display size and the rest of the thought in a line beneath at a reading size.
- **Commit.** The failure in display is mildness: slightly big, slightly bold, safely placed. Choose one idea and carry it all the way, whether a word at enormous size, type cropped by the edge, rotated, overlapping an image, or repeated. When unsure how far the user wants to go, build the committed version and name the quieter one. Retreating from a strong idea is easy, and a mild one leaves nowhere to go.
- **A few techniques, not all of them.** Two or three are enough for a project, and every technique at once makes a monster of parts. Choose a few and use them throughout.
- **The idea comes from the text.** A display move belongs when it says something the words say. Size with nothing behind it is only noise. A title also carries the character of what it introduces, so a reserved text wants a reserved title.
- **White space is the other half.** A line or two with taut, balanced space around it has more presence than a full page.
- **Reading text stays calm.** Whatever the display does, text meant to be read follows [SETTING.md](SETTING.md) untouched. Attention drawn must be given back.
