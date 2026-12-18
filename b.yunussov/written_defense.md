Final project written defense
=============================

* Name: Baisangur Yunussov
* GitHub userid: `baisangur1`
* Project 1: htmd fuzzer
* Project 2: CodeChat Editor `<filetoc>` support

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/16)

* File: `fuzzer/fuzzer-spec.md`

* Line number(s) in the modified file: 227-235

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 18 | Seeds-friendly option prefix; lists out of the generator; emphasis whitespace, code-block LF and table header normalized; one-sided matches for implied `<p>` and URLs; scope narrowed for iframe/noscript/textarea/script, nested blocks, template and CR added; pinned deps |

* Instructor review which reversed part of that round:
  [emphasis names](https://github.com/bjones1/htmd/pull/16#discussion_r4541945626),
  [emphasis whitespace](https://github.com/bjones1/htmd/pull/16#discussion_r4541953969)

Summary: The normalizer erases only what `translation_approach.md` accepts.

Analysis: The fuzzer reports a Faithful translation which, read back by
pulldown-cmark, isn't the HTML it started as. The normalizer `N` defines what
counts as the same HTML, so a difference which `N` erases is one the fuzzer
never reports. Round 1 of my LLM review (the row above) added two rules to `N`:
`<i>` equals `<em>` and `<b>` equals `<strong>`, and whitespace at the start or
end of an emphasis may move out of it. The instructor's review pointed out that
both happen in Pure mode only, so the rules would have hidden any Faithful
translation which loses an `<i>` or moves that whitespace. I removed them and
added a rule to the spec: a difference with no citation is reported, and it is
never fixed by adding a rule to `N` alone. Each rule of `N` and each row of the
scope table now states what accepts the difference.

The LLM's approach was to normalize what htmd produced at the time (a test
expected `<i>a</i>` as `*a*`) and then add a matching row to the translation
spec. That checks htmd against its own output, so it can't find an error which
is already in htmd. The citation rule also settled the question when it came up
again: in the final submission a later LLM round added the emphasis whitespace
rule a second time, and we reverted it on the same grounds (commit `8d40bf2`).
The cost is more reports to triage. We accepted that, since a false report takes
one triage step to dismiss, while a difference which `N` hides is never looked
at.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/177)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 252-259, 266-268, 282-286

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3     | 12       | The separate dependents set of round 2 is dropped again, since it contradicted the rest of `cache-spec.md`; a paragraph of `<filetoc>`s becomes a marked `<div>` so that it round-trips exactly. |

* Review which reversed part of that round:
  [CodeRabbit](https://github.com/bjones1/CodeChat_Editor/pull/177#discussion_r4816601795)

Summary: The `<filetoc>` list is a generated sibling `<div>`, deleted on save.

Analysis: Every save dehydrates the Client's HTML back to the source, so an
error in that round trip changes the author's file. The list can't go beside its
link: HTML allows no list inside a `<p>`, and a `<filetoc>` alone on a Markdown
line arrives inside one, since it isn't a CommonMark HTML block. Round 3 of my
LLM review (the row above) kept the list inside the `<filetoc>`, so hydration
turned that paragraph into a marked `<div>` and dehydration turned it back into
a `<p>`. CodeRabbit's review showed that dehydration can't tell a `<div>` it
made from one the author wrote, so an authored `<div>` of that class also became
a `<p>`. We stopped transforming authored elements: the paragraph stays as
written, the list goes into a sibling `<div>`, and dehydration deletes every
`<div>` of that class. `cache-spec.md` already treats a gather list this way, at
the same cost: a hand-written `<div>` of that class is deleted on save.

CodeRabbit suggested tracking which `<div>`s hydration made. That record would
have to live in the HTML the Client sends back, where an author can write it
too. The
[instructor's review](https://github.com/bjones1/CodeChat_Editor/pull/177#discussion_r4848387675)
suggests making `<filetoc>` a block element, so that hydration needn't find the
enclosing paragraph or order several lists after it. The round 3 design was such
a block, and it is the one which had to rewrite the `<p>`, because Markdown
delivers the one-line form inside a `<p>`. A block design which leaves the `<p>`
alone must require the opening and closing tags on separate lines. We kept the
one-line form, which is also written and hydrated as an `<xref>` is. It costs a
search for the nearest `<p>` ancestor, and a list sits below the whole paragraph
when several `<filetoc>`s share it.
