# Final Project Written Defense — Yerassyl Gazizuly

**Course:** Advanced Software Paradigms (Fall 2026–2027)  
**Instructor:** Bryan A. Jones  
**Student / GitHub:** Yerassyl Gazizuly (`egazizuly`)  
**Project:** Project 2 — Collapsing Headings 2, CodeChat Editor  
**Implementation Pull Request:** https://github.com/bjones1/CodeChat_Editor/pull/174  
**Submission type:** Individual written defense

## Context and evidence

The CodeChat Editor presents literate-programming documents with Markdown documentation interleaved with source code. My work adds collapse/expand controls to Markdown-only and mixed code/documentation views. I chose the following **two design decisions made in response to LLM and CodeRabbit reviews**, rather than listing features alone. These decisions address situations in which an apparently convenient implementation would misrepresent the user's document or cause the wrong section to disappear.

The specification requires that a heading's section end at the next heading of the same or higher level, that source content remain unchanged, and that the expanded/collapsed state persist across an edit **only when the corresponding heading can be identified unambiguously** ([specification, lines 172–194](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/docs/design.md#L172-L194); [document updates, lines 203–207](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/docs/design.md#L203-L207)). The implementation evidence below is linked to the reviewed source revision `2f785ae`. The later PR contains documentation updates and teammate contributions; the cited revision isolates the particular reviewed implementation.

## Design decision 1 — Treat heading identity conservatively after edits

### Location / review evidence (5-point evidence criterion)

- [Implementation PR #174](https://github.com/bjones1/CodeChat_Editor/pull/174), with CodeRabbit inline review concerning unchanged duplicate counts and the incorrect preference for positional matching.
- [State remapping, `client/src/mixed-heading-ranges.mts`, lines 85–183](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/mixed-heading-ranges.mts#L85-L183), particularly [uniqueness tests and duplicate handling, lines 110–164](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/mixed-heading-ranges.mts#L110-L164) and [candidate priority, lines 166–182](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/mixed-heading-ranges.mts#L166-L182).
- [Heading identity in Markdown-only mode, `client/src/collapsible-headings.mts`, lines 38–102](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/collapsible-headings.mts#L38-L102).
- [Regression tests for duplicates, positional shifts, and unique labels, `mixed-heading-state.test.mjs`, lines 52–79](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/tests/mixed-heading-state.test.mjs#L52-L79).
- Requirement: [“Document updates,” `docs/design.md`, lines 203–207](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/docs/design.md#L203-L207).

### Summary (5-point criterion)

**Decision:** I chose *conservative identity matching* rather than treating a heading's absolute position, child index, or visible title as its permanent identity. In the mixed view, the remapping algorithm prefers a unique explicit ID, then a unique matching heading label and level. A positional fallback is acceptable for a rename only if a non-duplicate heading can be matched. Repeated labels require stronger stable evidence; otherwise the section defaults to **expanded**. In the Markdown-only view, the same live DOM element retains its key, and recreated elements reuse keys only when matching is unambiguous. Fold keys remain in memory rather than being added to the Markdown source.

### Analysis: why this decision matters (10-point criterion)

The initial implementation needed to remember whether a heading was collapsed when a source-code insertion or a document re-render rebuilt the editor view. A heading's original `blockFrom` offset and `childIndex` were convenient because they were already available. However, they describe a **location** in a particular rendering, not the **logical heading**. Editing earlier content shifts locations. If a collapsed heading labelled “Overview” moves from child 1 to child 3, a newly inserted heading may now occupy the previous position. Blindly copying the state by position would collapse the wrong section.

CodeRabbit exposed two related counterexamples. First, even when the number of identical “Overview” headings stays the same, inserting paragraphs before them can change their child indices. Matching by the old index can transfer a collapsed state from the second heading to the first. Second, after inserting a new heading above an existing one, matching by position before an available unique label can assign the old collapsed state to the newly inserted heading. These are **correctness failures**, not merely cosmetic UI defects: the editor would hide content that the user did not ask to hide.

I considered four alternatives:

1. **Position-only matching.** Small and fast, but sensitive to insertions and restructurings. Rejected because moving a heading is not the same as changing its identity.
2. **Text-only matching.** Survives positional shifts, but common titles such as “Introduction” or “Overview” are not unique. Rejected as a complete solution.
3. **Automatically write permanent IDs into the document.** Could provide durable identity, but would silently modify users' source files solely to remember UI state. This conflicts with the source-preservation purpose of the feature and adds identity-management and migration concerns.
4. **Conservative evidence-based matching (chosen).** Use an existing unique ID where present; otherwise a unique label, or carefully constrained positional evidence. With ambiguous duplicates, reset the state to expanded rather than guessing.

The decisive trade-off is between **convenience** (remembering every collapse) and **correctness** (never hiding an unrelated section). I chose correctness. Losing the fold state for a genuinely ambiguous duplicate may require one extra click, whereas assigning it to the wrong heading may conceal information and confuse the user. This directly implements the specification's rule that an ambiguous heading defaults to expanded. The remapping code also tracks already-claimed targets, preventing multiple former headings from being mapped onto one new heading.

The effect on the design was to isolate remapping in a testable function (`remapMixedCollapsedKeys`) instead of mixing identity heuristics into the DOM button-handling code. I added regression cases for moved sections, new same-name headings, inserted paragraphs, and the priority of unique labels over old positions. The verified full local test suite contained **35 passing tests, 0 failures**, and the CodeChat Editor build succeeded. These results support the tested cases; they do not prove that every possible edit sequence is covered.

## Design decision 2 — Scope nested Markdown folding to its container and change only presentation

### Location / review evidence (5-point evidence criterion)

- [Implementation PR #174](https://github.com/bjones1/CodeChat_Editor/pull/174), with CodeRabbit comments about headings inside blockquotes/lists and external controls of hidden nested headings.
- [Recursive heading discovery, `client/src/collapsible-headings.mts`, lines 45–68](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/collapsible-headings.mts#L45-L68).
- [Container-relative CSS selectors and visibility, lines 158–221](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/collapsible-headings.mts#L158-L221).
- [Lifecycle cleanup of buttons and observers, lines 224–292](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/collapsible-headings.mts#L224-L292).
- [Nested-heading regression cases, `collapsible-headings-nested.test.mjs`, lines 93–138](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/tests/collapsible-headings-nested.test.mjs#L93-L138).
- Requirements: [controls and section boundaries, lines 164–194](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/docs/design.md#L164-L194); [user interaction, lines 196–201](https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/docs/design.md#L196-L201).

### Summary (5-point criterion)

**Decision:** After CodeRabbit observed that headings inside Markdown blockquotes and list items received no collapse control, I changed the Markdown-only implementation to discover headings recursively. I then made a nested heading's fold operation apply only to later **siblings in its own parent container**, bounded by a heading of equal or higher rank in that container. The fold is expressed by a generated stylesheet and external buttons, rather than rewriting editable Markdown/HTML. Controls for headings with no rendered box are hidden when an ancestor is collapsed.

### Analysis: why this decision matters (10-point criterion)

The original direct-child search was adequate for flat documents but violated the specification's phrase “each rendered Markdown heading, from level 1 to level 6.” A Markdown blockquote may render its own `<h2>`, and list content can similarly contain nested headings. Simply searching the whole DOM would find these elements; however, **discovery alone is insufficient**. A flat, document-wide folding algorithm could incorrectly hide content outside a quote when a heading inside the quote is collapsed.

Consider a blockquote containing “## Quoted” followed by a paragraph, with a normal paragraph after the blockquote. The user expects to hide only the quoted section. The parent blockquote is a semantic boundary. Therefore, the implementation records each heading's parent element and one-based index among that parent's children. It generates a selector for that specific container and hides only the siblings after the heading up to the section end. The outside paragraph remains visible. A nested H3 that is hidden by a collapsed H2 must also lose its external button; otherwise several buttons may pile up at screen coordinates near `(0, 0)` and remain keyboard-focusable although their headings are invisible.

I considered three alternatives:

1. **Ignore nested headings.** Easy to implement, but leaves recognized H1–H6 elements without controls and contradicts the requirement.
2. **Flatten the entire DOM into one global sequence.** Finds headings everywhere but loses container scope: collapsing inside a quote could affect content outside the quote.
3. **Rewrite or remove document nodes.** Might simplify visibility logic, but it risks modifying serialized source and breaking the promise that expanding restores content without rewriting the file.

I selected **recursive discovery + container-scoped, presentation-only folding**. An external button layer communicates the action. A stylesheet applies `display: none` to precisely selected descendants, while the original editor content remains present. The implementation keeps `aria-expanded` and a descriptive accessible label on each control. To avoid stale controls when the TinyMCE editor is destroyed, it also removes event listeners, disconnects the `MutationObserver`, cancels scheduled frames, and removes generated UI elements.

This design has a useful separation of concerns: document structure defines *what belongs to a section*, while a transient presentation layer decides *what is visible*. It preserves user-owned text and fits the CodeChat Editor's existing Markdown/document architecture. The cost is more care in handling nested containers and DOM re-renders. Automated regression tests now cover headings in blockquotes and lists, quoted-only folding, and hidden controls for non-rendered headings. The verified complete local suite passed **35/35 tests** and the build completed successfully. Full browser accessibility and all possible DOM layouts remain appropriate future integration-test targets rather than proven results.

## Reflection on review-driven development

Both decisions arose from concrete review findings rather than speculative changes. The first corrected a false identity assumption: source position is not stable identity. The second corrected a false structure assumption: all rendered headings are not necessarily direct children of the editor root. In both cases, I preferred a design that protects document meaning and original source over a shorter implementation that works only for a simple example. The regression tests translate those review counterexamples into reproducible expectations. This is the principal lesson I would carry into future literate-programming editor work.

## Validation scope and references

- **Observed by the student:** CodeChat Editor build completed; Rust server test phase reported 13 passed and 196 skipped; after the CodeRabbit fixes, the local JavaScript/TypeScript regression suite reported 35 passed and 0 failed. Source-preservation was also checked during earlier manual exercises.
- **Limits:** These are local results, not an independent instructor acceptance or full end-to-end/browser accessibility certification. GitHub Actions awaiting maintainer approval should not be described as passing.
- **Implementation PR:** https://github.com/bjones1/CodeChat_Editor/pull/174
- **Specification:** https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/docs/design.md#L159-L220
- **Review-driven implementation:** https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/mixed-heading-ranges.mts#L85-L183 and https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/collapsible-headings.mts#L38-L102
- **Nested folding implementation:** https://github.com/egazizuly/CodeChat_Editor/blob/2f785ae/client/src/collapsible-headings.mts#L158-L221

**Individual authorship:** This written defense describes design decisions and implementation work that I carried out on Project 2; it is not submitted as a team-authored defense.
