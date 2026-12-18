* Name: Danial Baitakov
* GitHub userid: exekerey
* Project 1: pulldown-cmark / htmd live demo (team "pulldown-cmark / htmd demo")
* Project 2: CodeChat Editor: line number support 2 (team "Line number support 2")

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/15)

* File: `demo/demo-spec.md`

* Line number(s) in the modified file: 49 (the FR-1 rule) and 302 (the §8.6 acceptance criterion). The rule was changed in commit `2421acb` and is unchanged at the pull request head `659abe1`.

* Table entry from the associated spec review round:

  | Round   | Findings   | Main changes made   |
  | ------- | ---------- | ------------------- |
  | 12 | 5 (2 medium, 3 low) | `<noscript>`/`<template>` whole-element removal added to FR-1's preview walk (R12-M1); Long-Tasks-API monitoring scoped to Chromium in §6/§8.3 (R12-M2); the 2 MB output cap defined to clear both tabs and the fidelity panel and disable "Use Output as Input" (R12-L1); the wasm test suite run in debug and release profiles with the FR-7 nesting cases `--release` (R12-L2); the benchmark corpus defined as four named files plus a `README.md` size manifest (R12-L3). |

Summary: The preview-cleaning walk removes whole element types, `<base>`, `<meta>`, `<link>`, `<noscript>` and `<template>`, instead of enumerating the attribute values that make them dangerous.

Analysis:
The preview renders user HTML in a scriptless sandbox, so the only elements that can still act are those whose effects do not need scripts. Before this decision the normative rule listed three element types, while the next sentence and the §8.6 test already relied on `<noscript>` and `<template>` being gone. The gap was structural, not editorial. html5ever parses with `scripting_enabled: true`, so a `<noscript>` element becomes one text node and the walk found nothing inside it to remove; on serialization that text is written raw, and a scriptless browser re-parses it as live markup, so the `<noscript><meta http-equiv="refresh">` payload of 8.6 would have reached the srcdoc and navigated the preview. Rounds 10 and 11 had patched the rationale and the test; round 12 changed the rule itself, so that the rule, its explanation and its test now state the same thing.

Three alternatives were available. Listing `rel` and `http-equiv` values is incomplete by construction: every new value (`refresh`, `x-dns-prefetch-control`, `prerender`) must be added by hand, and `<template shadowrootmode>` is not a value at all. Parsing and serializing with `scripting_enabled: false` works, but then the safety of the preview rests on two html5ever defaults agreeing across both parse and serialize, a property a reader cannot check from the rule. Weakening 8.6 would have made the test pass while leaving the payload live. Removing whole element types is one sentence, checkable against the spec alone, and covers values that do not exist yet. The cost is that legitimate `<noscript>` fallback content no longer renders in the preview; this is acceptable because the preview exists to show conversion fidelity, not to run pages, and the Source tab still shows the unstripped output.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/167)

* File: `server/src/processing/line-number-tags-spec.md`

* Line number(s) in the modified file: 327 (Dehydration / Removal) and 329 (Cursor marker), changed in commit `39d93e3`; the hydration side is 306 and 309-315, changed in commits `f28df40` and `66c9c5e`. All unchanged at the pull request head `6227eba`.

* Table entry from the associated spec review round:

  | Round   | Findings   | Main changes made   |
  | ------- | ---------- | ------------------- |
  | 1 | 9 (4 important, 2 moderate, 2 minor, 1 nit) | Tag removal moved to a separate pre-pass that merges split text nodes; staleness window stated (corrected only by IDE-originated edits); shared `strip_line_number_tags` helper and `translation.rs` tests; diff amplification limited to source files with a measurable TODO; tests added for dehydration edge cases, comparison, and diff amplification |

Summary: `<l-n>` tags are removed by a dedicated pass that runs before `dehydrating_walk_node`, not inside the walk, and the same removal opens `hydrate_dom` for literal containers.

Analysis:
Line-number tags exist only in the editor: the Server injects `<l-n>N</l-n>` into the HTML it sends, and dehydration must remove every tag so that the saved Markdown is byte-identical to what a document without tags would produce. The original rule put the removal inside `dehydrating_walk_node`. That walk replaces certain nodes, among them Mermaid and GraphViz diagrams, math, and `<pre>` elements containing `<br>`, and it does not descend into the nodes it replaces because those replacements require a single text child. A tag inside such a node therefore never met the removal code: the replacement was skipped and the tag was written into the saved source. The decision moved the removal into a separate pass that runs before the walk and merges the text nodes on both sides of each removed tag, so `htmd` sees the same DOM tree as for HTML without tags.

The alternatives each fail on the same property. Removing tags inside the walk means a special case for every replacement, and a new replacement reintroduces the bug. Not injecting tags into those containers does not cover hand-written HTML: Placement suppresses tags only for Markdown-generated code blocks and math events, while hand-written HTML still receives them (lines 189-192 and 316-318). Stripping every tag before hydration would remove the line numbers the user is supposed to see. The implementation review then showed the same problem from the other side: a tag inside an `<xref>` was captured into `data-content` and restored on dehydration (B1), and hand-written math and diagram containers were not cleaned before hydration (B2), so the same removal now opens `hydrate_dom` for those containers. The cost is one extra tree pass in each direction, bounded by the document size, which keeps every round trip byte-identical.

AI use
------

The evidence above (pull request links, line numbers, review-round rows, quoted findings) was collected from the pull requests with an LLM agent (Hermes Agent, GLM). The Summary and Analysis drafts were generated with the same tool from that evidence and the specification text, then reviewed by the author. The specification and implementation reviews quoted here were run with LLM reviewers as recorded in each project's `submission.md`.
