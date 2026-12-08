Askar Oralkhan - written defense
================================

* Name: Askar Oralkhan
* GitHub userid: askaroralkhan
* Project 1: dprint-plugin-markdown: A `<br>` starts a new line
* Project 2: CodeChat Editor: collapsing headings (team Collapsing headings 1)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/6)

* File: `src/generation/br-new-line-spec.md`

* Line number(s) in the modified file:
  [71–79](https://github.com/askaroralkhan/dprint-plugin-markdown/blob/fd3b824fd8c8e5410b930df75e032f49638263b0/src/generation/br-new-line-spec.md#L71-L79)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 5     | 9        | Simplified: the break is written only before text that begins with a letter, replacing the block-start exceptions (`never` mode could still make a list); no break above a table delimiter row or inside inline `<pre>`; setext handling only when the option is on |

Summary: The formatter writes a line break after a `<br>` only when the text
that follows begins with a letter, instead of listing each kind of block start
that must not get one.

Analysis: After four review rounds, the rule had grown into a list of
exceptions: no line break when what follows would start a block (a list marker,
`#`, `>`, a code fence, a thematic break, a footnote definition, an HTML block
tag or a setext underline), plus a clause for list markers that applied only in
some `textWrap` modes. Round 5 showed that the list was still incomplete. In
`never` mode the new line takes in the next source line, so `a<br>1.⏎b` became
an ordered list and `a<br>**⏎*` became a thematic break. The reviewer suggested
one more patch. Instead, I replaced the whole list with a single positive
condition: write the line break only when what follows begins with a letter. A
line that begins with a letter only continues the paragraph, apart from a table
header row and a definition-list term, which keep their own exceptions. Although
round 5 also added new cases, the spec shrank from 223 to 217 lines, the next
round found 4 issues instead of 9, and later rounds found narrower cases, such
as text that could complete a link reference definition or become a table
header.

The obvious alternative was to keep patching: add `never` to the list-marker
clause and go on to the next round. I rejected it because every round had found
a new block start or a new interaction between a block start and a wrapping
mode, and the assignment warns that this kind of growth overspecifies the
result. Another option was to format the paragraph, parse the output again and
fall back when its structure changed; that would catch every case, but it makes
the formatter parse its own output and is harder to specify and test. The price
of the letter rule is that a `<br>` followed by `**bold**`, inline code or a
link stays on its line. I accepted that and stated it in the spec, because a
missed break is harmless while a wrong break changes the document. The
implementation built on this rule passes all of its tests.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/165)

* File: `client/src/collapsing-headings-spec.md`

* Line number(s) in the modified file:
  [91–97](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/client/src/collapsing-headings-spec.md#L91-L97)
  (rule 5) and
  [211–217](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/client/src/collapsing-headings-spec.md#L211-L217)
  (Implementation, folds in source files)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 5     | 15, plus 8 simplifications | Folds start at a section's first code, and only the outermost collapsed sections are folded; one rule that the generated elements don't change any key or edit, with the TinyMCE cases that break it; undo, copied content, links, search and new or split headings covered; the cursor defined; example 9 corrected and example 11 extended; rules 2, 5, 8 and 9 shortened |

Summary: In a source file, each collapsed section is folded with CodeMirror's
own folding starting at the section's first code, and only the outermost
collapsed sections are folded.

Analysis: Rule 5 said that the code and whole doc blocks of a collapsed section
are folded with CodeMirror's own folding, with a fold for every collapsed
heading. In round 5 the reviewer ran CodeMirror and found two ways this breaks,
which I confirmed in headless Chrome with a real editor. First, a fold that
starts at a doc block leaves that block visible and draws no placeholder, so a
section made of a single doc block hides nothing at all; the reviewer found
about 55 places in the repo's own comments with this layout. Second, a collapsed
section inside another collapsed section drew a second placeholder, and two
equal folds added together were stored twice, so one unfold removed both. So
each fold now starts at the section's first code, the doc blocks before that
code are hidden the same way as hidden parts of doc blocks, and only the
outermost collapsed sections are folded. Each fold now belongs to exactly one
section, so its placeholder, the fold gutter, Unfold Code and Unfold All all
expand that section, and most of the Implementation text about nested and shared
folds could be deleted.

Starting each fold one position earlier would also hide the first doc block,
but then a cursor at the end of the heading's doc block would be inside the
fold and open the section while the cursor is still on the heading. Keeping a
fold for every collapsed heading would keep the duplicate placeholders and the
shared unfolds. Replacing CodeMirror's folding with our own decorations would
avoid both problems, but it would lose the fold gutter and the Unfold commands,
and it goes against Dr. Jones's advice to use the folding CodeMirror already
has. The chosen design keeps CodeMirror's folding and changes only where a fold
starts and which sections get one. It also shows why the reviewer had to run
code: both problems come from how CodeMirror draws its decorations, which
reading the spec could not reveal.

AI use
------

Claude Opus 5.5 (in Claude Code) filled in the template fields and drafted both
Analysis sections from my review logs, review outputs and notes. I checked the
facts against the specs and reviews and edited the text.
