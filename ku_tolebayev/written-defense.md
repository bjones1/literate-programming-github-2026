# Final project written defense

* Name: Kurmanbek Tolebayev
* GitHub userid: `justkurama`
* Project 1: htmd fuzzer
* Project 2: CodeChat Editor — `<filetoc>` support

## Design decision 1 — Choosing the conversion mode for the htmd fuzzer

* [Pull request #7](https://github.com/bjones1/htmd/pull/7) · [My specification change](https://github.com/bjones1/htmd/commit/77a625bd2d71c9abcff3776f20fad4c68324e7f4)
* File: `translation_approach.md`
* Line numbers in the modified file: [875–888](https://github.com/Generadium/htmd/blob/0b7955b2650723e6f206bc6be2aaac2cd056f78a/translation_approach.md#L875-L888)
* [Specification review, round 1](https://github.com/Generadium/htmd/blob/0b7955b2650723e6f206bc6be2aaac2cd056f78a/llm-review.md#L10-L12)

| Round | Findings | Main changes made |
| --- | --- | --- |
| 1 (used Grok 4.6) | 8 | Default run is Faithful (`builder` + `Options`), not `htmd::convert` / Pure; timeout is a thread or child of the test binary, not the CLI; seed HTML literals from `tests/*.rs`, not the Rust source; structured stream must not nest `<a>` in `<a>`; corpus table Oracle column wins over stream class; priority 2 records that `convert` currently never returns `Err`; priority 4 compares html5ever DOMs, does not strcmp `round_trip` source; stream 2 points at the generator table, not an “HTML error list” |

**Summary:** I specified that the fuzzer must explicitly select `TranslationMode::Faithful` for its default run.

**Analysis:** The first review exposed an ambiguity in the word “default.” The shortcut `htmd::convert` uses [`Pure` by default](https://github.com/Generadium/htmd/blob/0b7955b2650723e6f206bc6be2aaac2cd056f78a/src/options.rs#L29-L40), while our [shared test helper](https://github.com/Generadium/htmd/blob/0b7955b2650723e6f206bc6be2aaac2cd056f78a/tests/common/mod.rs#L8-L22) selects `Faithful`. Our [specification](https://github.com/Generadium/htmd/blob/0b7955b2650723e6f206bc6be2aaac2cd056f78a/translation_approach.md#L939-L960) calls for comparing the HTML structure before and after a round trip through Markdown for eligible inputs. Consider `<p>Hello<br></p>`. A [CommonMark hard break needs content after it](https://github.com/Generadium/htmd/blob/0b7955b2650723e6f206bc6be2aaac2cd056f78a/translation_approach.md#L21-L32) in the same block. In `Pure` mode the final break can disappear, so applying the `Faithful` comparison to `Pure` output could produce a false alarm.

I chose to set the mode explicitly in the builder. With `Faithful`, the converter can keep the literal `<br>`. We could have relaxed the comparison to accept a missing break, but that would also hide a real regression if `Faithful` started dropping it. The [current test](https://github.com/Generadium/htmd/blob/0b7955b2650723e6f206bc6be2aaac2cd056f78a/tests/fuzzer.rs#L130-L138) compares only normalized text, so it would miss this particular difference. Specifying the mode makes the intended behavior clear when we extend that test to compare structure.

## Design decision 2 — Preserving a broken `<filetoc>` reference on save

* [Pull request #172](https://github.com/bjones1/CodeChat_Editor/pull/172) · [My specification change](https://github.com/bjones1/CodeChat_Editor/commit/5e607324980219c95990dde02490c9c2524a5489)
* File: `server/src/processing/cache-spec.md`
* Line numbers in the modified file: [150–156](https://github.com/YerassylSuleimenovKbtu/CodeChat_Editor/blob/c5fb0e96605d3a9daf9619bbbe9961cafa2d0d68/server/src/processing/cache-spec.md#L150-L156)
* [Specification review, round 3](https://github.com/YerassylSuleimenovKbtu/CodeChat_Editor/blob/c5fb0e96605d3a9daf9619bbbe9961cafa2d0d68/submission.md#L122-L128) · [Finding 2](https://github.com/YerassylSuleimenovKbtu/CodeChat_Editor/blob/c5fb0e96605d3a9daf9619bbbe9961cafa2d0d68/llm-review.md#L61-L65)

| Round | Findings | Main changes made |
| --- | --- | --- |
| 3 | 4 | Same href form as xref (including `#id` in the same file); error keeps `ref` and dehydration still restores the empty tag; a filetoc in the defining file is outdated only on layer-1 heading data (Grok 4.7) |

**Summary:** I specified that saving a `<filetoc>` after a lookup error must preserve the original `ref` and remove the generated error message.

**Analysis:** Suppose a writer adds `<filetoc ref="intro"></filetoc>` and temporarily renames the heading with the ID `intro`. The editor displays an error where it would normally show the table of contents. Round 3 identified a gap in the specification. It described what the writer would see, but left open what the editor would save. If saving removed the unresolved reference, restoring the heading ID later would leave the editor with no way to rebuild the table.

I separated what the editor displays during hydration from what it writes back during dehydration. On save, the editor removes the generated list or error text and restores the empty tag with its original `ref`, if present. Saving the error text would leave a stale warning in the source even after the writer fixed the heading. Keeping only the reference lets the editor rebuild the table on the next successful lookup without asking the writer to recreate the tag.

---

*AI use: OpenAI Codex helped draft this defense and check the cited specifications, review records, and commits.*
