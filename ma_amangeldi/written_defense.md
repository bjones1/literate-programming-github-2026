Final project written defense
=============================

* Name: Madina Amangeldi
* GitHub userid: `Themaddelina`
* Project 1: `git-hints`
* Project 2: Team Evaluation 1 (Student responses section)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/literate-programming-fall-2024/pull/12)

* File: `spec.md`

* Line number(s) in the modified file: 2738-2747, 3150-3158

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                  |
  | ----- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------ |
  | 8     | 7        | Required `explain` to keep the interrupt and quit signals from ending `git-hints` while Git runs, so that Ctrl+C still reports Git's exit code and standard error, with a test for exit code 130. |

Summary: While the wrapped Git command runs, `git-hints explain` ignores the
interrupt and quit signals by catching them with a handler that does nothing,
so that Git alone decides how the command ends, and its exit code (128 + N for
signal N) and captured standard error are still reported.

Analysis: The whole purpose of `git-hints explain -- <command>` is to report
how Git ended and to select reactive hints from its exit code and standard
error, which the specification captures and prints only after Git exits. Ctrl+C
sends `SIGINT` to the entire foreground process group, so it reaches both Git
and `git-hints`. Without this requirement, Python turns the signal into a
`KeyboardInterrupt` in `git-hints`, which ends with a traceback before Git has
finished, and the captured standard error and the exit code are lost. That is
exactly the case where the user most needs an explanation, such as interrupting
a hanging `git push` or `git fetch`. With this decision, `git-hints` keeps
running, Git handles the signal as it normally would, and the exit code is
reported as 130, matching the POSIX shell rule of 128 + N that the same
paragraph defines for any signal. Step 6 of the failure-reporting test makes
this testable without a terminal: a shell alias runs `kill -INT 0` in a new
session, so both processes receive `SIGINT`, as they would from Ctrl+C.

I rejected three alternatives. Catching `KeyboardInterrupt` around the wait
still lets the signal interrupt `git-hints` at an arbitrary point, and it keeps
`git-hints`, not Git, in charge of the outcome. Setting the signals to
`SIG_IGN` is simpler, but an ignored signal stays ignored across `exec`, so Git
itself could no longer be interrupted, which is why the specification requires
a no-op handler: a caught signal is reset to its default action in the child.
Forwarding the signal to Git is unnecessary and would deliver it twice, since
the terminal already sends it to Git. The handler must also be installed before
Git is launched (round 11), because otherwise a Ctrl+C in the short window
between launching Git and installing the handler would still end `git-hints`.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/176)

* File: `team_evaluation_1/spec.md`

* Line number(s) in the modified file: 1346-1374

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                   |
  | ----- | -------- | --------------------------------------------------------------------------------------------------- |
  | 2     | 10       | Equality in integer hundredths; exact warning messages; drafts compared by `submitted_at`; raw JSON |

Summary: Whether a student's rating points are equal, which decides whether an
explanation is required, is computed after scaling the points to 100 as the
report does, using exact integer hundredths with no division: the points are
equal when $T = 0$ or $100 (h - l) \le T$.

Analysis: This rule decides whether the explanation field is required, and it
runs in two places, the browser form (JavaScript) and the backend (Python).
If they disagree, a student can submit a form the browser accepts, only for the
backend to reject it with a 400, or the reverse. Round 1 changed the rule from
comparing the raw values to comparing them after scaling to a total of 100,
because the total need not be 100 and the report always scales: raw values of
1, 0, and 0 differ by only 1, yet the report shows them as 100, 0, and 0, which
is clearly unequal. However, scaling divides by the total, and floating-point
division and addition produce results such as `33.1 + 33.2 + 33.7 =
100.00000000000001`, which would make the running total display a spurious
error and wrongly trigger the "not 100" warning. Round 2 therefore defined the
whole computation, including the total and the warnings, in integer hundredths:
points are stored as integers from 0 to 10,000, and multiplying out the
division gives the test $100 (h - l) \le T$, which uses only integer
operations and gives the same answer in both languages.

The alternatives were weaker. Requiring exactly equal values is impossible to
satisfy in many teams, since 100 points cannot be split equally among three
teammates (33, 33, and 34), so the rule allows a difference of at most 1 after
scaling. Comparing floating-point values with a tolerance would require both
implementations to choose the same tolerance and rounding, and a decimal type
would need a library in the browser, since JavaScript has none built in.
Integer hundredths need neither, they match the two-decimal input that the form
accepts, and every possible sum stays far below the range where JavaScript
numbers stop representing integers exactly. The same representation is used in
the `RATING` table and the API, so no value passes through floating point
anywhere between the form and the database.
