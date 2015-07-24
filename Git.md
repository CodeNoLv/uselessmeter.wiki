# Rename commited commit
`git commit --amend -m "New commit message"`
# Temp untrack file
`git update-index --assume-unchanged <file>`
## Track again
`git update-index --no-assume-unchanged <file>`

# Last commited changes uncommit and save changes
`git reset HEAD~1 --soft`