# Final project written defense

* Name: Maria Belyavskaya
* GitHub userid: m4yb3konig
* Project 1: htmd fuzzing specification (`htmd-fuzzer-3`)
* Project 2: CodeChat Editor Filetocs (`<filetoc>` support)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/16)

* File: `fuzzer/fuzzer-spec.md`

* Line number(s) in the modified file: 313-317

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2 | 10 | All eight findings and two notes accepted and applied: the document-level tags, the span classification, the placement rationale, the HTML-seed targeting, the duplicate headings, the target-state note, the `@` removal, and the turndown extraction, plus two further notes. |

Summary: HTML seeds go to `convert` and `round_trip` only.

Analysis: The fuzzer has three targets. `convert` and `round_trip` take the
bytes after the 13-byte option prefix as HTML. `round_trip_structured`, which I
implemented, takes them as the choices of a generator which builds the HTML. The
spec listed the HTML seeds (the tables of `translation_approach.md`, the
turndown cases, a saved page) and said that `fuzz/seeds/<target>/` holds the
seed corpus of each target, so it read as if the structured target had HTML
seeds too. Round 2 of my review of the final spec reported this, and I added the
sentence on lines 315-317: the HTML seeds are for `convert` and `round_trip`,
and the structured target gets none of them.

The alternative was one corpus for all three targets, which is less to describe
and to generate. I rejected it because the same bytes would have two meanings.
Given to the structured target, the seed `<p>a</p>` is a list of generator
choices, and the HTML built from it has nothing to do with a paragraph. The
corpus would then look as if the structured target covered the tables of
`translation_approach.md`, which it would not. The cost is that the structured
target starts from an empty corpus and depends on the generator alone for
well-formed input. A failure it finds is reported as the generated HTML, and
when the fault is in the fuzzer, that HTML becomes a seed of `round_trip`
(Triage, case 1).

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/177)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 338-339, 355-365

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3     | 3        | Found that the rule for dehydrating a missing `ref` contradicted itself, now fixed by requirement 4 (a missing `ref` stays missing); the duplicate-id staleness finding was resolved by the team's later change to links, and the missing-implementation finding doesn't apply to a draft. |

Summary: A list item is a link or plain text by the source of its own file.

Analysis: Each item of a `<filetoc>` list is a link to a heading, or plain text.
In the draft, hydration read the `IdState` of each listed id to decide this, and
an id's state depends on every file of the project. So a `<filetoc>` depended on
ids which it never named, and nothing re-rendered it when one of them changed.
The draft had a TODO for this: a listed id which becomes, or stops being, a
duplicate isn't shown until the outline changes. My last review round rated the
finding high, because it is a caching bug which the user can see: the list keeps
a link, or an error, which is no longer true.

The fix which follows the draft is to make the file holding the `<filetoc>` a
dependent of every listed id. The draft said why it left this open: the listed
ids are known only after the file's commit. We discussed it in the team and
removed the cause instead. Table 2 now decides each item from the source of the
file which defines the heading. An id which is valid and used once in that file
makes a link, and the link names that file. Hydration reads only the `ref`'s
`IdEntry` and that file's `headings`, so the one dependency on the `ref` heading
covers every change (requirement 5). The cost is an inconsistency. When another
file duplicates the id, the item still links, while an `<xref>` to the same id
shows an error. It is open question 1.
