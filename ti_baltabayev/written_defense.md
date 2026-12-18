Final project written defense
=============================

* Name: Baltabayev Timur
* GitHub userid: `timikxd`
* Project 1: dprint tabs (`indentedCode.useTabs` for dprint-plugin-markdown)
* Project 2: Project group creation tool

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/7)

* File: `indented-code-tabs-spec.md`

* Line number(s) in the modified file: 61-63, 85-110

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4     | 9        | Tab only where the code indent starts at a column that is a multiple of 4 (a tab after `- `/`> ` broke CommonMark); oracle moved from pulldown-cmark to the project's `commonmark_spec_check.rs`; code text defined by existing `codeBlock.preserveIndentation`; spec shortened from 254 to ~165 lines; added rationale for excluding fenced blocks |

Summary: The formatter writes a tab only where the code block starts at a
column that is a multiple of 4; everywhere else it keeps four spaces.

Analysis: In Markdown a tab does not mean "four spaces". It means "jump to the
next column that is a multiple of 4", counted from the start of the line. At the
top level a code block starts at column 0, so one tab reaches column 4, which is
exactly the indent that makes the lines code. Inside a list item (`- `) or a
block quote (`> `) the block starts at column 2, so the same tab only reaches
column 4: two columns of indent instead of four. The code block silently turns
into an ordinary paragraph, and the document no longer means what it did. Our
first spec simply wrote "container prefix, then a tab"; the round 4 review
caught that this breaks CommonMark.

We considered two other fixes. Adding extra spaces before the tab, so that it
starts at a multiple of 4, would change how lists and block quotes look, which
this option must not touch. Turning list indentation into tabs too, as the
earlier PR #253 tried, does not work either: list markers are 2 to 4 columns
wide and rarely end where a tab would. So the rule became: use a tab only where
it is guaranteed to mean four columns, and fall back to spaces elsewhere. The
output always means the same as the input, which we confirmed by formatting
every CommonMark spec example with the option on and checking that each one
still renders to the same HTML. Users still get tabs in the most common case, a
top-level code block. Later tests showed the column is not always
obvious (dprint writes nested quotes as `>> `, which starts at column 3), which
is why the rule is stated in columns rather than in types of containers.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/162)

* File: `group-creation-tool/spec.md`

* Line number(s) in the modified file: 204-234

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 6     | 4        | Added a Storage section after the instructor's feedback (SQLite tables, keys, transactions); `assignment` stores satisfaction and not-preferred counts so a formed result stays consistent; `name` refreshed at each sign-in (2 findings rejected) |

Summary: The database stores each set of formed groups as a snapshot,
including every student's satisfaction, instead of recomputing it later.

Analysis: The instructor noted that the spec did not say what data is stored or
how, so we added a Storage section: five SQLite tables (surveys, projects,
students, preferences and assignments), their keys, and the transactions that
write them. Writing it down exposed a real gap. The result page shows each
student's satisfaction, but nothing stored it. Students can keep changing their
preferences while the survey is open, so recomputing it from the current
preferences would make the page disagree with the CSV the organizer had already
downloaded and passed on to the team evaluation tool.

So the `assignment` table keeps each student's team, project, satisfaction and
number of not-preferred items, all computed at the moment the groups are formed.
We rejected two alternatives. Recomputing on every view is simpler, but the
result could then change under the organizer's feet. Blocking submissions once groups
are formed would stop the organizer from previewing groups before closing the
survey. With a snapshot, what the organizer sees and what they download are
always the same, and forming groups again simply replaces the snapshot in one
transaction. A test checks that a later submission leaves a formed result
unchanged.
