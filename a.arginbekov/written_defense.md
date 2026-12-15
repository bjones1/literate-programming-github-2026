# Final project written defense

* Name: Alisher Arginbekov
* GitHub userid: `aarginbekov`
* Project 1: dprint Markdown superscript support
* Project 2: CodeChat Editor Markdown source line markers

## Design decision 1

* [Pull request #2](https://github.com/bjones1/dprint-plugin-markdown/pull/2)
* File: `superscript-spec.md`
* Line number(s) in the modified file: [63–78](https://github.com/diasjakupovkbtu/dprint-plugin-markdown/blob/7d1c335235990477f12dbb64865868d911b07e6d/superscript-spec.md#L63-L78), [135–143](https://github.com/diasjakupovkbtu/dprint-plugin-markdown/blob/7d1c335235990477f12dbb64865868d911b07e6d/superscript-spec.md#L135-L143), [169–176](https://github.com/diasjakupovkbtu/dprint-plugin-markdown/blob/7d1c335235990477f12dbb64865868d911b07e6d/superscript-spec.md#L169-L176)
* Table entry from the associated [specification review round](https://github.com/diasjakupovkbtu/dprint-plugin-markdown/blob/7d1c335235990477f12dbb64865868d911b07e6d/submission.md#L519-L523):

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | 14 | 1 | Made explicit that pulldown-cmark 0.13 reads `^^a^^` as one superscript, and pointed to the standalone formatter test, directly answering the instructor's `^^` question. |

**Summary:** Preserve the matched caret width of each superscript when generating Markdown.

**Analysis:** The instructor asked what `^^` meant. In my review, I checked the syntax and added the answer to the spec. Pulldown-cmark 0.13 reads `^^a^^` as one superscript, while `^^^a^^^` nests a two-caret superscript inside a one-caret superscript. The generator uses the byte distance from the decoration's start to its content to recover the width of the matched opening delimiter. Counting the entire opening run would give three carets for the outer superscript in the nested case, even though that delimiter consumes just one. [Instructor comment](https://github.com/bjones1/dprint-plugin-markdown/pull/2#discussion_r4573255961)

Always emitting a single caret would simplify the choice of delimiter. Although `^a^` and `^^a^^` give the same simple superscript in the reference parser, normalizing to one caret would rewrite valid source for no formatting benefit in that case and would make adjacent delimiters harder to reason about in nested cases. Preserving the matched width gives the generator a rule that works for both forms. I linked the standalone fixture because the mixed example could still pass when the formatter's read-back check falls back to the original paragraph. The standalone case separately checks that ordinary generation keeps `^^a^^`. [Formatter fixture](https://github.com/diasjakupovkbtu/dprint-plugin-markdown/blob/7d1c335235990477f12dbb64865868d911b07e6d/tests/specs/TextDecoration/TextDecoration_Superscript.txt#L77-L81)

## Design decision 2

* [Pull request #159](https://github.com/bjones1/CodeChat_Editor/pull/159)
* File: `line-number-spec.md`
* Line number(s) in the modified file: [129–131](https://github.com/Kenzpie/CodeChat_Editor/blob/671623b54a119d374f653e45e0fbe8fc2302e44b/line-number-spec.md#L129-L131)
* Table entries from the associated [LLM implementation review rounds](https://github.com/Kenzpie/CodeChat_Editor/blob/671623b54a119d374f653e45e0fbe8fc2302e44b/submission.md#L629-L635):

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | 12 | 1 confirmed caret bug | Checked the existing CodeMirror edge walk against browser DOM ranges. Changed the walk to skip consecutive markers in the direction of entry and keep its element fallback. |
  | 14 | 0 additional findings in the reviewed patch | Rechecked the edge offsets and marker-only fallback in Chrome and reran the browser search test. Updated the spec to describe both edge directions. |

**Summary:** Skip hidden line markers in the direction of entry when placing the caret at a documentation block's edge.

**Analysis:** A hidden `<l-n>` still has a text node in the DOM. The earlier walk could skip one marker by moving to its next sibling. That worked for a single leading marker, but the same check could descend into hidden digits when entering at the end of the block or when markers were consecutive. I changed the walk to skip every consecutive marker, using the next sibling at the start and the previous sibling at the end. When the walk reaches text, it anchors the caret at offset zero or at the text's length, depending on the entry direction. [Client implementation](https://github.com/Kenzpie/CodeChat_Editor/blob/671623b54a119d374f653e45e0fbe8fc2302e44b/client/src/CodeMirror-integration.mts#L1257-L1288)

Collapsing the caret to the block element on every entry would simplify the walk, but that would give up the text anchor that carries the intended caret position through TinyMCE initialization. Keeping the original element fallback for a block with no text at the requested edge gives empty and marker-only blocks a valid position. The Chrome DOM check passed all seven range-placement cases after the change, including five that failed before it. [Review verification](https://github.com/Kenzpie/CodeChat_Editor/blob/671623b54a119d374f653e45e0fbe8fc2302e44b/submission.md#L648-L657)
