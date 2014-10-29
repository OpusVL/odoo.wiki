## Qualification

mat, xmo

## Review

## Merge (optional)

### alias to merge without using the green button
Add in file `.git/config` (main remote should be called **odoo**)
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
and then to merge
```
$ git checkout 7.0
$ git rebase-pr 4242
# fetch the branch of pull request 4242, rebase it on current branch, open a rebase -i
$ git push odoo 7.0
```