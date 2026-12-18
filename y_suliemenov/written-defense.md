# Final project written defense

* Name: Yerassyl Suleimenov
* GitHub userid: `YerassylSuleimenovKbtu`
* Project 1: htmd fuzzer
* Project 2: CodeChat Editor — `<filetoc>`

## Design decision 1

* [Pull request — htmd #7](https://github.com/bjones1/htmd/pull/7)
* File: [`translation_approach.md`](https://github.com/Generadium/htmd/blob/main/translation_approach.md#L824-L866) (the Fuzzer generator/oracle specification). Associated review: [`llm-review.md`](https://github.com/Generadium/htmd/blob/main/llm-review.md); team summary: [`submission.md`](https://github.com/Generadium/htmd/blob/main/submission.md#L18-L25).
* Line number(s) in the modified file: **824–866**, especially **825–826** and **827–866**.
* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | 10 (Yerassyl / GPT-5.5) | 3 | Replaced a duplicated Priority 3 explanation with a reference to Oracle steps 2–4; clarified that Comment/CDATA and Math cases use the appropriate checks rather than assuming a fuzz-oracle expected output; specified how collapsible whitespace is compared between inline elements. |

**Summary:** We specified a consistent fuzzer oracle that uses a DOM round-trip check only for eligible structured HTML, while leaving exact expected-output checks to deterministic regression tests.

**Analysis:** The instructor found that the earlier oracle was underspecified: it did not clearly identify the comparison being made or how whitespace differences should be treated. Without an explicit oracle, a fuzzer can produce misleading reports: two equivalent HTML renderings might be flagged as different, while a genuine structural mismatch might go unnoticed. The revised specification classifies the input at check time, converts HTML to Markdown in Faithful mode, renders eligible structured inputs back to HTML, parses both sides in the same `<div>` fragment context, and compares DOM structure with explicit rules for attributes, child order, and whitespace. Review round 10 clarified the Priority 3 reference and the whitespace rule, removing ambiguity about what is checked. This gives test authors a reproducible definition of a finding instead of an informal idea of “same output.”

We chose this division instead of comparing literal HTML/Markdown strings or treating all malformed inputs as round-trip candidates. Literal comparison would fail on harmless serialization differences, while malformed HTML can be repaired by the parser, so expecting the original structure to survive is often unjustified. The specification instead checks crashes, errors, and timeouts for arbitrary/broken inputs, and reserves structural round-trip checks for eligible structured inputs. Exact outputs from the specification tables are checked separately by deterministic tests. This is a design of the **specified oracle**; our submitted `tests/fuzzer.rs` is a smaller smoke harness, and its round-trip check compares normalized plain text rather than implementing the entire specified recursive DOM oracle. I do not claim that the full oracle was implemented in that test file.

## Design decision 2

* [Pull request — CodeChat Editor #172](https://github.com/bjones1/CodeChat_Editor/pull/172)
* File: [`server/src/processing.rs`](https://github.com/YerassylSuleimenovKbtu/CodeChat_Editor/blob/filetoc-support-2/server/src/processing.rs#L1740-L1763). Related requirement: [`server/src/processing/cache-spec.md`](https://github.com/YerassylSuleimenovKbtu/CodeChat_Editor/blob/filetoc-support-2/server/src/processing/cache-spec.md#L40-L54). Review record: [`llm-review.md`](https://github.com/YerassylSuleimenovKbtu/CodeChat_Editor/blob/filetoc-support-2/llm-review.md#L113-L130).
* Line number(s) in the modified file: **1740–1763**, particularly **1751–1760**.
* Table entry from the associated implementation review round:

  | Round | Findings | Main changes made |
  | --- | --- | --- |
  | I-1 (Yerassyl / Claude Sonnet 4.6) | 1 | Added `filetoc` to `hoist_fragment_content` so existing content inside `<filetoc>` is moved after the tag before hydration can replace its children. |

**Summary:** We preserved user-authored content inside a `<filetoc>` element by moving it after the tag before hydration, rather than allowing generated table-of-contents content to overwrite it.

**Analysis:** The Filetoc specification says the tag must have no authored inner content, but any such content must be moved after the closing tag rather than discarded. During my implementation review, the LLM identified a mismatch: `hoist_fragment_content` handled `<fragment>` but not `<filetoc>`. As hydration replaces a `<filetoc>` element's children with generated list entries and dehydration later restores an empty tag, existing content such as `<filetoc ref="x">old content</filetoc>` could otherwise be silently erased on the first edit/save cycle. I changed the shared DOM preprocessing helper to recognize both `fragment` and `filetoc`, detach their original children, and insert those children as siblings immediately after the tag. This makes the implementation honor the source-preservation requirement while still displaying a generated table of contents.

We considered simply clearing the inner content because the tag is specified to be empty, or preserving the text inside the hydrated element. Clearing would cause data loss; leaving it inside would mingle user-authored content with generated TOC markup and risk having it deleted during dehydration. Moving it outside the tag instead separates durable source content from temporary generated content and reuses the existing fragment behavior. The next implementation review (I-2) reported no actionable findings. Our team recorded six new `<filetoc>` tests as passing; I treat that as evidence for the submitted implementation, not as a claim that every edge case of the feature is covered.
