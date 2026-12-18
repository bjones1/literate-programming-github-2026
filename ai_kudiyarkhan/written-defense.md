# Final project written defense

* Name: Kudiyarkhan Aibar
* GitHub userid: `Aibar-Kudiyarkhan`
* Project 1: dprint-plugin-markdown heading attributes
* Project 2: htmd YAML metadata support

## Design decision 1

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/5)
* File: `heading-attributes-spec.md`
* Line numbers in the modified file: [31–40 in revision `1c16d72`](https://github.com/nurislamgkkbtu/dprint-plugin-markdown/blob/1c16d725f4e5277b94f72797f294499c1e997888/heading-attributes-spec.md#L31-L40)
* Table entry summarizing the associated instructor specification review:

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | Instructor review, November 14 | The inline parser could interpret `**neat**` inside a quoted attribute value and interfere with recognizing the block. | Specified and implemented recognition of the trailing attribute block from raw heading text before parsing inline Markdown. |

  [Instructor comment](https://github.com/bjones1/dprint-plugin-markdown/pull/5#discussion_r4573148028) · [My specification commit](https://github.com/nurislamgkkbtu/dprint-plugin-markdown/commit/1c16d725f4e5277b94f72797f294499c1e997888) · [My implementation commit](https://github.com/bjones1/dprint-plugin-markdown/pull/5/commits/c207e888ac4657923764b275275bfa831f01461b)

**Summary:** I changed the parser to identify a valid heading attribute block before inline Markdown parsing, preventing its Markdown symbols from matching symbols in the heading text.

**Analysis:** The instructor asked what would happen with `# foo { bar="test **neat** stuff" }`. If dprint reads the whole heading as inline Markdown first, it could treat `**neat**` as bold text. These asterisks are part of the attribute value. They could also match other asterisks in the heading and change its meaning. I updated the specification and parser to find a valid attribute block in the original heading text after removing the heading markers. This keeps the Markdown symbols inside the block separate from the heading text.

If dprint parsed inline Markdown first, it would have to undo any inline Markdown matches that used symbols from the attribute block. Finding the block first lets the parser use the attribute syntax to identify the block and keep quoted values as written. The opening brace must still be checked. For example, a brace inside an existing code span belongs to that span. This helps preserve the meaning of the heading and its attributes.

## Design decision 2

* [Pull request](https://github.com/bjones1/htmd/pull/20)
* File: `docs/yaml-metadata-spec.md`
* Line numbers in the modified file: [100–128](https://github.com/nel1l/htmd/blob/68c5165d1bfaef28fb11b828c26071a22b680bc2/docs/yaml-metadata-spec.md#L100-L128) (payload formatting and examples) and [161–163](https://github.com/nel1l/htmd/blob/68c5165d1bfaef28fb11b828c26071a22b680bc2/docs/yaml-metadata-spec.md#L161-L163) (conversion contract)
* Table entry from the associated specification review round:

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | 2 | Leading-newline ambiguity remained when compared with the implementation; backslash encoding and Node-subtree placement still needed clarification. | Specified removal of one initial framing newline, preserved additional newlines, added output examples, and updated the normalization contract. Backslash encoding and Node-subtree placement remain open. |

  [My specification review table in the team submission](https://github.com/nel1l/htmd/blob/663cb62d521b63bd5cae04ee9cac3d149ded8726/submission.md#L64-L69)

**Summary:** I clarified that htmd converts line endings to LF, removes at most one newline at the start of the YAML content, and keeps any additional leading newlines.

**Analysis:** When YAML metadata support is enabled, htmd converts an eligible leading `<script type="application/yaml">` element into Markdown frontmatter. Codex found that the specification did not clearly explain what to do with the first newline after the opening tag. I clarified that htmd first converts line endings to LF and removes at most one initial LF. The first example below has one newline after the opening tag, so the title appears directly below the opening dashes. The second example has two newlines, so one blank line remains. If the YAML content starts immediately after the tag, no newline is removed.

| HTML input (`\n` represents a newline) | Markdown output |
| --- | --- |
| `<script type="application/yaml">\ntitle: Demo\n</script>` | `---\ntitle: Demo\n---` |
| `<script type="application/yaml">\n\ntitle: Demo\n</script>` | `---\n\ntitle: Demo\n---` |

Keeping every leading newline would add an extra blank line from the HTML script layout. Removing all leading whitespace could erase intentional blank lines or indentation in the YAML content. Removing at most one newline defines exactly what belongs to the script layout. I added examples to the specification and tests for Pure and Faithful modes with LF, CRLF, and CR inputs.
