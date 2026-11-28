# LLM review of spec.md

## Setup

- LLM: Claude Opus 5.5 (`claude-opus-5-5`) in Claude Code (desktop app), medium effort, in a new session opened in the `ai_tazhibay` folder.
- Prompt: `Review spec.md`
- The session also received a short note that it was reviewing a student's spec for a course homework and should give the review as its final message without editing any file.
- Strikethrough marks output that I judged incorrect or irrelevant.

## Review history

| Round | Findings | Main changes made |
|---|---|---|
| 1–3 | 7, 5, 1 | Written by Claude in the same chat that wrote the spec, not by running the prompt above in a new session. Round 2 claimed to write example 9 with `\u` escapes, but the escapes were decoded back into the characters, so the change was never made. |
| 4 | 2 | First review in a new session with the prompt above. It found that invisible error: examples 9 and 14 (and 6) were rewritten with visible `\u` escapes. |
| 5 | 3 | None needed (the last review, below). |

## Output of the last review (round 5)

> I found nothing that must change. I checked all 18 examples by hand because this machine has no Python interpreter, so I could not run them. Each one comes out of steps 1–5 exactly as written. No files were created, edited or committed.
>
> # Review of spec.md
>
> The interface, the definitions and the algorithm agree with each other. Each step gives exactly one result for any input. That includes the cases the examples rely on:
>
> - Code point order: `с` U+0441 < `қ` U+049B, `е` U+0435 < `ё` U+0451, `'` U+0027 < `ʼ` U+02BC, and `s` U+0073 < `ß` U+00DF.
> - An apostrophe at the start or end of a word (`'quoted'`) is dropped.
> - NFC joins `e` and U+0301 into one character before splitting.
> - `.lower()` is applied, not `.casefold()`.
>
> So two implementations that follow the spec on the same Python version will return the same list.
>
> **Must fix:** none.
>
> **Should fix:** none.
>
> **Minor**
>
> 1. **"Not covered" can be misread.** "Any algorithm that gives these results is acceptable" could mean that matching the 18 examples is enough. Something like "any algorithm that gives the same result as steps 1–5 for every input" would close that gap.
>
> 2. **No example shows a mark staying inside a word.** The only mark example is 9, and there NFC removes the mark by joining it with the letter. So the rule "continues while the next character is a letter or a mark" is never tested. The case does come up in the target languages: Russian stress marks have no precomposed form. For example, `"му\u0301ка мука"` → `[('мука', 1), ('му\u0301ка', 1)]` keeps U+0301 inside the word. The two words count separately, and `мука` sorts first because `к` U+043A < U+0301.
>
> 3. **Step 2 could name the failed apostrophe.** The list of characters that end a word could mention "an apostrophe that does not meet the condition above". It is already covered by "other punctuation" and the "never starts or ends with an apostrophe" sentence, so this only helps a quick reader.

## My notes

The three minor findings are correct but optional, and I left the spec as it is. No finding was struck out.
