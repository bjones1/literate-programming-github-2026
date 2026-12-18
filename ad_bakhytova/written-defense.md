# Final project written defense

* Name: Ademi Bakhytova
* GitHub userid: `adeemss`
* Project 1: htmd and pulldown-cmark playground
* Project 2: Project Group Creation Tool

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/14)

* File: `pulldown-cmark-htmd-demo-2/htmddemo2-spec.md`

* Line number(s) in the modified file: [313-319](https://github.com/bjones1/htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L313-L319)


* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | 2 | 30 (6 contradictions, 10 technical issues, 8 ambiguities, 6 missing requirements) | Corrected htmd API assumptions, improved WASM panic handling, fixed the GitHub Pages deployment path, added CSP protection for sandboxed previews, clarified permalink encoding, and improved CI configuration, testing requirements and UI accessibility; 5 design decisions (C1, C2, C3, C7, D1) were left for team confirmation, and B5/C8 kept documented caveats. |

Summary: Add a restrictive Content Security Policy (CSP) to sandboxed HTML previews to prevent external resource requests.

Analysis: The playground needs to render potentially untrusted HTML so users
can compare the original page with the converted result. This is especially
important in Faithful mode, which can preserve raw HTML in Markdown. The initial
specification required sandboxed iframes to isolate previews and restrict script
execution, but sandboxing alone does not prevent external resource requests. For
example, a remote image could contact a third-party server even with JavaScript
disabled, exposing the user's IP address and violating the no-network
requirement. I addressed this gap by specifying a restrictive Content Security
Policy (CSP) with default-src 'none' and limited exceptions for inline styles
and embedded data: resources. Remote images therefore appear broken, while
permitted formatting and embedded images remain visible. This makes the security
requirement concrete and testable without changing the converter itself.

Rendering HTML directly in the main page would be simpler but would allow
untrusted content to interfere with the application. Displaying escaped HTML as
plain text would be safer but would defeat the purpose of visual comparison.
Sanitization alone could miss elements or attributes that trigger external
requests. Combining CSP with iframe sandboxing provides complementary,
browser-enforced protection while preserving useful previews. The trade-off is
that external images, styles, and fonts cannot be reproduced, but this is
acceptable given the privacy and no-network requirements. The final
implementation applies CSP to both previews in frame.rs and uses sandboxed
iframes in app.rs. It also removes unsafe elements and restricts navigation
to address cases that CSP alone does not cover. This layered approach reduces
reliance on any single security mechanism while preserving the playground's
main functionality.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/161) 

* File: `group-creation-tool/submission.md`

* Line number(s) in the modified file: [933-949](https://github.com/dkaimekinmasters/CodeChat_Editor/blob/e870fef8d75508d72c231ea7ab952975e7b5a809/group-creation-tool/submission.md?plain=1#L933-L949)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | 7 | Rated 9/10; 14 findings in total, several of them Low findings carried over from earlier rounds. **Medium:** exact `BigInt` fractions put the 60-second limit at risk (a pass over ~125,000 swaps, each changing ~46 students' satisfaction, with denominators of hundreds of bits), the forming-time limit names no *k* or preference density (*k* = 250 is far costlier than the default), Rename has no collision or validity rules, "letter" in the CSV file name is undefined for Cyrillic or Kazakh titles, lists pasted from Outlook or Teams (`Name <a@uni.edu>; …`) are mostly dropped, "last change" for automatic deletion is undefined in the spec. **Low:** the dead "fewer than *k* students in all" clause, loose userid syntax (`a@.edu`, `a@b.`) and no warning for other organizations' domains, rounding of halves in option fields, both weights at 0 leave the groups to the tie-break, "until the organizer changes it" for typing the default value, WCAG 2.1 instead of 2.2, the 2-second page limit vs. a cold-started `signIn` function, no way for a student to withdraw saved preferences. Expected results table, teammate-part table and group-size examples (50, 500, 13 and 7 students) verified correct by hand, each with one best assignment. | Identified performance risks in exact fraction calculations and proposed benchmarking the group formation algorithm, with a hybrid floating-point and exact-arithmetic approach if necessary. (Review recommendations; no specification changes recorded.) |

Summary: Retain exact score comparison and validate the 60-second performance target with a representative benchmark before selecting a possible floating-point filter with exact fallback.

Analysis: The Group Creation Tool assigns students to projects and groups by
maximizing their combined satisfaction, calculated from ranked project and
teammate preferences. The specification requires exact fraction comparison so
that rounding cannot turn unequal scores into ties or cause the algorithm to
accept a move that does not genuinely improve the assignment. However, in my
round 7 review I identified a feasibility risk: the tool must support 500
students and 100 projects within 60 seconds, and a full search pass may examine
approximately 125,000 student pairs. Repeatedly combining fractions with large
denominators using `BigInt` can be expensive. Runtime also depends on the
minimum group size and how many preferences students rank, so a benchmark
specified only by class size and project count cannot establish that the
performance requirement is achievable.

I recommended testing the exact-arithmetic approach with a 500-student,
100-project prototype and defining the group sizes and preference density used
in the benchmark. Using floating-point arithmetic alone would be faster in many
cases, but rounding errors could violate the strict improvement and repeatability
requirements. If exact arithmetic is too slow, the [existing architecture](https://github.com/bjones1/CodeChat_Editor/blob/7251c20909a42ec2741ea5469da5cb37d1040c40/group-creation-tool/architecture.md?plain=1#L375-L378)
proposes a hybrid alternative: compare approximate scores first and use exact
fractions whenever the comparison is uncertain. To preserve correctness, such a
filter would need a conservative error bound rather than an arbitrary tolerance.
Stopping when the time limit expires would likewise undermine repeatability.
This review therefore prioritizes correctness while making performance an
explicit, measurable design concern. The optimization remains an open
architectural decision, not a completed implementation, and should be selected
only after benchmarking.
