Final project written defense
=============================

* Name: Amir Adilov
* GitHub userid: `amir-kbtu-pge`
* Project 1: dprint-plugin-markdown: subscript support
* Project 2: CodeChat Editor: Enhanced cross-references 1 (backlinks)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/3)

* File:
  [`src/parser/subscript-spec.md`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/src/parser/subscript-spec.md)

* Line number(s) in the modified file:
  [103-130](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/src/parser/subscript-spec.md?plain=1#L103-L130)
  (formatter rules 2 and 3, at commit `51b9f32`); the implementation is
  [`generate.rs` lines 166-175](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/src/generation/generate.rs?plain=1#L166-L175)

* My part in the repository:
  [my section of `submission.md`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/submission.md?plain=1#L448-L602)
  and my
  [commits](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/commits/subscript-spec/?author=amir-kbtu-pge):
  [`27efdfe`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/commit/27efdfe)
  (open question 2 settled by building pulldown-cmark at the pinned commit) and
  [`51b9f32`](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/commit/51b9f32)
  (the three fixes, their tests and the specification corrections)

* Table entry from the associated spec review round — this decision was made in
  my implementation review, round 2:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2     | 5        | the relocation case the first fix missed, and the position-aware comparison for it; the fuzz test shown to catch only one of the three bugs; the same bug class noted as live with the option off; a parameter of mine shown inert |

  The specification side of the same decision is round 5 of my specification
  review table: "the fuzz oracle described as kind+content after it became
  position-aware".

Summary: With `subscript` on, the formatter checks what it wrote by comparing
the whole block with every decoration marked where it sits, instead of
comparing each decoration's kind and content — and only with the option on.

Analysis: The formatter's safety net is a re-parse: it prints a block, parses
what it printed with the same options, and compares the decorations; when they
disagree it rewrites the block with the decorations and hard breaks the file
had, and failing that writes the file's own text unchanged. That comparison
used to be a list of each decoration's kind and content with whitespace and
backslashes stripped, which is enough while `~~` is the only tilde delimiter.
Once a lone `~` can pair, the formatter can hand a decoration content that
reads the same while sitting somewhere else: in `~`␣␣⏎`a~a~` the two-space hard
break is written as `\`, which pairs the leading `~` with the first `a`, so the
subscript moves from the second `a` to the first while its content is `a`
either way. The old check passed and the formatter silently changed what the
document means. Comparing the whole block with each decoration marked in place
turns that into a difference the check can see. Together with rule 3 — counting
a run of `~` as a run that can pair when the formatter decides whether to read
back at all — it fixed three bugs I found and reproduced before and after the
fix: formatting *created* a subscript out of plain text, *moved* a subscript
onto other content, and lost the strikethrough in `~~a~b~~`. Reverting each fix
in a scratch worktree showed that the strengthened fuzz test caught only one of
the three, which is why the other two are pinned by deterministic specification
rows instead.

Comparing the parse trees would be stronger still, and I rejected it: it also
rejects the output rule 3 deliberately keeps, where a dropped line break is
written as a space, so it would throw away good output to catch nothing extra.
Escaping every `~` the formatter writes would prevent pairing, but it changes
output everywhere and makes ordinary prose unreadable, and refusing to pair
after a hard break in the parser catches the created subscript but not the
moved one. The decision that mattered most was to gate the stricter check on
the option. The same class of bug exists with the option off, using doubled
tildes, so it predates subscript — but switching the whole project to a
position-aware check changes the output of documents that contain no tilde at
all, and the specification promises that with `subscript` off nothing changes.
The instructor's review of this pull request set that scope: "dprint is a
formatter; it does not translate between Markdown and HTML. Your only goal is
to ensure that subscript is formatted correctly."
([review](https://github.com/bjones1/dprint-plugin-markdown/pull/3#pullrequestreview-5903957999),
[inline comment](https://github.com/bjones1/dprint-plugin-markdown/pull/3#discussion_r4573218881))
So every fix is gated on `configuration.subscript`; the same bug reachable
with `~~` and the option off is written down in the Configuration section
([lines 46-60](https://github.com/diaslesbay2003kbtu/dprint-plugin-markdown/blob/51b9f328bc367f0dffd64aa283ca9e96dfce82b1/src/parser/subscript-spec.md?plain=1#L46-L60))
rather than fixed; and the last implementation review confirmed the gate by
formatting 160 configurations × 10,198 inputs = 1,631,680 texts with the option
off and comparing the dumps byte for byte.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/175)

* File:
  [`server/src/processing/cache-spec.md`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/6e00192ca70b0a31b348bef063ed1f6c5d047c7e/server/src/processing/cache-spec.md)

* Line number(s) in the modified file:
  [179-207](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/6e00192ca70b0a31b348bef063ed1f6c5d047c7e/server/src/processing/cache-spec.md?plain=1#L179-L207)
  (the derivation itself is
  [188-194](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/6e00192ca70b0a31b348bef063ed1f6c5d047c7e/server/src/processing/cache-spec.md?plain=1#L188-L194),
  at commit `6e00192`)

* My part in the repository:
  [my section of `submission.md`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/blob/6e00192ca70b0a31b348bef063ed1f6c5d047c7e/submission.md?plain=1#L198-L413)
  and my
  [commits](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/commits/enhanced-cross-references-1/?author=amir-kbtu-pge):
  [`581403c`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/commit/581403c)
  (the fixes from my six review rounds) and
  [`99a869d`](https://github.com/jacobtimmons03-cyber/CodeChat_Editor/commit/99a869d)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4     | 9 (0 critical, 3 major, 6 minor) | Derived the anchor from the occurrence's ordinal among that file's references to the same id, since "the occurrence's order in the file" would shift every anchor below an insertion and so outdate the defining file of nearly every id referenced there, and made backlink order deterministic (`IdEntry::dependents` is a `HashSet`, which is why `gathers_referencing` sorts), alongside the reverse-edge claim, container wording, `data-target`, numbering scope, a termination reason and a redundancy. |

Summary: Each resolving `<xref>` is given a generated `id` built from the
referenced id plus the occurrence's ordinal among that file's references to
that same id — not among all of the file's references — so that a backlink is
an ordinary link to `path/to/file#anchor`.

Analysis: A backlink has to return to the reference it came from, not merely to
the file holding it, so every resolving occurrence needs an address of its own.
A URL fragment resolves only against an `id`, which is why the anchor is the
`<xref>`'s generated `id`; my first attempt stored it in a `data-backlink`
attribute, and the next review round pointed out that nothing can navigate to
an attribute. How the anchor is derived then decides how much of a project one
edit invalidates, because the cache records each file's resolved occurrences
with their anchors and `commit_file` diffs that record to outdate the file
defining each id whose occurrences changed. The draft derived the anchor from
the occurrence's order in the file, and review round 4 showed the cost:
inserting a single `<xref>` near the top renumbers every anchor below it, so
the diff reports a change for nearly every id the file references and outdates
nearly every file that defines one — an edit in one paragraph becomes a
project-wide rebuild. Numbering each occurrence among that file's references to
the same id confines the renumbering to references to one id. It also keeps the
anchor a pure function of the file's own source, so hydration can compute it
without consulting the cache — targets are collected before hydration, so the
anchor appears in no `Target` — and it forces the matching rule that
dehydration must strip the anchor, since hydration keeps only `ref` and would
otherwise drop a saved anchor silently on the next load.

The alternatives each break something the cache already guarantees. A random
generated id, as `id="*"` produces, would differ on every load: the cache
deliberately keeps generated ids out of itself until the file is written and
re-read, so a recorded `href` could point at an anchor the page no longer has.
A hash of the occurrence's text would make a cosmetic edit to a reference's
link text outdate the target that reference points at. Asking authors to write
their own ids contradicts the premise of the whole feature, that generated
navigation never reaches the authored source. The instructor engaged with this
bullet directly: "Interesting idea!" on the anchor sentence, and on the
collision clause, "How is it resolved deterministically? Need details to ensure
the link generated at the target and placed at the xref are identical."
([comment 1](https://github.com/bjones1/CodeChat_Editor/pull/175#discussion_r4894758325),
[comment 2](https://github.com/bjones1/CodeChat_Editor/pull/175#discussion_r4894777157))
Lines 195-207, written by Dias Lesbay after this derivation was accepted,
answer that question: hydration assigns a file's anchors in one pass in source
order against the set of ids already in that file's pre-hydration source,
appending `-1`, then `-2`, while the candidate collides, and the result is
computed once and written both to the `<xref>`'s `id` and to the occurrence
record — so the link placed at the target and the anchor placed at the `<xref>`
are identical by construction.
