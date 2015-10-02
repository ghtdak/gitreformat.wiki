# Welcome to the gitreformat wiki!
======
## Change your projects life. Rewrite history!!!

Git blame, and more generally, the history of a project as viewed through git
 commits is critically useful.  Therefore, deciding to broadly reformat the
 project, say, to comply with PEP-8 has, the negative side effect of
 destroying much of the history exposed by blame.  Many projects,
 unfortunately, decide that the history is more valuable than clean readable
 code.

Ideally, we'd like to reformat yet maintain the Git annotations.

Introducing the GitHistoricalReDisEntangler, or some other really fancy name.

### How it works

The entire point is to have "both kinds", reformatting and the existing annotation (git blame) history.  We can accomplish this by realizing that blame is entirely about commit and what changed.

If we go back to every commit and apply formatting prior to checkin, the "commit-to-commit" history will be, essentially identical to the exsting but with the formatting applied.

However, we also need to go bak in time... so we can apply the changes today but have them exist in the past.  Thanks to modern physics, we can exploit the temporal dislocation local to quantum entanglements to accomplish this (paper forthcoming).

We start at the beginning -- 'git init'.  Depth first search to the root, fork, and follow all the way back to the current HEAD (actually, all the heads)

<img src="https://github.com/ghtdak/gitreformat/blob/master/doc/images/forkFromInit.png" style="width:204px;height:228px;">

Note the [yapf] comments added.  

<img src="https://github.com/ghtdak/gitreformat/blob/master/doc/images/handlesMerges.png" style="width:204px;height:228px;">

Even works when it gets complicated.