Final project written defense
=============================

* Name: Dias Lesbay
* GitHub userid: `diaslesbay2003kbtu`
* Project 1: dprint-plugin-markdown: subscript support
* Project 2: CodeChat Editor: Enhanced cross-references 1 (backlinks)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/3)

* File: [`src/parser/subscript-spec.md`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/subscript-spec/src/parser/subscript-spec.md)

* Line number(s) in the modified file: [3-22](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/subscript-spec/src/parser/subscript-spec.md?plain=1#L3-L22) (the same lines at the fixed commit [`51b9f32`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/src/parser/subscript-spec.md?plain=1#L3-L22))

* My part in the repository: [my section of `submission.md`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/subscript-spec/submission.md?plain=1#L604-L697) and my [commits](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/commits/subscript-spec/?author=diaslesbay2003kbtu), for example [`5300491`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/commit/5300491) (first draft of the spec), [`f996211`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/commit/f996211) (review round 10) and [`d5aa68e`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/commit/d5aa68e) (goal wording, new test file and my final section)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                  |
  | ----- | -------- | ------------------------------------------------------------------------------------------------------------------ |
  | 2     | 14       | Goal no longer promises every subscript pulldown-cmark reads, and points to the known difference; the rest was wording or tests already covered elsewhere |

Summary: The goal says the formatter keeps every subscript that its own parser
reads, not every subscript that pulldown-cmark reads, and the spec lists where
the two parsers are different.

Analysis: The goal is the most important sentence in the spec, because every
rule and every test case is checked against it. My first goal said that every
subscript stays a subscript. The LLM review found that this was not true. In
lines 18-20 of the spec, `~a ~~b~` is a subscript in pulldown-cmark but plain text in dprint,
and the other cases go the other way (`~a~~ b~`, `~~a~b~~`, `~.~a~a`). A reader
who trusts the goal would write tests that fail, or would change the parser to
copy pulldown-cmark. The new goal is smaller but true: a subscript is a pair of
single tildes, read with this parser's own rules, and the output has the same
decorations as the input. The two parsers agree on the normal cases, such as
`H~2~O`, and the spec names the cases where they do not.

I did not choose the other way: making the dprint parser read exactly like
pulldown-cmark. That would change how `~~` strikethrough is read, and the spec
promises that with `subscript` off the output does not change at all. A dprint
formatter does not show HTML, it only writes Markdown again. In the cases where
the parsers are different, the formatter writes the text back unchanged, so the
user loses nothing. A small and honest goal also lets the team test the
promise directly: the formatter must not move, add, or lose a decoration.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/175)

* File: [`server/src/processing/cache-spec.md`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/enhanced-cross-references-1/server/src/processing/cache-spec.md)

* Line number(s) in the modified file: [208-223](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/enhanced-cross-references-1/server/src/processing/cache-spec.md?plain=1#L208-L223) (the same lines at the fixed commit [`6e00192`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/6e00192ca70b0a31b348bef063ed1f6c5d047c7e/server/src/processing/cache-spec.md?plain=1#L208-L223))

* My part in the repository: [my section of `submission.md`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/enhanced-cross-references-1/submission.md?plain=1#L501-L583) and my [commits](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/commits/enhanced-cross-references-1/?author=diaslesbay2003kbtu), for example [`18880d3`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/commit/18880d3) (backlink occurrences, outdating and anchors) and [`ab0206a`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/commit/ab0206a)

* Table entry from the associated spec review round:

  | Round | Findings                           | Main changes made                                                                                                                                      |
  | ----- | ---------------------------------- | ------------------------------------------------------------------------------------------------------------------------------------------------------ |
  | 2     | 2 (0 critical, 1 major, 1 minor)   | The id-set diff missed adding or removing a second reference to the same id, so the cache now records and diffs each file's occurrences (id and anchor); the anchor is derived from the source. |

Summary: The cache keeps a record of every cross-reference in each file, and
`commit_file` compares the old record with the new one to decide which files
need an update.

Analysis: Each target must show one backlink for each `<xref>` that points to
it. When a file changes, the cache must find every target file whose backlinks
are now wrong, and update only those. The cache already had `IdEntry::dependents`,
but it only says which files refer to an id. It cannot say what a file referred
to before the change. My round 1 fix made `commit_file` compare the old and new
references. Round 2 found that comparing only the set of ids was still wrong:
if a file adds or removes a second reference to the same id, the set does not
change, but the target needs a new backlink. So the record keeps every
occurrence, in source order, with its anchor and whether it resolved (lines
208-223). Because both the old and the new record are known, a moved file, a
deleted file (the new record is empty), and a file that refers to the same id
twice all use the same rule.

I looked at two other ways. The first was to re-read every referring file each
time a target is shown. That is simple, but it is slow, and it breaks the idea of
the cache. The second was to outdate every target a file refers to after any
change. That is also simple, but it makes many extra updates. The record costs a
little more memory, but it gives the exact set of files to update, and it
terminates: backlinks are not part of `Target::inner_html` or `Fragment::content`,
so a backlink never causes a new update. The backlink always uses the anchor
from the record, so the link at the target and the anchor at the `<xref>` are the
same by design.