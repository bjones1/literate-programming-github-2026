# Final project written defense

- Name: Nurlybek Aimagambetov
- GitHub userid: [nurlybek-aimagambetov](https://github.com/nurlybek-aimagambetov)
- Project 1: pulldown-cmark / htmd live demo
- Project 2: line number support 2

## Design decision 1

- Pull request: https://github.com/bjones1/CodeChat_Editor/pull/167
- File: `server/src/processing/line-number-tags-spec.md`
- Line number(s) in the modified file: 208-230
- Table entry from the associated spec review round:

  | **Round** | **Findings** | **Main changes made** |
  | --------- | ------------ | --------------------- |
  | 1 | 4 (all P2) | Corrected offsets, source heights, and newline handling; specified hydration cleanup and tests |

Summary: Track the source line of every retained doc-block line instead of relying on one offset.

Analysis: Merged comments and removed comment delimiters create gaps between displayed lines and their original source lines. A single starting offset would assign incorrect line numbers after those gaps. The per-line map preserves the relationship through lexing and merging, while full source-span heights keep later blocks aligned. This supports accurate tags for LF, CRLF, and lone-CR input.

## Design decision 2

- Pull request: https://github.com/bjones1/CodeChat_Editor/pull/167
- File: `server/src/processing/line-number-tags-spec.md`
- Line number(s) in the modified file: 304-320
- Table entry from the associated spec review round:

  | **Round** | **Findings** | **Main changes made** |
  | --------- | ------------ | --------------------- |
  | 1 | 4 (all P2) | Corrected offsets, source heights, and newline handling; specified hydration cleanup and tests |

Summary: Strip line-number tags from math and diagram content before hydration, then merge adjacent text nodes.

Analysis: Hydration expects math and diagram content to retain its original text structure. Injected tags can split a text node and cause otherwise valid content to fail hydration. Removing tags only during saving would leave the rendered document broken in the meantime. The specified pre-pass removes tags only from the affected containers and merges their text back together before hydration runs.
