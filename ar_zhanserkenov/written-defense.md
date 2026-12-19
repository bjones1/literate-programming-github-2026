# Arsen Zhanserkenov — Written Defense

This defense discusses two decisions from the `htmd` Subscript project. I made
both decisions while responding to review of the Subscript specification. The
oral defense uses the same two decisions.

## Decision 1 — Keep raw HTML when Faithful mode cannot prove `~content~` safe

| Required evidence | Source |
| --- | --- |
| Project pull request | [#18, “htmd subscript 2: Subscript section draft”](https://github.com/bjones1/htmd/pull/18) |
| File and lines | [`translation_approach.md`, lines 782–810](https://github.com/pashegay/htmdfork/blob/subscript-spec/translation_approach.md#L782-L810) |
| Review-table entry | [`submission.md`, Arsen Zhanserkenov, Final submission → Specification review rounds](https://github.com/pashegay/htmdfork/blob/subscript-spec/submission.md) — rounds 3 and 4. |

### Summary

In `TranslationMode::Faithful`, `htmd` emits the compact Markdown encoding
`~content~` only when it can establish that each tilde will act as a subscript
delimiter. If an attribute, comment child, nested `<sub>`, punctuation edge,
unsafe neighbouring node, or unavailable neighbouring output makes the result
uncertain, `htmd` keeps the original `<sub>` element as raw HTML.

### Analysis

This choice protects the defining requirement of Faithful mode: the converted
Markdown must preserve the meaning and structure of the input HTML. A tilde is
not always a subscript delimiter. For example, `H<sub>2</sub>O` cannot safely
become `H~2~O`, because pulldown-cmark reads that as literal text: a single
tilde cannot delimit text inside a word. Nested subscripts have a different
failure mode: `~~a~~` is a strikethrough delimiter pair, not two levels of
subscript.

The review clarified that a handler cannot inspect the final Markdown emitted
by surrounding handlers. It can inspect its own content and neighbouring DOM
nodes, but an element neighbour may produce text, Markdown delimiters, or raw
HTML. I therefore made the fallback conservative rather than guessing. This
keeps the encoding compact for proven-safe cases such as `a <sub>b</sub> c`,
while retaining HTML for ambiguous cases.

I considered always emitting `~content~`. That would give more Markdown-only
output, but it breaks round trips in intraword and adjacent-delimiter cases.
I also considered escaping surrounding characters as numeric character
references, for example `&#72;~2~&#79;`. The specification records that as a
possible future improvement, but it requires knowledge of the already-emitted
neighbouring Markdown, which the current handler architecture does not expose.
The raw-HTML fallback is therefore the correct implementation-level tradeoff:
it is correct now, local to the handler, and leaves a clear path to a future
less-conservative encoder.

## Decision 2 — In Pure mode, drop an empty subscript after preserving edge whitespace

| Required evidence | Source |
| --- | --- |
| Project pull request | [#18, “htmd subscript 2: Subscript section draft”](https://github.com/bjones1/htmd/pull/18) |
| File and lines | [`translation_approach.md`, lines 821–830](https://github.com/pashegay/htmdfork/blob/subscript-spec/translation_approach.md#L821-L830) |
| Review-table entry | [`submission.md`, Arsen Zhanserkenov, Final submission → Specification review rounds](https://github.com/pashegay/htmdfork/blob/subscript-spec/submission.md) — round 3: “Pure drops an empty subscript after moving its edge whitespace, avoiding the non-subscript `~~` form.” |

### Summary

Pure mode first moves leading and trailing Unicode whitespace outside a
subscript. If this leaves no content, it discards the `<sub>` element instead
of emitting `~~`; it retains the whitespace. Thus a whitespace-only subscript
does not accidentally turn into strikethrough syntax or literal tildes.

### Analysis

The decision separates two independent concerns: preserving the readable text
that Pure mode can represent, and refusing to claim that empty content has a
valid subscript encoding. The input `<sub> </sub>` has meaningful whitespace
but no remaining subscript payload after the edge-whitespace rule. Writing
`~~` would be wrong: with strikethrough enabled it denotes strikethrough, and
without it it denotes literal tildes. Neither result represents an empty
subscript.

This rule also keeps the algorithm coherent. Pure mode intentionally removes
features that Markdown cannot express faithfully, including attributes,
comments, and nested structure. It should not introduce a new visible Markdown
construct merely because it cannot represent an empty element. Keeping the
whitespace preserves the text-flow effect while dropping only the
unrepresentable empty wrapper.

I considered serializing `<sub>` as raw HTML, as Faithful mode does. That would
preserve the element, but it contradicts Pure mode’s purpose of producing
Markdown without raw HTML. I also considered writing `~~` or a single pair of
spaced tildes. Both alternatives either change the semantics or add visible
characters that were not in the source. Dropping the empty wrapper is the
smallest explicit loss, and the review confirmed that it avoids the
non-subscript `~~` form.

## Oral-defense preparation

The two slides should cover the two decisions above in no more than two
minutes. Be ready to explain the Cache design as well: fragment content omits
gather output and backlinks so dependency propagation terminates rather than
forming a circular invalidation loop.

