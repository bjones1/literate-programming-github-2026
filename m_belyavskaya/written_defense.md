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

* Line number(s) in the modified file: 326-370

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3     | 12       | Separate `<filetoc>` dependents dropped in favor of the existing set, removing contradictions with the rest of `cache-spec.md`; unwrapped paragraphs become a marked `<div>` so dehydration restores them exactly; outline keeps ids as written and the reading of id states is stated honestly; walk order, per-position outlines, and a TinyMCE test added. |

Summary: Keep `<filetoc>` inline in Markdown-authored paragraphs, but hydrate
that special-case paragraph into a marked `cc-filetoc-paragraph` `<div>` so the
generated `<ul>` is valid and dehydration can restore the original `<p>`.

Analysis: This decision is in the Block placement subsection, which I reviewed
for the Project 2 draft (3 LLM review rounds; my rounds produced no direct Block
placement edit because the findings were outside that subsection or required a
team decision). The consequential team decision was to make the paragraph round
trip explicit. In instructor review on PR #177, Dr. Jones also noted that making
`<filetoc>` a block element would simplify placement, which confirmed the
tradeoff.

We kept the inline/paragraph-origin model because CommonMark treats a line
containing only `<filetoc ref="id"></filetoc>` as inline HTML (type 7 does not
apply), so Markdown authors naturally get a `<filetoc>` inside a `<p>`. The
problem is that a `<ul>` cannot live inside a `<p>`: the Client/browser parser
closes the paragraph and moves the list out, corrupting the next save.
Converting only that special-case `<p>` into a marked
`<div class="cc-filetoc-paragraph" contenteditable="false">` (and back on
dehydration) preserves the source round trip, limits the transform to a
detectable case, and avoids fighting the CommonMark input shape.
