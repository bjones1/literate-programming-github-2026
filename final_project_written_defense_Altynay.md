# Final project written defense

* **Name** Altynay Kishkenebayeva
* **GitHub userid** `crimson-w`
* **Project 1** htmd round-trip fuzzer (Team 2)
* **Project 2** YAML front matter in CodeChat Editor (Team 2)

## Design decision 1

* [Pull request #17](https://github.com/bjones1/htmd/pull/17)
* **File** `fuzzer 2nd team specification/fuzzer-spec.md`
* **Lines** [66–70][oracle] and [293–298][comparison]
* [My draft specification review, round 2][fuzzer-review]

  | Round | Findings (issues) | Summary and round-4 status |
  | ----- | ----------------- | -------------------------- |
  | 2 | 10 | Requested a precise oracle, normalization, parser profiles, error/crash handling, and replay. Round 4 addresses most structure; normalization and generator/replay details remain unclear. |

**Summary** The fuzzer compares HTML attributes by name and value, ignoring
the order in which they appear.

**Analysis** The review asked how the fuzzer would decide whether a conversion
had failed. Consider `<a href="/help" title="Help">Help</a>`. A string comparison
would flag a change in the order of `href` and `title`, even though the link
still works exactly the same way. Comparing only visible text would miss a
change from `/help` to `/home` because the reader still sees “Help”.

In [my draft](https://github.com/crimson-w/htmd/commit/93642196), I specified
that the fuzzer compare attributes as sets on corresponding elements in the
parsed HTML trees. This lets the test ignore attribute order while still
checking the destination of each link. The order of child elements still
matters because swapping two links can change which one a reader sees first.
I also required an explicit exception for any attribute the comparison can
ignore. Otherwise, an implementation could silently skip an attribute just
because Markdown has no convenient way to represent it.

## Design decision 2

* [Pull request #166](https://github.com/bjones1/CodeChat_Editor/pull/166)
* **File** `YAML team 2 specification/yaml-spec.md`
* **Lines** [96–101][reconstruction]
* [My draft specification review, round 1][yaml-review]

  | Round number | Number of findings | Summary |
  | ------------ | ------------------ | ------- |
  | 1 | 6 | Defined exact line-ending and payload boundaries, reversible `</script>` handling, multiple-element behavior, HTML element matching rules, BOM and delimiter edge cases, and the closing-delimiter limitation. |

**Summary** CodeChat adds a line feed (`\n`) before the closing `---` only
when the YAML text does not already end in one.

**Analysis** My first review raised a question about the newline just before
the closing delimiter. Does it belong to the YAML text or does it separate
that text from the delimiter? Always adding a newline would turn `a\n` into
`a\n\n---`, inserting a blank line. Never adding one would turn `a` into
`a---`, so the closing delimiter would no longer be on its own line.

The previous specification always added a line feed. In
[my revision](https://github.com/crimson-w/CodeChat_Editor/commit/5cc752b),
I made that step conditional. Both
`a` and `a\n` in the HTML element therefore produce `---\na\n---\n`. This
gives up the distinction between those two endings while preserving internal
blank lines, as [test 22][yaml-test] illustrates.

[oracle]: https://github.com/crimson-w/htmd/blob/4f4477d1d741b79932945b6af0f40e94130aa0fc/fuzzer%202nd%20team%20specification/fuzzer-spec.md#L66-L70
[comparison]: https://github.com/crimson-w/htmd/blob/4f4477d1d741b79932945b6af0f40e94130aa0fc/fuzzer%202nd%20team%20specification/fuzzer-spec.md#L293-L298
[fuzzer-review]: https://github.com/crimson-w/htmd/blob/4f4477d1d741b79932945b6af0f40e94130aa0fc/fuzzer%202nd%20team%20specification/Project%202%20submission.md#L69-L74
[reconstruction]: https://github.com/crimson-w/CodeChat_Editor/blob/14b060cb1a84a64c90f51f732180787d176fe495/YAML%20team%202%20specification/yaml-spec.md#L96-L101
[yaml-review]: https://github.com/crimson-w/CodeChat_Editor/blob/14b060cb1a84a64c90f51f732180787d176fe495/YAML%20team%202%20specification/submission.md#L54-L115
[yaml-test]: https://github.com/crimson-w/CodeChat_Editor/blob/14b060cb1a84a64c90f51f732180787d176fe495/YAML%20team%202%20specification/yaml-support.tests.md#L50
