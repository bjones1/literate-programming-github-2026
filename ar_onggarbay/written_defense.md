Final project written defense
=============================

* Name: Armanzhan Onggarbay
* GitHub userid: `aronggarbay`
* Project 1: Standardize htmd testing
* Project 2: CodeChat Editor: fragments in Markdown documents

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/160)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file:
  [230-241](https://github.com/noxfurry/CodeChat_Editor/blob/37f0545cd1c5794916e012fd11500a73440412d3/server/src/processing/cache-spec.md#L230-L241)
  (the two rules) and
  [342-390](https://github.com/noxfurry/CodeChat_Editor/blob/37f0545cd1c5794916e012fd11500a73440412d3/server/src/processing/cache-spec.md#L342-L390)
  (Rationale)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2     | 6        | "Every other rule" narrowed to the general section's "Details" list, so its default no longer contradicts the Markdown default; `following` described as counting the blocks after the first; option 2's hoisting argument corrected; "higher level" defined; gather-element advice points to the edge cases |

Summary: A fragment in a Markdown document encloses, by default, the block
holding the tag through the end of its section; `following="n"` instead encloses
that block and the next `n` blocks, exactly as in a source file.

Analysis: A Markdown document has no code/doc blocks, so the source-file rule (a
fragment encloses the current doc block and the next code/doc block) has nothing
to count. I considered four definitions: the section whose heading holds the
tag; only the text inside the tag; everything up to a separate end tag; and the
tag's block through the end of its section, narrowed by `following`. The second
breaks the existing rule that a fragment tag has no content (the editor hoists
any content out of it) and is fragile in Markdown, since a line holding only
`<fragment id="x">` starts an HTML block which leaves the Markdown after it
unparsed. The third needs paired tags, which add new errors (a missing or
unmatched end tag, overlapping pairs), and an empty end tag is easy to delete
unnoticed in a WYSIWYG editor. The fourth, which I chose, includes the first (a
tag in a heading encloses exactly that section) and behaves like a source-file
fragment: it starts at the tag, extends forward, and has no end tag, so a user
learns only one new default. Its extent follows the outline the reader already
sees, blocks added to the section join it automatically, and because the tag
stays a single empty element, hoisting, backlinks and saving needed no change.

Review round 2 found that the section said "every other rule" of source-file
fragments applies. That included the source-file default, which contradicted
the new section-based default. I limited the inherited rules to the general
section's "Details" list, reading "block" for "code/doc block", and described
`following` as counting the blocks after the first, so that a `following` count
means the same thing in both kinds of document. The cost, which the Rationale
states, is that a fragment in a long section may enclose more than its author
meant, and that a `following` count must be updated when blocks are inserted.
The default keeps the first problem visible: the gathered content shows the
whole section, which prompts the author to add `following`.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/160)

* File: `server/src/processing.rs` (test:
  `test_markdown_fragment_following_values` in `server/src/processing/tests.rs`)

* Line number(s) in the modified file:
  [2851-2880](https://github.com/noxfurry/CodeChat_Editor/blob/37f0545cd1c5794916e012fd11500a73440412d3/server/src/processing.rs#L2851-L2880)

* Table entry from the associated implementation review rounds:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1     | 2        | No errors or omissions; the `FragmentHydration::following` doc covers the unused `Some(0)` of an unparsable value; a whole number too large for a `usize` clamps instead of being called not a whole number, with a test |
  | 2     | 1        | One error: the overflow arm also clamped values such as `99999999999999999999x`, since the parser reports an overflow before reading the rest; guarded with an all-digits check and tested |

Summary: A `following` value which is a whole number too large for a `usize` is
clamped to the end of the document, like any other count which exceeds the
number of blocks, but only if every character of the value is a digit.

Analysis: The specification already says that a `following` larger than the
number of blocks is clamped, and that a value which can't be parsed to a whole
number is an error. A value such as `99999999999999999999` falls between these
rules: it is a whole number, but it doesn't fit in a `usize`, so the code
reported "must be a whole number", which is false. Since such a value exceeds
every document's block count, I made it clamp like any other count which does.
I rejected keeping it as an error, which contradicts both rules and gives a
misleading message, and parsing into a larger integer type, which only moves
the limit and still overflows for a longer value.

Review round 2 found a flaw in that fix: Rust's integer parser reads the digits
left to right and reports an overflow as soon as the number becomes too large,
before it reaches any non-digit. So `99999999999999999999x` was clamped instead
of being reported as an error. I now clamp an overflow only when the trimmed
value, after an optional leading `+`, consists entirely of ASCII digits, and
added tests for both cases; round 3 confirmed the fix for signs, non-ASCII
digits and source files. The decision keeps one rule for all counts (too many
blocks always clamps) while every value which isn't a whole number, however
long, still produces an error.
