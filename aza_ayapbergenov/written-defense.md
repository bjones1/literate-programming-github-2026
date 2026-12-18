# Final project written defense

* Name: Azamat Ayapbergenov
* GitHub userid: `azaayapbergenov`
* Project 1: dprint heading attributes 2
* Project 2: CodeChat Editor (markdown-fragments-1)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/4)

* File: `heading-attributes-2-specification.md`

* Line number(s) in the modified file: 74–76 (verified behavior, row 7), 20–21 and 110 (recognition rule and expected behavior).

* Table entry from the associated spec review round (draft submission, Azamat Ayapbergenov):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3 | 1 | Added row 7 to the verified-behavior table after confirming that dropping closing hashes turns the brace text `{#id}` into a heading ID. |

Summary: I documented when the formatter must keep `{#id}` as visible heading text to avoid creating an unintended ID.

Analysis: During the third draft review, Copilot flagged a case where removing optional closing hashes changes the meaning of a heading. I checked both versions with heading attributes enabled in `pulldown-cmark` 0.13.4. In `#### Heading {#id} ####`, the parser treats `{#id}` as part of the heading text. The formatter produced `#### Heading {#id}`. Now the braces form the final suffix, so the parser assigns the ID `id` and removes those characters from the visible title.

I added this result to row 7 so an implementer can compare the observed output with the requirement in test case 19. Checking only that the heading stays at level four would miss the error. Keeping the closing hashes would protect this example, but requiring every heading to retain its exact punctuation would limit harmless formatting changes. The check I chose allows different spellings as long as the brace text remains visible and the heading still has no ID.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/169)

* File: `server/src/processing/markdown-fragments-spec.md`

* Line number(s) in the modified file: 16–34, 48–59 and 141–142. See also test cases 3 (201–214) and 12 (337–354).

* Table entry from the associated spec review round (Azamat Ayapbergenov):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2     | 2        | Only top-level headings count as section boundaries (new rule and edge case); `cache-spec.md` now says `following` counts top-level blocks in Markdown |

Summary: I limited section boundaries to top-level headings so a heading inside a list or quotation cannot cut a Markdown fragment short.

Analysis: A fragment tells CodeChat which part of a document to display elsewhere. During review, I clarified which headings can start or end its section. In test case 12, a fragment under `## A` contains a list and a quotation, each with its own level-two heading. Searching for headings at any depth would stop inside the list and lose the paragraph after the quotation. Treating each list or quotation as a single block keeps that paragraph in the fragment, which ends just before `## B`.

The instructor suggested stopping at the first heading. Test case 3 shows where this would help. The tag appears before any heading. Stopping before `## A` would keep the fragment limited to the introduction. Our current rule includes `## A` and its paragraph because only a gather element can stop this fragment early. I would adopt the suggestion for this case and apply the same top-level restriction. A quoted heading would still belong to the introduction, while the first actual section would end it.
