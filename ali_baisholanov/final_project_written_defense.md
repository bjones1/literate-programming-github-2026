Final project written defense
=============================

* Name: Alibek Baisholanov
* GitHub userid: alibekbtu
* Project 1: Standardize htmd testing — team 1
* Project 2: Team evaluation 2

Design decision 1
-----------------

* [Pull request: standardize htmd testing — 1](https://github.com/bjones1/htmd/pull/13)
* File: `spec.md`
* Line numbers in the modified file: [138–183](https://github.com/Samboeng76/htmd/blob/4562acbc7a1789cb936c0e5dd11dcdd7688e5da8/spec.md#L138-L183).
* [Instructor feedback that prompted the revision](https://github.com/bjones1/htmd/pull/13#discussion_r4556222651).
* Table entry from the associated final-stage specification review, recorded in [submission.md, lines 532–539](https://github.com/Samboeng76/htmd/blob/4562acbc7a1789cb936c0e5dd11dcdd7688e5da8/submission.md#L532-L539):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 0 | Reviewed the revised whitespace-aware comparison, protected code/pre content, documented expectations, and exact Markdown checks; no further changes were requested. |

Summary: I use context-aware HTML comparison while keeping code/pre text and Markdown stability exact.

Analysis: The instructor's review identified that the earlier source-exact
criterion was too strict for a converter that intentionally transforms
whitespace. I therefore adopted a comparison of parsed HTML structure and
content, with controlled ASCII-whitespace normalization in ordinary text.
The important boundary is context: code/pre text and descendants remain
exact, inline word separators must survive, and NBSP, attributes and comments
retain their parsed values. This lets harmless renderer formatting pass
without allowing a changed code sample or missing word separator to count
as preservation.

Literal source equality would reject legitimate formatting changes, while
collapsing whitespace everywhere would conceal content loss. The chosen
policy makes that tradeoff explicit and testable. For example, ordinary
`<p>a\t \nb</p>` may match `<p>a b</p>`, whereas replacing a newline inside
`pre` with a space must fail. HTML equivalence also does not establish
Markdown stability, so I retained the separate exact assertion
`M(R(H)) == M(H)` under fixed options. Approved differences require an
independently justified expected result rather than accepting whatever
the converter currently produces.

Design decision 2
-----------------

* [Pull request: Team evaluation 2](https://github.com/bjones1/CodeChat_Editor/pull/173)
* File: `team_evaluation_2/spec.md`
* Line numbers in the modified file: [410–426](https://github.com/kim01111/CodeChat_Editor/blob/c91dd2eb13e9a6082a09efaafa4bd4f246a0bfff/team_evaluation_2/spec.md#L410-L426).
* Table entry from the associated draft specification review, recorded in [submission.md, lines 191–196](https://github.com/kim01111/CodeChat_Editor/blob/c91dd2eb13e9a6082a09efaafa4bd4f246a0bfff/team_evaluation_2/submission.md#L191-L196):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 5 (5 P2) | Fixed organizer access and combined roles, bound sign-in names to immutable Microsoft identities, applied rating validation per answered question, compared normalized percentages for justification, and aligned live sum warnings with the accepted tolerance. |

Summary: I compare normalized rating shares before rounding and preserve the original point allocations.

Analysis: LLM review exposed an inconsistency between accepting a non-100
total after confirmation and testing equality on raw points. The allocation
`0, 0, 1` passed the old one-point equality tolerance, although its normalized
shares are `0%, 0%, 100%`. I changed the rule to compare full-precision
normalized percentages. For an answered rating question with a justification
prompt, a spread greater than one percentage point requires an explanation.
This makes the decision consistent with the shares shown in the report,
regardless of the scale of the submitted positive total.

A raw-point tolerance is scale-dependent; requiring every total to be exactly
100 would also block the deliberately supported warning-and-confirmation
workflow. Normalization preserves that workflow while applying one consistent
inequality rule. Raw values remain stored so the report can reproduce the
student's actual allocation; zero totals are rejected because normalization
would be undefined. The one-percentage-point tolerance accommodates rounded
equal allocations such as `33, 33, 34`. Equality is decided before display
rounding, and the implementation can compare
`100 * (max(raw) - min(raw)) > sum(raw)` without rounding a division.
