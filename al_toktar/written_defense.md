Final project written defense
=============================

* Name: Toktar Aldiyar
* GitHub userid: `AldiyarTkbtu`
* Project 1: dprint-plugin-markdown: heading attributes
* Project 2: <fragment> for Markdown 1

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/4/changes/b6981d36d13a3f9213c78cad6fdd0bcf36e60f39#diff-87acec5104e8ffcd1bc8e8163bffa9edf039001264492042dd51da0cf8fc76e6 ; https://github.com/bjones1/dprint-plugin-markdown/pull/4/changes/eb90d953c36509fa907bb062df726ba3f79777a3)

* File: `heading-attributes-2-specification.md`

* Line number(s) in the modified file: 20-21, 74-76, 110

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                  |
  | ----- | -------- | ---------------------------------------------------------------------------------------------------------------------------------- |
  | 3     | 1        | Added row 7 to the verified-behavior table after confirming that dropping closing hashes turns the brace text `{#id}` into a heading ID. |

Summary: The formatter must never let ordinary brace text become a heading
attribute block: closing hashes after brace text are preserved, and ATX output
which joins multi-line brace text ends with a closing `#`.

Analysis: The team's goal was that formatting preserves the meaning of a
document, and the review rounds showed this can fail in the opposite direction
from the obvious one: instead of splitting a real attribute block, the formatter
can create one. In `#### Heading {#id} ####` the block precedes the closing
hashes, so `pulldown-cmark` 0.13.4 treats `{#id}` as ordinary text. The existing
formatter dropped the closing hashes, producing `#### Heading {#id}`, which the
parser reads as a heading with ID `id`. The same happens when multi-line Setext
text such as `Heading {.foo` / `.bar}` is converted to ATX, where it is joined
into `# Heading {.foo .bar}` and gains the classes `foo` and `bar`. Verifying
this by running the parser turned the recognition rules into requirements:
a block before closing hashes is not a suffix (rule 6), and anything which is
not provably a complete trailing block must be kept as ordinary text (rule 7).
The fixtures expect `#### Heading {#id} ####` to stay unchanged and the joined
text to be emitted as `# Heading {.foo .bar} #`.

I chose a closing hash over the alternatives. An ATX heading is one physical
line, so keeping the original line break is impossible. Backslash-escaping the
brace does not work, because the parser extracts attribute blocks before
processing backslashes, so `\{.foo}` still produces the class `foo`, and it
would also change the heading text. A closing `#` leaves the heading text
unchanged and makes the block non-trailing, so it cannot be recognized. A review
of the implementation flagged this added `#` as a bug; running `pulldown-cmark`
showed that the text stays `Heading {.foo .bar}` with no classes, so the finding
was rejected and the guard kept.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/169/changes/f14d2159ef78dec4bbbc7fce6092f98ac51387ce)

* File: `server/src/processing/markdown-fragments-spec.md`

* Line number(s) in the modified file: 21-26, 29-34, 516-523

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                |
  | ----- | -------- | -------------------------------------------------------------------------------------------------------------------------------- |
  | Final | 27       | None; I judged that the specification meets the project's requirements, so the findings were left unaddressed (see `review.md`) |

Summary: A Markdown fragment's default extent ends at the next heading whose
level is the same as or higher than the closest heading before the tag, rather
than counting blocks or using an explicit end tag.

Analysis: A Markdown document has no code/doc blocks, so the source-file rule
(the current doc block plus the next block) cannot apply, and the extent decides
exactly what a gather element displays. I chose a section-based default: the
fragment starts at the block holding the tag and runs to the next heading of the
same or a higher level, comparing only the numeric levels. The two main
alternatives both fail in practice. Counting blocks only, as source files do,
breaks as soon as a block is added or removed, so the author must keep a number
up to date. An explicit end tag is flexible but easy to forget, and an unclosed
tag silently swallows the rest of the document. A default which follows the
document's own structure adapts automatically: the cache re-derives the extent
each time the file is processed, and a changed section outdates the gather
elements which list the fragment. I kept the existing `following` attribute as
an override, so source files and Markdown behave alike.

The final review challenged one consequence of this rule (finding 7): a tag
placed before any heading encloses the whole rest of the document, and the
reviewer suggested either a level-0 "preamble" section or a justification. I
decided to keep the rule. With no heading there is no section to end, so
running to the end of the document is the consistent result; an author who wants
less can place the tag after a heading or bound it with `following`; and a
level-0 section would add a special case to an otherwise uniform rule. The
reviewer also found the design coherent, so I made no change in that round.
