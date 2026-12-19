# Final project written defense

* Name: Aidana Koshkinbayeva
* GitHub userid: `aidanakoshkinbayeva`
* Project 1: Git Hints 2
* Project 2: CodeChat Editor – Collapsing Headings 2

## Design decision 1

* [Pull request](https://github.com/makuanyshbekov/literate-programming-fall-2024/pull/3)
* File: `spec.md`
* Line number(s) in the modified file: [267–302](https://github.com/makuanyshbekov/literate-programming-fall-2024/pull/3/files#diff-bc6661da34ecae62fbe724bb93fd69b91a7f81143f2683a81163231de7e3b545R267-R302)
* Table entry from the associated spec review round ([`submission.md`, line 289](https://github.com/makuanyshbekov/literate-programming-fall-2024/pull/3/files#diff-1535754a1086c28a443b1a1dc736ff3a3c0230f1182c7e9e7713fda188f445e3R289)):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 9 | Added explicit explain/plain output rules, centralized operation-state suppression, commit-identity diagnostics, target-resolution compatibility, fetch precedence, inspection-failure formatting, caution guidance for tracked ignored files, repeated-failure state migration, and test portability checks. |

Summary: Centralize the suppression of incompatible Git workflow hints when an operation is already in progress.

Analysis: A hint can be correct in isolation but inappropriate in the current repository state. For example, during an unresolved merge, the existence of staged changes does not mean a user should commit immediately. The specification therefore requires shared operation detection and an explicit suppression table for both proactive hints and reactive, state-dependent advice. The tool can guide users to resolve or finish the current operation instead of recommending an incompatible command.

An alternative was to let each hint independently check the repository state or simply assign operation-related hints a higher priority. Independent checks could become inconsistent, while priority alone would still allow inappropriate suggestions to appear, especially with `--all`. A shared rule makes the behavior consistent and easier to verify, while allowing compatible read-only guidance to remain visible.

## Design decision 2

* [Pull request](https://github.com/egazizuly/CodeChat_Editor/pull/2)
* File: `docs/design.md`
* Line number(s) in the modified file: [177–200](https://github.com/egazizuly/CodeChat_Editor/pull/2/files#diff-b0929dacd4f1fc192cd308c1a9db2e85154ea742ccec315518e659d7f6a3efc7R177-R200), [219–221](https://github.com/egazizuly/CodeChat_Editor/pull/2/files#diff-b0929dacd4f1fc192cd308c1a9db2e85154ea742ccec315518e659d7f6a3efc7R219-R221)
* Table entry from the associated spec review round ([`submission.md`, line 196](https://github.com/egazizuly/CodeChat_Editor/pull/2/files#diff-1535754a1086c28a443b1a1dc736ff3a3c0230f1182c7e9e7713fda188f445e3R196)):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 19 | Clarified both file modes, numeric section boundaries, mixed block boundaries, edit/navigation behavior, accessibility, and non-normative implementation notes. |

Summary: Define collapsible sections by Markdown heading hierarchy rather than by entire code or documentation blocks.

Analysis: The CodeChat Editor combines source code and Markdown documentation in one document. A section may therefore start in one documentation block, include code, and end inside another documentation block. The specification makes the next heading of the same or higher level the boundary, regardless of code indentation or block boundaries. For example, collapsing an H3 must hide the following explanation and code but leave the next H2 and its content visible. Folding changes visibility, not the underlying source.

An alternative was to hide whole code or documentation blocks, which would be simpler to implement but could hide unrelated content or leave part of the section visible. Using heading-defined ranges instead gives Markdown-only and mixed documents consistent semantics, even though it requires partial-block handling. This also addresses the [instructor's concern about partial documentation blocks](https://github.com/bjones1/CodeChat_Editor/pull/174#discussion_r4894536112) and provides a concrete behavior to verify.
