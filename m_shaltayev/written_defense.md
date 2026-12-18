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

Summary: A round-trip difference is accepted only if it is a listed standard
deviation or a section of `translation_approach.md` explains it; any other
difference is an htmd bug.

Analysis: My draft already let a test expect a lossy round trip if it named the
section of `translation_approach.md` which explains the loss. But it called
every difference a "failure", and its last migration step had no default:
"Record each failure found as a known failure, or as a bug to fix." The
instructor's review asked: "How do you deal with HTML that isn't converted
exactly, per design decision in the spec/code?" The answer now has three
classes. Line 59 lists the standard deviations, which Markdown or pulldown-cmark
cannot keep and which need no reason: for example, `<b>` comes back as
`<strong>`, because htmd writes both as Markdown strong emphasis. A loss which
the design accepts, such as a comment inside a paragraph, whose newlines htmd
collapses to spaces ("Translating HTML nodes"), names its section (line 61). Every other difference is a bug: fix
htmd, or keep the case in its own `#[ignore]` test (line 63).

Review round 6 tightened both rules. Finding 3 showed that "inline content
comes back inside `<p>`" was too broad. It let two adjacent lists, which come
back as one loose list with a `<p>` in each `<li>`, pass as standard, and it
hid the `<p>` around `a<del>x<hr>y</del>c`, which changes the DOM. Line 59 now
limits this deviation to the root and to a blockquote, and to content with no
block element. Finding 6 showed that the reviewed text, "If no section explains
it, add one first", let a test writer turn any bug into "by design". The review
offered two fixes: name who approves a new section, or make an unexplained loss
a bug by default. I chose the default, because it needs no reviewer: a test
writer cannot turn a bug into a deviation by adding text. Another option is for
the comparison helper to treat `<b>` and `<strong>` as equal, as it already
ignores whitespace which does not change rendering. But they are different
elements in the DOM, and a rule in the helper would accept the change in every
test with no expected string to show it. Line 59 writes each accepted change
down; because the broad `<p>` rule was written there, finding 3 could find it.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/160)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 313-314

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4 | 4 | No factual errors; `_gathered` now gathers under an `<h4>`, so it shows a heading keeps its level; the shared-rules row no longer claims to be complete; the sentence about translation order narrowed to other documents |

Summary: I changed the inputs of tests which passed for a plausible wrong
implementation, so that each one fails for it: `_gathered` now gathers under an
`<h4>`, and the `<div>` case has a block before its tag.

Analysis: My Testing section requires tests to compare complete values, "so
that an extra or a missing block fails the test" (lines 313-314). My
implementation review round 1 found that all tests passed, but some could pass
wrongly: a complete comparison catches nothing when the wrong implementation
gives the same value. `_gathered` guards the rule, written by a teammate, that
a gathered heading keeps its level, since "the gathered copy is a quotation of
the original" (lines 287-289). The test gathered under an `<h1>`, where an
implementation which renumbered the copy one level below the gather heading
also gives `<h2>`. I changed the gather heading to `<h4>` (`tests.rs` lines 3470
and 3482), where renumbering gives `<h5>`; spec review round 4 records this
change. My implementation review round 2 found the same problem in a `<div>`
case which I had just added: the tag sat directly in the `<div>`, which held no
other block, so the nearest block holding the tag was the top-level block, and
both implementations gave the same output. A block before the tag now separates
them (`tests.rs` line 3554). Before these changes, no test could fail if an
implementation renumbered gathered headings, or started a fragment in a `<div>`
at the nearest block.

An alternative is a substring check that the content contains `<h2>`, but it
is just as blind under an `<h1>`, and it also passes when an extra block leaks
in. Another is mutation testing, such as `cargo-mutants`, which changes the
code and checks that some test fails. But the correct code copies the heading
unchanged and has no level arithmetic to mutate, so no mutation renumbers the
copy. Under an `<h4>`, a copy renumbered one level below the gather heading
(`<h5>`) or to its level (`<h4>`) both differ from `<h2>`, and `<h4>` matches
the example in the spec (lines 287-288), so the test and the spec show the same
case.
