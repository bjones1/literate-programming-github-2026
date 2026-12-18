# Final project written defense

* Name: Kamila Bagdat
* GitHub userid: `bagdatkamilla`
* Project 1: htmd — Standardize htmd testing
* Project 2: CodeChat Editor — Team Evaluation 2

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/13)
* File: `spec.md`
* Line number(s) in the modified file: [166–170](https://github.com/bjones1/htmd/pull/13/commits/c2bc31ff574fd8c9b8c2a97911c7b5b0cd170acd#diff-bc6661da34ecae62fbe724bb93fd69b91a7f81143f2683a81163231de7e3b545R166-R170)
* Table entry from the [associated spec review round](https://github.com/bjones1/htmd/pull/13/commits/c2bc31ff574fd8c9b8c2a97911c7b5b0cd170acd#diff-a6aa16540b33ff8006fc171a047a87c12dcc8eb9e0d21a11ae3ebdc76cdad1e6R23):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4 | 0 | Applied concise revisions to Sections 3–4: explicit stable/unstable expectations; independent Markdown assertions; per-stage options; expectation-specific failure reports; final document-level consistency review found no additional relevant issues in the supplied specification. |

Summary: The specification defines a generalized round-trip test runner that retains the intermediate Markdown, applies conversion options separately to each stage, and checks Markdown output, HTML correctness, and stability independently, rather than relying solely on the existing `round_trip` helper.

Analysis: The LLM review identified that the existing `round_trip` helper returned only the final HTML. It did not expose the intermediate Markdown and did not support case-specific options. This matters because checking only the final HTML cannot catch an incorrect Markdown translation. For example, `*a*` and `_a_` both render as `<em>a</em>`, so a test would pass even if htmd produced a form the specification does not expect. Conversely, a stable round trip does not guarantee that the original HTML is preserved. Information, such as an HTML attribute with no Markdown equivalent, can be lost in the first conversion, and every later pass then faithfully reproduces the same lossy Markdown. Markdown correctness, HTML preservation, and stability are therefore three independent properties, and each needs its own assertion.

The specification therefore defines a generalized runner that keeps the intermediate Markdown and checks each expectation separately. Both HTML-to-Markdown conversions use the same htmd options because the stability check compares the Markdown from the first and second passes. With different options, a mismatch could reflect a configuration difference rather than real instability. pulldown-cmark flags apply only to the Markdown-to-HTML step, since that is the only stage pulldown-cmark performs. The runner also supports Markdown-only cases, where only the expected Markdown is specified and no HTML-preservation assertion applies. It also separates approved instability (known, documented lossy conversions) from unexpected instability, which must fail the test.

One alternative was to keep the existing helper and add the extra conversion steps inside individual tests. I rejected it because every test would duplicate the same logic, assertions and failure messages would drift between tests, and a step missed in one test would silently weaken it. The generalized runner adds complexity to one shared component. In exchange, every test states its expectations explicitly, a failure reports which expectation was violated, and the conversion logic exists in only one place.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/173)
* File: `team_evaluation_2/spec.md`
* Line number(s) in the modified file: [249–257](https://github.com/bjones1/CodeChat_Editor/pull/173/commits/5bf3db02744a4baa17ab254795669eb829b1f527#diff-31e5252c1df014cdba87046ec01458eba31dd2b307bf465fd23b0c70b698273fR249-R257)
* Table entry from the [associated spec review round](https://github.com/bjones1/CodeChat_Editor/pull/173/commits/5bf3db02744a4baa17ab254795669eb829b1f527#diff-87f74ecc7d1ea2852415311c585586fe9dc25e94f20358c38ffe65980603f7d3R189):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 10 groups | Clarified evaluation title validation, duplication, modification timestamps, justification requirements, question type changes, Markdown safety, run snapshots, automatic closing, concurrent roster replacement, and run deletion. |

Summary: Requirement `RUN-6` now specifies atomic roster replacement, including a server-side check that no student responses exist. An unsuccessful replacement leaves the original roster unchanged.

Analysis: The original specification allowed roster replacement only before the first student response. However, the LLM review identified that it did not say how this restriction is enforced when a student submits a response at the same time. If the server first checks that no responses exist and then replaces the roster in a separate operation, a student can submit between those two steps. The replacement would then succeed even though a response already exists, and that response would refer to a team membership that no longer exists. For example, a student could end up evaluating teammates who are no longer on their team.

I considered two alternatives. The first was to forbid roster replacement as soon as a run is created. This removes the race entirely, but it also prevents organizers from fixing roster mistakes, such as a misspelled name or a student on the wrong team, during the window before anyone responds, which is exactly when such corrections are safe. The second was to always allow replacement and bind each response to a snapshot of the roster at submission time. This preserves flexibility, but a run could then contain responses based on different rosters, making it ambiguous which team structure the results should be evaluated against.

I chose to require that the response check and the roster replacement be performed atomically, so that the first submission and a replacement are serialized. If a response is committed first, the replacement fails and the original roster remains unchanged. If the replacement is committed first, the incoming response is validated against the new roster. This keeps the organizer's ability to correct mistakes while guaranteeing that every response in a run refers to a single, consistent roster. The requirement states the guarantee rather than a mechanism, so an implementation may use a database transaction, a row lock, or another technique without the specification depending on a particular database. The cost is additional implementation and testing effort for concurrent operations. I judged this acceptable because the alternative failure, silently inconsistent evaluation data, would be hard to detect and repair after the fact.
