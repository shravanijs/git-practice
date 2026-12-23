# My Git Learning Notes

## Terminology
- **Repository:** a project folder tracked by Git. It stores files and the history of the changes I commit.
- **Staging (`git add`):** choosing what changes go into the next save.
- **Committing (`git commit`):** saves those changes in Git's history.
- **.gitignore:** a list of files Git should not track, such as files with passwords, so they don't get uploaded by accident.

## Git behind the scenes
- **Commit:** stores who saved it, when, the message, the tree it points to and the commit before it.
- **Tree:** stores the list of files in a folder.
- **Blob:** stores the contents of one file.
## Branches
- **Branch:** a separate line of work that starts from main and has its own commits until I merge it.
- **Merge conflict:** happens when two branches change the same part of a file differently, so I have to choose what to keep.
## Diff, stash and tags
- **git diff:** shows changes I haven't staged yet. `git diff --staged` shows what will go into the next commit.
- **git stash:** puts unfinished changes away so I can work on something else, then `git stash pop` brings them back.
- **Tag:** a name for a specific commit, such as v1.0 for a release.

## Managing history
- **Merge vs rebase:** merge combines two strands of history. Rebase replays my branch's commits on top of main, so history stays in a straight line.
- **git reflog:** helps me find lost commits.

## GitHub
- **git fetch:** downloads new commits without changing my files.
- **git pull:** downloads new commits and merges them into my branch.
