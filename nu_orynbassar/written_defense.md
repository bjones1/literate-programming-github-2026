Final project written defense
=============================

* Name: Nurlybek Orynbassar
* GitHub userid: `noxfurry`
* Project 1: htmd: standardize testing ("Whitespace" section)
* Project 2: CodeChat Editor: fragments in Markdown documents ("Rendering a
  fragment's content" subsection)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/11)

* File: `testing_approach.md`

* Line number(s) in the modified file:
  [77-120](https://github.com/miras-kbtu/htmd/blob/c9d1f96/testing_approach.md#L77-L120)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 5     | 8        | Form feed is text, not collapsible whitespace; a final line feed in `<pre>` is not rendered; whitespace between table parts is removed; a collapsed run keeps its first space; `&#13;` stays a carriage return; attribute order ignored; citations fixed |

Summary: Two HTML strings are equal in a test when they parse to the same DOM
after removing only the whitespace differences a browser does not render, while
Markdown is always compared exactly.

Analysis: My draft listed how htmd treats whitespace in many places (`<br>`,
code spans, emphasis, table cells) and mixed whitespace in the Markdown output
with whitespace in the HTML. The instructor's review pointed out that this was
the wrong question: the round trip compares HTML with HTML, so "Markdown
whitespace comparisons should always be exact", and two strings such as
`<p> a </p>` and `<p>a</p>` "display the same image when rendered", so a test
should accept them. I rewrote the section (commit `25df8d1`) as comparison
rules. The helper parses both strings with html5ever and normalizes them
following the CSS white-space rules, cited per rule: a run of whitespace
collapses to one space, whitespace at a line's edge is removed, and
whitespace-only text between blocks or table parts is removed. A short list then
names what still matters: preformatted text, whether whitespace is present
between inline content, which side of an element boundary a space is on, and
attribute values and comments. This decision shaped the rest of the
specification. The comparison became one helper (`tests/common/html_compare.rs`)
with its own tests, a pair of strings for each rule. The list of htmd's own
whitespace behaviors left this section: a difference which remains after
normalization is, like any other, a deviation or a bug under "Known
deviations".

I rejected three alternatives. Exact string comparison fails on differences
nobody can see, so test writers would copy htmd's output into the expected
string and stop testing anything. Removing all whitespace before comparing is
simple but hides real bugs: `<em>a</em> <em>b</em>` and `<em>a</em><em>b</em>`
render differently, and so do `<pre>a\n\n</pre>` and `<pre>a</pre>`. Rendering
both strings in a headless browser and comparing the images would be exact, but
slow, hard to debug, and a heavy dependency for a Rust test suite. Rules taken
from the CSS specification keep the comparison fast and explainable: when a test
fails, the helper prints the diff of the two normalized trees. Review round 5
checked these rules against the specifications and corrected the edge cases. For
example, a form feed is HTML whitespace, but a browser renders it as a visible
character, so it is compared as text.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/160)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file:
  [276-289](https://github.com/noxfurry/CodeChat_Editor/blob/37f0545cd1c5794916e012fd11500a73440412d3/server/src/processing/cache-spec.md#L276-L289)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2     | 6        | No factual errors; pointed to the fragment cleaner itself, since "HTML cleaning" omits most of its rules; said which comments come along; restored the `cc-fragment-*` wrappers; described relative URLs as unsupported, matching "HTML cleaning" |

Summary: A Markdown fragment's content is the cleaned outer HTML of its enclosed
blocks, with the comments between and after them but not before them, not a
reproduction of its source.

Analysis: A gather element shows a fragment's content as stored in the cache, so
the content must be fixed when the fragment's document is hydrated. A source
file's fragment reproduces source lines, with line numbers, indents, and
`cc-fragment-*` wrappers. A Markdown document has no source lines worth
numbering and no code to align, so I chose to copy the rendered blocks
themselves (`render_markdown_fragment_content` in `processing.rs`). This keeps
the gathered copy identical to what the reader sees in the original, and it
lets the content reuse the existing fragment cleaner, which removes ids,
`data-gather`, and other fragments' tags and backlinks. A heading therefore
keeps its level: a `##` section gathered under an `<h4>` still shows an `<h2>`,
because the copy is a quotation, not part of the gathering document's outline.
I rejected storing the fragment's Markdown source and converting it again when
gathering. Hydration works on the rendered HTML, so it would have to map each
block back to its source lines, and converting a piece of a document alone
breaks whatever depends on the rest of it, such as a link whose reference
definition lies outside the fragment.

The review rounds made the boundary exact. My first version said only that
"comments and the whitespace between blocks come along", which leaves open
what happens at the edges. Round 1 decided that comments after the last block
come along, and round 2 that those before the first block don't. A comment
usually belongs to the content it follows, and the range then runs without gaps
from the first enclosed block to the next block outside the fragment, so the
same document always gives the same content. Implementation review round 1
added `test_markdown_fragment_comments_at_edges`, which pins both edges, and
fixed a stale comment in `processing.rs` which still called a fragment in a
Markdown document an error. The alternatives were to drop all comments, which
loses content the author wrote between blocks, or to keep comments on both
sides, which would pull in a comment written for the preceding, unrelated
block.
