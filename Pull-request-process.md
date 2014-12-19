## Policy

Users assigned to an issue or a pull request are responsible of it and should act on it reasonably quickly, ideally within the day.

An issue or PR being assigned does **not** mean the issue is valid or that the PR is a good idea, only that the assigner thought the assignee would be the best judge for it. Action could be rejecting/closing, merging a PR, discussing/clarifying with the issue or PR's author, reassigning, ...

## Github configuration

In [github settings](https://github.com/settings/notifications) please uncheck Watching email. So that you will only receive by email notification really addressed to you.

## Qualification

Issues and pull requests will usually be qualified by mat (mart-e) or xmo (xmo-odoo), although everyone should look at their notification and handle some triage.

## Review

## Merge (optional)

### alias to merge without using the green button

Merging with the green button will produce a merge commit that we usually want to avoid (one fix = one commit). To merge a pull request without needing to add the remote and fetch it locally, you can use the following alias (*tip: works also to merge in different branch than targeted one*).

**Steps**: To merge pull request #42 into version 8.0
```
$ git checkout 8.0 # local copy of 8.0 up to date
$ git merge-pr 42
remote: Counting objects: 5, done.
remote: Compressing objects: 100% (5/5), done.
remote: Total 5 (delta 0), reused 1 (delta 0)
Unpacking objects: 100% (5/5), done.
From github.com:odoo/odoo
 * [new ref]         refs/pull/42/head -> pr-42
remote: Counting objects: 80, done.
remote: Compressing objects: 100% (60/60), done.
remote: Total 80 (delta 39), reused 41 (delta 20)
Unpacking objects: 100% (80/80), done.
From github.com:odoo/odoo
 * [new ref]         refs/pull/42/merge -> PR_MERGE_HEAD
First, rewinding head to replay your work on top of it...
Applying: [FIX] Server Action examples in reference doc
Switched to branch '8.0'
Your branch is up-to-date with 'odoo/8.0'.
Deleted branch PR_MERGE_HEAD (was ce50979).
Deleted branch pr-42 (was c590825).

 doc/reference/actions.rst | 2 --
 1 file changed, 2 deletions(-)

Successfully rebased and updated refs/heads/8.0.
```

The command `merge-pr` (see code below) will take the commits of the given pull request, rebase it on the current branch and open `rebase -i`. e.g. you will end up with a prompt like:

```
pick 0197c9d First commit with useful message
pick bf4dcba Second commit, missed typo

# Rebase 1acf76b..bf4dcba onto 1acf76b
#
# Commands:
#  p, pick = use commit
#  r, reword = use commit, but edit the commit message
#  e, edit = use commit, but stop for amending
#  s, squash = use commit, but meld into previous commit
#  f, fixup = like "squash", but discard this commit's log message
#  x, exec = run command (the rest of the line) using shell
#
...
```

To merge second commit into the first one, replace the `pick` on the second line by `f` or `fixup`. When closing the window, it will be integrated into the first one.
If you want to modify the commit message of the first commit, use the `r` or `reword` command (that is usually incomplete).

Once everything is correct, you will end up with only valid commits that you can push.

```$ git push odoo 8.0```

As the branch was not directly merged but the commit were rebased, the pull request needs to be manually closed.

**Configuration**: Add in file `.git/config`
```
[alias]
    merge-pr = "!f() {\
    	p=$1; shift; \
    	b=`git symbolic-ref -q --short HEAD` && \
    	r=`git config branch.$b.remote`; \
    	r=${r:-origin} && \
        git fetch $r pull/$p/head:pr-$p && \
        git fetch -f $r pull/$p/merge:PR_MERGE_HEAD && \
        git rebase --onto $b PR_MERGE_HEAD^ pr-$p && \
        git checkout $b && \
        git merge --quiet --ff-only pr-$p && \
        git branch -D PR_MERGE_HEAD && \
        git branch -D pr-$p && \
        echo && \
        git diff --stat $b..$r/$b && echo && \
        git rebase -i $r/$b;}; f"
```

Eventually replace last line by `git commit --amend;` to only modify last commit message.
