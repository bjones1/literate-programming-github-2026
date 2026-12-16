Final project written defense
=============================

* Name: Yuriy Kim
* GitHub userid: `kim0111` (htmd); `kim01111` (CodeChat Editor)
* Project 1: htmd: standardize htmd testing (round-trip testing strategy)
* Project 2: CodeChat Editor: Team evaluation 2

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/13)

* File: [`spec.md`](https://github.com/Samboeng76/htmd/blob/4562acbc7a1789cb936c0e5dd11dcdd7688e5da8/spec.md)

* Line number(s) in the modified file: [60-72](https://github.com/Samboeng76/htmd/blob/4562acbc7a1789cb936c0e5dd11dcdd7688e5da8/spec.md?plain=1#L60-L72)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                          |
  | ----- | -------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 1     | 5        | Corrected the example's names and `Option` wrapping, marked defaulted fields as optional, made the `id` field optional, and classified the comparator self-tests as kept. |

Summary: Every test-case field except the input `html` and its expected result
has a default (`Options::all()`, the Faithful baseline, `Stable`), and `id` is
optional, so a case states only what it tests.

Analysis: The draft required every field of every case: a unique `id`, the full
htmd options, and pulldown-cmark flags that were empty unless overridden. The
instructor's review asked for [`Options::all()` by
default](https://github.com/bjones1/htmd/pull/13#discussion_r4556151724) and
[questioned the
`id`](https://github.com/bjones1/htmd/pull/13#discussion_r4556163065), since the
test function name already identifies the test. My final LLM specification
review (round 1) then found that the field table still marked the defaulted
fields as required and the `id` as mandatory. This matters because the spec
reviews all 227 integration tests and moves every in-scope case to one format.
Section 1.1 names the problem it set out to fix: the old helpers read Markdown
back with different pulldown-cmark flags (none, math, tables, or both). With
empty flags as the default, each case would choose its own flags again and
recreate that inconsistency. A table or math expression would also read back as
plain text and fail for reasons unrelated to htmd.

With defaults, a case is written as `Case { html, expected_markdown,
..Case::default() }`, and any non-default value becomes a signal that needs a
reason. This was confirmed during implementation: implementation review round 1
removed 51 pulldown-cmark overrides that no case needed. It kept only the five
smart-punctuation exceptions, where the extension rewrites `--` or `"` in the
input. I also rejected the LLM's suggestion to record those as a
`DocumentedDifference`, since the change comes from a parser extension, not from
a loss in htmd's translation. I rejected the alternative of a required `id` for
the same reason it is weak in general: it duplicates the function name and goes
stale. The `_line_NNNN` labels that the last implementation review (round 3)
found already pointed to the wrong source lines. A failure report names the test
and the row number, which is enough to locate a case, so `id` stays an optional
label.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/173)

* File: [`team_evaluation_2/spec.md`](https://github.com/kim01111/CodeChat_Editor/blob/c91dd2eb13e9a6082a09efaafa4bd4f246a0bfff/team_evaluation_2/spec.md)

* Line number(s) in the modified file: [466](https://github.com/kim01111/CodeChat_Editor/blob/c91dd2eb13e9a6082a09efaafa4bd4f246a0bfff/team_evaluation_2/spec.md?plain=1#L466) (Run
  entity notes); [267-276](https://github.com/kim01111/CodeChat_Editor/blob/c91dd2eb13e9a6082a09efaafa4bd4f246a0bfff/team_evaluation_2/spec.md?plain=1#L267-L276) (`RUN-4`)

* Table entry from the associated spec review round:

  | Round | Findings                         | Main changes made                                                                                                                                                                                                                                              |
  | ----- | -------------------------------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 1     | 13 (0 major, 7 minor, 6 trivial) | Defined when a run is open in one rule, made the Microsoft object ID unique, stated that unanswered optional questions store no Answer, listed report questions in run order regardless of type, and added evaluation deletion to `DATA-3` (6 fixed, 7 rejected). |

Summary: A run is open if and only if its `status` is `open` and its `closes_at`
is unset or still in the future, a single rule that replaces letting `status`
alone decide.

Analysis: Almost every student-facing behavior depends on whether a run is open.
That includes accepting or changing a response (`RUN-4`), showing the read-only
form (`STU-8`, tested by TC-10), the "This evaluation closed at (time)" message
(9.1), and the report's "still open" note (`REP-1`). The draft made `status` the
only open/closed switch. The second review round of the draft then showed the
gap: if `status` is updated some time after `closes_at` (for example by a
periodic job), a late submission is accepted, although `RUN-4` says the run
closes at that moment. The review also showed that an automatic close could
overwrite the time of an earlier manual close. The fix added "counts as closed
from exactly `closes_at`", but it left two competing rules, "`status` decides"
and "`closes_at` decides". The final review round 1 flagged this contradiction,
and I merged both into the one predicate above.

I considered two alternatives. Using `status` alone, written by a scheduler, is
simple, but correctness then depends on when the scheduler runs, and two
implementations would accept different late submissions. Deriving the state from
`closes_at` alone cannot represent the organizer's manual close and reopen. The
chosen rule keeps `status` for the organizer's intent and checks the deadline
when a response is saved. As a result, a delayed `status` write never changes
behavior and the spec does not depend on a scheduler, which keeps it
technology-neutral. The rule also settles the edge cases: an automatic close
records `closed_at = closes_at`, so the 9.1 message shows the real deadline.
Closing an already closed run changes nothing, so a manual close keeps its own
time. Reopening clears `closes_at`, which TC-29 tests; otherwise a reopened run
would count as closed again at once.