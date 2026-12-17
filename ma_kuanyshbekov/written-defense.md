# Final project written defense

* Name: Madi Kuanyshbekov
* GitHub userid: `makuanyshbekov`
* Project 1: Git Tool — Git Hints
* Project 2: Collapsing Headings 2

## Design decision 1

* [Pull request #11 — Git Tool](https://github.com/bjones1/literate-programming-fall-2024/pull/11)
* File: [spec.md](https://github.com/bjones1/literate-programming-fall-2024/blob/340c4ec10bd2267b2496dbb8d3ce67c62d35443e/spec.md#L54-L71)
* Line numbers in the modified file: 54–71
* Table entry from the [associated specification review round](https://github.com/bjones1/literate-programming-fall-2024/blob/340c4ec10bd2267b2496dbb8d3ce67c62d35443e/submission.md#L45):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3 | 3 | Consolidated repository-targeting behavior into the main git-hints explain section and removed/replaced the detached duplicate; defined how --fetch is classified when the separator is omitted: before the first git argument it belongs to git-hints; at or after git it is passed to Git; preserved exit code 2, stderr usage error, empty stdout, and no Git launch for application-level --fetch. |

**Summary:** I used the first `git` command argument to separate options handled by `git-hints explain` from arguments passed to Git.

**Analysis:** The LLM review exposed an ambiguity when users omit the optional
`--` separator. In `git-hints explain --fetch git init`, the wrapper must
reject `--fetch` before Git can create a repository. In
`git-hints explain git --fetch`, Git decides whether the option is valid.
I clarified that the wrapper must pass the command unchanged from the first
`git` argument onward. This makes it clear which program handles the option
and when the wrapper must stop.

Requiring `--` would make parsing simpler, but users would have to add it even
when the command boundary is clear. Rejecting every occurrence of `--fetch`
would also reject arguments intended for Git. I chose the position-based rule
because it works with or without the separator and lets Git interpret its own
arguments.

## Design decision 2

* [Pull request #174 — Collapsing Headings 2](https://github.com/bjones1/CodeChat_Editor/pull/174)
* File: [docs/design.md](https://github.com/bjones1/CodeChat_Editor/blob/f0655b5d03a4f432c37d8631a497b8309cc4bd50/docs/design.md#L222-L253)
* Line numbers in the modified file: 222–253, especially 227–232
* Table entry from the [associated specification review round](https://github.com/bjones1/CodeChat_Editor/blob/f0655b5d03a4f432c37d8631a497b8309cc4bd50/submission.md#L140):

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2 | 1 minor finding | Clarified that the existing heading hierarchy determines section boundaries independently of the chosen folding mechanism. |

**Summary:** I clarified that heading levels determine what to hide, while each editor can choose how to hide it.

**Analysis:** The LLM review pointed out that my section described ways to
hide content without explaining how to decide which content belongs to a
heading. For example, collapsing a level 2 heading should hide its paragraphs,
code blocks, and nested headings up to the next level 1 or level 2 heading.
In a mixed file, that section can cross several documentation and code blocks.
I clarified that the same heading rule applies across those blocks and in
Markdown-only documents.

I could have required HTML `<details>` elements or CodeMirror folding.
HTML hides content placed inside a container, while CodeMirror folds a range
of text. In either case, the editor still needs to know where the section
ends. I kept that rule separate so developers can choose the approach that
fits each editor and test both against the same expected behavior.
