# Final project written defense

* Name: Nurislam Galizhan
* GitHub userid: `nurislamgkkbtu`
* Project 1: dprint-plugin-markdown heading attributes
* Project 2: htmd YAML metadata blocks

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/dprint-plugin-markdown/pull/5)

* File: `heading-attributes-spec.md`

* Line number(s) in the modified file: 43

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 6 | 5 | Text delimiters are decided with the block read on its own, so a block joined from its own line keeps the text the same; the wrapping protections heading text with a block gets are described; Parser integration matches rule 2; wording of rule 2 and the code-fence exception |

Summary: When the formatter chooses how to write the emphasis and code span
backticks in a heading's text, it counts the delimiter runs of the attribute
block read on its own as Markdown, so the text is written the same whether or
not the block is recognized.

Analysis: A formatter must give the same result when it runs on its own output;
otherwise the file changes on every save and a format check in CI never passes.
Heading attributes put this at risk in one place. A block on its own Setext
line (`Title` / `{#id}` / `===`) is not recognized, but converting the heading
to ATX, or wrapping with `textWrap: always`, joins that line onto the text, so
on the next pass the block is recognized. The same heading goes through the "no
block" path first and the "block" path second, and any difference between the
two paths makes the output unstable. The existing formatter chooses the
emphasis character and the number of backticks around a code span by looking at
the whole heading content, so the question was whether the block should count
in that choice. In round 5 I changed the spec to decide from the text alone,
because nothing in the block can pair with the text. Round 6 of the spec review
showed that this only moved the problem: with `heading.kind: atx`,
`` `c` a `` / ``{x=`}`` / `===` was first written as ```# ``c`` a {x=`}```
(block not recognized, its lone backtick counted) and then as
`` # `c` a {x=`} `` (block recognized, backtick ignored). With the round 6
rule, the block's delimiter runs count in both passes, so both passes make the
same choice. In the code (commit `2ba1a40`), the parser now stores the block
parsed on its own, and the same reading also decides where spaces inside the
block are kept.

I compared three ways to make this choice. Counting the block as plain text, as
the spec before round 5 did, also counted backticks that belong to a complete code
span inside a quoted value, so `` # The `run` command {data-cmd="`run`"} ``
became ``` # The ``run`` command {data-cmd="`run`"} ```, which changes heading
text that the formatter leaves alone today. Deciding from the text alone (round
5) fixed that case but broke stability for any block with an unpaired
delimiter. Reading the block on its own is the only one of the three that
matches what the existing formatter already does when the block is not
recognized: a lone backtick counts, while a code span that opens and closes
inside the block does not. One case stays different, and I wrote it into the
spec instead of hiding it: if the text's emphasis pairs with a delimiter in the
block while the block is not recognized (`*a` / `{x=*}` / `===`), recognizing
the block changes what the heading means, because keeping the block's
characters from pairing with the text is the point of the feature.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/20)

* File: `docs/yaml-metadata-spec.md`

* Line number(s) in the modified file: 152-179

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | 11 new findings (3 High, 3 Medium, 5 Low). Of the four findings from Assem's round 2, one was resolved and three were still open. | **Rules 3.5–3.8 and the table:** a payload that is empty, has a blank first line, or contains a `---`/`...` line is no longer emitted as frontmatter; added contract item 5 (every emitted block parses as one pulldown-cmark metadata block). **Rule 3.3:** defined the producer's encoding (`\` → `\\`, then `</script` → `<\/script` and `<!--` → `<\!--`) and a single left-to-right decoding pass. **Rules 2.2 and 1.3:** Faithful mode keeps a script with attributes besides `type` as HTML, matching `translation_approach.md`. **Rules 2.5–2.7:** defined "conversion input", "content node", and ASCII whitespace, and rewrote the hoisting rationale so parsed-tree order is the stated rule. **Smaller fixes:** builder/`options()` call order (1.1), `skip_tags(["head"])` (1.5), `...` marker with trailing spaces (3.6), the `<!--<script>` exception (4.4), wording (4.5). All four earlier findings are now resolved. |

Summary: htmd writes a `<script type="application/yaml">` as `---` frontmatter
only when pulldown-cmark reads the result back as exactly one metadata block
holding the payload; any other YAML script keeps the standard `<script>`
translation.

Analysis: The feature exists so that YAML frontmatter survives a trip from
Markdown to HTML and back: the HTML side holds it in a
`<script type="application/yaml">`, and htmd turns that script back into a
`---` block. Before this change, the spec described the text htmd writes but
never checked that a Markdown parser reads it as metadata. Round 1 of my spec
review found that several outputs the spec required were not metadata at all,
which I confirmed by running htmd's output through pulldown-cmark 0.13 with
`ENABLE_YAML_STYLE_METADATA_BLOCKS`. An empty script gave `---\n---`, which
reads as two thematic breaks. A payload starting with a blank line gave
`---\n\ntitle: Demo\n---`, which reads as a thematic break and a level 2 Setext
heading "title: Demo". A `---` line inside the payload ended the block early and
turned the rest into a heading. The reason is in pulldown-cmark's
`scan_metadata_block`: a block cannot start with a blank line or a delimiter,
and it ends at its first `---` or `...` line. Rule 3.7 makes this the spec's
own rule: a YAML script whose processed payload is empty, has a blank first
line, or contains a delimiter line is not metadata and produces exactly the
output it would with the option turned off. I also added contract item 5, which
says every emitted block parses as one metadata block holding the payload, and
a test that checks this with pulldown-cmark. In implementation review round 2,
a fuzz test of about 300,000 payloads found no emitted block that failed this
check and no valid payload that was rejected.

I rejected two other fixes. Removing leading blank lines would make more
payloads valid, but it changes the payload, which the spec promises not to do
apart from a short list of decoding steps. Escaping or indenting a `---` line
does not work either: a line-based Markdown parser has no escape for it, and
indenting a line changes the YAML structure. Falling back to standard script
handling loses nothing that matters. A metadata block that pulldown-cmark reads
can never hold such a payload, so these scripts can only come from hand-written
HTML, and in Faithful mode the script is kept as raw HTML. The cost was that this reversed two earlier
team decisions, keeping extra leading newlines and writing an empty block as
`---\n---`, and five existing tests had to be rewritten to match.
