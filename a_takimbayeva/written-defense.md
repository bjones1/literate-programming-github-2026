<h1>Final project written defense</h1>

* Name: Aiym Takimbayeva
* GitHub userid: `Aiym-Takimbayeva`
* Project 1: git-hints
* Project 2: Team evaluation 1 (Results report section)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/176)

* File: `team_evaluation_1/spec.md`

* Line number(s) in the modified file: 1881-1899

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                       |
  | ----- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 3     | 8        | Separate `no_ratings` reason; ratings stored as exact decimals; rules required from Student responses listed; frontend tests; open-run note; blanks differ from `team.py` |

Summary: A student's answer to a rating question has four distinct states (no
response, no ratings, total zero, and rated), and only a rated answer counts in
the averages.

Analysis: My first draft only separated "no response" from "total 0" and
counted every blank as 0. The LLM reviews showed that this hid cases that
change what the instructor sees. A student who submits but leaves every rating
blank would be shown as "Total 0", as if they had rated everyone zero, and in a
later version as "No response", next to text answers that prove they did
respond, so the page contradicted itself. A student who types 0 for everyone
also needs its own case, since normalization divides by the student's total.
Defining four states gives every empty grid column one exact reason, which the
API returns as `no_response`, `no_ratings`, or `total_zero`, so the backend,
the frontend, and the tests all agree on the same cases.

I considered two alternatives. Treating every blank as 0, as many forms do,
cannot tell "gave no ratings" from "gave zero to everyone". Following the
reference `team.py`, which drops blanks from the total, makes a column sum to
less than 100 and leaves cells showing "No data". I chose to count a blank as 0
only inside a rated answer, so every non-empty column sums to exactly 100. This
decision also reached outside my section: it only works if Student responses
stores a blank as blank, not as 0. I listed that dependency in the spec and
asked my teammate, who then specified that blanks are stored as `null`. I
learned that a report is only as exact as the data stored for it, so the
report's design had to shape how another section stores responses.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/176)

* File: `team_evaluation_1/spec.md`

* Line number(s) in the modified file: 1921-1929

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                         |
  | ----- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 2     | 12       | Rounding with exact fractions and half away from zero, never `-0.0`; blank, all-zero, and rated answers defined; formula comparison with the example corrected; tests 10-13 |

Summary: The report computes every average and delta with exact fractions and
rounds only the returned value, to one decimal place with halves rounded away
from zero, never using Python's `round()` or floating point.

Analysis: The report's averages and deltas decide how an instructor sees each
student's share of the work, so the same input must always give the same
number. My first draft only said "round to one decimal place". The second
review showed why this is not enough: Python's built-in `round()` rounds halves
to even, so `round(0.25, 1)` returns 0.2, and a delta of -0.04 rounds to
`-0.0`, which would appear on the page as "-0.0%". Floating point also stores
33.3 inexactly, so a value that should land exactly on a .x5 boundary can round
the wrong way. Without an exact rule, two correct implementations of the same
spec could print different averages for the same team.

The alternatives were to keep the default `round()`, or to use `Decimal` with
`ROUND_HALF_UP`. The default fails on the cases above. `Decimal` works only if
the value is first converted exactly, and a later review showed that converting
a `Fraction` through a 28-digit `Decimal` division can round twice. I chose to
compute with `fractions.Fraction` and round the fraction directly with
q = floor(|x| · 10 + 1/2), which is exact and cannot produce `-0.0`. This also
required ratings to be stored as exact values (integer hundredths) rather than
floats, and it let me write tests with exact expected results, such as an
average of exactly 33.25 returned as 33.3. I learned that "round to one decimal
place" sounds obvious, but in a specification it must name the exact rule,
because the obvious implementation is wrong.
