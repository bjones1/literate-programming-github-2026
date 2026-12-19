Final project written defense
=============================

* Name: Aknur Seidazym
* GitHub userid: `aknur-maga`
* Project 1: `git-hints`
* Project 2: Team Evaluation 1

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/literate-programming-fall-2024/pull/12)

* File: `spec.md`

* Line number(s) in the modified file: 2462-2480

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                                           |
  | ----- | -------- | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 1     | 3        | Clarified lossless filename decoding and invalid UTF-8 handling; added `GIT_OPTIONAL_LOCKS=0` for read-only inspection; specified standard input, output, and error handling for `explain`. |

Summary: Repository-inspection subprocesses set `GIT_OPTIONAL_LOCKS=0`, while
the user-requested Git command and explicit `--fetch` operation retain normal
Git behavior.

Analysis: A diagnostic tool should not contend with the user's Git process for
the index lock merely to inspect repository state. Setting
`GIT_OPTIONAL_LOCKS=0` on inspection subprocesses tells Git to avoid optional
lock-taking work, allowing `git-hints` to inspect a repository even when an
index lock already exists. Scoping the variable only to inspection is important:
applying it to the command passed to `explain` could change the semantics of the
command the user explicitly asked to run, while applying it to `--fetch` would
conflict with that operation's intentional ref and `FETCH_HEAD` updates.

I chose this scoped environment change instead of claiming that inspection is
completely read-only or disabling all index refresh behavior. Git may still
refresh cached stat information when appropriate, and disabling that behavior
could make unchanged files appear modified after only their timestamps change.
The specification therefore distinguishes prohibited semantic changes—tracked
content, the working tree, refs, and the stash—from permitted index bookkeeping.
This preserves accurate hints while reducing lock contention and provides a
precise behavior that can be tested with an existing `.git/index.lock`.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/176)

* File: `team_evaluation_1/spec.md`

* Line number(s) in the modified file: 695-699, 751-760, 791-796, 891-896

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                 |
  | ----- | -------- | ------------------------------------------------- |
  | 1     | 23       | API, concurrency, deletion, ordering, and errors. |

Summary: An evaluation edit submits the complete ordered question list with a
version number and applies the change atomically only if that version is still
current.

Analysis: Adding, deleting, and reordering questions changes several related
rows. Sending separate requests for each operation could expose a temporary
state with duplicate or missing positions, and a failure halfway through could
leave a partially edited evaluation. The complete-list `PUT` instead gives the
server one desired state to validate and apply in a single transaction. It can
retain submitted question IDs, create questions without IDs, soft-delete omitted
questions, and assign contiguous positions without another request observing an
incomplete order.

I combined this atomic replacement with optimistic concurrency: the editor sends
the version it loaded, and the server returns `stale_evaluation` rather than
overwriting a newer version. Holding a database lock for the entire time a
person edits would be impractical, while silently using last-write-wins could
discard another organizer tab's changes. A more complex operation log or merge
algorithm was unnecessary for this application. A version check is simple to
test, preserves the first successful edit, and lets the second editor reload and
make an informed decision.
