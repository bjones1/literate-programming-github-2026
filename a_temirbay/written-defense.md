# Final project written defense

* Name: Assem Temirbay
* GitHub userid: nel1l
* Project 1: dprint-plugin-markdown heading attributes
* Project 2: htmd YAML metadata block support

#### Design decision 1

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/5)
* File: heading-attributes-spec.md
* Line number(s) in the modified file: 13-14, 31-39
* Table entry from the associated spec review round:

| Round | Findings | Main changes made |
| ------ | ------ | ------ |
| Instructor Review | 1 | Specified raw attribute-block extraction prior to inline Markdown parsing so delimiters inside attribute values cannot pair with heading text, while still rejecting blocks whose opening `{` lies inside an earlier inline construct. |

Summary: The parser extracts and isolates the trailing `{...}` attribute block from the raw heading text *before* running inline Markdown parsing, then verifies that the opening `{` was not consumed by an earlier inline element such as a code span or link.

Analysis: Earlier drafts did not specify the ordering between attribute-block recognition and inline Markdown parsing. If the parser runs inline Markdown parsing across the full heading first, formatting delimiters inside attribute values (such as `**neat**` in `# foo { bar="test **neat** stuff" }`) are parsed as emphasis nodes, fragmenting the attribute block and causing it to be mis-parsed. Furthermore, an unclosed delimiter inside an attribute value (such as `{x=*}` or ``{t=`}``) can cross-pair with an earlier delimiter in the heading text (such as `# *a {x=*}`), corrupting the heading's AST structure and breaking round-trip idempotency.

To prevent cross-delimiter interference without misclassifying literal braces inside inline code or links, the specification introduces a two-step recognition order. First, the parser scans the raw heading content for a syntactically valid trailing `{...}` block prior to inline parsing, isolating the block's contents as plain text so delimiters inside attribute values cannot pair with heading text. Second, the parser checks the heading under standard inline rules to confirm that the opening `{` does not fall inside an inline construct that began earlier (such as ``# Title `{#id` }`` or `[a {b](u)`), rejecting the block as ordinary text when it does.

#### Design decision 2

* [Pull request](https://github.com/bjones1/htmd/pull/20)
* File: docs/yaml-metadata-spec.md
* Line number(s) in the modified file: 78-99
* Table entry from the associated spec review round:

| Round | Findings | Main changes made |
| ------ | ------ | ------ |
| 1 | 4 | Added custom-handler candidacy consumption rule (2.8), formal pre-order DOM traversal rule across `html`/`head`/`body` wrappers (2.6), and exact suffix-stripping rules for the `...` closing marker and empty blocks (3.6). Also incorporated instructor feedback: merged `Pure` and `Faithful` translation mode rules (1.3), documented rationale for `<!DOCTYPE>` vs. comments/PI placement (2.7), and moved specification examples into `tests/yaml_metadata_test.rs`. |

Summary: Leading YAML `<script type="application/yaml">` placement is determined via pre-order depth-first traversal of the `html5ever`-parsed DOM tree that skips `<!DOCTYPE>` nodes and structural `html`/`head`/`body` wrappers, while treating HTML comments and processing instructions as content nodes in both `Pure` and `Faithful` translation modes.

Analysis: Determining whether a YAML script is "leading" is non-trivial because `html5ever` normalizes HTML fragments and full documents by inserting `<html>`, `<head>`, and `<body>` wrappers and hoisting leading `<script>` elements into `<head>`. A naive check that treats every preceding node as content would break full HTML documents starting with `<!DOCTYPE html>`, whereas checking raw source order would fail when `html5ever` hoists a script into `<head>`. At the same time, ignoring HTML comments (`<!-- ... -->`) and processing instructions (`<?...?>`) creates an irreconcilable conflict in `TranslationMode::Faithful`: Markdown parsers recognize `---` frontmatter only at the very start of a document, so emitting a preserved comment before `---` breaks frontmatter recognition, while emitting `---` before the comment violates document node order.

The specification resolves these constraints by defining placement over the parsed DOM tree while descending transparently through `Document`, `html`, `head`, and `body` nodes and ignoring only `<!DOCTYPE>` declarations and ASCII whitespace. Comments and processing instructions are classified as content nodes, disqualifying any subsequent YAML script from frontmatter conversion. Crucially, `TranslationMode::Pure` enforces this identical comment rule even though it drops comments from output, guaranteeing that metadata recognition remains invariant across translation modes rather than silently changing document semantics when switching between `Pure` and `Faithful`.