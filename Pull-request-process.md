## Policy

Users assigned to an issue or a pull request are responsible of it and should act on it reasonably quickly, ideally within the day.

An issue or PR being assigned does **not** mean the issue is valid or that the PR is a good idea, only that the assigner thought the assignee would be the best judge for it. Action could be rejecting/closing, merging a PR, discussing/clarifying with the issue or PR's author, reassigning, ...

## Github configuration

In [github settings](https://github.com/settings/notifications) please uncheck Watching email. So that you will only receive by email notification really addressed to you.

## Qualification

Issues and pull requests will usually be qualified by mat (mart-e) or xmo (xmo-odoo), although everyone should look at their notification and handle some triage.

## Review

Github automatically generate refs for pull requests. PR 1234, 

odoo/pull/<PR-number>/head
odoo/pull/<PR-number>/merge test merge commit if no conflict

if you dont want to set refs, then you need to fectch the upstream remote.

## Merge into one commmit (squash)

 git merge --squash odoo/pull/<PR-number>/head
 ... (git amend)

## Merge into one multiple commmits on mainline (rebase)

 git checkout -b pr-<PR-number> odoo/pull/<PR-number>/head
 git rebase master
 ... (git amend)
 git checkout master
 git merge --ff-only

## Merge into one multiple commmits on a feature branch (rebase and merge commit)

 git checkout -b pr-<PR-number> odoo/pull/<PR-number>/head
 git rebase master
 ... (git amend)
 git checkout master
 git merge --no-ff


## Merge without a merge commit (optional)

Merging with the green button will produce a merge commit that we usually want to avoid (one fix = one commit). As the branch was not directly merged but the commit were rebased, the pull request needs to be manually closed.

### With known remote

If the remote is present locally (e.g. odoo-dev), use the branch name linked to the pull request (e.g. 8.0-fix-issue-42). To squash all commits in one:

```
$ git merge --squash odoo-dev/8.0-fix-issue-42
$ git commit -m "[FIX] ... Fixes #42"
```

or to just put the commits on top of current 8.0:

```
$ git merge odoo-dev/8.0-fix-issue-42 # creates a commit merge, can be ignored
$ git rebase odoo/8.0 # remove commit merge
```

### With unknown remote

For pull requests from the community or unknown branch. Example to merge pull request #42 into local branch 8.0 using rebase -i. (*tip: works also to merge in different branch than targeted one*).

```
$ git fetch odoo pull/42/head:pr-42 # creates local branch called pr-42 and PR_MERGE_HEAD
$ git fetch -f odoo pull/42/merge:PR_MERGE_HEAD
$ git rebase --onto 8.0 PR_MERGE_HEAD^ pr-42
$ git checkout 8.0
$ git merge --ff-only pr-42
$ git branch -D PR_MERGE_HEAD # delete local branches
$ git branch -D pr-42
$ git rebase -i odoo/8.0 # to squash or reword some commits
```
### alias

To automate previous steps in one command, use the alias `merge-pr` (see code below):
```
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

The command `merge-pr` will take the commits of the given pull request, rebase it on the current branch and open `rebase -i`. Once everything is correct, you will end up with only valid commits that you can push.

```$ git push odoo 8.0```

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
