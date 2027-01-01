# Portable Markdown (PMD) 0.1

Status: draft. Anything here may change before 1.0.

A PMD file is one UTF-8 text file that holds a document's content, styles, assets, page layout and signature. A program reads its structure directly, with no extraction step, and a person can read the raw text.

Version 0.1 specifies the container and the body dialect. The style and layout sections are specified in `LAYOUT.md`, which is proposed for 0.2. The signature section is reserved: a parser keeps its text and does not interpret it.

## 1. Encoding

- UTF-8, with no byte order mark. Bytes that are not UTF-8 are an error, and so is a byte order mark.
- Lines end with LF. A carriage return anywhere in the file is an error. A valid file holds no other control character but the tab (section 4).
- The file extension is `.pmd`.

## 2. Container

```
%PMD-0.1
%PMD:meta
title: Example
%PMD:body
# Example

Hello.
%PMD:end
```

The first line is `%PMD-<major>.<minor>`, two whole numbers with no zero before another digit. After it, every line that begins with `%PMD:` is a section marker, wherever it appears. Sections can therefore be found without parsing what is inside them. A section's content is the lines between its marker and the next marker. The line feed that ends the last of them is not part of the content, so a section whose content ends with a line feed has an empty line at its end.

The first marker is on the second line of the file. A marker is written as the table shows it, with one space before each argument and nothing after the last. Sections appear in this order:

| Marker | Required | Content |
|:--|:--|:--|
| `%PMD:meta` | yes | Metadata |
| `%PMD:body` | yes | The document |
| `%PMD:style` | no | How the document looks (`LAYOUT.md`) |
| `%PMD:asset <id> <media-type> <encoding>` | no, repeatable | One embedded file |
| `%PMD:layout` | no | Where layout put every word and box (section 10 of `LAYOUT.md`) |
| `%PMD:form` | no | The values of the form fields |
| `%PMD:comments` | no | What readers wrote about the document |
| `%PMD:signature <arguments>` | no | Reserved. The arguments may be left out, and the space with them |
| `%PMD:end` | yes | Nothing. It is the last line, followed by a newline |

No content line may begin with `%PMD:`. In body text, write `\%PMD:`. A code block shows such a line in the same way (section 3.1).

### 2.1 Meta

One `key: value` entry per line, and no line without one. The line starts with the key, which matches `[a-z][a-z0-9-]*`, and the colon follows the key directly. A value is the rest of the line, trimmed of spaces and tabs, and is not empty. The space after the colon may be left out. Keys may repeat, and order is kept.

These keys have a fixed meaning. Any other key may be used, and has none.

| Key | Value | Entries |
|:--|:--|:--|
| `title` | The document's title. | At most one |
| `author` | One author. | Any number, one per author |
| `date` | The date of the document: `YYYY-MM-DD`, optionally followed by a time and a zone, as in `2026-10-05T14:30:00Z` or `2026-10-05T14:30:00+02:00`. | At most one |
| `lang` | The language of the body, as a language tag such as `en` or `pt-BR`. | At most one |
| `subject` | What the document is about, in a sentence. | At most one |
| `keyword` | One keyword or phrase. | Any number, one per keyword |

A date is a real date of the Gregorian calendar, which holds here for every year from 0000 on. A time has hours, minutes and seconds, from `00:00:00` to `23:59:59`, and no fraction of a second. A time needs a zone: `Z`, or `+` or `-` with hours and minutes, from `00:00` to `23:59`. `T` and `Z` are capital letters. A language tag is checked for its shape only: two or three letters, then any number of parts of one to eight letters or digits, each after a hyphen. The letters and digits are those of ASCII.

### 2.2 Assets

An asset id matches `[a-z0-9][a-z0-9._-]*` and is unique in the file. The media type is two names with a slash between them, such as `image/png`. Each is written as [RFC 6838](https://www.rfc-editor.org/rfc/rfc6838#section-4.2) says, and there are no parameters after them. The case of the letters does not count: `font/TTF` is `font/ttf`. The encoding is one of:

- `utf8`: the content is the asset's text, as written.
- `base64`: standard alphabet, padded, with zeros in the bits that are left over before the padding. Line breaks are ignored.

The body refers to an asset as `asset:<id>`. The case of the letters in `asset:` does not count, as [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986#section-3.1) says of every scheme, but in the id it does: `ASSET:logo` is `asset:logo`, and `asset:Logo` names no asset.

### 2.3 Form

The body can hold form fields (section 3.4). The form section holds what was filled in: one `name: value` entry per line, written as a meta entry is, with at most one entry for a name. A field with no entry is empty.

| Field | Value |
|:--|:--|
| `:field` | The text typed into it, on one line. |
| `:check` | `yes` if the box is ticked, `no` if it is not. |
| `:choice` | The `value` of the one that is chosen. |

```
%PMD:body
Name: :field{name=full-name}

:check{name=terms} I accept the terms.

Size: :choice{name=size value=s} small :choice{name=size value=l} large
%PMD:form
full-name: Ada Lovelace
terms: yes
size: l
```

Filling in a form changes the form section and nothing else. The body, the style and the assets stay the same bytes, so the pages do not move, and a program reads the answers without looking for them in the text. A file with a layout section is the exception: the section repeats the answers as the pages show them, so it is recorded again or taken out (section 10.3 of `LAYOUT.md`).

The box of a list item (section 3.1) is no form field. It has no name and no entry in the form section: its author ticked it, in the body, and to tick it is to change the body.

### 2.4 Comments

The comments section holds what readers have to say about the document: notes, questions, replies and highlighted passages. It is written in the syntax of the body (section 3) and holds `comment` directives and nothing else, one for each comment. The content of the directive is the comment's text. A definition (section 3.1) in the comments section names its target for the comments, and one in the body for the body.

```
%PMD:comments
::: comment {#c1 at=12 quote="up 12%" by="Sam Lee" date=2026-10-06}
Is this before or after returns?
:::

::: comment {re=c1 by="Jane Doe" date=2026-10-07}
After returns. See [the method](#method).
:::

:: comment {at=3 quote="every region" by="Sam Lee"}
```

| Attribute | Meaning |
|:--|:--|
| `by` | Who wrote the comment. Every comment has one, and it is not empty. |
| `date` | When it was written, as the `date` meta key is written. |
| `at` | The comment is about the block that starts on this line of the body. Line 1 is the line after `%PMD:body`. Where several blocks start on one line, as a list and the first paragraph of its first item do, it is the innermost of them. A list item and a row of a table are not blocks. |
| `quote` | The comment is about this passage of the block named by `at`: the first place where the block's text has exactly these characters. It is not empty. A viewer highlights the passage. |
| `re` | The comment is a reply to the comment with this id. A reply has no `at` and no `quote`. |

A comment with neither `at` nor `re` is about the whole document. A comment with no content, written as a leaf directive, is a highlight when it has a `quote`.

A `quote` needs a block that is a paragraph, a heading or a table. The table in a `table` directive starts on a line of its own, and `at` names that line and not the line of the directive. In a table, the cells are searched one after another, the header row first, and the passage is in the first cell that has it. The text of a paragraph, a heading or a cell is:

- the characters of its text and of its code spans, without any markup;
- with every run of spaces, tabs and line ends as one space, also where one is written by its name or its number, such as `&#10;`, and no space at the start, at the end, or on either side of a hard break;
- with a hard break as a line feed (U+000A);
- with each image, form field and page reference as one object replacement character (U+FFFC).

A quote holds neither of those two characters, so a passage never runs across a hard break, an image, a field or a page reference.

Comments are a layer over the document. Adding, changing or removing one changes the comments section and nothing else, and no comment moves a line or a page. A file with a layout section is the exception, as it is for a form: the section holds the places of the comments (section 10.3 of `LAYOUT.md`). A comment cannot hold a form field or a page reference (`bad-comment`). A `comment` directive in the content of a comment has no meaning.

## 3. Body

The body is Markdown, with tables, attributes and directives added. Its Markdown is that of [CommonMark 0.31.2](https://spec.commonmark.org/0.31.2/): what CommonMark gives a reading, the body is meant to read the same way. Version 0.1 does not do so everywhere. Sections 3.1 to 3.3 say what it reads, and section 3.6 lists where that differs from CommonMark. Every body has exactly one reading. Where Markdown habits commonly produce something other than what the author meant, PMD reports an error instead of guessing.

### 3.1 Blocks

A block starts at the first column of its container. Blank lines separate blocks.

| Block | Syntax |
|:--|:--|
| Heading | `#` to `######`, then a space or a tab and text, or nothing. A run of `#` at the end of the line, after a space or a tab, closes the heading and is no part of its text. An attribute block may end the line, after such a run if there is one. Or the lines of a paragraph over a line of `=`, for level 1, or of `-`, for level 2: the line is of any length, and an attribute block may end the last line of the text. |
| Paragraph | Consecutive lines of text. |
| Code block | Three or more backticks or tildes and an optional info string, closed by a line of at least as many of the same character. With no such line the block ends where what holds it ends, as in CommonMark: a quote, a list item or the body. The document is then not valid (`unclosed-fence`, section 4). After backticks the info string holds no backtick. In the info string, escapes and characters by name or by number are read as in text. Or lines indented by four spaces or more, where no paragraph is open: such a block has no info string. |
| Quote | Lines beginning with `>`. The content is blocks. |
| Bulleted list | Items beginning with `- `, `* ` or `+ `. An item that begins with another of the three starts another list. |
| Ordered list | Items beginning with one to nine digits and `. ` or `) `. The first number is the list's start. An item with the other of the two marks starts another list. |
| Table | Rows that start and end with a pipe. One row is a delimiter row such as `\|:--\|--:\|`, which sets the column count and alignment. The rows straight above it that have as many cells as it has are header rows, and there is at least one. An attribute block may follow the last pipe of any other row, if that pipe ends a cell. |
| Rule | Three or more hyphens, asterisks or underscores, all the same, and nothing else on the line but spaces or tabs between them or after them: `---`, `***`, `_ _ _`. |
| Directive | `::: name {attributes}`, closed by a line of three or more colons. The attributes may be left out. The content is blocks. Directives nest. |
| Leaf directive | `:: name {attributes}` on one line, with no content. The attributes may be left out. |
| Definition | `[name]: target "title"` at the start of a paragraph. It gives a name to a target, for the links and the images by reference of section 3.3. It is no block of the document, and nothing of it is shown. A document with one that no link and no image names, or with a second one of a name, is not valid (section 4). |
| HTML | A line that starts as an HTML block of CommonMark starts: with a tag such as `<div>` or `</div>`, with `<!--`, with `<?`, with `<!` and a letter, or with `<![CDATA[`. The block is its lines as they are written. A document that holds one is not valid (section 4). |

Rules that differ from CommonMark:

- **List items:** the content of an item starts where its text starts on the line of the marker, one to four spaces after it, and the lines after the first are indented as far as that: by two spaces under `- a`, by three under `1. a`, by four under `-   a`, and by as many more as there are before the marker. If nothing follows the marker on its line, the content starts one space after it, on the next line: an item starts with one blank line at most, and a second ends it with nothing in it. A line that is indented less than the content is not in the item, unless it goes on with a paragraph. A line of only spaces is a blank line of the item, and in a code block of the item it keeps the spaces it has beyond that indentation.
- **Boxes:** a list item has a box if its content starts, on the line of the item's marker, with `[ ]`, `[x]` or `[X]`, and a space, a tab or the end of the line follows: `- [ ] to do` and `1. [x] done`. It is the task list item of GitHub Flavored Markdown. With an `x` the box is ticked. With a space it is not, and a tab between the brackets counts as the space. The box and the spaces and tabs after it are no part of the item's text. What follows them on the line starts a paragraph, whatever it starts with: after a box, `# a` is text and no heading, `> a` is no quote, `- a` is no item, `[a]: b` is no definition, and a second box is text. The line under it can still make a heading of that paragraph, or a table. With nothing after the box on its line, the item's blocks start on the next line, as in an item with nothing after its marker. Such an item holds its box, so a blank line does not end it. No paragraph is open in it, so a line that is indented less than the item's content is not in the item. Everything else is text: brackets on a line after the marker's, `[ ]` with no space after it, `[]`, `[-]`, two spaces between the brackets, and `\[ ]`. Brackets five columns or more after the marker are in a code block. The box is read before a link is: `[x]` at the start of an item is the box though a definition has the name `x`, and `[x](target)` and `[x][name]` are links, since no space follows the bracket. A box says something of its item, and is no form field (section 2.3): it has no name, nothing fills it in, and whether it is ticked is in the body alone.
- **Code blocks:** the text of a code block is its lines as they are written, with one exception, so that a code block can show a section marker: a line that begins with one or more backslashes and then `%PMD:` holds one backslash fewer. `\%PMD:end` is the line `%PMD:end`, and `\\%PMD:end` is the line `\%PMD:end`. In a quote or a list item the line is taken without the marks and the indentation of what holds it. The exception is for a code block between lines of backticks or tildes. In a code block of indented lines no line can be a section marker, and every line is as it is written. A line of colons in a code block is a line of its text, so a code block with no closing line takes the line that would close the directive it is in, and the directive is not closed.
- **Indentation:** one to three spaces before a block say nothing, as in CommonMark: `  # A` is a heading. So it is before the `>` of a quote, the marker of a list item, a row of a table, the line under a heading, and the lines that open and close a directive or a code block. A code block between lines of backticks or tildes whose first line is indented holds its lines without that many spaces, or without those that a line has if it has fewer. A line of a paragraph after the first may be indented by any number of spaces, which are not of its text. A line indented by four spaces or more that goes on with no paragraph starts a code block, as in CommonMark. The block holds such lines without their first four spaces, and the blank lines between them, each without its first four spaces if it has as many. It ends before a line that is not blank and is indented by less, and the blank lines before that line are not of the block. In a list item the four spaces are counted from where the content of the item starts: `-`, five spaces and `a` is an item that holds the code `a`.
- **Tabs:** where spaces indent a line, or follow the `>` of a quote or the marker of a list item, a tab stands for the spaces that reach the next column that is a multiple of four, as in CommonMark. A line that starts with a tab is indented by four spaces, and `-`, a tab and `a` is a list item whose content starts in the fifth column. A tab is not replaced: in a code block it stays a tab, but for one of which a part is the indentation that the block or its list item takes away, and what is left of that one is spaces.
- **Rules:** a line that can be a rule is one, and no list item: `- - -` and `* * *` are rules. Straight under a line of a paragraph, a line of hyphens makes a heading of the paragraph instead.
- **Paragraphs:** a paragraph ends at a blank line or at the start of any other block. An ordered list interrupts a paragraph only if it starts at 1, and a list item with nothing after its marker does not interrupt one.
- **Lines that go on:** a line of a paragraph need not repeat the `>` of the quote or the indentation of the list item that holds the paragraph, as in CommonMark. If the line starts no other block, the paragraph goes on with it: after `> a`, the line `b` is in the quote. Any list item starts there, also one that would not interrupt a paragraph: after `> a`, the line `2. b` is a list. A line of `=` or of hyphens that is written so makes no heading, and a row of a table is not written so. A line of `=` or of hyphens that has the marks makes a heading of the whole paragraph, with the lines that lack them: `> a`, `b` and `> ===`.
- **Tables:** a table is the table of GitHub Flavored Markdown, written with a pipe at the start and at the end of every row. It needs a delimiter row and, straight above it, a row with as many cells as the delimiter row has, and each of the two has a pipe. The rows straight above that row that start and end with a pipe and have the same number of cells are header rows too, and what is above the header rows is a paragraph. A delimiter row with no such row above it starts no table: it is a line of text, as in GitHub Flavored Markdown. A line that can start a list item, such as `- | -`, is no delimiter row. Once a table has its delimiter row, a later row of dashes is a row like any other. The table goes on to the first blank line, or to the first line that starts another block or is indented as a code block is, and every line before that is a row of it. A row below the delimiter row has one cell for each column, whatever it is written with: after a row with fewer cells come empty ones, and of a row with more, the cells that have no column are not read. A row or a delimiter row that is written without the pipe at its start, without the pipe at its end or without both is read as GitHub Flavored Markdown reads it: what is before its first pipe is a cell, so is what is after its last, and below the delimiter row a line with no pipe is a row with one cell. A document with a row of any of these kinds is not valid (`bad-table`, section 4). The attribute block of a row starts after the first pipe that ends a cell and has a block from there to the end of the line, so a pipe in a value of the block is no pipe of the row. The pipe that starts a row ends no cell: `| {#a}` is a row with the cell `{#a}` and no pipe at its end. Write a literal pipe in a cell as `\|`. A pipe straight after a backslash ends no cell, whatever stands before the backslash. The two are made one pipe before the rest of the cell is read, so `a\\|b` is the text `a|b`. In a code span of a cell too, `\|` is a pipe, though a backslash is an ordinary character anywhere else in a code span.
- **Definitions:** a definition is read as CommonMark says for its link reference definitions. It is a name between brackets, a colon, a target and a title, which may be left out: `[spec]: https://example.org/spec "The specification"`. The target and the title are written as those of a link are (section 3.3), but a target that is not between `<` and `>` is not empty. The target may be on the line after the colon, and the title on the line after the target. Nothing follows the title on its line, or the target if there is no title: with something after a title that has a line of its own, the definition ends before that line, and with something after anything else, the lines are no definition. The name holds 999 characters at most, with something among them that is not a space, a tab or a line end, and a bracket in it has a backslash before it. A paragraph starts with any number of definitions, and what comes after them is the paragraph, which starts on the line where its text starts. A definition does not end a paragraph: it comes first, or after a blank line or another block. Under definitions alone a line of `=` or of one or two hyphens is text, since there is nothing to make a heading of. A definition is written anywhere in the body, in a quote, a list item or a directive too, before or after what names it, and it gives its name for all of the body. It is no block, but it takes its place among them: an item that starts with a definition does not start with a blank line, and a definition between two items ends the list of the first. Of two definitions of one name, the first counts. Two names are the same if they differ in the case of their letters, by the case folding of Unicode, and in which spaces, tabs and line ends are between their words or at their ends, and in nothing else: `[ The  Spec ]` names the definition above. A backslash is a character of a name like any other, so `[a\*]` is not the name `a*`.
- **Directives:** three or more colons open a directive, and a line of three or more colons and nothing else closes the innermost directive that is open. The two numbers need not be the same. Spaces and tabs may stand after the colons, before the attributes and at the end of the line, and none has to: `:::note{.x}` opens a directive, and `::page-break` is a leaf directive. A directive with no closing line ends where what holds it ends, and the document is not valid. A line in a quote or in a list item closes no directive that is around the quote or the item. Every other line that starts with three or more colons is an error (`bad-directive`), under a line of a paragraph too: `::: Note`, `::: note some words`, and `:::` with no directive to close. So is a line of two colons and nothing else, which closes nothing. Any other line that starts with two colons and is no leaf directive is text.
- **HTML:** a block of HTML starts and ends as CommonMark says for its HTML blocks, by their seven conditions, so that every other line of the body has the reading that CommonMark gives it. A comment, a processing instruction, a declaration, a CDATA section, and a block that starts with `<pre`, `<script`, `<style` or `<textarea`, end with the line that holds their end: `-->` for a comment. A block that starts with another tag ends before a blank line. One that starts with a tag that CommonMark does not name, such as `<span>`, has the tag alone on its first line and does not end a paragraph. Nothing in a block of HTML is read: it is its lines as they are written, with the spaces that start them, and a tab in it stays a tab as it does in a code block. Two things are not as in CommonMark. A block that goes on to the end of what holds it does not hold the blank lines that come last. And in a directive, a block of HTML ends before the line that closes the directive, at the latest. PMD gives HTML no meaning. It is read so that what is around it is read as CommonMark reads it, and so that a checker can say where it is.

The name of a directive or a leaf directive is made of small letters from `a` to `z`, digits from `0` to `9`, `-`, and letters and digits that are not in ASCII, which are those that an id can have (section 3.2). It does not start with `0` to `9` or with `-`. So `note`, `page-break` and `größe` are names, and `Note`, `2col` and `my_box` are not. The name of an inline directive (section 3.3) is in ASCII alone, and matches `[a-z][a-z0-9-]*`. Some scripts put no spaces between words, and half a sentence before a bracket would be a name there. The set of names is open. Sections 2.4, 3.4 and 3.5 give a meaning to a few names, and any other name has none. `field`, `check`, `choice` and `page` have theirs only as inline directives. `table`, `column` and `comment` have theirs only as blocks, with two colons or with more, and in the place that their section gives them. So `:: field {name=a}` is no form field, and a `column` line in no `table` directive says nothing of a table. The samples use `figure`, `note` and `page-break`.

### 3.2 Attributes

`{#id .class key=value key="quoted value"}`, on one line. The parts come in any order, with spaces or tabs between two of them. There may be some after the opening brace and before the closing one too, and `{}` is a block with no parts. At most one id. Keys are unique. An id and a class are made of letters and digits of any script, `_`, `:` and `-`, as in `{#überblick}`. A letter or a digit is any character that can be seen and is not whitespace, punctuation, a symbol or a control character. In the terms of Unicode 16.0.0, it is of none of the general categories Cc, P, S and Z, and does not have the property `Default_Ignorable_Code_Point`. So an accent that is a character of its own counts, and so does a character that Unicode 16.0.0 does not have. Ids are compared character by character. A key is an ASCII letter, and then ASCII letters and digits, `_` and `-`. A value with no quotes around it has at least one character, and no space, tab, `"` or brace, not even after a backslash. It may hold a single quote, as in `{by=O'Brien}`, but not start with one. A quoted value is written between double quotes or between single quotes, as in `{quote='say "no"'}`. In every value a backslash and a character by name or by number are read as in text (section 3.3): `{by="Smith &amp; Co"}`. So a quote after a backslash does not end the value. A line feed that is written by its name or its number is a space there. The block ends at the first closing brace outside a quoted value. A heading's block starts at the first `{`, after a space or a tab, or as the first character of the heading's text, from which the rest of the line is one attribute block. A line end is no space here, so a block that has the last line of a heading to itself is text. If there is no such block, the braces are part of the heading's text.

Three keys have a fixed meaning wherever an attribute block is allowed. `id=x` is another way to write `#x`. `class="a b"` is another way to write `.a .b`: its value holds any number of classes, or none, with spaces or tabs between and around them. If the value of one of the two is anything else, or if a block has both `id=x` and `#y`, the block is an attribute block all the same, and the document is not valid (`bad-attribute`, section 4). `lang` gives the language of the element's content as a language tag, checked as the `lang` meta key is. It holds for everything inside the element until an element inside it sets another. Content outside any such element is in the language of the `lang` meta key, and in no stated language if there is none. Sections 2.4, 3.4 and 3.5 give other keys a meaning in their directives and rows. Any key may be used, and one that has no meaning where it stands is no error, unless section 3.5 says that it is.

```
::: quote {lang=fr}
Longtemps, je me suis couché de bonne heure.
:::

The motto is :span[liberté, égalité, fraternité]{lang=fr}.
```

### 3.3 Inlines

| Inline | Syntax |
|:--|:--|
| Emphasis | `*text*` or `_text_` |
| Strong | `**text**` or `__text__` |
| Struck text | `~~text~~` or `~text~` |
| Code | Text between runs of the same number of backticks. |
| Link | `[text](target)`, or `[text][name]`, `[name][]` or `[name]` with the name of a definition (section 3.1), or an address between `<` and `>`, which is both the text and the target: `<https://example.org/>`. Before an e-mail address, as in `<name@example.org>`, the target has `mailto:`. What an address is, is as CommonMark says for its autolinks. |
| Image | `![alternative text](asset:id)`, or `![alternative text][name]`, `![name][]` or `![name]` with the name of a definition. |
| Inline directive | `:name[content]{attributes}`. Either part may be left out, but not both. |
| Hard break | A backslash, or two or more spaces, at the end of a line that is not the last of its block. |
| Escape | A backslash before any ASCII punctuation character. |
| Character by name or by number | `&copy;`, `&#169;` or `&#xA9;`, which are all ©. |
| HTML | A tag, a comment, a processing instruction, a declaration or a CDATA section, as CommonMark says for its raw HTML: `<b>`, `</b>`, `<!-- note -->`. A document that holds one is not valid (section 4). |

- **Emphasis:** a run of asterisks or of underscores opens and closes emphasis as CommonMark says. A run can open if the character after it is not whitespace, and if that character is punctuation, only when the character before the run is whitespace or punctuation. It can close by the same rule with the two sides exchanged, so `a*"b"*` holds no emphasis. A run of underscores that could do both opens only after punctuation and closes only before it, so the underscores of `snake_case_name` are text. A run pairs with a run of its own character, by CommonMark's delimiter algorithm, including its rule of three. Unpaired asterisks and underscores are text.
- **Struck text:** a run of one tilde or of two opens and closes struck text, as in GitHub Flavored Markdown. It can open and close where a run of asterisks can, so inside a word too, and it pairs with the nearest run before it that has as many tildes. A run of three tildes or more is text, and so is a run that pairs with none. Write a tilde that is text as `\~`.
- **Whitespace and punctuation:** for emphasis, whitespace is a tab, a line end, a form feed or a character of the Unicode general category Zs, and the start and the end of the text count as whitespace. Punctuation is a character of the general categories P and S. The categories are those of Unicode 16.0.0.
- **Characters by name and by number:** `&name;` is the character, or the two, that the HTML Standard gives that name. The names are its 2,125 that end with a semicolon, and the case of their letters counts. `&#` with one to seven digits and a semicolon, and `&#x` with one to six hexadecimal digits and a semicolon, are the character of that number, and U+FFFD where the number is zero or is no character. What they give is text: it opens and closes nothing, and a space written so stays at the end of a line. They are read in text, in targets, in titles, in the info string of a code block and in the values of attributes (section 3.2), and not in code. Any other ampersand is text. What counts beside a run of asterisks, underscores or tildes, and before a colon, is the character in the file: after `&nbsp;` it is the semicolon.
- **Links:** a link holds no link. Of two that are written one in the other, the inner one is the link, and the brackets of the outer one are text. An image holds a link, and a link holds an image.
- **Images:** the alternative text of an image is the text of what the brackets hold, without markup. A line end in it is a space, a directive is its content, and an image is its alternative text. The rules of section 4 for targets, ids, attributes, fields and page references do not hold for what is in the brackets. HTML is an error there too, and a link there names its definition.
- **Targets:** a target is written as it is, or between `<` and `>`. Written as it is, it holds no space and no control character of ASCII, and the parentheses in it are balanced, nested at most eight deep, or escaped. Between `<` and `>` it holds spaces too, and no line end, and a `<` or a `>` in it is escaped: `[text](<a file.pdf>)`. A target can be empty, as in `[text]()`. Spaces, tabs and one line end may stand before the target and after it.
- **Titles:** a link or an image may have a title, which comes after the target and after a space, a tab or a line end: `[text](target "title")`. It is written between double quotes, between single quotes or between parentheses. The mark that closes it is in the title only after a backslash, and so is either parenthesis in a title between parentheses. A title may go over several lines, and a backslash and a character by name or by number are read in it as in text. A title with nothing in it is none. The title is kept with the link or the image, and it is not shown on the page.
- **Links by reference:** a link or an image may name a definition where its target would be, as in CommonMark: `[text][name]`, or `[name][]` and `[name]`, where the text is the name too. It is one only if the body holds a definition of that name. If it holds none, the brackets are text, as they are in `[1]` and in `a[i][j]`. A target in parentheses comes first: `[name](target)` is a link to that target. With a name in brackets straight after it, the text is not a name: `[a][b]` is text if `b` has no definition, though `a` has one. Text that holds a bracket with no backslash before it is no name, and `[]` and brackets that hold only spaces name nothing: `[a][ ]` is the link `[a]` and the text `[ ]`. The link or the image has the target and the title of the definition, as if it were written with them, and the rules of section 4 for targets hold for it.
- **Inline directives:** the name follows the colon directly, and the bracket or the attribute block follows the name directly. After `[content]`, an attribute block may follow the closing bracket directly. The content is inlines, and the brackets pair as a link's do. A colon that comes straight after a letter, a digit or another colon starts no directive, so `10:30[a]` and `a::b[c]` are text. So is a colon whose name has neither part after it, as in `:name`. A letter and a digit are those that an id can have (section 3.2), so an accent that is a character of its own counts here too. An attribute block that is not valid attribute syntax is text.
- **HTML:** HTML in a line is found where CommonMark finds it, so that the text around it is read as CommonMark reads it: in `*a <b title="*">`, the second asterisk is in the tag, and nothing is emphasized. A tag may go on to the next line. Nothing in it is read: it is the characters it is written with. After a backslash, a `<` starts no HTML: `\<b>` is text.
- **Precedence:** code spans, addresses between `<` and `>` and HTML bind tightest, then links, images and inline directives, then emphasis and struck text.
- **Line ends:** a line end inside a paragraph is a soft break. Spaces and tabs around it are dropped. The spaces and tabs before the backslash of a hard break stay. In a code span a line end is a space, and the spaces before it stay.

### 3.4 Directives with a meaning

| Directive | Meaning |
|:--|:--|
| `:page{of=<id>}` | A page reference. It stands for the label of the page on which the element with that id starts, such as `12` or `iv`. It has no content. |
| `:field{name=<name>}` | A form field for one line of text. |
| `:check{name=<name>}` | A form field that is a box to tick. |
| `:choice{name=<name> value=<value>}` | One option of a form field. The choices with one name are a group, and at most one of a group is chosen. |

A page reference has no text of its own in the file: the label comes from layout, by the rules of `LAYOUT.md`. A program that reads the body without laying it out still learns which element the reference points to.

A form field has no content. Its `name` matches `[a-z][a-z0-9-]*`, as a meta key does, and its value is in the form section (section 2.3). The text that tells a reader what to fill in is ordinary text beside the field. Brackets with nothing in them are no content, for a field and for a page reference: `:check[]{name=terms}` is a field.

### 3.5 The table directive

A `table` directive holds one table, and says about it what the rows cannot: what each column holds, which columns are headers, and what the table is called. The directive's id and classes are the table's.

```
::: table {#lines header-columns=1}
:: column {name=item}
:: column {name=qty type=number}
:: column {name=price type=number decimals=2 unit=EUR}
:: column {name=net type=number decimals=2 unit=EUR}

| Item | Qty | Unit price | Net |
|:--|--:|--:|--:|
| Paper, A4 | 12 | 4.50 | 54.00 |
| Toner | 20 | 61.90 | 1238.00 |

Order lines, net of VAT.
:::
```

The directive holds, in this order, and nothing else (`bad-table`):

- **Columns:** `column` leaf directives, one for each column of the table, in the order of the columns. There may be none at all. Another number of them is an error, and so is one that comes after the table or the caption, or that holds something (`bad-column`).
- **Table:** exactly one table.
- **Caption:** one paragraph, before the table or after it.

The `header-columns` attribute of the directive says how many columns, counted from the first, hold the headers of their rows. It is a whole number from 0, which is the default, to the number of columns, written in digits with no zero before another (`bad-table`).

A `column` line has these attributes, all optional. It may have classes. It has no id and no other attribute, no `lang` either, and it has `decimals` and `unit` only for a number column (`bad-column`).

| Attribute | Value |
|:--|:--|
| `name` | A name for the column, matching `[a-z][a-z0-9_]*`. No two columns of a table have the same name. |
| `type` | What the column's cells hold: `text`, which is the default, `number` or `date`. |
| `decimals` | For a number column, how many digits each number has after its decimal point, written as one digit: 0, which is the default, to 9. |
| `unit` | For a number column, what its numbers measure, such as `EUR`, `kg` or `%`. It is not empty (`bad-column`). PMD 0.1 does not interpret it. A currency is best given by its ISO 4217 code, and another unit by its UCUM code. |
| `is` | For a number column, the formula that its cells follow, as described under Formulas below. On any other column it is an error (`bad-formula`). |

A column's type holds for its cells in the rows below the delimiter row. Header rows are text in every column. A cell that breaks these rules is an error (`bad-cell`):

- **Text:** inlines, as in any table.
- **Number:** the cell is empty, or it holds one number and nothing else, written in the only way this section allows: `-` if the number is below zero, the digits before the decimal point, and then, if `decimals` is not 0, a point and exactly `decimals` digits. There is at least one digit before the point, and no zero before it unless it is the only digit. There is no `+`, no space, no separator between groups of digits and no exponent. Zero has no `-`. The number has at most 18 digits in all. With two decimals, `1238.00`, `-0.05` and `0.00` are numbers, and `1238`, `1,238.00`, `.50` and `-0.00` are not.
- **Date:** the cell is empty, or it holds one date and nothing else, written as the `date` meta key is.

A number or a date is written as plain text: no emphasis around it and no escapes in it. A program can therefore read a typed column from the rows as they are written, and two tables with the same numbers have the same bytes. What a number looks like on the page, such as its decimal mark, is a matter of style (`LAYOUT.md`).

#### Joined cells

A cell can take the room of several places of the table, across columns, down rows, or both. Each of the other places it takes holds only `<`, which joins the cell before it in its row, or only `^`, which joins the cell above it in its column.

```
::: table {header-columns=1}
| Region | 2025 | <   | 2026 | <   |
| ^      | Net  | VAT | Net  | VAT |
|:--|--:|--:|--:|--:|
| North  | 120  | 26  | 140  | 31  |
| South  | 80   | 18  | no figures | < |
:::
```

Here `Region` is two rows tall, each year is two columns wide, and so is `no figures`.

- **Where:** only in the table of a `table` directive. In a table with no directive around it, a cell that holds `<` or `^` holds that text.
- **As text:** in a `table` directive, a cell that is to show `<` or `^` and nothing else is written with an escape, `\<` or `\^`, or by its name or its number, as `&lt;`.
- **Chains:** a place that joins a place which itself joins a cell belongs to that cell. A cell two columns wide and two rows tall has `<` after it, and below it a `^` followed by a `<` or by another `^`.
- **Shape:** the places of a cell make a rectangle with the cell in its first row and first column (`bad-table`). A `<` is never the first cell of a row (`bad-table`).
- **Header rows:** no cell is partly in the header rows and partly below them. A `^` is neither in the first header row nor in the first row below the delimiter row (`bad-table`).
- **Types and formulas:** a place that joins a cell holds no text, no number and no date. A formula reads it as an empty cell, and a column's formula is not about it. A cell that takes several columns is held to the type of the first of them, and takes its alignment and classes from that column's line.

#### Headers of a cell

The header cells of a table are the cells of its header rows and, in a `table` directive, the cells below the delimiter row whose first column is a header column. These rules say which cells a header cell is a header of, so that two programs that read a table aloud give a cell the same headers, in the same order:

- **Column headers:** a cell of a header row is a header of every cell below it that takes one of its columns.
- **Row headers:** a header cell below the delimiter row is a header of every cell after it that takes one of its rows.
- **Corner:** a cell of a header row that is in a header column is a column header only.
- **Order:** the row headers of a cell come first, row by row from its first row, and in each row from the first column. Its column headers follow, column by column from its first column, and in each column from the top down. A header that is in several of these rows or columns comes only the first time.
- **Empty headers:** a header whose text (section 2.4) is empty says nothing.

In the example of joined cells, `Region` is a header of `North` and `South`, and of no other cell. The headers of `31` are `North`, `2026` and `VAT`, and those of `no figures` are `South`, `2026`, `Net` and `VAT`. The `name` of a column or a row is for formulas, and is not a header.

#### Formulas

A formula says how a number follows from other numbers of its table. The number is still written in its cell, so a program that shows the document works nothing out. The formula is a claim about the number, and a checker confirms it: a cell that does not hold what its formula gives is an error (`wrong-value`).

```
::: table
:: column {name=item}
:: column {name=qty type=number}
:: column {name=price type=number decimals=2 unit=EUR}
:: column {name=net type=number decimals=2 unit=EUR is="qty * price"}

| Item | Qty | Unit price | Net |
|:--|--:|--:|--:|
| Paper, A4 | 12 | 4.50 | 54.00 |
| Toner | 20 | 61.90 | 1238.00 |
| Subtotal | | | 1292.00 | {name=subtotal for=net is="sum(above)"}
| VAT 22% | | | 284.24 | {name=vat for=net is="round(subtotal * 0.22, 2)"}
| Total | | | 1576.24 | {for=net is="subtotal + vat"}
:::
```

A formula is the value of an `is` attribute, in one of two places:

- **On a `column` line:** the formula of a number column. It is about the column's cell in every row below the delimiter row that has no formula of its own.
- **In the attribute block that ends a row:** the formula of a row below the delimiter row. The row's `for` attribute names the columns the formula is about: the names of one or more number columns, with one space between two, as in `for=net` or `for="net gross"`. The formula is about the row's cell in each of them, whether the cell holds a number or nothing. A row may also have a `name`, with a formula or without one, which matches `[a-z][a-z0-9_]*`. No two rows of a table have the same name, and no row has the name of a column (`bad-table`).

A header row has no `name`, no `is` and no `for` (`bad-table`). A row has a formula only in a `table` directive with `column` lines, and it has `is` and `for` together. In a table with no directive around it, each of the two is an error on every row, a header row too (`bad-formula`), and a `name` has no meaning. A `for` names each column once, and the row has a cell of its own in each: not one that is joined to another (`bad-formula`).

A formula is written by this grammar. Spaces may stand between its parts and at both of its ends, but not inside a number or a name. A tab is no space here.

```
formula  = term { ( "+" | "-" ) term }
term     = factor { ( "*" | "/" ) factor }
factor   = "-" factor | number | cell | function | "(" formula ")"
number   = digits [ "." digits ]
cell     = name [ "@" name ]
function = ( "sum" | "count" | "min" | "max" ) "(" "above" ")"
         | "abs" "(" formula ")"
         | "round" "(" formula "," digit ")"
```

A `cell` names one cell, which must be in a number column (`bad-formula`):

- **In a column's formula,** `name` is the cell of the column with that name, in the row being checked.
- **In a row's formula,** `name` is the cell of the row with that name, in the column being checked.
- **In both,** `column@row` is the cell of that column in that row.

`above` is for a row's formula only. It stands for the cells of the column being checked, in the rows above the formula's row: back to the row after the nearest row above that has a formula, or to the first row below the delimiter row. In the example, the subtotal sums the two order lines.

The value of a formula is worked out exactly:

- **Numbers:** every value is a fraction, so `1 / 3 * 3` is exactly 1. A number written in a formula has at most 18 digits. `+` and `-` are worked out from left to right, and so are `*` and `/`. Written in lowest terms, the numerator, without its sign, and the denominator of every value are below 10^18, the values in the middle of a formula included. A `sum` is one value: the limit does not hold for what its cells add up to on the way.
- **No value:** a cell that is empty has no value. A formula that reads one has no value, and neither has one that divides by zero.
- **Functions:** `sum` adds the cells of `above` that are not empty, and is 0 if there are none. `count` is how many there are. `min` and `max` are the least and the greatest of them, and have no value if there are none. `abs(x)` is `x` without its sign. `round(x, n)` is `x` rounded to `n` decimals.
- **Rounding:** a formula's value is rounded once, at the end, to the `decimals` of the column of the cell being checked. A value exactly half way between two numbers goes to the one further from zero, so 0.125 is 0.13 with two decimals and -0.125 is -0.13. `round` rounds the same way.

The cell must then hold exactly the rounded value, written as this section writes numbers. If the formula has no value, the cell must be empty. A formula that cannot be read, or that names a cell the table does not have, is an error (`bad-formula`). So is one that meets a number too large: a value beyond the limit, also where another part of the formula has no value, or a rounded result for the cell of more than 18 digits.

A formula reads the numbers as the cells hold them, not as other formulas would give them. In the example, the VAT is checked against the subtotal that the file states, and the subtotal against the two lines above it. Each cell is therefore checked by itself: no formula has to be worked out before another, and a document is valid exactly when every stated number agrees with its formula. Because every cell holds a number that is already rounded, a sum of cells never differs from its total by a rounding error.

### 3.6 Differences from CommonMark

PMD 0.1 reads every example of the CommonMark 0.31.2 specification as CommonMark reads it. The differences that are known are below. They are of this version, for a later one to close or to keep as stated exceptions, and the list may not be complete.

Some of what CommonMark reads is not valid in a document: HTML, a code block with no closing line, a definition that nothing names or that is the second of its name, an image that is not an asset of the file, a link with no scheme that is not to a place in the body, hidden text (section 4).

Tables are not in CommonMark. They are those of GitHub Flavored Markdown, read as it reads them. Three kinds of row are read as there and are not valid here (`bad-table`, section 4): a row with fewer or more cells than the table has columns, a row or a delimiter row without a pipe at its start or at its end, and a line of text straight after a table, which is a row of it. Two things differ. Only the last of several rows above a delimiter row is a header row there, where here each of them that starts and ends with a pipe is one. And an attribute block after the last pipe of a row is the row's here, where it is a cell there.

HTML is read where CommonMark reads it, but for the two things that section 3.1 says of where a block of HTML ends. PMD 0.1 gives it no meaning, and a document that holds it is not valid (`raw-html`, section 4).

Struck text is not in CommonMark either. It is that of GitHub Flavored Markdown, with one tilde on each side or with two.

A box on a list item is not in CommonMark either. It is the task list item of GitHub Flavored Markdown, and section 3.1 says where one is. The programs that read GitHub Flavored Markdown do not agree on that everywhere. GitHub's own looks for a box in the paragraph that an item starts with, after the Markdown is read, and in five things it is not followed here. There, a box with nothing after it on its line is text, and so the lines under it are read as the lines under text are. Brackets on the line after the marker's are a box. So are brackets after a backslash, and brackets straight after a second marker, as in `- -[ ] a`. And a link by reference whose name is `x` is a link and no box.

Footnotes and math are not in CommonMark and not in 0.1. Text that uses their syntax is read as any other text is: `[^1]: word` is a definition of the name `^1`.

## 4. Validity

Whether a file is valid is the same for every program that knows its layout version. What a checker says of a file that is not may differ: how many errors one mistake gives, and which line of a block an error names. A file that parses is valid when all of these also hold:

- **Ids:** no two headings, directives or table rows share an id, inline directives included (`duplicate-id`). The ids in the comments section, those in the content of a comment too, count with those of the body.
- **Images:** every image target is `asset:<id>` (`external-image`).
- **Assets:** every `asset:<id>` target names an asset in the file (`unknown-asset`), and every base64 asset decodes (`bad-base64`).
- **Meta:** every line is an entry, a key that allows one entry has at most one, a `date` is a date, and a `lang` is a language tag (`bad-meta`).
- **Attributes:** a `lang` attribute is a language tag, an `id` attribute is an id and the only one of its block, and a `class` attribute holds nothing but classes (`bad-attribute`).
- **Internal links:** every `#id` target names an id in the body (`unknown-id`). The two are compared character by character, once the target is read as section 3.3 says. `%` is not decoded: `#%61` does not name the id `a`.
- **Fields:** every `field`, `check` and `choice` inline directive has a `name` and no content, and a `choice` has a `value` that is not empty. A name belongs to one `field`, to one `check`, or to the `choice`s of one group, whose values all differ (`bad-field`).
- **Form:** every line of the form section is an entry, every entry names a field of the body, and no name has two entries. The value of a check is `yes` or `no`, and the value of a group of choices is the `value` of one of them (`bad-form`).
- **Comments:** the comments section follows the rules of section 2.4: only `comment` directives, each with a `by`, a `date` that is a date, an `at` that names a line where a block starts, a `quote` that is in that block's text, and a `re` that names another comment (`bad-comment`). Links and images in a comment are checked as those of the body are.
- **Tables:** every row of a table, the delimiter row among them, starts with a pipe and ends with a pipe, or with an attribute block after one if it is not the delimiter row. Every row is written with as many cells as the table has columns (`bad-table`). Every `table` directive follows the rules of section 3.5: what it holds, how its rows are named and how its cells are joined (`bad-table`), its `column` lines (`bad-column`) and the cells of its typed columns (`bad-cell`).
- **Formulas:** every formula follows the grammar of section 3.5 and names cells its table has (`bad-formula`), and every cell that a formula is about holds what the formula gives (`wrong-value`).
- **Layout:** a layout section has the form that section 10.3 of `LAYOUT.md` asks for (`bad-layout`), for a layout version the program knows (`unsupported-layout`), and the faces and images it names are assets of the file (`bad-layout`). Whether it is the layout of the document is for a program that lays the document out (`stale-layout`).
- **Page references:** every `page` inline directive has an `of` attribute and no content (`bad-directive`), and its `of` names an id in the body (`unknown-id`).
- **Other links:** every other target has a URL scheme (`relative-link`). A scheme is written as [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986#section-3.1) says: a letter, then letters, digits, `+`, `-` and `.`, all of ASCII, and a colon after them.
- **HTML:** the body and the comments hold no HTML, neither as a block nor in a line (`raw-html`). A backslash before the `<` makes text of it.
- **Code blocks:** every code block that starts with a line of backticks or tildes has its closing line (`unclosed-fence`).
- **Definitions:** a link or an image names every definition (`unused-definition`), and no name has a second definition (`duplicate-definition`), so that the file holds no target that the document does not show. Names are compared as section 3.1 says, and the definitions of the comments are apart from those of the body.
- **Hidden text:** the file holds no three invisible characters in a row, no tag character that is not in the emoji of a flag, and no control character but the tab and the line feed (`hidden-text`). A program would read them, and a person sees them neither on a page nor in the file. An invisible character has the property `Default_Ignorable_Code_Point` of Unicode 16.0.0 and not the property `Bidi_Control`. An emoji or a word may need one, or two in a row. The tag characters are U+E0000 to U+E007F. The emoji of a flag is U+1F3F4, then three to seven tag characters that stand for small letters or digits, then U+E007F, and its tag characters do not count as invisible. The control characters are U+0000 to U+001F and U+007F to U+009F. A terminal obeys some of them, so what it shows of a file can be another text than the page has. The rule holds for the file as it is written. It also holds for the text of each paragraph, heading and cell of the body and of the comments (section 2.4), where `&#x200B;` is an invisible character, `&#8;` is a control character, and no markup parts one invisible character from the next, and for every target, title, alternative text, info string and value of an attribute there as it is read.

## 5. Limits

- Quotes, list items and directives nest at most 32 deep (`too-deep`). A leaf directive does not count, since it holds nothing.
- Emphasis, struck text, links and inline directives nest at most 32 deep, counted from the outside. Deeper markers are text. Images, and directives with no brackets, do not count.
- The name of a definition holds at most 999 characters. A longer one names nothing.
- A formula is at most 255 bytes long, and its brackets and minus signs nest at most 32 deep (`bad-formula`). The two are counted together. The brackets of a function count, and a minus between two terms does not.

## 6. Open questions

- **Name:** "Portable Markdown", PMD for short, with the extension `.pmd`. Other formats have used the extension, among them Adobe PageMaker documents, so the first line of the file identifies a PMD file, not the extension alone.
- **Binary assets:** base64 adds a third to their size. A binary tail after the text would be smaller, but the file would no longer be plain text.
- **Canonical form:** the exact bytes a signature covers. A form is often filled in after its author signed it, so a signature must be able to cover the document without the form section, and a second one the document with it.
- **More fields:** text of several lines, dates, lists to pick from, and fields that must be filled in.
- **Comments and edits:** a comment finds its block by the line it starts on, so editing the body can leave comments pointing at the wrong block or at none. The checker reports those whose line or quote no longer matches. Whether a comment should also be able to name an id, which survives edits, is open.
- **Formulas:** conditions, a reference to the row before, which a running balance needs, and sums over rows chosen by name. Whether a total may differ from its formula by a stated tolerance, as some invoicing rules allow, or must always state its rounding difference in a row of its own, as 0.1 requires.
- **Units:** a column's `unit` is kept but not checked, and nothing is shown from it.
- **Table data:** whether a table's rows may also be given as CSV, for tables that a program writes and nobody reads in the source. 0.1 has pipe rows only, so that there is one way to write a table.
- **Style and layout:** `LAYOUT.md` is a draft of the style language and layout rules, proposed for 0.2.
- **Layout and later changes:** filling in the form or adding a comment makes the layout section stale. Whether the records that come from those two sections should stand apart from the rest, so that a signature can cover the rest, is open.
