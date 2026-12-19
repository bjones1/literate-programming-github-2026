Final project written defense: Aruzhan Matzhan
==============================================

* Name: Aruzhan Matzhan
* GitHub userid: `belivinge-2`
* Project 1: htmd Subscript
* Project 2: CodeChat Editor: `<fragment>` for Markdown

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/10)

* File:
  [`translation_approach.md`](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md#L795-L804)

* Line number(s) in the modified file: 795-804

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                                                                                                   |
  | ----- | -------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 5     | 5        | `\~~~` leaves a live `~~` that blocks the closing `~`; Pure combines adjacent subscripts (`~ab~`); "Unicode whitespace" renamed to the `char::is_whitespace` set; hard-break reason depends on `BrStyle`; a backslash neighbor escapes the opener |

Summary: Every tilde of a run that pulldown-cmark could read as a delimiter is
escaped as `\~` (any run of one or two, and every tilde of a longer run at the
start of a text node or inside subscript content), while other runs are left
unchanged.

Analysis: The whole Subscript section depends on one guarantee: a `~` that htmd
didn't write as a delimiter can never act as one. The instructor's review asked
that `~` in text nodes be escaped. The subscript handler only writes `~content~`
when the content holds no unescaped `~`, and that check means something only if
text nodes never leave a live tilde. pulldown-cmark reads tilde runs by length:
a run of one is a subscript delimiter, a run of two is strikethrough, and a run
of three or more is text, except at the start of a line, where it opens a code
fence. Reviews showed that each weaker rule failed. Escaping only a single `~`
(round 3) left `~~`, which is strikethrough. Escaping only the first tilde of a
long run, as htmd did for code fences (rounds 5 and 6), left a live `~~`. That
`~~` produced a strikethrough and stopped the closing `~` of a surrounding
subscript from matching. The test case `*a*\~~~b c~~~*d*\~~~e` really renders a
`<del>`. htmd now writes `*a*\~\~\~b c~~~*d*\~\~\~e`, which reads back as the
original text.

I rejected escaping every tilde everywhere. It is simpler, but it changes output
that is already correct (`A sentence containing ~~~`), breaks existing upstream
tests, and makes the Markdown harder to read. A long run is escaped only in the
two places where it can be misread: where it may start a line, and inside
subscript content. In image `alt` text, a run of three or more is left as is.
There it is plain text, and escaping it would only make the handler reject a
safe subscript. The cost is a rule that depends on position. In exchange, every
tilde in the output is either a delimiter htmd wrote or text that pulldown-cmark
reads back unchanged.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/170)

* File:
  [`server/src/processing/cache-spec.md`](https://github.com/ASPLightNext/CodeChat_Editor/blob/2371783b95264de168c5ac62646267a73656c84c/server/src/processing/cache-spec.md#L275-L291)

* Line number(s) in the modified file: 275-291

* Table entry from the associated spec review round:

  | Round | Findings                                                                                                                         | Main changes made                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                                           |
  | ----- | -------------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 3     | 5 necessary (0 major, 1 medium, 3 minor, 1 nit), 5 optional; see "Last specification review". All five checked and confirmed; findings 1 and 3 with a test. | Applied all five: a tag must be alone in its own paragraph (separated by blank lines), and a tag on a line next to paragraph text joins that paragraph; the no-heading fallback now says "at or before" and ends at the next heading; "as is" became "after cleaning", and the `contenteditable` cleaning rule is limited to `<span>` and `<xref>`; the Tests subsection describes what the tests cover instead of requiring a test per rule; the "Errors" wording now says a Markdown fragment is valid and an empty one shows only its "From …:" link. |

Summary: Without `following`, a fragment in a Markdown document encloses its
anchor block (the top-level block holding the tag) through the end of its
section: up to the next heading of the same or a higher level than the nearest
heading at or before the anchor.

Analysis: In a source file, a fragment encloses its doc block and the next
code/doc block, but a Markdown document has no code/doc blocks, so the default
extent had to be redefined. Markdown documents are organized by headings, so a
default of "one more block" would usually cut a section in the middle, and
authors would have to count blocks by hand. Following the outline instead
changed the design in several ways. The recommended placement became a tag in
the heading (`## Parsing <fragment id="parsing"></fragment>`), which encloses
the whole section with its subsections. A tag in a paragraph starts at that
paragraph, so a fragment can skip a section's introduction. "Heading" had to be
defined precisely: only a top-level `<h1>`-`<h6>`, so a heading inside a block
quote doesn't end a section. The review found that "no heading precedes the
anchor" gave an empty extent when the anchor was itself the first heading.
Both the spec and `markdown_fragment_extent` now use "at or before".

I rejected three alternatives. Keeping the source-file default
(`following="1"`) is consistent with source files, but in Markdown it rarely
encloses what the author means, and any count shifts when a paragraph is added.
An explicit end tag or content inside `<fragment>…</fragment>` gives exact
boundaries, but the spec moves content placed inside a `<fragment>` after it so
that an unclosed tag never loses data. An end marker would also need new
hydration, dehydration, and round-trip rules, plus errors for a missing end.
Starting at the section's heading would enclose blocks written before the tag,
which surprises the author. The tag therefore stays a single empty element, as
in a source file, and the existing save round trip needs no change. The cost
is that a tag in a long section may enclose more than intended. The gathered
content shows this, and `following` narrows it.
