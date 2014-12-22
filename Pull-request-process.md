## Policy

Users assigned to an issue or a pull request are responsible of it and should act on it reasonably quickly, ideally within the day.

An issue or PR being assigned does **not** mean the issue is valid or that the PR is a good idea, only that the assigner thought the assignee would be the best judge for it. Action could be rejecting/closing, merging a PR, discussing/clarifying with the issue or PR's author, reassigning, ...

## Github configuration

In [github settings](https://github.com/settings/notifications) please uncheck Watching email. So that you will only receive by email notification really addressed to you.

## Qualification

Issues and pull requests will usually be qualified by mat (mart-e) or xmo (xmo-odoo), although everyone should look at their notification and handle some triage.

## Review

Github automatically generate refs for pull requests. PR 1234, 
```
odoo/pull/<PR-number>/head
odoo/pull/<PR-number>/merge test merge commit if no conflict
```
if you dont want to set refs (`git config --add remote.odoo.fetch "+refs/pull/*:refs/remotes/odoo/pull/*"`), then you need to fetch the upstream remote.

### Merge into one commit (squash)
Wants to keep only one commit from the diff and don't keep about authoring (or use `--author`)

```
git merge --squash odoo/pull/<PR-number>/head
... (git amend)
git commit -m "..."
```

### Merge into multiple commits on mainline (rebase)
Several independent meaningful commits.

```
git checkout -b pr-<PR-number> odoo/pull/<PR-number>/head
git rebase master
... (git amend)
git checkout master
git merge --ff-only pr-<PR-number>
git branch -d  pr-<PR-number>
```

## Merge into one multiple commits on a feature branch (rebase and merge commit)
For new feature with meaningful and linked commits.

```
git checkout -b pr-<PR-number> odoo/pull/<PR-number>/head
git rebase master
... (git amend)
git checkout master
git merge --no-ff pr-<PR-number>
git branch -d  pr-<PR-number>
```

### Alias

To automate the merge and rebase (no merge commit) in one command, use the alias `merge-pr` (see code below):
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
