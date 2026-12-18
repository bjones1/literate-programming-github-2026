Aruzhan Akhanayeva - written defense
====================================
 
* Name: Aruzhan Akhanayeva
* GitHub userid: Akhanayeva
* Project 1: pulldown-cmark / htmd demo 2
* Project 2: Project group creation tool (team Project Group Creation Tool 2)
 
Design decision 1
-----------------
 
* [Pull request](https://github.com/bjones1/htmd/pull/14)
 
* File: `pulldown-cmark-htmd-demo-2/htmddemo2-spec.md`
 
* Line number(s) in the modified file:
  [188–190](https://github.com/dkaimekinmasters/paradigms-htmd/blob/dca4636f50f823108f9b986f2a166d04e9cd6725/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L188-L190)
  (crash banner with the **Start over** link, round 3),
  [65](https://github.com/dkaimekinmasters/paradigms-htmd/blob/dca4636f50f823108f9b986f2a166d04e9cd6725/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L65) and
  [315](https://github.com/dkaimekinmasters/paradigms-htmd/blob/dca4636f50f823108f9b986f2a166d04e9cd6725/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L315)
  (the empty `skip_tags` crash and its test, round 3), and
  [293–297](https://github.com/dkaimekinmasters/paradigms-htmd/blob/d6f83f7d7bdf6b0276c944013d95f863b02aa9d2/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L293-L297)
  (deep nesting as a named crash, round 7)
 
* Table entry from the associated spec review round:
 
  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 3 | 27 (4 contradictions, 8 technical errors, 10 ambiguities, 5 missing requirements) | Fixed the default-state crash (`skip_tags(vec![])` panics), closed the preview frames' meta-refresh navigation hole, froze the permalink `v=1` defaults with a versioning rule, defined empty-input, strict-decoding and `hashchange` failure handling, added a crash-loop escape link, split the status line, made deploy reuse the checked build with a checksum-pinned Trunk, specified option-combination and size-limit tests, and added accessibility, article-licence and getrandom 0.2 requirements. |
 
Summary: When a converter crashes, the page shows a crash message with a
**Start over** link that loads the page without its saved address, instead of
only asking the user to reload.
 
Analysis: The playground has no server, so it keeps its whole state, including
the input, in the page address; this is what makes a link shareable. A panic in
WebAssembly leaves the converter's instance unusable, so the page must be
reloaded before it can convert again. Before round 3, the crash banner said
["Reload the page; your input is in the URL"](https://github.com/dkaimekinmasters/paradigms-htmd/blob/3fe8898346604e0d283173373c93dcb1e7337146/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L174),
and the review showed that these two facts combine badly: if the saved input
itself causes the crash, every reload restores the same input and crashes again.
The user can never get back to a working page, and anyone who opens a shared
link to that input is stuck too. This is not hypothetical: htmd runs out of
stack on input nested about 1,000 levels deep, which I added as a named case in
round 7. So the crash message now offers **Copy input**, so the input is not
lost, **Reload**, and a **Start over** link to the address without its saved
state. In round 3 I also found that the default state itself would crash:
`skip_tags(vec![])` panics in htmd, and the default list is empty, so
[`skip_tags` is now called only for a non-empty list](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/engine/src/lib.rs#L19-L23).
My tests in `behavior.rs`
[convert every example with the default (empty) list](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/engine/tests/behavior.rs#L47-L58),
and
[convert input with a list whose entries are all invalid](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/engine/tests/behavior.rs#L62-L81).
 
Calling the converter again after a panic was not an option, because a panicked
wasm instance is left in an undefined state. Validating input before converting
cannot predict every input that crashes a third-party library. Restarting the
converter automatically with the default example would recover without a click,
but it would silently replace the user's input and hide the crash. A plain link
that drops the saved address is a few lines, works even after the converter is
dead, and leaves the choice to the user. The implementation also
[replaces the crashing address in the browser history](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/app/src/app.rs#L516-L538),
so Back does not lead to it again. The price is one extra click, and a user who
chooses **Start over** without copying the input loses it; the message puts
**Copy input** first for this reason.
 
Design decision 2
-----------------
 
* [Pull request](https://github.com/bjones1/htmd/pull/14)
 
* File: `pulldown-cmark-htmd-demo-2/htmddemo2-spec.md`
 
* Line number(s) in the modified file:
  [265–268](https://github.com/dkaimekinmasters/paradigms-htmd/blob/d6f83f7d7bdf6b0276c944013d95f863b02aa9d2/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L265-L268)
  (when the address updates) and
  [277–278](https://github.com/dkaimekinmasters/paradigms-htmd/blob/d6f83f7d7bdf6b0276c944013d95f863b02aa9d2/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L277-L278)
  (an address with no state, and loading wins over a pending update)
 
* Table entry from the associated spec review round:
 
  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 7 | 13 (instructor comments and review findings still open after round 6: 3 in submission.md, 1 inline spec comment, 7 review findings, 2 repetitions) | Removed editor detail the instructor called too detailed; made Clear confirm like Examples; gave Copy and Share a manual-copy fallback; specified when the address changes, that Back to an address with no state shows the default example, and that loading an address wins over a pending update; named deep nesting as a crash the page must survive; required titles on rendered tabs; removed two repeated statements; fixed this file's draft/final placement. |
 
Summary: The address changes only when the user changes something, never adds
browser history entries on its own, and a loaded address always wins over an
update that was about to be written.
 
Analysis: Since the address is the only way to save and share work, its behavior
decides whether a shared link means what the sender saw. Before round 7, the
spec said only that
["the address updates as the user works"](https://github.com/dkaimekinmasters/paradigms-htmd/blob/fc1f72fd36e02cdeeecf1880cb4106d65ef49348/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L266),
which left three questions that two implementations could answer differently.
Opening a link could rewrite it into a different encoding, so the address in the
bar no longer matched the link that was shared. Back to an address with no saved
state had no defined result. And because the address is written after a short
delay, a user who pressed Back during that delay could have the state they just
loaded overwritten by the old one. The spec now answers all three: the address
changes only after the user changes the input, the direction or an option; an
address without state shows the default example; and loading an address always
wins over a pending update. The implementation
[writes the address with `history.replaceState()`](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/app/src/address.rs#L29-L43),
[loads an address without writing it](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/app/src/state.rs#L265-L280),
and
[cancels any pending write when it loads one](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/app/src/state.rs#L249-L252),
and my test
[`opening_an_address_reproduces_the_output`](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/playground/engine/tests/behavior.rs#L149-L172)
checks that opening an address gives the same output.
 
Adding a history entry for every edit would make Back step through keystrokes
instead of leaving the page. Storing the state in `localStorage` would survive a
reload but could not be shared. Putting the state in the query string (`?`)
instead of the fragment (`#`) would send every user's input to the hosting
server, and a short-link service would need the server the project does not
have. Dr. Jones's comment on this round was that the spec was too detailed, so
these rules describe what the user sees, not debounce timings or API calls, and
any implementation that meets them produces the same addresses. The price is
that Back cannot undo an edit in the playground; I accepted that, because the
editor has its own undo, and a history entry per keystroke would make Back
useless for leaving the page.
 
AI use
------
 
Claude Opus 5.5 filled in the template fields and drafted both Analysis sections
from the specs, review tables, commits and code of our repository. I checked the
facts against the specs, reviews and code and edited the text.
 
