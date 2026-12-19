# Final project written defense

* Name: Alisher Toxanbayev
* GitHub userid: `AlisherToxanbayev`
* Project 1: dprint heading attributes 2
* Project 2: CodeChat Editor, fragments in Markdown documents (team
  `markdown-fragments-1`)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/4)

* File: `heading-attributes-2-specification.md`

* Line number(s) in the modified file:
  [33](https://github.com/AlisherToxanbayev/dprint-plugin-markdown/blob/2dfaa7a01ade4ba3e1be72245f9b85cd8eee9bfe/heading-attributes-2-specification.md?plain=1#L33)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4     | 6        | Claude review: over-broad inline attachment, ordinary text promoted to attributes, separator ambiguity, unspecified recognition stage, semantic comparison gaps. |

Summary: The formatter must never join lines in a way that turns ordinary text in
braces into a heading attribute.

Analysis: My first draft protected the document in one direction only: an
existing attribute such as `{#my-id}` must not be lost. The review showed that
the opposite error is also possible. In a Setext heading with the lines
`Heading {.foo` and `.bar}`, the braces contain a newline, so `pulldown-cmark`
reads them as ordinary text. With its default settings, the formatter joined
these lines into `# Heading {.foo .bar}`, and the heading gained the classes
`foo` and `bar`, which the author never wrote. This is important because a
formatter may change the appearance of a document, but not its meaning. The rule
changed the design: the formatter has to recognize not only attributes, but also
text which would become an attribute after the lines are joined. Setext output
therefore keeps the line break. ATX output must stay on one line, so our
implementation adds a closing `#`: in `# Heading {.foo .bar} #`, the braces are
no longer at the end of the line, and no class is created.

I considered three alternatives. Protecting only valid attributes is simpler, but
it leaves this error in the default configuration. Escaping the opening brace
does not work: `pulldown-cmark` 0.13.4 extracts attributes before it processes
backslashes, so `# Heading \{.foo .bar}` still gets both classes. Adding
attributes to the formatter's syntax tree is a larger change, and it does not
solve this problem by itself, because this text is not an attribute in the input.
A rule about meaning covers both errors, and it can be tested by comparing the
parser's events before and after formatting.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/169)

* File: `server/src/processing/markdown-fragments-spec.md`

* Line number(s) in the modified file:
  [21-41](https://github.com/bjones1/CodeChat_Editor/blob/64173e9ca2aa99bfa4d93fb867c39f6165f7b003/server/src/processing/markdown-fragments-spec.md?plain=1#L21-L41)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2     | 13       | A gather element ends the default extent; defined what counts as a heading (ATX, setext, raw HTML); added 3 test cases for these rules |

Summary: By default, a fragment in a Markdown document ends just before the next
gather element, instead of enclosing it and becoming an error.

Analysis: By default, a Markdown fragment encloses the rest of its section: it
ends at the next heading of the same or a higher level. However, a section often
ends with its own gather element, such as `<h4 data-gather="...">Implementation
of ...</h4>`. An `h4` is deeper than the `##` heading of the section, so it did
not end the fragment. The fragment would have enclosed the gather element, which
is an error: a gathered list is built from the content of fragments, so a
fragment containing such a list would create a circular dependency. The default
would therefore have failed in a typical layout of a specification, although the
author had made no mistake. After this decision, the fragment contains the text
of the section and stops before the generated list. The rule also covers a gather
element nested in a block quote. The next review round added the last case: a
gather element in the same block as the `<fragment>` tag is always an error,
because that block is always enclosed.

I considered three alternatives. Keeping the error is the strictest choice, but it
forces authors to add `following="N"` and to update `N` after every new
paragraph. Skipping the gather element and continuing after it would produce
content with a hidden gap. Ending at the first heading of any level is simpler,
but it removes the subsections from the fragment, and it misses a gather element
inside a block quote. I kept the error when an explicit `following` reaches a
gather element: there, the author asked for an exact number of blocks, so
returning fewer blocks without a message would hide a mistake.
