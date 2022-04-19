# Git workflow
`git status` - see what's up and what branch is checked out

`git checkout develop` - checkout the develop branch

`git pull` - pull the latest changes to a branch from remote (Github)

`git checkout -b <branch-name>` - checkout (create) a new branch named "branch-name"

`git add` - add changed files to be track by git (before committing)

`git commit -m "<MESSAGE>"` - commit added files with a message MESSAGE

`git status` - check that everything is committed/added after `git add` or `git commit -m ...`

`git log --oneline --graph` - visual representation of git history

`git branch` - to check which branch you're on

`rm <file name>` - removes file

`git restore` <file name> - restores file that you removed

Delete branches once merged.

## Pushing changes

`git push -u origin <branch-name>` - Creates remote branch tied to local branch

`git push` - pushes changes to existing remote branch

`git checkout -` - go to most recent branch

`git fetch --prune` - removes deleted branches

# Terminal help
[TAB] autofills with file names (helpful when you have file names with spaces)
