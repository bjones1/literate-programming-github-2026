Final project written defense
=============================

* Name: Anuar Kurmanov
* GitHub userid: `FIFSAK`
* Project 1: dprint-plugin-markdown: subscript support
* Project 2: CodeChat Editor: Enhanced cross-references 1 (backlinks)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/3)

* File: [`src/parser/subscript-spec.md`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/src/parser/subscript-spec.md)

* Line number(s) in the modified file:
  [38-47](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/src/parser/subscript-spec.md?plain=1#L38-L47)
  (at commit `51b9f32`)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1     | 8        | Goal reworded to "writes nothing that parses differently"; configuration files named; schema warns that `10~20 and 30~40` becomes subscript; reference-link text writes `~`; unequal-run and link rows added |

Summary: Subscript is an opt-in `subscript` option, off by default and separate
from superscript, so that with it off the formatter's output stays exactly what
it is today.

Analysis: A pair of single tildes already means something in this formatter:
the parser reads `~x~` as strikethrough, as GitHub-flavored Markdown does, and
writes it back as `~~x~~`. Reading it as subscript instead changes the meaning
of documents people have already written, and the round 1 review showed the
change reaches further than `~x~`: once a single `~` may sit within a word,
plain prose such as `10~20 and 30~40` becomes a subscript spanning `20 and 30`.
So the option is off by default, the schema description warns about both
readings, and every parser change is gated on it, which lets the existing specs,
all run with the default, prove that the output is unchanged byte for byte. This
shaped the whole implementation: `parse` and `parse_inline_content` take the
flag, the formatter's own re-parse uses the same setting, the rule-of-three
exception for `~` applies only with the option on, and the tests split into
`_Subscript_On` files and the default ones.

The alternatives were to turn subscript on for everyone, which would silently
rewrite strikethrough for every user of GitHub-style `~x~`, or to share one flag
with the superscript team. I chose a separate key because pulldown-cmark itself
has separate `ENABLE_SUBSCRIPT` and `ENABLE_SUPERSCRIPT` flags, and because the
two carry different risks: superscript `^x^` collides with nothing that is read
today, while subscript changes how existing text is read. With one shared key, a
user who wants only the harmless superscript would have to accept the risky
change to `~`, and splitting the key later would break existing configurations.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/175)

* File: [`server/src/processing/cache-spec.md`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/6e00192ca70b0a31b348bef063ed1f6c5d047c7e/server/src/processing/cache-spec.md)

* Line number(s) in the modified file:
  [391-400](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/6e00192ca70b0a31b348bef063ed1f6c5d047c7e/server/src/processing/cache-spec.md?plain=1#L391-L400)
  (at commit `6e00192`)

* Table entry from the associated spec review round:

  | Round | Findings                         | Main changes made |
  | ----- | -------------------------------- | ----------------- |
  | 1     | 2 (0 critical, 0 major, 2 minor) | Backlinks render in a non-editable, marked container which dehydration removes; the cache-design convergence argument now covers the occurrence-record edge, which ends after one step. |

Summary: Backlinks are a layer above layer 1 that is cached nowhere, so the new
edge from a file's record of `<xref>` occurrences to each target's file ends
after one step and cache propagation still terminates.

Analysis: The cache spec guarantees that reprocessing stops: only layers 1 and
3 are cached, and layer 3 depends on layer 1 only through layer 2, so a change
travels at most two steps (C → B → A). Backlinks add a new dependency edge that
this argument didn't cover: when a file adds or removes an `<xref>`, its record
of resolved occurrences changes, and the cache must outdate the file that
defines each affected id so its backlinks are rebuilt. My round 1 review found
that the spec still claimed "at most two steps" without accounting for this
edge, so nothing showed that it couldn't loop. Two files that refer to each
other (`a` ↔ `b`) are the risk: if rebuilding `b` changed something `a` depends
on, `a` would be outdated again, and so on. The fix states why that can't
happen: a record change alters nothing the reprocessed file's own cached state
is built from (its source, the targets and fragments it reads, and its own
occurrence record), so neither layer 1 or 3 nor the record changes, and the edge
ends after one step.

That guarantee depends on the design choice behind it: backlinks appear only in
the hydrated HTML, in a `<div class="cc-backlinks" contenteditable="false">`
container that dehydration removes, and they are excluded from cached target
content, `Fragment::content` and saved source (lines 140-147). The alternative, storing backlinks as part of a target's cached
content, would make a target's content depend on the files that refer to it,
while those files' `<xref>` text already depends on the target's content. That
cycle could keep outdating both files, and saved source would change every time
someone added a reference elsewhere. Bounding the loop with an iteration limit
was another option, but it would hide the cycle instead of removing it and make
the cost of a save unpredictable. Keeping backlinks out of everything that is
cached removes the cycle by construction.
