# Final project written defense

* Name: Kurmanbek Beksultan
* GitHub userid: `Bexultan-KBTU`
* Project 1: dprint Markdown indented code tabs
* Project 2: Project group creation tool

## Design decision 1

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/7)

* File: [indented-code-tabs-spec.md](https://github.com/timikxd/dprint-plugin-markdown/blob/draft/indented-code-tabs/indented-code-tabs-spec.md#L114-L121)

* Line number(s) in the modified file: 114–121

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | [1](https://github.com/timikxd/dprint-plugin-markdown/blob/draft/indented-code-tabs/spec-review-round-1.md#L18-L27) | 5 | Resolved the scope question: tabs replace only the four-column code indent; list continuation indentation remains spaces. |

Summary: The option changes only the indentation that marks an indented code block; list continuation, footnote, fenced-block, and code-content indentation remain unchanged.

Analysis: This boundary keeps the feature from changing unrelated Markdown formatting or the meaning of whitespace-sensitive code. List markers and footnote labels can leave indentation at a non-tab-stop column, where a tab cannot represent the same width; moreover, the printer counts a tab as one column when wrapping footnote text, which can make lines exceed `lineWidth` (a limitation discussed in [upstream PR #253](https://github.com/dprint/dprint-plugin-markdown/pull/253)). Extending the option to every kind of indentation would therefore risk both rendering and line-width regressions. Keeping tabs limited to the unwrapped code indent provides the requested behavior without requiring changes to list or footnote formatting.

## Design decision 2

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/162)

* File: [group-creation-tool/spec.md](https://github.com/timikxd/CodeChat_Editor/blob/group-creation-tool/group-creation-tool/spec.md#L106-L112)

* Line number(s) in the modified file: 106–112

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | [1](https://github.com/timikxd/CodeChat_Editor/blob/group-creation-tool/group-creation-tool/spec-review-round-1.md#L10-L12) | 10 | Defined teammate satisfaction as zero for a one-person group, where the mean of other members' scores is otherwise undefined. |

Summary: A student placed in a one-person group receives a teammate score of `T = 0`.

Analysis: The grouping rule can produce a one-person group when `m = 2` and the roster size is odd; for example, five students are divided into groups of 2, 2, and 1. Without a defined `T`, the satisfaction formula cannot calculate that student's result, so the algorithm would have an undefined output for a valid roster. Setting `T` to zero gives a neutral teammate contribution while preserving the student's project score. Rejecting odd rosters or forcing different group sizes would unnecessarily constrain otherwise valid grouping, while assigning a positive or negative teammate score would invent a preference where there is no teammate to evaluate.

The LLM finding and fix are recorded in [spec-review-round-1.md, lines 10–12](https://github.com/timikxd/CodeChat_Editor/blob/group-creation-tool/group-creation-tool/spec-review-round-1.md#L10-L12).
