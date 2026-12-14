Final project written defense
=============================

* Name: Dias Jakupov
* GitHub userid: diasjakupovkbtu (KBTU userid `di_jakupov`)
* Project 1: dprint-plugin-markdown superscript support
* Project 2: CodeChat Editor line number support

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/159)
* File: `line-number-spec.md`
* Line number(s) in the modified file: 91-94 (server change 7), 158 (test)
* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4     | 11       | Fresh LLM review: a marker in an `<xref>`'s optional content would be saved; `compare_html` must ignore markers; no lexer change; table/test contradiction on raw HTML and display math; existing test expectations gain markers; prototype named |

Summary: `compare_html` removes `<l-n>` markers from both sides before it
compares, so a change in line numbers alone never counts as a difference.

Analysis: Before it sends a re-translation, the Server compares the Client's
HTML with its own fresh translation of the source (`compare_html`). Line
markers break that comparison: an Enter typed in a doc block shifts the
number of every later line, so the two sides differ after almost every edit
even when the text is the same. My own check in round 3 missed this; the
round 4 review found it. Without the change, nearly every edit that adds or
removes a line would trigger a re-translation, which replaces the TinyMCE
contents, marks the editor dirty and moves the caret. The feature would pass
a one-shot translation test and still make the editor unusable.

I considered two other ways. One was to keep line numbers out of the HTML
and send a separate line map beside it; that changes the message format and
the Client, and the task asks for `<l-n>` elements in the HTML. The other
was to have the Client renumber markers after each edit; that copies the
Server's line counting into the Client, so two places could disagree.
Removing markers inside the existing comparison keeps the Server as the only
source of line numbers and changes one function. The cost is that markers in
the Client can be stale after an edit until the next translation that is not
a re-translation; the spec states this. It also took more than one fix:
implementation round 7 showed the markers must be removed before `minify`,
not after, because `minify` keeps a space next to a marker.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/2)
* File: `superscript-spec.md`
* Line number(s) in the modified file: 5-9 and 20-24 (Goal: a formatter
  change, one more text decoration), 26-28 (out of scope), 30-33 (bugs
  shared with `_`, listed, not fixed), 99-100 (no new AST types), 144-147
  (read-back check)
* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 10    | 5        | Rewrite after the instructor's review (663 → 162 lines, formatter only), checked against a prototype; fixed: `^` after `[` no longer opens, hard-break rule restored, openers-bottom wording, Goal config note, whitespace in the test rule |

Summary: after the instructor's review I rewrote the spec as a formatter
change only: a superscript is one more `TextDecorationKind`, read like `_`,
so the formatter's existing delimiter rules and read-back check protect it
instead of a new safety framework.

Analysis: The first spec (663 lines) tried to make the formatter guarantee
what pulldown-cmark renders. It asked for a detector of risky regions, a
fallback that writes whole paragraphs, headings or tables back unchanged
when a rewrite can't be proven safe, footnote label matching, and HTML
fixtures. Most of that was renderer logic copied into a formatter. Dr.
Jones's review asked for a spec that treats dprint as a formatter and makes
the smallest change to the existing parser. I rewrote it around one idea:
`^` is read like `_` and becomes a `TextDecoration` of a new kind. Then the
existing rules for emphasis delimiters cover it, and the existing read-back
check (`reads_back_decorations()`) catches any rewrite that adds, removes or
changes a superscript. This shaped the rest of the project: the spec fell to
162 lines, the code change stayed in the existing parser and generator,
footnotes became one rule in `parse_emphasis_delimiter()` instead of a
section, and later reviews (rounds 11-12, implementation rounds 3-4) checked
small rules, not a framework.

I weighed three other options. The first was to keep the detector and the
fallback regions and only shorten the text; that still puts renderer logic
in a formatter, which was the point of the review, so I removed the
framework instead. The second was to fix, in the same PR, the four existing
`_` bugs that now also hit `^`, such as the dropped space before a footnote
reference; those fixes belong to code shared with `_`, so the spec lists
them and leaves them out of scope. The third was the round 10 reviewer's
idea to read `[^label]` as text before emphasis, as pulldown-cmark does;
that needs bracket matching in the inline parser, the copied logic I was
cutting, so I used one check in `parse_emphasis_delimiter()` instead. The
cost is real: the four `_` bugs now change rendering for `^` too, two known
differences from pulldown-cmark remain, and the HTML-context fixtures a
teammate wrote were dropped. Safety now rests on the read-back check and
one hard-break rule.
