<h1 id="cc-Vs7dWq2kLm">Final project written defense: Viacheslav Sokolov</h1>

* Name: Viacheslav Sokolov
* GitHub userid: SokolovVD-IT
* Project 1: htmd subscript 2
* Project 2: Enhanced cross-references 2

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/168/files#diff-8cea0f2b3ee72181d024142d6ea9634faf71f220cc880869a371396d74cc0d7fR150-R162)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 150-162

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 10 (3 accepted, 4 deferred to later sections, 3 rejected) | Core approach: the `<xref>`'s `id` counts as a definition for `IdState`, a reference to it renders an error, the term "backlink text" is introduced with the constraint that it never includes the target's inner HTML (its full definition is left to the backlink markup section), and a `ref` change outdates both target files. |

Summary: A bidirectional cross-reference's `id` joins the project's single id
namespace, and nothing may refer to a bidirectional cross-reference.

Analysis: The first draft treated the new `id` only as the anchor a backlink
points to. The round 1 review asked what a duplicate of that id means and what
happens when another `<xref>` or a `data-gather` list names it. Counting the id
as a definition, exactly like a target's or fragment's, answers both with
machinery the cache already has: `IdEntry`, the `Missing`/`Multiple` states,
`dependents`, and the duplicate-id error. The alternative was a separate
namespace for cross-reference ids. That would need a second lookup table and
its own duplicate and missing-id rules, and it would still be wrong: the
backlink is an HTML anchor (`#id`), and a page has one id namespace, so two
elements could claim the same anchor.

The second half of the rule, forbidding references to a bidirectional
cross-reference, protects convergence. Its displayed content is itself the
output of cross-reference hydration (layer 2). If another `<xref>` could refer
to it, layer 2 would depend on layer 2: chains and cycles (`a` refers to `b`,
`b` refers to `a`) would need cycle detection and an evaluation order, and the
"each layer depends only on lower layers" argument in the Cache design section
would no longer hold. The cost of forbidding it is one error message; a writer
who wants to link to that spot can refer to the enclosing heading instead. I
realized that the hard part of the project is not the new attribute but keeping
the cache's dependency graph layered, and this rule is what keeps it so.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/18/files#diff-efb207082b51f5ff6cb36bb61154cf06537ff2d65041919753729d51736c1b23R782-R809)

* File: `translation_approach.md`

* Line number(s) in the modified file: 782-809

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3 | 7 (2 accepted, 5 rejected) | Defined the neighboring characters as those of the emitted Markdown and removed a repeated statement of the `_` rule. |

Summary: Faithful mode decides whether to write `~a~` only from the element's
content and its neighboring DOM nodes, and keeps the HTML whenever that is not
enough to be sure.

Analysis: After round 3 the spec judged the delimiters by the characters of the
emitted Markdown around the subscript. That matches the CommonMark flanking
rules exactly, but an htmd element handler sees only its own element; the text
emitted before and after it does not exist yet when the handler runs. Following
that rule would have required buffering whole lines or a second pass over the
output, a change to htmd's architecture rather than to one handler. Reviewing
the spec together with the implementation (the instructor's review and the LLM
review posted with it) made this clear, so in commit `a82bb7a` I replaced the
rule with conservative DOM tests (steps 1-5): a side passes only when the
neighbor is whitespace, punctuation other than `~`, or the start of a block; an
element neighbor fails because its output is unknown.

The alternatives were the exact emitted-Markdown check, which a handler cannot
perform; encoding edge characters as character references (accepted in round 2),
which needs the same emitted text and is now kept only as a "not implemented"
note, as the emphasis section does for its exact rule; and always writing
tildes, which is Pure mode and is lossy (`H<sub>2</sub>O` becomes literal
`H~2~O`). The conservative rule costs some subscripts that could have been
tildes, such as `H<sub>2</sub>O` and runs of adjacent subscripts, but the
fallback is still correct HTML, so Faithful mode is designed never to emit
Markdown that reads differently from the input. The review of the final commit
posted on the pull request confirmed this: Faithful mode held up on about 50
tricky inputs, each becoming a subscript that reads back correctly or staying
HTML, while both bugs it found were in Pure mode, which merges adjacent
subscripts and judged their adjacency from the DOM optimistically. The rule also
kept the change inside one handler (`src/element_handler/sub.rs`) and its tests,
and taught me to check a rule against what the code can actually observe, not
only against the specification of the format.
