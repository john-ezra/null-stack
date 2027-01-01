---
name: typography
description: Choose, set, and review type using The Elements of Typographic Style. Use when styling the text of a page, interface, document, slide, or PDF, when choosing or pairing typefaces, when defining or auditing font sizes, weights, line height, spacing, or heading hierarchy, or when reviewing typography in a design, stylesheet, or PR. Typographic craft, not layout engineering or copywriting.
disable-model-invocation: false
---

# Typography

Everything here serves one goal: **the reader takes in the text, its tone, and its structure without having to think about the type.** Type can catch a reader's attention at the start, and after that it should stay out of the way of the words. Each rule here and in the reference files carries its reason and reaches only as far as that reason does. Where the reason is absent, set the rule aside on purpose and say so. Never break one by neglect.

## The model

Three commitments govern the whole and three govern the detail.

- **The text decides.** Do no styling until you know the text. Its tone, its length, how it will be read (straight through, scanned, glanced at), and the kinds of element it holds determine the typography. A look chosen first and filled with text afterwards fits nothing. Each kind of element gets one form, used wherever that kind appears. What belongs together sits together: a caption by its picture, a heading at least as near the text it heads as the text before it, a note where its reference is.
- **Few means.** One typeface family, a handful of sizes, as few weights as the text needs. Every typeface, size, and weight is a means, and each must do a job that nothing already present can do. Begin with one typeface in one size, and make additions one at a time. A problem that seems to call for another typeface or size is usually asking for better use of the ones in hand. A few parts can be held consistent across a hundred screens. Thirteen sizes cannot, and every addition weakens the distinctions already made.
- **The same, or clearly different.** Elements of one kind look identical. Elements that differ can be told apart at a glance, with no comparing. A near-difference (20 px beside 23 px, two similar sans serifs, a block almost centered) carries no meaning and reads as a mistake, so remove it or enlarge it. Sizes therefore move in big jumps, paired typefaces contrast plainly, and each level of a hierarchy steps away from the next by one decisive change in place of several timid ones.
- **Even color.** Color is the gray a block of text makes when you stop reading and look at it. In text meant for reading it should be even, with no rivers, dark knots, or pale lines. Four things set it: which typeface you use, and how much space you leave between letters, words, and lines. They act together, so after changing one, check the other three.
- **Leave the letters alone.** A typeface is someone's finished work. Do not stretch, squeeze, slant, embolden, or outline it by software. Do not fake a bold, an italic, or small caps the family lacks. Do not letterspace lowercase text to fill a line. When copy does not fit, change the design (the wording where it is yours to change, the size, the measure, the layout) and leave the letterforms as drawn.
- **The small things are the work.** Quotation marks, dashes, figures, spaces, the footer, the form label, the table, the page number. Readers judge the whole by these without knowing it, and typewriter habits and software defaults survive longest there.

## A type decision is never local

The characteristic failure, for people and far more for agents, is the isolated decision: styling the component in front of you with a size, weight, or typeface picked for it alone. Each choice is defensible, and the sum is a product with fifteen sizes and no hierarchy.

- **Find the system first.** Before styling anything, read what the project already has: design tokens, theme files, stylesheet variables, the styles of existing pages. That is the system, whether or not anyone wrote it down.
- **Fit new elements to existing roles.** A new element takes the role nearest its job and looks exactly like every other element in that role, with no adjustment for the occasion.
- **Extend the system, never the instance.** When no role fits, add a role to the system, in the place the system lives, named for its job, and tell the user you added it. Corrections work the same way: fix a size or spacing fault once, in the role's definition, and never on each element that shows it.
- **Where there is no system,** or only a pile of one-off values that map to no roles, new work starts by making one, as below. A small change to such work matches the nearest values already in use and reports that the work has no system. Rebuilding it is a job to offer, and to start only when asked to fix the typography as a whole.

## Designing

For a new page, product, or document, or a restyle of one.

1. **Read the text and the brief.** Note the medium, how the text will be read, what must be kept (brand typefaces, an existing design system, the fonts available and what they contain), and the languages and names the text includes.
2. **List the kinds of text:** title, each heading level the content has, body, captions, labels, notes, quotations, lists, tables, code, navigation. Take the number of heading levels from the content, and do not invent or merge any.
3. **Choose the typeface and fix the sizes,** then give every kind of text its role: typeface, size, weight, style, case, letterspacing, leading, and the space around it. [SYSTEM.md](resources/SYSTEM.md) holds the rules.
4. **Set the reading text:** measure, leading, alignment, paragraphs, lists, tables, figures. See [SETTING.md](resources/SETTING.md).
5. **Put in the right characters.** See [CHARACTERS.md](resources/CHARACTERS.md).
6. **Shape the page** where the work has pages of fixed size. See [PAGE.md](resources/PAGE.md).
7. **Record the system** as named roles where the project keeps such things (tokens, a theme, a stylesheet's custom properties), so the next change reuses it.
8. **Look at it,** as the next section says.

## Look at it

Typography cannot be checked by reading the source. Render the work at its real size on its real medium, or as near as you can get (a screenshot at actual pixel size, a PDF page at 100%), with real text: the longest title, a long paragraph and a one-line paragraph, numbers, a name with accents. Look at the whole first and then closely.

- Does the eye land where the text begins, and is the order of importance plain before reading a word?
- Is the reading text an even gray, with lines neither too long to return from nor crowded together?
- Is every difference on the page either absent or obvious?
- Do lines break well, with no one-word last line, no badly split heading, no ladder of hyphens?
- Does anything collide, and is any glyph set in a fallback font?

When you cannot render it, say the typography is unverified. Do not describe how it looks.

## Reviewing

A review or audit of existing typography reports findings and changes nothing unless asked.

- **Take the inventory first.** List every distinct typeface, size, weight, style, leading, letterspacing, and case transform in use, with a count and where each appears. Search the stylesheets and tokens, and where you can, read the computed styles of the rendered page with a short script over its text elements or the browser's inspector, since source and result differ. Record the font each element is drawn in as well as the one asked for, because a family the device lacks is replaced silently. The inventory is usually the main finding, such as eleven sizes where the content has four roles.
- **Map values to roles.** Group the values by job. Flag sizes within a step of each other, values used once, one role rendered two ways, and any typeface or weight with no job of its own. Propose the collapsed system as a table from each present value to the role that replaces it.
- **Then check the rendered pages** against the references that apply: SETTING.md for the reading text first, then SYSTEM.md for typefaces and hierarchy, then CHARACTERS.md for the text itself, and PAGE.md only where the pages are of fixed size.
- **Each finding** names the place, the rule it breaks with that rule's reason, and the specific change (the value, the character, the property). Faults of one kind make one finding with its places listed. Put first what costs readers most, which is usually the reading text. A page where nothing fires gets "No typographic findings".
- **When asked to fix what a review found,** the collapsed system is the fix. Build it as under Designing and apply it. Make the changes that are typesetting, and list beside the result the ones that are the user's to decide, as the section on whose decision sets out.

A narrower question (is this line too long, which of these two fonts, how should this table be set) gets a direct answer from the relevant reference, without the inventory.

## Whose decision

- **Typefaces that cost.** A typeface that must be bought, licensed, downloaded, or added to the project as a dependency is a recommendation to the user, with the reason, the price or license, and what it adds to the page's weight. Work with the fonts already available until the user answers. Available means available to the reader. On the web a font installed on the machine you are working on reaches nobody else unless the project ships it, so design with the fonts the project ships or with families its readers' devices carry, and look at the result in the fallback as well. Check a font's license before altering its file by subsetting, converting, or editing.
- **The user's words.** Putting in the character the writer meant, a real apostrophe or a real multiplication sign, is typesetting and yours to do in typeset output. Changing wording, spelling, punctuation, or capitals typed into the text is editing, and so is changing which level a heading has. Propose those and leave the text as given until the user answers. Case applied by the styling is yours. A title too long for display is the common case: offer a shorter title with the rest in a line beneath, and meanwhile set the given one at the heading size, where its length does no harm.
- **Brand and house rules.** A brand guide, a design system, or a style guide outranks the defaults here. Work inside it and choose the best of what it allows, since using two of a brand's five typefaces still obeys the brand. Report where it forces a fault, such as a brand typeface with no italic.

## Reference files

- [SYSTEM.md](resources/SYSTEM.md): read when choosing or pairing typefaces, fixing sizes, building a hierarchy, or setting display type.
- [SETTING.md](resources/SETTING.md): read when setting or checking text meant to be read: line length, leading, spacing, alignment, paragraphs, lists, tables, figures, capitals, notes.
- [CHARACTERS.md](resources/CHARACTERS.md): read whenever text goes into typeset output. It lists the characters that typewriter habits get wrong.
- [PAGE.md](resources/PAGE.md): read when the work has pages of fixed size, such as print or PDF.

The references name CSS properties as handles for the rule beside them. The rule holds in any medium, so find the equivalent handle where the medium is not CSS.

> Distilled from Robert Bringhurst, *The Elements of Typographic Style* (version 3.0, 2004), and Adrian Somoza's video on nine typography fundamentals.
