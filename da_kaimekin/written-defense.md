Daniil Kaimekin - written defense
=================================

* Name: Daniil Kaimekin
* GitHub userid: dkaimekinmasters / dkaimekin
* Project 1: pulldown-cmark / htmd demo 2
* Project 2: Project group creation tool (team Project Group Creation Tool 2)

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/htmd/pull/14)

* File: `pulldown-cmark-htmd-demo-2/htmddemo2-spec.md`

* Line number(s) in the modified file:
  [37–45](https://github.com/dkaimekinmasters/paradigms-htmd/blob/70ddfa25fa0d38d717058c6ff58723a87759ad20/pulldown-cmark-htmd-demo-2/htmddemo2-spec.md?plain=1#L37-L45)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 4 (instructor's review of the draft) | 15 (an overall review, 11 inline spec comments, 3 submission comments) | Rewrote the spec to state behavior, not implementation: added the Markdown → HTML direction with a one-editor direction switch, listed every htmd and pulldown-cmark option with its control and default, added expected-results tables checked against htmd 0.5.5 and pulldown-cmark 0.13.4, and dropped the API tables, repository layout, Leptos idioms, file tree, CI and implementation-order sections. |

Summary: The playground converts in both directions with one editor and a
direction switch, which moves the current output into the input and converts it
back, instead of with two editable panes.

Analysis: Our draft converted only HTML to Markdown and used pulldown-cmark just
to preview the result. Dr. Jones's review asked for the other direction too, for
Markdown written by the user and with every pulldown-cmark option. It did not
say how the page should offer both, and that choice shaped most of the rewritten
spec. With one editor, the page always has one input and one output, and
switching direction round-trips the text in one click. This makes the page a
test of the two converters together, not just two converters side by side. In
HTML → Markdown mode, the **Rendered** tab converts the Markdown back to HTML,
and the **Original** tab shows the input to compare it with. Because
**Rendered** depends on pulldown-cmark, its options are shown in both
directions, and tables and math are on by default, since htmd writes both. The
switch also gave us requirements that can be tested: `# Hi` followed by `$x^2$`
survives the round trip, and switching twice on the default example gives back
the original HTML. Both pass as tests in our implementation.

The main alternative was two editable panes, each updating the other. I rejected
it because the conversion loses information. In Pure mode, the default,
`<p class="x">a</p>` becomes `a`, so an edit on the Markdown side would replace
the user's HTML with a version without its class. The spec would then need rules
for which pane wins and when a pane may be overwritten. Two separate pages, one
per direction, would avoid that, but would lose the one-click round trip. The
price of the switch is that the user cannot edit both formats at once, and that
switching replaces the input without an undo. It also makes out-of-date output a
risk, because the output becomes the next input. Rounds 5 and 6 found this, so
the switch now brings the output up to date first, and it is unavailable while
conversion is paused or after a crash.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/161)

* File: `group-creation-tool/specification.md`

* Line number(s) in the modified file:
  [226–250](https://github.com/dkaimekinmasters/CodeChat_Editor/blob/7251c20909a42ec2741ea5469da5cb37d1040c40/group-creation-tool/specification.md?plain=1#L226-L250)

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made |
  | ----- | -------- | ----------------- |
  | 1 | Rated 7/10; 25 findings in total. **High:** teammate scoring contradicts the "no extra weight" claim, Unspecified ordering rules conflict, teammate privacy can't be guaranteed, default group count gives solo groups when projects outnumber students, userid relies on a mutable sign-in claim. **Medium:** deleted-session message vs. deleting all data, two-tab save rule, repeatability vs. time limit, stale results after option changes. **Low:** 7 vague terms and minor gaps (over-long names, CSV, retention, terminology). Expected results table verified correct. | Fixed every finding except the 2 struck through below and the tie-break part of item 9, plus 2 findings from CodeRabbit's review of the pull request. Group size is now about √S (an organizer option, at least 2), projects are spread evenly and a project can have several groups, and the teammate part of satisfaction is scaled to −1…1. Results no longer show the score or teammate counts, and the privacy promise now covers only showing teammate preferences. Unspecified always keeps list order. Added Rename, filter fields, and move to top or bottom. Students are matched by sign-in name or email, then by account. Added automatic save retries, last-save-wins across tabs, out-of-date results after option changes, 365-day retention, and testable timings and browser versions. Added Expected results rows and a teammate-part table, all rechecked by brute force. |

Summary: The organizer sets a minimum group size, √*S* by default for *S*
students, instead of a number of groups, and the groups are spread evenly over
the projects, so several groups can share one project.

Analysis: The assignment says that each group should have "≈ 1/n students",
which cannot be a group size. Our first draft read it as a share of the class:
the organizer chose the number of groups, which defaulted to one per project, or
one per student if there were fewer students. Round 1 showed where this fails:
20 students and 25 projects give 20 groups of one, where teammate preferences
mean nothing. The cause was that the number of projects decided the size of a
group. I decided that √n was the most likely meaning, which gives groups of
about 7 for 50 students, and that a project can have more than one group. The
organizer now sets the minimum size *k*, and the tool forms ⌊*S*/*k*⌋ groups and
spreads the remaining students over them. The 20 students now form five groups
of four. This changed much of the spec. Groups on the same project needed a
numbering rule, the Expected results gained rows with shared projects, and a
student's teammate score is now scaled to the group's size, because in larger
groups a plain sum would favor students who rank many classmates.

The smallest fix was to keep the number of groups as the option and cap its
default at half the number of students. That prevents groups of one, but the 20
students would be in pairs, while 50 students with 5 projects would be in groups
of 10, so the project list would still decide the size. A size fixed at √*S*
would be simpler, but an organizer may have a reason to want another size, so it
is only the default. For projects, I chose an even spread over letting
preferences alone decide, because one popular project could then take every
group. With 7 groups and 5 projects, each project gets one or two groups, and
preferences decide which projects get two. The price is that some students miss
a popular project, and that a class with more projects than groups leaves some
projects unused. I accepted this, because the tool's purpose is to form groups
that can work together, not to staff every project. Round 2 then found that *k*
is not always the actual size: 13 students with *k* = 7 form one group of 13. We
kept the rule and renamed the option "Minimum group size", because rounding the
number of groups up instead could create groups smaller than the organizer asked
for.

Note: 
dkaimekin - personal github account, which had been used to edit code and push to remote. 
dkaimekinmasters - university-related account, tied to the university email. Owns the repository and creates pull requests.