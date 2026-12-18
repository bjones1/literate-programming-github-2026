# Final project written defense

* Name: Miras Shaltayev
* GitHub userid: `miras-kbtu`
* Project 1: htmd: standardize testing
* Project 2: CodeChat Editor: Markdown fragments

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/11)

* File: `testing_approach.md`

* Line number(s) in the modified file: 57-65

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 6 | 15 | Spec cut back from about 2,450 to 1,490 words before this round; standard deviations which fail property 3 use `assert_faithful_unstable`; the `<p>` deviation limited to content with no block element; `ENABLE_TABLES` and `ENABLE_MATH` required; an unexplained loss is a bug |

Summary: The draft's single "Known failures" rule became three classes of
round-trip difference: standard deviations, which need no reason; deviations by
design, which name the section of `translation_approach.md` that explains them;
and bugs. A loss which no section explains is a bug.

Analysis: htmd does not convert all HTML exactly, so the round-trip check needs
a rule for expected differences. My draft called every such difference a
failure and left the choice to the test writer: "Record each failure found as a
known failure, or as a bug to fix." The instructor's review asked: "How do you
deal with HTML that isn't converted exactly, per design decision in the
spec/code? There should be a way to allow this and document the deviations."
Two problems in the draft rule answer this question. First, it gave no place
to differences which every test meets and which change no rendering: `<b>`
comes back as `<strong>`, since Markdown has one syntax for both. These are now
standard deviations (line 59), so that each test does not repeat a reason.
Second, it had no default. A loss which the design accepts, such as the `<p>`
which wraps two `<br>` elements at the document root ("At the document root"
in `translation_approach.md`), is now a deviation which cites that section
(line 61). Every other difference is a bug, kept in its own `#[ignore]` test
with the correct expectation (line 63).

Review round 6 showed that two looser versions let real losses pass. First,
the standard deviations said that inline content comes back inside `<p>`. A
review probe showed that `<ul><li>a</li></ul><ul><li>b</li></ul>` comes back as
one loose list. Two lists became one, which is a real loss, but this wording
classified it as standard. The `<p>` deviation now applies only at the root and
in a blockquote, to content with no block element. Second, the reviewed text
said: "If no section explains it, add one first." The review showed that a test
writer could then turn any bug into "by design" by writing a new section. Line
61 now makes a loss which no section explains a bug.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/160)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 313-340

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4 | 4 | No factual errors; `_gathered` now gathers under an `<h4>`, so it shows a heading keeps its level; the shared-rules row no longer claims to be complete; the sentence about translation order narrowed to other documents |

Summary: The Testing section ties the Markdown fragment rules to named tests
which compare complete values, and review changed the test inputs so that a
plausible wrong implementation fails them.

Analysis: My first draft of the Testing section already required complete
values, "so that an extra or a missing block fails the test" (lines 313-314).
Review showed that complete values alone are not enough: all tests passed, but
some could pass wrongly. A complete comparison catches nothing when a wrong
implementation produces the same value. `_gathered`, the test listed for
"Rendering a fragment's content" (line 336), guards the rule that a gathered
heading keeps its level (lines 286-288). The rule exists because the gathered
copy is a quotation, and one stored content serves every gather element, at any
heading level. The test gathered a `##` section under an `<h1>`. An
implementation which renumbered the copy one level below the gather heading
would also show `<h2>` there, so the test could not see the violation. The test
now gathers under an `<h4>` (`tests.rs` lines 3470 and 3482), where renumbering
gives `<h5>` and the test fails.

The same principle caught a weak fix. The implementation review added a `<div>`
case for the rule that a fragment in an HTML container begins with that entire
top-level block. The next review found that the tag was in the only block of
the `<div>`. So an implementation that starts at the nearest block, and one that
starts at the top-level block, gave the same output. A `<p>Before.</p>` before
the tag (`tests.rs` line 3554) separates them. I rejected the alternatives,
because they leave the rule untested. A test which keeps the `<h1>` passes for
the right and the wrong implementation. A substring check such as "the content
contains `<h2>`" is equally blind, and it also passes when an extra block leaks
in. Round 4 also changed the table row "Rules shared with source files" to
"Some rules shared", so that the table does not claim full coverage.
