Final project written defense
=============================

* Name: Daniil Chegodayev
* GitHub userid: Daniil-Chegodayev
* Project 1: dprint-plugin-markdown - A `<br>` starts a new line
* Project 2: CodeChat Editor - Collapsing headings

Design decision 1
-----------------

* [Pull request #165](https://github.com/bjones1/CodeChat_Editor/pull/165) ·
  [My commit `d1e4650`](https://github.com/askaroralkhan/CodeChat_Editor/commit/d1e46503052e424be3c1a34fa88161e95b291cea)

* File: client/src/collapsing-headings-spec.md

* Line number(s) in the modified file:
  [54-59](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/client/src/collapsing-headings-spec.md?plain=1#L54-L59)
  and
  [132-141](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/client/src/collapsing-headings-spec.md?plain=1#L132-L141)

* Table entry from the associated spec review round:

  | Round                                                                                                                          | Findings | Main changes made                                                                                                                                                                                                                                     |
  | ------------------------------------------------------------------------------------------------------------------------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | [1](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/submission.md?plain=1#L233) | 8        | Document order, Rust doc headings, empty sections and sections ending inside one doc block; raw saves, innerHTML reads and cursor mapping; **heading matching across updates**; preserved heading ids; new acceptance examples (applied in d1e4650) |

<strong>Summary:</strong> I used heading level, text and occurrence to restore
collapsed sections after a server update.

<strong>Analysis:</strong> A server update can replace every heading element.
Suppose a document has two H2 headings named Examples. I collapse the second
one on line 20. Inserting three lines above it moves it to line 23. The old line
number is now wrong, and the title alone matches both headings. After my first
LLM review, I specified a temporary key that still finds the second occurrence
at that level.

Adding permanent IDs would change the author's file just to remember a view
preference. The temporary key keeps that state local to the open file. Its
limitation is that inserting an identical heading earlier can shift the match
and collapse the wrong section.

Design decision 2
-----------------

* [Pull request #165](https://github.com/bjones1/CodeChat_Editor/pull/165) ·
  [My commit `8b9e51e`](https://github.com/askaroralkhan/CodeChat_Editor/commit/8b9e51e3dd0551b6c4e946949b772f1492e26625)

* File: client/src/collapsing-headings-spec.md

* Line number(s) in the modified file:
  [67-86](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/client/src/collapsing-headings-spec.md?plain=1#L67-L86)
  and
  [98-108](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/client/src/collapsing-headings-spec.md?plain=1#L98-L108)

* Table entry from the associated spec review round:

  | Round                                                                                                                                             | Findings | Main changes made                                                                                                                                                                                                                                                   |
  | ------------------------------------------------------------------------------------------------------------------------------------------------- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | [4 (rules 1, 2 and 6)](https://github.com/askaroralkhan/CodeChat_Editor/blob/2aec608b3d21e14bc53e71226375fa66d503e249/submission.md?plain=1#L237) | 3        | Replace the button contract with an accessible native disclosure; **relocate the text cursor before closing** so rule 7 does not immediately reopen it; exclude generated disclosure wrappers and state from saved content and remove test instructions from rule 6 |

<strong>Summary:</strong> I chose a native disclosure and required the cursor to
leave the section before it closes.

<strong>Analysis:</strong> A custom button requires the Client to synchronize
`aria-expanded` manually. With `<details>`, the browser reports the state to
screen readers. I put only the marker in `<summary>` so the heading stays
editable and retains its heading role. Saving strips the generated wrappers and
preserves author-written disclosures.

In round 4 of my LLM review, I addressed a timing problem. Rule 7 reopens any
section hiding the cursor. I specified that the Client check the cursor and both
selection endpoints **before** closing a Markdown section. If any are inside,
the Client clears the selection and moves the cursor to the end of the heading.
Keyboard focus stays on the toggle, so Space can reopen it.
