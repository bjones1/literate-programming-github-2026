* Name: Alinur Kabylzhaparov
* GitHub userid: `Qabylzhaparov`
* Project 1: htmd fuzzer
* Project 2: CodeChat Editor `<filetoc>`

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/7)

* File: `translation_approach.md`

* Line number(s) in the modified file: 913–915

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 8 | 4 | After Dr. Jones CHANGES_REQUESTED: inline-root round-trip rules; child-process-only timeout; whitespace comparison draft; Stream 2 delegates spec-table expected output to deterministic tests (Robert / Codex) |

Summary: A Stream 1 fragment whose root is text or phrasing is checked only for a panic, abort, timeout, or `Err`; the round-trip runs on a second input, the same fragment wrapped in `<p>`.

Analysis: `<em>x</em>` is legal Stream 1. Faithful mode writes `*x*` (the emphasis handler emits the marker when the content is not empty and not punctuation). `render_markdown` parses `*x*` as CommonMark, which wraps it in a paragraph, so the DOM that comes back is `<p><em>x</em></p>`. Step 4 compares element names. That `<p>` is not a parser-inserted `<html>`, `<body>`, or `<tbody>`, which are the wrappers step 4 already skips. Priority 3 would save the input. Every phrasing fragment at the root (`<em>`, `<strong>`, `<a>`, `<code>`) would be filed the same way, and a real DOM mismatch would be indistinguishable from it. After Dr. Jones returned the PR, round 8 took text and phrasing at the fragment root off priority 3.

The bare seed is still an input. Priorities 1 and 2 stay on it, so a panic or a hang on `<em>x</em>` itself is still a finding. The generator adds a second string, `<p><em>x</em></p>`, and only that string goes through steps 2–4. Corpus seeds are copied through unchanged. Ignoring a wrapping `<p>` in the comparator would also ignore a translation that dropped a paragraph or invented one. Forcing every Stream 1 root into a `<p>` before `convert` would mean the bare fragment is never the string under test.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/172)

* File: `server/src/processing/cache-spec.md`

* Line number(s) in the modified file: 78–79

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 2 | 4 | Bound uses every h1–h6; non-Targets still end the tree; cache stores every heading; filetocs in "Links in hydrated content" (Grok 4.6) |

Summary: The `<filetoc>` boundary checks every `<h1>`–`<h6>`, so a non-Target whose level is less than or equal to the referenced heading still ends the tree.

Analysis: `<h2 id="sec">`, then later an `<h1>` with no id. That `<h1>` is the next section, and it is not a Target. If the scan looks only at Targets, it never sees the `<h1>`, the stop does not fire, and the headings after it are listed under `sec`. Round 2 made the boundary check use every `<h1>`–`<h6>`. The heading with no id ends the tree.

Walking only across Targets would leave that section boundary in place when the heading that should end the tree has no id. The round kept the stop on every heading element, Target or not. Lines 78–79 are that check.
