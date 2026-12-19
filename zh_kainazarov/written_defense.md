Final project written defense
=============================

* Name: Zhassulan Kainazarov
* GitHub userid: `Zhassulan1`
* Project 1: `git-hints`
* Project 2: Team Evaluation 1

Design decision 1
-----------------

* [Pull request](https://github.com/bjones1/literate-programming-fall-2024/pull/12)

* File: `spec.md`

* Line number(s) in the modified file: 2055-2075, 2100-2102

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                                                                                                                                                                                                                                                                            |
  | ----- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 1     | 20       | Inspection may refresh the index's stat cache, so that claim and its test were narrowed; bisect detection stays on `BISECT_START`; the anchor-ID rule now follows Asciidoctor; documentation URLs move to one table with an offline test; `stale-fetch` reads `FETCH_HEAD` and the remote-tracking reflogs; `unpushed-branches` uses one `git log` command; behaviours present only in the code are listed as gaps to adopt. |

Summary: The `stale-fetch` hint measures the age of the last fetch only by the
modification time of `FETCH_HEAD`, the file that `git fetch` writes, so a push
or a clone never counts as a fetch.

Analysis: The hints about remote commits (`behind`, `diverged`, `push-ahead`,
`unpushed-branches`) compare local branches with remote-tracking branches, which
are only as new as the last fetch, so `stale-fetch` must answer one question
reliably: when did this repository last fetch? A wrong answer either nags a user
who has just fetched or stays silent while the comparison is days old, which is
exactly the case the hint exists for. Round 1 of the review showed that the
first draft, which read only `FETCH_HEAD`, fired right after a fresh clone,
because `git clone` and `git push` update remote-tracking branches without
writing `FETCH_HEAD`; it suggested the reflogs of `refs/remotes/*`, and the
round 1 fix read both. The instructor's review of the pull request then showed
that the reflogs were the worse signal: a push writes the reflog of the
remote-tracking branch it updates, so pushing `feature` silenced the hint while
`origin/main` could still be days old, and a repository in the `reftable`
format, or with `core.logAllRefUpdates=false`, has no reflog files under
`logs/refs/remotes/` to read, so the result would depend on how Git happens to
store refs.

I therefore went back to `FETCH_HEAD` alone, but defined it precisely. Each
worktree has its own `FETCH_HEAD` while remote-tracking branches are shared, so
the hint reads this worktree's file and the main worktree's and uses the newer
one; an empty file means the last fetch failed or fetched nothing and gets its
own wording; a missing file, as after a clone, skips the hint. This removed
every dependency on how Git stores refs and logs, and the test case now checks
that a push is not a fetch (step 5), as well as linked worktrees and failed
fetches. The cost is written down instead of being hidden: a repository that
has never fetched gets no hint and a fetch of any remote counts for all remotes
(the known limitations of condition 5), and a fetch in another linked worktree
is not seen (condition 2). I also considered two other signals and did not use
them: the committer dates of the remote-tracking branches tell when commits were
made, not when they were fetched, and asking the remote with `git ls-remote` on
every run would make plain inspection slow, dependent on the network, and able
to prompt for credentials, while `--fetch` already gives the user an explicit
way to refresh. What I learned is that a signal must be checked against every
command that writes it, not only the one it is named after.

Design decision 2
-----------------

* [Pull request](https://github.com/bjones1/CodeChat_Editor/pull/176)

* File: `team_evaluation_1/spec.md`

* Line number(s) in the modified file: 351-376, 409-411

* Table entry from the associated spec review round:

  | Round | Findings | Main changes made                                                                                                                                                                                                                                                                                                                                                            |
  | ----- | -------- | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
  | 1     | 20       | The example user is no longer a team member; MSAL behavior corrected (it does not validate the ID token, it raises exceptions, it adds `offline_access` and caches tokens), so the backend checks `aud` and `tid`; logout and the order of the Origin and session checks made consistent; `signin_flows` table; 400 versus 422 and `not_on_roster` in the shared error codes |

Summary: After MSAL redeems the authorization code, the backend itself checks
the ID token's `aud` claim against the app's client ID and its `tid` claim
against the university's tenant, because MSAL for Python does not validate the
ID token.

Analysis: Every account in the app is identified by the `tid` and `oid` claims
of the ID token, and the email that decides roster membership and organizer
rights comes from the same token, so sign-in is only as trustworthy as those
claims. The first draft stated that `acquire_token_by_auth_code_flow` validated
the ID token, including its signature, audience, issuer, nonce, and expiry.
Round 1 of the review, checked against MSAL's source, found this wrong: MSAL for
Python checks only the nonce and relies on TLS instead of the signature
([MSAL issue 911](https://github.com/AzureAD/microsoft-authentication-library-for-python/issues/911));
it also raises exceptions instead of only returning errors, and it adds
`offline_access` and caches tokens. In the resulting design the backend rejects
a token whose `aud` is not the app's client ID with `failed` and one whose `tid`
is not the university's tenant with `tenant`, which has its own message on the
error page; an exception from MSAL maps to `failed`; the MSAL client excludes
`offline_access` and is discarded after each request, so no token is kept; and
the test cases include callbacks whose `tid` belongs to another tenant and whose
`aud` belongs to another application.

Two alternatives were rejected. Full JWT validation, checking the signature
against Microsoft's published keys, would need a JWT library, key download and
rotation, and another network call during sign-in; but
[OpenID Connect Core](https://openid.net/specs/openid-connect-core-1_0.html#IDTokenValidation)
allows TLS server validation in place of the signature check when the client
receives the token directly from the token endpoint, as this backend does with
its client secret and PKCE verifier, so the signature check would add code to
test without adding protection in this flow. Relying only on the
tenant-specific authority was rejected as well: Microsoft then rejects accounts
of other organizations, but if the authority were misconfigured, for example as
`common`, and the app registration also allowed other organizations, such
accounts could get through, while the `tid` check costs one comparison and turns
that mistake into a visible `tenant` error. `tid` is checked in place of `iss`
because the issuer is the same tenant ID embedded in a URL whose form depends on
the endpoint version, and `tid` is already half of the user's key. What I
learned is that the name of a library function does not tell which checks it
performs; the specification has to say who checks what and cite the library's
own sources.
