## Policy

Users assigned to an issue or a pull request are responsible of it. This does **not** mean that the bug report is valid and should be accepted but they should make sure it is either reviewed, merged, rejected or assigned to the adequate user (change responsible).

## Qualification

Issues and pull requests will usually be qualified by mat (mart-e) or xmo (xmo-odoo).

## Review

## Merge (optional)

### alias to merge without using the green button

Merging with the green button will produce a merge commit that we usually want to avoid (one fix = one commit). To merge a pull request without needing to add the remote and fetch it locally, you can use the following alias (*tip: works also to merge in different branch than targeted one*).

**Configuration**: Add in file `.git/config`
```
[alias]
    merge-pr = "!f() {\
    	p=$1; shift; \
    	b=`git symbolic-ref -q --short HEAD` && \
    	r=`git config branch.$b.remote`; \
    	r=${r:-origin} && \
        git fetch odoo pull/$p/head:pr-$p && \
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

Eventually replace last line by `git commit --amend;` to only modify last commit message (that is usually incomplete).

**Use**: To merge
```
$ git checkout 7.0
$ git merge-pr 4242
# fetch the branch of pull request 4242, rebase it on current branch, open a rebase -i
$ git push odoo 7.0
```