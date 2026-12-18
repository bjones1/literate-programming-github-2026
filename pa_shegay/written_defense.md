* Name: Pavel Shegay
* GitHub userid: pashegay
* Project 1: htmd subscript 2
* Project 2: Enhanced cross-references 2

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/18)

* File: `translation_approach.md`

* Line number(s) in the modified file: 738-778

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2 | 2 | Explained single-tilde delimiter constraints and clarified that the examples are proposed behavior, not current htmd output. |

Summary: The Subscript introduction should distinguish proposed encoding,
reader options, and existing htmd behavior instead of presenting tilde syntax
as universally understood Markdown.

Analysis: The first drafts did not clearly separate CommonMark from
pulldown-cmark's optional subscript extension or distinguish
`ENABLE_SUBSCRIPT` from `ENABLE_STRIKETHROUGH`. That ambiguity could make
readers believe that `~a~` is standard Markdown, has one universal rendering,
or describes output htmd already produces. The reviews prompted revisions that
state the proposed reader assumption and pulldown-cmark behavior, the
single-tilde flanking constraint, and that readers with strikethrough but not
subscript can render `~a~` differently. In the described pulldown-cmark
behavior, a single `~` opens only under the opening-side flanking conditions
and closes only under the closing-side conditions; these checks cannot delimit
text within a word, so `H~2~O` is literal text.

I chose explicit qualifications and proposed-behavior wording rather than
suppressing the reader-dependent cases or claiming a CommonMark feature.
Suppressing them would hide a significant implementation constraint; describing
the syntax as unconditional Markdown would be incorrect. The alternative of
documenting only one reader was more concrete but less complete, so the
introduction names the relevant pulldown-cmark options and keeps literal-tildes
escaping separate. The Subscript section describes proposed behavior for a
reader that enables the subscript option; it should not be read as a claim that
every Markdown reader has the same result.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/168)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 277-309

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 7 | 2 (2 accepted) | Replaced tag-specific placement paragraphs with one HTML-content-model rule that prioritizes locations outside `<a>` and does not depend on finding a final table cell. |

Summary: Backlink markup should be placed using permitted HTML locations and
the enclosing HTML content model, rather than a collection of tag-specific
exceptions.

Analysis: Round 7 identified invalid nesting for a target inside a table that
was itself inside an `<a>`, and invalid placement assumptions for an empty final
table row. Backlink markup cannot validly sit inside an `<a>`, while targets
vary by where the HTML content model permits a span or div group. Fixed
tag-specific rules were likely to leave another structurally constrained
element uncovered.

I chose a general rule with ordered locations: immediately after the target,
as its last child, or immediately after the nearest ancestor for which HTML
permits the chosen span/div group at that location, with an enclosing-anchor
exception. This reuses HTML content-model constraints and avoids nested links
and table-cell assumptions. A simpler fixed `<div>` or
`<span>` placement might cover ordinary cases, but it can produce invalid
markup for phrasing-only or table structures; exhaustive tag-specific cases
would be more complex and brittle. Round 8 found no issues in the rewritten
rule.
