what is a repository?
a repository is a project folder tracked by git. it stores files and the history of any changes.
difference between staging and commiting 
staging or git add is choosing what changes go into the next save 
commiting or git commit saves those changes 
what is gitignore?
gitignore is a list of files git should not track such as files with passwords so that they dont get uploaded to github by accident 
a commit stores who saved it, when it was saved the message and the tree it points to it points to the commit before it, which is how git saves your history
a tree stores the list of files in that folder
a blob stores the contents of one file 
## Branches
Branch: a separate line of work that starts from main and has its own commits until I merge it.
Merge conflict: happens when two branches change the same part of a file differently, so I have to choose what to keep.
## Diff, stash and tags
- **git diff:** shows changes I haven't staged yet. `git diff --staged` shows what will go into the next commit.
- **git stash:** puts unfinished changes away so I can work on something else, then `git stash pop` brings them back.
- **Tag:** a name for a specific commit, such as v1.0 for a release.