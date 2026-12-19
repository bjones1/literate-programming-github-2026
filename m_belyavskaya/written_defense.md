# Final project written defense

* Name: Maria Belyavskaya
* GitHub userid: m4yb3konig
* Project 1: htmd — fuzzing specification (`htmd-fuzzer-3`)
* Project 2: CodeChat Editor — Filetocs (`<filetoc>` support)

Design decision 1
-----------------

* [Pull request](https://github.com/baisangur1/htmd/pull/1)

* File: `fuzzer/fuzzer-spec.md`

* Line number(s) in the modified file: 313-321

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2     | 0        | Clarified generator/seed behavior after spec refinement: HTML seeds are for `convert` and `round_trip` only, while `round_trip_structured` reads bytes as generator choices (not HTML seeds). |

Summary: Keep HTML corpus seeds separate from structured-generator input by
making `round_trip_structured` consume bytes as generator choices, not HTML
seeds.

Analysis: The fuzzing spec defines two ways to obtain HTML: raw/seed inputs for
`convert` and `round_trip`, and a structured generator for
`round_trip_structured`. During my spec refinement rounds (R1/R2 on
`fuzzer/fuzzer-spec.md`), this boundary had to be explicit. If the same corpus
bytes were interpreted as both literal HTML and generator choices, failures would
be hard to reproduce and coverage would be misleading. The spec now states that
every seed starts with the 13-byte option prefix, HTML seeds come from the
listed sources for `convert`/`round_trip`, and `round_trip_structured` gets none
of those HTML seeds because it interprets bytes as generator choices.

I chose to separate the input kinds by contract instead of using one universal
corpus format. A universal format would look simpler, but it would mix two
incompatible meanings of the same bytes and create false confidence in
structured-target coverage. The explicit separation keeps each target
deterministic and makes review/build results reproducible.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/177)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 300-318, 365-372

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3     | 12       | Separate `<filetoc>` dependents dropped in favor of the existing set, removing contradictions with the rest of `cache-spec.md`; unwrapped paragraphs become a marked `<div>` so dehydration restores them exactly; outline keeps ids as written and the reading of id states is stated honestly; walk order, per-position outlines, and a TinyMCE test added. |

Summary: Keep `<filetoc>` as an inline element (like `<xref>`) and place the
generated outline in a separate `cc-filetoc-items` `<div>` after the paragraph,
instead of making `<filetoc>` a block element.

Analysis: This decision relates to the Block placement subsection that I reviewed
for the Project 2 draft (3 LLM review rounds; my rounds produced no direct Block
placement edit because the findings were outside that subsection or required a
team decision). In instructor review on PR #177, Dr. Jones noted that making
`<filetoc>` a block element would simplify placement. The team still kept
`<filetoc>` inline because it is authored like `<xref>` and naturally appears in
a Markdown paragraph; the generated list is inserted as a separate
`<div class="cc-filetoc-items" contenteditable="false">` after the `<filetoc>`'s
paragraph, and that div is treated as generated.

I chose this approach over making `<filetoc>` a block element because the block
form would conflict with how Markdown/CommonMark authors write the tag in a
paragraph and would change the source shape. The tradeoff is extra placement
complexity, but it keeps the authored element simple (`<filetoc ref="id">`),
keeps rendering behavior close to `<xref>`, and makes cleanup explicit by
treating `cc-filetoc-items` as generated content.
