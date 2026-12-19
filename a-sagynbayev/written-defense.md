Final project written defense
=============================

* Name: Alisher Sagynbayev
* GitHub userid: a-sagynbayev
* Project 1: dprint-plugin-markdown: tabs for indented code blocks
* Project 2: Project group creation tool

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/7)

* File: `indented-code-tabs-spec.md`

* Line number(s) in the modified file: 37-42, 99-101

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 5     | 6        | Nested block quotes are written `>> ` (column 3), not `> > `; only empty lines skip the code indent; definition lists added as containers; oracle switch `SPEC_INDENTED_CODE_TABS` named |

Summary: The container prefix is defined as the exact text dprint writes, so
nested block quotes (`>> `, start column 3) get four spaces, not a tab.

Analysis: The option writes a tab only when the code indent starts at a
multiple of 4. CommonMark expands a tab to the next tab stop counted from the
start of the line, so a tab anywhere else supplies fewer than the four columns
a code block needs. The rule is therefore only correct if the start column is
computed from what the formatter actually writes. The spec assumed nested block
quotes are written `> > ` (start column 4, so a tab). Round 5 checked the spec
against real formatter output and showed that dprint writes `>> `, start column 3.
A tab there supplies one column, and the code block turns into a paragraph.
After the fix, the Definitions section states exactly how quote markers are
written (`>> `, and `>   > ` when a list separates two quotes). The container
table lists `>> ` as four spaces and `>>> ` as a tab. Tests were added for
`> - > ` and `> 10. > `. The implementation follows this definition by mirroring
`gen_block_quote_markers`, and implementation review round 1 confirmed the same
start-column fix in the code.

One alternative was to change the quote output to `> > ` so the old table
would be right. That would change formatting for every user, even with the
option off, which goes against the spec's rule that only the code indent
changes and that all existing tests pass unmodified. Another was to state only
"a multiple of 4" and leave the prefix to the implementer. But then the rule
cannot be checked: the start column depends on how markers are written, and an
implementer following the old table would produce broken output. The
CommonMark oracle would catch this only for nested quotes that appear in its
examples. Defining the prefix by the formatter's real output makes the start
column computable from the spec alone and keeps every container case correct.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/162)

* File: `group-creation-tool/spec.md`

* Line number(s) in the modified file: 131-138

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2     | 3        | Project assignment replaced only when it improves the result, so the search cannot cycle (2 findings rejected) |

Summary: Step 2 of the local search keeps its new project assignment only if
the result is better, so every change strictly improves the assignment and the
search always ends.

Analysis: "Better" compares total satisfaction first and the least satisfied
student second. Step 3 already applied a swap only when it made the assignment
better, but step 2 always replaced the projects with the solver's answer.
`linear_sum_assignment` maximizes only the sum of `w · P` and ignores the
tie-break, so it could return a project assignment with the same total but a
worse least-satisfied student. That undid the previous swap. The next pass
could then redo the swap, and step 4 ("repeat until neither changes") would
never stop. With the fix, steps 2 and 3 both accept only strict improvements.
There are finitely many assignments, so the search must end, and it still
gives the same result every time. Round 4 completed the guarantee: it rounds
values to 9 decimals before comparing, so "better" is a strict order and no
chain of improvements can return to its start.

An iteration cap would also stop the loop, but the result would depend on an
arbitrary number, and the cycle would still be there. Making step 2 respect the
tie-break would need a different solver, because the least satisfied student
depends on teammates as well as projects, which a linear assignment cannot
express. That adds a dependency against the decision to rely only on SciPy.
Running step 2 just once at the start would lose the gain from reassigning
projects after members change. The chosen rule costs one sentence, needs no
new tools, and makes termination something the spec itself guarantees rather
than something the implementation has to hope for.
