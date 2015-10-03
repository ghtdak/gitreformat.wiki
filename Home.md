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

If we go back to every commit and apply formatting prior to checkin, the "commit-to-commit" history will be, essentially identical to the existing but with the formatting applied.

However, we also need to go back in time... so we can apply the changes today but have them exist in the past.  Thanks to modern physics, we can exploit the temporal dislocation local to quantum entanglements to accomplish this (paper forthcoming).

We start at the beginning -- 'git init'.  Depth first search to the root, fork, and follow all the way back to the current HEAD (actually, all the heads)

<img src="https://github.com/ghtdak/gitreformat/blob/master/doc/images/forkFromInit.png" style="width:150px;">

Note the [yapf] comments added.  

<img src="https://github.com/ghtdak/gitreformat/blob/master/doc/images/handlesMerges.png" style="width:150px;">

Even works when it gets complicated.

<img src="https://github.com/ghtdak/gitreformat/blob/master/doc/images/theHeads.png" style="width:150px;">

At the heads, there is a corresponding <headname>-yapf

[This asciicast](https://asciinema.org/a/27207) shows (kinda) how similar the commits are though all the formatting has changed.

### How to use
Don't Merge!!

Basically, you run it and then, should you choose, make one of the reformatted heads the new head.

    git checkout master
    git checkout -b master-legacy
    git branch -f master master-yapf
    git checkout master
