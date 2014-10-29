## Policy



## Qualification

mat, xmo

## Review

## Merge (optional)

### alias to merge without using the green button

Merging with the green button will produce a merge commit that we usually want to avoid (one fix = one commit). To merge a pull request without needing to add the remote and fetch it locally, you can use the following alias (*tip: works also to merge in different branch than targeted one*).

**Configuration**: Add in file `.git/config` (main remote should be called **odoo**)
```
[alias]
	rebase-pr = "!f() { b=`git symbolic-ref -q --short HEAD` && \
		git fetch odoo pull/$1/head:pr-$1 && \
		git fetch -f odoo pull/$1/merge:PR_MERGE_HEAD && \
		git rebase --onto $b PR_MERGE_HEAD^ pr-$1 && \
		git checkout $b && \
		git merge --ff-only pr-$1 && \
		git branch -D PR_MERGE_HEAD && \
		git branch -D pr-$1 && \
		echo && \
		git diff --stat $b..HEAD~1 && echo && \
		git rebase -i odoo/$b;}; f"
```

Eventually replace last line by `git commit --amend;` to only modify last commit message (that is usually incomplete).

**Use**: To merge
```
$ git checkout 7.0
$ git rebase-pr 4242
# fetch the branch of pull request 4242, rebase it on current branch, open a rebase -i
$ git push odoo 7.0
```