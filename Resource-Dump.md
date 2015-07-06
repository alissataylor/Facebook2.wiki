[{HEAD-name} +A ~B -C !D | +E ~F -G !H !]
{HEAD-name} is the current branch, or the SHA of a detached HEAD
Cyan means the branch matches its remote
Green means the branch is ahead of its remote (green light to push)
Red means the branch is behind its remote
Yellow means the branch is both ahead of and behind its remote
ABCD represent the index; EFGH represent the working directory
+ = Added files
~ = Modified files
- = Removed files
! = Conflicted files
As in git status, index status is dark green and working directory status is dark red
The trailing ! means there are untracked files