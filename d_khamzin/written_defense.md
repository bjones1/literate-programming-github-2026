Final project written defense
=============================

* Name: Daulet Khamzin
* GitHub userid: `daulet-kh`
* Project 1: htmd Subscript
* Project 2: CodeChat Editor (Markdown fragments)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/10)

* File: `translation_approach.md`

* Line number(s) in the modified file:
  [795-804](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md#L795-L804)
  and
  [817-827](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md#L817-L827)

* Table entry from the associated spec review round:

  | Round        | Findings | Main changes made                                                                                                                                                       |
  | ------------ | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 7 (original) | 2        | Step 5 now says it needs the emitted Markdown around the element, unlike the emphasis section; step 3's reason corrected (an unmatched `~~` run, not a balanced strikethrough, blocks the closing `~`). |

Summary: Every literal `~` in text is escaped as `\~`, and a subscript is
written as `~content~` only if its translated content holds no unescaped `~`;
otherwise it falls back to `<sub>` (Faithful) or plain content (Pure).

Analysis: Whether `~a~` reads as a subscript depends on how pulldown-cmark pairs
*every* `~` in the paragraph, not only the two htmd intends as delimiters. In
response to the instructor's review
([comment](https://github.com/bjones1/htmd/pull/10#discussion_r4571034707):
"You should escape `~` found in text nodes"), we escape each run of one or two
tildes in text and image `alt` text, and every tilde of a longer run where it
could still be read as syntax: at the start of a text node (a code fence) and
inside subscript content. Escaping costs nothing inside a subscript, since
pulldown-cmark honors `\~` there (`<sub> a~b </sub>` → `~a\~b~`). The remaining
unescaped tildes can only come from code spans, math, autolinks, or custom
handlers, so step 3.3 rejects any content that still holds one. The check is a
local scan of a string the handler already has, and it needs no access to text
outside the element. Nested subscripts need no special rule: the inner `~a~`
is an unescaped tilde in the outer content, so the outer element falls back,
just as emphasis inside emphasis does.

My review round 7 found that the stated reason for step 3.3 was wrong. A
balanced `~~b~~` does not stop the closing `~`, because `InlineStack::find_match`
skips runs of a different length. What does stop it is an unmatched `~~` that
can close, which sets the tilde lower bound. We corrected the explanation but
kept the rule conservative instead of reproducing pulldown-cmark's delimiter
stack in htmd. That would tie htmd to the parser's internals to help only rare
inputs, and for those the Faithful fallback loses nothing. Other alternatives
were rejected too. Not escaping leaves user tildes free to pair with the
delimiters. Escaping every run of any length would change existing output for
harmless mid-line `~~~`. A character reference (`&#126;`) is less readable than
`\~`, which is the escape htmd already uses for `*`, `_` and `` ` ``.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/10)

* File: `translation_approach.md`

* Line number(s) in the modified file:
  [806-816](https://github.com/ASPLightNext/htmd/blob/3df4b1e760b361ed00ec623a371f67f9f25f4c4b/translation_approach.md#L806-L816)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                                                           |
  | ----- | -------- | ----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 5     | 5        | `\~~~` leaves a live `~~` that blocks the closing `~`; Pure combines adjacent subscripts (`~ab~`); "Unicode whitespace" renamed to the `char::is_whitespace` set; hard-break reason depends on `BrStyle`; a backslash neighbor escapes the opener |

Summary: Both modes first translate the `<sub>` element's children to Markdown
in an inline context, then make every decision (edge whitespace, the three
conditions of step 3, the output) on that one string. In Pure mode a hard break
at either end counts as whitespace.

Analysis: The instructor's review pointed out that the specification never
translated the subscript's contents
([comment](https://github.com/bjones1/htmd/pull/10#discussion_r4571126263)),
and that the two modes' rules should be combined
([comment](https://github.com/bjones1/htmd/pull/10#discussion_r4571081094)).
We made translation the first step of a shared Approach. This matters because
the rules for whether a `~` opens or closes apply to the characters
pulldown-cmark reads, which are the emitted Markdown, not the HTML. `<br>`
becomes `\⏎` or two spaces, `<code>` becomes backticks with unescaped tildes,
and a custom handler can write anything. Deciding on the HTML would check one
string and emit another. The implementation walks the children once and reuses
that content in all three outputs. The Faithful fallback writes `<sub>`, the
content, `</sub>`, so links and emphasis inside stay Markdown and a referenced
link is not collected twice.

Deciding on Markdown also exposed a bug that a decision made on the HTML hides.
In Pure mode with `BrStyle::Backslash`, `<sub> a<br></sub>` becomes `␣a\⏎`.
Moving only the trailing whitespace outside the tildes leaves `~a\~`, so the
backslash escapes the closing delimiter. Review rounds 2, 3 and 5, and finally
round 7, refined this into the rule that every Pure-mode hard break at an edge
moves out with the whitespace. Alternatives were rejected. Copying the inner
HTML would put HTML into Pure mode. Translating twice would duplicate side
effects and could disagree with itself. Falling back on an edge `<br>`, or
dropping it, would lose either the subscript or the break. Only the check for
block descendants (`<pre>`, type-6 elements) runs on the DOM before
translation, because such content can never sit between tildes.
